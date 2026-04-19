# API Contract
## Real-Time Evidence-Based School Performance & Decision Support System

> **Version:** 1.0
> **Base URL:** `/api/v1`
> **Auth:** Bearer token (JWT) in `Authorization` header for all protected endpoints
> **Content-Type:** `application/json` for all requests and responses
> **Timestamps:** All timestamps returned in ISO 8601 UTC format

---

## Global Response Conventions

### Success Envelope
```json
{
  "data": { ... },
  "meta": {
    "requestId": "uuid",
    "timestamp": "2025-05-14T09:32:00Z"
  }
}
```

### Error Envelope
```json
{
  "error": {
    "code": "LESSON_NOT_IN_TIMETABLE",
    "message": "The lesson slot does not exist in the active timetable for this term.",
    "field": "timetableSlotId",
    "requestId": "uuid"
  }
}
```

### Pagination (for list endpoints)
```json
{
  "data": [ ... ],
  "meta": {
    "page": 1,
    "pageSize": 50,
    "totalCount": 312,
    "totalPages": 7,
    "requestId": "uuid"
  }
}
```

### Standard HTTP Status Codes Used

| Code | Meaning |
|---|---|
| 200 | Success (read, update) |
| 201 | Created |
| 202 | Accepted (async job started) |
| 400 | Bad request (validation error) |
| 401 | Unauthenticated (missing or expired token) |
| 403 | Forbidden (authenticated but insufficient role) |
| 404 | Not found |
| 409 | Conflict (duplicate resource) |
| 422 | Unprocessable entity (business rule violation) |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

## DOMAIN 1 — Authentication

---

### POST /auth/login
**Auth:** None (public)

**Request:**
```json
{
  "email": "string",
  "password": "string",
  "schoolId": "uuid"
}
```

**Response 200:**
```json
{
  "accessToken": "string (JWT)",
  "refreshToken": "string",
  "expiresIn": 3600,
  "user": {
    "id": "uuid",
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "activeRoles": ["TEACHER", "HOD"],
    "defaultView": "hod",
    "schoolId": "uuid"
  }
}
```

**Errors:** `AUTH_INVALID_CREDENTIALS`, `AUTH_ACCOUNT_INACTIVE`, `AUTH_SCHOOL_NOT_FOUND`

---

### POST /auth/refresh
**Auth:** None (uses refresh token in body)

**Request:**
```json
{
  "refreshToken": "string"
}
```

**Response 200:**
```json
{
  "accessToken": "string (JWT)",
  "expiresIn": 3600
}
```

**Errors:** `AUTH_REFRESH_TOKEN_INVALID`, `AUTH_REFRESH_TOKEN_EXPIRED`, `AUTH_TOKEN_REVOKED`

---

### POST /auth/logout
**Auth:** Required

**Request:**
```json
{
  "refreshToken": "string"
}
```

**Response 200:**
```json
{ "message": "Logged out successfully" }
```

---

### POST /auth/switch-view
**Auth:** Required — role: `PRINCIPAL` or `ADMIN`

**Request:**
```json
{
  "view": "admin | principal"
}
```

**Response 200:**
```json
{
  "accessToken": "string (new JWT with updated activeView claim)",
  "expiresIn": 3600
}
```

---

### POST /auth/change-password
**Auth:** Required

**Request:**
```json
{
  "currentPassword": "string",
  "newPassword": "string"
}
```

**Response 200:** `{ "message": "Password changed successfully" }`

**Errors:** `AUTH_WRONG_CURRENT_PASSWORD`, `PASSWORD_TOO_WEAK`

---

### POST /auth/reset-password/request
**Auth:** None

**Request:** `{ "email": "string", "schoolId": "uuid" }`
**Response 200:** `{ "message": "Reset email sent if account exists" }` *(always 200 — no user enumeration)*

---

### POST /auth/reset-password/confirm
**Auth:** None

**Request:** `{ "token": "string", "newPassword": "string" }`
**Response 200:** `{ "message": "Password reset successful" }`
**Errors:** `AUTH_RESET_TOKEN_INVALID`, `AUTH_RESET_TOKEN_EXPIRED`

---

## DOMAIN 2 — Users & Roles

---

