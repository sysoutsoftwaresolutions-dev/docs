# Architecture Overview: Dynamic, Multi-Tenant Educational ERP

This document outlines the production-grade architectural design for a dynamic, multi-tenant SaaS Enterprise Resource Planning (ERP) platform designed for educational institutions.

---

## 1. Architectural Vision & Core Objectives

Our vision is a **production-grade, multi-tenant SaaS ERP** that enables multiple independent school systems (tenants) to operate on shared infrastructure with robust data isolation, tenant-aware feature flags, dynamic workflows, and high observability.

### Core Goals:
1.  **Hybrid Cloud Infrastructure**: Leverage NGINX for edge load balancing, containerized application clusters (ECS/EKS/Docker), Redis for distributed caching, MongoDB for document storage, and Apache Kafka for asynchronous event orchestration.
2.  **Robust Tenant Isolation**: Implement context propagation across async boundaries (WebFlux and virtual threads) and support a hybrid data model (shared collections for standard tenants, database-per-tenant for premium tiers).
3.  **GraphQL Federation**: Replace custom schema stitching with industry-standard GraphQL Federation, using a dedicated GraphQL Gateway to federate sub-graphs dynamically.
4.  **Local JWT Validation**: Eliminate network bottlenecks by validating JWT signatures locally at the API Gateway and service levels, fetching claims (tenantId, userId, roles) directly from the token payload.
5.  **Audit & Observability**: Centralize all write actions via a dedicated Audit Service and implement OpenTelemetry, Prometheus, Grafana, and ELK for system-wide tracing and metrics.

---

## 2. System Topology

```mermaid
graph TD
    User[Tenant Users] --> MFE_Shell[UI Portal Shell]
    
    subgraph UI_MFE [UI Micro Apps]
        MFE_Shell --> MFE_Admin[Admin Dashboard]
        MFE_Shell --> MFE_Admission[Admission MFE]
        MFE_Shell --> MFE_Fees[Fees MFE]
        MFE_Shell --> MFE_Parent[Parent Portal MFE]
    end
    
    MFE_Shell -.-> AWS_Gateway[AWS API Gateway]
    AWS_Gateway --> NGINX_LB[NGINX Load Balancer]
    
    subgraph Gateway_Layer [API and GraphQL Gateway]
        NGINX_LB --> REST_Gateway[API Gateway for REST]
        NGINX_LB --> GraphQL_Gateway[Federated GraphQL Gateway]
    end
    
    subgraph Core_Services [SaaS Business Applications]
        REST_Gateway --> Security_Svc[Security Service API]
        GraphQL_Gateway --> Admission_Svc[Admission Service]
        GraphQL_Gateway --> Fees_Svc[Fees Service]
        GraphQL_Gateway --> Notification_Svc[Notification Service]
        GraphQL_Gateway --> Audit_Svc[Audit Service]
        GraphQL_Gateway --> Workflow_Engine[Workflow Engine]
    end
    
    Admission_Svc --> Redis_Cache[Redis Cache]
    Fees_Svc --> Redis_Cache
    
    Admission_Svc --> MongoDB[MongoDB]
    Fees_Svc --> MongoDB
    
    Workflow_Engine --> Kafka[Apache Kafka]
    Notification_Svc --> Kafka
    Audit_Svc --> Kafka
    
    Core_Services -.-> OpenTelemetry[OpenTelemetry Collector]
    OpenTelemetry --> Grafana[Grafana Dashboard]
```

---

## 3. Core Platforms & Integration Points

### A. API Gateway & GraphQL Federation
*   **AWS API Gateway & NGINX**: Handles rate limiting, SSL termination, path-based routing, and passes header variables (`X-Tenant-ID`, `Authorization`).
*   **GraphQL Federation Gateway**: Acts as the single entrance for all GraphQL queries. It uses a schema registry to dynamically resolve federated entity relationships from enabled microservice sub-graphs (e.g., merging a Student entity from Admission with Invoice lists from Fees).

### B. Scalable Database & Cache
*   **MongoDB**: Data storage with multi-tenancy models. Collections use indexes on `tenantId` to guarantee query isolation.
*   **Redis Distributed Cache**: Stores resolved tenant module registries, compiled GraphQL schemas, token verification statuses, and session metadata to prevent repetitive database lookups.

### C. System Infrastructure Services
*   **Audit Service**: Listens to write actions and audit logs across all services via Kafka topics to record full compliance history.
*   **Notification Service**: Handles template-driven SMS, Email, Push, and WhatsApp alerts asynchronously.
*   **Observability Stack**: Incorporates the OpenTelemetry Collector to aggregate traces and JVM metrics from microservices, exporting them to Prometheus/Grafana and ELK for visualization.
