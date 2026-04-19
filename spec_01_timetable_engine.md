# Module Spec 01 — Timetable Engine
## Real-Time Evidence-Based School Performance & Decision Support System

> **Status:** Pre-development specification
> **Audience:** Backend developers, timetable UI developers
> **Depends on:** School structure setup (School, Stream, Subject, Teacher, TeachingAssignment entities)
> **Feeds into:** Lesson Logging & Validation (Spec 04), Scoring Engine (Spec 02)

---

## 1. Purpose & Scope

The Timetable Engine is the **anchor of the entire system**. It defines what *should* happen — the expected teaching schedule. Every lesson log is validated against it. Every productivity metric is measured against it. If the timetable is wrong, all downstream data is wrong.

### What this module does:
1. Receives school structure (classes, streams, subjects, teachers, teaching assignments)
2. Accepts scheduling rules defined by the admin
3. Generates a valid draft timetable that satisfies all hard constraints
4. Detects and reports conflicts
5. Allows manual adjustment with real-time conflict checking
6. Publishes the timetable (versioned)
7. Integrates with the school calendar (blocks events, holidays)
8. Generates downloadable views (by class, by teacher, bulk)
9. Supports mid-term changes via versioning

### What this module does NOT do:
- It does not track actual lesson delivery (that is Spec 04)
- It does not calculate scores (that is Spec 02)
- It does not manage student enrollment (that is the User & Roles spec)

---

## 2. Prerequisite Entities (Must Exist Before Timetabling)

These entities must be created by the admin before the timetable engine can run.

### 2.1 School
```
School
├── id              UUID PK
├── name            VARCHAR(255) NOT NULL
├── location        VARCHAR(255)
├── type            ENUM('DAY', 'BOARDING', 'MIXED') NOT NULL
├── timezone        VARCHAR(50) NOT NULL DEFAULT 'Africa/Nairobi'
├── isActive        BOOLEAN DEFAULT TRUE
└── createdAt       TIMESTAMP
```

### 2.2 AcademicClass
Represents a year level (Form 1, Form 2, Form 3, Form 4).
```
AcademicClass
├── id              UUID PK
├── schoolId        UUID FK → School
├── form            INT NOT NULL           -- 1, 2, 3, or 4
├── year            INT NOT NULL           -- academic year e.g. 2025
└── UNIQUE(schoolId, form, year)
```

### 2.3 Stream
The actual unit students and timetables are organised around. A stream is a section within a form (e.g. Form 3 East).
```
Stream
├── id              UUID PK
├── academicClassId UUID FK → AcademicClass
├── name            VARCHAR(50) NOT NULL   -- "East", "West", "North", "A", "B"
├── classTeacherId  UUID FK → Teacher NULL -- assigned separately
└── studentCapacity INT
```

### 2.4 Subject
```
Subject
├── id                UUID PK
├── schoolId          UUID FK → School
├── departmentId      UUID FK → Department
├── name              VARCHAR(100) NOT NULL
├── code              VARCHAR(20)            -- e.g. "MATH", "PHY"
├── type              ENUM('COMPULSORY', 'ELECTIVE') NOT NULL
├── difficultyWeight  DECIMAL(3,2) DEFAULT 1.00  -- used in scoring fairness adjustment
├── requiresLab       BOOLEAN DEFAULT FALSE
└── requiresTeacher   BOOLEAN DEFAULT TRUE   -- FALSE for PE/CRE when no dedicated teacher assigned
```

> **PE / Physical Education rule:** PE is a COMPULSORY subject with `requiresTeacher = FALSE`. It appears on every stream's timetable once per week on a random day. No TeachingAssignment is required. No teacher is assigned to the TimetableSlot. Lesson delivery scoring is excluded for PE slots — they are tracked for scheduling completeness only.

### 2.5 SubjectGroup
The specific group of students taking a subject together. For compulsory subjects: one group per stream. For electives: may span multiple streams.
```
SubjectGroup
├── id          UUID PK
├── subjectId   UUID FK → Subject
├── name        VARCHAR(100)     -- e.g. "Biology Group A", "Form 3 East - Math"
├── streamIds   UUID[]           -- array of stream IDs (for cross-stream electives)
└── maxSize     INT
```

### 2.6 Teacher
```
Teacher
├── id           UUID PK
├── userId       UUID FK → User UNIQUE
├── schoolId     UUID FK → School
├── staffNumber  VARCHAR(50) UNIQUE
├── departmentId UUID FK → Department NULL
└── isActive     BOOLEAN DEFAULT TRUE
```

### 2.7 TeachingAssignment
The binding of Teacher → SubjectGroup. This is what determines who teaches what to whom.
```
TeachingAssignment
├── id             UUID PK
├── teacherId      UUID FK → Teacher
├── subjectGroupId UUID FK → SubjectGroup
├── schoolId       UUID FK → School
├── termId         UUID FK → Term
├── validFrom      DATE NOT NULL
├── validTo        DATE NULL     -- NULL means active until term end
└── UNIQUE(teacherId, subjectGroupId, termId)
```
> **Mid-term change rule:** When a teacher is reassigned, set `validTo` on the existing record and create a new TeachingAssignment for the replacement teacher with `validFrom` = changeover date. The old record is never deleted.

