What you’re building can be accurately described as:
A Real-Time, Evidence-Based School Performance & Decision Support System
In plain terms
It is a system that:
Continuously captures verifiable data on teacher activities, student outcomes, and key school operations
Transforms that data into measurable performance indicators
Aggregates insights across levels (teacher → department → school leadership)
Supports both HR evaluation and day-to-day school management decisions
More precise (professional definition)
A data-driven institutional performance system that uses daily operational and academic inputs to generate objective, auditable metrics for teacher appraisal and real-time insights for school leadership.
Core purpose (split clearly)

1. Primary (Core)
   Provide evidence-based teacher appraisal
   Replace or enhance systems used by bodies like the Teachers Service Commission
   Enable fair, transparent, and data-backed HR decisions
2. Secondary (Support)
   Give principals and administrators live visibility into school operations
   Enable data-driven decision-making across:
   Academics
   Staff management
   Resources
   What makes it different
   This system is not:
   Just a school management system ❌
   Just a teacher evaluation tool ❌
   It is:
   A unified intelligence layer that connects teaching activity, learning outcomes, and operational status into one decision framework
   One-line version (if you need it for a pitch)
   A platform that turns daily school activities into real-time, evidence-based insights for evaluating teachers and managing school performance.Solution Architecture Overview
   Real-Time Evidence-Based School Performance & Decision Support System
3. Purpose of This Document
   This document defines the end-to-end architecture and design principles of the system to ensure all developers clearly understand:
   What is being built
   Why it is being built
   How each component fits together
   How data flows across the system
   The goal is to eliminate ambiguity before development begins.
4. System Vision
   The system is a data-driven platform that captures daily school activities and transforms them into:
   Teacher performance evidence (core purpose)
   Operational insights for school leadership (support purpose)
   It operates across multiple levels:
   Individual (Teacher / Staff)
   Department (HOD)
   School Management (Deputy Principal / Principal)
5. Core Design Principles
   3.1 Evidence-Based
   Every metric must be:
   Traceable to raw data
   Verifiable (audit trail exists)
   3.2 Simplicity at Input
   Data entry must be fast (<30 seconds per interaction)
   Mobile-first design
   Works without constant internet (offline-first)
   3.3 Layered Architecture
   Separate concerns into:
   Data Capture
   Processing & Aggregation
   Analytics & Scoring
   Presentation (Dashboards)
   3.4 Role-Based Views
   Each user sees only what is relevant to their role:
   Teacher
   HOD
   Deputy Principal (HR)
   Principal
   3.5 Low Infrastructure Dependency
   System must function without:
   Full LMS
   Advanced hardware
6. High-Level System Architecture
   4.1 Data Input Layer (Capture)
   Sources of data:
   A. Teacher Input (Primary)
   Lesson logs
   Assignment tracking
   Test results
   B. Administrative Input
   Staff attendance
   Resource status (food, lab, transport)
   C. System-Generated Data
   Timetable (preloaded)
   Derived attendance comparisons
   Performance calculations
   4.2 Data Processing Layer
   Responsible for:
   Validating inputs
   Linking data to entities (teacher, class, subject)
   Detecting inconsistencies
   Example:
   Lesson logged but teacher marked absent → flag inconsistency
   4.3 Aggregation Layer
   Transforms raw data into structured summaries:
   Teacher → Department
   Department → School
   Handles:
   Totals
   Averages
   Trends
   4.4 Analytics & Scoring Layer
   Generates meaningful metrics:
   Teacher Metrics:
   Attendance Score
   Lesson Delivery Rate
   Assignment Discipline
   Student Improvement
   Department Metrics:
   Average performance
   Syllabus progress
   School Metrics:
   Total lessons missed
   Staff attendance rate
   Operational health indicators
   4.5 Presentation Layer (Dashboards)
   Teacher Dashboard
   Personal performance
   Trends
   HOD Dashboard
   Department overview
   Teacher comparison
   Subject performance
   Deputy Principal Dashboard
   Staff attendance summary
   Performance flags
   Principal Dashboard
   Daily school snapshot:
   Staff present
   Lessons missed
   Student attendance
   Operational alerts
7. Core Modules
   5.1 Academic Delivery Module (CORE SYSTEM)
   Inputs:
   Lessons scheduled vs taught
   Topics covered
   Assignments
   Test results
   Outputs:
   Lesson completion rate
   Syllabus coverage
   Student performance trends
   5.2 Teacher Performance Module (HR ENGINE)
   Inputs:
   Attendance
   Lesson delivery
   Assessment behavior
   Outputs:
   Productivity score
   Reliability score
   Evidence logs for appraisal
   5.3 Student Performance Module
   Inputs:
   Attendance
   Test scores
   Assignment submission
   Outputs:
   Performance trends
   Engagement indicators
   5.4 Operations Module (SUPPORT SYSTEM)
   Tracks key non-academic indicators:
   Food stock status
   Transport activity
   Security incidents
   Lab resources
   Outputs:
   Alerts
   Status indicators (OK / Warning / Critical)
8. Data Model (Conceptual)
   Core Entities:
   Teacher
   Student
   Class
   Subject
   Lesson
   Assignment
   Assessment
   Department
   Staff (non-teaching)
   Resource
   Relationships:
   Teacher → teaches → Class
   Class → belongs to → Department
   Lesson → linked to → Teacher + Class + Subject
   Assignment → linked to → Lesson
   Assessment → linked to → Class
9. Data Flow Example
   Step 1: Input
   Teacher logs:
   Lesson taught
   Topic covered
   Assignment given
   Step 2: Processing
   System:
   Matches lesson with timetable
   Validates teacher attendance
   Step 3: Aggregation
   Updates teacher totals
   Updates department stats
   Step 4: Analytics
   Recalculates productivity score
   Updates trends
   Step 5: Output
   HOD sees updated department view
   Principal sees updated school snapshot
10. Key Metrics (Examples)
    Teacher-Level
    % Lessons delivered
    Avg marking delay
    Student improvement rate
    Department-Level
    Avg subject performance
    Syllabus completion %
    School-Level
    Total lessons missed
    Staff attendance %
    Operational alerts
11. Validation & Integrity
    To ensure trust:
    HOD approval workflows
    Cross-checking:
    Attendance vs lesson logs
    Assignment vs student confirmation (optional)
    Audit logs for all entries
12. System Constraints
    Must work in low-connectivity environments
    Must minimize manual workload
    Must prevent easy manipulation of data
13. Non-Goals (Important)
    The system will NOT:
    Replace full accounting systems
    Replace full inventory systems
    Replace full LMS platforms
    It will only provide high-value, decision-relevant indicators
14. Success Criteria
    The system is successful if:
    Teachers can log data quickly and consistently
    HODs can identify underperformance early
    Deputy Principal can monitor staff reliability
    Principal can understand school status within seconds
    Data is trusted enough for HR decisions
15. Final Summary
    This system is a layered, data-driven platform that connects:
    Daily teaching activity
    Student learning outcomes
    School operational signals
    into a unified structure that supports:
    Evidence-based teacher evaluation
    Real-time school management decisions
    End of Document
    End-to-End Project Narrative
    Real-Time Evidence-Based School Performance & Decision Support System
16. Project Origin
    The project began from a client need rooted in HR research within the education sector. The core objective was to design a system that could:
    Track teacher productivity
    Provide real-time, evidence-based appraisal
    Potentially replace or improve existing evaluation frameworks used by the Teachers Service Commission
    At the start, the challenge was not technical—it was conceptual:
    What does “teacher productivity” actually mean, and how can it be measured objectively and fairly?
17. Initial Problem Definition
    Early analysis revealed that traditional systems (like TPAD) rely heavily on:
    Periodic evaluations
    Subjective assessments
    Static reporting
    These approaches lack:
    Continuous tracking
    Verifiable evidence
    Real-time visibility
    The project therefore shifted toward answering a more precise question:
    How can we continuously capture real teaching activity and link it to measurable outcomes?
18. First Key Insight: Productivity is Multi-Dimensional
    Teacher productivity was initially misunderstood as “activity” (e.g., showing up, teaching lessons). However, deeper analysis established that true productivity consists of:
19. Inputs
    Attendance
    Lessons conducted
20. Process
    Teaching behavior
    Assignment practices
    Feedback timeliness
21. Outputs
    Student performance
    Learning improvement
    This led to a foundational principle:
    A valid system must capture effort, behavior, and outcomes—not just one dimension.
22. Data-First Approach
    Before any system design, the focus shifted to identifying verifiable data points.
    Criteria were established:
    Observable
    Repeatable
    Attributable
    Difficult to manipulate
    From this, a core dataset emerged:
    Daily:
    Teacher attendance
    Lessons delivered
    Topics covered
    Assignments given
    Weekly:
    Assignment marking
    Syllabus progress
    Student performance trends
    This dataset became the foundation of the system.
23. Environmental Constraint Discovery
    A critical constraint was identified:
    Many schools do not have a functional Learning Management System
    This changed the architecture significantly.
    Instead of relying on automated digital traces, the system had to be:
    Mobile-first
    Lightweight
    Offline-capable
    Based on structured manual input with validation
24. Evolution of the System Scope
    Initially, the system focused purely on teacher evaluation.
    However, further discussions revealed that school leadership (principals, deputies) require broader visibility to manage institutions effectively.
    This expanded the system into two layers:
    6.1 Core Layer (Primary)
    Teacher Evidence & Appraisal System
    Purpose:
    Generate objective, auditable metrics for teacher performance
    Support HR decisions and appraisal processes
    6.2 Support Layer (Secondary)
    School Operations & Decision Support System
    Purpose:
    Provide real-time visibility into:
    Student attendance
    Department performance
    Resource status (food, labs, transport)
    Enable principals to make informed daily decisions
25. Organizational Hierarchy Alignment
    To ensure usability, the system was aligned with real school structures:
    Level 1 — Individual
    Teachers and staff generate raw data
    Level 2 — Department
    Heads of Department (HODs) monitor subject-level performance
    Level 3 — School Management
    Deputy Principal (HR) oversees staff and compliance
    Level 4 — Executive
    Principal views aggregated, decision-ready insights
    This hierarchy informed both data aggregation and dashboard design.
26. Expansion to Whole-School Coverage
    The system further evolved to include non-academic departments, recognizing that:
    School performance is influenced by both academic and operational functions.
    Additional domains included:
    Security
    Transport
    Kitchen/boarding
    Finance
    Laboratory resources
    However, a critical boundary was defined:
    These modules provide status and alerts, not deep operational systems.
27. System Architecture Definition
    The system was structured into layered components:
    9.1 Data Capture Layer
    Sources:
    Teacher inputs (lessons, assignments)
    Administrative inputs (attendance, resources)
    Preloaded structures (timetable)
    9.2 Processing Layer
    Responsibilities:
    Validate inputs
    Detect inconsistencies
    Link data across entities
    9.3 Aggregation Layer
    Transforms:
    Individual data → Department summaries
    Department data → School-level insights
    9.4 Analytics Layer
    Generates:
    Performance metrics
    Trends
    Scores
    9.5 Presentation Layer
    Role-based dashboards:
    Teacher
    HOD
    Deputy Principal
    Principal
28. Core Modules
    The system was divided into four main modules:
29. Academic Delivery (Core)
    Tracks teaching activity and curriculum coverage
30. Teacher Performance (HR Engine)
    Generates productivity scores and evidence logs
31. Student Performance
    Tracks learning outcomes and trends
32. Operations (Support Layer)
    Provides high-level visibility into school resources and logistics
33. Key Metrics Development
    From raw data, the system produces:
    Teacher-Level:
    Attendance rate
    Lesson delivery rate
    Assignment turnaround
    Student improvement
    Department-Level:
    Subject performance
    Syllabus completion
    School-Level:
    Total lessons missed
    Staff attendance
    Operational alerts
34. Advanced Insights Introduced
    To increase system value and differentiation, additional metrics were identified:
    Instructional time lost
    Time-to-feedback
    Performance per teaching hour
    Class-adjusted performance
    Consistency index
    Engagement drop detection
    Data integrity score
    These elevate the system from reporting to intelligent analysis.
35. Design Constraints & Safeguards
    To ensure adoption and reliability:
    Simplicity
    Minimal daily inputs
    Fast data entry
    Fairness
    Context-aware metrics (class difficulty, baseline performance)
    Integrity
    Validation workflows (HOD approvals)
    Audit trails
    Scalability
    Works in low-resource environments
    No dependency on advanced infrastructure
36. Final System Identity
    The project evolved into:
    A real-time, evidence-based school performance and decision support system
    It uniquely combines:
    Teacher productivity measurement
    Student outcome tracking
    School operational awareness
    into a single, unified platform.
37. Expected Impact
    If implemented correctly, the system will:
    Enable objective teacher appraisal
    Improve accountability and transparency
    Provide real-time decision-making capability for school leadership
    Establish a standardized data framework for education systems
38. Conclusion
    This project began as a request to measure teacher productivity but evolved into a comprehensive institutional intelligence platform.
    The final system is designed to:
    Capture reality (daily activities)
    Convert it into evidence (structured data)
    Transform it into insight (metrics and trends)
    Deliver it for action (decision-making dashboards)
    End of Document
    You’re at the perfect stage to introduce diagrams—this is exactly how you align developers before writing code.
    I’ll give you a complete diagram set, each serving a different purpose, plus how they connect. You can turn these into visuals using tools like Draw.io, Figma, or Excalidraw.
39. System Context Diagram (Big Picture)
    Purpose:
    Shows what the system is and who interacts with it
    Components:
    External Actors:
    Teachers
    HODs
    Deputy Principal (HR)
    Principal
    Admin Staff
    System:
    School Performance System
    External Inputs:
    Timetable (preloaded)
    Manual logs
    School records
    Structure (describe to draw)
    [Teachers] ──┐
    [HODs] ──────┼──> [School Performance System] <── [Timetable Data]
    [Deputy] ────┤
    [Principal] ─┘
40. Functional Architecture Diagram (Modules)
    Purpose:
    Breaks system into major modules
    Modules:
    +-----------------------------+
    | Presentation Layer |
    | (Dashboards - Next.js) |
    +-----------------------------+

+-----------------------------+
| Application Layer |
|-----------------------------|
| Academic Module |
| Teacher Performance Module |
| Student Module |
| Operations Module |
+-----------------------------+

+-----------------------------+
| Data Processing Layer |
|-----------------------------|
| Validation Engine |
| Aggregation Engine |
| Scoring Engine |
+-----------------------------+

+-----------------------------+
| Data Layer |
|-----------------------------|
| PostgreSQL (primary DB) |
| Redis (cache/real-time) |
+-----------------------------+ 3. Data Flow Diagram (VERY IMPORTANT)
Purpose:
Shows how data moves through the system
Flow:
[Teacher App]
↓
(Data Input API)
↓
[Backend Service (Go/Java)]
↓
[Validation Layer]
↓
[PostgreSQL] ←→ [Redis Cache]
↓
[Aggregation + Scoring]
↓
[Dashboards (Next.js)]
Key idea:
PostgreSQL = source of truth
Redis = fast access / real-time stats 4. Role-Based Access Diagram
Purpose:
Shows who sees what
Teacher → Own data only

HOD → Department data
└── Teachers under them

Deputy Principal → School-wide staff + HR metrics

Principal → Full school summary + operations 5. Core Data Model Diagram (Simplified ERD)
Purpose:
Helps backend devs understand relationships
Entities:
Teacher ─── teaches ─── Class ─── belongs to ─── Department

Teacher ─── logs ─── Lesson ─── linked to ─── Subject

Lesson ─── has ─── Assignment

Assignment ─── produces ─── Assessment

Student ─── belongs to ─── Class 6. Low-Level Technical Architecture (What you asked for)
Stack:
Backend: Go or Java
Frontend: Next.js
Database: PostgreSQL
Cache: Redis
Diagram:
┌────────────────────┐
│ Frontend (Next.js)│
│ Dashboards + Forms │
└─────────┬──────────┘
│ REST / API
▼
┌──────────────────────────────────┐
│ Backend (Go / Java - API Layer) │
│----------------------------------│
│ Auth Service │
│ Teacher Module │
│ Academic Module │
│ HR/Performance Module │
│ Operations Module │
└──────────────┬───────────────────┘
│
┌─────────────┴─────────────┐
▼ ▼
┌──────────────────┐ ┌──────────────────┐
│ PostgreSQL │ │ Redis │
│------------------│ │------------------│
│ Core Data │ │ Cache │
│ Relationships │ │ Sessions │
│ Historical Logs │ │ Real-time stats │
└──────────────────┘ └──────────────────┘ 7. Real-Time Processing Diagram
Purpose:
Explain how “real-time” works without heavy infrastructure
User logs lesson
↓
API writes to PostgreSQL
↓
Event triggers update
↓
Redis updated (aggregates)
↓
Dashboard reads from Redis
👉 This avoids heavy recomputation 8. Deployment Diagram (Optional but powerful)
If using cloud (example structure):
[Client (Browser / Mobile)]
↓
[CDN / Edge]
↓
[Next.js App Server]
↓
[Backend API (Go/Java)]
↓
[PostgreSQL DB]
↓
[Redis Cluster] 9. How all diagrams connect (this is key)
Context Diagram → Who uses system
Functional Architecture → What exists
Data Flow → How it moves
ERD → How data is structured
Tech Architecture → How it is built
👉 Together, they answer:
“What are we building and how does everything fit?” 10. Recommendation (very important)
Don’t dump all diagrams at once.
Present in this order to your team:
System Context (vision)
Functional Architecture (modules)
Data Flow (how it works)
Tech Architecture (how we build it)
ERD (for backend devs)
Final insight
If your developers understand these diagrams, they will:
Make fewer wrong assumptions
Build consistent components
Avoid rework
If you want next, I can:
Convert these into actual diagram images (clean, presentable)
Or generate Draw.io / Mermaid code you can paste directly
Or design database tables + fields (production-ready)
That’s the next step to move from architecture → implementation.
from all this write a very comprensive soltion architecteur for the systeystem

