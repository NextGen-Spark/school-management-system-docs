# Module Spec 04 — Lesson Logging & Validation
## Real-Time Evidence-Based School Performance & Decision Support System

> **Status:** Pre-development specification
> **Audience:** Backend developers, mobile/PWA frontend developers
> **Depends on:** Timetable Engine (Spec 01), User & Roles System (Spec 03)
> **Feeds into:** Scoring Engine (Spec 02), all dashboards

---

## 1. Purpose & Scope

This is the **daily operational core** of the system. It handles:
1. Teachers logging what happened to each of their scheduled lessons
2. Multi-layer validation of every log entry
3. HOD weekly review and approval workflow
4. Automated consistency checking and cross-validation
5. Offline entry and sync
6. Immutable audit logging of every write

This module produces the raw evidence that feeds the Scoring Engine. If this module is poorly implemented, the entire system's integrity fails.

---

## 2. The Lesson Entity (Full Definition)

This is the most important entity in the system. Every row represents what happened to a scheduled timetable slot on a specific date.

```
Lesson
├── id                    UUID PK
├── timetableSlotId       UUID FK → TimetableSlot NOT NULL
├── scheduledTeacherId    UUID FK → Teacher NOT NULL    -- who was supposed to be there
├── deliveredById         UUID FK → Teacher NULL        -- who actually delivered (NULL if not conducted)
├── lessonDate            DATE NOT NULL
├── termId                UUID FK → Term NOT NULL
├── status                ENUM (see Section 3) NOT NULL
├── topicCovered          TEXT NULL                     -- required if status = CONDUCTED
├── startDelayMinutes     INT NULL DEFAULT 0
├── partialSlots          JSONB NULL                    -- for PARTIALLY_CONDUCTED
│                                                       -- e.g. {"morning": true, "afternoon": false}
├── reasonCode            ENUM (see Section 4) NULL     -- required if status != CONDUCTED
├── absentReasonNote      TEXT NULL                     -- optional free text (supplements controlled code)
├── swapId                UUID FK → LessonSwap NULL
├── compensatesLessonId   UUID FK → Lesson NULL         -- for COMPENSATORY lessons
├── schoolEventId         UUID FK → SchoolEvent NULL    -- for EVENT_SUSPENDED lessons
├── absenceRecordId       UUID FK → AbsenceRecord NULL  -- for EXCUSED_ABSENCE
├── loggedAt              TIMESTAMP NOT NULL             -- when teacher submitted the log
├── loggedByUserId        UUID FK → User NOT NULL
├── deviceTimestamp       TIMESTAMP NULL                 -- client-side timestamp (for offline entries)
├── syncedFromOffline     BOOLEAN DEFAULT FALSE
├── hodValidatedAt        TIMESTAMP NULL
├── hodValidatedBy        UUID FK → User NULL
├── hodValidationNote     TEXT NULL
├── hodValidationStatus   ENUM('PENDING','APPROVED','FLAGGED') DEFAULT 'PENDING'
├── isImmutable           BOOLEAN DEFAULT FALSE          -- TRUE after HOD approval
├── auditTrail            JSONB DEFAULT '[]'             -- array of status changes
└── UNIQUE(timetableSlotId, lessonDate)                 -- one lesson record per slot per day
```

---

## 3. Lesson Status Codes

All 13 possible statuses a lesson can hold:

| Status | Meaning | Counts Against Delivery? | Notes |
|---|---|---|---|
| `CONDUCTED` | Lesson was taught as scheduled | **No — full credit** | Requires topicCovered to be set |
| `MISSED` | No lesson; no valid reason linked | **Yes — full penalty** | Unexplained absence, logged by system if no entry by EOD |
| `MISSED_EMERGENCY` | Teacher had a mid-day emergency | **50% penalty** | reasonCode = EMERGENCY_DEPARTURE; no linked record required |
| `COMPENSATORY` | Make-up lesson for a previously missed slot | **Counted as delivery** | compensatesLessonId must link to a MISSED lesson; HOD must approve |
| `COMPENSATORY_LINKED` | Original missed lesson that now has a linked compensatory | **20% penalty** | Auto-updated when COMPENSATORY lesson is created and approved |
| `SWAPPED` | Another teacher covered this slot | **No penalty for scheduled teacher** | Requires LessonSwap record; coverer logs their own lesson |
| `EXCUSED_ABSENCE` | Medical, maternity, study leave, etc. | **Excluded from denominator** | Requires linked AbsenceRecord |
| `TOD_DUTY` | Teacher on Duty for the whole school on this day | **Excluded** | Requires a TodAssignment record for this teacher on this date |
| `HOD_DUTY` | Teacher in an official department meeting | **Excluded** | Requires a MeetingRecord for this time and date |
| `EXAM_DUTY` | Teacher invigilating a national or school exam | **Excluded** | Requires linked SchoolEvent of type NATIONAL_EXAM |
| `EVENT_SUSPENDED` | Whole-school event (games day, holiday, etc.) | **Excluded entirely** | SchoolEvent must exist for this date and cover this stream |
| `PARTIALLY_CONDUCTED` | Teacher present for part of day only | **Partial (50%)** | partialSlots JSON indicates which slots were taught |
| `CANCELLED` | Lesson officially cancelled by school administration | **Excluded** | Admin creates this; not available to teachers |

