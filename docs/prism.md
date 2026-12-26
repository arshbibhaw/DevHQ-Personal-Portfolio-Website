### 1. System Overview & Capabilities

PRISM (**Permissions, Resources, Inventory, Scheduling and Management**) is a web platform for the clubs, councils and societies of IIIT Kota. It manages resource inventory, equipment issuing, venue booking and a four-level permission workflow, with a live permission tracker and a tamper-proof audit trail.

- Tracks every resource with owner, condition, lifespan, current holder and issue history.
- Verifies equipment condition at handover and at return, and flags differences.
- Runs permission requests through Club, Council, Faculty Coordinator, AD-SW, and AD-DIS in sequential review stages.
- Shows each request's live status, current holder and stage timeline.
- Prevents venue double-booking and keeps one shared event calendar.
- Lets AD-SW postpone a scheduled event through a logged override.
- Sends record copies of approved bookings and equipment to Office SW and Office DIS.
- Records every action in an append-only, hash-chained audit log.

### 2. Technical Stack

| Layer | Choice |
| --- | --- |
| Frontend | React, TypeScript (strict), Vite, Tailwind CSS, shadcn/ui, static build |
| Hosting | Cloudflare Pages (`*.pages.dev`, free tier) |
| Backend | Supabase: Postgres, Auth (Google, institute domain only), Realtime |
| Rules | Postgres functions, triggers, constraints and row-level security (RLS) |
| Jobs | Python 3.12 scheduled scripts via GitHub Actions (`reminders`, `digest`, `backup`, `audit_verify`, `exports`) |
| Tests | pgTAP (database), Vitest (web), pytest (jobs) |

### 3. Background

Student activity at the Institute is organized under three groups:

- **Technical clubs (overseen by the TechKnow Council):** Algorithmus, Applied Robotics Club (ARC), IIIT Kernel, GDG on Campus, CodeBase, Cyph3r, the GeeksforGeeks Campus Body and Clutch (gaming).
- **Cultural and performing arts clubs (overseen by the Creative Arts and Cultural Society [CACS]):** Incognito, Artive, NEON Cinematics, Odyssey, Q’n’S, Fit India, Team Green Campus Chapter and Paryavaran Shakti.
- **Sports Society:** organizes the intra-college event KHEL and manages the Institute’s participation in the Inter-IIIT Sports Meet.

These bodies hold equipment such as cameras, projectors, speakers, microphones, sports gear and decor, and they regularly request auditoriums, lecture theatres and infrastructure support. Each such request moves through several levels of approval: club, council, Faculty Coordinator and the Associate Deans.

### 4. Problem Statement & Objectives

1. **Accountability:** establish a reliable record of who holds an item, its condition at issue and return, and responsibility in case of damage.
2. **Visibility:** give authorities and councils a transparent view of what each club owns, its working condition and remaining life.
3. **Budgeting:** prevent duplicate purchases by comparing requests against existing inventory.
4. **Approvals:** replace slow paper permission letters with a structured, traceable, multi-level approval workflow.
5. **Scheduling:** prevent venue clashes and expose official Institute events on one shared timeline.
6. **Auditability:** keep a permanent, tamper-proof record of all actions and decisions.

### 5. System Architecture at a Glance

The system is a web platform with role-based access control, where each club and council signs in with its own account registered under the Institute’s domain:

1. Resource registry and inventory
2. Issue, return and handover verification
3. Budget support
4. Permission management (four-level approval)
5. Permission tracking
6. Event calendar and booking override
7. Record-keeping routing to the offices
8. Logs, dashboards and notifications

### 6. Stakeholders and Roles

| Role | Responsibility in the system |
| --- | --- |
| Club | Raises requests, manages and holds its equipment, confirms handovers |
| Council / Society | Reviews club requests, raises its own, verifies inventory, sets priority and urgent flags |
| Faculty Coordinator | Reviews each request in full and routes it to the Associate Deans |
| Associate Dean, Student Welfare (AD-SW) | Final review of events; sole authority to override a scheduled booking |
| Associate Dean, Digital Infrastructure (AD-DIS) | Final review of infrastructure and equipment aspects |
| Office SW and Office DIS | Receive records, hand over and receive equipment, verify its condition |
| System Administrator | Technical administration only, with no power over records |

### 7. Core Modules

#### 7.1 Resource Registry and Inventory
Every item is recorded with its owner, category, quantity, condition and expected lifespan. Clubs maintain their entries and councils verify them.

