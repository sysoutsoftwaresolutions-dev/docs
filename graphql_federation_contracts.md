# GraphQL Federation Contracts

This document specifies the federated contracts, entities, sub-graph extensions, and deprecation policies managed by the centralized GraphQL Federated Gateway.

---

## 1. Gateway Composition

The GraphQL Gateway composes sub-graph schemas using **Apollo Federation v2**. It pulls schemas directly from registered, active downstream services.

### Supergraph Composition Configuration
```yaml
# supergraph-config.yaml
federation_version: =2.0.0
subgraphs:
  admission:
    routing_url: http://admission-service.local:8081/graphql
    schema:
      file: ./admission.graphql
  fees:
    routing_url: http://fees-service.local:8082/graphql
    schema:
      file: ./fees.graphql
  notification:
    routing_url: http://notification-service.local:8083/graphql
    schema:
      file: ./notification.graphql
```

---

## 2. Federated Entity Contracts

Federation enables distinct microservices to extend core types cleanly. The primary federated type in the educational domain is the `Student` entity.

### A. Admission Sub-graph (Owner of Student Entity)
The Admission module defines the primary representation of the student and exposes its key key.

```graphql
# admission.graphql
type Student @key(fields: "id") {
  id: ID!
  firstName: String!
  lastName: String!
  grade: String!
  section: String!
  rollNumber: String!
}

type Query {
  getStudentById(id: ID!): Student
}
```

### B. Fees Sub-graph (Extends Student Entity)
The Fees module references the student entity via its key, declaring the fields it needs from the external sub-graph and adding its own custom fields (such as invoice lists).

```graphql
# fees.graphql
extend type Student @key(fields: "id") {
  id: ID! @external
  invoices: [Invoice!]!
}

type Invoice {
  id: ID!
  amount: Float!
  dueDate: String!
  status: String!
}

type Query {
  getInvoiceDetails(invoiceId: ID!): Invoice
}
```

### C. Notification Sub-graph (Extends Student Entity)
The Notification module extends the student entity to associate communication logs.

```graphql
# notification.graphql
extend type Student @key(fields: "id") {
  id: ID! @external
  communicationLogs: [CommunicationLog!]!
}

type CommunicationLog {
  id: ID!
  channel: String!
  sentTimestamp: String!
  status: String!
}
```

---

## 3. API Versioning & Deprecation Policy

To ensure seamless schema upgrades without breaking existing web and mobile frontends, we enforce a strict deprecation policy.

*   **No Breaking Changes in Schema**: Fields cannot be deleted or renamed in a sub-graph schema. Instead, they are marked as `@deprecated`.
*   **Deprecation Directive**: Provide a description of the replacement field:
    ```graphql
    type Student {
      id: ID!
      fullName: String!
      # Deprecated in favor of separate firstName and lastName fields
      name: String! @deprecated(reason: "Use firstName and lastName fields instead.")
    }
    ```
*   **Sunset Schedule**: Deprecated fields must be monitored via the observability dashboard (Grafana/Prometheus). Once metrics indicate zero invocations over a 30-day window, the field is deleted in the next minor version release.