### 2.8 Term
```
Term
├── id          UUID PK
├── schoolId    UUID FK → School
├── name        VARCHAR(50)     -- e.g. "Term 1 2025"
├── startDate   DATE NOT NULL
├── endDate     DATE NOT NULL
├── isActive    BOOLEAN DEFAULT FALSE
└── UNIQUE(schoolId, name)
```
> Only one term per school can be `isActive = TRUE` at a time.

---

## 3. Scheduling Rules Configuration

Before generation, the admin defines the rules the engine must follow. The configuration uses a **Day Template** approach — the admin defines the structure of a school day as a sequence of named blocks. This captures the Kenya school day pattern in a way that is clear, visual, and adjustable.

---

### 3.1 The Kenya School Day — Standard Pattern

This is the reference day structure that will be **pre-seeded** when a school is created. All values are editable. The engine uses whatever the admin has configured.

```
08:00 - 08:40  │ LESSON 1  (40 min)
08:40 - 09:20  │ LESSON 2  (40 min)
09:20 - 09:35  │ MORNING BREAK  (15 min)  ← configurable: 10–20 min
09:35 - 10:15  │ LESSON 3  (40 min)
10:15 - 10:55  │ LESSON 4  (40 min)
10:55 - 11:25  │ SHORT BREAK  (30 min)  ← configurable: 10–30 min
11:25 - 12:05  │ LESSON 5  (40 min)
12:05 - 12:45  │ LESSON 6  (40 min)
12:45 - 13:25  │ LESSON 7  (40 min)
13:25 - 14:00  │ LUNCH  (35 min, ends at 14:00)
14:00 - 14:40  │ LESSON 8  (40 min)
14:40 - 15:20  │ LESSON 9  (40 min)
15:20 - 16:00  │ LESSON 10 (40 min)
16:00 - 17:30  │ GAMES / EVENING ACTIVITY
─────────────────────────────────────────
17:30          │ DAY STUDENTS DEPART
               │ BOARDING STUDENTS → Supper
19:00 - 21:30  │ NIGHT PREPS (boarding only)  ← end time varies by school
```

**Total academic slots per day:** 10 (7 morning + 3 afternoon)
**Total academic slots per week (Mon–Fri):** up to 50 per stream

> All times are defaults — admin can shift any block. The only firm rules are: day starts ≥ 07:00, day ends ≤ 18:00, no lesson slot overlaps a break.

---

### 3.2 DayTemplate Entity

A DayTemplate defines the structure of a single day — as a sequence of DayBlock rows. The admin creates one template for **weekdays** (Mon–Fri) and optionally a separate one for **weekends** (Sat, and Sun for boarding).

```
DayTemplate
├── id              UUID PK
├── configId        UUID FK → SchedulingConfig
├── name            VARCHAR(100) NOT NULL   -- e.g. "Standard Weekday", "Saturday"
├── appliesTo       INT[] NOT NULL          -- day numbers: [1,2,3,4,5] or [6] or [7]
├── dayStartTime    TIME NOT NULL DEFAULT '08:00'
├── dayEndTime      TIME NOT NULL DEFAULT '17:30'  -- when students must leave
├── eveningStartTime TIME NULL              -- boarding: night prep start
├── eveningEndTime  TIME NULL              -- boarding: night prep end
└── isDefault       BOOLEAN DEFAULT FALSE  -- the template used if no specific override
```

---

### 3.3 DayBlock Entity

A DayTemplate is made of DayBlocks — each block is either an **academic period**, a **break**, a **lunch**, a **games slot**, or a **boarding evening activity**.

```
DayBlock
├── id              UUID PK
├── templateId      UUID FK → DayTemplate
├── blockType       ENUM(
│                     'ACADEMIC',          -- a teachable lesson slot
│                     'BREAK',             -- short break; no lessons
│                     'LUNCH',             -- lunch break
│                     'GAMES',             -- games / sports / PE activities
│                     'BOARDING_EVENING'   -- night prep, devotion, etc.
│                   ) NOT NULL
├── name            VARCHAR(100)           -- e.g. "Lesson Period", "Morning Break", "Lunch", "Games"
├── startTime       TIME NOT NULL
├── endTime         TIME NOT NULL
├── order           INT NOT NULL           -- display sequence within day
└── isFixed         BOOLEAN DEFAULT FALSE  -- TRUE = admin cannot move this block (e.g. Lunch fixed at 14:00)
```

**Pre-seeded blocks for the standard Kenya weekday:**