https://chatgpt.com/share/69d56410-33a4-8333-86f2-95f5d7f2f952, from this link you will find a prejct about
write a very comprenhsive soltion archtecture in markdown for this decision support syste, A Real-Time, Evidence-Based School Performance & Decision Support System.
There is a client of mine they want a system to track teacher productivity they are doing research in HR and how they can better do appraisal to teachers through productivty they need real time evidence based system for that
My question were what does thies even mean what data points would one need to be able to do that what do i do it's a job What your client is asking for is actually a **teacher performance analytics system**—but the key phrase is _“real-time, evidence-based appraisal.”_ That has a very specific meaning in HR and education research.

Let’s break it down clearly and practically so you know what to build (and what _not_ to build).

---

# 1. What they actually mean (in plain terms)

They want a system that:

- Tracks what teachers _do_ (activities)
- Measures the _impact_ of those activities (student outcomes)
- Uses **data (not opinions)** to evaluate performance
- Updates continuously (not just end-of-term reports)

So instead of:

> “This teacher is good”

They want:

> “This teacher consistently improves student scores by X%, submits work on time, and maintains high engagement levels”

---

# 2. The core idea (very important)

Teacher productivity ≠ “how busy they are”

It =
👉 **Inputs (effort) + Process (teaching behavior) + Outputs (student results)**

If you miss one of these, the system becomes biased or useless.

---

# 3. Key data points you need (this is your system blueprint)

## A. Activity / Effort Data (Inputs)

This shows what the teacher is doing daily.

- Lesson attendance (did they show up?)
- Punctuality (time in/out)
- Lessons delivered vs scheduled
- Assignment creation frequency
- Marking turnaround time
- Use of digital tools (LMS logins, uploads)

👉 Source:

- School timetable system
- Biometric / login systems
- Learning Management System (LMS)

---

## B. Teaching Process Quality (Behavior)

This is harder but critical.

- Lesson completion rate (syllabus coverage)
- Student engagement (attendance, participation)
- Feedback quality (how often + depth)
- Classroom observation scores (if applicable)
- Use of teaching materials

👉 Source:

- Classroom observation forms
- LMS interaction data
- Student surveys (careful with bias)

---

## C. Student Outcomes (Outputs)

This is what leadership actually cares about.

- Student grades improvement over time
- Pass/fail rates
- Assignment completion rates
- Exam performance trends
- Value-added metrics (student progress vs baseline)

👉 Important:
Don’t just use raw grades. Use **improvement**.

Example:

- Teacher A: students go from 40 → 70 (high impact)
- Teacher B: students stay at 85 → 87 (low impact)

---

## D. Consistency & Reliability Metrics

- Missed classes
- Late submissions of marks
- Curriculum completion delays
- Student complaints / escalations

---

## E. Context Data (VERY IMPORTANT)

Without this, your system becomes unfair.

- Class size
- Subject difficulty
- Student baseline ability
- School resources

👉 Example:
You cannot compare a math teacher in a weak class vs a top-performing class directly.

---

# 4. How “real-time” fits in

Real-time does NOT mean everything updates instantly.

It usually means:

- Daily/weekly dashboards
- Alerts (missed classes, unmarked assignments)
- Rolling performance scores

---

# 5. What the system should output

You’re not just collecting data—you’re producing:

## 1. Teacher Productivity Score (composite)

A weighted formula like:

- 30% activity
- 30% process quality
- 40% student outcomes

(Weights depend on your client’s research)

---

## 2. Dashboards

For admins:

- Top performing teachers
- At-risk teachers
- Department comparisons

For teachers:

- Personal performance trends
- Improvement suggestions

---

## 3. Evidence Logs (VERY IMPORTANT)

This is what makes it “HR-grade”

Instead of:

> “Low performance”

You show:

- Missed 5 classes in 2 weeks
- 40% assignments unmarked
- Student scores declined by 12%

👉 This is what HR needs for appraisals.

---

# 6. What you should do next (practical steps)

## Step 1: Clarify requirements (don’t skip this)

Ask your client:

- What defines a “good teacher” in your system?
- What data do you already collect?
- Do you have an LMS or everything is manual?
- How often do you want evaluations? (daily, weekly, termly)
- What decisions will this system support? (promotion, training, firing)

---

## Step 2: Start simple (MVP)

Do NOT try to build everything.

Start with:

- Attendance tracking
- Assignment tracking
- Basic student performance trends

Then add:

- Engagement
- Advanced analytics

---

## Step 3: Design architecture

Typical setup:

- Data sources:
  - LMS / School system
  - Attendance system

- Backend:
  - Aggregation + scoring engine

- Frontend:
  - Dashboards (admin + teacher)

---

## Step 4: Be careful (serious risks)

### 1. Bias & fairness

If poorly designed, system can:

- Punish teachers in weaker classes
- Reward easy subjects

### 2. Data quality

Garbage in = garbage out

### 3. Teacher resistance

If it feels like surveillance, adoption will fail

---

# 7. The deeper insight (this is where you stand out)

Most people build:

> Tracking systems

What your client actually wants is:

> A **decision system for HR**

So your value is not just software—it’s:

- Defining metrics
- Designing fair scoring
- Making data explainable

---

# 8. If I were you (honest advice)

Don’t jump into coding yet.

First:

- Turn this into a **clear metric framework**
- Validate it with the client
- THEN build

---

The system they want after the research and testing to be recommend that teacher employer TSC adopt it in place of TpAd the current system,
I know coding is easy i can code anything the problem is coding the wrong thing, what actual data points cN be tracked on say daily basis and at worst weekely
You’re thinking about this the right way: the real risk is not engineering—it’s **measuring the wrong things and baking that into a national system**.

Since they want something that could replace Teachers Service Commission’s TPAD, you need **defensible, auditable, and fair data points**—especially if used for HR decisions.

Below is a **practical, research-aligned breakdown of what you can track daily/weekly** without guessing or inventing metrics.

---

# 1. First principle (non-negotiable)

Only track data that is:

- **Observable** (can be verified)
- **Repeatable** (consistent across schools)
- **Attributable** (clearly linked to the teacher)
- **Hard to fake** (or auditable)

If a metric fails one of these → don’t include it.

---

# 2. Daily trackable data points (high confidence)

These are the **strongest candidates** because they are objective and already exist in most schools.

## A. Attendance & Time-on-Task

- Teacher check-in / check-out time
- Lesson start vs scheduled time
- Lesson end vs scheduled time
- Number of lessons actually delivered

👉 Why this matters:

- Directly measurable
- Already used in HR globally

---

## B. Lesson Delivery Evidence

- Class taught (subject, stream, time)
- Lesson topic covered
- Evidence of lesson (notes uploaded, lesson log, or digital entry)

👉 Important:
You are not measuring _quality_ here, just **proof of work done**

---

## C. Assignment Lifecycle (VERY STRONG SIGNAL)

Track per teacher:

- Assignments given (count)
- Submission rate (% of students who submitted)
- Marking turnaround time (hours/days)
- Feedback provided (yes/no or depth score)

👉 Why this is powerful:

- Directly linked to student learning cycle
- Easy to quantify
- Hard to fake at scale

---

## D. Student Attendance in Teacher’s Classes

- % of students حاضر (present) per lesson

👉 Why:

- Proxy for engagement (not perfect, but useful trend signal)

---

## E. LMS / System Interaction Logs (if digital exists)

- Login frequency
- Content uploads
- Resource sharing
- Quiz creation

👉 Important:
Only use this if the school actually uses a system
Otherwise you’ll bias against teachers in low-tech environments

---

# 3. Weekly trackable data points (higher-level signals)

These are **aggregations or trends**, not raw events.

---

## A. Curriculum Progress

- Topics covered vs planned
- % syllabus completed

👉 Source:
Lesson logs vs curriculum plan

---

## B. Assessment Completion

- % assignments marked within SLA (e.g., 3 days)
- Average grading delay

---

## C. Student Performance Movement (VERY IMPORTANT)

Not raw scores—**change over time**

- Weekly quiz average
- Improvement or decline vs last week

👉 Example:

- Week 1 avg: 52%
- Week 2 avg: 61%
  → +9% improvement attributable (partially) to teacher

---

## D. Consistency Metrics

- Missed lessons per week
- Late starts
- Incomplete lesson logs

---

## E. Engagement Indicators (careful use)

- Assignment submission rate trend
- Attendance trend per class

👉 Note:
These are **supporting signals**, not primary judgment metrics

---

# 4. Data you SHOULD NOT track (or be very careful with)

This is where most systems fail.

## ❌ Student raw grades alone

- Biased by student ability
- Punishes teachers in weaker schools

## ❌ Student opinions as primary metric

- Can be manipulated
- Influenced by strictness/popularity

## ❌ “Effort” metrics like:

- Time spent preparing lessons (not verifiable)
- “Passion” or subjective ratings

---

# 5. The minimum viable dataset (MVP you should build)

If you strip everything down to what is **defensible for TSC-level adoption**, start here:

### DAILY

- Teacher attendance (check-in/out)
- Lessons delivered vs scheduled
- Lesson log (topic taught)
- Assignments given
- Assignments marked + turnaround time

### WEEKLY

- Syllabus coverage %
- Assignment completion rate
- Student performance change (short tests)
- Missed/late lessons

---

# 6. How to combine into productivity (simple, defensible model)

Start with a **transparent formula**:

### Productivity Score =

- 40% Teaching Activity
  (attendance, lessons delivered)

- 30% Assessment Discipline
  (assignments, marking speed, feedback)

- 30% Student Progress
  (improvement, not raw scores)

---

# 7. Critical fairness adjustment (do NOT skip this)

To make it acceptable at national level:

Adjust scores using:

- Baseline student performance
- Class size
- Subject difficulty

👉 Without this:
The system will be rejected (or cause backlash)

---

# 8. Evidence requirement (this is what makes it “replace TPAD”)

Every metric must have **audit trail**

Example:

Instead of:

> “Teacher delayed marking”

You show:

- Assignment given: March 1
- Submitted: March 2
- Marked: March 10
  → Delay: 8 days

This is what HR systems require.

---

# 9. What you should do next (actionable)

## Step 1 — Validate with client

Ask:

- Which of these data points do you already collect?
- Which can realistically be digitized?

## Step 2 — Define data schema

Entities:

- Teacher
- Class
- Lesson
- Assignment
- Submission
- Assessment result

## Step 3 — Prototype scoring (before coding full system)

Use sample data → calculate scores → show:

- Fairness
- Interpretability
- Edge cases

---

# 10. The real insight (this is key)

You’re not building:

> a tracking system

You’re building:

> a **measurement standard for teacher productivity**

If this goes to TSC level, your biggest risk is:

- bias
- lack of explainability
- lack of trust

---

One I'm sure is there is no LMS in many schools in Kenya
You’re absolutely right—and this is a **critical constraint**, not a small detail.

Many schools in Kenya do **not** have a functional Learning Management System, and any system that depends on one will fail adoption—especially if the goal is something the Teachers Service Commission could standardize nationally.

So the correct approach is:

> Build a system that works **without an LMS first**, and only _optionally integrates_ with one later.

---

# 1. What this changes (very important)

You must shift from:

- “automatically captured digital behavior”

To:

- **structured, verifiable manual + lightweight digital capture**

That means:

- Mobile-first
- Low data usage
- Works even with intermittent internet
- Can be validated by a third party (HOD, principal)

---

# 2. Realistic data collection methods (Kenya context)

Instead of LMS logs, use:

## A. Teacher mobile app (primary tool)

Teachers log:

- Lesson taught
- Topic covered
- Assignment given

👉 Takes <1 minute per lesson
👉 Works offline → sync later

---

## B. HOD / Admin validation layer

To prevent “fake logging”:

- HOD confirms:
  - Lesson was actually taught
  - Syllabus progress is reasonable

👉 Weekly validation is enough

---

## C. Student-side lightweight input (optional but powerful)

Not full LMS—just simple signals:

- “Did you receive an assignment this week?” (Yes/No)
- “Was it marked?” (Yes/No)

👉 Can be done via:

- USSD
- Simple form
- Shared device

---

## D. Periodic test scores (manual upload)

- Weekly or bi-weekly quizzes
- Teacher enters:
  - class average
  - or raw marks (if possible)

👉 This gives you **outcome data without LMS**

---

## E. Attendance capture (multiple fallback options)

Depending on school capability:

1. Biometric (best, rare)
2. App check-in (GPS/time-based)
3. Manual register → digitized weekly

---

# 3. Revised DAILY data points (LMS-free)

These are still **strong and defensible**:

### Core daily logs

- Teacher check-in / check-out
- Lesson conducted (Yes/No)
- Subject + class
- Topic covered
- Lesson start delay (optional)

---

### Assignment tracking

- Assignment given (Yes/No)
- Expected submission date

---

### Optional but valuable

- Students present (count, not individual tracking)

---

# 4. WEEKLY data points (LMS-free)

These are your **real performance signals**:

---

## A. Assignment follow-through

- % assignments marked
- Average marking delay

👉 Source:
Teacher logs + HOD validation

---

## B. Syllabus progress

- Topics covered vs planned

👉 This replaces LMS “content tracking”

---

## C. Student performance (simple but powerful)

- Weekly test average per class
- Change from previous test

👉 This is your **outcome metric**

---

## D. Reliability

- Missed lessons
- Late starts
- Incomplete logs

---

# 5. The key design principle (this will save your system)

Every data point must have:

### 1. Teacher input

### 2. Independent verification

### 3. Historical record

Example:

| Metric            | Teacher logs | Verified by  | Evidence        |
| ----------------- | ------------ | ------------ | --------------- |
| Lesson taught     | Yes          | HOD          | Weekly approval |
| Assignment marked | Yes          | Students/HOD | Cross-check     |
| Test scores       | Entered      | Admin        | Score records   |

👉 Without this → system will be gamed

---

# 6. Minimum viable system (realistic for Kenya)

If you build just this, it can work nationally:

## Teacher app

- Log lessons
- Log assignments
- Enter test scores

## Admin/HOD dashboard

- Approve logs
- View summaries
- Flag inconsistencies

## Basic analytics

- Lessons delivered %
- Marking discipline
- Student improvement trend

---

# 7. What “real-time” becomes in this context

Not second-by-second tracking.

It realistically means:

- Daily logs
- Weekly summaries
- Alerts like:
  - “No lessons logged for 2 days”
  - “Assignments not marked in 1 week”

---

# 8. Biggest risks (specific to this environment)

## 1. False reporting

Teachers may log work not done

👉 Solution:

- Random audits
- HOD validation
- Student cross-checks

---

## 2. Overhead

If logging is heavy → teachers won’t use it

👉 Rule:
Each lesson log must take **<30 seconds**

---

## 3. Resistance

If it feels like punishment → rejection

👉 Position it as:

- Support tool
- Not just evaluation

---

# 9. The deeper opportunity (this is where you win)

Because there’s no LMS, you’re not just building a system—you’re defining:

> **The first standardized digital teaching record system**

If done right, this becomes:

- A national dataset
- A benchmarking engine
- A foundation for future EdTech

---

# 10. What you should do next (very practical)

Before writing code:

### Step 1 — Design the “daily log flow”

Example:

1. Open app
2. Select class
3. Select subject
4. Enter topic
5. Toggle:
   - Lesson completed ✅
   - Assignment given ✅

Done.

---

### Step 2 — Design weekly validation flow

HOD sees:

- All logs
- Flags inconsistencies
- Approves/rejects

---

### Step 3 — Simulate real usage

Take:

- 2 teachers
- 2 weeks of fake data

Run:

- Logging
- Validation
- Scoring

We can do everything else from timetable master school Time table for all classses, class attendance and performance exams, other tests, assignment etc, teacher performance attedance,
From what the client was saying they want it departmentally from individual contribution to departmental, then aggregates at the deputy principal who is responsible of human resources to ensure they work as they should, at the end of the day principal gets aggregated data of how school was during the day attendance missed or present reasons why absent how many inthe whole school etc, how is the store performing in terms of food resevers etc in laboratory how are the chemicals the resourcess
What they need is while helping HR at employer level should help the principals who are the grassroots ground school administrator/managers better make the decision making by providing data to do so
What your client is describing is **not just a teacher productivity tool** anymore.