---

## 4. Reason Codes (Controlled Vocabulary)

When a lesson is not CONDUCTED, the teacher must select from a controlled list — not free text. This prevents vague or manipulable entries.

```
ReasonCode ENUM:
├── EMERGENCY_DEPARTURE        -- left school mid-day (personal emergency)
├── MEDICAL_ABSENCE            -- teacher ill (links to AbsenceRecord type=MEDICAL)
├── MATERNITY_LEAVE            -- (links to AbsenceRecord type=MATERNITY)
├── PATERNITY_LEAVE            -- (links to AbsenceRecord type=PATERNITY)
├── COMPASSIONATE_LEAVE        -- bereavement, family emergency
├── STUDY_LEAVE                -- approved professional development
├── SCHOOL_TRIP_CHAPERONE      -- teacher accompanying students on a school trip
├── GAMES_DUTY                 -- teacher supervising school games (SchoolEvent required)
├── TOD_DUTY                   -- Teacher on Duty (TodAssignment record required)
├── HOD_DEPARTMENT_MEETING     -- HOD-called meeting (MeetingRecord required)
├── SCHOOL_MEETING             -- whole-staff meeting (SchoolEvent required)
├── EXAM_INVIGILATION          -- invigilating exam (SchoolEvent required)
├── REPLACED_BY_SUBSTITUTE     -- supply/substitute teacher covered (LessonSwap required)
├── COMBINED_CLASS             -- teaching two classes together in one room
└── OTHER                      -- use sparingly; always requires a note; HOD must approve
```

> **Rule:** If reasonCode = `OTHER`, `absentReasonNote` is required (minimum 20 characters). All `OTHER` reasons are automatically flagged for HOD review regardless of other validation.

---

## 5. Supporting Entities

### 5.1 LessonSwap
```
LessonSwap
├── id                    UUID PK
├── originalTeacherId     UUID FK → Teacher
├── coveringTeacherId     UUID FK → Teacher
├── originalLessonId      UUID FK → Lesson NULL  -- may be set retroactively
├── coveringLessonId      UUID FK → Lesson NULL  -- set when covering teacher logs
├── date                  DATE NOT NULL
├── reason                TEXT NOT NULL
├── compensationPlanned   BOOLEAN DEFAULT FALSE
├── compensationDate      DATE NULL
├── createdBy             UUID FK → User
├── approvedByHod         BOOLEAN DEFAULT FALSE
├── hodApprovedAt         TIMESTAMP NULL
└── createdAt             TIMESTAMP
```
> **Covering teacher:** When a LessonSwap exists, the covering teacher logs a lesson against the original timetable slot. Their status is set to `CONDUCTED` with `deliveredById = coveringTeacherId`. The original teacher's lesson status is set to `SWAPPED`.

### 5.2 AbsenceRecord
```
AbsenceRecord
├── id              UUID PK
├── teacherId       UUID FK → Teacher
├── schoolId        UUID FK → School
├── startDate       DATE NOT NULL
├── endDate         DATE NOT NULL
├── type            ENUM('MEDICAL','MATERNITY','PATERNITY','COMPASSIONATE','STUDY_LEAVE','UNAUTHORIZED')
├── evidenceRef     VARCHAR(255) NULL    -- e.g. medical certificate number, letter reference
├── createdBy       UUID FK → User      -- admin who created this record
├── approvedBy      UUID FK → User NULL -- deputy principal approval for leave
└── notes           TEXT NULL
```

### 5.3 TodAssignment
```
TodAssignment
├── id          UUID PK
├── teacherId   UUID FK → Teacher
├── schoolId    UUID FK → School
├── date        DATE NOT NULL
├── createdBy   UUID FK → User
└── UNIQUE(schoolId, date, teacherId)
```
> **Pre-assignment rule:** A TodAssignment should be created before or on the day. It cannot be retroactively created by the teacher — only by admin or HOD.