### POST /users
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phoneNumber": "string (optional)",
  "initialRole": {
    "role": "TEACHER | CLASS_TEACHER | HOD | ...",
    "departmentId": "uuid (if HOD)",
    "streamId": "uuid (if CLASS_TEACHER)",
    "staffDomain": "string (if ADMIN_STAFF)",
    "validFrom": "date"
  }
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "isActive": true,
  "createdAt": "timestamp"
}
```

**Errors:** `USER_EMAIL_TAKEN`, `ROLE_DEPARTMENT_REQUIRED`, `ROLE_STREAM_REQUIRED`, `ROLE_DOMAIN_REQUIRED`

---

### GET /users
**Auth Required — Role:** `ADMIN`, `DEPUTY_PRINCIPAL`

**Query params:** `?role=TEACHER&isActive=true&departmentId=uuid&page=1&pageSize=50`

**Response 200:** Paginated list of users with their active roles.

---

### GET /users/{id}
**Auth Required — Role:** Own ID (any role) | `ADMIN`, `DEPUTY_PRINCIPAL` (any ID)

**Response 200:**
```json
{
  "id": "uuid",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "phoneNumber": "string",
  "isActive": true,
  "lastLoginAt": "timestamp",
  "activeRoles": [
    {
      "id": "uuid",
      "role": "HOD",
      "departmentId": "uuid",
      "departmentName": "Sciences",
      "validFrom": "date",
      "validTo": null
    }
  ]
}
```

---

### PATCH /users/{id}
**Auth Required — Role:** `ADMIN` (any), SELF (own name/phone only)

**Request:** `{ "firstName": "string", "lastName": "string", "phoneNumber": "string", "isActive": true }`
**Response 200:** Updated user object

---

### POST /users/{id}/roles
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "role": "HOD",
  "departmentId": "uuid",
  "streamId": null,
  "staffDomain": null,
  "validFrom": "date",
  "validTo": null
}
```

**Response 201:** New UserRole object
**Errors:** `ROLE_DEPARTMENT_REQUIRED`, `DEPARTMENT_HOD_ALREADY_ASSIGNED`, `STREAM_CLASS_TEACHER_ALREADY_ASSIGNED`

---

### PATCH /users/{id}/roles/{roleId}
**Auth Required — Role:** `ADMIN`

**Request:** `{ "validTo": "date" }` *(removes role by setting end date)*
**Response 200:** Updated UserRole object

---

## DOMAIN 3 — School Structure

---

### POST /school/departments
**Auth Required — Role:** `ADMIN`

**Request:** `{ "name": "string", "code": "string" }`
**Response 201:** Department object

---

### POST /school/classes
**Auth Required — Role:** `ADMIN`

**Request:** `{ "form": 3, "year": 2025 }`
**Response 201:** AcademicClass object

---

### POST /school/streams
**Auth Required — Role:** `ADMIN`

**Request:** `{ "academicClassId": "uuid", "name": "East", "studentCapacity": 45 }`
**Response 201:** Stream object

---

### POST /school/subjects
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "name": "Biology",
  "code": "BIO",
  "departmentId": "uuid",
  "type": "COMPULSORY",
  "difficultyWeight": 1.10,
  "requiresLab": true
}
```
**Response 201:** Subject object

---

### POST /school/subject-groups
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "subjectId": "uuid",
  "termId": "uuid",
  "name": "Biology Group A",
  "streamIds": ["uuid1", "uuid2"],
  "maxSize": 40
}
```
**Response 201:** SubjectGroup object

---

