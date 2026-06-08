# Functional Modules Design & Workflows

This document details the functional specifications, database models, and workflow orchestrations for the core micro-applications within the Educational ERP.

---

## 1. Audit Service (Infrastructure Module)

The Audit Service acts as the central ledger for all modifications and actions performed across the ERP system. It runs asynchronously by consuming events from the Apache Kafka `audit-logs` topic to prevent performance overhead on business microservices.

### MongoDB Collection: `audit_logs`
```json
{
  "_id": "aud_889021",
  "tenantId": "school-a",
  "userId": "usr_99018",
  "action": "UPDATE_FEES", // CREATE, UPDATE, DELETE, LOGIN
  "module": "fees-service",
  "resourceId": "inv_50091",
  "oldValue": "{ \"status\": \"UNPAID\", \"amount\": 2500 }",
  "newValue": "{ \"status\": \"PAID\", \"amount\": 2500 }",
  "timestamp": "2026-06-08T18:30:00Z",
  "ipAddress": "192.168.1.55",
  "userAgent": "Mozilla/5.0..."
}
```

---

## 2. Notification Service (Infrastructure Module)

Handles dynamic template rendering and dispatches emails, SMS messages, push alerts, and WhatsApp notifications. It processes alerts asynchronously by consuming tasks from the `notification-events` Kafka topic.

### MongoDB Collection: `notification_templates`
```json
{
  "_id": "tpl_welcome_email",
  "tenantId": "shared_system", // Global fallback template
  "channel": "EMAIL",
  "subject": "Welcome to your Portal",
  "body": "Hello {{firstName}},\nYour student ID is {{studentId}}. Log in credentials have been sent to your email."
}
```

### MongoDB Collection: `notification_logs`
```json
{
  "_id": "not_log_00912",
  "tenantId": "school-a",
  "recipient": "johndoe@example.com",
  "channel": "EMAIL",
  "templateId": "tpl_welcome_email",
  "status": "SENT", // PENDING, SENT, FAILED
  "attempts": 1,
  "errorMessage": null,
  "timestamp": "2026-06-08T18:31:00Z"
}
```

---

## 3. Student Management Module (Core Module)

The master repository of all student academic and demographic data.

### MongoDB Collection: `student_profiles`
```json
{
  "_id": "STU_2026_9901",
  "tenantId": "school-a",
  "firstName": "John",
  "lastName": "Doe",
  "dateOfBirth": "2010-05-15",
  "grade": "10",
  "section": "A",
  "rollNumber": "15",
  "parentContact": {
    "name": "Robert Doe",
    "email": "robert@example.com",
    "phone": "+1234567890"
  },
  "status": "ACTIVE"
}
```

---

## 4. Staff Management Module (Core Module)

Manages teaching faculty, administration staff, their qualification registries, and active class mappings.

### MongoDB Collection: `staff_profiles`
```json
{
  "_id": "TEA_301",
  "tenantId": "school-a",
  "firstName": "Jane",
  "lastName": "Smith",
  "role": "TEACHER",
  "email": "janesmith@school.edu",
  "phone": "+1987654321",
  "subjectsTaught": ["Mathematics", "Physics"],
  "joiningDate": "2022-08-01",
  "status": "ACTIVE"
}
```

---

## 5. Admission Module

Handles application submission, verification, and roll-number mapping.

### MongoDB Collection: `admission_applications`
```json
{
  "_id": "student_app_1001",
  "tenantId": "school-a",
  "applicantName": "John Doe",
  "gradeApplied": "10",
  "email": "johndoe@example.com",
  "status": "APPROVED",
  "documents": [
    { "type": "TRANSCRIPT", "url": "http://s3.local/doc1.pdf", "verified": true }
  ]
}
```

---

## 6. Fee Payment Module

Orchestrates invoice creation, gateway redirects, and payment reconciliations.

### MongoDB Collection: `fee_invoices`
```json
{
  "_id": "inv_50091",
  "tenantId": "school-a",
  "studentId": "STU_2026_9901",
  "amount": 2500.00,
  "dueDate": "2026-06-30T00:00:00Z",
  "status": "UNPAID",
  "transactions": []
}
```

---

## 7. Attendance, Library & Timetable Modules

Refer to operational collections (`student_attendance`, `library_transactions`, and `class_schedules`). All documents incorporate a `tenantId` field to ensure indexing limits and partition queries.
