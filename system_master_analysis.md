# Real-Time Evidence-Based School Performance & Decision Support System
## Master System Analysis — Pre-Development Team Briefing

> **Purpose of this document:** Explain the entire system — what it is, every puzzle piece, how each one connects, and the function each piece plays — before a single line of code is written.

---

## PART 1 — What This System Actually Is

### The One-Line Truth

> A platform that turns daily school activities into real-time, evidence-based insights for evaluating teachers and managing school performance.

### Why It Was Built

The client needed a system to replace (or challenge) **TPAD** — the Teachers Service Commission's existing appraisal tool. TPAD is periodic, subjective, and static. The client needed something **continuous, objective, and auditable**.

The deeper discovery during design: the same data infrastructure that powers teacher appraisal *also* gives school principals real-time operational visibility. So the system evolved into two non-overlapping tracks:

| Track | Core Function | Who Uses It |
|---|---|---|
| **Teacher Evidence System** | Generate defensible HR metrics for appraisal | Deputy Principal, TSC |
| **School Operations Dashboard** | Real-time decision signals for school management | Principal, HODs, Admin |

> **Critical rule:** These two tracks share data infrastructure but **must never mix scoring logic**. A food stock alert must never affect a teacher's productivity score.

---

## PART 2 — The Five Layers (The System Stack)

Think of the system as five layers stacked on top of each other. Each layer feeds the one above it.

```
Layer 5 — PRESENTATION LAYER
        Role-scoped dashboards. Each user sees only what their role allows.
        ↑
Layer 4 — ANALYTICS & SCORING LAYER
        Converts raw data into scores, trends, flags, and alerts.
        ↑
Layer 3 — AGGREGATION LAYER
        Summarises individual records into department and school-level rollups.
        ↑
Layer 2 — PROCESSING & VALIDATION LAYER
        Validates inputs, detects inconsistencies, cross-checks against timetable.
        ↑
Layer 1 — DATA CAPTURE LAYER
        The raw inputs: teacher logs, admin entries, system-generated records.
```

Every piece of this system lives in exactly one of these layers. Nothing skips a layer.

---

## PART 3 — The Four Core Modules

The system is divided into four modules. Two are core (HR-grade evidence), two are support (management visibility).

---

### MODULE A — Academic Delivery (CORE)

**What it does:** Creates verifiable proof that teaching happened.

**Puzzle role:** This is the *evidence factory*. Without it, nothing else in the HR system has any data to work with. Everything in the scoring engine depends on clean data from this module.

**Daily inputs:**
- Was the teacher present? (present / late / absent)
- Was the lesson conducted? (Yes/No)
- Which class, which subject?
- What topic was covered?
- Was an assignment given?

**Weekly inputs:**
- How many assignments were marked, and within what time?
- What % of the curriculum has been covered vs planned?
- What were the class test averages?

**Outputs:**
- Lesson completion rate (%)
- Syllabus coverage rate (%)
- Assignment turnaround time (days average)
- Student performance trend (week-on-week change)

---

### MODULE B — Teacher Performance / HR Engine (CORE)

**What it does:** Takes Module A's raw evidence and converts it into a defensible performance score per teacher.

**Puzzle role:** This is the *judgment engine*. It is what makes the system different from a simple tracking tool. It doesn't just show raw data — it calculates a **composite productivity score** per teacher that is fair, auditable, and configurable.

**Four dimensions scored (each 0–100):**

| Dimension | How Calculated |
|---|---|
| Attendance Score | Days Present ÷ Working Days × 100 |
| Lesson Delivery Score | Lessons Conducted ÷ Lessons Scheduled × 100 |
| Assessment Discipline Score | % assignments marked within SLA (e.g. 3 days), minus penalty per late day |
| Student Improvement Score | Mean change in class average vs 4-week baseline, adjusted for class difficulty |

**Composite score formula:**
```
Final Score = (Attendance × 0.20) + (Lesson Delivery × 0.25) 
            + (Assessment Discipline × 0.25) + (Student Improvement × 0.30)
```
> All weights are stored in a config table — not hardcoded. TSC sets national defaults; schools can override within permitted ranges.

**Additional metric — Consistency Index:**
```
Consistency = 1 − (standard deviation of weekly scores ÷ mean weekly score)
```
A teacher who scores a steady 72% every week is rated more reliable than one who alternates 90% and 40%.

