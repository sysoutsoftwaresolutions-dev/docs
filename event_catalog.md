# Apache Kafka Event Catalog

This document defines the schema, topic routing, serialization standards, and publishing contracts for all Kafka events in the ERP ecosystem.

---

## 1. Event Versioning and Serialization Strategy

*   **Serialization Standard**: Apache Avro is utilized for all event payloads to ensure strict schema enforcement, compact binary sizes, and high serialization performance.
*   **Schema Registry**: A Schema Registry cluster (e.g. Apicurio or Confluent) is deployed. Consumers retrieve schemas dynamically, facilitating safe schema upgrades.
*   **Compatibility Policy**: **BACKWARD** compatibility is enforced. Fields can be added only if they declare default values, allowing older consumers to read newer messages safely.
*   **Envelope Pattern**: Every event is wrapped in a common metadata envelope:

```json
{
  "eventId": "String (UUID)",
  "eventType": "String",
  "eventVersion": "String (Semantic Version)",
  "timestamp": "Long (Epoch Millisecond)",
  "tenantId": "String",
  "operatorId": "String (User ID)",
  "payload": "Object"
}
```

---

## 2. Event Specifications

### A. Student Enrollment Flow

#### `StudentCreated`
*   **Topic**: `admission-student-lifecycle`
*   **Producer**: `admission-service`
*   **Consumers**: `fees-service`, `library-service`, `notification-service`
*   **Payload Schema**:
```json
{
  "studentId": "STU_2026_9901",
  "firstName": "John",
  "lastName": "Doe",
  "email": "johndoe@example.com",
  "grade": "10",
  "section": "A",
  "rollNumber": "15"
}
```

---

### B. Financial Processing Flow

#### `InvoiceGenerated`
*   **Topic**: `fees-invoicing`
*   **Producer**: `fees-service`
*   **Consumers**: `notification-service`, `audit-service`
*   **Payload Schema**:
```json
{
  "invoiceId": "inv_50091",
  "studentId": "STU_2026_9901",
  "amount": 2500.00,
  "dueDate": "2026-06-30T00:00:00Z"
}
```

#### `FeePaid`
*   **Topic**: `fees-transactions`
*   **Producer**: `fees-service`
*   **Consumers**: `notification-service`, `audit-service`, `workflow-engine`
*   **Payload Schema**:
```json
{
  "transactionId": "tx_778192",
  "invoiceId": "inv_50091",
  "studentId": "STU_2026_9901",
  "amountPaid": 2500.00,
  "paymentMethod": "STRIPE",
  "settlementStatus": "PAID"
}
```

---

### C. Attendance & Logistics Flow

#### `AttendanceMarked`
*   **Topic**: `attendance-daily-logs`
*   **Producer**: `attendance-service`
*   **Consumers**: `notification-service`, `audit-service`
*   **Payload Schema**:
```json
{
  "attendanceId": "att_stu_2026_9901_2026_06_08",
  "studentId": "STU_2026_9901",
  "date": "2026-06-08",
  "status": "PRESENT",
  "checkInTime": "2026-06-08T08:05:00Z"
}
```

---

### D. System Logging & Audit

#### `AuditEventOccurred`
*   **Topic**: `audit-system-logs`
*   **Producer**: All microservices
*   **Consumers**: `audit-service`
*   **Payload Schema**:
```json
{
  "action": "UPDATE_FEES",
  "module": "fees-service",
  "resourceId": "inv_50091",
  "oldValue": "{ \"status\": \"UNPAID\" }",
  "newValue": "{ \"status\": \"PAID\" }"
}
```

#### `NotificationTriggered`
*   **Topic**: `notification-dispatch-queue`
*   **Producer**: All microservices, `workflow-engine`
*   **Consumers**: `notification-service`
*   **Payload Schema**:
```json
{
  "recipient": "johndoe@example.com",
  "channel": "EMAIL",
  "templateId": "tpl_welcome_email",
  "templateVersion": "3",
  "templateParameters": {
    "firstName": "John",
    "studentId": "STU_2026_9901"
  }
}
```
