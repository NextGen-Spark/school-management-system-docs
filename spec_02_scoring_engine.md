# Module Spec 02 — Scoring Engine
## Real-Time Evidence-Based School Performance & Decision Support System

> **Status:** Pre-development specification
> **Audience:** Backend developers, analytics developers
> **Depends on:** Lesson Logging & Validation (Spec 04), Timetable Engine (Spec 01), Student Performance data
> **Feeds into:** Deputy Principal Dashboard, Principal Dashboard, Appraisal Report export

---

## 1. Purpose & Scope

The Scoring Engine transforms raw evidence (lesson logs, attendance records, test scores) into a **defensible, auditable, fair composite productivity score** per teacher. It is the core of what makes this system viable as an TPAD replacement.

### What this module does:
1. Listens for new evidence events (lesson logs, assessments, attendance updates)
2. Aggregates data over a 4-week rolling window per teacher
3. Applies fairness adjustments (class baseline, subject difficulty, class size)
4. Calculates 4 independent dimension scores (0–100 each)
5. Computes a weighted composite score
6. Calculates a consistency index (reliability over time)
7. Evaluates 6 automated flag conditions
8. Generates structured evidence logs (HR-grade, audit-quality)
9. Stores current scores in Redis (fast reads) and history in PostgreSQL (audit trail)

### What this module does NOT do:
- It does not decide HR outcomes (it surfaces evidence; humans decide)
- It does not score non-teaching staff (they have attendance, not productivity scores)
- It does not operate synchronously — it is entirely async

---

## 2. Entities

### 2.1 ScoringConfig
All weights and thresholds are configurable per school, per term. Never hardcoded.
```
ScoringConfig
├── id                        UUID PK
├── schoolId                  UUID FK → School
├── termId                    UUID FK → Term
├── weightAttendance          DECIMAL(4,3) NOT NULL DEFAULT 0.200
├── weightLessonDelivery      DECIMAL(4,3) NOT NULL DEFAULT 0.250
├── weightAssessmentDiscipline DECIMAL(4,3) NOT NULL DEFAULT 0.250
├── weightStudentImprovement  DECIMAL(4,3) NOT NULL DEFAULT 0.300
├── assignmentSlaDays         INT NOT NULL DEFAULT 3
├── assignmentLatepenaltyPerDay DECIMAL(4,3) NOT NULL DEFAULT 0.020
├── flagThresholdAbsences     INT NOT NULL DEFAULT 3      -- per rolling 2-week window
├── flagThresholdDeliveryRate DECIMAL(4,3) NOT NULL DEFAULT 0.700
├── flagThresholdStudentDecline DECIMAL(4,3) NOT NULL DEFAULT 0.100
├── flagThresholdNoLogDays    INT NOT NULL DEFAULT 2
├── validFrom                 DATE NOT NULL
├── validTo                   DATE NULL
└── CONSTRAINT weights_sum_check CHECK (
      weightAttendance + weightLessonDelivery +
      weightAssessmentDiscipline + weightStudentImprovement = 1.000
    )
```

### 2.2 TeacherScore
Current score per teacher per term. Overwritten with each recalculation.
```
TeacherScore
├── id                      UUID PK
├── teacherId               UUID FK → Teacher
├── termId                  UUID FK → Term
├── weekEndingDate          DATE NOT NULL           -- last day of the rolling 4-week window
├── attendanceScore         DECIMAL(5,2)            -- 0-100
├── lessonDeliveryScore     DECIMAL(5,2)            -- 0-100
├── assessmentDisciplineScore DECIMAL(5,2)          -- 0-100
├── studentImprovementScore DECIMAL(5,2)            -- 0-100
├── compositeScore          DECIMAL(5,2)            -- 0-100
├── consistencyIndex        DECIMAL(5,4)            -- 0.0000 to 1.0000
├── adjustedForBaseline     BOOLEAN DEFAULT TRUE
├── calculatedAt            TIMESTAMP
└── configId                UUID FK → ScoringConfig
```

### 2.3 WeeklyScoreSnapshot
One row per teacher per week — for trend charts and consistency index calculation.
```
WeeklyScoreSnapshot
├── id              UUID PK
├── teacherId       UUID FK → Teacher
├── termId          UUID FK → Term
├── weekNumber      INT NOT NULL      -- ISO week number
├── weekEndingDate  DATE NOT NULL
├── compositeScore  DECIMAL(5,2)
├── attendanceScore DECIMAL(5,2)
├── deliveryScore   DECIMAL(5,2)
├── disciplineScore DECIMAL(5,2)
├── improvementScore DECIMAL(5,2)
└── calculatedAt    TIMESTAMP
```