#### 7.2 Issue, Return and Handover Verification
The system records who holds each item, since when and for what purpose. At issue and return, the office records the condition and the club confirms receipt. Any difference between the two is flagged automatically. Equipment is issued only against an approved request.

#### 7.3 Budget Support
Before forwarding a budget request, a council can compare it against the club’s existing inventory so requests reflect actual need and reuse.

#### 7.4 Event Calendar & Booking Override
A shared calendar shows upcoming approved events and official Institute events. To accommodate ministry and organizational events, AD-SW may overrule an already scheduled event, automatically notifying affected clubs/councils, updating office records, and logging the reason.

#### 7.5 Record-Keeping Routing
When a request is finally approved, the system sends a record copy to the relevant office (for record only, not an approval step):

| Approved item | Record sent to |
| --- | --- |
| Auditorium or lecture theatre booking | Office SW and Office DIS |
| Cameras, sports equipment | Office SW |
| Projectors, speakers, microphones | Office DIS |

#### 7.6 Logs, Dashboards and Notifications
An append-only log records every request, decision, issue and return with user and timestamp. Role-specific dashboards and Institute email notifications keep all stakeholders informed.

### 8. Permission Management Workflow

1. **Level 1, Club:** submits the request with title, description, timings, and equipment to its council.
2. **Level 2, Council:** approves, rejects (with reason from a fixed list and revision notes), or edits and returns the request.
3. **Level 3, Faculty Coordinator:** reviews the complete request, can raise questions in the query thread, and routes it onward.
4. **Level 4, AD-SW and AD-DIS:** receive the request simultaneously and review their respective domains. The request is fully approved when both approve.

**Supporting rules:**
- **Priority & Urgent flags:** Councils can mark requests High/Medium/Low or Urgent (48-hour response window with automatic reminders).
- **Minimum notice:** Configurable defaults are 7 days for venue requests and 3 days for equipment; no retroactive requests.

### 9. Permission Tracking & Lifecycle

- **Statuses:** `Pending Council`, `Returned for Revision`, `Rejected`, `Pending Faculty Coordinator`, `Pending Associate Deans`, `Conflict`, `Partially Approved`, `Approved`, `Postponed`, `Withdrawn`, `Expired`, and `Completed`.
- **Lifecycle rules:** Supports withdrawal (blocked if equipment is outstanding), completion after return, postponement rescheduling with clash checks, post-approval amendments, linked resubmissions, partial approvals for mixed venue/equipment requests, and tie-break conflict resolution.

### 10. Safeguards and Governance

- **Approval integrity:** Only the approver’s own account can approve or reject, with system-generated timestamps and no backdating.
- **Log integrity:** Append-only logs are cryptographically hash-chained so tampering is detectable; admin actions are logged.
- **Accountability:** Issued items carry a return due date equal to event end plus a 24-hour grace period with overdue flagging.
- **Continuity during downtime:** Weekly and on-demand exports to Office SW/DIS, automated backups, and marked 24-hour offline entries during outages.

### 11. Access Overview

| Function | Club | Council | Faculty Coordinator | Associate Deans | Offices | Oversight |
| --- | --- | --- | --- | --- | --- | --- |
| Inventory | Manage own | Verify | View | View | View own category | View |
| Issue & return | Receive, return | Monitor | Escalation | Escalation | Issue, verify | View |
| Permission requests | Initiate | Review, flag | Review, route | Final decision | Receive record | View |
| Priority & urgent flags | None | Set | View | View | None | View |
| Booking override | Acknowledge | Acknowledge | View | AD-SW only | Record updated | View |
| Logs | Own | Council scope | Council scope | Full | Own records | Full |
| Reports | Own | Council | Council | Institute | Office scope | Institute |

### 12. Repository Layout

```text
PRISM_IIITK/
├── README.md                     Overview, layout, reading order, commands
├── AGENTS.md                     Binding rules and vocabulary for coding agents
├── CONTRIBUTING.md               Contribution process, local checks, maintainer handover
├── .github/workflows/
│   └── scheduled.yml             Scheduled jobs (reminders, digest, backup, audit_verify)
├── docs/                         SPECIFICATION, WORKFLOWS, ARCHITECTURE, DATABASE, DESIGN, OPERATIONS
├── web/                          React + TypeScript + Vite + Tailwind + shadcn/ui frontend
├── supabase/                     Migrations, pgTAP tests, seed data and local config
└── jobs/                         Python 3.12 scheduled jobs & pytest suite
```