It’s a **full school operations intelligence system** that:

- Feeds HR (for appraisal, potentially replacing TPAD)
- Supports Heads of Department (HODs)
- Empowers Deputy Principal (HR oversight)
- Gives the Principal a **real-time operational picture of the entire school**

That’s a much bigger—and more valuable—system if designed correctly.

---

# 1. The real structure (this is your system backbone)

You need a **hierarchical data model** that mirrors how schools actually run:

### Level 1 — Individual (Teacher)

- Daily teaching activity
- Attendance
- Assignments
- Student performance

↓

### Level 2 — Department (HOD)

- Aggregated teacher performance
- Subject performance (e.g., Math, Sciences)
- Curriculum coverage
- Resource usage (labs, materials)

↓

### Level 3 — School Operations (Deputy Principal / HR)

- Staff attendance across school
- Missed lessons summary
- Performance trends
- Compliance issues

↓

### Level 4 — Executive View (Principal)

- Whole-school dashboard:
  - Teacher attendance
  - Student attendance
  - Academic performance
  - Resources (food, labs, facilities)

---

# 2. Break the system into 4 modules (clear architecture)

This is how you avoid building chaos.

---

## MODULE A — Academic Delivery (Core of productivity)

This feeds both **HR + performance**

### Daily data:

- Lessons scheduled vs taught
- Teacher attendance
- Topics covered
- Assignments given

### Weekly:

- Syllabus coverage
- Test scores
- Student progress

---

## MODULE B — Human Resource Monitoring

This is what aligns with Teachers Service Commission needs

### Data:

- Teacher attendance (present/absent/late)
- Missed lessons (with reason)
- Workload (lessons per week)
- Consistency over time

### Output:

- Individual performance reports
- Flags (chronic absenteeism, low delivery)

---

## MODULE C — Student & Academic Outcomes

### Data:

- Class attendance
- Exam/test performance
- Assignment completion

### Output:

- Class performance trends
- Department performance comparisons

---

## MODULE D — School Operations (this is what makes your system unique)

This is what your client emphasized heavily.

### 1. Boarding / Food (if applicable)

- Food stock levels
- Consumption rates
- Days of stock remaining

### 2. Laboratory

- Chemical inventory
- Usage logs
- Low stock alerts

### 3. General resources

- Textbooks (if tracked)
- Facility usage

👉 This is **not HR**, but it supports **principal decision-making**

---

# 3. What each role should see (very important)

If you don’t separate views, the system becomes unusable.

---

## 👨‍🏫 Teacher View

- Log lessons
- Track own performance
- See simple stats

---

## 👨‍🔬 HOD View

- All teachers in department
- Subject performance
- Syllabus progress
- Flags:
  - Who is behind?
  - Which classes are struggling?

---

## 👔 Deputy Principal (HR View)

- Staff attendance summary
- Missed lessons (school-wide)
- Performance rankings (careful with this)
- Alerts:
  - Absenteeism
  - Low productivity

---

## 🏫 Principal Dashboard (Executive)

This is the most important design.

Daily snapshot:

- Teachers present: X / Y
- Students present: X / Y
- Lessons missed: X
- Departments underperforming: X

Operations:

- Food stock: X days remaining
- Lab resources: OK / Low
- Critical issues: alerts

👉 This is a **decision dashboard**, not raw data

---

# 4. The key insight (this is where most people fail)

You are combining **two worlds**:

### 1. HR evaluation system

(teacher productivity, compliance)

### 2. School management system

(operations, resources, academics)

If you mix them poorly:

- HR becomes noisy
- Operations become cluttered

So you must:

> Keep modules separate, but connect them at the dashboard level

---

# 5. Daily data points (final refined list)

From everything you said, here is your **clean, realistic daily dataset**:

### Teachers

- Present / absent / late
- Lessons scheduled vs taught
- Lesson topic
- Assignment given (Yes/No)

---

### Students

- Class attendance (count or %)

---

### Academics

- Tests conducted (if any)
- Marks entered (optional daily)

---

### Operations

- Food stock update (if boarding)
- Lab usage (if used that day)
- Incident reports (optional)

---

# 6. Weekly aggregation (what leadership actually uses)

- Teacher attendance rate
- Lessons completion rate
- Assignment marking rate
- Student performance trend
- Department ranking (by improvement, not raw scores)

---

# 7. How this helps decision-making (what client really wants)

## For HOD:

- “Which teacher is not covering syllabus?”

## For Deputy Principal:

- “Which teachers are consistently missing lessons?”

## For Principal:

- “Is my school functioning properly today?”

## For TSC-level HR:

- “Which teachers are performing based on evidence?”

---

# 8. Important warning (very real risk)

If you try to:

- Track everything
- At high frequency
- With manual input

👉 The system will collapse (too much workload)

---

# 9. Design rule (non-negotiable)

Every daily input must pass:

> Can a teacher log this in under 30 seconds?

If not → remove or redesign it

---

# 10. What you should do next (practical, high-value step)

Before coding anything:

### 1. Draw this structure (literally)

- Teacher → Department → School → Operations

### 2. Define:

- Exact fields per module
- Who enters them
- Who validates them

### 3. Build a **1-week simulation**

Use:

- 3 teachers
- 2 departments

Run:

- Data entry
- Aggregation
- Dashboard output

👉 This will expose:

- Missing data
- Overhead
- Bias

---

# Final insight (this is your opportunity)

If you execute this well, you’re not just building software for a client.

You’re building:

> A **school intelligence platform** that could standardize how schools are managed—not just how teachers are evaluated.
> We haven't got to coding yet i wnat to add also aside from academia there are other departments which support thing like support staff raging from security, drivers, cooks, finance departments, etc thats all data points of some kind
> Good—you’re now seeing the _full picture_. What you’re designing is not a “teacher system” anymore, it’s a **complete institutional performance system**.

And you’re correct: **every role in a school produces measurable signals**. The challenge is deciding **which ones are meaningful, fair, and practical to track**.

---

# 1. The big shift you just introduced

You’ve expanded from:

> Academic + Teachers

To:

> **Whole-organization productivity**

That includes:

- Academic staff (teachers)
- Operational staff (security, cooks, drivers)
- Administrative staff (finance, HR, procurement)

So your system now needs:

> A **universal performance framework** that works across different job types

---

# 2. The correct way to unify all departments

Do NOT try to measure everyone the same way.

Instead, define a **common structure**:

Every role is measured using:

### 1. Attendance (Did they show up?)

### 2. Task Completion (Did they do their job?)

### 3. Output/Outcome (What result did they produce?)

### 4. Reliability (How consistent are they?)

This structure works for _every department_.

---

# 3. Department-by-department data points (practical, Kenya context)

## A. Security Staff

### Daily:

- Present / absent
- Shift start/end time
- Incident reports (Yes/No + type)
- Patrol logs (if applicable)

### Weekly:

- Number of incidents handled
- Missed shifts
- Response time (if trackable)

👉 Output = **Safety & incident handling**

---

## B. Drivers (School transport)

### Daily:

- Trip logs (route, time)
- Students transported (count)
- Fuel usage (optional)
- Delays / incidents

### Weekly:

- Trips completed vs scheduled
- Vehicle downtime
- Maintenance issues reported

👉 Output = **Transport reliability**

---

## C. Kitchen / Cooks (Boarding schools)

### Daily:

- Meals prepared (breakfast/lunch/dinner)
- Meals served (count estimate)
- Stock used (basic logging)

### Weekly:

- Food consumption rate
- Stock remaining (days left)
- Shortages / incidents

👉 Output = **Food service consistency**

---

## D. Finance Department

### Daily:

- Transactions recorded
- Payments processed
- Receipts issued

### Weekly:

- Reconciliation status (done/not done)
- Pending payments
- Budget vs actual (basic)

👉 Output = **Financial accuracy & timeliness**

---

## E. Procurement / Stores

### Daily:

- Items issued (what, quantity)
- Requests received

### Weekly:

- Stock levels
- Low stock alerts
- Procurement delays

👉 Output = **Resource availability**

---

## F. Laboratory (if applicable)

### Daily:

- Practical sessions conducted
- Chemicals used

### Weekly:

- Remaining stock
- Expired/damaged items
- Reorder alerts

👉 Output = **Lab readiness**

---

# 4. The unifying model (this is your core system design)

Now combine everything into one structure:

| Department | Attendance | Tasks        | Output               | Reliability       |
| ---------- | ---------- | ------------ | -------------------- | ----------------- |
| Teachers   | ✔          | Lessons      | Student progress     | Consistency       |
| Security   | ✔          | Patrols      | Incidents handled    | Shift reliability |
| Drivers    | ✔          | Trips        | Students transported | On-time rate      |
| Kitchen    | ✔          | Meals        | Meals served         | Consistency       |
| Finance    | ✔          | Transactions | Accuracy             | Timeliness        |

👉 This table is **gold**. This is your system logic.

---

# 5. What the Principal actually needs (clarified)

From everything you said, the principal does NOT want raw data.

They want:

## A. Daily snapshot (executive summary)

- Staff present: X / Y
- Teachers absent: X
- Lessons missed: X
- Students present: X%

Operations:

- Food stock: X days remaining
- Transport: OK / Issues
- Security: Incidents (if any)

---

## B. Alerts (most important)

- “3 teachers absent today”
- “Food stock below 3 days”
- “Driver missed morning route”
- “Finance reconciliation pending”

👉 Alerts drive decisions, not dashboards

---

# 6. The real design challenge (this is where most systems fail)

You now have **too many data points**.

If you try to:

- Track everything daily
- For every department

👉 The system will collapse due to:

- Data entry fatigue
- Poor data quality

---

# 7. The rule that will save your system

For each department, define:

> **1–3 critical daily inputs only**

Everything else becomes:

- Weekly
- Or automated
- Or removed

---

# 8. Example of “good vs bad” design

## ❌ Bad (too heavy)

Kitchen:

- Track every ingredient daily

## ✅ Good

Kitchen:

- Meals served ✔
- Stock level (days remaining) ✔

---

# 9. Final refined MVP (whole school)

If you had to launch across Kenya today:

### DAILY (minimal but powerful)

**Teachers**

- Present / absent
- Lessons taught
- Assignment given (optional)

**Students**

- Attendance %

**Operations**

- Food stock (days remaining)
- Key incidents (security/transport)

---

### WEEKLY

- Student performance trends
- Syllabus coverage
- Staff reliability
- Resource stock levels

---

# 10. The deeper insight (this is your advantage)

Most systems:

- Focus only on academics

Yours:

- Connects **people + performance + operations**

That means:

> You’re building a **school operating system**, not just an appraisal tool

---

# 11. What you should do next (very specific)

Before anything else:

### Step 1 — List all departments

(Including non-academic)

### Step 2 — For EACH department:

Define:

- 2 daily data points
- 2 weekly data points

### Step 3 — Test this rule:

> Can this be recorded in under 30 seconds?

If no → redesign

---

# Final thought

You’re now very close to something serious.

If this is done right, it can:

- Replace TPAD (HR layer)
- Become a school management standard
- Scale nationally

That clarification actually **locks the design in the right direction**.

What you’re building is:

> **A teacher evidence system (core) + a school operations support layer (secondary)**

If you keep that separation clear, the system will stay focused _and_ still be powerful for principals.

---

# 1. Final structure (clean and defensible)

## CORE (Primary — what replaces TPAD)

👉 Teacher productivity & evidence system
→ feeds HR, appraisal, and possibly Teachers Service Commission

## SUPPORT (Secondary — management layer)

👉 School operations insights
→ helps principals run the school daily

---

# 2. Why this separation matters (very important)

If you mix them:

- Teacher evaluation becomes noisy (“why is food stock affecting my score?”)
- Operations become over-engineered

So the rule is:

> **Teacher data = evaluated**
> **Operations data = monitored (not scored against teachers)**

---

# 3. CORE system (Teacher — your main focus)

This must be **tight, accurate, and defensible**

## Daily (evidence capture)

- Teacher attendance (present / late / absent)
- Lessons taught vs scheduled
- Lesson topic covered
- Assignment given (Yes/No)

---

## Weekly (performance signals)

- Lessons completion rate (%)
- Assignment marking turnaround
- Syllabus coverage
- Student performance change (short tests)

---

## Output (HR-ready)

- Productivity score
- Evidence log (audit trail)
- Flags:
  - Missed lessons
  - Delayed marking
  - Low progress

👉 This is what can realistically challenge TPAD

---

# 4. SUPPORT system (for principals & managers)

This should be:

- Lightweight
- High-level
- Decision-focused

---

## Daily snapshot (principal view)

### Academic (from core system)

- Teachers present: X / Y
- Lessons missed: X
- Students present: X%

---

### Operations (support layer)

- Food stock: X days remaining
- Transport: OK / issue
- Security incidents: X

---

👉 Important:
These are **status indicators**, not deep tracking systems

---

# 5. What NOT to do (critical mistake to avoid)

Do NOT:

- Build full inventory systems for food/labs
- Build full finance systems
- Track every operational detail

Because:

> That turns your product into a bulky ERP → high failure risk

---

# 6. The correct philosophy for support modules

For non-academic departments:

> Track **only what affects decision-making today**

---

### Good examples:

- “Food stock below 3 days” ✅
- “Driver missed route” ✅
- “Security incident occurred” ✅

---

### Bad examples:

- Detailed ingredient tracking ❌
- Full accounting system ❌
- Complex procurement workflows ❌

---

# 7. How everything connects (this is your real architecture)

Think of it like this:

## Teacher Layer (core engine)

- Generates performance data
- Feeds HR decisions

↓

## Aggregation Layer

- Department summaries
- School summaries

↓

## Executive Layer (principal dashboard)

- Shows:
  - Academic health
  - Operational status

---

# 8. The key insight (this is your winning angle)

Your system is:

> **Evidence-first for teachers**
>
> - **Awareness-first for school management**

That balance is exactly what your client described.

---

# 9. Practical design rule (keep this strict)

For every feature ask:

> “Is this needed to evaluate teachers?”
> → YES → Core system

> “Is this needed to help principals make decisions?”
> → YES → Support system

> Otherwise → remove it

---

# 10. What you should do next (very high-value step)

Before coding:

## Step 1 — Write 2 separate specs

### Spec A — Teacher Evidence System

- Exact fields
- Scoring logic
- Validation rules

### Spec B — School Operations Dashboard

- 5–10 key indicators only
- Daily snapshot format

---

## Step 2 — Design the principal’s screen

Because that’s where everything comes together.

It should answer in **10 seconds**:

- Are teachers working?
- Are students learning?
- Is the school functioning?

---

# Final insight

If you execute this well, your system will:

- Be simple enough to adopt
- Be strong enough to replace TPAD
- Be useful enough that principals actually rely on it daily

---

If you want next, I can:

- Define the **exact data schema for the teacher core system**
- Or design the **principal dashboard layout (very critical)**
- Or help you create a **scoring model that HR can defend**

That’s the step that turns this from a “good idea” into a system that can actually be adopted nationally.a

# Real-Time, Evidence-Based School Performance & Decision Support System

## Comprehensive Solution Architecture

**Version:** 1.0  
**Status:** Pre-Development Reference  
**Audience:** Engineering Team, Product Owners, Client Stakeholders

---

## Table of Contents