### 2.4 EvidenceEntry
The HR-grade evidence log. One row per evidence event. **Never deleted.**
```
EvidenceEntry
├── id              UUID PK
├── teacherId       UUID FK → Teacher
├── termId          UUID FK → Term
├── date            DATE NOT NULL
├── type            ENUM(
│                     'MISSED_LESSON',
│                     'DELAYED_MARKING',
│                     'ASSIGNMENT_NOT_MARKED',
│                     'CHRONIC_ABSENCE',
│                     'STUDENT_DECLINE',
│                     'TIMETABLE_MISMATCH',
│                     'NO_DATA_LOGGED',
│                     'LESSON_IMPROVEMENT'   -- positive evidence
│                   ) NOT NULL
├── detail          TEXT NOT NULL         -- human-readable description
├── entityType      VARCHAR(50)           -- e.g. 'lesson', 'assignment', 'assessment'
├── entityId        UUID                  -- links to the specific record
├── validatedBy     UUID FK → User NULL   -- HOD who validated the associated log
├── flagId          UUID FK → ScoreFlag NULL
└── createdAt       TIMESTAMP
```

### 2.5 ScoreFlag
An active flag against a teacher. Flags can be raised automatically or manually (by Deputy Principal).
```
ScoreFlag
├── id              UUID PK
├── teacherId       UUID FK → Teacher
├── termId          UUID FK → Term
├── type            ENUM(
│                     'CHRONIC_ABSENCE',
│                     'MISSED_LESSONS_HIGH',
│                     'ASSIGNMENT_DELAY',
│                     'STUDENT_DECLINE',
│                     'NO_DATA_LOGGED',
│                     'TIMETABLE_MISMATCH'
│                   ) NOT NULL
├── raisedAt        TIMESTAMP NOT NULL
├── raisedBy        ENUM('SYSTEM','DEPUTY_PRINCIPAL') NOT NULL
├── status          ENUM('ACTIVE','DISMISSED','RESOLVED') DEFAULT 'ACTIVE'
├── dismissedAt     TIMESTAMP NULL
├── dismissedBy     UUID FK → User NULL
├── dismissalNote   TEXT NULL
└── detail          TEXT NOT NULL
```

---

## 3. Trigger Conditions

The scoring engine runs asynchronously. It is triggered by:

| Trigger | What Causes It | Processing Priority |
|---|---|---|
| New lesson log submitted | Teacher logs a lesson (any status) | HIGH — recalculate teacher within 60s |
| Lesson log validated by HOD | HOD approves or flags a log | HIGH |
| New assessment score entered | Teacher enters test results | HIGH |
| Teacher attendance record created/updated | Admin or teacher logs attendance | HIGH |
| New assignment marked | Teacher marks assignment as returned | MEDIUM |
| Weekly batch job | Runs every Monday at 00:00 school timezone | MEDIUM — recalculate all teachers |
| Manual trigger | Deputy Principal requests recalculation | LOW |

**Event queue:** All triggers publish an event to Redis Streams:
```json
{
  "eventType": "LESSON_LOGGED",
  "teacherId": "uuid",
  "schoolId": "uuid",
  "termId": "uuid",
  "entityId": "uuid",
  "timestamp": "2025-05-14T09:32:00Z"
}
```
The scoring worker consumes events, deduplicates them per teacher within a 30-second window (to avoid redundant recalculations from rapid successive events), then runs the full pipeline.

---

## 4. Step 1 — Rolling Window Aggregator

The engine always computes scores over a **4-week rolling window** ending today (or the most recent completed week for weekly snapshots).

### 4.1 What gets included in the window
```
windowEnd   = today (or last Friday for weekly snapshot)
windowStart = windowEnd - 28 days
```

### 4.2 Denominator adjustment (CRITICAL for fairness)
When counting scheduled lessons (the denominator for delivery rate), the engine **excludes** lessons with these statuses from both numerator and denominator:

| Excluded Status | Why |
|---|---|
| `EXCUSED_ABSENCE` | Teacher had no control — medical, maternity, study leave |
| `TOD_DUTY` | Teacher was on whole-school duty (verified record exists) |
| `HOD_DUTY` | Teacher was in a department meeting (verified record exists) |
| `EXAM_DUTY` | Teacher was invigilating (verified exam event exists) |
| `EVENT_SUSPENDED` | Whole school event — games day, public holiday, etc. |

> **Rule:** Only exclude a status if a verified linked record exists (AbsenceRecord, TOD assignment, SchoolEvent). If the teacher claims a reason but no linked record exists, the lesson counts as `MISSED` with full penalty.

