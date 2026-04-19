# Phase 1 Implementation Task Breakdown
## Real-Time Evidence-Based School Performance & Decision Support System

> **Phase 1 Goal:** Core teacher evidence loop working end-to-end.
> **Timeline:** Weeks 1–6
> **Success Criterion:** A teacher can log lessons for a full week; HOD can validate; Deputy Principal sees a summary.

---

## Team Roles Assumed

| Tag | Role |
|---|---|
| `BE` | Backend developer (Go or Java) |
| `FE` | Frontend developer (Next.js) |
| `DB` | Database administrator / backend (schema, migrations) |
| `DEVOPS` | Infrastructure / deployment |
| `FULL` | Full-stack or either BE+FE together |

---

## Phase 1 Scope Boundary

**IN Phase 1:**
- Database schema (all entities, even if not all are used yet)
- Auth (login, roles, JWT, refresh)
- School structure setup (admin creates classes, streams, subjects, teachers)
- Teaching assignments
- Timetable engine (generation, conflict detection, publish)
- Teacher attendance
- Lesson logging (all statuses, reason codes)
- HOD validation workflow
- Consistency checker (basic cross-checks)
- Teacher personal dashboard
- HOD department dashboard (basic)
- Deputy Principal summary view (read-only, basic)

**NOT in Phase 1 (later phases):**
- Scoring engine (composite scores) — Phase 2
- Assignment tracking and SLA scoring — Phase 2
- Assessment entry and trends — Phase 2
- Principal operations dashboard — Phase 3
- Food / Lab forecast modules — Phase 3
- Mobile / PWA offline sync — Phase 4

---

## Sprint 1 — Database Foundation (Week 1)

**Goal:** Every entity exists in PostgreSQL with correct types, constraints, indexes, and foreign keys. Migrations run cleanly. The schema is the single source of truth — every team reads from it.

---

### BE/DB Tasks

- [ ] **DB-01** Set up PostgreSQL instance (local dev + staging)
  - Tool: Docker Compose for local; managed PG (Supabase free tier or Railway) for staging
  - Owner: `DEVOPS`

- [ ] **DB-02** Set up migration tooling
  - Go: golang-migrate | Java: Flyway
  - Create `migrations/` directory with versioned files
  - Convention: `{version}__{description}.sql` (e.g. `001__create_school.sql`)
  - Owner: `BE`

- [ ] **DB-03** Create all Domain 1 — Foundation tables
  - `schools`, `departments`, `terms`, `academic_classes`, `streams`
  - Includes all constraints and indexes per Data Dictionary
  - Owner: `DB`

- [ ] **DB-04** Create all Domain 2 — Subjects & Groups tables
  - `subjects`, `subject_groups`, `student_enrollments`
  - Owner: `DB`

- [ ] **DB-05** Create all Domain 3 — People tables
  - `users`, `user_roles`, `refresh_tokens`, `teachers`, `staff_members`, `teaching_assignments`
  - All PII columns marked with comments (`-- ENCRYPTED`)
  - Owner: `DB`

- [ ] **DB-06** Create all Domain 4 — Scheduling & Timetable tables
  - `scheduling_configs`, `scheduled_breaks`, `subject_frequencies`, `scheduling_preferences`, `evening_slot_configs`, `timetable_versions`, `timetable_slots`, `school_events`, `tod_assignments`, `meeting_records`
  - Owner: `DB`

- [ ] **DB-07** Create Domain 5 — Students table
  - `students`
  - Owner: `DB`

- [ ] **DB-08** Create Domain 6 — Academic Operations tables
  - `lessons`, `lesson_swaps`, `absence_records`, `assignments`, `assessments`, `teacher_attendance`, `staff_attendance`
  - Owner: `DB`

- [ ] **DB-09** Create Domain 7 — Scoring tables (schema only — no data yet)
  - `scoring_configs`, `teacher_scores`, `weekly_score_snapshots`, `evidence_entries`, `score_flags`
  - Owner: `DB`

- [ ] **DB-10** Create Domain 8 — Operations table
  - `operations_logs`
  - Owner: `DB`

