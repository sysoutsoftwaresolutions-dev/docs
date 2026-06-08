# Database Schema and Tenant Routing Design

This document details the MongoDB collection structures, database indexing policies, tenant routing abstractions, and data retention/archiving strategies.

---

## 1. Tenant Database Routing Abstraction

To decouple multi-tenant routing from Spring's `MongoTemplate`, we use two interface layers:
1.  **`TenantDatabaseResolver`**: Resolves which database instance or URI a tenant routes to.
2.  **`TenantConnectionProvider`**: Dynamically creates, caches, and returns MongoDB client sessions.

```mermaid
graph TD
    Request[API Request] --> Context[TenantContext Resolved]
    Context --> Router[TenantDatabaseResolver]
    Router --> Provider[TenantConnectionProvider]
    Provider -->|Get Template| RoutingTemplate[TenantRoutingMongoTemplate]
    RoutingTemplate -->|Query| TargetDB[MongoDB Instance]
```

### Routing Interfaces
```java
public interface TenantDatabaseResolver {
    String getDatabaseNameForTenant(String tenantId);
    boolean isDedicatedDatabase(String tenantId);
}

public interface TenantConnectionProvider {
    MongoDatabaseFactory getDatabaseFactoryForTenant(String tenantId);
}
```
Using this abstraction, the database engine remains highly flexible. If the system scales and migrates from MongoDB to a Relational Database (like PostgreSQL), the application layer remains unaffected, needing only a matching JDBC `TenantConnectionProvider` implementation.

---

## 2. Shared Database Indexing Strategy

For standard tier tenants sharing the `shared_educational_erp` database, a tenant-discriminator key (`tenantId`) is appended to all documents.

### Indexing Guidelines
1.  **Compulsory Prefix**: Every single database index MUST start with the `tenantId` field to prevent cross-tenant scan operations.
    *   *Correct*: `db.student_profiles.createIndex({ "tenantId": 1, "status": 1 })`
    *   *Incorrect*: `db.student_profiles.createIndex({ "status": 1 })`
2.  **Unique Constraints**: Unique constraints must incorporate the tenant ID.
    *   *Example*: Compound unique index on student roll numbers: `{ "tenantId": 1, "grade": 1, "section": 1, "rollNumber": 1 }` (unique: true).

---

## 3. Academic Sessions & Examination Schemas

### A. MongoDB Collection: `academic_sessions`
Configures institutional years. Active workflows and transactions validate records against the active session.
```json
{
  "_id": "sess_school_a_2026",
  "tenantId": "school-a",
  "sessionCode": "2026-2027",
  "displayName": "Academic Year 2026-2027",
  "startDate": "2026-06-01T00:00:00Z",
  "endDate": "2027-05-31T00:00:00Z",
  "status": "ACTIVE", // ACTIVE, COMPLETED, PLANNING
  "lastModified": "2026-06-08T18:00:00Z"
}
```

### B. MongoDB Collection: `exam_records`
Manages examination schedules, student marks, grades, and report card compilations.
```json
{
  "_id": "exam_stu_2026_9901_math_term1",
  "tenantId": "school-a",
  "academicSessionId": "sess_school_a_2026",
  "studentId": "STU_2026_9901",
  "examType": "TERM_1", // TERM_1, TERM_2, FINAL
  "subjectCode": "MATH_10",
  "maxMarks": 100,
  "marksObtained": 85.5,
  "grade": "A",
  "remarks": "Excellent mathematical reasoning.",
  "gradedBy": "TEA_301",
  "timestamp": "2026-06-08T18:40:00Z"
}
```

---

## 4. Audit Log Retention & Archiving Strategy

Given that the Audit Service receives log writes for every state machine and database action, the `audit_logs` collection will experience rapid growth. We implement a **Hot/Cold Tiered Storage** architecture.

### Storage Tiers
*   **Hot Tier (MongoDB)**: Keeps records for **1 year** for immediate operational lookups. Supported by an index on `{ "tenantId": 1, "timestamp": -1 }`.
*   **Cold Tier (Compressed Storage)**: Logs older than 1 year are automatically exported and archived.

### Archival Pipeline
```mermaid
graph LR
    Mongo[MongoDB Audit Logs] -->|Daily Cron Job| Exporter[Archival Exporter Service]
    Exporter -->|Archive Export| S3Bucket[AWS S3 Cold Storage]
    Exporter -->|Delete Archive Range| Mongo
```
1.  **Retention Worker**: A scheduled task (running during off-peak hours) queries MongoDB for records older than 365 days:
    `db.audit_logs.find({ "timestamp": { "$lt": ISODate("one-year-ago") } })`
2.  **Archiving**: The worker chunks the logs, serializes them to compressed JSON GZIP files partitioned by tenant and date, and uploads them to a secure AWS S3 bucket configured with lifecycle rules (automatically moving files to Glacier Deep Archive after 90 days).
3.  **Purging**: Upon receiving a successful upload confirmation from S3, the worker executes a range delete query in MongoDB to free database disk space.