### 4.3 Window query (pseudocode)
```sql
SELECT
  COUNT(*) FILTER (WHERE status = 'CONDUCTED') AS conducted,
  COUNT(*) FILTER (WHERE status = 'MISSED') AS missed,
  COUNT(*) FILTER (WHERE status IN ('SWAPPED','COMPENSATORY_LINKED')) AS swapped,
  COUNT(*) FILTER (WHERE status IN ('COMPENSATORY_LINKED')) AS compensated_missed,
  COUNT(*) FILTER (WHERE status = 'EMERGENCY_DEPARTURE') AS emergency,
  COUNT(*) AS total_denominator_adjustable
FROM lessons
WHERE teacher_id = :teacherId
  AND lesson_date BETWEEN :windowStart AND :windowEnd
  AND status NOT IN ('EXCUSED_ABSENCE','TOD_DUTY','HOD_DUTY','EXAM_DUTY','EVENT_SUSPENDED')
```

---

## 5. Step 2 — Fairness Adjuster

Applied before scoring. Modifies raw metrics to account for factors outside the teacher's control.

### 5.1 Class Baseline
For student improvement scores, raw class averages are never compared directly.

```
adjusted_improvement = current_class_avg − baseline_class_avg
```
Where `baseline_class_avg` is the class average from the **first assessment of the term** for that subject group.

### 5.2 Subject Difficulty Weight
From `Subject.difficultyWeight` (set by admin, typically 0.80–1.20):
```
difficulty_adjusted_score = raw_score × difficulty_weight
```
A teacher of a high-weight subject (e.g. Further Math, Physics) is marked more leniently on student improvement than a teacher of a low-weight subject.

### 5.3 Class Size Factor
For assignment discipline only:
```
if class_size > 40:
    sla_tolerance_days += 1
if class_size > 60:
    sla_tolerance_days += 2
```
A teacher with 65 students has more lenient marking SLA.

---

## 6. Step 3 — Dimension Scores (0–100 each)

### 6.1 Dimension 1 — Attendance Score

```
attendance_score = (days_present + days_late * 0.7) / total_working_days × 100
```

- `days_present`: TeacherAttendance records with status = `PRESENT`
- `days_late`: TeacherAttendance records with status = `LATE` (counted at 70% credit)
- `total_working_days`: All scheduled working days in the window (excludes SchoolEvents for all-school closures)

**Floor:** 0. **Ceiling:** 100.

---

### 6.2 Dimension 2 — Lesson Delivery Score

```
adjusted_denominator = lessons_scheduled − lessons_excluded
lessons_conducted = conducted + (swapped * 0) + (compensated_missed * 0.8) + (emergency * 0.5)

lesson_delivery_score = lessons_conducted / adjusted_denominator × 100
```

- `CONDUCTED` = full count (1.0)
- `SWAPPED` (teacher was covered) = scheduled teacher not penalised, 0 impact on either side
- `COMPENSATORY_LINKED` missed lesson with linked compensatory lesson = 0.8 credit
- `EMERGENCY_DEPARTURE` = 0.5 credit (partial lesson day)
- `MISSED` (unexplained) = 0 credit

**Floor:** 0. **Ceiling:** 100.

---

### 6.3 Dimension 3 — Assessment Discipline Score

Measures how promptly teachers mark and return assignments.

```
For each assignment given by this teacher in the window:
    days_to_mark = markedAt - givenAt
    adjusted_sla = assignmentSlaDays + class_size_tolerance

    if markedAt is NULL:
        if today - givenAt > 14 days:
            credit = 0                    -- fully overdue
        else:
            score = pending, not yet counted

    elif days_to_mark <= adjusted_sla:
        credit = 1.0                      -- on time

    else:
        overdue_days = days_to_mark - adjusted_sla
        penalty = overdue_days * assignmentLatepenaltyPerDay
        credit = max(0, 1.0 - penalty)

assessment_discipline_score =
    (sum of all credits / total assignments in window) × 100
```

**If no assignments were given in the window:** score = NULL (not penalised, not rewarded — excluded from composite for that dimension).

---

### 6.4 Dimension 4 — Student Improvement Score

```
For each subject group this teacher teaches:
    assessments_in_window = all Assessment records for this group, in window
    if fewer than 2 assessments: skip group (insufficient data)

    improvement = avg(class_average of last 2 assessments)
                - avg(class_average of first 2 assessments)

    fairness_adjusted = improvement × Subject.difficultyWeight

    normalised = (fairness_adjusted + 30) / 60 × 100
    -- normalisation: assumes -30 to +30 is the realistic range
    -- result is clamped to 0-100

student_improvement_score = mean(normalised scores across all taught groups)
```