- [ ] **DB-11** Create Domain 9 — System tables
  - `audit_logs`, plus PostgreSQL row-level security policy (INSERT only)
  - Owner: `DB`

- [ ] **DB-12** Seed initial data for development
  - One school, 4 academic classes, 2 streams each, 5 subjects, 5 teachers, 1 HOD, 1 admin, 1 deputy, 1 principal
  - Owner: `DB`

- [ ] **DB-13** Write DB validation script
  - Confirm all foreign keys resolve
  - Confirm all unique constraints hold with seed data
  - Confirm AuditLog INSERT-only policy works (attempt UPDATE, expect rejection)
  - Owner: `BE`

---

**Sprint 1 Definition of Done:**
- All migrations run with `migrate up` from scratch on a clean Postgres instance
- Seed data loads without errors
- AuditLog INSERT-only policy is confirmed working
- Schema matches the Data Dictionary — no deviation without explicit approval

---

## Sprint 2 — Authentication & School Structure (Week 2)

**Goal:** Admin can log in, set up the school structure, and register teachers.

---

### BE Tasks

- [ ] **AUTH-01** Implement User entity CRUD
  - `POST /users` — create user (Admin only)
  - `GET /users/{id}` — get user
  - `PATCH /users/{id}` — update user
  - Includes bcrypt password hashing (cost factor 12)
  - PII field encryption at application layer (AES-256 before write)
  - Owner: `BE`

- [ ] **AUTH-02** Implement login endpoint
  - `POST /auth/login` — validate credentials, issue JWT (1h) + refresh token (7d)
  - JWT claims: userId, schoolId, roles array, scoping fields, activeView
  - Refresh token: hashed before storage
  - Owner: `BE`

- [ ] **AUTH-03** Implement JWT middleware
  - Validate signature, check expiry, extract claims
  - Attach decoded claims to request context for all downstream handlers
  - Owner: `BE`

- [ ] **AUTH-04** Implement refresh token endpoint
  - `POST /auth/refresh` — validate hash, check expiry, check not revoked, issue new access token
  - Owner: `BE`

- [ ] **AUTH-05** Implement logout endpoint
  - `POST /auth/logout` — set `revokedAt` on RefreshToken
  - Owner: `BE`

- [ ] **AUTH-06** Implement role management endpoints
  - `POST /users/{id}/roles` — assign role (Admin only)
  - `PATCH /users/{id}/roles/{roleId}` — remove role (set validTo)
  - `GET /users/{id}/roles` — list roles
  - Validation: HOD requires departmentId, CLASS_TEACHER requires streamId
  - Validation: Only one active HOD per department at a time
  - Owner: `BE`

- [ ] **AUTH-07** Implement RBAC middleware
  - Role annotation system on every endpoint
  - Evaluates: does any active role in JWT satisfy the required role for this endpoint?
  - Returns 403 with `AUTH_INSUFFICIENT_ROLE` if not
  - Owner: `BE`

- [ ] **STRUCT-01** Implement school structure endpoints (Admin)
  - `POST /school/departments`
  - `POST /school/classes`
  - `POST /school/streams`
  - `POST /school/subjects` — with difficultyWeight and type
  - `POST /school/subject-groups`
  - `POST /school/teaching-assignments`
  - `PATCH /school/teaching-assignments/{id}` — close out on mid-term change
  - `GET /school/structure` — full structure view
  - Owner: `BE`

- [ ] **STRUCT-02** Implement Teacher record creation
  - When a user is assigned TEACHER role, auto-create `teachers` record
  - Ensure staffNumber uniqueness
  - Owner: `BE`

- [ ] **STRUCT-03** Implement Term management
  - `POST /terms` — create term
  - Enforce: only one active term per school
  - Owner: `BE`

- [ ] **AUDIT-01** Implement AuditLog writer
  - `writeAudit(entityType, entityId, action, actorId, actorRole, prev, next)` — used by all handlers
  - Must run inside the same DB transaction as the primary write
  - Owner: `BE`

---

### FE Tasks

- [ ] **FE-AUTH-01** Build login page
  - Email + password form
  - On success: store access token + refresh token
  - Auto-refresh logic: refresh before expiry
  - On 401: redirect to login
  - Owner: `FE`