**Evidence log:** For every flag, the system records a structured HR-grade evidence entry:
- Date, type of event, detail (e.g. "Assignment given March 1, marked March 10 — 9 day delay"), validated by.

---

### MODULE C — Student Performance

**What it does:** Tracks learning outcomes to contextualise what teachers are achieving with their students.

**Puzzle role:** This is the *fairness layer*. Without student performance data, you cannot fairly compare teachers. A teacher in a weak class who lifts averages from 40% to 55% is more impactful than one whose top class stays at 85%. Raw scores are never compared — only *improvement*.

**Key formula:**
```
Adjusted Score = Actual Class Average − Baseline Class Average
```

**Outputs:**
- Performance trend per class per subject
- Teacher impact metric (improvement, baseline-adjusted)
- Engagement drop detection (when attendance AND assignment submission both decline together — a combined signal)

---

### MODULE D — School Operations (SUPPORT)

**What it does:** Gives principals a real-time operational picture of non-academic school functions — and where applicable, uses historical data to **forecast resource runway**.

**Puzzle role:** This is the *operational intelligence layer for leadership*. It has two tiers:
- **Light sub-domains** (transport, security, finance): status signals only (GREEN / YELLOW / RED)
- **Forecast sub-domains** (food/boarding, lab resources): dedicated modules with daily consumption tracking, historical pattern analysis, and calculated runway forecasts

> **Important design boundary:** These are **separate modules** from the HR/academic system. Food stock levels never affect a teacher's score. But these modules are **fully built** — they are not placeholders.

---

#### D1. Food / Boarding — FORECAST MODULE

This is a dedicated resource forecasting system, not a simple status flag.

**How it works:**
- Each day, the kitchen/stores staff logs food consumed (by item or category)
- The system maintains a running stock balance
- It calculates a **daily consumption rate** using a rolling average of recent days
- From the current balance and the daily rate, it computes: **Days of food remaining**
- As more consumption data accumulates, the forecast becomes more accurate (it adjusts for patterns — weekends, term start surges, etc.)

**Daily inputs:**
- Meals served (breakfast / lunch / dinner — Yes/No per meal type)
- Stock consumed per day (quantity per food category — simplified, not ingredient-level)
- Manual stock count / restock events

**Outputs:**
- Current stock level (units or days)
- **Forecast runway:** Days of food remaining at current consumption rate
- Trend: consumption rate increasing or decreasing vs previous week
- Alert thresholds: Yellow (< 7 days), Red (< 3 days)
- Restock recommendation: when to order based on lead time

---

#### D2. Laboratory Resources — FORECAST MODULE

This is a dedicated lab inventory forecasting system, primarily focused on consumables (chemicals, reagents) but also tracking equipment availability.

**How it works:**
- Each practical session, the lab technician logs chemicals used (name + quantity)
- The system tracks running balances per chemical/reagent
- It calculates usage rates and computes **runway per chemical** (days remaining at current usage rate)
- For equipment (computers, microscopes, specialised apparatus): availability and serviceability status

**Daily/Weekly inputs:**
- Practical sessions conducted (linked to timetable subject groups)
- Chemicals/reagents used per session (name, quantity consumed)
- Equipment status updates (available / under repair / damaged)
- Restock events (quantity received, date)

**Outputs:**
- Stock runway per chemical: days remaining at current usage rate
- Chemicals approaching reorder point (configurable threshold per item)
- Equipment availability rate (% of key equipment serviceable)
- Practicals-at-risk alert: "Form 4 Chemistry practical scheduled in 3 days — HCl stock insufficient"
- Historical usage patterns per subject group (helps procurement plan ahead)

---

#### D3. Transport — STATUS MODULE

| Daily Input | Source |
|---|---|
| Morning route completed (Y/N) | Driver or transport officer |
| Afternoon route completed (Y/N) | Same |
| Incident occurred (Y/N + description) | Driver |

**Output:** Route reliability rate, incident flag.

---

#### D4. Security — STATUS MODULE

| Daily Input | Source |
|---|---|
| Shift completed (Y/N per guard) | Security in-charge |
| Incidents logged | Security in-charge |