### 5.4 MeetingRecord
```
MeetingRecord
├── id              UUID PK
├── departmentId    UUID FK → Department
├── calledBy        UUID FK → User        -- HOD who called the meeting
├── meetingDate     DATE NOT NULL
├── startTime       TIME NOT NULL
├── endTime         TIME NOT NULL
├── attendees       UUID[] NOT NULL       -- array of Teacher UUIDs
└── agenda          TEXT NULL
```

---

## 6. Validation Framework (5 Layers)

Every lesson log passes through all 5 layers before it is accepted.

---

### 6.1 Layer 1 — Client-Side Validation (App/Browser)

Applied before the request reaches the server. Prevents obviously invalid submissions.

| Rule | Error |
|---|---|
| `lessonDate` must not be in the future | "Cannot log a future lesson" |
| `topicCovered` is required if status = `CONDUCTED` | "Topic covered is required" |
| `reasonCode` is required if status ≠ `CONDUCTED` | "Reason is required" |
| If reasonCode = `OTHER`: `absentReasonNote` min 20 chars | "Please describe the reason in more detail" |
| Score fields: 0–100 range | "Score must be between 0 and 100" |

---

### 6.2 Layer 2 — API Gateway

Applied before the request reaches business logic.

| Rule | Error Code |
|---|---|
| JWT must be valid and not expired | `AUTH_TOKEN_EXPIRED` |
| JWT role must include TEACHER or admin | `AUTH_INSUFFICIENT_ROLE` |
| Rate limiting: max 60 lesson submissions per teacher per hour | `RATE_LIMIT_EXCEEDED` |
| Request body must be valid JSON matching schema | `INVALID_REQUEST_BODY` |

---

### 6.3 Layer 3 — Business Logic Validation

| Rule | Error Code |
|---|---|
| `timetableSlotId` must exist in the active TimetableVersion for this term | `LESSON_NOT_IN_TIMETABLE` |
| Teacher in JWT must match `scheduledTeacherId` of the TimetableSlot (unless admin) | `LESSON_NOT_YOUR_SLOT` |
| `lessonDate` must fall on the correct day of week for the TimetableSlot | `LESSON_WRONG_DAY` |
| `lessonDate` must not be more than 48 hours in the past (offline exception: see Section 9) | `LESSON_TOO_LATE_TO_LOG` |
| Only one Lesson record per `(timetableSlotId, lessonDate)` — no duplicates | `LESSON_ALREADY_LOGGED` |
| If status = `SWAPPED`: a LessonSwap record must exist | `LESSON_SWAP_RECORD_REQUIRED` |
| If status = `EXCUSED_ABSENCE`: an AbsenceRecord must exist covering this date | `LESSON_ABSENCE_RECORD_REQUIRED` |
| If status = `TOD_DUTY`: a TodAssignment must exist for this teacher on this date | `LESSON_TOD_RECORD_REQUIRED` |
| If status = `HOD_DUTY`: a MeetingRecord must exist for this deptId on this date, teacher in attendees | `LESSON_MEETING_RECORD_REQUIRED` |
| If status = `EXAM_DUTY`: a SchoolEvent of type `NATIONAL_EXAM` must cover this date | `LESSON_EXAM_EVENT_REQUIRED` |
| If status = `EVENT_SUSPENDED`: a SchoolEvent must cover this date and stream | `LESSON_EVENT_RECORD_REQUIRED` |
| If status = `COMPENSATORY`: `compensatesLessonId` must point to a MISSED lesson by this teacher | `COMPENSATORY_MISSED_LESSON_INVALID` |
| Assessment score must be 0–100 | `ASSESSMENT_SCORE_OUT_OF_RANGE` |
| `lessonDate` must fall within the active Term's startDate–endDate | `LESSON_OUTSIDE_TERM` |

---

### 6.4 Layer 4 — HOD Validation Workflow

After a lesson is logged, it enters a pending state for HOD review. HOD validates weekly in batch.

**HOD sees (for their department teachers):**
- All lesson logs from the past week with status `hodValidationStatus = PENDING`
- Highlighted: any log that was auto-flagged by Layer 5
- For each log: teacher name, class, subject, date, topic covered, status, reason code

**HOD actions per log:**