- [ ] **FE-STRUCT-01** Build school structure setup wizard (Admin)
  - Step-by-step form: School → Departments → Classes → Streams → Subjects → Subject Groups → Teaching Assignments
  - Show filled vs pending steps
  - Owner: `FE`

- [ ] **FE-STRUCT-02** Build user management panel (Admin)
  - Create user form (name, email, initial role)
  - Role assignment: add/remove with date pickers
  - List users with roles
  - Owner: `FE`

---

**Sprint 2 Definition of Done:**
- Admin can log in
- Admin can create school structure end-to-end
- Admin can create teachers and assign roles
- JWT middleware rejects all requests without a valid token
- RBAC middleware correctly allows/blocks based on role
- Every create and update action writes an AuditLog entry

---

## Sprint 3 — Timetable Engine (Weeks 3–4)

**Goal:** Admin can configure scheduling rules, generate a timetable, resolve conflicts, and publish it. Teachers can download their personal timetable.

---

### BE Tasks

- [ ] **TT-01** Implement scheduling configuration endpoints
  - `POST /timetable/config`
  - `POST /timetable/config/{id}/breaks`
  - `POST /timetable/config/{id}/frequencies` — lessons per subject per class per week
  - `POST /timetable/config/{id}/preferences` — soft constraints
  - `POST /timetable/config/{id}/evening` — evening slots for boarding
  - `GET /timetable/config/{termId}`
  - Owner: `BE`

- [ ] **TT-02** Implement timetable generation engine
  - Input: SchedulingConfig + SubjectFrequencies + TeachingAssignments
  - Algorithm: greedy constraint satisfaction with backtracking (see Spec 01, Section 8)
  - Hard constraints enforced: no teacher double-book, no stream double-book, no student elective clash
  - Soft constraints applied as weighted preferences
  - Output: TimetableVersion (DRAFT) + TimetableSlot rows + conflict report
  - Generation is async: return job ID immediately, process in background, poll for result
  - Owner: `BE` (most complex task in Phase 1)
  - Estimate: 3–4 days

- [ ] **TT-03** Implement conflict detection helpers
  - `checkTeacherConflict(teacherId, day, start, end, versionId)` → bool
  - `checkStreamConflict(streamIds[], day, start, end, versionId)` → bool
  - `checkStudentElectiveClash(subjectGroupId, day, start, end, versionId)` → bool
  - These are used both during generation and during manual adjustment
  - Owner: `BE`

- [ ] **TT-04** Implement manual adjustment endpoints
  - `PATCH /timetable/slots/{id}/move` — with real-time conflict check
  - `POST /timetable/slots/swap` — swap two slots
  - `DELETE /timetable/slots/{id}` — remove slot (flags unmet frequency)
  - `POST /timetable/slots` — manually add a slot
  - `GET /timetable/conflicts/{versionId}` — current conflict report
  - Owner: `BE`

- [ ] **TT-05** Implement timetable versioning and publish
  - `POST /timetable/versions/{id}/publish` — sets status to PUBLISHED; marks any previous PUBLISHED as SUPERSEDED
  - One published version per school per term enforced
  - Owner: `BE`

- [ ] **TT-06** Implement school events (calendar)
  - `POST /school/events` — create event (blocks lessons for affected streams)
  - `GET /school/events` — list events
  - `DELETE /school/events/{id}` — remove event
  - Retroactive event creation: flag `isRetroactive = TRUE`; affected lessons require HOD sign-off
  - Owner: `BE`

- [ ] **TT-07** Implement timetable download endpoints
  - `GET /timetable/download/teacher/{teacherId}` — PDF with teacher's weekly schedule
  - `GET /timetable/download/stream/{streamId}` — PDF with stream's weekly schedule
  - Use a PDF generation library (wkhtmltopdf or Puppeteer via sidecar)
  - Owner: `BE`

- [ ] **TT-08** Implement timetable slots read endpoint
  - `GET /timetable/slots?teacherId=&date=`
  - Used by the teacher app to auto-populate today's schedule
  - Must filter by active TimetableVersion for the current term
  - Must filter by SchoolEvents (mark slots as EVENT_SUSPENDED if applicable)
  - Owner: `BE`