| Order | Type | Name | Start | End |
|---|---|---|---|---|
| 1 | ACADEMIC | Lesson Period | 08:00 | 08:40 |
| 2 | ACADEMIC | Lesson Period | 08:40 | 09:20 |
| 3 | BREAK | Morning Break | 09:20 | 09:35 |
| 4 | ACADEMIC | Lesson Period | 09:35 | 10:15 |
| 5 | ACADEMIC | Lesson Period | 10:15 | 10:55 |
| 6 | BREAK | Short Break | 10:55 | 11:25 |
| 7 | ACADEMIC | Lesson Period | 11:25 | 12:05 |
| 8 | ACADEMIC | Lesson Period | 12:05 | 12:45 |
| 9 | ACADEMIC | Lesson Period | 12:45 | 13:25 |
| 10 | LUNCH | Lunch | 13:25 | 14:00 |
| 11 | ACADEMIC | Lesson Period | 14:00 | 14:40 |
| 12 | ACADEMIC | Lesson Period | 14:40 | 15:20 |
| 13 | ACADEMIC | Lesson Period | 15:20 | 16:00 |
| 14 | GAMES | Games / Sports | 16:00 | 17:30 |

> The timetable engine uses only `ACADEMIC` blocks as placeable lesson slots. `BREAK`, `LUNCH`, `GAMES`, and `BOARDING_EVENING` blocks are automatically blocked — no lesson can be placed there.

---

### 3.4 Weekend DayTemplate

Boarding schools have a weekend structure that differs from the weekday. The admin creates a separate DayTemplate with `appliesTo = [6]` (Saturday) and/or `[7]` (Sunday).

Typical Saturday pattern (boarding school):

```
08:00 - 10:00  │ GUIDED STUDY / PREPS
10:00 - 10:20  │ BREAK
10:20 - 12:00  │ GUIDED STUDY / PREPS
12:00 - 14:00  │ LUNCH + FREE TIME
14:00 - 17:30  │ GAMES / SPORTS / CLUBS
17:30 - 19:00  │ SUPPER
19:00 - 21:00  │ EVENING STUDY
```

> Weekend academic lesson slots (if any — e.g. extra preps for Form 4) are created as `ACADEMIC` DayBlocks in the Saturday template. The timetable engine can place lessons here only if a SubjectFrequency rule explicitly specifies the subject can appear on weekends.

---

### 3.5 SchedulingConfig Entity

Top-level configuration for the term. References DayTemplates for the actual day structure.

```
SchedulingConfig
├── id                      UUID PK
├── schoolId                UUID FK → School
├── termId                  UUID FK → Term
├── lessonDurationMinutes   INT NOT NULL DEFAULT 40
├── workingDays             INT[] NOT NULL DEFAULT '{1,2,3,4,5}'   -- Mon=1...Sun=7
├── weekendEnabled          BOOLEAN DEFAULT FALSE    -- TRUE for boarding schools with Sat timetable
├── boardingMode            BOOLEAN DEFAULT FALSE    -- TRUE = evening preps in DayTemplate
├── createdAt               TIMESTAMP
└── updatedAt               TIMESTAMP
```

---

### 3.6 SubjectFrequency Entity

How many lessons per week each subject requires, per academic class.

```
SubjectFrequency
├── id                UUID PK
├── configId          UUID FK → SchedulingConfig
├── subjectId         UUID FK → Subject
├── academicClassId   UUID FK → AcademicClass
├── lessonsPerWeek    INT NOT NULL
├── allowDouble       BOOLEAN DEFAULT FALSE
├── doubleType        ENUM('CONSECUTIVE', 'SPLIT_SAME_DAY', 'EITHER') NULL
├── maxPerDay         INT DEFAULT 1
└── allowWeekend      BOOLEAN DEFAULT FALSE    -- can this subject be placed on Saturday?
```

---

### 3.7 SchedulingPreference Entity (Soft Constraints)

```
SchedulingPreference
├── id              UUID PK
├── configId        UUID FK → SchedulingConfig
├── subjectId       UUID FK → Subject NULL    -- NULL = applies to all
├── preferredBlock  ENUM('FIRST_MORNING',     -- lessons 1-2
│                        'SECOND_MORNING',    -- lessons 3-4
│                        'PRE_LUNCH',         -- lessons 5-7
│                        'AFTERNOON',         -- lessons 8-10
│                        'ANY') DEFAULT 'ANY'
├── avoidAfterLunch BOOLEAN DEFAULT FALSE     -- avoid first slot after lunch
├── avoidLast       BOOLEAN DEFAULT FALSE     -- avoid last slot of day
├── avoidFirst      BOOLEAN DEFAULT FALSE     -- avoid first slot of day
└── priority        INT DEFAULT 5            -- 1=low, 10=high
```

> **Preference examples:**
> - Sciences (Biology, Chemistry, Physics): prefer `FIRST_MORNING` or `SECOND_MORNING` — sciences are better absorbed with a fresh mind
> - Mathematics: prefer `FIRST_MORNING` or `SECOND_MORNING`
> - Languages (Kiswahili, English): flexible — `ANY`
> - Physical Education: placed in `GAMES` block only — not an ACADEMIC slot

