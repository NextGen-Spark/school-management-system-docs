# Module Spec 03 — User & Roles System
## Real-Time Evidence-Based School Performance & Decision Support System

> **Status:** Pre-development specification
> **Audience:** Backend developers, frontend developers
> **Depends on:** School entity (Spec 01), Teacher entity
> **Feeds into:** Every module — auth and access gates all other functionality

---

## 1. Purpose & Scope

The User & Roles System controls who can log in, what role(s) they hold, what data they can access, and what actions they can perform. It is the security and identity foundation of the entire platform.

### Core design decisions:
1. **One User account per person** — a teacher who becomes an HOD does not get a new account; they get an additional role
2. **Roles are time-bounded rows** — not columns on the user record. Roles can change without losing history
3. **Roles stack** — a single person can simultaneously hold TEACHER, HOD, and CLASS_TEACHER. All active roles are evaluated on every request
4. **Admin and Principal are the same account** — the principal can switch to admin view without re-logging in (toggle, not logout)
5. **Roles are school-scoped** — a user only has roles within a specific school. No cross-school access is possible from a single session

---

## 2. Entities

### 2.1 User
One row per person. Holds identity and credentials only — no role or school information.
```
User
├── id              UUID PK
├── firstName       VARCHAR(100) NOT NULL
├── lastName        VARCHAR(100) NOT NULL
├── email           VARCHAR(255) UNIQUE NOT NULL
├── passwordHash    VARCHAR(255) NOT NULL    -- bcrypt, min cost factor 12
├── phoneNumber     VARCHAR(20) NULL
├── isActive        BOOLEAN DEFAULT TRUE
├── lastLoginAt     TIMESTAMP NULL
├── createdAt       TIMESTAMP
└── updatedAt       TIMESTAMP
```

> **PII protection:** `firstName`, `lastName`, `email`, `phoneNumber` are encrypted at rest. Decrypted only by application layer, never in SQL output sent to dashboards.

### 2.2 UserRole
One row per role held by a user within a school. Multiple rows per user are expected and normal.
```
UserRole
├── id              UUID PK
├── userId          UUID FK → User
├── schoolId        UUID FK → School
├── role            ENUM(
│                     'TEACHER',
│                     'CLASS_TEACHER',
│                     'HOD',
│                     'DEPUTY_PRINCIPAL',
│                     'PRINCIPAL',
│                     'ADMIN',
│                     'ADMIN_STAFF'
│                   ) NOT NULL
├── departmentId    UUID FK → Department NULL  -- required for HOD role
├── streamId        UUID FK → Stream NULL      -- required for CLASS_TEACHER role
├── staffDomain     ENUM(                       -- required for ADMIN_STAFF role
│                     'KITCHEN',
│                     'SECURITY',
│                     'TRANSPORT',
│                     'LABS',
│                     'FINANCE',
│                     'STORES'
│                   ) NULL
├── validFrom       DATE NOT NULL
├── validTo         DATE NULL                  -- NULL = currently active
├── grantedBy       UUID FK → User             -- admin who assigned this role
└── createdAt       TIMESTAMP
```

**Active role check:** A role is active if `validFrom <= today AND (validTo IS NULL OR validTo >= today)`.

### 2.3 RefreshToken
```
RefreshToken
├── id              UUID PK
├── userId          UUID FK → User
├── schoolId        UUID FK → School
├── tokenHash       VARCHAR(255) NOT NULL    -- hashed, never stored raw
├── issuedAt        TIMESTAMP NOT NULL
├── expiresAt       TIMESTAMP NOT NULL       -- 7 days from issue
├── revokedAt       TIMESTAMP NULL
└── deviceInfo      VARCHAR(255) NULL        -- optional: browser/device identifier
```

---

## 3. Role Definitions

### 3.1 TEACHER (Base Role)
Every person who teaches holds this role at minimum.