---

### FE Tasks

- [ ] **FE-TT-01** Build scheduling config form (Admin)
  - Day times, lesson duration, break times, evening slots
  - Owner: `FE`

- [ ] **FE-TT-02** Build subject frequency matrix (Admin)
  - Grid: rows = subjects, columns = classes
  - Input: lessons per week, allow double, double type
  - Owner: `FE`

- [ ] **FE-TT-03** Build timetable viewer (drag-and-drop grid)
  - Show weekly grid: rows = time slots, columns = days
  - Color-code by department
  - Show conflicts in red
  - Drag to move slots, real-time conflict checking
  - Owner: `FE`
  - Estimate: 3 days

- [ ] **FE-TT-04** Build conflict report view (Admin)
  - List all unresolvable conflicts with explanation
  - Suggested resolutions
  - Owner: `FE`

- [ ] **FE-TT-05** Build timetable download buttons (Teachers, Class Teachers, Admin)
  - "Download my timetable" for teachers
  - "Download stream timetable" for class teachers
  - Owner: `FE`

---

**Sprint 3 Definition of Done:**
- Admin can configure rules, trigger generation, and get a draft timetable
- Conflict detection prevents any hard constraint violation
- Admin can manually move slots with instant conflict checking
- Timetable can be published (marked active for the term)
- Teacher can see their daily timetable slots in the app
- Teacher can download their personal timetable PDF

---

## Sprint 4 — Lesson Logging (Week 4–5)

**Goal:** Teachers can log their daily lessons. System validates against timetable, attendance, and reason code rules.

---

### BE Tasks

- [ ] **LL-01** Implement lesson log submission
  - `POST /lessons` — all 5 validation layers (see Spec 04)
  - Layer 3 validation: timetable cross-check, teacher assignment check, date window check, duplicate check, reason code linked-record checks
  - Owner: `BE`
  - Estimate: 2–3 days (most logic-dense endpoint)

- [ ] **LL-02** Implement lesson read endpoints
  - `GET /lessons` — with query filters (teacherId, date, termId, hodValidationStatus)
  - `GET /lessons/{id}` — full lesson detail
  - Scoping: TEACHER sees own only; HOD sees department; DEPUTY sees all
  - Owner: `BE`

- [ ] **LL-03** Implement lesson update endpoint
  - `PATCH /lessons/{id}` — only within 48h and before HOD approval
  - After approval: returns `LESSON_IMMUTABLE`
  - Owner: `BE`

- [ ] **LL-04** Implement teacher attendance endpoints
  - `POST /attendance/teacher` — record attendance status
  - `GET /attendance/teacher` — view attendance records
  - `GET /attendance/school-today` — aggregated view for Deputy/Principal
  - Owner: `BE`

- [ ] **LL-05** Implement supporting record endpoints
  - `POST /tod-assignments` — TOD duty assignment (admin/HOD only, cannot self-assign)
  - `POST /absence-records` — extended absence (admin/deputy only)
  - `POST /meetings` — department meeting record (HOD only)
  - `POST /lesson-swaps` — lesson swap record
  - Owner: `BE`

- [ ] **LL-06** Implement assignment auto-creation
  - When `assignmentGiven = true` in lesson log: auto-create Assignment record
  - `expectedMarkBy = givenAt + assignmentSlaDays` (from ScoringConfig)
  - Owner: `BE`

- [ ] **LL-07** Implement consistency checker (Layer 5)
  - Runs after every lesson write (async, non-blocking)
  - Checks: conducted + absent, present + no log, TOD conflict, excess logs
  - Writes consistency flags to lesson's `auditTrail` JSONB field
  - See Spec 04, Section 6.5 for all check rules
  - Owner: `BE`

---

### FE Tasks

- [ ] **FE-LL-01** Build teacher daily lesson log screen
  - Auto-load today's timetable slots from `GET /timetable/slots`
  - For each slot: Yes/No → topic field + assignment toggle
  - For No: reason code dropdown (controlled list from Spec 04, Section 4)
  - Submit button per slot — < 30 seconds total interaction goal
  - Owner: `FE`
  - This is the most used screen in the entire system. Perfect UX is critical.

