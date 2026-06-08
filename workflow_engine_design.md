# Workflow Engine Design

This document details the internal design of the JSON-driven Workflow State Machine, bean mapping resolution, tenant validation, and execution logging.

---

## 1. Engine Execution Sequence

The `StateMachineEngine` executes workflows sequentially based on the JSON transitions. Below is the lifecycle of a single execution flow:

```mermaid
sequenceDiagram
    autonumber
    actor Trigger as Execution Trigger
    participant Engine as StateMachineEngine
    participant Validator as TenantModuleAspect
    participant Registry as Spring Context
    participant Executor as StepExecutor Bean
    participant Repo as State Repository

    Trigger->>Engine: Execute workflow
    Note over Engine: Resolve active context and tenant
    Engine->>Validator: Intercept step execution
    Note over Validator: Verify if module is enabled for tenant
    alt Module is Disabled
        Validator-->>Engine: Throw error
        Engine-->>Trigger: Return error
    else Module is Enabled
        Validator-->>Engine: Validation Passed
    end
    Engine->>Registry: Retrieve executor bean
    Registry-->>Engine: Return executor instance
    Engine->>Executor: Execute step
    Executor-->>Engine: Return step result
    Engine->>Repo: Save execution state
    Note over Engine: Check transitions for next step
    Engine-->>Trigger: Return final state
```

---

## 2. Dynamic Spring Bean Resolution

Workflows specify step executors as string resources matching Spring Component names:

```json
{
  "id": "step-one",
  "resource": "generateStudentIdExecutor"
}
```

The State Machine Engine resolves this string to an active Spring bean instance at execution time:

```java
@Component
public class StateMachineEngine {

    private final ApplicationContext context;

    public StateMachineEngine(ApplicationContext context) {
        this.context = context;
    }

    public StepExecutor resolveExecutor(String resourceName) throws CoreException {
        try {
            // Retrieve bean dynamically by name
            return context.getBean(resourceName, StepExecutor.class);
        } catch (BeansException e) {
            // Fallback: Check if resource is a fully qualified class path
            try {
                Class<?> clazz = Class.forName(resourceName);
                if (StepExecutor.class.isAssignableFrom(clazz)) {
                    return (StepExecutor) context.getBean(clazz);
                }
            } catch (ClassNotFoundException | BeansException ignored) {
            }
            throw new CoreException(
                "Unable to resolve StepExecutor for resource '" + resourceName + "'. Check bean name or class path.",
                "STEP_EXECUTOR_RESOLVE_ERROR", 
                e
            );
        }
    }
}
```

---

## 3. Tenant-Specific Module Enablement Validation

To prevent users from invoking steps related to inactive modules, we intercept step execution inside the State Machine Engine using an Aspect.

```java
@Aspect
@Component
public class TenantModuleValidationAspect {

    private final CachedModuleRegistry moduleRegistry;

    public TenantModuleValidationAspect(CachedModuleRegistry moduleRegistry) {
        this.moduleRegistry = moduleRegistry;
    }

    @Before("execution(* com.core.workflow.engine.StateMachineEngine.executeStep(..)) && args(step, context)")
    public void validateStepModule(StepDefinition step, StepExecutionContext context) throws CoreException {
        String resourceName = step.getResource();
        String tenantId = TenantContext.getCurrentTenant();
        
        // 1. Identify module mapping for this resource
        String moduleName = lookupModuleByResource(resourceName);
        
        // 2. Validate registry
        if (!moduleRegistry.isModuleEnabled(tenantId, moduleName)) {
            throw new CoreException(
                String.format("Execution blocked. Module '%s' is not enabled for tenant '%s'.", moduleName, tenantId),
                "TENANT_MODULE_DISABLED"
            );
        }
    }

    private String lookupModuleByResource(String resourceName) {
        // Core mappings: maps resource executor to owning microservice module
        if (resourceName.startsWith("generate") || resourceName.startsWith("admission")) {
            return "admission-service";
        }
        if (resourceName.startsWith("setupFees") || resourceName.startsWith("verifyInvoice") || resourceName.startsWith("initializePayment")) {
            return "fees-service";
        }
        if (resourceName.startsWith("createLibrary")) {
            return "library-service";
        }
        return "common-core";
    }
}
```

---

## 4. Transactional State Persistence

Execution state is saved at the end of each step. The state machine ensures transactional updates:
1.  **Atomicity**: If a step execution fails, variables are rolled back to the previous successful step state in MongoDB.
2.  **Optimistic Locking**: The state machine document maintains a version field. If another process tries to transition a workflow concurrently, a `ConcurrencyFailureException` is thrown to prevent race conditions.