### POST /school/teaching-assignments
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "teacherId": "uuid",
  "subjectGroupId": "uuid",
  "termId": "uuid",
  "validFrom": "date"
}
```
**Response 201:** TeachingAssignment object

---

### PATCH /school/teaching-assignments/{id}
**Auth Required — Role:** `ADMIN`

**Request:** `{ "validTo": "date" }` *(close out an assignment on mid-term change)*
**Response 200:** Updated TeachingAssignment

---

### GET /school/structure
**Auth Required — Role:** `ADMIN`, `PRINCIPAL`, `DEPUTY_PRINCIPAL`, `HOD`

**Response 200:** Full school structure (classes → streams → subject groups → teaching assignments)

---

### POST /school/events
**Auth Required — Role:** `ADMIN`

**Request:**
```json
{
  "name": "National Schools Games",
  "type": "GAMES_DAY",
  "dateStart": "date",
  "dateEnd": "date",
  "affectedStreamIds": ["uuid1", "uuid2"],
  "termId": "uuid"
}
```
**Response 201:** SchoolEvent object

---

### GET /school/events
**Auth Required — Role:** All roles

**Query params:** `?termId=uuid&month=2025-05`
**Response 200:** List of SchoolEvent objects

---

## DOMAIN 4 — Timetable

---

### POST /timetable/config
**Auth Required — Role:** `ADMIN`

**Request:** Full SchedulingConfig object
**Response 201:** Config with id

---

### POST /timetable/config/{id}/breaks
**Request:** ScheduledBreak object (without configId)
**Response 201:** Break object

---

### POST /timetable/config/{id}/frequencies
**Request:** SubjectFrequency object
**Response 201:** Frequency object

---

### POST /timetable/generate
**Auth Required — Role:** `ADMIN`

**Request:** `{ "termId": "uuid", "configId": "uuid", "regenerate": false }`

**Response 202:**
```json
{
  "jobId": "uuid",
  "estimatedSeconds": 20,
  "statusUrl": "/api/v1/timetable/generate-jobs/uuid"
}
```

---

### GET /timetable/generate-jobs/{jobId}
**Auth Required — Role:** `ADMIN`

**Response (in progress):** `{ "status": "RUNNING", "progress": 45 }`

**Response (complete):**
```json
{
  "status": "COMPLETE",
  "versionId": "uuid",
  "versionNumber": 1,
  "slotsCreated": 312,
  "conflicts": [
    {
      "type": "UNMET_FREQUENCY",
      "subjectId": "uuid",
      "streamId": "uuid",
      "requiredPerWeek": 6,
      "scheduledPerWeek": 5,
      "message": "Could not place 1 slot — no valid time found."
    }
  ]
}
```

---

### GET /timetable/versions
**Auth Required — Role:** `ADMIN`
**Query:** `?termId=uuid`
**Response 200:** List of TimetableVersion objects

---

### POST /timetable/versions/{id}/publish
**Auth Required — Role:** `ADMIN`
**Response 200:** Published TimetableVersion

---

### GET /timetable/slots
**Auth Required — Role:** All roles (scoped by token)

**Query:** `?teacherId=uuid&streamId=uuid&dayOfWeek=1&versionId=uuid`
**Response 200:** List of TimetableSlot objects with enriched data (subject name, class name)

---

### PATCH /timetable/slots/{id}/move
**Auth Required — Role:** `ADMIN`

**Request:** `{ "dayOfWeek": 3, "startTime": "10:20", "endTime": "11:00" }`

**Response 200 (success):**
```json
{
  "success": true,
  "slot": { ...updated slot... }
}
```

**Response 422 (conflict):**
```json
{
  "success": false,
  "conflicts": [
    {
      "type": "TEACHER_DOUBLE_BOOKED",
      "teacherId": "uuid",
      "teacherName": "Mr. Kamau",
      "conflictingSlotId": "uuid"
    }
  ]
}
```

---

### GET /timetable/download/teacher/{teacherId}
**Auth Required — Role:** TEACHER (own), HOD (dept), `ADMIN`, `DEPUTY_PRINCIPAL`

**Query:** `?format=pdf|csv&versionId=uuid`
**Response:** File download (PDF or CSV)

---

### GET /timetable/download/stream/{streamId}
**Auth Required — Role:** `CLASS_TEACHER` (own stream), `HOD`, `ADMIN`

**Response:** PDF file download

---

## DOMAIN 5 — Lesson Logging

---

### POST /lessons
**Auth Required — Role:** `TEACHER`

**Request:**
```json
{
  "timetableSlotId": "uuid",
  "lessonDate": "date",
  "status": "CONDUCTED",
  "topicCovered": "Quadratic equations — factorisation method",
  "startDelayMinutes": 0,
  "assignmentGiven": true,
  "reasonCode": null,
  "absentReasonNote": null,
  "deviceTimestamp": "timestamp (for offline entries)"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "status": "CONDUCTED",
  "hodValidationStatus": "PENDING",
  "assignmentCreated": true,
  "assignmentId": "uuid",
  "consistencyFlags": [],
  "warnings": []
}
```

**Errors:** `LESSON_NOT_IN_TIMETABLE`, `LESSON_NOT_YOUR_SLOT`, `LESSON_ALREADY_LOGGED`, `LESSON_TOO_LATE_TO_LOG`, `LESSON_OUTSIDE_TERM`, `REASON_CODE_REQUIRED`, `TOPIC_REQUIRED_FOR_CONDUCTED`, `LESSON_TOD_RECORD_REQUIRED`, `LESSON_ABSENCE_RECORD_REQUIRED`

---

### GET /lessons
**Auth Required — Role:** TEACHER (own), HOD (dept), DEPUTY (all), ADMIN (all)

**Query:** `?teacherId=uuid&date=date&termId=uuid&hodValidationStatus=PENDING&page=1`

**Response 200:** Paginated list of Lesson objects with enriched data (subject name, stream name)

---

### GET /lessons/{id}
**Auth Required:** Role-scoped access
**Response 200:** Full Lesson object with all related data

---

### PATCH /lessons/{id}
**Auth Required — Role:** `TEACHER` (own, within 48h, before HOD approval)

**Request:** `{ "topicCovered": "string", "startDelayMinutes": 5 }`
**Response 200:** Updated Lesson object
**Errors:** `LESSON_IMMUTABLE`, `LESSON_EDIT_WINDOW_EXPIRED`

---

### GET /lessons/pending-validation
**Auth Required — Role:** `HOD`

**Query:** `?deptId=uuid&weekOf=date`

**Response 200:**
```json
{
  "pendingCount": 14,
  "lessons": [
    {
      "id": "uuid",
      "teacherName": "Ms. Wanjiku",
      "subject": "Chemistry",
      "stream": "Form 4 East",
      "lessonDate": "date",
      "status": "CONDUCTED",
      "topicCovered": "string",
      "consistencyFlags": ["LATE_ARRIVAL_NOTED"],
      "hodValidationStatus": "PENDING"
    }
  ]
}
```

---

### PATCH /lessons/{id}/validate
**Auth Required — Role:** `HOD` (own dept only) | `DEPUTY_PRINCIPAL` (override)

**Request:**
```json
{
  "action": "APPROVE | FLAG | REJECT",
  "note": "string (required for FLAG and REJECT)"
}
```

**Response 200:**
```json
{
  "id": "uuid",
  "hodValidationStatus": "APPROVED",
  "isImmutable": true,
  "hodValidatedAt": "timestamp"
}
```

**Errors:** `LESSON_NOT_IN_DEPT`, `HOD_NOTE_REQUIRED`

---

### POST /lesson-swaps
**Auth Required — Role:** `TEACHER`, `HOD`, `ADMIN`

**Request:**
```json
{
  "originalTeacherId": "uuid",
  "coveringTeacherId": "uuid",
  "date": "date",
  "reason": "string",
  "compensationPlanned": false
}
```
**Response 201:** LessonSwap object

---

### PATCH /lesson-swaps/{id}/approve
**Auth Required — Role:** `HOD`
**Response 200:** Approved LessonSwap

---

### POST /tod-assignments
**Auth Required — Role:** `ADMIN`, `HOD`

**Request:** `{ "teacherId": "uuid", "date": "date" }`
**Response 201:** TodAssignment object
**Errors:** `DATE_IN_PAST_REQUIRES_HOD` (if date is retroactive and caller is not HOD+)

---

### POST /absence-records
**Auth Required — Role:** `ADMIN`, `DEPUTY_PRINCIPAL`

**Request:**
```json
{
  "teacherId": "uuid",
  "startDate": "date",
  "endDate": "date",
  "type": "MEDICAL",
  "evidenceRef": "MedCert-2025-047",
  "notes": "string"
}
```
**Response 201:** AbsenceRecord object

---

### POST /meetings
**Auth Required — Role:** `HOD`

**Request:**
```json
{
  "departmentId": "uuid",
  "meetingDate": "date",
  "startTime": "09:00",
  "endTime": "10:00",
  "attendeeIds": ["uuid1", "uuid2"],
  "agenda": "string"
}
```
**Response 201:** MeetingRecord object

---

## DOMAIN 6 — Assignments & Assessments

---

### GET /assignments
**Auth Required:** TEACHER (own), HOD (dept), DEPUTY (all)

**Query:** `?teacherId=uuid&termId=uuid&unmarkedOnly=true&page=1`

**Response 200:** Paginated Assignment list

---

### PATCH /assignments/{id}/marked
**Auth Required — Role:** `TEACHER` (own)

**Request:**
```json
{
  "markedAt": "date",
  "submissionRate": 87.5,
  "notes": "string"
}
```
**Response 200:** Updated Assignment object

**Errors:** `ASSIGNMENT_NOT_YOURS`, `MARKED_DATE_BEFORE_GIVEN`

---

### POST /assessments
**Auth Required — Role:** `TEACHER`

**Request:**
```json
{
  "subjectGroupId": "uuid",
  "termId": "uuid",
  "type": "CAT",
  "conductedAt": "date",
  "classAverage": 62.5,
  "highScore": 89.0,
  "lowScore": 28.0,
  "studentCount": 42
}
```

**Response 201:** Assessment object

**Errors:** `ASSESSMENT_NOT_YOUR_CLASS`, `SCORE_OUT_OF_RANGE`, `CONDUCTED_DATE_IN_FUTURE`

---

### GET /assessments
**Auth Required:** TEACHER (own), HOD (dept), DEPUTY (all)

**Query:** `?teacherId=uuid&subjectGroupId=uuid&termId=uuid`
**Response 200:** Assessment list with trend data

---

## DOMAIN 7 — Attendance

---

### POST /attendance/teacher
**Auth Required — Role:** `ADMIN`, `HOD`, `TEACHER` (own only for self)

**Request:**
```json
{
  "teacherId": "uuid",
  "date": "date",
  "status": "PRESENT | ABSENT | LATE | EXCUSED",
  "arrivalTime": "08:05",
  "reasonCode": "string",
  "notes": "string"
}
```
**Response 201:** TeacherAttendance object
**Errors:** `ATTENDANCE_ALREADY_RECORDED`, `FUTURE_DATE_NOT_ALLOWED`, `ARRIVAL_TIME_REQUIRED_FOR_LATE`

---

### GET /attendance/teacher
**Auth Required:** TEACHER (own), HOD (dept), DEPUTY/ADMIN (all)

**Query:** `?teacherId=uuid&date=date&termId=uuid&status=ABSENT`
**Response 200:** Attendance record list

---

### POST /attendance/staff
**Auth Required — Role:** `ADMIN`

**Request:** `{ "staffMemberId": "uuid", "date": "date", "shiftStatus": "COMPLETED", "notes": "string" }`
**Response 201:** StaffAttendance object

---

### GET /attendance/school-today
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `PRINCIPAL`, `ADMIN`, `HOD`

**Response 200:**
```json
{
  "date": "date",
  "teaching": {
    "total": 45,
    "present": 38,
    "absent": 4,
    "late": 3,
    "excused": 0,
    "notRecorded": 0
  },
  "nonTeaching": {
    "total": 22,
    "present": 18,
    "absent": 4
  }
}
```

---

## DOMAIN 8 — Scoring & Analytics

---

### GET /scores/teacher/{teacherId}
**Auth Required:** TEACHER (own), HOD (dept), DEPUTY/ADMIN (all)

**Response 200:**
```json
{
  "teacherId": "uuid",
  "teacherName": "string",
  "termId": "uuid",
  "windowStart": "date",
  "windowEnd": "date",
  "scores": {
    "attendance": 91.00,
    "lessonDelivery": 86.25,
    "assessmentDiscipline": 72.00,
    "studentImprovement": 58.40,
    "composite": 76.59,
    "consistencyIndex": 0.9340
  },
  "trend": "UP | DOWN | STABLE",
  "activeFlags": [ ...ScoreFlag objects... ],
  "partialDataWarning": false,
  "calculatedAt": "timestamp"
}
```

---

### GET /scores/teacher/{teacherId}/history
**Auth Required:** TEACHER (own), HOD, DEPUTY, ADMIN

**Query:** `?termId=uuid&weeks=8`

**Response 200:**
```json
{
  "teacherId": "uuid",
  "snapshots": [
    {
      "weekNumber": 18,
      "weekEndingDate": "date",
      "compositeScore": 78.5,
      "attendanceScore": 100,
      "deliveryScore": 83.3,
      "disciplineScore": 75.0,
      "improvementScore": 62.1
    }
  ]
}
```

---

### GET /scores/teacher/{teacherId}/evidence
**Auth Required:** HOD (dept), DEPUTY_PRINCIPAL, ADMIN

**Query:** `?termId=uuid&type=MISSED_LESSON`

**Response 200:** Paginated EvidenceEntry list

---

### GET /scores/department/{deptId}
**Auth Required — Role:** `HOD` (own dept), `DEPUTY_PRINCIPAL`, `ADMIN`

**Response 200:**
```json
{
  "departmentId": "uuid",
  "departmentName": "Sciences",
  "teacherCount": 8,
  "averageCompositeScore": 74.3,
  "lowestScore": { "teacherName": "string", "score": 58.1 },
  "highestScore": { "teacherName": "string", "score": 91.2 },
  "activeFlags": 3,
  "lessonDeliveryRate": 0.882
}
```

---

### GET /scores/school
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `PRINCIPAL`, `ADMIN`

**Query:** `?termId=uuid`

**Response 200:**
```json
{
  "schoolId": "uuid",
  "termId": "uuid",
  "teacherCount": 45,
  "averageCompositeScore": 72.8,
  "lessonDeliveryRate": 0.871,
  "activeFlags": 12,
  "departmentSummaries": [ ...per dept... ],
  "generatedAt": "timestamp"
}
```

---

### GET /flags/teacher/{teacherId}
**Auth Required:** TEACHER (own, active only), HOD, DEPUTY, ADMIN

**Query:** `?status=ACTIVE`
**Response 200:** List of ScoreFlag objects

---

### PATCH /flags/{id}/dismiss
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `ADMIN`

**Request:** `{ "note": "string (required for STUDENT_DECLINE and TIMETABLE_MISMATCH)" }`
**Response 200:** Updated ScoreFlag

---

### POST /scores/recalculate/{teacherId}
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `ADMIN`

**Response 202:** `{ "jobId": "uuid", "statusUrl": "string" }`

---

## DOMAIN 9 — Operations

---

### POST /operations/log
**Auth Required — Role:** `ADMIN_STAFF` (own domain only), `ADMIN`

**Request:**
```json
{
  "domain": "FOOD",
  "date": "date",
  "status": "GREEN",
  "notes": "string",
  "metrics": {
    "mealsServedBreakfast": true,
    "mealsServedLunch": true,
    "mealsServedDinner": false,
    "stockDaysRemaining": 9,
    "stockConsumedToday": 43
  }
}
```
**Response 201:** OperationsLog object
**Errors:** `OPERATIONS_WRONG_DOMAIN`, `LOG_ALREADY_EXISTS_FOR_DATE`

---

### GET /operations/log
**Auth Required — Role:** `ADMIN_STAFF` (own domain), `ADMIN`, `PRINCIPAL`, `DEPUTY_PRINCIPAL`

**Query:** `?domain=FOOD&dateFrom=date&dateTo=date`
**Response 200:** Paginated list of OperationsLog

---

### GET /operations/status-today
**Auth Required — Role:** `PRINCIPAL`, `ADMIN`, `DEPUTY_PRINCIPAL`

**Response 200:**
```json
{
  "date": "date",
  "statuses": {
    "FOOD": {
      "status": "GREEN",
      "summary": "11 days of stock remaining",
      "metrics": { "stockDaysRemaining": 11 }
    },
    "LAB": {
      "status": "YELLOW",
      "summary": "2 chemicals low",
      "metrics": { "chemicalsLow": ["HCl", "NaOH"] }
    },
    "TRANSPORT": { "status": "GREEN", "summary": "Both routes completed" },
    "SECURITY": { "status": "GREEN", "summary": "No incidents" },
    "FINANCE": { "status": "RED", "summary": "Reconciliation 3 days overdue" }
  }
}
```

---

### GET /operations/forecast/food
**Auth Required — Role:** `ADMIN`, `PRINCIPAL`, `ADMIN_STAFF (domain=KITCHEN)`

**Response 200:**
```json
{
  "currentStockDays": 9,
  "dailyConsumptionRate": {
    "average7Day": 43.2,
    "average4Week": 41.8,
    "unit": "kg"
  },
  "forecastRunoutDate": "date",
  "recommendRestockBy": "date",
  "trend": "STABLE | INCREASING | DECREASING",
  "alertLevel": "GREEN"
}
```

---

### GET /operations/forecast/lab
**Auth Required — Role:** `ADMIN`, `PRINCIPAL`, `ADMIN_STAFF (domain=LABS)`

**Response 200:**
```json
{
  "chemicals": [
    {
      "name": "Hydrochloric Acid (HCl)",
      "currentStock": 0.8,
      "unit": "litres",
      "weeklyUsageRate": 0.3,
      "runwayDays": 18,
      "reorderThreshold": 1.0,
      "alertLevel": "YELLOW",
      "nextScheduledPractical": {
        "date": "date",
        "subjectGroup": "Form 4 East — Chemistry",
        "estimatedUsage": 0.25
      }
    }
  ],
  "equipment": [
    {
      "name": "Compound Microscope",
      "totalUnits": 15,
      "serviceable": 13,
      "underRepair": 2,
      "availabilityRate": 0.867
    }
  ]
}
```

---

### POST /operations/lab/usage
**Auth Required — Role:** `ADMIN_STAFF (domain=LABS)`, `ADMIN`

**Request:**
```json
{
  "date": "date",
  "subjectGroupId": "uuid",
  "chemicalsUsed": [
    { "name": "HCl", "quantity": 0.25, "unit": "litres" }
  ],
  "equipmentIssues": ["Microscope #4 cracked lens"]
}
```
**Response 201:** Usage record

---

## DOMAIN 10 — Reports & Exports

---

### GET /reports/teacher/{teacherId}/appraisal
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `ADMIN`

**Query:** `?termId=uuid`

**Response 200:**
```json
{
  "teacher": { "id": "uuid", "name": "string", "staffNumber": "string", "department": "string" },
  "term": { "id": "uuid", "name": "string" },
  "scores": { ...composite and all dimensions... },
  "consistency": 0.9120,
  "evidenceLog": [
    {
      "date": "date",
      "type": "MISSED_LESSON",
      "detail": "Form 3A - Mathematics - Monday 10 May. No lesson logged. HOD: UNEXPLAINED.",
      "validatedBy": "HOD Name"
    }
  ],
  "flags": [ ...all flags this term... ],
  "summary": {
    "lessonsScheduled": 120,
    "lessonsConducted": 104,
    "lessonsMissedUnexplained": 8,
    "assignmentsGiven": 22,
    "assignmentsOnTime": 18,
    "assessmentsEntered": 6
  },
  "generatedAt": "timestamp"
}
```

---

### GET /reports/teacher/{teacherId}/appraisal/pdf
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `ADMIN`

**Query:** `?termId=uuid`
**Response:** PDF file download (Content-Type: application/pdf)

---

### GET /reports/department/{deptId}/summary
**Auth Required — Role:** `HOD` (own), `DEPUTY_PRINCIPAL`, `ADMIN`

**Query:** `?termId=uuid&format=json|csv`
**Response:** Department performance summary

---

### GET /reports/school/term-summary
**Auth Required — Role:** `DEPUTY_PRINCIPAL`, `PRINCIPAL`, `ADMIN`

**Query:** `?termId=uuid`
**Response:** Full school term-end performance summary

---

## DOMAIN 11 — Dashboards

---

### GET /dashboard/teacher
**Auth Required — Role:** `TEACHER`
**Source:** Redis first, fallback to PostgreSQL

**Response 200:**
```json
{
  "today": {
    "lessonsScheduled": 5,
    "lessonsConducted": 4,
    "lessonsMissed": 0,
    "lessonsPending": 1
  },
  "thisWeek": {
    "lessonsScheduled": 22,
    "lessonsConducted": 19,
    "deliveryRate": 0.864
  },
  "score": {
    "composite": 76.5,
    "trend": "UP",
    "consistencyIndex": 0.9210
  },
  "pendingAssignments": [
    {
      "id": "uuid",
      "subject": "Mathematics",
      "class": "Form 3 East",
      "givenAt": "date",
      "expectedBy": "date",
      "daysOverdue": 2
    }
  ],
  "todaySlots": [
    {
      "slotId": "uuid",
      "time": "08:40 - 09:20",
      "subject": "Mathematics",
      "stream": "Form 3 East",
      "logged": false
    }
  ],
  "activeFlags": []
}
```

---

### GET /dashboard/hod
**Auth Required — Role:** `HOD`
**Source:** Redis + PostgreSQL

**Response 200:**
```json
{
  "departmentId": "uuid",
  "departmentName": "Sciences",
  "today": {
    "staffPresent": 6,
    "staffAbsent": 1,
    "staffLate": 0,
    "lessonsScheduled": 28,
    "lessonsConducted": 24
  },
  "pendingValidations": 11,
  "teachers": [
    {
      "teacherId": "uuid",
      "name": "string",
      "compositeScore": 74.2,
      "attendanceToday": "PRESENT",
      "activeFlags": 1,
      "deliveryRateThisWeek": 0.833
    }
  ],
  "syllabusProgress": [
    {
      "subject": "Chemistry",
      "form": 4,
      "stream": "East",
      "progressPercent": 62
    }
  ]
}
```

---

### GET /dashboard/deputy
**Auth Required — Role:** `DEPUTY_PRINCIPAL`
**Source:** Redis + PostgreSQL

**Response 200:**
```json
{
  "schoolId": "uuid",
  "today": {
    "teachingStaff": { "present": 42, "absent": 3, "late": 2 },
    "nonTeachingStaff": { "present": 18, "absent": 2 }
  },
  "thisWeek": {
    "schoolLessonDeliveryRate": 0.872,
    "flagsRaised": 5,
    "flagsDismissed": 2
  },
  "activeFlags": [ ...top 10 active flags... ],
  "bottomPerformers": [
    {
      "teacherId": "uuid",
      "name": "string",
      "compositeScore": 54.3,
      "primaryFlag": "MISSED_LESSONS_HIGH"
    }
  ],
  "departmentSummaries": [ ...one per dept... ]
}
```

---

### GET /dashboard/principal
**Auth Required — Role:** `PRINCIPAL`
**Source:** Redis (designed for < 100ms response)

**Response 200:**
```json
{
  "schoolId": "uuid",
  "generatedAt": "timestamp",
  "today": {
    "date": "date",
    "staff": { "present": 42, "absent": 3, "late": 2, "total": 47 },
    "students": { "present": 687, "absent": 44, "total": 731 },
    "lessons": { "scheduled": 56, "conducted": 48, "missed": 8 },
    "syllabusAveragePercent": 62
  },
  "operations": {
    "FOOD": { "status": "GREEN", "summary": "11 days remaining" },
    "LAB": { "status": "YELLOW", "summary": "2 chemicals low" },
    "TRANSPORT": { "status": "GREEN", "summary": "Both routes completed" },
    "SECURITY": { "status": "GREEN", "summary": "No incidents" },
    "FINANCE": { "status": "RED", "summary": "Reconciliation 3 days overdue" }
  },
  "alerts": [
    { "type": "TEACHER_FLAG", "message": "Mr. Kamau — 3rd absence this week", "severity": "HIGH" },
    { "type": "STUDENT_DECLINE", "message": "Form 4B Math — scores declined 2 weeks", "severity": "MEDIUM" },
    { "type": "OPERATIONS", "message": "Finance reconciliation overdue", "severity": "HIGH" }
  ],
  "alertCount": 3
}
```

---

## Error Code Reference (Complete)

| Code | HTTP | Description |
|---|---|---|
| `AUTH_INVALID_CREDENTIALS` | 401 | Wrong email or password |
| `AUTH_TOKEN_EXPIRED` | 401 | Access token expired |
| `AUTH_TOKEN_REVOKED` | 401 | Token was revoked (logout or password change) |
| `AUTH_REFRESH_TOKEN_INVALID` | 401 | Refresh token not found |
| `AUTH_REFRESH_TOKEN_EXPIRED` | 401 | Refresh token expired |
| `AUTH_INSUFFICIENT_ROLE` | 403 | Token valid but role not sufficient |
| `AUTH_SCHOOL_SCOPE_VIOLATION` | 403 | Resource belongs to different school |
| `AUTH_ACCOUNT_INACTIVE` | 403 | User account deactivated |
| `USER_EMAIL_TAKEN` | 409 | Email already registered |
| `ROLE_DEPARTMENT_REQUIRED` | 400 | HOD role requires departmentId |
| `ROLE_STREAM_REQUIRED` | 400 | CLASS_TEACHER role requires streamId |
| `ROLE_DOMAIN_REQUIRED` | 400 | ADMIN_STAFF role requires staffDomain |
| `DEPARTMENT_HOD_ALREADY_ASSIGNED` | 409 | Another HOD already active for this dept |
| `STREAM_CLASS_TEACHER_ALREADY_ASSIGNED` | 409 | Another class teacher already assigned |
| `LESSON_NOT_IN_TIMETABLE` | 422 | Slot not found in active timetable |
| `LESSON_NOT_YOUR_SLOT` | 403 | Slot belongs to another teacher |
| `LESSON_WRONG_DAY` | 422 | Date does not match slot's day of week |
| `LESSON_ALREADY_LOGGED` | 409 | A lesson already exists for this slot + date |
| `LESSON_TOO_LATE_TO_LOG` | 422 | Lesson date is beyond the 48-hour window |
| `LESSON_OUTSIDE_TERM` | 422 | Date falls outside active term |
| `LESSON_IMMUTABLE` | 422 | Lesson has been approved by HOD |
| `LESSON_EDIT_WINDOW_EXPIRED` | 422 | More than 48 hours since lesson date |
| `LESSON_TOD_RECORD_REQUIRED` | 422 | No TodAssignment found for this teacher/date |
| `LESSON_ABSENCE_RECORD_REQUIRED` | 422 | No AbsenceRecord found for this date |
| `LESSON_MEETING_RECORD_REQUIRED` | 422 | No MeetingRecord found for this dept/date |
| `LESSON_EXAM_EVENT_REQUIRED` | 422 | No SchoolEvent of type NATIONAL_EXAM found |
| `LESSON_SWAP_RECORD_REQUIRED` | 422 | No LessonSwap record found |
| `REASON_CODE_REQUIRED` | 400 | ReasonCode must be set for non-CONDUCTED lessons |
| `TOPIC_REQUIRED_FOR_CONDUCTED` | 400 | TopicCovered required for CONDUCTED |
| `NOTE_REQUIRED_FOR_OTHER` | 400 | AbsentReasonNote required when reasonCode = OTHER |
| `COMPENSATORY_MISSED_LESSON_INVALID` | 422 | Linked MISSED lesson not found or not yours |
| `SCORE_OUT_OF_RANGE` | 400 | Score must be 0–100 |
| `ASSESSMENT_NOT_YOUR_CLASS` | 403 | Subject group not in your teaching assignment |
| `CONDUCTED_DATE_IN_FUTURE` | 400 | Assessment date cannot be in future |
| `ATTENDANCE_ALREADY_RECORDED` | 409 | Attendance already exists for this teacher/date |
| `FUTURE_DATE_NOT_ALLOWED` | 400 | Cannot log attendance for a future date |
| `OPERATIONS_WRONG_DOMAIN` | 403 | ADMIN_STAFF can only log their own domain |
| `LOG_ALREADY_EXISTS_FOR_DATE` | 409 | Operations log already exists for this domain/date |
| `TIMETABLE_NOT_DRAFT` | 422 | Can only edit DRAFT timetable versions |
| `TIMETABLE_ALREADY_PUBLISHED` | 409 | A PUBLISHED version already exists for this term |
| `TEACHER_DOUBLE_BOOKED` | 422 | Timetable conflict: teacher double booked |
| `STREAM_DOUBLE_BOOKED` | 422 | Timetable conflict: stream double booked |
| `STUDENT_ELECTIVE_CLASH` | 422 | Elective scheduling conflict for student |
| `ENROLLMENT_ELECTIVE_CLASH` | 422 | Student already in conflicting subject group |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `NOT_FOUND` | 404 | Resource not found |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

*End of API Contract*