- [ ] **FE-LL-02** Build attendance quick-mark (Admin/HOD)
  - List of all teachers for the day
  - Quick-mark: Present / Late / Absent / Excused per teacher
  - Owner: `FE`

- [ ] **FE-LL-03** Build lesson log history view (Teacher)
  - Weekly calendar view: this week's filled vs empty slots
  - Tap slot → see detail (topic, status, pending validation indicator)
  - Owner: `FE`

---

**Sprint 4 Definition of Done:**
- Teacher can log a lesson for any of their scheduled slots today
- All 5 validation layers fire correctly — invalid submissions are rejected with correct error codes
- Reason code requirements (linked records) are enforced
- Assignment auto-created when teacher marks assignmentGiven = TRUE
- Teacher attendance can be recorded by admin or HOD
- Consistency checker runs and writes flags to the lesson record

---

## Sprint 5 — HOD Validation & Department View (Week 5–6)

**Goal:** HOD can review and approve the week's lesson logs. Deputy Principal can see a basic school-wide summary.

---

### BE Tasks

- [ ] **HOD-01** Implement HOD validation endpoints
  - `GET /lessons/pending-validation?deptId=uuid&weekOf=date`
  - `PATCH /lessons/{id}/validate` — APPROVE, FLAG, or REJECT
  - Validation: HOD can only validate lessons from their department
  - On APPROVE: set `isImmutable = TRUE`
  - On REJECT: change status to MISSED
  - Owner: `BE`

- [ ] **HOD-02** Implement lesson swap approval
  - `PATCH /lesson-swaps/{id}/approve` — HOD approves a swap
  - On approval: update both lessons (original = SWAPPED, covering = CONDUCTED)
  - Owner: `BE`

- [ ] **HOD-03** Implement basic department dashboard data
  - `GET /dashboard/hod` — see Spec: attendanceToday, pendingValidations, teacher list with attendance status and delivery rate this week
  - Owner: `BE`

- [ ] **HOD-04** Implement basic Deputy Principal summary
  - `GET /dashboard/deputy` — aggregated staff attendance, school delivery rate, active flags, department summaries
  - Source: PostgreSQL (Redis caching is a Phase 2 optimisation)
  - Owner: `BE`

- [ ] **HOD-05** Basic scoring foundation: Lesson Delivery Rate
  - `GET /scores/teacher/{teacherId}` — return only `lessonDeliveryScore` in Phase 1
  - Formula: conducted / adjusted_denominator × 100
  - Denominator adjustment: exclude the five excused statuses
  - Full 4-dimension composite is Phase 2; only delivery rate in Phase 1
  - Owner: `BE`

---

### FE Tasks

- [ ] **FE-HOD-01** Build HOD validation queue
  - List of pending lesson logs this week for HOD's department
  - Per row: teacher name, subject, stream, date, status, topic, consistency flags
  - Action buttons: Approve / Flag / Reject
  - On Flag/Reject: note input appears (required)
  - Batch approve button for unflgged lessons
  - Owner: `FE`

- [ ] **FE-HOD-02** Build HOD department dashboard
  - Today's staff attendance grid
  - Pending validations count (prominent)
  - Teacher list with: name, attendance today, delivery rate, flags
  - Owner: `FE`

- [ ] **FE-HOD-03** Build Deputy Principal basic view
  - School-wide staff attendance summary
  - School lesson delivery rate this week
  - Per-department delivery rate table
  - Active flags list (teacher name, flag type, date raised)
  - Owner: `FE`

---

**Sprint 5 Definition of Done:**
- HOD can see all pending lesson logs for their department
- HOD can approve, flag, or reject each log
- Approved logs are immutable — further edits are rejected
- HOD dashboard shows today's attendance and pending validations count
- Deputy Principal can see school-wide summary (attendance + delivery rate + flags)
- Lesson delivery rate is computed and accurate

---

## Sprint 6 — Teacher Dashboard & Integration Testing (Week 6)