| Action | Effect |
|---|---|
| `APPROVE` | `hodValidationStatus = APPROVED`, `hodValidatedAt = now()`, `hodValidatedBy = hodId`, `isImmutable = TRUE` |
| `FLAG` | `hodValidationStatus = FLAGGED`, HOD adds a note. Log is sent back. Teacher can resubmit with correction. |
| `REJECT` | Status changes to `MISSED` (if previously claimed as conducted). HOD note required. |

**Immutability rule:** Once `isImmutable = TRUE`, no field can be updated via the standard API. Corrections require an explicit override endpoint accessible only to DEPUTY_PRINCIPAL, which creates a new audit log entry referencing the original record.

---

### 6.5 Layer 5 — Consistency Checker (Cross-Check Engine)

Runs automatically after every write. Generates flags for HOD review when detected.

| Inconsistency | Detection Rule | Flag Generated |
|---|---|---|
| Lesson logged but teacher marked absent | Lesson.status = CONDUCTED AND TeacherAttendance.status = ABSENT for same date | `TIMETABLE_MISMATCH` |
| Lesson NOT logged but teacher marked present | TimetableSlot exists for this teacher/day AND no Lesson row exists AND TeacherAttendance = PRESENT | `NO_DATA_LOGGED` |
| Compensatory lesson topic doesn't relate to original | Detected by HOD only (system flags for HOD attention; cannot auto-detect topic relevance) | HOD flag only |
| Syllabus coverage growing without lesson logs | Teacher's syllabus % increased in the week but fewer lessons conducted than previous week | `SUSPICIOUS_COVERAGE_GROWTH` |
| Same teacher claims TOD on a day they also logged a lesson as conducted | TodAssignment.teacherId = Lesson.teacher, same date, Lesson.status = CONDUCTED | `TOD_LESSON_CONFLICT` |
| More lessons logged than timetable slots for the day | Count(Lesson records for this teacher on this date) > Count(TimetableSlots for this teacher on this date) | `EXCESS_LESSON_LOGS` |

All consistency check flags are written to the AuditLog and surfaced on the HOD dashboard for review.

---

## 7. The Daily Logging Flow (Teacher Experience)

This is the primary interaction the teacher has with the system — designed for < 30 seconds per lesson.

```
STEP 1: Teacher opens app
    → App shows today's scheduled lessons, auto-populated from TimetableSlot table
    → Each slot shows: time, subject, class
    → Lessons already logged today are pre-filled and marked

STEP 2: For each lesson slot, teacher fills:
    [1] Was lesson conducted?  ● Yes  ○ No
    [2] If Yes → Topic covered: [________________]  (short text, required)
    [3] If Yes → Assignment given?  ● Yes  ○ No
    [4] If No  → Reason: [dropdown of ReasonCode options]
    [5] If No + OTHER → Please describe: [text, min 20 chars]

STEP 3: Teacher taps Submit
    → Client-side validation (Layer 1)
    → If online: submitted to API immediately
    → If offline: stored locally, queued for sync

STEP 4: On submission success
    → Lesson record created
    → Consistency checker runs (Layer 5)
    → Teacher sees: green checkmark on that slot
    → If assignment given = YES: assignment tracking record auto-created

STEP 5: End of day
    → Any slots with no log: auto-flagged as MISSING
    → System sends notification (push or in-app): "You have X unlogged lessons today"
    → Teacher has until midnight +12 hours to submit (if online)
    → After 48 hours without log: the slot is permanently marked MISSED
      and cannot be self-corrected (requires HOD manual entry)
```

---

## 8. Assignment Auto-Tracking

When a teacher logs a lesson with `assignmentGiven = TRUE`, the system auto-creates:

```
Assignment
├── id              UUID PK
├── lessonId        UUID FK → Lesson
├── teacherId       UUID FK → Teacher
├── subjectGroupId  UUID FK → SubjectGroup
├── givenAt         DATE NOT NULL        -- lessonDate
├── expectedMarkBy  DATE NOT NULL        -- givenAt + assignmentSlaDays (from ScoringConfig)
├── markedAt        DATE NULL            -- set when teacher marks as returned
├── submissionRate  DECIMAL NULL         -- % of students who submitted (teacher enters when marking)
└── notes           TEXT NULL
```

**Marking flow:**
```
Teacher opens app → "Assignments" tab
    → Sees list of pending assignments (unmarked)
    → Selects assignment → enters:
        [1] Date marked: [date picker, cannot be before givenAt]
        [2] Submission rate: [0-100%]
        [3] Optional note
    → Submits → assignment.markedAt and submissionRate updated
    → ASSIGNMENT_DELAY flag auto-dismissed if this was the trigger
```