**Output:** Coverage rate, incident count.

---

#### D5. Finance — STATUS MODULE (Light-touch)

| Weekly Input | Source |
|---|---|
| Reconciliation completed (Y/N) | Finance officer |
| Pending critical payments | Finance officer |

**Output:** Overdue reconciliation alert.

---

**Summary — Two tiers of operations modules:**

| Sub-domain | Module Type | Core Output |
|---|---|---|
| Food / Boarding | **Forecast Module** | Runway days + consumption trend + restock alert |
| Laboratory | **Forecast Module** | Per-chemical runway + equipment availability + practicals-at-risk |
| Transport | Status Module | Route reliability + incident flag |
| Security | Status Module | Coverage rate + incident count |
| Finance | Status Module | Reconciliation alert |

---

## PART 4 — The Roles & Access Model

The system has a clear hierarchy of roles. One person can hold multiple roles simultaneously (a teacher can also be an HOD and a class teacher). Roles are stored as separate rows with valid dates — not as columns on the user record. This means roles can change over time without losing history.

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRINCIPAL                                │
│  Full school view: academic + HR + operations + alerts          │
│  (Same account as ADMIN — switchable view, no re-login)         │
├─────────────────────────────────────────────────────────────────┤
│                    DEPUTY PRINCIPAL (HR)                        │
│  Staff-wide HR metrics, appraisal evidence, compliance flags    │
├────────────────────────┬────────────────────────────────────────┤
│        HOD             │       ADMIN STAFF                      │
│  Department academic   │  Non-academic ops logging              │
│  + teacher view        │  (food, security, transport)           │
├────────────────────────┴────────────────────────────────────────┤
│                     CLASS TEACHER                               │
│  Manages student enrolment in subjects for their stream         │
├─────────────────────────────────────────────────────────────────┤
│                         TEACHER                                 │
│  Own data only: lesson logs, assignments, personal dashboard    │
└─────────────────────────────────────────────────────────────────┘
```

### Role Definitions (What Each Can Do)

| Role | Data Entry | Validation Power | What They See |
|---|---|---|---|
| ADMIN / PRINCIPAL | School structure, configuration | All | Everything |
| DEPUTY PRINCIPAL | None | School-wide HR flags | All teaching staff, appraisal evidence |
| HOD | Department notes | Their department's lesson logs | Department view + teacher drill-down |
| CLASS TEACHER | Student enrolment in subjects | None | Their stream's students + academics |
| TEACHER | Lessons, assignments, test scores | None | Own data only |
| ADMIN STAFF | Operations logs (their domain) | None | Their domain only |

---

## PART 5 — The Entities (Data Model)

The entities are the "nouns" of the system. Every piece of data in the system lives in one of these entities (tables). Relationships between them define how data flows.

### The Foundational Setup Entities

These must exist before anything else can work:

| Entity | What It Represents | Key Fields |
|---|---|---|
| **School** | Root of everything. Enables multi-school later. | id, name, location |
| **AcademicClass** | Year level (Form 1, 2, 3, 4) | form, year, schoolId |
| **Stream** | The actual section (Form 3 East, Form 3 West). Students live here, not in AcademicClass. | name, classId, classTeacherId |
| **Subject** | What is taught. Type = COMPULSORY or ELECTIVE. | name, type, difficultyWeight, departmentId |
| **SubjectGroup** | The specific group of students taking a subject together. Critical for electives where not all students in a stream take the same subjects. | name, subjectId, streamId(s) |
| **Department** | Academic grouping (Sciences, Languages, STEM). | name, hodId, schoolId |
| **Term** | Academic term. Scopes all records. | name, startDate, endDate, schoolId |

### The People Entities

| Entity | What It Represents | Key Fields |
|---|---|---|
| **User** | One login per person | name, email, passwordHash |
| **UserRole** | Joins a user to a role. Has validFrom/validTo for role changes over time. | userId, role, validFrom, validTo |
| **Teacher** | Teaching staff profile | userId, staffNumber, departmentId |
| **TeachingAssignment** | The binding of Teacher → Subject → Stream. Has validFrom/validTo for mid-term reassignments. | teacherId, subjectId, streamId, validFrom, validTo |
| **Student** | A learner | name, admissionNumber, streamId, enrollmentDate |
| **StudentEnrollment** | Which subjects a student takes. Created by the class teacher. | studentId, subjectGroupId |

### The Scheduling Entities

| Entity | What It Represents | Key Fields |
|---|---|---|
| **TimetableSlot** | One scheduled period in the master timetable. | teachingAssignmentId, dayOfWeek, startTime, endTime, pairId (for double lessons) |
| **TimetableVersion** | Versioned timetable — old versions are never deleted. Mid-term changes create a new version. | schoolId, termId, effectiveFrom |
| **SchoolEvent** | Days when normal lessons are suspended (games day, KCSE, public holiday, drama festival). Created by admin *before* the day. | type, dateStart, dateEnd, affectedStreams |

### The Evidence Entities (Daily Operations)

These are the most important entities — they are where all the data lives.

| Entity | What It Represents | Key Fields |
|---|---|---|
| **Lesson** | What actually happened in a scheduled slot on a specific day. The core evidence unit. | scheduledTeacherId, deliveredById, timetableSlotId, date, status, topicCovered, reasonCode, swapId, compensatesLessonId, schoolEventId, hodValidatedAt |
| **LessonSwap** | Records when a teacher covers for another. | originalTeacherId, coveringTeacherId, lessonId, reason, compensationPlanned |
| **TeacherAttendance** | Teacher daily attendance record. | teacherId, date, status (PRESENT/ABSENT/LATE/EXCUSED), arrivalTime, reason, recordedBy |
| **AbsenceRecord** | Extended absences (medical, maternity, study leave). | teacherId, startDate, endDate, type, evidenceReference |
| **Assignment** | An assignment given to a class. | teacherId, classId, givenAt, dueDate, markedAt, submissionRate |
| **Assessment** | Test or exam results. | teacherId, classId, subjectId, conductedAt, classAverage, highScore, lowScore |
| **StudentAttendance** | Student attendance per lesson. | studentId, lessonId, status |

### The Operations Entities

| Entity | What It Represents |
|---|---|
| **StaffAttendance** | Non-teaching staff shift records (security, drivers, cooks, finance) |
| **OperationsLog** | Status update per operational domain per day (GREEN/YELLOW/RED) |

### The System-Wide Entities

| Entity | What It Represents |
|---|---|
| **AuditLog** | Immutable record of every write to any performance-relevant entity. Never deleted, never updated. |
| **ScoringConfig** | Per-school configurable scoring weights and SLA settings. |

---

## PART 6 — The Lesson Status Model (The Most Complex Puzzle Piece)

A lesson is not simply "taught" or "not taught." The system must model *why* a lesson was in a non-normal state — because that determines whether the teacher is penalised or not.

### All possible lesson statuses:

| Status | Meaning | Counts against delivery rate? |
|---|---|---|
| `CONDUCTED` | Lesson was taught as scheduled | No — full credit |
| `MISSED` (no reason) | No lesson logged, no explanation | **Yes — full penalty** |
| `MISSED + EMERGENCY_DEPARTURE` | Teacher left mid-day | Partial — 50% penalty |
| `MISSED + COMPENSATORY completed` | Teacher made up the lesson (within same/next week) | Partial — 20% penalty |
| `EXCUSED_ABSENCE` | Medical, maternity, etc. — with evidence reference | No — excluded from denominator |
| `TOD_DUTY` | Teacher on Duty that day — verified by TOD assignment record | No — excluded |
| `HOD_DUTY` | HOD in a department meeting — verified by meeting record | No — excluded |
| `EXAM_DUTY` | Invigilating national exams | No — excluded |
| `EVENT_SUSPENDED` | School games day, drama festival, etc. — admin created a SchoolEvent | No — excluded entirely |
| `SWAPPED` | Another teacher covered — verified by LessonSwap record | No — scheduled teacher not penalised |
| `COMPENSATORY` | A make-up lesson for a previously missed slot | Counted as delivery — credits against original |
| `PARTIALLY_CONDUCTED` | Teacher did morning but not afternoon | Partial |

> **The key principle:** The denominator shrinks when the reason is legitimate. You don't penalise a teacher for absences they had no control over — but the system requires a verified record before excluding a lesson from scoring. Teachers cannot retroactively self-assign reasons like TOD without a pre-existing assignment record.

---

## PART 7 — The Timetable Engine

The timetable is the **anchor of the entire system**. Nothing can be measured without it. If the timetable is wrong, every productivity metric is wrong.

### What the Timetable Engine Must Do

1. **Accept school structure inputs:** classes, streams, subjects (compulsory vs elective), teachers and what they teach
2. **Accept scheduling rules set by admin:**
   - Lessons per subject per week (frequency)
   - Which subjects qualify for double lessons (back-to-back or split within one day)
   - Break times, lunch periods, assembly, games/sports time (evening)
   - Day start/end time, lesson duration (typically 40 minutes)
   - Preferences (e.g., STEM subjects in morning)
   - Evening schedule items (devotion, games, guidance/counselling, etc.)
3. **Generate a fair, randomised draft** that satisfies all hard constraints
4. **Detect conflicts automatically:**
   - Teacher double-booked in two different rooms at same time
   - Class/stream scheduled for two subjects simultaneously
   - Student in an elective clash (taking two elective subjects at same time)
5. **Allow manual drag-and-drop adjustments** after draft generation
6. **Support download:** by class (for notice boards), by teacher (for personal reference), bulk
7. **Support mid-term changes** with new version creation (old versions preserved)
8. **Integrate with the school calendar** to block dates: public holidays, exam periods, mid-term breaks, games days — one click marks the day, affects everyone

### Hard vs Soft Constraints

| Constraint Type | Examples |
|---|---|
| **Hard (cannot break)** | Teacher not in two places at once; class not double-booked; student elective clash |
| **Soft (preferences)** | STEM in mornings; no more than N consecutive lessons for one teacher; spread subjects across week |

### How the Timetable Feeds Everything Downstream

```
Admin sets up school structure
    → Admin defines scheduling rules
        → Engine generates draft timetable
            → Adjustments & conflict resolution
                → Published timetable becomes:
                    → "What should happen" — the baseline
                    → Teachers see their daily lesson slots
                    → Classes see their weekly schedule
                    → System cross-checks daily logs against this baseline
                        → Gaps = missing lessons = evidence data