**Goal:** Teacher has a personal dashboard. End-to-end flow tested. Phase 1 acceptance criteria confirmed.

---

### BE Tasks

- [ ] **DASH-01** Implement teacher dashboard endpoint
  - `GET /dashboard/teacher`
  - Today's slots (conducted / missed / pending)
  - This week's delivery rate
  - Current lesson delivery score
  - Pending (unmarked) assignments
  - Active flags
  - Owner: `BE`

- [ ] **DASH-02** Implement assignment marking endpoint
  - `PATCH /assignments/{id}/marked` — set markedAt, submissionRate
  - Validates: markedAt ≥ givenAt; calling teacher owns the assignment
  - Owner: `BE`

- [ ] **TEST-01** Write integration test suite
  - Full flow: Login → setup school structure → create timetable → log lessons → HOD validates → deputy sees summary
  - Use a test database seeded with deterministic data
  - Test all major validation rules (at least one test per error code)
  - Owner: `BE`

- [ ] **TEST-02** Load test lesson logging endpoint
  - Simulate 50 concurrent teachers logging simultaneously
  - Target: < 500ms p99 response for `POST /lessons`
  - Owner: `BE`

---

### FE Tasks

- [ ] **FE-DASH-01** Build teacher personal dashboard
  - Today view: slot grid with status (logged / empty / conducted)
  - "Log lesson" button per empty slot → opens log dialog
  - Score card: delivery rate this week (large, prominent)
  - Pending assignments list with days overdue
  - Recent flags (if any)
  - Owner: `FE`

- [ ] **FE-DASH-02** Build "mark assignment returned" flow
  - List of unmarked assignments
  - Click → enter return date + submission rate
  - Submit → confirmation
  - Owner: `FE`

- [ ] **FE-TEST-01** End-to-end UI test
  - Login as teacher → log 5 lessons → check dashboard shows correct counts
  - Login as HOD → validate 5 lessons → check deputy shows updated numbers
  - Owner: `FE`

---

**Sprint 6 Definition of Done:**
- Teacher dashboard shows accurate today/week view
- Teacher can mark assignments as returned from the dashboard
- Full integration test suite passes
- Load test confirms < 500ms p99 for lesson logging under 50 concurrent users

---

## Phase 1 — Final Acceptance Criteria

A Phase 1 delivery is complete when all of the following are true:

| Criterion | Verification Method |
|---|---|
| Admin can create school structure end-to-end | Manual walkthrough by QA |
| Timetable generates without hard constraint violations | Automated test + visual inspection |
| Teacher can log a lesson in < 30 seconds | Timed user test with 3 non-technical users |
| Invalid lesson logs are rejected with correct error codes | Automated integration tests |
| Teacher cannot log a lesson for a slot that isn't theirs | Automated test |
| HOD can validate / flag / reject lesson logs | Manual walkthrough |
| Approved lessons are immutable | Automated test — attempt edit after approval, expect 422 |
| Lesson delivery rate is calculated correctly | Automated test with known seed data, assert expected score |
| AuditLog records every write | Query AuditLog after every action in test suite — assert count > 0 |
| Deputy Principal sees school-wide summary | Manual walkthrough |
| System handles 50 concurrent users | Load test — p99 < 500ms |
| No deletion from AuditLog possible | Attempt DELETE via psql directly — expect policy rejection |

---

## Phase 1 → Phase 2 Handoff

At the end of Phase 1, the following are ready and waiting for Phase 2:

- All scoring entity tables exist (ScoringConfig, TeacherScore, WeeklyScoreSnapshot, EvidenceEntry, ScoreFlag) — Phase 2 will populate them
- Assignment records are being created (Phase 2 adds SLA scoring)
- Assessment entity is built (Phase 2 adds entry UI and trend calculation)
- Lesson delivery rate is already live — Phase 2 adds the other 3 dimensions and composite
- Redis is available (Phase 2 adds cache layer for dashboard performance)

---

*End of Phase 1 Task Breakdown*
*Phase 2, 3, and 4 breakdowns: produced after Phase 1 is delivered and retrospective is complete.*