**Data access:**
- Own lesson logs (read + write)
- Own teacher attendance record (read)
- Own assignments (read + write)
- Own assessments entered (read + write)
- Own productivity score (read — own only)
- Students they teach (read — filtered to their subjectGroups only)
- Own timetable (read)

**Actions allowed:**
- Log lessons for their own timetable slots
- Enter test/quiz scores for classes they teach
- Mark assignment as returned
- View their own dashboard

**Cannot see:**
- Other teachers' scores, logs, or evidence
- Student personal details beyond name and class
- School-wide metrics

---

### 3.2 CLASS_TEACHER (Additive — stacks on TEACHER)
A teacher designated as the class teacher for a specific stream. Always holds TEACHER simultaneously.

**Additional data access:**
- All students in their assigned stream (read + write on enrollment)
- Full academic record of each student in their stream (subjects, scores, attendance) — for all subjects, not just their own

**Additional actions:**
- Enrol students in subjects (create StudentEnrollment records)
- Change a student's enrolled subjects (within policy rules)
- Download performance reports for their stream
- View stream-level attendance and performance trends

**Scoping:** All access is strictly to their assigned stream (from `UserRole.streamId`).

---

### 3.3 HOD (Additive — stacks on TEACHER)
A Head of Department. Always holds TEACHER simultaneously.

**Additional data access:**
- All teachers in their department (read — lesson logs, attendance, scores)
- All lesson logs pending validation in their department
- Department-level aggregates and trends
- All subject performance data within their department

**Additional actions:**
- Approve or flag lesson logs (for their department teachers only)
- Add department-level notes
- View teacher drill-down for any teacher in their department
- Export department summary report

**Scoping:** Scoped to `UserRole.departmentId`. If an HOD teaches in a different department than they manage, their teaching is scoped to their TEACHER role.

---

### 3.4 DEPUTY_PRINCIPAL
A standalone role. Typically does not also hold TEACHER.

**Data access:**
- All teaching staff school-wide: lesson logs, attendance, scores, evidence logs
- All non-teaching staff: attendance records
- All HR flags and evidence entries
- All appraisal reports
- AuditLog (read)

**Actions allowed:**
- View any teacher's full appraisal evidence log
- Export appraisal reports (PDF / CSV)
- Raise or dismiss HR flags
- Override HOD validations (with audit trail)
- Initiate manual score recalculation

**Cannot see:**
- Student personal data beyond class-level aggregates
- Operations detail beyond summary alerts

---

### 3.5 PRINCIPAL + ADMIN (Dual-View Single Account)

**One account, two views, no re-login required.** A toggle in the UI switches context.

#### Principal View (read-only)
- Full school snapshot (academic + operational)
- All alerts (academic + operations)
- Drill-down into any section
- Weekly trend view
- Cannot enter any data or modify any records