1. [System Identity & Purpose](#1-system-identity--purpose)
2. [Design Principles](#2-design-principles)
3. [System Boundaries & Non-Goals](#3-system-boundaries--non-goals)
4. [Stakeholder & Role Model](#4-stakeholder--role-model)
5. [High-Level Architecture](#5-high-level-architecture)
6. [Module Definitions](#6-module-definitions)
7. [Data Model](#7-data-model)
8. [API Design Strategy](#8-api-design-strategy)
9. [Scoring & Analytics Engine](#9-scoring--analytics-engine)
10. [Real-Time Processing Architecture](#10-real-time-processing-architecture)
11. [Role-Based Dashboard Specifications](#11-role-based-dashboard-specifications)
12. [Data Integrity & Validation Framework](#12-data-integrity--validation-framework)
13. [Offline-First Strategy](#13-offline-first-strategy)
14. [Security Architecture](#14-security-architecture)
15. [Technology Stack](#15-technology-stack)
16. [Deployment Architecture](#16-deployment-architecture)
17. [Implementation Roadmap](#17-implementation-roadmap)
18. [Key Risks & Mitigations](#18-key-risks--mitigations)

---

## 1. System Identity & Purpose

### 1.1 What Is Being Built

A **layered, data-driven institutional performance platform** that continuously captures daily school activities and transforms them into:

- **Evidence-based teacher appraisal** (core purpose) — objective, auditable, and fair enough to support or replace TPAD at Teachers Service Commission level
- **Real-time school operations intelligence** (support purpose) — giving principals and administrators live visibility across academic, HR, and operational domains

### 1.2 One-Line Definition

> A platform that turns daily school activities into real-time, evidence-based insights for evaluating teachers and managing school performance.

### 1.3 Separation of Concerns (Critical)

The system operates in two non-overlapping tracks:

| Track                                    | Purpose                                      | Primary Consumer           |
| ---------------------------------------- | -------------------------------------------- | -------------------------- |
| **Core: Teacher Evidence System**        | Generate defensible HR metrics for appraisal | Deputy Principal (HR), TSC |
| **Support: School Operations Dashboard** | Real-time decision-making signals            | Principal, HODs, Admin     |

These tracks share data infrastructure but **must never mix scoring logic**. A food stock alert does not affect a teacher's productivity score.

---

## 2. Design Principles

### 2.1 Evidence-First

Every performance metric must be:

- **Traceable** — linkable to a specific raw data point
- **Verifiable** — independently confirmable by a second party (HOD, admin)
- **Auditable** — timestamped, actor-stamped, and immutable once validated

### 2.2 Simplicity at the Point of Input

- Any daily data entry must complete in **under 30 seconds**
- Mobile-first UI; designed for smartphones on 3G
- Offline-capable with background sync

### 2.3 Fairness by Design

No teacher score is comparable in isolation without context adjustment:

- Baseline student ability
- Class size
- Subject difficulty weighting
- Resource availability

### 2.4 Layered Aggregation

Data always flows bottom-up:

```
Individual (Teacher/Staff)
    → Department (HOD)
        → School Management (Deputy Principal)
            → Executive (Principal)
```

### 2.5 Minimum Viable Tracking

For non-academic departments: track only **status indicators** (OK / Warning / Critical), not operational detail. The system is a **decision layer**, not an ERP.

### 2.6 Low Infrastructure Dependency

Must operate without:

- A Learning Management System (LMS)
- Biometric hardware (fallback paths exist)
- Reliable high-speed internet

---

## 3. System Boundaries & Non-Goals

### 3.1 In Scope

| Domain                    | What the System Does                                 |
| ------------------------- | ---------------------------------------------------- |
| Teacher Performance       | Captures, scores, and surfaces evidence              |
| Student Academic Outcomes | Tracks attendance, test scores, assignment trends    |
| School HR Monitoring      | Staff attendance, reliability metrics                |
| Operational Status        | Food, lab, transport, security — status signals only |
| Dashboards                | Role-scoped views at every level                     |

### 3.2 Explicitly Out of Scope

| Domain                         | Why Excluded                                                          |
| ------------------------------ | --------------------------------------------------------------------- |
| Full accounting/finance system | Would bloat scope; use dedicated tools                                |
| Full inventory management      | Not needed for decision-layer signals                                 |
| Full LMS                       | Too heavy for Kenya context; system works without it                  |
| Payroll                        | HR appraisal data can feed payroll systems via export; not built here |

---

## 4. Stakeholder & Role Model

### 4.1 Roles & Permissions Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRINCIPAL                                │
│  Full school view: academic + HR + operations + alerts          │
├─────────────────────────────────────────────────────────────────┤
│                    DEPUTY PRINCIPAL (HR)                        │
│  Staff-wide HR metrics, appraisal reports, compliance flags     │
├────────────────────────┬────────────────────────────────────────┤
│        HOD             │       ADMIN STAFF                      │
│  Department academic   │  Non-academic ops logging              │
│  + teacher view        │  (food, security, transport)           │
├────────────────────────┴────────────────────────────────────────┤
│                         TEACHER                                 │
│  Own data only: lesson logs, assignments, personal dashboard    │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Role Definitions

| Role             | Data Entry                        | Validation            | Views                |
| ---------------- | --------------------------------- | --------------------- | -------------------- |
| Teacher          | Lessons, assignments, test scores | None                  | Own performance      |
| HOD              | Department-level notes            | Teacher logs approval | Department view      |
| Deputy Principal | None                              | School-wide flags     | HR + staff analytics |
| Principal        | None                              | None (executive)      | Full school snapshot |
| Admin Staff      | Operations logs                   | None                  | Their domain only    |
| System Admin     | Configuration                     | All                   | System-wide          |

---

## 5. High-Level Architecture

### 5.1 Layered Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                  PRESENTATION LAYER                      │
│         Next.js — Role-scoped web dashboards            │
│         React Native / PWA — Mobile teacher app         │
└────────────────────────┬────────────────────────────────┘
                         │ HTTPS / REST
┌────────────────────────▼────────────────────────────────┐
│                  APPLICATION LAYER                       │
│                Backend API (Go / Java)                  │
│  ┌─────────────┐ ┌──────────────┐ ┌─────────────────┐  │
│  │ Auth Service│ │Academic Svc  │ │  HR/Perf Svc    │  │
│  └─────────────┘ └──────────────┘ └─────────────────┘  │
│  ┌─────────────┐ ┌──────────────┐ ┌─────────────────┐  │
│  │Student Svc  │ │Operations Svc│ │ Analytics Svc   │  │
│  └─────────────┘ └──────────────┘ └─────────────────┘  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│               DATA PROCESSING LAYER                      │
│  ┌──────────────────┐  ┌──────────────────────────────┐ │
│  │ Validation Engine│  │   Aggregation Engine         │ │
│  └──────────────────┘  └──────────────────────────────┘ │
│  ┌──────────────────┐  ┌──────────────────────────────┐ │
│  │  Scoring Engine  │  │   Consistency Checker        │ │
│  └──────────────────┘  └──────────────────────────────┘ │
└────────────────────────┬────────────────────────────────┘
                         │
         ┌───────────────┴──────────────┐
         ▼                              ▼
┌─────────────────┐           ┌──────────────────┐
│   PostgreSQL    │           │     Redis         │
│ (Source of Truth│           │  (Cache + Real-   │
│  + Audit Logs)  │           │   time stats)     │
└─────────────────┘           └──────────────────┘
```

### 5.2 Data Flow (End-to-End)

```
[Teacher App / Admin Input]
          ↓
[Input Validation API]         ← rejects bad data with structured errors
          ↓
[Backend Service]
          ↓
[Validation Engine]            ← cross-checks against timetable, attendance
          ↓
[PostgreSQL Write]             ← immutable append, audit log stamped
          ↓
[Async Event Trigger]          ← via internal queue or DB trigger
          ↓
[Aggregation Engine]           ← updates department + school rollups
          ↓
[Scoring Engine]               ← recomputes affected teacher/dept scores
          ↓
[Redis Cache Update]           ← dashboard reads this, not live DB
          ↓
[Dashboard (Next.js)]          ← role-scoped, reads from Redis
```

---

## 6. Module Definitions

### 6.1 Module A — Academic Delivery (Core)

**Purpose:** Generate verifiable proof of teaching work done.

**Daily Inputs:**

| Field                                    | Source                            | Validation                   |
| ---------------------------------------- | --------------------------------- | ---------------------------- |
| Teacher attendance (present/absent/late) | Teacher app / Admin               | Cross-check with lesson logs |
| Lesson conducted (Yes/No)                | Teacher app                       | Must match timetable slot    |
| Subject + Class                          | Selected from preloaded timetable | Auto-linked                  |
| Topic covered                            | Free text (short)                 | Required if lesson = Yes     |
| Assignment given (Yes/No)                | Teacher toggle                    | —                            |
| Lesson start delay (minutes)             | Optional timestamp                | —                            |

**Weekly Inputs:**

| Field                                           | Source                                     |
| ----------------------------------------------- | ------------------------------------------ |
| Assignments marked (count)                      | Teacher input + HOD cross-check            |
| Syllabus topics covered vs planned              | Derived from daily logs vs curriculum plan |
| Short test scores (class average or individual) | Teacher input                              |

**Outputs:**

- Lesson completion rate (%)
- Syllabus coverage rate (%)
- Assignment turnaround time (days)
- Student performance trend (week-on-week)

---

### 6.2 Module B — Teacher Performance / HR Engine (Core)

**Purpose:** Generate defensible, auditable performance evidence for appraisal.

**Key Metrics Generated:**

| Metric                      | Calculation                                                     |
| --------------------------- | --------------------------------------------------------------- |
| Attendance Rate             | Days present / Working days × 100                               |
| Lesson Delivery Rate        | Lessons taught / Lessons scheduled × 100                        |
| Assignment Discipline Score | % assignments marked within SLA (e.g., 3 days)                  |
| Student Improvement Index   | Avg class score change over rolling 4-week window               |
| Consistency Index           | Variance in weekly performance scores (lower = more consistent) |
| Instructional Time Lost     | Sum of lesson gaps × average lesson duration                    |

**Composite Productivity Score (weighted):**

```
Productivity Score =
  (Attendance Rate × 0.20)
+ (Lesson Delivery Rate × 0.25)
+ (Assignment Discipline × 0.25)
+ (Student Improvement Index × 0.30)
```

> **Note:** Weights are configurable per school or TSC policy.

**Evidence Log Structure (per teacher, per term):**

```json
{
  "teacherId": "T-001",
  "term": "2025-T1",
  "evidence": [
    {
      "date": "2025-03-10",
      "type": "MISSED_LESSON",
      "detail": "Form 3A — Mathematics — no lesson logged",
      "validatedBy": "HOD-001"
    },
    {
      "date": "2025-03-11",
      "type": "DELAYED_MARKING",
      "detail": "Assignment given 2025-03-05, marked 2025-03-14 (9-day delay)",
      "SLA_days": 3,
      "actual_days": 9
    }
  ]
}
```

---

### 6.3 Module C — Student Performance

**Purpose:** Provide outcome data to contextualize teacher impact.

**Daily Inputs:**

- Class attendance count (or %)
- Test/quiz conducted (Yes/No)

**Weekly Inputs:**

- Class average score (per subject)
- Assignment submission rate (%)

**Key Outputs:**

- Performance trend per class per subject
- Teacher impact metric (student improvement, baseline-adjusted)
- Engagement drop detection (attendance + assignment trends declining together)

**Fairness Adjustment:**

Raw scores are never compared directly. The system calculates:

```
Adjusted Score = Actual Score − Baseline Class Average
```

This surfaces _improvement_, not raw academic level. A teacher taking a weak class from 40% to 55% scores higher than one holding a strong class at 85%.

---

### 6.4 Module D — School Operations (Support)

**Purpose:** Give principals a 10-second overview of school functional health.

**Sub-domains tracked (status only, not deep systems):**

#### D1. Food/Boarding

| Daily Input                                  | Source        |
| -------------------------------------------- | ------------- |
| Meals served (Y/N per meal)                  | Kitchen staff |
| Current food stock estimate (days remaining) | Stores admin  |

**Output:** Alert if stock < 3 days.

#### D2. Laboratory

| Weekly Input                      | Source         |
| --------------------------------- | -------------- |
| Key chemicals restocked?          | Lab technician |
| Practicals conducted vs scheduled | Lab technician |

**Output:** Low stock alert, practical completion rate.

#### D3. Transport

| Daily Input                           | Source                      |
| ------------------------------------- | --------------------------- |
| Morning route completed (Y/N)         | Driver or transport officer |
| Afternoon route completed (Y/N)       | Same                        |
| Incident occurred (Y/N + description) | Driver                      |

**Output:** Route reliability rate, incident flag.

#### D4. Security

| Daily Input                     | Source             |
| ------------------------------- | ------------------ |
| Shift completed (Y/N per guard) | Security in-charge |
| Incidents logged                | Security in-charge |

**Output:** Coverage rate, incident count.

#### D5. Finance (light-touch)

| Weekly Input                   | Source          |
| ------------------------------ | --------------- |
| Reconciliation completed (Y/N) | Finance officer |
| Pending critical payments      | Finance officer |

**Output:** Overdue reconciliation alert.

**Operations Status Model:**

Each sub-domain produces a single status signal:

```
GREEN  → Operating normally
YELLOW → Needs attention
RED    → Immediate action required
```

---

## 7. Data Model

### 7.1 Core Entities

```
Teacher
├── id (UUID)
├── name
├── staffNumber
├── departmentId (FK)
├── subjects []
└── isActive

Student
├── id (UUID)
├── name
├── admissionNumber
├── classId (FK)
└── isActive

Class
├── id (UUID)
├── name (e.g., "Form 3A")
├── departmentId (FK)
├── year
└── streamType

Department
├── id (UUID)
├── name (e.g., "Sciences")
├── hodId (FK → Teacher)
└── schoolId (FK)

Subject
├── id (UUID)
├── name
├── departmentId (FK)
└── difficultyWeight (decimal, for fairness adjustment)

Lesson (core evidence unit)
├── id (UUID)
├── teacherId (FK)
├── classId (FK)
├── subjectId (FK)
├── scheduledAt (timestamp)
├── conductedAt (timestamp or NULL)
├── status (CONDUCTED | MISSED | CANCELLED)
├── topicCovered (text)
├── startDelayMinutes (int)
├── loggedAt (timestamp)
└── validatedByHodAt (timestamp or NULL)

Assignment
├── id (UUID)
├── lessonId (FK)
├── teacherId (FK)
├── classId (FK)
├── givenAt (date)
├── dueDateForStudents (date)
├── markedAt (date or NULL)
└── submissionRate (decimal)

Assessment (test/exam result)
├── id (UUID)
├── classId (FK)
├── subjectId (FK)
├── teacherId (FK)
├── conductedAt (date)
├── classAverage (decimal)
├── highScore (decimal)
├── lowScore (decimal)
└── enteredAt (timestamp)

TeacherAttendance
├── id (UUID)
├── teacherId (FK)
├── date (date)
├── status (PRESENT | ABSENT | LATE | EXCUSED)
├── arrivalTime (time or NULL)
├── reason (text, if absent)
└── recordedBy (userId)

StaffAttendance (non-teaching staff)
├── id (UUID)
├── staffId (FK)
├── role (SECURITY | DRIVER | COOK | FINANCE | ...)
├── date (date)
├── shiftStatus (COMPLETED | MISSED | PARTIAL)
└── notes

OperationsLog
├── id (UUID)
├── domain (FOOD | LAB | TRANSPORT | SECURITY | FINANCE)
├── date (date)
├── status (GREEN | YELLOW | RED)
├── metric (key-value store of domain metrics)
├── loggedBy (userId)
└── notes

AuditLog (immutable)
├── id (UUID)
├── entityType
├── entityId
├── action (CREATE | UPDATE | VALIDATE | FLAG)
├── actorId
├── timestamp
├── previousValue (JSON)
└── newValue (JSON)
```

### 7.2 Key Relationships

```
Teacher ──────── teaches ──────── Subject
Teacher ──────── logs ───────────  Lesson
Lesson ────────  linked to ──────  Class + Subject
Lesson ────────  has ─────────────  Assignment
Assignment ─────  produces ───────  submissionRate
Assessment ─────  linked to ──────  Class + Subject + Teacher
Student ──────── belongs to ──────  Class
Class ─────────  belongs to ──────  Department
Department ─────  has ────────────  HOD (Teacher)
```

---

## 8. API Design Strategy

### 8.1 Principles

- RESTful, resource-oriented endpoints
- JWT-based auth with role claims
- All write operations return the created/updated resource
- All errors return structured JSON: `{ "code": "LESSON_NOT_IN_TIMETABLE", "message": "..." }`
- Pagination on all list endpoints

### 8.2 Core Endpoint Groups

```
POST   /api/v1/lessons                    → Log a lesson
GET    /api/v1/lessons?teacherId=&date=   → Fetch lesson logs
PATCH  /api/v1/lessons/{id}/validate      → HOD validates a log

POST   /api/v1/assignments                → Log assignment given
PATCH  /api/v1/assignments/{id}/marked    → Mark assignment as returned

POST   /api/v1/assessments               → Enter test/quiz results

POST   /api/v1/attendance/teacher        → Log teacher attendance
POST   /api/v1/attendance/staff          → Log non-teaching staff attendance

POST   /api/v1/operations/{domain}       → Log operations status

GET    /api/v1/dashboard/teacher/{id}    → Teacher personal dashboard data
GET    /api/v1/dashboard/hod/{deptId}    → Department dashboard
GET    /api/v1/dashboard/deputy          → HR/staff dashboard
GET    /api/v1/dashboard/principal       → Executive school snapshot

GET    /api/v1/reports/teacher/{id}/appraisal  → Full term evidence report
GET    /api/v1/reports/school/term             → School-wide term summary
```

### 8.3 Timetable Preload

The timetable is the anchor of the system. It must be loaded before any lesson logging.

```
POST  /api/v1/timetable/import    → Bulk import from CSV/JSON
GET   /api/v1/timetable           → Current active timetable
```

Every lesson log is **validated against the timetable**. A lesson logged for a teacher/class/time not in the timetable is flagged, not silently accepted.

---

## 9. Scoring & Analytics Engine

### 9.1 Teacher Productivity Score

The scoring engine runs asynchronously — triggered by new lesson logs, assessment entries, or weekly batch jobs.

**Input pipeline:**

```
Raw Events (lessons, attendance, assessments)
         ↓
[Rolling Window Aggregator]   ← 4-week rolling window per teacher
         ↓
[Fairness Adjuster]           ← applies class baseline, subject weight
         ↓
[Dimension Scorer]            ← scores 4 dimensions independently
         ↓
[Composite Calculator]        ← weighted average
         ↓
[Score Store → Redis + PostgreSQL]
```

**Dimension scores (0–100 each):**

```
1. Attendance Score
   = (Days Present / Working Days) × 100

2. Lesson Delivery Score
   = (Lessons Conducted / Lessons Scheduled) × 100

3. Assessment Discipline Score
   = (Assignments Marked Within SLA / Total Assignments Given) × 100
   − penalty for each day beyond SLA per assignment

4. Student Improvement Score
   = mean(class_avg_this_period − class_avg_baseline)
   normalized to 0–100 scale
   adjusted by: class difficulty weight + student baseline
```

**Composite Score:**

```
final_score = (
  attendance_score         × w1
+ lesson_delivery_score    × w2
+ assessment_discipline    × w3
+ student_improvement      × w4
)

Default weights: w1=0.20, w2=0.25, w3=0.25, w4=0.30
(Configurable per school policy)
```

### 9.2 Consistency Index

Measures reliability over time (lower variance = more consistent):

```
consistency_index = 1 − (std_dev(weekly_scores) / mean(weekly_scores))
```

A teacher who consistently scores 72% is ranked as more reliable than one who alternates 90% and 45%.

### 9.3 Flags & Alerts

The scoring engine automatically raises flags:

| Flag                  | Trigger                                                  |
| --------------------- | -------------------------------------------------------- |
| `CHRONIC_ABSENCE`     | > 3 absences in rolling 2 weeks                          |
| `MISSED_LESSONS_HIGH` | Lesson delivery rate < 70% in a week                     |
| `ASSIGNMENT_DELAY`    | Assignment unmarked > 7 days (configurable)              |
| `STUDENT_DECLINE`     | Class average falls > 10% over 2 consecutive assessments |
| `NO_DATA_LOGGED`      | Teacher has not logged in 2+ consecutive teaching days   |
| `TIMETABLE_MISMATCH`  | Lesson logged does not match scheduled slot              |

---

## 10. Real-Time Processing Architecture

### 10.1 Why Redis + PostgreSQL Together

| Concern            | Solution                                  |
| ------------------ | ----------------------------------------- |
| Source of truth    | PostgreSQL — every write lands here first |
| Dashboard reads    | Redis — pre-aggregated, fast reads        |
| Audit trail        | PostgreSQL — immutable AuditLog table     |
| Real-time counters | Redis — atomic increments per day/week    |

### 10.2 Async Update Flow

```
1. Teacher logs lesson → API writes to PostgreSQL
2. API publishes event to internal queue (Redis Streams or pg_notify)
3. Aggregation worker picks up event
4. Worker updates Redis keys:
   - teacher:{id}:daily_summary
   - dept:{id}:weekly_rollup
   - school:today_snapshot
5. Dashboard reads from Redis → response < 100ms
```

### 10.3 Redis Key Structure

```
teacher:{id}:score:current          → current composite score
teacher:{id}:summary:{date}         → daily summary object
dept:{id}:summary:week:{yyyy-Www}   → weekly department rollup
school:snapshot:today               → principal's daily snapshot
school:alerts:active                → list of active system alerts
ops:{domain}:status:today           → operations status per domain
```

### 10.4 Cache Invalidation

- Redis keys are **TTL-bounded** (daily summaries: 48h, weekly: 8 days)
- On each PostgreSQL write that affects a key, the aggregation worker **replaces** the key immediately
- Cold reads fall back to PostgreSQL and repopulate the cache

---

## 11. Role-Based Dashboard Specifications

### 11.1 Teacher Dashboard

**Purpose:** Personal accountability + self-monitoring

**Data shown:**

- This week: lessons taught / scheduled
- This week: assignments given + marked
- My productivity score (current)
- My trend chart (last 8 weeks)
- Pending: assignments not yet marked

**Interactions:**

- Log lesson (primary CTA)
- Enter test scores
- Mark assignment as returned

---

### 11.2 HOD Dashboard

**Purpose:** Departmental oversight + validation

**Data shown:**

- All teachers in department: attendance status today
- Pending lesson logs awaiting validation
- Syllabus coverage by subject (progress bar)
- Subject performance trend (class averages)
- Flags: who needs attention

**Interactions:**

- Validate / reject lesson logs
- View individual teacher drill-down
- Export department summary

---

### 11.3 Deputy Principal Dashboard (HR)

**Purpose:** School-wide HR compliance and appraisal evidence

**Data shown:**

- Staff attendance today (teaching + non-teaching)
- Lesson delivery rate: school-wide this week
- Teacher performance rankings (sorted by composite score)
- Active HR flags
- Term-to-date evidence summary per teacher

**Interactions:**

- View full appraisal evidence log per teacher
- Export appraisal report (PDF / CSV)
- Raise or dismiss flags

---

### 11.4 Principal Dashboard (Executive)

**Purpose:** 10-second school health check + exception management

**Layout:**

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
│  Food Stock  ●  GREEN   11 days remaining            │
│  Lab         ●  YELLOW  2 chemicals low              │
│  Transport   ●  GREEN   Both routes completed        │
│  Security    ●  GREEN   No incidents                 │
│  Finance     ●  RED     Reconciliation 3 days late   │
├──────────────────────────────────────────────────────┤
│  ACTIVE ALERTS (3)                                   │
│  ⚠ Mr. Kamau — 3rd absence this week                │
│  ⚠ Form 4B Math — scores declined 2 weeks running   │
│  ⚠ Finance reconciliation overdue                    │
└──────────────────────────────────────────────────────┘
```

**Interactions:**

- Tap any section for drill-down
- Dismiss / acknowledge alerts
- View weekly trend

---

## 12. Data Integrity & Validation Framework

### 12.1 Multi-Layer Validation

```
Layer 1 — Client-side (app)
  → Basic field validation (required, type, range)
  → Prevents obviously invalid submissions

Layer 2 — API Gateway
  → Auth token validation
  → Rate limiting (prevent bulk fake submissions)

Layer 3 — Business Logic Validation
  → Lesson must exist in timetable
  → Teacher must be assigned to that class/subject
  → Attendance cannot be logged for a future date
  → Assessment score must be between 0–100

Layer 4 — HOD Validation Workflow
  → Weekly batch: HOD reviews and approves lesson logs
  → HOD can flag inconsistencies (e.g., lesson logged but teacher marked absent)
  → Approved logs become immutable

Layer 5 — Cross-Check Consistency Engine
  → Lesson logged but teacher marked absent → flag automatically
  → Syllabus coverage growing without lessons logged → flag
  → All flags logged in AuditLog
```

### 12.2 Audit Trail

Every write that touches a performance-relevant entity creates an immutable AuditLog row:

```sql
INSERT INTO audit_log (entity_type, entity_id, action, actor_id, timestamp, new_value)
VALUES ('lesson', lesson_id, 'CREATE', teacher_id, NOW(), lesson_json);
```

Audit logs are:

- **Never deleted**
- **Never updated** — corrections create a new log entry with reference to the corrected record
- Accessible to Deputy Principal and above

### 12.3 Anti-Gaming Controls

| Risk                                    | Control                                                                       |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| Teacher bulk-logs past lessons          | Max 1 log per timetable slot; past dates limited to 48h window (configurable) |
| HOD approves own teacher without review | Approval must include timestamp; random audit samples flagged for principal   |
| Fake test scores                        | Scores must be within plausible range; extreme jumps trigger flags            |
| Collusion (HOD + teacher)               | Deputy Principal can override or audit any validation                         |

---

## 13. Offline-First Strategy

### 13.1 Why This Is Critical

Most Kenyan schools have intermittent connectivity. If the app requires online access to log, adoption fails.

### 13.2 Architecture

```
Teacher App (PWA or React Native)
├── Local SQLite / IndexedDB store
│   └── Stores lesson logs, assignment entries offline
├── Background sync worker
│   └── Detects connectivity → sends queued entries
├── Conflict resolver
│   └── Server-side timestamp wins for same-slot conflicts
└── Sync status indicator
    └── Teacher sees: "3 entries pending sync"
```

### 13.3 Sync Rules

- Offline entries are **timestamped at creation** (device time), not at sync
- Server validates device timestamp against timetable slot (± 2 hours tolerance)
- Entries older than 48 hours are held pending and require HOD manual approval before acceptance

---

## 14. Security Architecture

### 14.1 Authentication

- JWT tokens with short expiry (1 hour), refresh tokens (7 days)
- Tokens include: `userId`, `role`, `schoolId`, `departmentId`
- All tokens scoped to a single school — no cross-school access

### 14.2 Authorization

Role-based access control (RBAC) enforced at API layer:

```
TEACHER      → read/write own records only
HOD          → read dept records, write validations for own dept
DEPUTY       → read all staff records, write HR flags
PRINCIPAL    → read-only across all modules
ADMIN        → write operations logs (their domain only)
SYSTEM_ADMIN → configuration, user management
```

### 14.3 Data Protection

- All data in transit: TLS 1.3
- Passwords: bcrypt (min cost factor 12)
- PII (student names, staff details): encrypted at rest in PostgreSQL
- Performance scores and evidence: accessible only by authorized roles
- Teacher can see their own score; cannot see peers' scores directly

### 14.4 Audit Security

- AuditLog table: write-only for application; readable by Deputy+ roles
- Database-level row security enforced for sensitive tables

---

## 15. Technology Stack

### 15.1 Recommended Stack

| Layer               | Technology                                                | Rationale                                                                                  |
| ------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Backend API         | **Go** (preferred) or **Java/Spring WebFlux**             | Go: fast, low memory, easy deployment; Java: aligns with existing Safaricom stack patterns |
| Frontend Dashboards | **Next.js (React)**                                       | SSR for initial load speed; familiar ecosystem                                             |
| Mobile Teacher App  | **React Native** or **Progressive Web App (PWA)**         | PWA preferred for lower barrier to adoption; React Native if native features needed        |
| Primary Database    | **PostgreSQL**                                            | Relational integrity; audit log support; JSON columns for flexible metric storage          |
| Cache / Real-time   | **Redis**                                                 | Fast dashboard reads; atomic counters; lightweight pub/sub for event propagation           |
| Authentication      | **JWT + refresh tokens**                                  | Stateless; works offline-tolerant                                                          |
| Background Jobs     | **Go routines** (if Go) or **Spring Scheduler** (if Java) | Aggregation, scoring, alert generation                                                     |
| File exports        | **PDF generation** (wkhtmltopdf or similar)               | Appraisal reports                                                                          |

### 15.2 Database Principles

- PostgreSQL handles all relational data and the audit log
- Redis is a **read layer only** — it caches aggregated views
- No business logic lives in the database (no stored procedures for scoring)
- Migrations managed via **Flyway** (Java) or **golang-migrate** (Go)

---

## 16. Deployment Architecture

### 16.1 Recommended for Kenya School Context

```
[Teacher / Admin Device]
     (Browser / PWA)
           ↓ HTTPS
    [CDN / Cloudflare]      ← static assets, DDoS protection
           ↓
   [Next.js App Server]     ← server-side rendering
           ↓ REST
    [Backend API Server]    ← Go or Java service
     ┌─────┴──────┐
     ▼            ▼
[PostgreSQL]   [Redis]
```

**Cloud recommendation:** Single VPS or small managed cloud (AWS / GCP / DigitalOcean) per school or per school cluster.  
**Alternative for national scale:** Multi-tenant SaaS with school isolation via `schoolId` partitioning.

### 16.2 Scalability Path

| Phase                            | Architecture                                                                     |
| -------------------------------- | -------------------------------------------------------------------------------- |
| Phase 1 (pilot, 1–3 schools)     | Single server, PostgreSQL + Redis co-located                                     |
| Phase 2 (10–50 schools)          | Separate DB server, connection pooling (PgBouncer)                               |
| Phase 3 (100+ schools, national) | Multi-tenant with school-partitioned schemas, managed Postgres (RDS / Cloud SQL) |

---

## 17. Implementation Roadmap

### Phase 1 — Foundation (Weeks 1–6)

**Goal:** Core teacher evidence loop working end-to-end.

- [ ] Database schema + migrations
- [ ] Auth service (login, role tokens)
- [ ] Timetable import + management
- [ ] Lesson logging API + validation
- [ ] Teacher attendance API
- [ ] Basic teacher dashboard (Next.js)
- [ ] HOD lesson validation workflow
- [ ] Basic productivity score computation

**Success criterion:** A teacher can log lessons for a full week; HOD can validate; Deputy can see a summary.

---

### Phase 2 — HR & Performance Engine (Weeks 7–12)

**Goal:** Appraisal-grade evidence system complete.

- [ ] Assignment tracking + SLA scoring
- [ ] Assessment/test score entry + trends
- [ ] Full scoring engine (all 4 dimensions)
- [ ] Evidence log generation (audit trail)
- [ ] Deputy Principal HR dashboard
- [ ] Flags + alert engine
- [ ] Appraisal report export (PDF)

**Success criterion:** Deputy Principal can generate a term-end evidence report for any teacher.

---

### Phase 3 — Operations Layer (Weeks 13–18)

**Goal:** Principal's executive dashboard complete.

- [ ] Student attendance tracking
- [ ] Operations logging (food, lab, transport, security, finance)
- [ ] Operations status engine (GREEN/YELLOW/RED)
- [ ] Principal executive dashboard
- [ ] Alert consolidation view

**Success criterion:** Principal opens dashboard each morning and sees school health in under 10 seconds.

---

### Phase 4 — Mobile & Offline (Weeks 19–24)

**Goal:** Field-ready for Kenya school context.

- [ ] PWA teacher app (offline-capable)
- [ ] Background sync engine
- [ ] Low-bandwidth optimizations
- [ ] Multi-school admin console
- [ ] Load testing + performance tuning

**Success criterion:** Teacher can log lessons with zero connectivity and sync later; system handles 50 concurrent users without degradation.

---

## 18. Key Risks & Mitigations

| Risk                                         | Likelihood | Impact | Mitigation                                                                                      |
| -------------------------------------------- | ---------- | ------ | ----------------------------------------------------------------------------------------------- |
| Teacher resistance (feels like surveillance) | High       | High   | Position as "your evidence, your protection"; teacher sees own data first; HR views gated       |
| Data manipulation / fake logging             | Medium     | High   | HOD validation, 48h entry window, cross-check consistency engine, random audits                 |
| Low adoption due to input complexity         | High       | High   | Max 30-second daily entry rule; UX-first design; onboarding walkthrough                         |
| Scoring bias (unfair to certain teachers)    | Medium     | High   | Baseline adjustment mandatory; subject weight factors; context flags for edge cases             |
| Connectivity failure in schools              | High       | Medium | Offline-first PWA; sync queue with conflict resolution                                          |
| HOD validation bottleneck                    | Medium     | Medium | Weekly batch (not daily); principal can override if HOD is non-responsive                       |
| Scope creep (becoming an ERP)                | High       | High   | Non-goals enforced in architecture reviews; operations modules are status-only, no sub-features |

---

## Appendix A — Daily Data Entry Flow (Teacher)

```
Open App
    ↓
Auto-populated: Today's lessons from timetable
    ↓
For each lesson slot:
    [1] Lesson conducted? ● Yes  ○ No
    [2] Topic covered: [______________]
    [3] Assignment given? ● Yes  ○ No
    ↓
Submit (< 30 seconds per lesson)
```

For each absent lesson, teacher selects reason from a predefined list (reduces free-text manipulation).

---

## Appendix B — Weekly HOD Validation Flow

```
HOD opens dashboard
    ↓
Pending validations listed (all teacher logs this week)
    ↓
HOD reviews each:
    [Approve] → log becomes validated (audit-stamped)
    [Flag]    → log sent back with comment
    ↓
Department summary auto-updates
    ↓
Deputy Principal receives validated department rollup
```

---

## Appendix C — Scoring Formula Configuration

All scoring weights are stored in a configuration table, not hardcoded:

```sql
CREATE TABLE scoring_config (
    id              UUID PRIMARY KEY,
    school_id       UUID REFERENCES schools(id),
    weight_attendance       DECIMAL NOT NULL DEFAULT 0.20,
    weight_delivery         DECIMAL NOT NULL DEFAULT 0.25,
    weight_assessment       DECIMAL NOT NULL DEFAULT 0.25,
    weight_improvement      DECIMAL NOT NULL DEFAULT 0.30,
    assignment_sla_days     INT NOT NULL DEFAULT 3,
    valid_from              DATE NOT NULL,
    valid_to                DATE
);
```

This allows TSC to define national defaults, with schools overriding within permitted ranges.

---

_End of Solution Architecture Document_
i want to discuss an overlook scenario about teachers and studenetds,
techer can teach 2 or more subjects in most high schoo in kenya in form 1and 2 you attend all class or in a school or just many upto 12 sujects, then you choose down to 7 or 8 subject, a school could have several streams per class, a teacher can teeach an elective and cmpulsory, in the elective not all student are inthe class, a teacher could have other responsiility through the term, can be TOD teacher on duty, class teacher, teach subjects, head departments(science, math, english, kiswalhili, STEM, ARTS, sports cordnator ect,
what thi means is the at the point of data entry, when adding teacher to scholl we need t know what subject they teacher, and whta classes, ,student will also need to be know which class and subejct currrently pursuing, when creating a master timetable for everyone, the timetable will be fairs as perexpetced out put
with all teachers information in the system the person responsible will, set the rules of subjects in the whole school, double lesson wheter consectutive or aprt within the same day, breaks, etc, thena fter randmozation thats fair as per rules they can drag fields to where they can like teaching stem in the morning, after all is done every teacher will have access to a time table showing them what classes they are need and time, the same for a class, any conflict of interes or double book other, ing the same teacher in different class which are unrelated with each
You’re now describing a **core scheduling + academic structure problem**, and you’re right—if this part is wrong, everything downstream (tracking, analytics, HR) breaks.

Let’s structure this clearly so your team understands **how reality maps into the system**.

---

# 1. What you’re actually designing here

This is a:

> **School Academic Structure + Timetable Engine**

It defines:

- Who teaches what
- Who learns what
- When and where it happens

Everything else (productivity, analytics) depends on this being correct.

---

# 2. Real-world complexity (translated into system rules)

From your scenario, we extract **non-negotiable realities**:

---

## A. Teachers are multi-dimensional

A teacher can:

- Teach multiple subjects
- Teach multiple classes/streams
- Handle both:
  - Compulsory subjects
  - Electives

- Hold roles:
  - Class teacher
  - Head of Department (HOD)
  - Teacher on Duty (TOD)
  - Coordinator (sports, STEM, etc.)

👉 System implication:
You need **separation between “person” and “roles”**

---

## B. Students are not uniform

- Form 1–2: Mostly uniform subjects
- Form 3–4: Subject selection (7–8 subjects)
- Electives → not all students attend same class

👉 System implication:
You cannot assume:

> “One class = one subject group”

---

## C. Classes have streams

Example:

- Form 1 → East, West, North

👉 Each stream has:

- Same structure
- Different students
- Possibly different teachers

---

## D. Timetable must obey constraints

- No teacher double-booked
- No class double-booked
- Subject rules (double lessons, spacing)
- Preferences (e.g., STEM in morning)

👉 This is a **constraint satisfaction problem**

---

# 3. Core entities you MUST model (this is critical)

---

## 1. Teacher

Fields:

- Name
- Subjects they can teach
- Roles (HOD, TOD, etc.)

---

## 2. Subject

- Name (Math, English, Physics…)
- Type:
  - Compulsory
  - Elective

---

## 3. Class (Stream)

- Form (1–4)
- Stream (East, West…)

---

## 4. Student

- Assigned class (stream)
- Selected subjects (for electives)

---

## 5. Teaching Assignment (VERY IMPORTANT ENTITY)

This is where most systems fail.

Instead of:

> Teacher → Subject

You must have:

> **Teacher → Subject → Class**

Example:

- Mr. John → Math → Form 2 East
- Ms. Jane → Biology → Form 3 (selected students only)

---

## 6. Subject Group (for electives)

Because electives are not whole classes:

Example:

- Biology Group A (subset of Form 3 students)

👉 This allows:

- Different students in same stream to split

---

# 4. Data entry flow (how system should work)

---

## Step 1 — Setup school structure

- Create classes (Form + Streams)
- Add subjects (compulsory + elective)

---

## Step 2 — Add teachers

- Assign subjects they can teach
- Assign roles (optional)

---

## Step 3 — Assign teaching responsibilities

Create **Teaching Assignments**:

- Teacher
- Subject
- Class or Subject Group

---

## Step 4 — Student subject selection

- Assign students to:
  - Class (stream)
  - Subjects (especially electives)

---

## Step 5 — Define timetable rules

Examples:

- Lessons per subject per week
- Double lessons allowed?
- Break times
- Max lessons per day

---

## Step 6 — Generate timetable

System:

- Uses constraints
- Generates initial timetable (randomized but valid)

---

## Step 7 — Manual adjustment

Admin can:

- Drag and drop lessons
- Fine-tune preferences

---

## Step 8 — Validation (VERY IMPORTANT)

System must detect:

- Teacher double-booked ❌
- Class double-booked ❌
- Student clash (electives) ❌

---

# 5. Key constraints you MUST enforce

---

## Hard constraints (cannot break)

- A teacher cannot be in two places at once
- A class cannot have two lessons at once
- A student cannot attend two subjects at same time

---

## Soft constraints (preferences)

- STEM in morning
- Avoid too many consecutive lessons
- Spread subjects across week

---

# 6. Outputs of this system

---

## For Teachers

- Personal timetable
- Classes assigned

---

## For Classes

- Full weekly timetable

---

## For Admin

- Master timetable
- Conflict report

---

# 7. Why this matters for your main system

This timetable becomes:

> **The source of truth for expected activity**

---

### Example:

Timetable says:

- Monday 10am → Math → Form 2 East → Mr. John

Then your tracking system checks:

- Did Mr. John teach?
- Was lesson logged?
- Was class present?

👉 Without timetable → you cannot measure productivity

---

# 8. Critical design decision (don’t miss this)

Do NOT store timetable as just:

- “Teacher → time → subject”

Instead store:

> **Scheduled Lesson**

Fields:

- Teacher
- Class / Group
- Subject
- Time slot

---

# 9. Conflict detection logic (must exist)

System should automatically flag:

- Teacher assigned to 2 lessons at same time
- Class assigned to multiple subjects
- Student elective clashes

---

# 10. Final architecture connection

Your flow becomes:

### Setup phase

- Teachers
- Subjects
- Classes
- Students

↓

### Scheduling phase

- Timetable engine

↓

### Execution phase

- Daily logs (actual vs scheduled)

↓

### Analytics phase

- Productivity + performance

---

# Final insight

What you just described is not a small feature.

It is:

> **The foundation layer that defines “what should happen”**

And your main system measures:

> **“what actually happened vs what was supposed to happen”**

---

there are so many edge case we did not consider like
pasted contetn 
also a day where the teacher swaps with another teacher a class becuse of unavoidable crircumstances and plans to compesate but not on normal mon-friday, maybe on saturday remedial, natural courses which cause a teacher to bot in school and trades those classes, what this means is the classes were attended just not by the specified teacher as per the timetabletheer are so many others can happen a teacher might attende all their morning class and have emergency and leave in the afternoon, other event like corcurricular school games notbody attends classes as they are particpating, and others i can thisnk of now

11:31 AM
You're now hitting the hardest design problems in this system — the gap between scheduled reality and lived reality. Let me map every edge case you've raised into concrete system rules, then surface the ones you haven't named yet.

Here's the complete breakdown of every edge case you've raised, plus the ones you haven't named yet, mapped into concrete system design decisions.

That diagram shows every state a single lesson can land in. Now here's the full breakdown of every edge case you raised and the ones that follow from them:

The core insight first
The system must separate "who was responsible" from "who delivered" and "why the lesson was in a non-normal state." These are three different fields. Most systems collapse them into one and then can't reason about fairness.

Edge case 1: Teacher swap
A teacher can't make afternoon classes, asks a colleague to cover. The covering teacher teaches the lesson.

System rule: The Lesson record has two actor fields — scheduledTeacherId and deliveredById. A swap creates a LessonSwap record linking both teachers, the date, the reason, and whether compensation is planned.

HR scoring rule: The scheduled teacher is not penalised for that lesson slot. The covering teacher gets an extra_delivery credit, but it does not inflate their core score — it goes into a separate "additional contribution" field visible to the Deputy Principal.

Edge case 2: Saturday / remedial compensation
Teacher missed Thursday double lesson of Chemistry due to a personal emergency, plans to compensate Saturday.

System rule: Compensation lessons exist as a separate lesson type — COMPENSATORY. They are linked back to the original missed lesson via a compensates_lesson_id foreign key. A compensatory lesson on a non-school day is valid as long as: the HOD approves it, attendance is logged, and a topic is recorded.

HR scoring rule: A missed lesson with a linked compensatory lesson reduces the penalty. Full credit only if: compensation happens within the same week or the following week, and the topic covered matches or continues from the missed lesson topic.

Edge case 3: Teacher partially present (morning only, emergency in afternoon)
Teacher does all morning periods, leaves at lunch due to family emergency.

System rule: Attendance is not a single daily flag. It is a per-slot status. The teacher logs each lesson slot individually. The morning slots are CONDUCTED. Afternoon slots become MISSED with reason EMERGENCY_DEPARTURE. The system calculates a partial attendance score for the day — not a binary present/absent.

HR scoring rule: Half-day emergency departure is scored differently from a full-day unexplained absence. The reason code matters. Reason codes are a controlled vocabulary — teachers cannot free-text their way to lower penalties.

Edge case 4: Co-curricular / school games / inter-school events
The whole school is at games day. Nobody attends class. No teacher delivers a lesson.

System rule: This is a SchoolEvent record created by admin before the day. A school event has:

A date range
Affected classes (could be all, could be just sports teams)
A type: GAMES | DRAMA_FESTIVAL | NATIONAL_EXAM | SCHOOL_TRIP | PUBLIC_HOLIDAY | ACADEMIC_MEETING
All lessons scheduled on a school event day for affected classes are automatically marked EVENT_SUSPENDED. They count neither for nor against any teacher.

Important: The admin must create the school event before the day. If they don't, lessons show as missed and require retroactive correction with HOD sign-off, which creates an audit trail.

Edge case 5: National exam periods
Form 4 KCSE period. Teachers of other forms are teaching, but Form 4 teachers are invigilating.

System rule: During an exam event, teachers assigned to invigilation duty have their lessons marked EXAM_DUTY. This is a separate activity type — the teacher is working, but not in the classroom. Invigilation slots do not count as missed lessons and do not count toward lesson delivery rate. They appear in the "other duties" section of the teacher's record.

Edge case 6: Teacher on Duty (TOD)
One teacher per day is on whole-school duty. This can conflict with their class schedule.

System rule: TOD is a daily duty assignment. When a teacher is designated TOD, lessons they miss while on duty are flagged TOD_DUTY — not as missed. The system validates this: if a teacher claims TOD for a slot, there must be a TOD assignment record for them on that date. You cannot self-assign TOD retroactively.

Edge case 7: Teacher is HOD — has department meetings during lesson time
HOD called a department meeting that runs into a lesson slot.

System rule: Lesson marked HOD_DUTY. HOD must have a corresponding meeting record in the system for that time and date. The Deputy Principal can audit HOD-claimed duty periods.

Edge case 8: Natural / medical / personal emergency absence
Teacher is admitted to hospital. Multiple days missed.

System rule: The school admin logs an AbsenceRecord on behalf of the teacher with:

Start date / end date
Type: MEDICAL | MATERNITY | PATERNITY | COMPASSIONATE | STUDY_LEAVE | UNAUTHORIZED
Evidence reference (e.g., medical certificate number)
All lessons in the absence window are automatically marked EXCUSED_ABSENCE and excluded from the lesson delivery rate calculation. They remain in the record but with a flag that tells the scoring engine to skip them.

Edge case 9: Elective class with partial student group
Not all Form 3 students take Physics. Only 22 of the 40 in Form 3 East are in Physics.

System rule: The timetable entry is against a SubjectGroup, not a Class. A subject group is a named subset of students from one or more streams. When Physics is timetabled, it is timetabled for Physics-Group-A (22 students), not Form 3 East. This is a separate entity from the stream.

Student attendance is tracked against subject group enrolment, not against class enrolment. A student absent from Chemistry (which they take) is different from a student not in that room because they don't take the subject.

Edge case 10: Mid-term timetable change
A teacher leaves in week 6. Their classes are redistributed.

System rule: Teaching assignments have a valid_from and valid_to date. When the original teacher's assignment ends, a new assignment is created for the replacement teacher from that date forward. The timetable is versioned — old records are never deleted. The original teacher's productivity score is calculated only against their active assignment period.

Edge case 11: New student joins mid-term
A student transfers in during week 4.

System rule: Student records have an enrollment_date. Their baseline performance is calculated from their first assessment date, not the start of term. Their absence record starts from enrollment, not term start. Comparing a mid-term joiner to a student who started week 1 requires the system to be date-range aware, not just term-aware.

Edge case 12: Double lessons — consecutive vs split
The timetable has Biology for 2 periods, either back-to-back or separated by break.

System rule: The timetable engine knows about LessonPairs. A double lesson is stored as two separate timetable slots linked by a pair_id. If a teacher logs one slot of the pair but not the other, the system flags it for clarification — it could mean they left mid-lesson, or the second period was legitimately different. The HOD validates the intent.

Edge case 13: Supply / substitute teacher (not a school employee)
A supply teacher covers during a long absence.

System rule: Supply teachers are added to the system as TEMPORARY_STAFF with assignment dates. They can log lessons. Their records are not included in the teacher productivity score calculations for HR purposes — they are tracked for coverage purposes only. The absent permanent teacher's record shows the absence, the supply teacher's coverage is noted, and the absent teacher's delivery rate calculation excludes the covered period.

The data fields this requires on Lesson
Lesson
├── scheduledTeacherId → who was supposed to be there
├── deliveredById → who actually delivered (null if not conducted)
├── status → CONDUCTED | MISSED | SWAPPED | EVENT_SUSPENDED |
│ EXCUSED_ABSENCE | TOD_DUTY | HOD_DUTY | EXAM_DUTY |
│ COMPENSATORY | PARTIALLY_CONDUCTED
├── partialConductedSlots → for half-day scenarios (e.g., "morning only")
├── absentReasonCode → controlled vocabulary, not free text
├── swapId → links to LessonSwap record if applicable
├── compensatesLessonId → links back to original missed lesson
├── schoolEventId → links to SchoolEvent if suspended by event
├── hodValidatedAt → timestamp of HOD sign-off
└── auditTrail → array of status changes with actor + timestamp
The scoring engine rule table
Lesson status Counts against delivery rate? Notes
CONDUCTED No Full credit
MISSED (no reason) Yes Full penalty
MISSED + EMERGENCY_DEPARTURE Partial Scored at 50% penalty
MISSED + COMPENSATORY completed Partial Penalty reduced to 20%
EXCUSED_ABSENCE (medical etc.) No Excluded from denominator
TOD_DUTY (with record) No Excluded from denominator
HOD_DUTY (with meeting record) No Excluded from denominator
EXAM_DUTY No Excluded from denominator
EVENT_SUSPENDED No Excluded entirely
SWAPPED (covered) No Scheduled teacher not penalised
COMPENSATORY Counted as delivery Credits against original missed lesson
The key principle: the denominator shrinks when the reason is legitimate. You don't penalise a teacher for a lessons they had no control over — but you also require the system to have a verified record before excluding a lesson from scoring.

The cases you haven't named yet but will encounter: a teacher going on a school trip as a chaperone (same as school event duty), a religious holiday affecting a subset of students, a teacher teaching a combined class when another teacher is absent, and streaming re-arrangements mid-term where students move between streams. All of them follow the same pattern: a controlled reason code, a linked record, an HOD or admin sign-off, and a clear rule about whether the slot counts against the delivery rate.

whats the baseline in the core system before add so much what constitutes function system

11:50 AM
Good question. Strip everything back.

A functional system at baseline is the smallest set of things that must work before anything else is meaningful. Here it is:

The irreducible core
The system exists to answer one question:

Did this teacher teach what they were supposed to, and is there evidence?

Everything else — scores, dashboards, operations, alerts — is downstream of that question being answerable.

So the baseline is exactly what you need to answer it.

Three things that must exist first

1. Structure (the "what should happen" layer)
   Before you can track anything, the system needs to know what normal looks like.

Schools exist
Schools have classes (Form 1A, Form 2B, etc.)
Classes have subjects assigned to them
Teachers are in the system and assigned to teach specific subjects to specific classes
A timetable exists — mapping teacher + subject + class to a specific day and time slot
Without this, you have nothing to measure against.

2. Daily log (the "what actually happened" layer)
   One action per lesson, by the teacher:

Did you teach this class today? Yes / No
If yes: what topic did you cover?
If no: why not? (controlled list, not free text)
That's it. Nothing else at this stage.

Without this, you have no evidence.

3. Basic validation (the "is this believable" layer)
   The system cross-checks two things automatically:

The lesson logged exists in the timetable (teacher is actually scheduled for that slot)
The teacher is marked present on that day (attendance cross-check)
If either check fails, the entry is flagged — not rejected, but flagged for HOD review.

Without this, the data cannot be trusted.

What a functional baseline looks like in practice
Admin sets up school structure
↓
Admin loads the master timetable
↓
Teacher opens app, sees today's scheduled lessons
↓
Teacher logs each lesson (conducted / not conducted + topic)
↓
System cross-checks against timetable + attendance
↓
HOD reviews flagged entries weekly
↓
Deputy Principal sees: lessons scheduled vs lessons logged, per teacher
That loop — structure → log → validate → review — is a functional system. Everything else is an enhancement.

What you explicitly do NOT need at baseline
Feature Why it can wait
Scoring engine You need several weeks of clean data before scores mean anything
Student performance tracking Useful, but teacher evidence doesn't depend on it
Operations module (food, lab, etc.) Completely separate concern
Assignment tracking Valuable, but not required for a functional core
Dashboards beyond basic lists A simple table view is enough to start
Offline sync Useful but you can build it after the core loop works
PDF appraisal export You need data first
Alerts and flags Emerge naturally once you have 4+ weeks of data
The one metric a baseline system can produce
Lesson delivery rate per teacher:

(Lessons logged as conducted) / (Lessons scheduled) × 100
That single number, backed by timestamped logs and HOD validation, is already more defensible than anything TPAD currently produces. That's your proof of concept. That's what you demo to the client.

What "done" looks like for Phase 1
A deputy principal can open the system and see, for any teacher, for any week:

How many lessons were they scheduled for
How many did they log as conducted
How many were flagged or unaccounted for
The raw logs behind each number (the evidence trail)
When that works reliably for 2–3 weeks of real data, the baseline is done. Then you layer in scoring, assignments, student outcomes, and the rest.

what roles wll the system have, 
Admin full view of the system(can be prinicipal-add switch account functionlity betwen principal view and admin), deputy principal, teachers, 
entityes? lesson classes timetable, students, etc, 
what else i'm forgetting remember baseiline system data first
the admin can register the teacher, depty, give them permissions, record a techer subject they teach classesthey teach or just permisson then they enter the classes they teache Or not but i think )(, roles for teacher Class teacher, exam/timetable role-responsible, normal teacher,
class teacher can enter student from their class with subejct they take(help in thinks like lesson group of likeelectives) admin will register the school structure (classes each stream assign a teacher to be class teacher, and subjects in the school, for others this will be drop down info they use, ) from this each teach will have a view where they can see each student they are responsble to teach based on classes and subjects, the view will be for academics of the student exams, test, assignment attendace t classes etc)
Good. Let me map this out cleanly — roles, entities, and who does what at baseline.The key insight before drawing anything: a User account in this system is separate from the role they play inside a school. One person can have multiple roles, and one account (the principal) needs to switch between two views without logging out. Here are the roles and entities.
Roles — the full picture
Every user account has a User record plus one or more UserRole rows. Roles stack — a teacher can simultaneously hold TEACHER, HOD, and CLASS_TEACHER. The system checks all their roles when deciding what they can see.
The five roles at baseline:
ADMIN — sets up the school. Creates user accounts, defines classes, loads subjects, imports the timetable. This is also the principal's system-configuration mode. One account, one toggle between admin tasks and principal view.
PRINCIPAL — read-only executive view of the whole school. No data entry. Sees aggregated snapshots. This is the second view on the same account as admin.
DEPUTY_PRINCIPAL — HR view. Sees all teaching staff, their lesson logs, attendance, and eventually their appraisal evidence. Cannot edit structure or create accounts.
HOD — a teacher who also has department oversight. Sees all teachers and lessons within their department. Can validate lesson logs. Has a department dashboard on top of their normal teacher view.
CLASS_TEACHER — a teacher assigned to one specific stream. Gets the extra ability to enrol students from their class into subjects (especially electives). Can see the full academic picture of every student in their stream.
TEACHER — the base role everyone teaching gets. Can log lessons, enter scores, view their own timetable and the students they teach. Cannot see other teachers' data.

Entities — what they are and why each exists
School — the root of everything. All other records belong to a school. Enables multi-school deployment later without rebuilding anything.
User — one record per person, one login. Roles are separate rows, not columns, so a teacher becoming an HOD mid-year doesn't require changing their account — you just add a UserRole row.
UserRole — links a user to a role. Has a validFrom / validTo so roles can change over time without losing history. The system uses only active roles.
AcademicClass — the year level. Form 1, Form 2, Form 3, Form 4. One per year per form in a school.
Stream — the section within a class. Form 3 East, Form 3 West. This is where students actually live. Each stream has exactly one classTeacherId. This is the entity that drives the timetable — you schedule a stream, not a class.
Subject — what is taught. Has a type field: COMPULSORY or ELECTIVE. This distinction matters everywhere downstream.
SubjectGroup — the critical entity most systems miss. When Biology is an elective, not all Form 3 East students take it. A SubjectGroup is the named subset of students who study a given subject together. A compulsory subject has one group per stream. An elective may draw students from multiple streams into a single group. Timetabling happens against subject groups, not raw subjects.
Student — belongs to one stream. Has an admission number. Their subject enrollments live in StudentEnrollment, not on this record directly.
StudentEnrollment — joins a student to a subject group. This is the record the class teacher creates. It answers "which subjects is this student actually taking?" and drives the teacher's student view.
TeachingAssignment — the binding of teacher + stream + subject. This is what says "Mr. Kamau teaches Chemistry to Form 3 East." Has validFrom / validTo for mid-term changes. Everything in the timetable hangs off this.
TimetableSlot — one scheduled period. Day of week, start time, end time, linked to a teaching assignment. This is the master timetable in row form.
Lesson — what actually happened in a given slot on a given day. This is the daily log. Has both scheduledTeacherId and deliveredById to handle swaps. Has a status and a reasonCode. This is where all the evidence lives.

What you asked about specifically
On the admin registering a teacher and then the teacher filling in their own classes: the right model is the admin creates the User account and assigns the TEACHER role. The admin also creates TeachingAssignment records because they control the school structure. The teacher then sees their timetable auto-populated from those assignments. They don't select their own classes — that would be a data integrity risk.
On the class teacher enrolling students: the class teacher sees every student in their stream. For each student they click "add subjects" and tick the subjects that student takes — compulsory ones auto-tick, electives they select manually. This creates StudentEnrollment rows linking each student to the correct SubjectGroup. This is the action that makes the teacher's student roster meaningful.
On what you're forgetting: the two things not yet in this list that you'll need before long are Term (a record defining start/end dates of each academic term, which everything gets scoped to) and AttendanceRecord (teacher daily attendance, separate from lesson logs). Both are one step beyond baseline but will be needed the moment you try to calculate anything meaningful.
Term and Attendance record

then we will need to understand how to create a randomized timetable that has fair allocations of subjeect, the admin will set rules 

 for compulsory and electives, (compulsory are mostly Math English, and Kiswahili, other can be added to the compulsory list, 

what will happen is when the admin is adding teachers etc, they will add also subject taught in that school(compulsory or elective set), then when they create the teacher role they pick the subject the teacher teaches from the record of the sujects taught in school, then timetable engine

 where they will set each subject the frequency expected per week mon-friday, what qualifys for double lessons per day(back to back or separate slots within day),  some other rules like breaks, lunch, assemblys, games time(evening) basically they define time a day start when it ends lesson time(typically 40mins) breaks differ with schools), when something start and ends, (in ideal worl could be connected to automatic bell but dont dwell on this), and maybe other edge cases i might forget, 

 this creates a draft for te whole school, the person responsible(admin or teacher responsible of timetable) will now have the opportunity to share, what will happen is for class teachere they see their classes' time table and their own timetable for alll classes they will teach, any complain can be addressed, conflicts etc

some rule i was forgetting is in the evening differen thing are schedule, e.g games, devotion, g/c, etc.

the system will need to know on whhic day something is set, 

downloadble of course by admin or class teacher with click of sorting or bulk download sorted by classes(for each class)

edits can be done check for conflicts address the, mid term chnage are allowed, 

i dont know how we can add the calendar to this to ensure thing like games days, other schold event (public holidays, exams, mid-terms breaks)can be blocked for evry with one click(relect to everyone.

this will be normalised, (since we alredy entered the subjects we dont need to keep writing that again just refernce it for teacher/students, etc

 class teacher will have student management, 

 then enroll all students, with fields like name admision number, subject the student takes class(from classetacher refernce,) student can move streams, the class teacher may change, they will move class(end year from 1 to 2), they can change subject(sometimes in kenya you do all subject or at least set by school in maybe form 1 but in form two you can reduce that number by chooseing elcetives and dropping others, ) 

 the record will also have a view for seeing perfomance for each subject, averages etc, can download performance for end of term or specific exma as per sorting availble(top perfomers, name, specific subject etc), 

the teacher wil have a view to see thier timetable to enter infomation about each lesson taught as expected by the system, 

 see student perfomance(refrence subjects taught and class they teach) can only see perfomance data of subjects they teach
this view can have you see specific stundents perfonamce trend, 
Draw how all this connect with each other

dont mind about admin they are created by another system for company administrave
Real-Time, Evidence-Based School Performance & Decision Support System
Comprehensive Solution Architecture
Version: 1.0
Status: Pre-Development Reference
Audience: Engineering Team, Product Owners, Client Stakeholders
Table of Contents
System Identity & Purpose
Design Principles
System Boundaries & Non-Goals
Stakeholder & Role Model
High-Level Architecture
Module Definitions
Data Model
API Design Strategy
Scoring & Analytics Engine
Real-Time Processing Architecture
Role-Based Dashboard Specifications
Data Integrity & Validation Framework
Offline-First Strategy
Security Architecture
Technology Stack
Deployment Architecture
Implementation Roadmap
Key Risks & Mitigations

1. System Identity & Purpose
   1.1 What Is Being Built
   A layered, data-driven institutional performance platform that continuously captures daily school activities and transforms them into:
   Evidence-based teacher appraisal (core purpose) — objective, auditable, and fair enough to support or replace TPAD at Teachers Service Commission level
   Real-time school operations intelligence (support purpose) — giving principals and administrators live visibility across academic, HR, and operational domains
   1.2 One-Line Definition
   A platform that turns daily school activities into real-time, evidence-based insights for evaluating teachers and managing school performance.
   1.3 Separation of Concerns (Critical)
   The system operates in two non-overlapping tracks:

These tracks share data infrastructure but must never mix scoring logic. A food stock alert does not affect a teacher's productivity score. 2. Design Principles
2.1 Evidence-First
Every performance metric must be:
Traceable — linkable to a specific raw data point
Verifiable — independently confirmable by a second party (HOD, admin)
Auditable — timestamped, actor-stamped, and immutable once validated
2.2 Simplicity at the Point of Input
Any daily data entry must complete in under 30 seconds
Mobile-first UI; designed for smartphones on 3G
Offline-capable with background sync
2.3 Fairness by Design
No teacher score is comparable in isolation without context adjustment:
Baseline student ability
Class size
Subject difficulty weighting
Resource availability
2.4 Layered Aggregation
Data always flows bottom-up:
Individual (Teacher/Staff)
→ Department (HOD)
→ School Management (Deputy Principal)
→ Executive (Principal)
2.5 Minimum Viable Tracking
For non-academic departments: track only status indicators (OK / Warning / Critical), not operational detail. The system is a decision layer, not an ERP.
2.6 Low Infrastructure Dependency
Must operate without:
A Learning Management System (LMS)
Biometric hardware (fallback paths exist)
Reliable high-speed internet 3. System Boundaries & Non-Goals
3.1 In Scope

3.2 Explicitly Out of Scope

4. Stakeholder & Role Model
   4.1 Roles & Permissions Overview
   ┌─────────────────────────────────────────────────────────────────┐
   │ PRINCIPAL │
   │ Full school view: academic + HR + operations + alerts │
   ├─────────────────────────────────────────────────────────────────┤
   │ DEPUTY PRINCIPAL (HR) │
   │ Staff-wide HR metrics, appraisal reports, compliance flags │
   ├────────────────────────┬────────────────────────────────────────┤
   │ HOD │ ADMIN STAFF │
   │ Department academic │ Non-academic ops logging │
   │ + teacher view │ (food, security, transport) │
   ├────────────────────────┴────────────────────────────────────────┤
   │ TEACHER │
   │ Own data only: lesson logs, assignments, personal dashboard │
   └─────────────────────────────────────────────────────────────────┘
   4.2 Role Definitions

5. High-Level Architecture
   5.1 Layered Architecture Diagram
   ┌─────────────────────────────────────────────────────────┐
   │ PRESENTATION LAYER │
   │ Next.js — Role-scoped web dashboards │
   │ React Native / PWA — Mobile teacher app │
   └────────────────────────┬────────────────────────────────┘
   │ HTTPS / REST
   ┌────────────────────────▼────────────────────────────────┐
   │ APPLICATION LAYER │
   │ Backend API (Go / Java) │
   │ ┌─────────────┐ ┌──────────────┐ ┌─────────────────┐ │
   │ │ Auth Service│ │Academic Svc │ │ HR/Perf Svc │ │
   │ └─────────────┘ └──────────────┘ └─────────────────┘ │
   │ ┌─────────────┐ ┌──────────────┐ ┌─────────────────┐ │
   │ │Student Svc │ │Operations Svc│ │ Analytics Svc │ │
   │ └─────────────┘ └──────────────┘ └─────────────────┘ │
   └────────────────────────┬────────────────────────────────┘
   │
   ┌────────────────────────▼────────────────────────────────┐
   │ DATA PROCESSING LAYER │
   │ ┌──────────────────┐ ┌──────────────────────────────┐ │
   │ │ Validation Engine│ │ Aggregation Engine │ │
   │ └──────────────────┘ └──────────────────────────────┘ │
   │ ┌──────────────────┐ ┌──────────────────────────────┐ │
   │ │ Scoring Engine │ │ Consistency Checker │ │
   │ └──────────────────┘ └──────────────────────────────┘ │
   └────────────────────────┬────────────────────────────────┘
   │
   ┌───────────────┴──────────────┐
   ▼ ▼
   ┌─────────────────┐ ┌──────────────────┐
   │ PostgreSQL │ │ Redis │
   │ (Source of Truth│ │ (Cache + Real- │
   │ + Audit Logs) │ │ time stats) │
   └─────────────────┘ └──────────────────┘
   5.2 Data Flow (End-to-End)
   [Teacher App / Admin Input]
   ↓
   [Input Validation API] ← rejects bad data with structured errors
   ↓
   [Backend Service]
   ↓
   [Validation Engine] ← cross-checks against timetable, attendance
   ↓
   [PostgreSQL Write] ← immutable append, audit log stamped
   ↓
   [Async Event Trigger] ← via internal queue or DB trigger
   ↓
   [Aggregation Engine] ← updates department + school rollups
   ↓
   [Scoring Engine] ← recomputes affected teacher/dept scores
   ↓
   [Redis Cache Update] ← dashboard reads this, not live DB
   ↓
   [Dashboard (Next.js)] ← role-scoped, reads from Redis
6. Module Definitions
   6.1 Module A — Academic Delivery (Core)
   Purpose: Generate verifiable proof of teaching work done.
   Daily Inputs:

Weekly Inputs:

Outputs:
Lesson completion rate (%)
Syllabus coverage rate (%)
Assignment turnaround time (days)
Student performance trend (week-on-week)
6.2 Module B — Teacher Performance / HR Engine (Core)
Purpose: Generate defensible, auditable performance evidence for appraisal.
Key Metrics Generated:

Composite Productivity Score (weighted):
Productivity Score =
(Attendance Rate × 0.20)

- (Lesson Delivery Rate × 0.25)
- (Assignment Discipline × 0.25)
- (Student Improvement Index × 0.30)
  Note: Weights are configurable per school or TSC policy.
  Evidence Log Structure (per teacher, per term):
  {
  "teacherId": "T-001",
  "term": "2025-T1",
  "evidence": [
  {
  "date": "2025-03-10",
  "type": "MISSED_LESSON",
  "detail": "Form 3A — Mathematics — no lesson logged",
  "validatedBy": "HOD-001"
  },
  {
  "date": "2025-03-11",
  "type": "DELAYED_MARKING",
  "detail": "Assignment given 2025-03-05, marked 2025-03-14 (9-day delay)",
  "SLA_days": 3,
  "actual_days": 9
  }
  ]
  }
  6.3 Module C — Student Performance
  Purpose: Provide outcome data to contextualize teacher impact.
  Daily Inputs:
  Class attendance count (or %)
  Test/quiz conducted (Yes/No)
  Weekly Inputs:
  Class average score (per subject)
  Assignment submission rate (%)
  Key Outputs:
  Performance trend per class per subject
  Teacher impact metric (student improvement, baseline-adjusted)
  Engagement drop detection (attendance + assignment trends declining together)
  Fairness Adjustment:
  Raw scores are never compared directly. The system calculates:
  Adjusted Score = Actual Score − Baseline Class Average
  This surfaces improvement, not raw academic level. A teacher taking a weak class from 40% to 55% scores higher than one holding a strong class at 85%.
  6.4 Module D — School Operations (Support)
  Purpose: Give principals a 10-second overview of school functional health.
  Sub-domains tracked (status only, not deep systems):
  D1. Food/Boarding

Output: Alert if stock < 3 days.
D2. Laboratory

Output: Low stock alert, practical completion rate.
D3. Transport

Output: Route reliability rate, incident flag.
D4. Security

Output: Coverage rate, incident count.
D5. Finance (light-touch)

Output: Overdue reconciliation alert.
Operations Status Model:
Each sub-domain produces a single status signal:
GREEN → Operating normally
YELLOW → Needs attention
RED → Immediate action required 7. Data Model
7.1 Core Entities
Teacher
├── id (UUID)
├── name
├── staffNumber
├── departmentId (FK)
├── subjects []
└── isActive

Student
├── id (UUID)
├── name
├── admissionNumber
├── classId (FK)
└── isActive

Class
├── id (UUID)
├── name (e.g., "Form 3A")
├── departmentId (FK)
├── year
└── streamType

Department
├── id (UUID)
├── name (e.g., "Sciences")
├── hodId (FK → Teacher)
└── schoolId (FK)

Subject
├── id (UUID)
├── name
├── departmentId (FK)
└── difficultyWeight (decimal, for fairness adjustment)

Lesson (core evidence unit)
├── id (UUID)
├── teacherId (FK)
├── classId (FK)
├── subjectId (FK)
├── scheduledAt (timestamp)
├── conductedAt (timestamp or NULL)
├── status (CONDUCTED | MISSED | CANCELLED)
├── topicCovered (text)
├── startDelayMinutes (int)
├── loggedAt (timestamp)
└── validatedByHodAt (timestamp or NULL)

Assignment
├── id (UUID)
├── lessonId (FK)
├── teacherId (FK)
├── classId (FK)
├── givenAt (date)
├── dueDateForStudents (date)
├── markedAt (date or NULL)
└── submissionRate (decimal)

Assessment (test/exam result)
├── id (UUID)
├── classId (FK)
├── subjectId (FK)
├── teacherId (FK)
├── conductedAt (date)
├── classAverage (decimal)
├── highScore (decimal)
├── lowScore (decimal)
└── enteredAt (timestamp)

TeacherAttendance
├── id (UUID)
├── teacherId (FK)
├── date (date)
├── status (PRESENT | ABSENT | LATE | EXCUSED)
├── arrivalTime (time or NULL)
├── reason (text, if absent)
└── recordedBy (userId)

StaffAttendance (non-teaching staff)
├── id (UUID)
├── staffId (FK)
├── role (SECURITY | DRIVER | COOK | FINANCE | ...)
├── date (date)
├── shiftStatus (COMPLETED | MISSED | PARTIAL)
└── notes

OperationsLog
├── id (UUID)
├── domain (FOOD | LAB | TRANSPORT | SECURITY | FINANCE)
├── date (date)
├── status (GREEN | YELLOW | RED)
├── metric (key-value store of domain metrics)
├── loggedBy (userId)
└── notes

AuditLog (immutable)
├── id (UUID)
├── entityType
├── entityId
├── action (CREATE | UPDATE | VALIDATE | FLAG)
├── actorId
├── timestamp
├── previousValue (JSON)
└── newValue (JSON)
7.2 Key Relationships
Teacher ──────── teaches ──────── Subject
Teacher ──────── logs ─────────── Lesson
Lesson ──────── linked to ────── Class + Subject
Lesson ──────── has ───────────── Assignment
Assignment ───── produces ─────── submissionRate
Assessment ───── linked to ────── Class + Subject + Teacher
Student ──────── belongs to ────── Class
Class ───────── belongs to ────── Department
Department ───── has ──────────── HOD (Teacher) 8. API Design Strategy
8.1 Principles
RESTful, resource-oriented endpoints
JWT-based auth with role claims
All write operations return the created/updated resource
All errors return structured JSON: { "code": "LESSON_NOT_IN_TIMETABLE", "message": "..." }
Pagination on all list endpoints
8.2 Core Endpoint Groups
POST /api/v1/lessons → Log a lesson
GET /api/v1/lessons?teacherId=&date= → Fetch lesson logs
PATCH /api/v1/lessons/{id}/validate → HOD validates a log

POST /api/v1/assignments → Log assignment given
PATCH /api/v1/assignments/{id}/marked → Mark assignment as returned

POST /api/v1/assessments → Enter test/quiz results

POST /api/v1/attendance/teacher → Log teacher attendance
POST /api/v1/attendance/staff → Log non-teaching staff attendance

POST /api/v1/operations/{domain} → Log operations status

GET /api/v1/dashboard/teacher/{id} → Teacher personal dashboard data
GET /api/v1/dashboard/hod/{deptId} → Department dashboard
GET /api/v1/dashboard/deputy → HR/staff dashboard
GET /api/v1/dashboard/principal → Executive school snapshot

GET /api/v1/reports/teacher/{id}/appraisal → Full term evidence report
GET /api/v1/reports/school/term → School-wide term summary
8.3 Timetable Preload
The timetable is the anchor of the system. It must be loaded before any lesson logging.
POST /api/v1/timetable/import → Bulk import from CSV/JSON
GET /api/v1/timetable → Current active timetable
Every lesson log is validated against the timetable. A lesson logged for a teacher/class/time not in the timetable is flagged, not silently accepted. 9. Scoring & Analytics Engine
9.1 Teacher Productivity Score
The scoring engine runs asynchronously — triggered by new lesson logs, assessment entries, or weekly batch jobs.
Input pipeline:
Raw Events (lessons, attendance, assessments)
↓
[Rolling Window Aggregator] ← 4-week rolling window per teacher
↓
[Fairness Adjuster] ← applies class baseline, subject weight
↓
[Dimension Scorer] ← scores 4 dimensions independently
↓
[Composite Calculator] ← weighted average
↓
[Score Store → Redis + PostgreSQL]
Dimension scores (0–100 each):

1. Attendance Score
   = (Days Present / Working Days) × 100

2. Lesson Delivery Score
   = (Lessons Conducted / Lessons Scheduled) × 100

3. Assessment Discipline Score
   = (Assignments Marked Within SLA / Total Assignments Given) × 100
   − penalty for each day beyond SLA per assignment

4. Student Improvement Score
   = mean(class_avg_this_period − class_avg_baseline)
   normalized to 0–100 scale
   adjusted by: class difficulty weight + student baseline
   Composite Score:
   final_score = (
   attendance_score × w1

- lesson_delivery_score × w2
- assessment_discipline × w3
- student_improvement × w4
  )

Default weights: w1=0.20, w2=0.25, w3=0.25, w4=0.30
(Configurable per school policy)
9.2 Consistency Index
Measures reliability over time (lower variance = more consistent):
consistency_index = 1 − (std_dev(weekly_scores) / mean(weekly_scores))
A teacher who consistently scores 72% is ranked as more reliable than one who alternates 90% and 45%.
9.3 Flags & Alerts
The scoring engine automatically raises flags:

10. Real-Time Processing Architecture
    10.1 Why Redis + PostgreSQL Together

10.2 Async Update Flow

1. Teacher logs lesson → API writes to PostgreSQL
2. API publishes event to internal queue (Redis Streams or pg_notify)
3. Aggregation worker picks up event
4. Worker updates Redis keys:
   - teacher:{id}:daily_summary
   - dept:{id}:weekly_rollup
   - school:today_snapshot
5. Dashboard reads from Redis → response < 100ms
   10.3 Redis Key Structure
   teacher:{id}:score:current → current composite score
   teacher:{id}:summary:{date} → daily summary object
   dept:{id}:summary:week:{yyyy-Www} → weekly department rollup
   school:snapshot:today → principal's daily snapshot
   school:alerts:active → list of active system alerts
   ops:{domain}:status:today → operations status per domain
   10.4 Cache Invalidation
   Redis keys are TTL-bounded (daily summaries: 48h, weekly: 8 days)
   On each PostgreSQL write that affects a key, the aggregation worker replaces the key immediately
   Cold reads fall back to PostgreSQL and repopulate the cache
6. Role-Based Dashboard Specifications
   11.1 Teacher Dashboard
   Purpose: Personal accountability + self-monitoring
   Data shown:
   This week: lessons taught / scheduled
   This week: assignments given + marked
   My productivity score (current)
   My trend chart (last 8 weeks)
   Pending: assignments not yet marked
   Interactions:
   Log lesson (primary CTA)
   Enter test scores
   Mark assignment as returned
   11.2 HOD Dashboard
   Purpose: Departmental oversight + validation
   Data shown:
   All teachers in department: attendance status today
   Pending lesson logs awaiting validation
   Syllabus coverage by subject (progress bar)
   Subject performance trend (class averages)
   Flags: who needs attention
   Interactions:
   Validate / reject lesson logs
   View individual teacher drill-down
   Export department summary
   11.3 Deputy Principal Dashboard (HR)
   Purpose: School-wide HR compliance and appraisal evidence
   Data shown:
   Staff attendance today (teaching + non-teaching)
   Lesson delivery rate: school-wide this week
   Teacher performance rankings (sorted by composite score)
   Active HR flags
   Term-to-date evidence summary per teacher
   Interactions:
   View full appraisal evidence log per teacher
   Export appraisal report (PDF / CSV)
   Raise or dismiss flags
   11.4 Principal Dashboard (Executive)
   Purpose: 10-second school health check + exception management
   Layout:
   ┌─────────────────────────────────────────────────────┐
   │ TODAY AT [SCHOOL NAME] Wed 14 May 2025 │
   ├──────────────┬──────────────┬────────────────────────┤
   │ STAFF │ STUDENTS │ ACADEMICS │
   │ Present: 42 │ Present: 680 │ Lessons: 48/56 today │
   │ Absent: 3 │ Absent: 47 │ Missed: 8 │
   │ Late: 2 │ │ Syllabus: 62% term avg │
   ├──────────────┴──────────────┴────────────────────────┤
   │ OPERATIONS STATUS │
   │ Food Stock ● GREEN 11 days remaining │
   │ Lab ● YELLOW 2 chemicals low │
   │ Transport ● GREEN Both routes completed │
   │ Security ● GREEN No incidents │
   │ Finance ● RED Reconciliation 3 days late │
   ├──────────────────────────────────────────────────────┤
   │ ACTIVE ALERTS (3) │
   │ ⚠ Mr. Kamau — 3rd absence this week │
   │ ⚠ Form 4B Math — scores declined 2 weeks running │
   │ ⚠ Finance reconciliation overdue │
   └──────────────────────────────────────────────────────┘
   Interactions:
   Tap any section for drill-down
   Dismiss / acknowledge alerts
   View weekly trend
7. Data Integrity & Validation Framework
   12.1 Multi-Layer Validation
   Layer 1 — Client-side (app)
   → Basic field validation (required, type, range)
   → Prevents obviously invalid submissions

Layer 2 — API Gateway
→ Auth token validation
→ Rate limiting (prevent bulk fake submissions)

Layer 3 — Business Logic Validation
→ Lesson must exist in timetable
→ Teacher must be assigned to that class/subject
→ Attendance cannot be logged for a future date
→ Assessment score must be between 0–100

Layer 4 — HOD Validation Workflow
→ Weekly batch: HOD reviews and approves lesson logs
→ HOD can flag inconsistencies (e.g., lesson logged but teacher marked absent)
→ Approved logs become immutable

Layer 5 — Cross-Check Consistency Engine
→ Lesson logged but teacher marked absent → flag automatically
→ Syllabus coverage growing without lessons logged → flag
→ All flags logged in AuditLog
12.2 Audit Trail
Every write that touches a performance-relevant entity creates an immutable AuditLog row:
INSERT INTO audit_log (entity_type, entity_id, action, actor_id, timestamp, new_value)
VALUES ('lesson', lesson_id, 'CREATE', teacher_id, NOW(), lesson_json);
Audit logs are:
Never deleted
Never updated — corrections create a new log entry with reference to the corrected record
Accessible to Deputy Principal and above
12.3 Anti-Gaming Controls

13. Offline-First Strategy
    13.1 Why This Is Critical
    Most Kenyan schools have intermittent connectivity. If the app requires online access to log, adoption fails.
    13.2 Architecture
    Teacher App (PWA or React Native)
    ├── Local SQLite / IndexedDB store
    │ └── Stores lesson logs, assignment entries offline
    ├── Background sync worker
    │ └── Detects connectivity → sends queued entries
    ├── Conflict resolver
    │ └── Server-side timestamp wins for same-slot conflicts
    └── Sync status indicator
    └── Teacher sees: "3 entries pending sync"
    13.3 Sync Rules
    Offline entries are timestamped at creation (device time), not at sync
    Server validates device timestamp against timetable slot (± 2 hours tolerance)
    Entries older than 48 hours are held pending and require HOD manual approval before acceptance
14. Security Architecture
    14.1 Authentication
    JWT tokens with short expiry (1 hour), refresh tokens (7 days)
    Tokens include: userId, role, schoolId, departmentId
    All tokens scoped to a single school — no cross-school access
    14.2 Authorization
    Role-based access control (RBAC) enforced at API layer:
    TEACHER → read/write own records only
    HOD → read dept records, write validations for own dept
    DEPUTY → read all staff records, write HR flags
    PRINCIPAL → read-only across all modules
    ADMIN → write operations logs (their domain only)
    SYSTEM_ADMIN → configuration, user management
    14.3 Data Protection
    All data in transit: TLS 1.3
    Passwords: bcrypt (min cost factor 12)
    PII (student names, staff details): encrypted at rest in PostgreSQL
    Performance scores and evidence: accessible only by authorized roles
    Teacher can see their own score; cannot see peers' scores directly
    14.4 Audit Security
    AuditLog table: write-only for application; readable by Deputy+ roles
    Database-level row security enforced for sensitive tables
15. Technology Stack
    15.1 Recommended Stack

15.2 Database Principles
PostgreSQL handles all relational data and the audit log
Redis is a read layer only — it caches aggregated views
No business logic lives in the database (no stored procedures for scoring)
Migrations managed via Flyway (Java) or golang-migrate (Go) 16. Deployment Architecture
16.1 Recommended for Kenya School Context
[Teacher / Admin Device]
(Browser / PWA)
↓ HTTPS
[CDN / Cloudflare] ← static assets, DDoS protection
↓
[Next.js App Server] ← server-side rendering
↓ REST
[Backend API Server] ← Go or Java service
┌─────┴──────┐
▼ ▼
[PostgreSQL] [Redis]
Cloud recommendation: Single VPS or small managed cloud (AWS / GCP / DigitalOcean) per school or per school cluster.
Alternative for national scale: Multi-tenant SaaS with school isolation via schoolId partitioning.
16.2 Scalability Path

17. Implementation Roadmap
    Phase 1 — Foundation (Weeks 1–6)
    Goal: Core teacher evidence loop working end-to-end.
    [ ] Database schema + migrations
    [ ] Auth service (login, role tokens)
    [ ] Timetable import + management
    [ ] Lesson logging API + validation
    [ ] Teacher attendance API
    [ ] Basic teacher dashboard (Next.js)
    [ ] HOD lesson validation workflow
    [ ] Basic productivity score computation
    Success criterion: A teacher can log lessons for a full week; HOD can validate; Deputy can see a summary.
    Phase 2 — HR & Performance Engine (Weeks 7–12)
    Goal: Appraisal-grade evidence system complete.
    [ ] Assignment tracking + SLA scoring
    [ ] Assessment/test score entry + trends
    [ ] Full scoring engine (all 4 dimensions)
    [ ] Evidence log generation (audit trail)
    [ ] Deputy Principal HR dashboard
    [ ] Flags + alert engine
    [ ] Appraisal report export (PDF)
    Success criterion: Deputy Principal can generate a term-end evidence report for any teacher.
    Phase 3 — Operations Layer (Weeks 13–18)
    Goal: Principal's executive dashboard complete.
    [ ] Student attendance tracking
    [ ] Operations logging (food, lab, transport, security, finance)
    [ ] Operations status engine (GREEN/YELLOW/RED)
    [ ] Principal executive dashboard
    [ ] Alert consolidation view
    Success criterion: Principal opens dashboard each morning and sees school health in under 10 seconds.
    Phase 4 — Mobile & Offline (Weeks 19–24)
    Goal: Field-ready for Kenya school context.
    [ ] PWA teacher app (offline-capable)
    [ ] Background sync engine
    [ ] Low-bandwidth optimizations
    [ ] Multi-school admin console
    [ ] Load testing + performance tuning
    Success criterion: Teacher can log lessons with zero connectivity and sync later; system handles 50 concurrent users without degradation.
18. Key Risks & Mitigations

Appendix A — Daily Data Entry Flow (Teacher)
Open App
↓
Auto-populated: Today's lessons from timetable
↓
For each lesson slot:
[1] Lesson conducted? ● Yes ○ No
[2] Topic covered: [______________]
[3] Assignment given? ● Yes ○ No
↓
Submit (< 30 seconds per lesson)
For each absent lesson, teacher selects reason from a predefined list (reduces free-text manipulation).
Appendix B — Weekly HOD Validation Flow
HOD opens dashboard
↓
Pending validations listed (all teacher logs this week)
↓
HOD reviews each:
[Approve] → log becomes validated (audit-stamped)
[Flag] → log sent back with comment
↓
Department summary auto-updates
↓
Deputy Principal receives validated department rollup
Appendix C — Scoring Formula Configuration
All scoring weights are stored in a configuration table, not hardcoded:
CREATE TABLE scoring_config (
id UUID PRIMARY KEY,
school_id UUID REFERENCES schools(id),
weight_attendance DECIMAL NOT NULL DEFAULT 0.20,
weight_delivery DECIMAL NOT NULL DEFAULT 0.25,
weight_assessment DECIMAL NOT NULL DEFAULT 0.25,
weight_improvement DECIMAL NOT NULL DEFAULT 0.30,
assignment_sla_days INT NOT NULL DEFAULT 3,
valid_from DATE NOT NULL,
valid_to DATE
);
This allows TSC to define national defaults, with schools overriding within permitted ranges.
End of Solution Architecture Document