---

### 3.8 EveningSlotConfig Entity

Boarding school evening activities (devotion, guidance/counselling, night preps). Placed in `BOARDING_EVENING` blocks.

```
EveningSlotConfig
├── id          UUID PK
├── configId    UUID FK → SchedulingConfig
├── name        VARCHAR(100)    -- "Devotion", "G/C Session", "Night Preps", "Guided Study"
├── dayOfWeek   INT NOT NULL    -- 1=Mon ... 7=Sun
├── startTime   TIME NOT NULL
├── endTime     TIME NOT NULL
└── mandatory   BOOLEAN DEFAULT TRUE
```

---

## 4. Constraint Rules (Hard vs Soft)

### 4.0 Parallel Elective Slots (Kenya-Specific Model)

In Kenyan secondary schools, **elective subjects are offered at the same time**. During a designated period (e.g. Lesson 7, every Tuesday), all elective options run simultaneously in different rooms. Each student attends whichever elective they are enrolled in.

**Example:**
```
Tuesday, Lesson 7 (12:45–13:25) — Parallel Elective Period:
  Room A: Agriculture     — 22 students from Forms 3 & 4, Teacher A
  Room B: Home Science    — 18 students from Forms 3 & 4, Teacher B
  Room C: Computer Studies— 15 students from Forms 3 & 4, Teacher C
  Room D: Art & Design    — 12 students from Forms 3 & 4, Teacher D
```

All four subjects are scheduled at the **same day and time**. Each student is enrolled in exactly one. This is intentional — it is NOT a conflict.

**What the system must support:**
1. Admin designates one or more time slots per week as **Parallel Elective Slots**
2. Multiple elective SubjectGroups are assigned to the same slot (same day + time)
3. Each SubjectGroup has its own teacher — teachers are separated by room
4. Student enrollment: each student is enrolled in exactly ONE SubjectGroup from the elective set
5. **Conflict check changes for electives:**
   - Teacher conflict: still enforced — Teacher A cannot teach Chemistry AND Agriculture at 12:45 (standard check)
   - Student clash CHANGED: a student clash only exists if the student is enrolled in **TWO or more** elective groups scheduled at the same time. One enrollment = no clash.
   - Stream double-booking does NOT apply to parallel electives — streams *intentionally* split across rooms

### ParallelElectiveSlot Entity
```
ParallelElectiveSlot
├── id              UUID PK
├── configId        UUID FK → SchedulingConfig
├── dayOfWeek       INT NOT NULL          -- which day this parallel period falls on
├── startTime       TIME NOT NULL         -- must match a DayBlock of type ACADEMIC
├── endTime         TIME NOT NULL
├── label           VARCHAR(100)          -- e.g. "Elective Period", "Par-Time"
└── academicClassId UUID FK → AcademicClass NULL  -- NULL = applies to all forms
```

When a TimetableSlot is created for an elective subject group and the (day, startTime) matches a ParallelElectiveSlot:
- The stream double-booking check is **skipped** for that slot
- The student elective clash check is **run per student** (student must not be in 2+ elective groups at this time)
- The teacher conflict check **always runs** (teachers are never shared across rooms)

---

### 4.1 Hard Constraints — Engine MUST NOT violate these

| Constraint | Rule |
|---|---|
| No teacher double-booking | A teacher cannot appear in two TimetableSlots with overlapping times on the same day — including across electives |
| No stream double-booking | A stream cannot have two subjects scheduled at the same time — **EXCEPT** during a ParallelElectiveSlot (intentional split) |
| No student double-elective | A student enrolled in two elective groups cannot have both groups scheduled at the same time (even if they are parallel elective slots) |
| Lesson within school hours | All slots must fall within the DayTemplate's ACADEMIC blocks |
| No overlap with breaks | No lesson slot can overlap with a BREAK, LUNCH, or GAMES block |
| Frequency must be met | Total scheduled slots per week must equal `SubjectFrequency.lessonsPerWeek` |
| Double lesson pairing | If `allowDouble = TRUE`: two slots must be adjacent (CONSECUTIVE) or on same day (SPLIT_SAME_DAY) |
| TeachingAssignment must exist | A TimetableSlot with a teacher can only be created if a TeachingAssignment exists — except for `requiresTeacher = FALSE` subjects |

### 4.2 Soft Constraints — Engine SHOULD satisfy, but may override if no valid solution exists

| Preference | Rule |
|---|---|
| Subject time preference | If `preferredTime = MORNING` for Math, attempt to place math slots before midday |
| Avoid first/last | If `avoidLast = TRUE`, attempt not to schedule that subject in the last slot |
| Spread across week | Avoid placing all lessons for one subject on consecutive days where possible |
| Even distribution | Distribute a teacher's load as evenly as possible across the week |

---

## 5. TimetableSlot Entity

This is the core output of the engine. Each row represents one scheduled period.

