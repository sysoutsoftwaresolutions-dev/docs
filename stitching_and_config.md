# Stitching Layer: GraphQL Federation & Distributed Caching

This document defines the transition from custom schema stitching to industry-standard GraphQL Federation and details how Redis is leveraged for distributed configuration caching.

---

## 1. GraphQL Federation Topology

To prevent the Stitching Layer from becoming a performance hotspot and a single point of failure, we utilize **GraphQL Federation**.

*   **Federated Sub-graphs**: Each backend microservice (Admission, Fees, etc.) serves as an independent sub-graph. They declare their own schemas and extend entities owned by other services.
*   **GraphQL Gateway**: An instance of an Apollo Router or a JVM-based Federated Gateway. It reads the sub-graph schemas, composes a unified schema, and distributes queries efficiently to individual downstream services in parallel.

```mermaid
graph TD
    User[Client GraphQL Request] --> Gateway[GraphQL Gateway]
    
    Gateway -->|Subgraph Query| Admission_Svc[Admission Service]
    Gateway -->|Subgraph Query| Fees_Svc[Fees Service]
    
    Admission_Svc -->|Database| MongoDB_Adm[Admission DB]
    Fees_Svc -->|Database| MongoDB_Fees[Fees DB]
```

### Federated Type Extension Example
The Admission Service owns the core `Student` entity:
```graphql
# Admission Service Schema (Sub-graph)
type Student @key(fields: "id") {
  id: ID!
  firstName: String!
  lastName: String!
  grade: String!
}
```

The Fees Service extends this entity to attach invoices without coupling directly to the student's personal details:
```graphql
# Fees Service Schema (Sub-graph)
extend type Student @key(fields: "id") {
  id: ID! @external
  invoices: [Invoice!]!
}

type Invoice {
  id: ID!
  amount: Float!
  status: String!
}
```
The GraphQL Gateway handles this relationship automatically, executing queries in parallel and stitching the returned fields before replying to the client.

---

## 2. Distributed Caching with Redis

A distributed cache is introduced to prevent duplicate lookups, safeguard database thresholds, and accelerate tenant authorization.

### A. Key Caching Scenarios
1.  **Tenant Module Registries**: Active configurations (which modules are enabled for which tenants) are cached in Redis. When the aspect checks whether a feature is active, it hits Redis instead of querying MongoDB.
2.  **User Roles & Scopes Cache**: Active user permissions and session states validated by the `security-service` are cached in Redis with short-term TTLs (Time-to-Live).
3.  **Federated Query Planner Schema**: The compiled schema used by the GraphQL Gateway is cached locally and in Redis, rebuilding only when a sub-graph registers a version update.

### B. Redis Configuration Patterns
*   **Data Structures**: Hash maps for tenant configs (`tenant:school-a:modules`) and strings with expiries for token states (`token:sha256(jwt)`).
*   **Cache Eviction Policy**: `volatile-lru` (least recently used with an expiration set) to ensure session data clears dynamically and prevents memory leaks.
*   **Write-Through / Cache-Aside**: Implement cache-aside for tenant module checks:

```java
@Service
public class CachedModuleRegistry {

    private final RedisTemplate<String, Object> redisTemplate;
    private final TenantModuleRegistryRepository dbRepository;

    public boolean isModuleEnabled(String tenantId, String moduleName) {
        String cacheKey = "tenant:" + tenantId + ":modules";
        Boolean isEnabled = (Boolean) redisTemplate.opsForHash().get(cacheKey, moduleName);
        
        if (isEnabled == null) {
            // Cache miss - retrieve from database
            TenantModuleConfig config = dbRepository.findByTenantIdAndModuleName(tenantId, moduleName);
            isEnabled = config != null && config.isEnabled();
            
            // Cache result in Redis
            redisTemplate.opsForHash().put(cacheKey, moduleName, isEnabled);
            redisTemplate.expire(cacheKey, Duration.ofMinutes(15));
        }
        
        return isEnabled;
    }
}
```