---

## 9. Offline Entry & Sync

### 9.1 Local Storage
The PWA stores pending lesson logs in **IndexedDB** using the same data structure as the server payload. Each queued entry has:
```json
{
  "queueId": "local-uuid",
  "timetableSlotId": "uuid",
  "lessonDate": "2025-05-14",
  "status": "CONDUCTED",
  "topicCovered": "Quadratic equations - factorisation",
  "assignmentGiven": true,
  "deviceTimestamp": "2025-05-14T09:45:22+03:00",
  "syncStatus": "PENDING"
}
```

### 9.2 Sync Trigger
- On every connectivity restoration (Service Worker detects online event)
- On app open (if pending entries exist)
- Background sync every 15 minutes when online

### 9.3 Sync Rules

| Rule | Detail |
|---|---|
| Timestamp used by server | `deviceTimestamp` (client time of submission), not sync time |
| Tolerance window | Server accepts entries where `deviceTimestamp` is within ±2 hours of the TimetableSlot's scheduled time |
| Late sync (< 48 hours old) | Accepted normally; flagged for HOD awareness in the validation queue |
| Very late sync (> 48 hours old) | Entry is held in `PENDING_LATE_APPROVAL` status; requires HOD explicit approval before it is treated as CONDUCTED |
| Conflict (duplicate slot) | Server rejects with `LESSON_ALREADY_LOGGED`; client presents conflict to user |
| Sync UI | Teacher always sees: "X entries pending sync" in app navigation |

### 9.4 Conflict Resolution

If a Lesson record already exists for the same `(timetableSlotId, lessonDate)` when a synced entry arrives:
- If existing record was `hodValidationStatus = APPROVED` (immutable) → reject the synced entry; surface error to teacher
- If existing record was `PENDING` → reject the synced entry; surface conflict to teacher to resolve manually
- The older entry (from original sync attempt) takes precedence; teacher can choose to update via the normal edit flow within the 48-hour window

---

## 10. AuditLog Generation

Every write to any Lesson-related entity generates an immutable AuditLog entry. The AuditLog table is write-only from the application; no UPDATE or DELETE is ever issued against it.

```
AuditLog
├── id              UUID PK
├── entityType      VARCHAR(50) NOT NULL    -- 'lesson', 'assignment', 'lesson_swap', etc.
├── entityId        UUID NOT NULL
├── action          ENUM('CREATE','UPDATE','VALIDATE','FLAG','OVERRIDE') NOT NULL
├── actorId         UUID FK → User NOT NULL
├── actorRole       VARCHAR(50) NOT NULL    -- role used at time of action
├── schoolId        UUID FK → School
├── timestamp       TIMESTAMP NOT NULL DEFAULT NOW()
├── previousValue   JSONB NULL              -- serialised before-state
└── newValue        JSONB NOT NULL          -- serialised after-state
```

**Every AuditLog entry is:**
- Never deleted — no DELETE statement ever issued against this table
- Never updated — corrections create a new entry with `action = 'OVERRIDE'` referencing the original
- Accessible to DEPUTY_PRINCIPAL and above
- Written inside the same database transaction as the primary write (atomicity guarantee)

---

## 11. Anti-Gaming Controls

| Risk | Control |
|---|---|
| Teacher bulk-logs all past lessons at end of week | 48-hour window enforced; past-date entries beyond 48 hours require HOD manual entry |
| Teacher logs lessons for slots not in timetable | Layer 3 validation cross-checks every entry against active TimetableVersion |
| Teacher self-assigns TOD to excuse multiple days | TodAssignment must be created by admin or HOD, not teacher. No self-assignment |
| HOD approves their own teacher without review | HOD approval is timestamped and tracked; Deputy Principal can audit all approvals; random flagging for Deputy review is configurable |
| Compensatory lesson to inflate delivery rate | Must link to a real MISSED lesson; HOD must approve; topic must be related (HOD judgment) |
| Teacher claims COMBINED_CLASS to inflate conduct count | COMBINED_CLASS status requires admin to confirm the merging; creates one Lesson per class taught |
| Sync-then-backdate attack | deviceTimestamp validated against ±2 hours of scheduled slot time; server timestamp recorded at sync time in separate field |

---

## 12. API Endpoints

### Lesson Logging
```
POST   /api/v1/lessons                              → Log a lesson
GET    /api/v1/lessons?teacherId=&date=&termId=     → Get lesson logs
GET    /api/v1/lessons/{id}                         → Get single lesson detail
PATCH  /api/v1/lessons/{id}                         → Update lesson (within 48h, before HOD approval)
```