```
TimetableSlot
├── id                    UUID PK
├── timetableVersionId    UUID FK → TimetableVersion
├── teachingAssignmentId  UUID FK → TeachingAssignment
├── dayOfWeek             INT NOT NULL           -- 1=Mon, 2=Tue, ... 5=Fri
├── startTime             TIME NOT NULL
├── endTime               TIME NOT NULL
├── roomId                UUID NULL              -- optional room assignment
├── pairId                UUID NULL              -- links two slots that form a double lesson
├── pairPosition          ENUM('FIRST','SECOND') NULL
├── slotType              ENUM('ACADEMIC','EVENING_ACTIVITY') DEFAULT 'ACADEMIC'
└── createdAt             TIMESTAMP
```

### 5.1 TimetableVersion Entity
Every published timetable is a version. Old versions are never deleted.
```
TimetableVersion
├── id            UUID PK
├── schoolId      UUID FK → School
├── termId        UUID FK → Term
├── versionNumber INT NOT NULL
├── status        ENUM('DRAFT', 'REVIEW', 'PUBLISHED', 'SUPERSEDED')
├── publishedAt   TIMESTAMP NULL
├── publishedBy   UUID FK → User NULL
├── changeReason  TEXT NULL        -- for mid-term versions, explain why
└── createdAt     TIMESTAMP
```
> **Versioning rule:** When a mid-term change occurs, the current PUBLISHED version is marked SUPERSEDED and a new version is created from DRAFT, incorporating the change. Only one version per term can be PUBLISHED at a time.

---

## 6. School Calendar & Event Integration

### 6.1 SchoolEvent Entity
```
SchoolEvent
├── id               UUID PK
├── schoolId         UUID FK → School
├── termId           UUID FK → Term
├── name             VARCHAR(200) NOT NULL
├── type             ENUM(
│                       'PUBLIC_HOLIDAY',
│                       'GAMES_DAY',
│                       'DRAMA_FESTIVAL',
│                       'NATIONAL_EXAM',
│                       'SCHOOL_TRIP',
│                       'ACADEMIC_MEETING',
│                       'MID_TERM_BREAK',
│                       'OTHER'
│                   ) NOT NULL
├── dateStart        DATE NOT NULL
├── dateEnd          DATE NOT NULL
├── affectedStreams  UUID[] NULL      -- NULL = affects entire school
├── affectedRoles   VARCHAR[] NULL   -- NULL = affects everyone
├── createdBy        UUID FK → User
└── createdAt        TIMESTAMP
```

**Event impact rule:**
- When a SchoolEvent covers a date, all TimetableSlots for affected streams on that date are automatically treated as `EVENT_SUSPENDED` in the Lesson table
- Lessons in this status: neither for nor against any teacher in scoring
- Admin must create the event **before** the affected date. If created retroactively, all affected lesson records require HOD sign-off before their status is updated (this creates an audit trail)

---

## 7. Conflict Detection Logic

The engine runs conflict detection at two points:
1. **During generation** — prevents the draft from containing conflicts
2. **During manual adjustment** — checks every drag-and-drop move in real time

### 7.1 Teacher Conflict Check
```
SELECT COUNT(*) FROM timetable_slots ts
JOIN teaching_assignments ta ON ta.id = ts.teaching_assignment_id
JOIN subject_groups sg ON sg.id = ta.subject_group_id
WHERE ts.timetable_version_id = :versionId
  AND ta.teacher_id = :teacherId
  AND ts.day_of_week = :dayOfWeek
  AND ts.start_time < :proposedEndTime
  AND ts.end_time > :proposedStartTime
```
If COUNT > 0 → CONFLICT: Teacher double-booked.

### 7.2 Stream Conflict Check
```
For each streamId in the proposed SubjectGroup:
  SELECT COUNT(*) FROM timetable_slots ts
  JOIN teaching_assignments ta ON ta.id = ts.teaching_assignment_id
  JOIN subject_groups sg ON sg.id = ta.subject_group_id
  WHERE ts.timetable_version_id = :versionId
    AND :streamId = ANY(sg.stream_ids)
    AND ts.day_of_week = :dayOfWeek
    AND ts.start_time < :proposedEndTime
    AND ts.end_time > :proposedStartTime
```
If any stream returns COUNT > 0 → CONFLICT: Stream double-booked.

### 7.3 Student Elective Clash Check
For elective subjects, check that no individual student is enrolled in two subject groups scheduled at the same time:
```
For each student enrolled in the proposed subject group:
  Check all other subject groups this student is enrolled in
  For each of those groups: check if any TimetableSlot overlaps with proposed slot
  If overlap found → CONFLICT: Student elective clash for student X
```

### 7.4 Double Lesson Pair Validation
When a slot is part of a double lesson pair:
- If `doubleType = CONSECUTIVE`: the two slots must have no break between them (`slot1.endTime = slot2.startTime`)
- If `doubleType = SPLIT_SAME_DAY`: the two slots must be on the same `dayOfWeek` but not necessarily consecutive
- Both slots must be assigned to the same TeachingAssignment