```

---

## PART 8 — The Scoring & Analytics Engine

This runs **asynchronously** — triggered by new lesson logs, assessment entries, or scheduled weekly batch jobs. It never blocks the teacher from logging.

### Pipeline:

```
Raw Events (lessons, attendance, assessments)
    ↓
Rolling Window Aggregator — 4-week rolling window per teacher
    ↓
Fairness Adjuster — applies class baseline, subject difficulty weight
    ↓
Dimension Scorer — scores 4 dimensions independently (0–100 each)
    ↓
Composite Calculator — weighted average
    ↓
Consistency Index Calculator
    ↓
Score stored → Redis (for fast dashboard reads) + PostgreSQL (audit trail)
```

### Automated Flags

| Flag | Trigger |
|---|---|
| `CHRONIC_ABSENCE` | > 3 absences in rolling 2 weeks |
| `MISSED_LESSONS_HIGH` | Lesson delivery rate < 70% in a week |
| `ASSIGNMENT_DELAY` | Assignment unmarked > 7 days |
| `STUDENT_DECLINE` | Class average falls > 10% over 2 consecutive assessments |
| `NO_DATA_LOGGED` | Teacher not logged in for 2+ consecutive teaching days |
| `TIMETABLE_MISMATCH` | Lesson logged does not match a scheduled slot |

---

## PART 9 — The Validation Framework (5 Layers)

This is what makes the system trustworthy enough for HR decisions.

```
LAYER 1 — Client-side (app/browser)
    Basic field validation: required fields, correct types, ranges.
    Stops obviously bad submissions before they hit the server.