#### Admin View (configuration + setup)
- Create and manage user accounts
- Assign/remove roles
- Manage school structure (classes, streams, subjects, departments)
- Import/export timetable
- Create school events (calendar)
- Manage scoring config
- View system-level audit logs
- Cannot view teacher scores or HR evidence in this view (that is the Deputy Principal's domain)

**Implementation:** The JWT contains both `PRINCIPAL` and `ADMIN` as active roles. The active view is determined by a client-side context flag (stored in localStorage). All API requests include an `X-Active-View: principal|admin` header. The API validates that the requested resource is accessible to the active view. No re-authentication is needed to switch.

---

### 3.6 ADMIN_STAFF
Non-teaching operational staff. Each person is scoped to exactly one domain.

**Data access:**
- Their own attendance record (read)
- Operations logs for their domain only (read + write)

**Actions allowed:**
- Log daily operations status for their domain (food, lab, security, transport, finance)
- View historical operations logs for their domain
- No access to any academic or HR data

**Scoping:** `UserRole.staffDomain` determines which operations module they can write to.

---

## 4. Role Stacking Logic

Because UserRole is a separate table with multiple rows per user, a single user can hold multiple active roles. The system evaluates **all active roles** on every API request.

### 4.1 Permission Resolution
```
GET all active UserRole rows for this user in this school
UNION all permissions from all active roles
APPLY most-permissive resolution: if any role permits the action, it is permitted
```

### 4.2 Scoping Resolution
Even when a user has broad roles, scoping is cumulative:
- A user with HOD (Sciences dept) + CLASS_TEACHER (Form 3 East):
  - Can validate lesson logs for all Sciences teachers
  - Can enrol students in Form 3 East
  - Can only log lessons for their own timetable slots (TEACHER base)

### 4.3 HOD who is also a teacher in another department
If `hodDepartmentId ≠ teacherDepartmentId`:
- Their HOD access is strictly scoped to `hodDepartmentId`
- Their lesson performance data appears under the department where they teach

---

## 5. JWT Structure

Issued on login. Short-lived access token (1 hour) + long-lived refresh token (7 days).

### 5.1 Access Token Claims
```json
{
  "sub": "user-uuid",
  "schoolId": "school-uuid",
  "roles": ["TEACHER", "HOD", "CLASS_TEACHER"],
  "hodDeptId": "dept-uuid",
  "classTeacherStreamId": "stream-uuid",
  "staffDomain": null,
  "activeView": "teacher",
  "iat": 1715680200,
  "exp": 1715683800
}
```

### 5.2 Token Generation Rules
- Roles array: only currently active roles (validFrom <= today AND validTo is NULL or >= today)
- `hodDeptId`: populated only if HOD role is active
- `classTeacherStreamId`: populated only if CLASS_TEACHER role is active
- `staffDomain`: populated only if ADMIN_STAFF role is active
- `activeView`: set to the most privileged role by default on first login
  - Has PRINCIPAL → defaults to `principal`
  - Has DEPUTY_PRINCIPAL → defaults to `deputy`
  - Has HOD → defaults to `hod`
  - Has TEACHER → defaults to `teacher`

### 5.3 Token Refresh
- Refresh token is hashed before storage (raw token sent to client only once)
- On refresh: validate stored hash, check `expiresAt`, check `revokedAt IS NULL`
- Issue new access token with freshly-queried roles (role changes take effect on next refresh)

---

## 6. Role Assignment Workflow

### 6.1 Admin assigns a new role

```
1. Admin navigates to Users → [User] → Roles
2. Admin selects role to add from dropdown
3. Admin sets:
   - validFrom (defaults to today)
   - validTo (optional — for temporary roles like TOD coordinator)
   - departmentId (required if HOD)
   - streamId (required if CLASS_TEACHER)
4. System creates new UserRole row
5. Next time user refreshes their token, new role is included
```

### 6.2 Admin removes a role

```
1. Admin selects active role to remove
2. System sets UserRole.validTo = today
3. Old row remains (history preserved)
4. On user's next token refresh, role is no longer included
```

### 6.3 Automatic role change: HOD changes

When a new HOD is designated:
```
1. Old HOD's UserRole (HOD, deptId) → validTo = today - 1
2. New HOD's UserRole (HOD, deptId) → validFrom = today
3. Their existing TEACHER role is unchanged
4. Department.hodId → updated to new teacher's UUID
```

### 6.4 Mid-year Class Teacher change

```
1. Old class teacher's UserRole (CLASS_TEACHER, streamId) → validTo = changeover date
2. Stream.classTeacherId → updated to new teacher's UUID
3. New class teacher's UserRole (CLASS_TEACHER, streamId) → validFrom = changeover date
```

---

## 7. Student Enrollment by Class Teacher

This is the key action only CLASS_TEACHER can perform. It determines which subjects each student takes — especially for electives.

### 7.1 Enrollment Flow
```
1. Class teacher opens their stream's student roster
2. For each student:
   a. Compulsory subjects in this school → auto-enrolled (StudentEnrollment records created automatically when student is added to stream)
   b. Elective subjects → class teacher sees list of available electives for this form level
   c. Class teacher selects which electives the student takes
   d. System creates StudentEnrollment rows: (studentId, subjectGroupId)

3. System validates:
   - Student is not enrolled in two elective subject groups scheduled at the same time
   - Student has not exceeded max subjects for their form level (if rule is configured)
   - The selected SubjectGroup exists and is accepting enrollments

4. On confirmation: StudentEnrollment rows are created and committed
```

### 7.2 StudentEnrollment Entity
```
StudentEnrollment
├── id              UUID PK
├── studentId       UUID FK → Student
├── subjectGroupId  UUID FK → SubjectGroup
├── enrolledAt      DATE NOT NULL
├── enrolledBy      UUID FK → User      -- the class teacher who enrolled
├── isActive        BOOLEAN DEFAULT TRUE
├── droppedAt       DATE NULL
├── droppedBy       UUID FK → User NULL
└── dropReason      TEXT NULL
```

**Dropping a subject:** `isActive = FALSE`, `droppedAt`, `droppedBy`, `dropReason` filled. The enrollment record is never deleted (history preserved). The student's past scores in that subject remain visible.

### 7.3 Student Moving Streams
When a student moves to a different stream mid-term:
```
1. Previous stream: Student.streamId updated
2. Previous compulsory enrollments → isActive = FALSE (dropped from old stream's groups)
3. New stream: new compulsory StudentEnrollment rows auto-created
4. Elective enrollments → class teacher of new stream manually reviews and carries over or re-enrolls
5. Student's historical data (scores, attendance) from old stream is retained with the original classId reference
```

### 7.4 Year Promotion (End of Term)
At term/year end, an admin runs the promotion workflow:
```
1. All students in Form 1: streamId updated to their Form 2 stream
2. AcademicClass record updated (form number incremented)
3. New StudentEnrollment records auto-created for compulsory subjects in new form
4. Elective subject selections reset — class teacher of new stream re-enrolls students in Form 3 (first year of elective selection)
5. All previous-year data remains in database with the original termId — accessible via historical queries
```

---

## 8. RBAC Enforcement at API Layer

Every API endpoint is annotated with required roles. The API middleware evaluates the JWT before the request reaches any business logic.

### 8.1 Middleware Flow
```
Request arrives
    → Extract JWT from Authorization header
    → Validate signature and expiry
    → Extract roles, schoolId, and scoping fields
    → Load endpoint's required role annotation
    → Check: does ANY active role in token satisfy the required role?
    → If NO → return 403 Forbidden
    → If YES → attach decoded claims to request context
    → Pass to business logic handler
```

### 8.2 Role Annotations (Examples)
```
POST   /api/v1/lessons                          → [TEACHER]
PATCH  /api/v1/lessons/{id}/validate            → [HOD]
GET    /api/v1/dashboard/deputy                 → [DEPUTY_PRINCIPAL]
GET    /api/v1/dashboard/principal              → [PRINCIPAL, ADMIN]
POST   /api/v1/school/events                    → [ADMIN]
PATCH  /api/v1/flags/{id}/dismiss               → [DEPUTY_PRINCIPAL]
POST   /api/v1/attendance/teacher               → [TEACHER, ADMIN, HOD]
POST   /api/v1/operations/food                  → [ADMIN_STAFF] + staffDomain='KITCHEN'
GET    /api/v1/scores/teacher/{id}              → [TEACHER (own only), HOD (dept only), DEPUTY_PRINCIPAL, ADMIN]
```

### 8.3 Data Scoping at Handler Level
Role checks in middleware confirm *access type*. Scoping (can they access *this specific record*?) is enforced in the handler:

```
Example: GET /api/v1/scores/teacher/{teacherId}

Handler logic:
    if caller.roles contains TEACHER and caller.userId == requestedTeacherId:
        → allow (own data)
    elif caller.roles contains HOD and requestedTeacher.departmentId == caller.hodDeptId:
        → allow (dept scope)
    elif caller.roles contains DEPUTY_PRINCIPAL or ADMIN:
        → allow (school-wide)
    else:
        → 403 Forbidden
```

---

## 9. API Endpoints

### Authentication
```
POST   /api/v1/auth/login                   → Issue access token + refresh token
POST   /api/v1/auth/refresh                 → Refresh access token using refresh token
POST   /api/v1/auth/logout                  → Revoke refresh token
POST   /api/v1/auth/change-password         → Change own password (authenticated)
POST   /api/v1/auth/reset-password/request  → Request password reset (unauthenticated)
POST   /api/v1/auth/reset-password/confirm  → Complete reset with token
```

### User Management (Admin only)
```
POST   /api/v1/users                        → Create user account
GET    /api/v1/users                        → List all users in school
GET    /api/v1/users/{id}                   → Get user details
PATCH  /api/v1/users/{id}                   → Update user (name, phone, status)
DELETE /api/v1/users/{id}                   → Deactivate user (sets isActive = false, never deletes)
```

### Role Management (Admin only)
```
POST   /api/v1/users/{id}/roles             → Assign a new role
GET    /api/v1/users/{id}/roles             → List all roles (active + historical)
PATCH  /api/v1/users/{id}/roles/{roleId}    → Update role (set validTo to remove)
```

### Student Management (Class Teacher + Admin)
```
POST   /api/v1/students                     → Register a student
GET    /api/v1/students?streamId=           → List students in a stream
GET    /api/v1/students/{id}               → Get student details + enrollments
PATCH  /api/v1/students/{id}               → Update student (name, admissionNumber)
PATCH  /api/v1/students/{id}/stream        → Move student to different stream
```

### Student Enrollment (Class Teacher only)
```
POST   /api/v1/students/{id}/enrollments           → Enrol student in subject group
DELETE /api/v1/students/{id}/enrollments/{groupId} → Drop a subject (sets isActive=false)
GET    /api/v1/students/{id}/enrollments           → List current enrollments
```

### Active View Switch (Principal/Admin account)
```
POST   /api/v1/auth/switch-view             → Switch between 'principal' and 'admin' view
                                               Body: { "view": "admin" }
                                               Returns: new access token with updated activeView claim
```

---

## 10. Key Validation Rules

| Rule | Error Code |
|---|---|
| Email must be unique across all users | `USER_EMAIL_TAKEN` |
| HOD role requires departmentId | `ROLE_DEPARTMENT_REQUIRED` |
| CLASS_TEACHER role requires streamId | `ROLE_STREAM_REQUIRED` |
| ADMIN_STAFF role requires staffDomain | `ROLE_DOMAIN_REQUIRED` |
| Only one active HOD per department | `DEPARTMENT_HOD_ALREADY_ASSIGNED` |
| Only one active CLASS_TEACHER per stream | `STREAM_CLASS_TEACHER_ALREADY_ASSIGNED` |
| Student cannot hold conflicting elective slots | `ENROLLMENT_ELECTIVE_CLASH` |
| Token expired | `AUTH_TOKEN_EXPIRED` |
| Token revoked (logout from another device) | `AUTH_TOKEN_REVOKED` |
| Cross-school access attempt (schoolId mismatch) | `AUTH_SCHOOL_SCOPE_VIOLATION` |

---

## 11. Key Design Decisions

| Decision | Rationale |
|---|---|
| Roles are rows, not enum columns on User | Enables time-bounded roles, stacking, and audit of role changes without schema changes |
| validFrom / validTo on UserRole | Mid-year role changes must preserve history for audit; never update, only close old and open new |
| Admin and Principal are same account | School management reality: the principal runs the admin tasks and the executive view. Two accounts would cause synchronisation problems |
| JWT contains all active roles | Avoids a database lookup on every request; roles refresh on token refresh (every hour) |
| Student enrollment is driven by class teacher | Admin setting up school structure should not know every student's subject choices; this knowledge lives with the class teacher |
| Deactivate users, never delete | HR record requirement — a teacher who leaves still has their lesson logs, scores, and evidence entries which must remain accessible |

---

*End of Spec 03 — User & Roles System*