---

## 8. Generation Algorithm (Overview)

The engine uses a **constraint satisfaction approach**. A full CSP solver is not required — the following greedy algorithm with backtracking is sufficient for school scale:

```
1. Build slot pool from DayTemplate
   - Get all DayBlocks of type ACADEMIC for each working day (from DayTemplate)
   - Build a pool of (day, startTime, endTime) tuples that are available for placement
   - Mark non-ACADEMIC blocks as permanently unavailable
   - If weekend enabled: include Saturday DayTemplate academic blocks

2. Pre-place fixed/no-teacher subjects
   - Find all subjects with requiresTeacher = FALSE (e.g. PE, CRE without teacher)
   - For each stream: randomly select one available slot per week
   - Place NO-TEACHER slot: TimetableSlot with teachingAssignmentId = NULL
   - Mark that stream's slot as occupied (no other subject can take it)
   - These slots are placed first so regular teacher assignments don't compete for them

3. Sort teaching assignments by constraint tightness
   - Most constrained first:
     a. Elective subjects with cross-stream students (must not clash with any enrolled stream)
     b. Teachers with the most total teaching hours (highest load — least flexibility)
     c. Subjects with double-lesson requirements (need two adjacent slots)
   - Least constrained last: single-stream compulsory subjects with a full-time dedicated teacher

4. For each teaching assignment (in order):
   a. Get required lessons per week from SubjectFrequency
   b. Get soft constraint preferences (preferredBlock, avoidLast, etc.)
   c. Attempt to place each lesson into an available ACADEMIC slot:
      - Apply hard constraints:
          TEACHER: is this teacher free at this time? (all their other TimetableSlots)
          STREAM: is any of this SubjectGroup's streams occupied at this time?
          STUDENT: for electives, does any enrolled student have a clash?
      - Apply soft constraints: preferred block, spread across week, no consecutive overload
      - If valid slot found: assign it (mark teacher + all affected streams as occupied at this time)
      - If no valid slot found: backtrack

5. After all assignments placed:
   - Run full conflict scan (verification pass)
   - Generate conflict report listing any unresolvable slots
   - List any SubjectFrequency targets not met (with how many lessons short)

6. Return: draft TimetableVersion + TimetableSlot rows + conflict report
```

> **Note:** The generation is non-deterministic — running it twice may produce different valid timetables. The admin chooses to accept or re-generate.

---

## 9. API Endpoints

### School Structure Setup
```
POST   /api/v1/school/classes                    → Create AcademicClass
POST   /api/v1/school/streams                    → Create Stream
POST   /api/v1/school/subjects                   → Create Subject
POST   /api/v1/school/departments                → Create Department
POST   /api/v1/school/teaching-assignments       → Create TeachingAssignment
PATCH  /api/v1/school/teaching-assignments/{id}  → Set validTo (mid-term change)
```

### Scheduling Configuration
```
POST   /api/v1/timetable/config                  → Create SchedulingConfig for term
POST   /api/v1/timetable/config/{id}/breaks      → Add ScheduledBreak
POST   /api/v1/timetable/config/{id}/frequencies → Add SubjectFrequency
POST   /api/v1/timetable/config/{id}/preferences → Add SchedulingPreference
POST   /api/v1/timetable/config/{id}/evening     → Add EveningSlotConfig
GET    /api/v1/timetable/config/{termId}         → Get full config for term
```

### Timetable Generation
```
POST   /api/v1/timetable/generate                → Trigger generation (returns version ID + conflict report)
GET    /api/v1/timetable/versions                → List all versions for active term
GET    /api/v1/timetable/versions/{id}           → Get full timetable version
POST   /api/v1/timetable/versions/{id}/publish   → Publish a draft version
```

### Manual Adjustment
```
PATCH  /api/v1/timetable/slots/{id}/move         → Move slot to new day/time (returns conflict check result)
POST   /api/v1/timetable/slots/swap              → Swap two slots (body: { slotIdA, slotIdB })
DELETE /api/v1/timetable/slots/{id}              → Remove a slot (flags unmet frequency)
POST   /api/v1/timetable/slots                   → Manually add a slot
GET    /api/v1/timetable/conflicts/{versionId}   → Get current conflict report
```

### School Events (Calendar)
```
POST   /api/v1/school/events                     → Create SchoolEvent
GET    /api/v1/school/events?termId=&month=      → List events
DELETE /api/v1/school/events/{id}               → Remove event
```

### Downloads
```
GET    /api/v1/timetable/download/stream/{streamId}    → PDF/CSV timetable for one stream
GET    /api/v1/timetable/download/teacher/{teacherId}  → PDF/CSV timetable for one teacher
GET    /api/v1/timetable/download/all-streams          → Bulk ZIP of all stream timetables
GET    /api/v1/timetable/download/master               → Master timetable view (admin)
```

### Request / Response Examples