LAYER 2 — API Gateway
    Auth token validation (JWT with role claims).
    Rate limiting to prevent bulk fake submissions.

LAYER 3 — Business Logic Validation
    Lesson must exist in the timetable.
    Teacher must be assigned to that class and subject.
    Attendance cannot be logged for a future date.
    Assessment scores must be 0–100.

LAYER 4 — HOD Validation Workflow
    Weekly batch: HOD reviews and approves lesson logs for their department.
    HOD can flag inconsistencies.
    Approved logs become immutable — no further edits without a new audit record.

LAYER 5 — Cross-Check Consistency Engine
    Lesson logged but teacher marked absent → auto-flag.
    Syllabus coverage growing without corresponding lesson logs → auto-flag.
    All flags go into the immutable AuditLog.
```

### Anti-Gaming Controls

| Risk | Control |
|---|---|
| Teacher bulk-logs past lessons | Max 1 log per timetable slot; past dates limited to 48h window |
| HOD approves their own teacher without proper review | Approvals timestamped; random samples flagged for principal audit |
| Fake test scores | Extreme score jumps trigger automatic flags |
| HOD and teacher collude | Deputy Principal can override or audit any validation independently |

---

## PART 10 — Real-Time Architecture (How "Real-Time" Actually Works)

The system uses **PostgreSQL + Redis** together. This is how:

| Concern | Solution |
|---|---|
| Source of truth | PostgreSQL — every write lands here first, immutably |
| Dashboard reads | Redis — pre-aggregated, fast reads (< 100ms) |
| Audit trail | PostgreSQL — immutable AuditLog table |
| Real-time counters | Redis — atomic increments per day/week |

### The Async Flow (after a teacher logs a lesson):

1. Teacher logs lesson → API writes to PostgreSQL
2. API publishes event to internal queue (Redis Streams or pg_notify)
3. Aggregation worker picks up the event
4. Worker updates Redis keys:
   - `teacher:{id}:daily_summary`
   - `dept:{id}:weekly_rollup`
   - `school:today_snapshot`
5. Dashboard reads from Redis → response < 100ms

### Redis Keys Structure

```
teacher:{id}:score:current          → current composite score
teacher:{id}:summary:{date}         → daily summary object
dept:{id}:summary:week:{yyyy-Www}   → weekly department rollup
school:snapshot:today               → principal's daily snapshot
school:alerts:active                → active system alerts
ops:{domain}:status:today           → operations status per domain
```

---

## PART 11 — The Offline-First Strategy

**Why this matters:** Most Kenyan schools have intermittent connectivity. If the app requires internet to log a lesson, adoption will fail in the field.

### Architecture:

```
Teacher App (PWA or React Native)
├── Local SQLite / IndexedDB store
│   └── Stores lesson logs and assignments offline
├── Background sync worker
│   └── Detects when connectivity returns → sends queued entries
├── Conflict resolver
│   └── Server-side timestamp wins for same-slot conflicts
└── Sync status indicator
    └── Teacher sees: "3 entries pending sync"
