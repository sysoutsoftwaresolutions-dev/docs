# Security Architecture

This document defines the security architecture, token design, authorization policies, and integration contracts for the standalone `security-service`.

---

## 1. Authentication Strategy

The `security-service` serves as the centralized Identity Provider (IdP) for the ERP platform.

*   **Authentication Options**:
    *   Standard Username and Password (passwords hashed using `BCryptPasswordEncoder` with strength 12).
    *   OAuth2 / OpenID Connect (OIDC) federation for Single Sign-On (SSO) with institutional providers (such as Google Workspace or Microsoft Azure AD).
*   **Token Handshake**:
    *   Upon successful authentication, the `security-service` issues a pair of tokens: an access token (JWT) and a refresh token (stored in Redis with a 7-day TTL).

---

## 2. JWT Access Token Design

The JWT contains the user identity, tenant association, and granular authorization scopes. This enables stateless, local verification across services.

### JWT Header
```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "sec-public-key-2026-v1"
}
```

### JWT Payload
```json
{
  "iss": "security-service",
  "sub": "usr_99018",
  "aud": "educational-erp-services",
  "exp": 1780876800,
  "iat": 1780873200,
  "tenantId": "school-a",
  "username": "johndoe@school-a.edu",
  "roles": [
    "ROLE_REGISTRAR",
    "ROLE_STAFF"
  ],
  "permissions": [
    "admission:write",
    "admission:approve",
    "student:read",
    "student:write"
  ]
}
```

---

## 3. Authorization (RBAC and ABAC)

We implement a dual-layer Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) mechanism:

1.  **RBAC (Global Scopes)**: Checked by service aspects at execution boundaries. For example, `@SecuredWorkflow("ROLE_REGISTRAR")`.
2.  **ABAC (Tenant Context)**: Validates that the user is attempting to read/write resources belonging to their authorized `tenantId`. This is enforced automatically in the database queries.

### Default System Roles and Permissions
| Role | Scopes / Permissions |
| :--- | :--- |
| **ROLE_SUPERADMIN** | `tenant:create`, `tenant:write`, `module:enable`, `global:read` |
| **ROLE_ADMIN** | `user:write`, `settings:write`, `module:read`, `audit:read` |
| **ROLE_REGISTRAR** | `admission:write`, `admission:approve`, `student:write`, `academic:write` |
| **ROLE_FINANCE** | `fees:write`, `fees:refund`, `invoice:create`, `report:read` |
| **ROLE_STAFF** | `attendance:write`, `exam:write`, `timetable:read` |
| **ROLE_STUDENT** | `timetable:read`, `fees:read`, `attendance:read`, `library:read` |
| **ROLE_PARENT** | `student:read`, `fees:read`, `fees:write`, `attendance:read` |

---

## 4. Local Token Verification Flow

Downstream microservices verify tokens completely offline, utilizing a public key (JSON Web Key Set - JWKS) exposed by the security service.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Tenant Client
    participant Service as Business Service
    participant Cache as Redis Cache
    participant SecSvc as Security Service

    Client->>Service: API Call with JWT Token
    Note over Service: Extract token signature and kid
    Service->>Cache: Lookup public key for kid
    alt Cache Hit
        Cache-->>Service: Public Key PEM
    else Cache Miss
        Service->>SecSvc: GET /api/security/v1/jwks
        SecSvc-->>Service: JWK Set
        Service->>Cache: Store Public Key (TTL 24h)
    end
    Note over Service: Verify JWT signature locally
    Note over Service: Confirm tenantId matches request header
    Note over Service: Assert required role is in JWT claims
    Service-->>Client: Processed API Response
```
By utilizing JWKS caching, the service eliminates thousands of network validation roundtrips, reducing API Gateway latency and preserving resource thresholds.