**POST /api/v1/timetable/generate**
```json
Request:
{
  "termId": "uuid",
  "configId": "uuid",
  "regenerate": false
}

Response (202 Accepted — generation is async):
{
  "jobId": "uuid",
  "estimatedSecondsToComplete": 15,
  "statusUrl": "/api/v1/timetable/generate-jobs/uuid"
}

Response when job complete:
{
  "versionId": "uuid",
  "versionNumber": 1,
  "status": "DRAFT",
  "slotsCreated": 312,
  "conflicts": [
    {
      "type": "UNMET_FREQUENCY",
      "subjectId": "uuid",
      "streamId": "uuid",
      "requiredPerWeek": 6,
      "scheduledPerWeek": 5,
      "message": "Chemistry Form 3 East: could not place 1 of 6 required slots. No valid time found."
    }
  ]
}
```

**PATCH /api/v1/timetable/slots/{id}/move**
```json
Request:
{
  "dayOfWeek": 3,
  "startTime": "10:20",
  "endTime": "11:00"
}

Response (conflict detected):
{
  "success": false,
  "conflicts": [
    {
      "type": "TEACHER_DOUBLE_BOOKED",
      "teacherId": "uuid",
      "teacherName": "Mr. Kamau",
      "conflictingSlotId": "uuid",
      "conflictingSubject": "Mathematics",
      "conflictingStream": "Form 2 West"
    }
  ]
}

Response (success):
{
  "success": true,
  "slot": { ...updated slot object... }
}
```

---

## 10. Validation Rules Summary

| Rule | Layer | Error Code |
|---|---|---|
| TeachingAssignment must exist for teacher + subjectGroup | Business logic | `TIMETABLE_NO_ASSIGNMENT` |
| Slot must not overlap with a ScheduledBreak | Business logic | `TIMETABLE_BREAK_CONFLICT` |
| Slot must be within dayStartTime / dayEndTime | Business logic | `TIMETABLE_OUT_OF_HOURS` |
| Teacher must not be double-booked | Hard constraint | `TEACHER_DOUBLE_BOOKED` |
| Stream must not be double-booked | Hard constraint | `STREAM_DOUBLE_BOOKED` |
| Student elective clash must not exist | Hard constraint | `STUDENT_ELECTIVE_CLASH` |
| Only DRAFT versions can be edited | Business logic | `TIMETABLE_NOT_DRAFT` |
| Only one PUBLISHED version per term | Business logic | `TIMETABLE_ALREADY_PUBLISHED` |
| Past-dated SchoolEvents require HOD approval | Business logic | `EVENT_RETROACTIVE_REQUIRES_APPROVAL` |

---

## 11. Key Design Decisions

| Decision | Rationale |
|---|---|
| Day structure uses DayTemplate + DayBlock, not raw time config | Admin sees a visual block-based day editor instead of raw time fields — reduces setup errors |
| Standard Kenya school day is pre-seeded | Admin only needs to adjust, not build from scratch — faster setup, fewer mistakes |
| Weekend and weekday are separate DayTemplates | Boarding schools have fundamentally different Saturday/Sunday structures — one config cannot cover both |
| Subject.requiresTeacher = FALSE for PE and similar | PE must appear on every timetable for completeness but does not need a teacher assigned — it should not create a lesson log obligation |
| PE slots are placed before teacher assignments | Avoids PE competing with teachers for academic slots — PE is a last-resort-slot consumer |
| TimetableSlot links to TeachingAssignment, not directly to Teacher | Mid-term teacher changes only require a new TeachingAssignment — all slots re-link automatically; this is also the key to the multi-stream scenario |
| Versioning never deletes old timetables | Audit requirement: any lesson log can be traced back to the timetable version active on that date |
| Generation is async (returns job ID) | Generation for a full school may take 15–60 seconds — blocking the API is incorrect |
| Conflict detection runs on every manual move | Prevents valid draft from being corrupted during manual adjustment |
| School events are admin-created, not auto-detected | Admin owns the calendar; automatic detection from external sources is a future enhancement |

---

## 12. Multi-Stream Teacher Edge Cases

These are **explicitly supported and tested scenarios**. The system handles them through the TeachingAssignment model — one teacher can have multiple TeachingAssignments for different SubjectGroups.

---

### Scenario A — One Teacher Covers Multiple Streams, Same Subject

**Example:** Form 3 has 6 streams. Mathematics is compulsory. Teacher A teaches Form 3 East, Form 3 West, and Form 3 North. Teacher B teaches Form 3 South and Form 3 Central. Teacher C teaches Form 3 Nile.

**How modelled:**
```
SubjectGroup: Form 3 East — Mathematics     → TeachingAssignment: Teacher A
SubjectGroup: Form 3 West — Mathematics     → TeachingAssignment: Teacher A
SubjectGroup: Form 3 North — Mathematics    → TeachingAssignment: Teacher A
SubjectGroup: Form 3 South — Mathematics    → TeachingAssignment: Teacher B
SubjectGroup: Form 3 Central — Mathematics  → TeachingAssignment: Teacher B
SubjectGroup: Form 3 Nile — Mathematics     → TeachingAssignment: Teacher C
```