```

### Sync Rules:

- Offline entries are **timestamped at creation** (device time), not at sync time
- Server validates device timestamp against timetable slot (± 2 hours tolerance)
- Entries older than 48 hours are held pending and require HOD manual approval before acceptance

---

## PART 12 — The Dashboard Matrix (What Each Role Sees)

### Teacher Dashboard
- This week: lessons taught vs scheduled
- Assignments given and marked
- Current productivity score
- 8-week trend chart
- Pending: assignments not yet marked
- **Primary action:** Log lesson (< 30 seconds)

### HOD Dashboard
- All teachers in department: attendance status today
- Pending lesson logs awaiting validation (approve/reject)
- Syllabus coverage by subject (progress bars)
- Subject performance trend (class averages)
- Flags: who needs attention
- **Primary action:** Validate lesson logs

### Deputy Principal Dashboard (HR)
- Staff attendance today (teaching + non-teaching)
- Lesson delivery rate: school-wide this week
- Teacher performance rankings (composite score)
- Active HR flags
- Term-to-date evidence summary per teacher
- **Primary action:** Export appraisal evidence reports

### Principal Dashboard (Executive) — 10-Second Snapshot
```
┌─────────────────────────────────────────────────────┐
│  TODAY AT [SCHOOL NAME]     Wed 14 May 2025          │
├──────────────┬──────────────┬────────────────────────┤
│ STAFF        │ STUDENTS     │ ACADEMICS               │
│ Present: 42  │ Present: 680 │ Lessons: 48/56 today    │
│ Absent:   3  │ Absent:   47 │ Missed:  8              │
│ Late:     2  │              │ Syllabus: 62% term avg  │
├──────────────┴──────────────┴────────────────────────┤
│  OPERATIONS STATUS                                   │
│  Food Stock  ● GREEN   11 days remaining             │
│  Lab         ● YELLOW  2 chemicals low               │
│  Transport   ● GREEN   Both routes completed         │
│  Security    ● GREEN   No incidents                  │
│  Finance     ● RED     Reconciliation 3 days late    │
├──────────────────────────────────────────────────────┤
│  ACTIVE ALERTS (3)                                   │
│  ⚠ Mr. Kamau — 3rd absence this week                │
│  ⚠ Form 4B Math — scores declined 2 weeks running   │
│  ⚠ Finance reconciliation overdue                    │
└──────────────────────────────────────────────────────┘
```

---

## PART 13 — Technology Stack

| Layer | Technology | Reason |
|---|---|---|
| Backend API | **Go** (preferred) or Java/Spring | Go: fast, low memory, simple deployment |
| Frontend Dashboards | **Next.js (React)** | SSR for fast initial load; familiar ecosystem |
| Teacher Mobile App | **PWA** (Progressive Web App) | Lowest barrier to adoption; no app store needed; offline-capable |
| Primary Database | **PostgreSQL** | Relational integrity; audit trail; JSON columns for flexible metrics |
| Cache / Real-time | **Redis** | Fast dashboard reads; atomic counters; pub/sub for events |
| Auth | **JWT + refresh tokens** | Stateless; works in offline-tolerant setup |
| Background Jobs | Go routines (if Go) | Aggregation, scoring, alert generation |
| Migrations | golang-migrate (Go) or Flyway (Java) | Schema versioning |
| Exports | PDF generation (wkhtmltopdf or similar) | Appraisal reports |

---

## PART 14 — How All Puzzle Pieces Connect (Master Flow)

```
SETUP PHASE (once, before anything else)
─────────────────────────────────────────
Admin creates: School → Departments → Classes → Streams
Admin adds: Subjects (compulsory/elective) → Subject Groups
Admin registers: Teachers → assigns TeachingAssignments (who teaches what to whom)
Admin defines: Scheduling Rules → Timetable Engine generates draft
Admin/Timetable-responsible reviews conflicts, adjusts, publishes timetable
Class Teacher enrolls: Students → assigns them to streams and subjects (StudentEnrollment)
Admin creates Term record (academic calendar)