### HOD Validation
```
GET    /api/v1/lessons/pending-validation?deptId=   → Lessons awaiting HOD approval this week
PATCH  /api/v1/lessons/{id}/validate                → HOD approves, flags, or rejects
GET    /api/v1/lessons/flagged?deptId=              → View flagged lessons
```

### Lesson Swap Management
```
POST   /api/v1/lesson-swaps                         → Create a swap record
GET    /api/v1/lesson-swaps?teacherId=              → View swaps (as original or covering)
PATCH  /api/v1/lesson-swaps/{id}/approve            → HOD approves the swap
```

### Absence Records (Admin)
```
POST   /api/v1/absence-records                      → Log an extended absence
GET    /api/v1/absence-records?teacherId=           → Get absences for teacher
PATCH  /api/v1/absence-records/{id}                 → Update end date or evidence ref
```

### TOD Assignments (Admin/HOD)
```
POST   /api/v1/tod-assignments                      → Assign teacher to TOD duty
GET    /api/v1/tod-assignments?date=                → Who is on TOD today
DELETE /api/v1/tod-assignments/{id}                 → Remove TOD assignment
```

### Meetings (HOD)
```
POST   /api/v1/meetings                             → Log a department meeting
GET    /api/v1/meetings?deptId=&date=               → View meetings for dept
```

### Assignments
```
GET    /api/v1/assignments?teacherId=&termId=        → List all assignments
PATCH  /api/v1/assignments/{id}/marked               → Mark assignment as returned
```

### Assessments
```
POST   /api/v1/assessments                           → Enter test/quiz results
GET    /api/v1/assessments?teacherId=&subjectId=     → View assessments
```

### Request / Response Examples

**POST /api/v1/lessons**
```json
Request:
{
  "timetableSlotId": "uuid",
  "lessonDate": "2025-05-14",
  "status": "CONDUCTED",
  "topicCovered": "Quadratic equations — solving by factorisation",
  "startDelayMinutes": 3,
  "assignmentGiven": true
}

Response 201:
{
  "id": "uuid",
  "timetableSlotId": "uuid",
  "lessonDate": "2025-05-14",
  "status": "CONDUCTED",
  "topicCovered": "Quadratic equations — solving by factorisation",
  "hodValidationStatus": "PENDING",
  "assignmentCreated": true,
  "assignmentId": "uuid",
  "consistencyFlags": []
}
```

**POST /api/v1/lessons — missed with reason**
```json
Request:
{
  "timetableSlotId": "uuid",
  "lessonDate": "2025-05-14",
  "status": "MISSED_EMERGENCY",
  "reasonCode": "EMERGENCY_DEPARTURE"
}

Response 201:
{
  "id": "uuid",
  "status": "MISSED_EMERGENCY",
  "hodValidationStatus": "PENDING",
  "consistencyFlags": ["NO_LINKED_ABSENCE_RECORD"],
  "warning": "This entry has been logged but requires HOD review. No emergency absence record was found."
}
```

**PATCH /api/v1/lessons/{id}/validate — HOD approves**
```json
Request:
{
  "action": "APPROVE",
  "note": null
}

Response 200:
{
  "id": "uuid",
  "hodValidationStatus": "APPROVED",
  "hodValidatedAt": "2025-05-19T10:32:00Z",
  "isImmutable": true
}
```

---

## 13. Key Design Decisions

| Decision | Rationale |
|---|---|
| One Lesson record per (timetableSlotId, lessonDate) | Prevents duplicate logging; the timetable slot is the unique anchor |
| Status is a controlled enum, not free text | Makes scoring and filtering deterministic; prevents manipulation via vague descriptions |
| Reason codes are a controlled vocabulary | Free-text reasons are ungovernable at scale and unauditable for HR |
| 48-hour logging window | Balances flexibility (offline, busy days) with integrity (prevents retroactive manipulation) |
| HOD validation makes records immutable | Once approved, records become evidence-grade — no further modification is possible without a Deputy override and audit entry |
| Device timestamp preserved separately from server timestamp | Enables offline entries to be correctly dated while maintaining server-side auditability |
| Assignment auto-created on lesson log | Reduces teacher input burden; ensures every stated assignment is tracked from the moment it's given |
| Consistency checker runs after every write | Integrity must be checked in near-real-time, not just at HOD validation time |

---

*End of Spec 04 — Lesson Logging & Validation*