**Constraint impact:** Teacher A has 3 subject groups, each needing (say) 6 lessons/week = 18 lesson slots/week for Teacher A in Math alone. The engine must schedule these 18 slots such that:
- Teacher A is never in two streams simultaneously (hard constraint)
- The 18 slots are spread across the week (soft constraint — avoid 3+ Math lessons on one day)
- Teacher A's combined load across all subjects does not exceed available slots

**The engine handles this automatically** because TeacherConflictCheck evaluates all TeachingAssignments for Teacher A — it does not need to know how many streams Teacher A covers.

---

### Scenario B — One Teacher, Same Subject, Different Forms

**Example:** Teacher A teaches Mathematics to Form 3 East (6 lessons/week) AND Mathematics to Form 2 West (5 lessons/week). Total: 11 Math lessons/week for Teacher A.

**How modelled:**
```
SubjectGroup: Form 3 East — Mathematics     → TeachingAssignment: Teacher A
SubjectGroup: Form 2 West — Mathematics     → TeachingAssignment: Teacher A
```

**Constraint impact:** Same as Scenario A — teacher cannot be in two places at once. The engine distributes 11 slots across the week without conflicts. This is identical to Scenario A structurally.

---

### Scenario C — Subject Split Across Many Teachers by Stream Count

**Example:** A school has Form 1 with 8 streams. Biology (compulsory) is taught by 3 different teachers:
- Teacher A → 4 streams (Forms 1 East, West, North, South)
- Teacher B → 3 streams (Forms 1 Central, Nile, Ridge)
- Teacher C → 1 stream (Form 1 Valley)

**Conflict check:** The engine checks each teacher independently. Teacher A's 4 streams are checked: no two can be scheduled at the same time. Teacher B's 3 streams: same. Teacher C has only one stream: no conflict possible.

**Note:** Teacher A carries the heaviest load here. The engine flags if Teacher A's total weekly hours across all subjects approaches an overload threshold (configurable as a soft constraint).

---

### Scenario D — PE (No Teacher Assigned)

**Example:** Form 2 West has PE once per week. No PE teacher is assigned.

**How modelled:**
```
Subject: Physical Education — requiresTeacher = FALSE
SubjectGroup: Form 2 West — PE
(No TeachingAssignment created)
```

**Generation behaviour:**
- Engine selects one available ACADEMIC slot per week for this stream
- Creates a TimetableSlot with `teachingAssignmentId = NULL` and `slotType = 'PE_UNASSIGNED'`
- This slot appears on the stream's timetable
- No Lesson log is expected for this slot — scoring engine ignores it
- If a PE teacher is later assigned → create a TeachingAssignment and set the slot's teachingAssignmentId

---

### Scenario E — Teacher Teaches Same Subject Across All Forms

**Example:** The school has one PE/Games Master who oversees the games period for all streams. This is NOT a timetable slot — games is a DayBlock of type `GAMES`, not ACADEMIC.

**Handling:** The Games Master is not assigned TeachingAssignments. The games block is a DayBlock — it appears automatically as a fixed daily block. If the school wants to specifically assign a teacher to supervise games: this is handled as a StaffDuty record (future module), not a TimetableSlot.

---

### Scenario F — Teacher Load Warning

**Example:** After setup, Teacher A has TeachingAssignments totalling 38 lesson slots/week across 5 streams in 2 subjects. The school has only 50 academic slots per week.

**System behaviour:** The timetable configuration UI shows a **teacher load summary** before generation:
```
Teacher Load Preview:
Mr. Kamau — Mathematics (Form 3 E, W, N) + Physics (Form 4 E, W)
  Required slots this week: 38
  Available slots per week:  50
  Estimated occupancy: 76%  ← OK
  Warning: 38 slots across 5 days = avg 7.6 lessons/day. Review manually.
```

The engine **does not automatically reject** overloads — it flags them in the conflict report. The admin decides if the load is acceptable or if an assignment needs to be split to another teacher.

---

### Scenario G — Mid-Term Teacher Replacement (Multi-Stream Impact)

**Example:** Teacher A was teaching Math to 3 streams. Teacher A leaves mid-term. Teacher B takes over 2 of the 3 streams. Teacher C (new hire) takes the third.

**Steps:**
1. Admin sets `validTo` on all 3 of Teacher A's TeachingAssignments
2. Admin creates 2 new TeachingAssignments: Teacher B → Form 3 East + Form 3 West
3. Admin creates 1 new TeachingAssignment: Teacher C → Form 3 North
4. Timetable version bumped: new version created
5. Engine re-runs for the affected 3 stream+subject combinations
6. New slots generated — old slots remain in the previous version (audit trail preserved)
7. All lesson logs going forward reference the new version's slots

---

*End of Spec 01 — Timetable Engine*