DAILY OPERATION (every teaching day)
─────────────────────────────────────
Admin logs school events if applicable (blocks lessons for affected classes)
Teacher opens app → sees today's timetable slots (auto-populated)
Teacher logs each lesson (< 30 seconds):
    → Lesson conducted? + Topic + Assignment given?
    → If not conducted → reason code (from controlled list)
System validates against:
    → Timetable (is this slot real?)
    → Attendance (is teacher marked present?)
    → Consistency checks (auto-flags anomalies)
Operations staff log: food stock, transport routes, security incidents

WEEKLY REVIEW
─────────────────────────────────────
HOD reviews lesson logs from their department
HOD approves or flags each log
Approved logs become immutable
Aggregation engine updates department rollups in Redis
Scoring engine recomputes teacher productivity scores
Alerts generated for any threshold breaches

TERM-END
─────────────────────────────────────
Deputy Principal generates appraisal evidence reports (per teacher)
Evidence report = structured log of all flags, delays, delivery rates
Report is audit-grade (traceable to raw timestamped logs)
Reports can be exported for TSC review

ALWAYS RUNNING (asynchronous)
─────────────────────────────────────
Every write → AuditLog entry (immutable)
Every lesson log → triggers aggregation worker
Aggregation worker → updates Redis keys
Principal's dashboard reads from Redis → always current
```

---

## PART 15 — The Baseline System (What "Done" Looks Like for Phase 1)

Before adding scoring, operations, analytics — the baseline that must work first:

**The irreducible core answers one question:**
> *Did this teacher teach what they were supposed to, and is there evidence?*

**Phase 1 must deliver:**

1. School structure set up (classes, streams, subjects, teachers, teaching assignments)
2. Timetable loaded and published
3. Teacher can log daily lessons (conducted / not conducted + topic)
4. System cross-checks log against timetable and attendance
5. HOD can validate flagged logs weekly
6. Deputy Principal can see: lessons scheduled vs lessons logged, per teacher, per week, with raw evidence trail behind each number

**The one metric Phase 1 produces:**
```
Lesson Delivery Rate = (Lessons logged as conducted) ÷ (Lessons scheduled) × 100
```

That single number, backed by timestamped logs and HOD validation, is already more defensible than anything TPAD currently produces. That is the proof of concept.

---

## PART 16 — Implementation Roadmap

| Phase | Timeline | Goal | Success Criterion |
|---|---|---|---|
| **Phase 1 — Foundation** | Weeks 1–6 | Core teacher evidence loop end-to-end | Teacher logs a week → HOD validates → Deputy sees summary |
| **Phase 2 — HR & Performance Engine** | Weeks 7–12 | Appraisal-grade evidence system complete | Deputy can generate a term-end evidence report per teacher |
| **Phase 3 — Operations Layer** | Weeks 13–18 | Principal's executive dashboard complete | Principal sees school health in < 10 seconds each morning |
| **Phase 4 — Mobile & Offline** | Weeks 19–24 | Field-ready for Kenya school context | Teacher logs with zero connectivity; system handles 50 concurrent users |

---

## PART 17 — Key Risks & Non-Negotiable Mitigations

| Risk | Why It's Serious | Mitigation |
|---|---|---|
| Teacher resistance ("this is surveillance") | High likelihood; kills adoption | Position as "your evidence, your protection"; teacher sees own data first; HR views are gated |
| Fake logging / data manipulation | Undermines entire HR use case | HOD validation + 48h entry window + cross-check engine + random audits |
| Input complexity kills adoption | Teachers won't use a heavy system | Max 30-second daily entry rule — enforced in UX design |
| Scoring bias (unfair to certain teachers) | System could be legally challenged | Baseline adjustment mandatory; subject difficulty weights; edge case flags |
| Connectivity failure in field | Most Kenyan schools have intermittent internet | Offline-first PWA; sync queue with conflict resolution |
| Scope creep (becoming an ERP) | High risk — there are requests for finance, inventory, etc. | Non-goals enforced in architecture reviews; operations modules are status-only |

---

## PART 18 — What Is NOT in This System (Non-Goals)

### 3.2 Explicitly Out of Scope

| Domain | Why Excluded |
|---|---|
| Full accounting / finance system | Too heavy; scope-limited to reconciliation status signals only |
| Full LMS (Learning Management System) | Too heavy for Kenya context; system works without one |
| Payroll | Appraisal data *can feed* payroll via export; not built here |
| Ingredient-level kitchen inventory | Full catering ERP is out of scope; daily consumption logging at category level is sufficient for forecasting |

> **Note on Food & Lab modules:** These are **in scope** as dedicated forecast modules (Module D1 and D2), but they are bounded — the food module forecasts stock runway from daily consumption logs, not a full catering management system. The lab module tracks chemical and equipment usage for practical-session forecasting, not a full scientific inventory ERP.
| Biometric hardware dependency | Must have fallback for schools without biometrics |

---

## PART 19 — Recommended Order to Present This to Your Dev Team

Present in this order — each slide / section builds on the previous:

1. **What is the system?** (Part 1 — one-line definition + two tracks)
2. **The five layers** (Part 2 — shows them the stack before any detail)
3. **The four modules** (Part 3 — makes clear what is core vs support)
4. **The roles model** (Part 4 — who does what, before any entity discussion)
5. **The entities / data model** (Part 5 — backend devs need this grounding)
6. **The timetable engine** (Part 7 — establishes the baseline for measurement)
7. **The lesson status model** (Part 6 — the most nuanced piece for backend)
8. **The scoring engine** (Part 8 — analytics devs focus here)
9. **The validation framework** (Part 9 — integrity is non-negotiable)
10. **The real-time architecture** (Part 10 — PostgreSQL + Redis pattern)
11. **The offline-first strategy** (Part 11 — mobile/PWA devs focus here)
12. **The dashboard matrix** (Part 12 — frontend devs focus here)
13. **The baseline / Phase 1 scope** (Part 15 — aligns everyone on what "done" means first)
14. **The roadmap** (Part 16 — execution sequencing)
15. **The risks** (Part 17 — everyone must understand these)

---

*This document covers the complete system as designed through the full discovery conversation. No code has been written. This is the architecture and design blueprint.*