**If no assessments exist in window:** dimension score = NULL (teacher cannot be penalised for lack of assessment data — HOD should be flagged instead for not scheduling tests).

---

## 7. Step 4 — Composite Score

```
final_score = (
    attendance_score          × config.weightAttendance
  + lesson_delivery_score     × config.weightLessonDelivery
  + assessment_discipline     × config.weightAssessmentDiscipline
  + student_improvement_score × config.weightStudentImprovement
)
```

**NULL dimension handling:** If a dimension is NULL (insufficient data), its weight is redistributed proportionally across the other present dimensions. The composite is still calculated, but flagged in the record as `partialDataWarning = TRUE`.

**Round:** to 2 decimal places.
**Clamp:** 0.00 to 100.00.

---

## 8. Step 5 — Consistency Index

Calculated from the **last 8 weekly snapshots** (full term visibility):

```
weekly_scores = [last 8 WeeklyScoreSnapshot.compositeScore for this teacher]

if len(weekly_scores) < 3:
    consistency_index = NULL  -- insufficient history

else:
    mean = avg(weekly_scores)
    std_dev = standard_deviation(weekly_scores)
    consistency_index = 1 − (std_dev / mean)
    -- clamped to 0.0000 to 1.0000
```

**Interpretation:**
- `1.0000` = perfectly consistent (same score every week)
- `< 0.7000` = high variance — teacher's performance is erratic
- A steady 72% (consistency ≈ 0.98) outranks a volatile 90%/40% (consistency ≈ 0.45)

---

## 9. Step 6 — Automated Flag Evaluation

After each scoring run, the engine evaluates all flag conditions against the teacher's current data:

| Flag | Trigger Condition | Auto-Raise? | Auto-Dismiss? |
|---|---|---|---|
| `CHRONIC_ABSENCE` | TeacherAttendance: > `flagThresholdAbsences` (default 3) absences in rolling 2 weeks | Yes | Yes — when condition no longer met |
| `MISSED_LESSONS_HIGH` | lessonDeliveryScore < `flagThresholdDeliveryRate` × 100 (default 70) this week | Yes | Yes |
| `ASSIGNMENT_DELAY` | Any assignment unmarked where `today - givenAt > 7 days` | Yes | Yes — when assignment marked |
| `STUDENT_DECLINE` | class_average in 2 consecutive assessments each reduced by > `flagThresholdStudentDecline` (default 10%) | Yes | No — requires Deputy Principal dismissal |
| `NO_DATA_LOGGED` | No lesson logged for 2+ consecutive scheduled teaching days | Yes | Yes — when logs appear |
| `TIMETABLE_MISMATCH` | Lesson logged for a slot not in the active TimetableVersion | Yes | No — requires HOD review |

**Flag records:**
- When raised automatically: `raisedBy = 'SYSTEM'`, `detail` = human-readable description with specific dates/values
- When dismissed automatically: `status = 'RESOLVED'`, no `dismissalNote` required
- `STUDENT_DECLINE` and `TIMETABLE_MISMATCH` require manual dismissal by Deputy Principal (with a dismissal note)

---

## 10. Evidence Log Generation

For every flag raised and every significant event, an `EvidenceEntry` row is created:

```json
{
  "teacherId": "uuid-teacher",
  "termId": "uuid-term",
  "date": "2025-05-10",
  "type": "MISSED_LESSON",
  "detail": "Form 3A — Mathematics — Monday 10 May 2025, Period 3 (10:20–11:00). No lesson logged. HOD validated absence as UNEXPLAINED.",
  "entityType": "lesson",
  "entityId": "uuid-lesson",
  "validatedBy": "uuid-hod"
}
```

```json
{
  "teacherId": "uuid-teacher",
  "termId": "uuid-term",
  "date": "2025-05-12",
  "type": "DELAYED_MARKING",
  "detail": "Assignment given 2025-05-01 to Form 3A (Mathematics). Expected marked by 2025-05-04 (3-day SLA). Marked on 2025-05-12. Delay: 8 days. Adjusted SLA for class size (45): 4 days. Effective delay: 7 days.",
  "entityType": "assignment",
  "entityId": "uuid-assignment"
}
```

Evidence entries are used to generate the **term-end appraisal report** — a structured document of all flags, delays, and performance data, exportable as PDF.

---

## 11. Redis Storage Structure

After each scoring run, the engine writes:

```
teacher:{teacherId}:score:current
    → { compositeScore, attendanceScore, deliveryScore, disciplineScore,
        improvementScore, consistencyIndex, calculatedAt, partialDataWarning }
    TTL: 48 hours (refreshed on every recalculation)

teacher:{teacherId}:flags:active
    → [ list of active ScoreFlag objects ]
    TTL: 24 hours

dept:{deptId}:summary:week:{yyyy-Www}
    → { avgCompositeScore, teacherCount, flagCount, topTeacherId, bottomTeacherId }
    TTL: 8 days

school:snapshot:today
    → { lessonDeliveryRate, staffPresentCount, flagCount, lowPerformingDepartments }
    TTL: 24 hours
```

---

## 12. PostgreSQL Storage

```sql
-- On each scoring run:
INSERT INTO teacher_scores (...) ON CONFLICT (teacher_id, term_id)
    DO UPDATE SET
        attendance_score = excluded.attendance_score,
        lesson_delivery_score = excluded.lesson_delivery_score,
        ...
        calculated_at = NOW();

-- Weekly snapshot (batch job only):
INSERT INTO weekly_score_snapshots (...) VALUES (...);
-- No ON CONFLICT — one row per teacher per week is always new

-- Evidence entries and flags: always INSERT, never UPDATE
```

---

## 13. Batch Job — Weekly Scoring Run

Runs every **Monday at 00:00** in school timezone:

```
1. Get all active teachers for all active schools
2. For each teacher:
   a. Run full scoring pipeline (steps 1–6)
   b. Write WeeklyScoreSnapshot
   c. Update TeacherScore
   d. Evaluate all flags
   e. Write any new EvidenceEntries
   f. Update Redis keys
3. Generate school-level aggregates (department averages, school snapshot)
4. Write job completion log with stats
```

---

## 14. API Endpoints

```
GET    /api/v1/scores/teacher/{teacherId}              → Current score (from Redis, fallback to PG)
GET    /api/v1/scores/teacher/{teacherId}/history      → Weekly snapshots (last N weeks)
GET    /api/v1/scores/teacher/{teacherId}/evidence     → All evidence entries for term
GET    /api/v1/scores/department/{deptId}              → Department summary
GET    /api/v1/scores/school                           → School-wide summary

GET    /api/v1/flags/teacher/{teacherId}               → Active flags for teacher
PATCH  /api/v1/flags/{flagId}/dismiss                  → Deputy Principal dismisses a flag (body: {note})

GET    /api/v1/reports/teacher/{teacherId}/appraisal   → Full term evidence report (JSON)
GET    /api/v1/reports/teacher/{teacherId}/appraisal/pdf → PDF export

POST   /api/v1/scores/recalculate/{teacherId}          → Manual recalculation trigger (Deputy+ only)

GET    /api/v1/scoring-config/{schoolId}               → Current scoring config
PATCH  /api/v1/scoring-config/{id}                     → Update weights (Admin only)
```

### Response — GET /api/v1/scores/teacher/{teacherId}
```json
{
  "teacherId": "uuid",
  "teacherName": "Mr. Kamau",
  "termId": "uuid",
  "windowStart": "2025-04-17",
  "windowEnd": "2025-05-15",
  "scores": {
    "attendance": 92.50,
    "lessonDelivery": 88.00,
    "assessmentDiscipline": 75.00,
    "studentImprovement": 61.20,
    "composite": 78.35,
    "consistencyIndex": 0.9120
  },
  "activeFlags": [
    {
      "type": "ASSIGNMENT_DELAY",
      "detail": "Assignment for Form 3A Mathematics given 2025-05-08 not yet marked (7 days). SLA: 3 days.",
      "raisedAt": "2025-05-15T00:00:00Z"
    }
  ],
  "partialDataWarning": false,
  "calculatedAt": "2025-05-15T00:04:22Z"
}
```

---

## 15. Key Design Decisions

| Decision | Rationale |
|---|---|
| Async-only scoring | A teacher logging a lesson must never wait for score recalculation |
| NULL dimension instead of zero | A teacher with no assignments should not be penalised with a zero — they are excluded from that dimension |
| Weights in config table | TSC may mandate national defaults; schools should be able to propose overrides within a permitted range |
| Evidence log is append-only | HR-grade audit requirement — every flag must be traceable to a raw event |
| Student improvement, not raw scores | A weak class that improves is more meaningful than a strong class that stays strong |
| Consistency index is separate from composite | A low-variance teacher with a moderate score may be more suitable for appraisal than a high-variance high-scorer |

---

*End of Spec 02 — Scoring Engine*
