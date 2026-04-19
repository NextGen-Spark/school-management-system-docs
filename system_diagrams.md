# System Architecture Diagrams
## Real-Time Evidence-Based School Performance & Decision Support System

> All diagrams are in **Mermaid** syntax.
> Paste any block into [mermaid.live](https://mermaid.live), Draw.io, Notion, GitHub, or Obsidian to render.

---

## DIAGRAM 1 — System Context (The Big Picture)

**Purpose:** Shows what the system is, who interacts with it, and what sits outside it.
**Present this first.** It establishes scope before any technical detail.

```mermaid
graph TB
    subgraph ACTORS["External Actors"]
        T["Teacher"]
        HOD["Head of Department"]
        DP["Deputy Principal (HR)"]
        P["Principal / Admin"]
        AS["Admin Staff\n(Kitchen · Security · Transport · Finance)"]
        TSC["Teachers Service Commission\n(TSC)"]
    end

    subgraph EXT["External Inputs"]
        TT["Master Timetable\nCSV or JSON import"]
        CAL["School Calendar\nHolidays · Exams · Events"]
    end

    subgraph SYS["School Performance & Decision Support System"]
        CORE["CORE TRACK\nTeacher Evidence System\n\nEvidence-based appraisal metrics\nAuditable HR records"]
        SUP["SUPPORT TRACK\nSchool Operations Dashboard\n\nOperational status signals\nResource runway forecasts"]
    end

    T -- "logs lessons · assignments · test scores" --> CORE
    HOD -- "validates lesson logs\ndepartment oversight" --> CORE
    DP -- "views appraisal evidence\nraises HR flags" --> CORE
    P -- "full school snapshot\n10-second health check" --> CORE
    P -- "operations status\nalerts" --> SUP
    AS -- "logs food stock · routes\nincidents · lab usage" --> SUP
    TT -- "preloaded at term start\nanchor for all measurement" --> CORE
    CAL -- "blocks events · holidays\nexam periods" --> CORE
    CORE -- "exports appraisal reports\nterm-end evidence" --> TSC
```

---

## DIAGRAM 2 — Five-Layer Architecture

**Purpose:** Shows the full technical stack, layer by layer, before diving into modules or code.
**Present this second.** It gives developers a mental map of where everything lives.

```mermaid
graph TB
    subgraph L5["LAYER 5 — PRESENTATION"]
        direction LR
        DA["Teacher\nDashboard"]
        DB["HOD\nDashboard"]
        DC["Deputy Principal\nDashboard"]
        DD["Principal\nDashboard"]
        DE["Admin Staff\nPortal"]
    end

    subgraph L4["LAYER 4 — ANALYTICS & SCORING"]
        direction LR
        SC["Scoring Engine\n(4 dimensions + composite)"]
        FL["Flags & Alerts\nEngine"]
        FF["Food Forecast\nEngine"]
        LF["Lab Forecast\nEngine"]
        CI["Consistency\nIndex Calculator"]
    end

    subgraph L3["LAYER 3 — AGGREGATION"]
        direction LR
        DA2["Department\nAggregator"]
        SA["School\nAggregator"]
        RC["Redis Cache\nUpdater"]
    end

    subgraph L2["LAYER 2 — PROCESSING & VALIDATION"]
        direction LR
        VE["Validation Engine\n(5 layers)"]
        CC["Consistency Checker\nCross-checks"]
        AQ["Async Event\nQueue"]
    end

    subgraph L1["LAYER 1 — DATA CAPTURE"]
        direction LR
        MA["Academic Delivery\nLesson logs · Attendance"]
        MB["HR Engine\nTeacher Performance"]
        MC["Student Performance\nTest scores · Trends"]
        MD["Operations\nFood · Lab · Transport · Security · Finance"]
    end

    subgraph DB_LAYER["DATA LAYER"]
        direction LR
        PG["PostgreSQL\nSource of Truth\nAudit Log"]
        RD["Redis\nDashboard Cache\nReal-time counters"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L2 --> DB_LAYER
    L3 --> DB_LAYER
    DB_LAYER --> L4
    DB_LAYER --> L5
```

---

## DIAGRAM 3 — Four Modules Overview

**Purpose:** Shows the four conceptual modules, which track they belong to, and how they relate to each other.
**Present this third.** Helps developers understand what they are building before the data model.

```mermaid
graph LR
    subgraph CORE_TRACK["CORE TRACK — Teacher Evidence"]
        MA["MODULE A\nAcademic Delivery\n\nInputs: Lesson logs · Attendance\nTopics covered · Assignments\n\nOutputs: Lesson completion rate\nSyllabus coverage · Assignment turnaround"]
        MB["MODULE B\nTeacher Performance / HR Engine\n\nInputs: Module A outputs\nAttendance records · Test scores\n\nOutputs: Composite productivity score\nConsistency index · Evidence log · Flags"]
        MC["MODULE C\nStudent Performance\n\nInputs: Class attendance · Test averages\nAssignment submission rates\n\nOutputs: Improvement trend (baseline-adjusted)\nEngagement drop detection · Teacher impact metric"]
    end

    subgraph SUP_TRACK["SUPPORT TRACK — School Operations"]
        MD["MODULE D\nSchool Operations\n\nD1 Food — FORECAST: runway days · consumption rate\nD2 Lab — FORECAST: per-chemical runway · practicals-at-risk\nD3 Transport — STATUS: route reliability · incidents\nD4 Security — STATUS: coverage rate · incident count\nD5 Finance — STATUS: reconciliation alert"]
    end

    MA -- "raw evidence feeds" --> MB
    MC -- "student outcome data\ncontextualises teacher impact" --> MB
    MA -- "lesson schedule\nprovides class context" --> MC
    MB -- "teacher metrics\nfeeds HR summary" --> SUP_TRACK
```

---

## DIAGRAM 4 — End-to-End Data Flow

**Purpose:** Follows a single piece of data (a teacher logging a lesson) from input all the way to the Principal's dashboard.
**This is the most important diagram for understanding how the system works at runtime.**

```mermaid
flowchart TD
    INPUT["Teacher opens app\nSees today's timetable slots\nauto-populated from TimetableSlot table"]

    subgraph VALIDATE["Layer 2 — Validation"]
        V1["Client-side validation\nRequired fields · Type checks"]
        V2["API Gateway\nJWT auth · Rate limiting"]
        V3["Business Logic\nDoes lesson exist in timetable?\nIs teacher assigned to this class?\nIs date valid?"]
        V4["Consistency Check\nTeacher marked absent but logged lesson?\nFlag automatically"]
    end

    PG_WRITE["PostgreSQL Write\nLesson record created\nAuditLog entry appended\n(immutable — never deleted)"]

    subgraph ASYNC["Async Processing (non-blocking)"]
        EQ["Event published to queue\nRedis Streams or pg_notify"]
        AGG["Aggregation Worker\nUpdates department rollup\nUpdates school snapshot"]
        SCORE["Scoring Engine\nRecomputes teacher composite score\n4-week rolling window\nFairness adjustment applied"]
        REDIS_UP["Redis Keys Updated\nteacher-id-score-current\ndept-id-weekly-rollup\nschool-snapshot-today"]
    end

    subgraph HOD_FLOW["Weekly — HOD Validation"]
        HOD_REV["HOD reviews flagged logs\nApproves or flags each entry"]
        IMMUTABLE["Approved logs become immutable\nAudit-stamped with timestamp + actor"]
    end

    subgraph DASHBOARDS["Layer 5 — Dashboards (reads from Redis)"]
        DASH_T["Teacher Dashboard\nPersonal score · Pending assignments"]
        DASH_H["HOD Dashboard\nPending validations · Dept performance"]
        DASH_D["Deputy Dashboard\nStaff HR metrics · Appraisal evidence"]
        DASH_P["Principal Dashboard\n10-second school snapshot"]
    end

    INPUT --> V1 --> V2 --> V3 --> V4
    V4 -- "valid entry" --> PG_WRITE
    V4 -- "flagged entry" --> HOD_FLOW
    PG_WRITE --> EQ --> AGG --> SCORE --> REDIS_UP
    REDIS_UP --> DASHBOARDS
    HOD_FLOW --> PG_WRITE
```

---

## DIAGRAM 5 — Entity Relationship Diagram (ERD)

**Purpose:** Defines every entity and how they relate. Backend developers build the database schema from this.
**Present to backend devs only (in depth) — show others a simplified version.**

```mermaid
erDiagram
    SCHOOL ||--o{ DEPARTMENT : has
    SCHOOL ||--o{ ACADEMIC_CLASS : has
    SCHOOL ||--o{ TERM : has
    SCHOOL ||--o{ SCHOOL_EVENT : has
    SCHOOL ||--o| SCORING_CONFIG : has

    DEPARTMENT ||--o{ SUBJECT : contains
    DEPARTMENT }o--|| TEACHER : "headed by (HOD)"

    ACADEMIC_CLASS ||--o{ STREAM : has

    STREAM }o--|| TEACHER : "class teacher"
    STREAM ||--o{ STUDENT : contains
    STREAM ||--o{ SUBJECT_GROUP : generated_for

    SUBJECT ||--o{ SUBJECT_GROUP : "grouped into"
    SUBJECT {
        uuid id PK
        string name
        enum type "COMPULSORY or ELECTIVE"
        decimal difficultyWeight
    }

    SUBJECT_GROUP ||--o{ STUDENT_ENROLLMENT : has
    STUDENT ||--o{ STUDENT_ENROLLMENT : has
    STUDENT_ENROLLMENT {
        uuid id PK
        uuid studentId FK
        uuid subjectGroupId FK
        date enrolledAt
    }

    TEACHER ||--o{ TEACHING_ASSIGNMENT : has
    TEACHING_ASSIGNMENT }o--|| SUBJECT_GROUP : for
    TEACHING_ASSIGNMENT {
        uuid id PK
        uuid teacherId FK
        uuid subjectGroupId FK
        date validFrom
        date validTo
    }

    TEACHING_ASSIGNMENT ||--o{ TIMETABLE_SLOT : generates
    TIMETABLE_SLOT {
        uuid id PK
        uuid teachingAssignmentId FK
        uuid termId FK
        enum dayOfWeek
        time startTime
        time endTime
        uuid pairId "for double lessons"
    }

    TERM ||--o{ TIMETABLE_SLOT : scopes

    TIMETABLE_SLOT ||--o{ LESSON : "instance of"
    LESSON {
        uuid id PK
        uuid timetableSlotId FK
        uuid scheduledTeacherId FK
        uuid deliveredById FK
        date lessonDate
        enum status "13 possible statuses"
        string topicCovered
        enum reasonCode
        uuid swapId FK
        uuid compensatesLessonId FK
        uuid schoolEventId FK
        timestamp hodValidatedAt
    }

    LESSON ||--o| LESSON_SWAP : has
    LESSON_SWAP {
        uuid id PK
        uuid originalTeacherId FK
        uuid coveringTeacherId FK
        uuid lessonId FK
        string reason
        boolean compensationPlanned
    }

    LESSON ||--o| SCHOOL_EVENT : "suspended by"
    SCHOOL_EVENT {
        uuid id PK
        enum type "GAMES, EXAM, HOLIDAY, etc."
        date dateStart
        date dateEnd
        json affectedStreams
    }

    LESSON ||--o{ ASSIGNMENT : has
    ASSIGNMENT {
        uuid id PK
        uuid lessonId FK
        uuid teacherId FK
        uuid classId FK
        date givenAt
        date dueDate
        date markedAt
        decimal submissionRate
    }

    TEACHER ||--o{ TEACHER_ATTENDANCE : has
    TEACHER_ATTENDANCE {
        uuid id PK
        uuid teacherId FK
        date date
        enum status "PRESENT, ABSENT, LATE, EXCUSED"
        time arrivalTime
        string reasonCode
        uuid recordedBy FK
    }

    TEACHER ||--o{ ABSENCE_RECORD : has
    ABSENCE_RECORD {
        uuid id PK
        uuid teacherId FK
        date startDate
        date endDate
        enum type "MEDICAL, MATERNITY, STUDY_LEAVE, etc."
        string evidenceRef
    }

    LESSON ||--o{ ASSESSMENT : linked_to
    ASSESSMENT {
        uuid id PK
        uuid teacherId FK
        uuid classId FK
        uuid subjectId FK
        date conductedAt
        decimal classAverage
        decimal highScore
        decimal lowScore
    }

    USER ||--o{ USER_ROLE : has
    USER_ROLE {
        uuid id PK
        uuid userId FK
        enum role "TEACHER, HOD, CLASS_TEACHER, DEPUTY, PRINCIPAL, ADMIN"
        date validFrom
        date validTo
    }
    USER }o--o| TEACHER : "is"

    SCHOOL ||--o{ OPERATIONS_LOG : has
    OPERATIONS_LOG {
        uuid id PK
        enum domain "FOOD, LAB, TRANSPORT, SECURITY, FINANCE"
        date date
        enum status "GREEN, YELLOW, RED"
        json metric
        uuid loggedBy FK
    }

    SCHOOL ||--o{ AUDIT_LOG : has
    AUDIT_LOG {
        uuid id PK
        string entityType
        uuid entityId
        enum action "CREATE, UPDATE, VALIDATE, FLAG"
        uuid actorId FK
        timestamp timestamp
        json previousValue
        json newValue
    }
```

---

## DIAGRAM 6 — Role-Based Access Model

**Purpose:** Shows exactly who can see what data and perform which actions.
**Present to both frontend and backend devs — drives UI scoping and API authorization.**

```mermaid
graph TB
    subgraph ROLES["Role Hierarchy"]
        direction TB

        subgraph PA["PRINCIPAL / ADMIN\nOne account — two switchable views"]
            P_VIEW["Principal View\nRead-only · Full school snapshot\nOperations + Academic + HR + Alerts"]
            A_VIEW["Admin View\nSchool structure management\nUser accounts · Timetable import\nSchool events · Scoring config"]
        end

        subgraph DP_ROLE["DEPUTY PRINCIPAL (HR)"]
            DP_VIEW["Sees: All teaching staff\nLesson logs · Appraisal evidence\nPerformance rankings · HR flags\n\nCan: Export appraisal reports\nRaise or dismiss flags\nOverride HOD validations"]
        end

        subgraph HOD_ROLE["HOD\n(also holds TEACHER role)"]
            HOD_VIEW["Sees: Own department only\nAll teachers in dept · Their lesson logs\nSyllabus progress · Subject averages\n\nCan: Approve or flag lesson logs\nView teacher drill-down\nExport department summary"]
        end

        subgraph CT_ROLE["CLASS TEACHER\n(also holds TEACHER role)"]
            CT_VIEW["Sees: Own teaching data + their stream's students\n\nCan: Enrol students in subjects\nView each student's full academic record\n(subjects they teach only for performance data)"]
        end

        subgraph T_ROLE["TEACHER"]
            T_VIEW["Sees: Own data only\nPersonal timetable · Own lesson logs\nOwn productivity score · Own students\n(filtered to subjects they teach)\n\nCan: Log lessons · Enter test scores\nMark assignments as returned"]
        end

        subgraph AS_ROLE["ADMIN STAFF\n(Kitchen · Security · Transport · Finance)"]
            AS_VIEW["Sees: Their domain only\n\nCan: Log operations data\nfor their specific module only"]
        end
    end

    PA --> DP_ROLE
    DP_ROLE --> HOD_ROLE
    HOD_ROLE --> CT_ROLE
    CT_ROLE --> T_ROLE
    PA -.-> AS_ROLE
```

---

## DIAGRAM 7 — Lesson Lifecycle State Machine

**Purpose:** Every state a lesson can be in, and the rules that determine whether it counts against a teacher's score.
**Critical for backend developers implementing the scoring engine.**

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED : Timetable slot exists for this day

    SCHEDULED --> CONDUCTED : Teacher logs lesson\n+ topic covered
    SCHEDULED --> MISSED_UNEXPLAINED : No log submitted\nby end of day
    SCHEDULED --> MISSED_REASON : Teacher submits log\nwith reason code
    SCHEDULED --> EVENT_SUSPENDED : Admin created\nSchoolEvent for this day

    MISSED_REASON --> EXCUSED_ABSENCE : reason = MEDICAL, MATERNITY\nMATERNITY, STUDY_LEAVE\n(with AbsenceRecord linked)
    MISSED_REASON --> TOD_DUTY : reason = TOD\n(TOD assignment record must exist)
    MISSED_REASON --> HOD_DUTY : reason = HOD_MEETING\n(meeting record must exist)
    MISSED_REASON --> EXAM_DUTY : reason = INVIGILATION\n(exam event must exist)
    MISSED_REASON --> EMERGENCY_DEPARTURE : reason = EMERGENCY\n(partial day — AM only or PM only)
    MISSED_REASON --> SWAPPED : LessonSwap record exists\ncovering teacher logged lesson

    MISSED_UNEXPLAINED --> COMPENSATORY_LINKED : Teacher logs\ncompensatory lesson\nwithin 2 weeks

    CONDUCTED --> HOD_VALIDATED : HOD approves log\n(weekly batch)
    HOD_VALIDATED --> [*] : Immutable — score computed

    note right of CONDUCTED
        Score impact: FULL CREDIT
        Delivery rate: counts as delivered
    end note

    note right of MISSED_UNEXPLAINED
        Score impact: FULL PENALTY
        Delivery rate: counts as missed
    end note

    note right of EMERGENCY_DEPARTURE
        Score impact: 50% PENALTY
        Delivery rate: partial
    end note

    note right of COMPENSATORY_LINKED
        Score impact: 20% PENALTY
        Original missed lesson partially credited
    end note

    note right of EXCUSED_ABSENCE
        Score impact: EXCLUDED
        Denominator shrinks — not penalised
    end note

    note right of TOD_DUTY
        Score impact: EXCLUDED
        Appears in other duties section
    end note

    note right of EVENT_SUSPENDED
        Score impact: EXCLUDED ENTIRELY
        Neither for nor against teacher
    end note

    note right of SWAPPED
        Score impact: SCHEDULED TEACHER NOT PENALISED
        Covering teacher gets extra_delivery credit
        (separate field — not in core score)
    end note
```

---

## DIAGRAM 8 — Timetable Engine Flow

**Purpose:** Shows the full lifecycle of timetable creation — from school setup to published timetable — and how it feeds the rest of the system.
**The timetable is the anchor of the system. Present thi before ERD or data flow.**

```mermaid
flowchart TD
    subgraph SETUP["Phase 1 — School Structure Setup (Admin)"]
        S1["Create Academic Classes\nForm 1, 2, 3, 4"]
        S2["Create Streams per Class\nForm 3 East, Form 3 West, etc."]
        S3["Add Subjects to School\nMark each: COMPULSORY or ELECTIVE"]
        S4["Register Teachers\nAssign subjects each teacher can teach\nAssign roles: HOD, Class Teacher, etc."]
        S5["Create Teaching Assignments\nTeacher → Subject → Stream\nwith valid_from / valid_to dates"]
        S6["Create SubjectGroups\nFor electives: named subset of students\nfrom one or more streams"]
    end

    subgraph RULES["Phase 2 — Scheduling Rules (Admin)"]
        R1["Set lesson frequency per subject\nE.g. Math: 6 lessons per week"]
        R2["Set double lesson rules\nBack-to-back or split within same day?"]
        R3["Define daily time structure\nDay start · Day end · Lesson duration 40min\nBreaks · Lunch · Assembly · Games evening"]
        R4["Set preferences (soft constraints)\nE.g. STEM subjects in morning slots"]
        R5["Add evening schedule items\nDevotions · Guidance sessions · Games · etc."]
    end

    subgraph GENERATE["Phase 3 — Timetable Generation"]
        G1["Engine runs constraint satisfaction\nHard constraints enforced:\n- No teacher double-booked\n- No class double-booked\n- No student elective clash\nSoft constraints applied as preferences"]
        G2["Draft timetable generated\nAll TimetableSlot records created\nLinked to TeachingAssignments"]
        G3["Conflict report generated\nAny unresolvable slots flagged\nfor manual review"]
    end

    subgraph ADJUST["Phase 4 — Review & Adjustment"]
        A1["Admin or Timetable-responsible\nreviews draft"]
        A2["Drag-and-drop adjustments\nSystem checks conflicts on every move"]
        A3["Class teachers review\ntheir stream's timetable"]
        A4["Teachers review\ntheir personal timetable\nAny complaint raised → addressed"]
    end

    subgraph PUBLISH["Phase 5 — Publish"]
        P1["Timetable versioned and published\nBecomes active for the term"]
        P2["Downloads available\nBy class · By teacher · Bulk"]
        P3["School Calendar linked\nHolidays · Exam periods · Games days\nBlocked with one click — affects everyone"]
    end

    subgraph LIVE["Phase 6 — Live System (feeds everything)"]
        L1["Teacher opens app\nSees today's slots auto-populated\nfrom TimetableSlot table"]
        L2["Every lesson log\nvalidated against this timetable"]
        L3["Scoring engine measures\nactual vs scheduled\nusing timetable as baseline"]
        L4["Mid-term change?\nNew TeachingAssignment created\nNew timetable version — old preserved"]
    end

    SETUP --> RULES --> GENERATE --> ADJUST --> PUBLISH --> LIVE
    S5 --> S6
    G1 --> G2 --> G3
    A2 -- "conflict detected" --> A2
    A2 -- "conflict resolved" --> A3
```

---

## DIAGRAM 9 — Scoring Engine Pipeline

**Purpose:** Shows exactly how raw data becomes a fair, defensible productivity score per teacher.
**Critical for backend developers and for explaining the HR value to the client.**

```mermaid
flowchart TD
    subgraph INPUT["Raw Inputs (trigger scoring engine)"]
        I1["New Lesson Log\nsaved to PostgreSQL"]
        I2["New Assessment Entry\ntest score submitted"]
        I3["New TeacherAttendance\nrecord created"]
        I4["Weekly Batch Job\nevery Monday 00:00"]
    end

    subgraph WINDOW["Step 1 — Rolling Window Aggregator"]
        W["Collects all records\nfor this teacher\nover 4-week rolling window\n\nExcludes lessons with status:\nEXCUSED · TOD_DUTY · HOD_DUTY\nEXAM_DUTY · EVENT_SUSPENDED\n(denominator shrinks for legitimate absences)"]
    end

    subgraph FAIR["Step 2 — Fairness Adjuster"]
        F1["Applies class baseline\nAdjusted score = actual − baseline average"]
        F2["Applies subject difficulty weight\nfrom Subject.difficultyWeight field"]
        F3["Applies class size context\nlarger classes penalised less for minor drops"]
    end

    subgraph DIM["Step 3 — Dimension Scorer\n(each dimension scored 0-100)"]
        D1["Dimension 1 — Attendance Score\n= Days Present / Working Days × 100"]
        D2["Dimension 2 — Lesson Delivery Score\n= Lessons Conducted / Lessons Scheduled × 100\n(denominator uses adjusted schedule)"]
        D3["Dimension 3 — Assessment Discipline Score\n= Assignments Marked Within SLA / Total Given × 100\nminus penalty per day over SLA"]
        D4["Dimension 4 — Student Improvement Score\n= mean(class avg this period − class avg baseline)\nnormalised 0-100\nadjusted by: difficulty weight + student baseline"]
    end

    subgraph COMPOSITE["Step 4 — Composite Score Calculator"]
        C["final_score =\n(D1 × w1) + (D2 × w2) + (D3 × w3) + (D4 × w4)\n\nDefault weights:\nw1=0.20  w2=0.25  w3=0.25  w4=0.30\n\nWeights stored in ScoringConfig table\nConfigurable per school or by TSC policy"]
    end

    subgraph CI["Step 5 — Consistency Index"]
        CON["consistency_index =\n1 − (std_dev(weekly_scores) / mean(weekly_scores))\n\nA steady 72% every week\nranks higher than alternating 90% and 40%"]
    end

    subgraph FLAGS["Step 6 — Automated Flag Evaluation"]
        FL1["CHRONIC_ABSENCE: > 3 absences in 2 weeks"]
        FL2["MISSED_LESSONS_HIGH: delivery < 70% this week"]
        FL3["ASSIGNMENT_DELAY: unmarked > 7 days"]
        FL4["STUDENT_DECLINE: class avg fell > 10% over 2 assessments"]
        FL5["NO_DATA_LOGGED: no log in 2+ consecutive teaching days"]
        FL6["TIMETABLE_MISMATCH: logged lesson not in scheduled slots"]
    end

    subgraph STORE["Step 7 — Store Results"]
        ST1["PostgreSQL:\nscore history · evidence log · flags\n(permanent, auditable)"]
        ST2["Redis:\nteacher-id-score-current\nteacher-id-summary-date\ndept-id-weekly-rollup\nschool-snapshot-today\n(fast dashboard reads)"]
    end

    INPUT --> WINDOW --> FAIR --> DIM
    D1 & D2 & D3 & D4 --> COMPOSITE --> CI --> FLAGS --> STORE
```

---

## DIAGRAM 10 — Deployment Architecture

**Purpose:** Shows how the system is deployed in the cloud — from the teacher's device to the database.
**Present to DevOps / backend devs and for infrastructure planning.**

```mermaid
graph TB
    subgraph CLIENTS["Client Layer"]
        MOB["Teacher Mobile\nPWA (offline-capable)\nLocal IndexedDB store\nBackground sync worker"]
        BROWSER["Admin · HOD · Deputy · Principal\nNext.js Web App\nin browser"]
    end

    subgraph CDN["Edge Layer"]
        CF["CDN (Cloudflare)\nStatic asset caching\nDDoS protection\nTLS termination"]
    end

    subgraph APPSERVER["Application Server"]
        NEXT["Next.js App Server\nServer-side rendering\nRole-scoped page delivery"]
    end

    subgraph API["Backend API (Go)"]
        AUTH["Auth Service\nJWT issue · refresh · revoke"]
        ACAD["Academic Service\nLesson logging · Timetable validation"]
        HR["HR / Performance Service\nScoring engine · Flags · Evidence log"]
        STUD["Student Service\nEnrollment · Performance data"]
        OPS["Operations Service\nFood · Lab · Transport · Security · Finance"]
        ANAL["Analytics Service\nAggregation · Trend calculation"]
    end

    subgraph WORKERS["Background Workers"]
        AGG_W["Aggregation Worker\nListens to event queue\nUpdates Redis rollups"]
        SCORE_W["Scoring Worker\nRecomputes scores async\nGenerates/dismisses flags"]
        ALERT_W["Alert Worker\nEvaluates thresholds\nWrites to alerts list"]
    end

    subgraph DATA["Data Layer"]
        PG[("PostgreSQL\nPrimary database\nSource of truth\nAudit log (immutable)\nRow-level security")]
        RD[("Redis\nDashboard cache\nReal-time counters\nEvent queue\nSession store")]
    end

    subgraph SCALE["Scalability Path"]
        PH1["Phase 1 (1-3 schools)\nSingle VPS\nPostgreSQL + Redis co-located"]
        PH2["Phase 2 (10-50 schools)\nSeparate DB server\nPgBouncer connection pooling"]
        PH3["Phase 3 (100+ schools)\nMulti-tenant SaaS\nschoolId-partitioned schemas\nManaged PostgreSQL (RDS or Cloud SQL)"]
    end

    MOB -- "HTTPS (queued offline)" --> CF
    BROWSER -- "HTTPS" --> CF
    CF --> NEXT
    NEXT -- "REST API calls" --> AUTH
    NEXT -- "REST API calls" --> ACAD
    NEXT -- "REST API calls" --> HR
    NEXT -- "REST API calls" --> STUD
    NEXT -- "REST API calls" --> OPS
    NEXT -- "REST API calls" --> ANAL
    ACAD --> PG
    HR --> PG
    STUD --> PG
    OPS --> PG
    ACAD -- "publishes events" --> RD
    PG -- "pg_notify / Redis Streams" --> AGG_W
    AGG_W --> RD
    AGG_W --> SCORE_W
    SCORE_W --> RD
    SCORE_W --> PG
    SCORE_W --> ALERT_W
    ALERT_W --> RD
    ANAL -- "reads aggregates" --> RD
    ANAL -- "reads history" --> PG
```

---

## How to Use These Diagrams in Your Dev Team Briefing

Present them in this order — each one builds on the last:

| Order | Diagram | Audience | Duration |
|---|---|---|---|
| 1 | System Context | Everyone | 5 min |
| 2 | Five-Layer Architecture | Everyone | 5 min |
| 3 | Four Modules Overview | Everyone | 10 min |
| 4 | End-to-End Data Flow | Everyone | 10 min |
| 5 | Lesson Lifecycle State Machine | Backend devs | 15 min |
| 6 | Timetable Engine Flow | Backend devs | 10 min |
| 7 | Scoring Engine Pipeline | Backend devs | 15 min |
| 8 | Role-Based Access Model | Backend + Frontend | 10 min |
| 9 | ERD | Backend devs only | 20 min |
| 10 | Deployment Architecture | Backend + DevOps | 10 min |

> After diagrams 1–4 (the overview session), most frontend developers have enough to start wireframing dashboards.
> After diagrams 5–9 (the deep-dive session), backend developers have enough to start defining the database schema.

---

*End of Diagram Set — v1.0*
*Companion document: system_master_analysis.md*
