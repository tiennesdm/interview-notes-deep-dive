# Project Management: From Zero to Mastery
## A Complete Hands-On Learning Course Book (Beginner → Intermediate → Advanced → Mastery)

> **How to use this book:** This is a *tutorial textbook*, not a Q&A interview sheet. Read each module sequentially, copy the templates into a real project or side-project workspace, redo the worked math step-by-step on scratch paper, and attempt every exercise in Module 6 before reading its solution. Every concept begins with a plain-English analogy, builds to a repeatable mental model, and ends with a real artifact you can put to work immediately.

---

## Course Overview

Project management is the craft of turning an ambiguous idea into a delivered outcome—on time, within budget, at the expected quality, and with stakeholders still excited to work with you afterward. Whether you are a software engineer transitioning into a tech lead role, a Scrum Master, a product coordinator, or an aspiring PMP/delivery manager, this course takes you from *"What is a project charter?"* to running **Critical Path Method (CPM)** schedules, forecasting with **Earned Value Management (EVM)**, modeling risk with **EMV & Monte Carlo**, scaling Agile across teams, leading organizational change (**ADKAR / Kotter**), and governing **AI projects** responsibly.

### Who This Book Is For
- Beginners entering project management, program coordination, or Agile delivery.
- Engineers, designers, and analysts stepping into lead or delivery roles.
- Experienced managers who want sharper quantitative tools (PERT, CPM, EVM, EMV) and modern executive communication habits.

### Prerequisites
- Basic arithmetic (addition, subtraction, multiplication, division, percentages).
- No prior certifications or software tools required—every template works in Markdown, spreadsheets, Jira, Linear, or Notion.

### Recommended 8-Week Study Timeline

| Weeks | Focus Area | Module | Target Time | Milestone |
| :--- | :--- | :--- | :--- | :--- |
| Week 1 | Mental models, Iron Triangle, vocabulary, first artifact | Module 1 | 4–5 hrs | One-page Project Snapshot |
| Week 2 | Lifecycle, Charter, WBS, Agile vs Waterfall, Scrum/Kanban | Module 2 | 6–8 hrs | Charter + WBS + Sprint 1 plan |
| Weeks 3–4 | PERT, CPM, RACI, RAID Log, EVM basics, Agile metrics | Module 3 | 10–12 hrs | CPM diagram + RAID Log + EVM sheet |
| Weeks 5–6 | Scaling Agile, Advanced EVM, Contracts, EMV/Monte Carlo, ADKAR/Kotter, Board & AI Governance | Module 4 | 10–12 hrs | Recovery forecast + Board status pack |
| Week 7 | End-to-end capstone labs | Module 5 | 8–10 hrs | 3 completed progressive case labs |
| Week 8 | Deliberate practice & gap audit | Modules 6–7 | 6–8 hrs | 10/10 exercises solved + mastery checklist |

### Learning Objectives
By the end of this course, you will be able to:
1. Distinguish projects, operations, programs, and portfolios—and balance the **Iron Triangle** thoughtfully.
2. Author a crisp **Project Charter**, decompose work with a **100%-rule WBS**, and pick the right delivery model (**Waterfall, Scrum, or Kanban**).
3. Estimate reliably with **Story Points**, **PERT**, and **Critical Path Method (CPM)**, and manage governance via **RACI** and **RAID Logs**.
4. Track project health objectively using **Earned Value Management (PV, EV, AC, CPI, SPI, EAC, TCPI)** and flow metrics (**velocity, cycle time, burn-up**).
5. Structure **vendor contracts (FFP/T&M/Cost-Plus/SLAs)**, quantify risk with **EMV & Monte Carlo**, and lead human adoption with **ADKAR/Kotter**.
6. Deliver crisp **Executive/Board RAG reports** and establish practical **AI-project governance** controls.

---

## Table of Contents

- [Module 1: Absolute Beginner — Thinking Like a Project Manager](#module-1-absolute-beginner--thinking-like-a-project-manager)
  - [1.1 Project vs Operations, Program, and Portfolio](#11-project-vs-operations-program-and-portfolio)
  - [1.2 The Iron Triangle (Triple Constraint) & Quality](#12-the-iron-triangle-triple-constraint--quality)
  - [1.3 Essential Project Management Vocabulary](#13-essential-project-management-vocabulary)
  - [1.4 First Practical Lab: Your One-Page Project Snapshot](#14-first-practical-lab-your-one-page-project-snapshot)
- [Module 2: Core Foundations — Planning & Delivering Work](#module-2-core-foundations--planning--delivering-work)
  - [2.1 The 5-Phase Project Lifecycle](#21-the-5-phase-project-lifecycle)
  - [2.2 The Project Charter (With Worked Template)](#22-the-project-charter-with-worked-template)
  - [2.3 Scope Statement & Work Breakdown Structure (WBS)](#23-scope-statement--work-breakdown-structure-wbs)
  - [2.4 Agile vs Waterfall (How to Choose)](#24-agile-vs-waterfall-how-to-choose)
  - [2.5 Scrum & Kanban Basics](#25-scrum--kanban-basics)
  - [2.6 Worked Artifact: Your First 2-Week Sprint Plan](#26-worked-artifact-your-first-2-week-sprint-plan)
- [Module 3: Intermediate Builder Level — Schedules, People & Numbers](#module-3-intermediate-builder-level--schedules-people--numbers)
  - [3.1 Estimation: Story Points, PERT & Critical Path Method (CPM)](#31-estimation-story-points-pert--critical-path-method-cpm)
  - [3.2 Stakeholder Mapping & The RACI Matrix](#32-stakeholder-mapping--the-raci-matrix)
  - [3.3 The RAID Log (Risks, Assumptions, Issues, Dependencies)](#33-the-raid-log-risks-assumptions-issues-dependencies)
  - [3.4 Budgets & Earned Value Management (EVM) Basics](#34-budgets--earned-value-management-evm-basics)
  - [3.5 Agile Ceremonies & Delivery Metrics (Velocity, Cycle Time, Burn-Up)](#35-agile-ceremonies--delivery-metrics-velocity-cycle-time-burn-up)
- [Module 4: Advanced Mastery — Scale, Recovery, Strategy & Governance](#module-4-advanced-mastery--scale-recovery-strategy--governance)
  - [4.1 Scaling Agile: SAFe, LeSS, and Nexus](#41-scaling-agile-safe-less-and-nexus)
  - [4.2 Advanced EVM Forecasting & Recovery (EAC, ETC, VAC, TCPI)](#42-advanced-evm-forecasting--recovery-eac-etc-vac-tcpi)
  - [4.3 Vendor & Contract Management (FFP, T&M, Cost-Plus, SLAs)](#43-vendor--contract-management-ffp-tm-cost-plus-slas)
  - [4.4 Quantitative Risk: EMV & Monte Carlo Simulation](#44-quantitative-risk-emv--monte-carlo-simulation)
  - [4.5 Organizational Change Management: ADKAR & Kotter](#45-organizational-change-management-adkar--kotter)
  - [4.6 Executive/Board Reporting & AI-Project Governance](#46-executiveboard-reporting--ai-project-governance)
- [Module 5: 3 Progressive Mini-Projects / Case Labs](#module-5-3-progressive-mini-projects--case-labs)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner — Thinking Like a Project Manager

### 1.1 Project vs Operations, Program, and Portfolio

Think of running a **restaurant**:
- **Operations** is the ongoing daily work that keeps the lights on: cooking tonight's dinner, restocking groceries, paying staff every Friday. It has **no end date**.
- **A Project** is a *temporary* effort to create a *unique* result: renovating the kitchen, launching a mobile ordering app, or opening a second branch. It has a clear **start date, end date, and definition of done**.
- **A Program** is a group of *related projects* managed together to achieve benefits you could not get separately: e.g., the *"Digital Ordering Program"* combining the mobile app, kitchen display tablets, and delivery driver integration.
- **A Portfolio** is *all* programs, projects, and strategic initiatives across the company, prioritized to match business strategy and budget (e.g., deciding whether to open a new branch *or* invest in a central bakery).

```mermaid
graph TD
    Port["Portfolio\n(All company investments aligned to strategy)"]
    Prog["Program A\n(Related projects with shared outcome)"]
    Ops["Operations\n(Ongoing, repetitive business)"]
    P1["Project 1\n(Mobile App)"]
    P2["Project 2\n(Kitchen Displays)"]
    P3["Project 3\n(Standalone Office Move)"]
    Port --> Prog
    Port --> P3
    Port -.-> Ops
    Prog --> P1
    Prog --> P2
```

### 1.2 The Iron Triangle (Triple Constraint) & Quality

Every project balances three connected sides around **Quality** in the center:
1. **Scope:** *What* are we building? (Features, deliverables, requirements.)
2. **Schedule (Time):** *When* must it be finished? (Deadlines, milestones.)
3. **Cost (Budget):** *How much* money/people can we spend?

```text
          Scope
           /\
          /  \
         /    \
        /Quality\
       /________\
   Time          Cost
```

**The Golden Law of Trade-offs:** You **cannot** pull one corner without affecting at least one other corner (or sacrificing Quality):
- Want **more features (Scope)** in the same deadline? → You must **add budget/people (Cost)** or accept lower Quality.
- Leadership cuts the **deadline (Time)** in half? → You must **cut Scope** (ship an MVP) or **increase Cost** (parallel workstreams/vendors).
- Budget gets frozen (**Cost** fixed)? → Protect **Quality** by prioritizing Scope strictly or extending Time.

### 1.3 Essential Project Management Vocabulary

- **Deliverable:** A tangible, verifiable output (e.g., login screen, signed contract, training manual).
- **Milestone:** A zero-duration checkpoint marking a major achievement (e.g., *"Beta launched — March 15"*).
- **Stakeholder:** Anyone who can affect, is affected by, or thinks they are affected by the project (sponsor, customers, legal, engineering, end users).
- **Sponsor:** The executive who funds the project, clears political blockers, and owns the business case.
- **Scope Creep:** Uncontrolled expansion of scope without adjusting time, cost, or resources (*"Just one tiny extra button…"* × 20).
- **Baseline:** The approved original plan (scope, schedule, budget) used to measure actual progress.
- **Blocker:** An issue stopping a task from moving forward right now.
- **Definition of Done (DoD):** Shared checklist deciding when a piece of work is *truly* complete (coded, tested, reviewed, documented, deployed).

### 1.4 First Practical Lab: Your One-Page Project Snapshot

**Goal:** Pick a real personal or work goal (e.g., launching a portfolio website, organizing a team offsite, or migrating a legacy blog) and summarize it on **one page** in 15 minutes.

```markdown
# Project Snapshot: Team Knowledge Base Migration
- **Sponsor:** Sarah Chen (VP Engineering)
- **Project Manager:** You
- **Business Goal:** Move 450 scattered docs into one searchable wiki to cut onboarding time by 30%.
- **Target Completion:** 6 weeks from Monday
- **Budget Ceiling:** $5,000 (software licenses + 10 hrs contractor design)
- **In Scope:** Active runbooks, onboarding guides, architecture diagrams, redirects.
- **Out of Scope:** Archived 2019–2021 meeting notes, Slack message export.
- **Top Success Metric:** 95% of engineers confirm they can find top 10 docs in <60 seconds.
- **Biggest Risk:** Engineers don't archive stale pages → broken links after launch.
- **Fixed vs Flexible:** Time (Fixed), Budget (Fixed), Scope of legacy archives (Flexible).
```

> **Lesson Takeaway:** Notice the last line: **Fixed vs Flexible.** Naming which Iron Triangle corner is flexible on Day 1 prevents 80% of mid-project arguments.

---

## Module 2: Core Foundations — Planning & Delivering Work

### 2.1 The 5-Phase Project Lifecycle

Most structured projects move through five logical **process groups**:
1. **Initiating:** Authorize the project, define *why* it matters, identify key stakeholders.
2. **Planning:** Define *what, when, who, how much*, and *what could go wrong*.
3. **Executing:** Do the work—build deliverables, coordinate teams, communicate progress.
4. **Monitoring & Controlling:** Track actuals vs plan, manage change requests, remove blockers. *(Runs continuously alongside Executing!)*
5. **Closing:** Hand off to operations, close contracts, release the team, capture **Lessons Learned**.

### 2.2 The Project Charter (With Worked Template)

A **Project Charter** is the project's *birth certificate*. Without a signed charter, a project manager has responsibility *without authority*.

| Section | Worked Example: *Mobile Checkout Redesign* |
| :--- | :--- |
| **Title & Date** | Mobile Checkout Redesign v2 — Jan 10, 2027 |
| **Purpose / Justification** | Mobile cart abandonment is 74% (desktop is 58%); fixing checkout targets +\$1.2M annual revenue. |
| **Objectives (SMART)** | Cut checkout steps from 5 to 2 and reduce p95 page load <1.8s by May 15, 2027. |
| **High-Level Scope** | **In:** Guest checkout, Apple/Google Pay, address autocomplete. **Out:** Loyalty points, B2B invoicing. |
| **Key Milestones** | Design sign-off (Feb 1) • API ready (Mar 10) • Beta 10% (Apr 20) • GA launch (May 15). |
| **Budget & Authority** | \$180,000 approved. PM may approve changes ≤ \$5,000; Sponsor approves anything larger. |
| **Risks & Constraints** | PCI-DSS compliance audit required before GA; iOS team has 2-week holiday freeze in March. |
| **Success Criteria** | Abandonment drops from 74% to ≤ 62% within 60 days post-launch; zero P0 payment defects. |
| **Sponsor Approval** | Signed: *R. Patel, VP Product* • PM: *M. Rivera* |

### 2.3 Scope Statement & Work Breakdown Structure (WBS)

If someone asks, *"How do you eat an elephant?"* the answer is *"One bite at a time."* A **WBS (Work Breakdown Structure)** breaks a giant project deliverable down into smaller, manageable **Work Packages**—*noun-based deliverables*, not vague verbs.

**The 100% Rule:** The child boxes under any parent box must add up to **100%** of that parent's work—nothing missing, nothing extra.

```text
1.0 Mobile Checkout Redesign (100%)
 ├── 1.1 Discovery & Design
 │    ├── 1.1.1 User Flow Wireframes
 │    └── 1.1.2 Accessibility-Verified UI Kit
 ├── 1.2 Backend & Payments
 │    ├── 1.2.1 Address Autocomplete API
 │    └── 1.2.2 Apple Pay / Google Pay Tokenization
 ├── 1.3 Mobile Frontend
 │    ├── 1.3.1 Guest Checkout Screen
 │    └── 1.3.2 Error & Retry States
 └── 1.4 Testing, Compliance & Launch
      ├── 1.4.1 End-to-End & Load Test Report
      ├── 1.4.2 PCI-DSS Security Sign-Off
      └── 1.4.3 Phased Rollout & Monitoring Runbook
```

### 2.4 Agile vs Waterfall (How to Choose)

Neither Waterfall nor Agile is "better" in general—pick the one that matches your **uncertainty** and **cost of change**.

| Dimension | Waterfall (Predictive) | Agile (Adaptive) |
| :--- | :--- | :--- |
| **Best For** | Fixed requirements, hardware, construction, regulatory builds | High uncertainty, software products, evolving user feedback |
| **Planning Style** | Detailed plan upfront | Rolling-wave plan, reprioritized every 1–2 weeks |
| **Delivery Cadence** | One big release at the end | Small working increments every sprint |
| **Change Handling** | Formal Change Control Board (CCB) | Welcomed into backlog via reprioritization |
| **Risk Timing** | Discovered late (during integration/testing) | Surfaced early (every sprint review) |

**Hybrid Reality:** Most large enterprises use **Hybrid**—predictive milestones/budgets at the executive level (dates for launch, regulatory sign-offs) paired with iterative **Scrum or Kanban** inside delivery teams.

### 2.5 Scrum & Kanban Basics

#### Scrum (Time-Boxed Iterations)
- **Sprint:** Fixed 1–4 week cycle (2 weeks is most common) producing a potentially shippable **Increment**.
- **3 Accountabilities:**
  - **Product Owner (PO):** Maximizes value; owns & orders the **Product Backlog** (*the what & why*).
  - **Scrum Master (SM):** Coaches the team, facilitates ceremonies, removes impediments (*the process*).
  - **Developers:** Cross-functional builders who commit to and deliver the **Sprint Goal** (*the how*).
- **3 Artifacts:** Product Backlog → Sprint Backlog → Increment (verified against **Definition of Done**).

#### Kanban (Continuous Flow)
- Visualize work on a board: `Backlog → Ready → In Progress → Review → Done`.
- **Limit Work in Progress (WIP):** Stop starting, start finishing! For example, cap `In Progress` at `3` cards so bottlenecks jump out immediately.
- **No fixed sprints required:** Pull the next highest-priority item whenever capacity opens up—ideal for IT ops, bug triage, and support teams.

### 2.6 Worked Artifact: Your First 2-Week Sprint Plan

- **Team:** 4 developers (10 working days each; 20% buffer for ceremonies/support → ~32 effective dev-days; historical velocity = **26 story points**).
- **Sprint Goal:** *"Enable guest users to complete a sandbox checkout with Apple Pay end-to-end."*

| ID | Backlog Item (User Story) | Pts | Owner | Acceptance Criteria |
| :--- | :--- | :---: | :--- | :--- |
| CHK-101 | Guest checkout email & shipping form | 5 | Ana | Validates email & postal code; persists on refresh |
| CHK-102 | Address autocomplete API integration | 5 | Dev | Returns top 5 matches in <300ms; manual fallback |
| CHK-103 | Apple Pay sandbox tokenization | 8 | Priya | Handles approved, declined, and canceled flows |
| CHK-104 | Order confirmation email & receipt page | 3 | Sam | Sends unique order ID; logs event to analytics |
| CHK-105 | Automated E2E happy-path Playwright test | 5 | Ana/Sam | Runs green in CI on mobile viewport |
| **Total** | **Committed Load** | **26** | | Matches team's proven 26-pt velocity! |

---
## Module 3: Intermediate Builder Level — Schedules, People & Numbers

### 3.1 Estimation: Story Points, PERT & Critical Path Method (CPM)

#### 1. Story Points (Relative Sizing)
Humans are terrible at predicting exact hours, yet surprisingly good at comparing sizes (*"Is this dog bigger than that dog?"*). **Story Points** measure **effort + complexity + uncertainty** using the Fibonacci sequence (`1, 2, 3, 5, 8, 13, 21`).
- Pick a baseline `2`-point story everyone knows.
- Run **Planning Poker**: everyone reveals their card simultaneously to prevent **anchoring bias** (where the loudest person influences everyone else). Discuss outliers (`2` vs `13`), then re-vote.

#### 2. PERT Three-Point Estimation (Beta Distribution)
When you need duration estimates under uncertainty, ask for three numbers: **Optimistic ($O$)**, **Most Likely ($M$)**, and **Pessimistic ($P$)**.

$$\text{Expected Duration } (E) = \frac{O + 4M + P}{6} \qquad \text{Standard Deviation } (SD) = \frac{P - O}{6}$$

**Worked Example:** Payment gateway integration has $O = 4$ days, $M = 6$ days, $P = 14$ days.
- $E = \frac{4 + 4(6) + 14}{6} = \frac{42}{6} = \mathbf{7.0\text{ days}}$
- $SD = \frac{14 - 4}{6} = \mathbf{1.67\text{ days}}$
- **~68% confidence range** ($E \pm 1\,SD$): **5.3 to 8.7 days**
- **~95% confidence range** ($E \pm 2\,SD$): **3.7 to 10.3 days**

#### 3. Critical Path Method (CPM) — Full Worked Example
The **Critical Path** is the **longest chain of dependent tasks** through your project. It determines the *shortest possible completion time*. Tasks on the critical path have **zero Float (Slack)**—if any slips by 1 day, the whole project slips by 1 day!

| Task | Description | Duration | Predecessor | ES | EF | LS | LF | Float (`LS-ES`) | Critical? |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | Requirements | 3d | — | 0 | 3 | 0 | 3 | 0 | **YES** |
| B | Backend API | 6d | A | 3 | 9 | 3 | 9 | 0 | **YES** |
| C | Marketing Copy | 4d | A | 3 | 7 | 8 | 12 | **5d** | No |
| D | Integration Testing | 3d | B | 9 | 12 | 9 | 12 | 0 | **YES** |
| E | Launch | 2d | C, D | 12 | 14 | 12 | 14 | 0 | **YES** |

- **Forward Pass** calculates Earliest Start (`ES`) and Earliest Finish (`EF = ES + Duration`). Where two tasks merge (Task `E`), take the **MAX** EF of predecessors (`max(7, 12) = 12`).
- **Backward Pass** starts at project finish (`14`) and calculates Latest Finish (`LF`) and Latest Start (`LS = LF - Duration`). Where two tasks branch out from `A`, take the **MIN** LS (`min(3, 8) = 3`).
- **Critical Path:** **`A → B → D → E` = 14 days**. Task `C` can slip up to **5 days** without delaying launch.

### 3.2 Stakeholder Mapping & The RACI Matrix

#### Power / Interest Grid
Map every stakeholder into four quadrants to decide *how* to communicate:
- **High Power, High Interest (Manage Closely):** Sponsor, VP Engineering, Key Customer → weekly sync + direct escalation path.
- **High Power, Low Interest (Keep Satisfied):** CFO, Legal, Security Head → concise monthly summary, ask early for approvals.
- **Low Power, High Interest (Keep Informed):** End users, Support team → sprint demo invites, changelog emails.
- **Low Power, Low Interest (Monitor):** Adjacent departments → quarterly newsletter, no meeting spam.

#### RACI Matrix (Eliminating "I thought *you* were doing it!")
- **R — Responsible:** Does the work. *(At least 1 per row.)*
- **A — Accountable:** Owns final sign-off and results. *(**EXACTLY 1** per row!)*
- **C — Consulted:** Two-way input before decision.
- **I — Informed:** One-way update after decision.

| Deliverable / Decision | PM | Tech Lead | Security | Legal | Sponsor |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Project Charter approval | R | C | I | I | **A** |
| API architecture design | I | **A/R** | C | I | I |
| PCI-DSS security sign-off | I | R | **A** | C | I |
| Privacy policy update | C | I | C | **A/R** | I |
| Production Go/No-Go | R | C | C | I | **A** |

### 3.3 The RAID Log (Risks, Assumptions, Issues, Dependencies)

Every experienced PM lives inside a single **RAID Log** reviewed every week:
- **Risk:** Something bad that *might* happen (future).
- **Assumption:** Something believed true without proof yet *(test it early!)*.
- **Issue:** A problem happening *right now* (present).
- **Dependency:** Something another team/vendor must deliver before you can proceed.

| ID | Type | Description | Impact | Owner | Mitigation / Next Action | Status |
| :--- | :---: | :--- | :---: | :--- | :--- | :---: |
| R-01 | Risk | Payment vendor sandbox outage delays QA by 1 wk | High | Priya | Build mock gateway adapter by Sprint 2 | Open |
| A-02 | Assumption | Legal approves guest T&Cs within 5 business days | Med | PM | Confirm SLA with Legal Counsel this Friday | Verifying |
| I-03 | Issue | Staging database runs out of disk during load test | High | DevOps | Upgrade volume to 200 GB today (ticket #481) | In Progress |
| D-04 | Dependency | Mobile team needs final fraud-check webhook spec | High | Ana | Joint API contract review booked Tuesday 10am | At Risk |

### 3.4 Budgets & Earned Value Management (EVM) Basics

Looking only at *"We spent \$50,000 out of \$100,000"* tells you **nothing** about progress! What if you are only 25% done? **Earned Value Management (EVM)** connects **Scope + Schedule + Cost** into one objective scoreboard.

Three core inputs at any status date:
- **BAC (Budget at Completion):** Total approved budget.
- **PV (Planned Value):** How much work *should* be done by today (in dollars).
- **EV (Earned Value):** How much work is *actually* completed by today (measured in *budgeted* dollars = `% Complete × BAC`).
- **AC (Actual Cost):** How much money you *actually* spent so far.

Four vital health indicators:
- **Cost Variance:** `CV = EV - AC` *(positive = under budget; negative = over budget)*
- **Schedule Variance:** `SV = EV - PV` *(positive = ahead; negative = behind)*
- **Cost Performance Index:** `CPI = EV / AC` *(`≥ 1.0` good! Earning \$1.00+ per \$1.00 spent)*
- **Schedule Performance Index:** `SPI = EV / PV` *(`≥ 1.0` good! Moving on or ahead of schedule)*

**Worked Example:** Website project has `BAC = $100,000`, scheduled for 10 weeks. At the end of **Week 5**, you planned to be 50% done (`PV = $50,000`), you are actually 40% done (`EV = $40,000`), and invoices total `AC = $55,000`.
- `CV = $40,000 - $55,000 = -$15,000` *(over budget)*
- `SV = $40,000 - $50,000 = -$10,000` *(behind schedule)*
- `CPI = $40,000 / $55,000 = 0.73` *(getting only \$0.73 of value per \$1 spent!)*
- `SPI = $40,000 / $50,000 = 0.80` *(progressing at 80% of planned speed)*

> **Memory Trick:** Every EVM formula starts with **`EV`** first! (`EV - AC`, `EV - PV`, `EV / AC`, `EV / PV`.)

### 3.5 Agile Ceremonies & Delivery Metrics (Velocity, Cycle Time, Burn-Up)

#### Core Scrum Cadence (2-Week Sprint)
- **Sprint Planning** (2–4 hrs): Agree on Sprint Goal and pull backlog items.
- **Daily Standup** (15 min): Inspect progress toward the Sprint Goal and surface blockers—*not* a status report to the manager.
- **Backlog Refinement** (1 hr/wk): Clarify & slice upcoming stories before the next sprint.
- **Sprint Review** (1 hr): Demo *working software* to stakeholders and gather feedback.
- **Sprint Retrospective** (45–60 min): Inspect *how we worked* and pick 1–2 concrete improvements.

#### Metrics That Actually Help (Avoid Gaming!)
- **Velocity:** Average story points completed per sprint. *Use for forecasting your own team's capacity—**never** compare Team A's velocity against Team B's!*
- **Cycle Time:** Time from work *starting* (`In Progress`) to *finishing* (`Done`). Shorter = faster feedback.
- **Lead Time:** Total time from customer *request* to *delivered*.
- **Throughput:** Count of items completed per week.
- **Burn-Down vs Burn-Up Chart:**
  - *Burn-Down* shows remaining work trending down to zero—good for a single sprint, but hides scope changes.
  - *Burn-Up* shows **Completed Work** line rising toward a **Total Scope** line—**much better for releases**, because when stakeholders add scope, the top line visibly jumps upward!

---

## Module 4: Advanced Mastery — Scale, Recovery, Strategy & Governance

### 4.1 Scaling Agile: SAFe, LeSS, and Nexus

One Scrum team works great with 5–9 people. What happens when **8 teams (70 engineers)** build one product?

| Framework | Sweet Spot | Structure | Strength | Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Nexus** | 3–9 Scrum teams | One Product Backlog, one Nexus Integration Team | Lightweight, minimal extra roles | Works best on a single cohesive product |
| **LeSS** (Large-Scale Scrum) | 2–8 teams (LeSS Huge for more) | One Product Owner, one Backlog, shared Sprint Review | Stays very close to pure Scrum, low bureaucracy | Requires strong org-wide empowerment |
| **SAFe** (Scaled Agile Framework) | Enterprises (50–1,000+ people) | Agile Release Trains (ARTs), quarterly **PI Planning**, Portfolio layer | Aligns finance, compliance, and execs | Heavyweight; can feel rigid/bureaucratic if over-prescribed |

### 4.2 Advanced EVM Forecasting & Recovery (EAC, ETC, VAC, TCPI)

Continuing our Week 5 website example (`BAC = $100,000`, `EV = $40,000`, `AC = $55,000`, `CPI = 0.73`): leadership asks, **"How much will this project *really* cost when finished, and how efficiently must we work to save the budget?"**

1. **Estimate at Completion (`EAC` — assuming current CPI continues):**
   $$\text{EAC} = \frac{\text{BAC}}{\text{CPI}} = \frac{\$100,000}{0.7273} \approx \mathbf{\$137,500}$$
2. **Estimate to Complete (`ETC` — remaining spend needed):**
   $$\text{ETC} = \text{EAC} - \text{AC} = \$137,500 - \$55,000 = \mathbf{\$82,500}$$
3. **Variance at Completion (`VAC` — final over/under budget):**
   $$\text{VAC} = \text{BAC} - \text{EAC} = \$100,000 - \$137,500 = \mathbf{-\$37,500\text{ (overrun)}}$$
4. **To-Complete Performance Index (`TCPI` — efficiency required to hit original `BAC`):**
   $$\text{TCPI}_{\text{BAC}} = \frac{\text{BAC} - \text{EV}}{\text{BAC} - \text{AC}} = \frac{\$60,000}{\$45,000} = \mathbf{1.33}$$

> **Executive Reality Check:** Jumping from a real-world `CPI` of `0.73` to `1.33` almost never happens magically. Show leadership the honest math and offer **three concrete recovery options**: (1) **De-scope** \$25k of nice-to-have features, (2) **Approve revised baseline** (\$137.5k), or (3) **Fast-track / Crash** critical path tasks (knowing *crashing* adds cost and *fast-tracking* adds rework risk).

### 4.3 Vendor & Contract Management (FFP, T&M, Cost-Plus, SLAs)

Every contract decides **who carries the financial risk** when requirements change or estimates miss.

| Contract Type | Full Name | Who Bears Risk? | Best When… | Watch Out For… |
| :--- | :--- | :--- | :--- | :--- |
| **FFP** | Firm Fixed Price | **Vendor** | Scope is crystal clear and unlikely to change | Expensive change orders if scope shifts |
| **T&M** | Time & Materials | **Shared / Buyer** | Scope is evolving (R&D, discovery, staff aug) | Needs a **Not-to-Exceed (NTE)** cap + weekly burn reviews |
| **Cost-Plus** | Cost Reimbursable | **Buyer** | High uncertainty, cutting-edge engineering | Vendor has little incentive to cut costs without caps |

**Essential SLA (Service Level Agreement) Clauses:**
- **Availability target:** e.g., `99.9%` monthly uptime (max ~43.8 min downtime/month).
- **Response & Resolution times:** P1 Critical = 15-min response / 4-hr fix; P2 High = 1-hr / 1 business day.
- **Remedies / Service Credits:** Clear financial credit or termination right for chronic SLA misses.
- **IP & Exit Plan:** Confirm *who owns the code/data* and require 30-day transition assistance upon termination.

### 4.4 Quantitative Risk: EMV & Monte Carlo Simulation

#### Expected Monetary Value (`EMV`)
Multiply probability by financial impact to compare risks and build realistic **contingency reserves**:

$$\text{EMV} = \text{Probability} \times \text{Impact}$$

| Risk / Opportunity | Probability | Impact | EMV |
| :--- | :---: | :---: | :---: |
| Regulatory fine from late accessibility fix | 20% | -\$50,000 | **-\$10,000** |
| Vendor surcharge if API exceeds quota | 30% | -\$20,000 | **-\$6,000** |
| Early-launch bonus / extra month of sales | 25% | +\$40,000 | **+\$10,000** |
| **Net Risk Reserve Needed** | | | **-\$6,000** *(or \$16k downside reserve)* |

#### Monte Carlo Simulation (Probabilistic Forecasting)
Instead of promising a single fragile date (*"We'll finish June 12!"*), a **Monte Carlo simulation** runs your project schedule **10,000 times** in a computer, randomly sampling each task between its Optimistic, Likely, and Pessimistic durations.
- Output is an **S-curve** of probabilities:
  - **P50 Date** (coin flip — 50% chance of hitting): June 12 *(good internal target)*
  - **P85 Date** (85% confidence): June 27 *(great **external commitment** date!)*
  - **P95 Date** (95% confidence): July 8 *(regulatory / hard deadline)*

### 4.5 Organizational Change Management: ADKAR & Kotter

You can ship flawless software on time—and still fail if nobody adopts it! Pair technical delivery with **Change Management**:

#### Prosci ADKAR (Individual Adoption)
1. **A — Awareness** of *why* the change is needed.
2. **D — Desire** to participate and support it (*"What's in it for me?"*).
3. **K — Knowledge** on *how* to change (training, docs).
4. **A — Ability** to apply the skill daily (sandboxes, coaching).
5. **R — Reinforcement** to sustain the change (metrics, recognition, removing old workarounds).

#### Kotter's 8 Steps (Organizational Momentum)
1. Create a sense of urgency → 2. Build a guiding coalition → 3. Form a strategic vision → 4. Enlist a volunteer army → 5. Enable action by removing barriers → 6. Generate **short-term wins** → 7. Sustain acceleration → 8. Institute change into culture.

### 4.6 Executive/Board Reporting & AI-Project Governance

#### The 1-Slide Executive / Board Status Format (RAG)
Executives have 90 seconds per project. Never send a 12-page task dump!
- **Headline RAG Status:** 🟢 **Green** (on track), 🟡 **Amber** (at risk, recovery plan active), 🔴 **Red** (off track, exec decision needed!). *(Never hide Red as "Watermelon"—green on the outside, red on the inside.)*
- **3 Bullet Progress Since Last Report** (outcomes, not busywork).
- **Top 2 Risks & Mitigations.**
- **Key Decisions / Asks Needed** (with owner and deadline).
- **Budget & Schedule vs Baseline** (CPI/SPI or P85 forecast).

#### AI-Project Governance Essentials
AI/LLM projects behave differently from deterministic software—they fail probabilistically. Add these controls from Day 1:
1. **Evaluation Dataset ("Golden Set"):** Define objective accuracy, hallucination, and latency thresholds *before* calling a model "production-ready."
2. **Human-in-the-Loop (HITL):** Require human approval for high-stakes actions (medical, financial, legal, irreversible writes).
3. **Data Privacy & Retention:** Verify vendor zero-training-retention contracts; redact PII before sending prompts to external APIs.
4. **Prompt Injection & Safety Testing:** Red-team for adversarial inputs, bias, and unsafe outputs.
5. **Regulatory Alignment:** Classify risk tier using **NIST AI RMF** (*Govern, Map, Measure, Manage*) and **EU AI Act** obligations when serving EU users.
6. **Drift Monitoring & Fallback:** Log confidence, cost per query, and latency; always keep a deterministic fallback path if the model degrades or times out.

---
## Module 5: 3 Progressive Mini-Projects / Case Labs

### Mini-Project 1 (Beginner): Community Event / Office Move Charter + WBS

**Scenario:** Your company (45 employees) is moving to a new office in 8 weeks with a \$35,000 budget and zero tolerance for more than 1 day of work downtime.

**Worked Deliverable (Condensed):**
- **Charter Objective:** Complete physical relocation, IT network cutover, and desk setup over the weekend of Week 8 so 100% of staff can work normally Monday at 9:00 AM.
- **Iron Triangle Priority:** **Time** (Fixed lease end) > **Quality/Zero Downtime** (Fixed) > **Scope** (Flexible — lounge decor & arcade cabinet can wait until Month 2).
- **WBS (100% Rule):**
  - `1.0` Logistics & Movers (`1.1` Vendor quote & FFP contract, `1.2` Packing crates & labels, `1.3` Weekend move schedule)
  - `2.0` IT & Facilities (`2.1` Fiber internet installation, `2.2` Wi-Fi AP & firewall test, `2.3` Security badge provisioning)
  - `3.0` People & Comms (`3.1` Seating chart, `3.2` Staff FAQ & transit guide, `3.3` Monday welcome breakfast)
  - `4.0` Closeout (`4.1` Old-office inspection & deposit recovery, `4.2` Lessons learned retro)
- **Go/No-Go Gate (Thursday Week 8):** Fiber internet must test ≥ 1 Gbps with active failover hotspot ready *before* movers touch a single server rack.

---

### Mini-Project 2 (Intermediate): SaaS Launch Schedule (CPM + RAID + EVM Checkpoint)

**Scenario:** You manage a 16-week Customer Portal launch (`BAC = $200,000`). Build the CPM baseline, check Week 8 health, and manage the top dependency risk.

**1. CPM Network Summary:**
- `A` Discovery (2w) → `B` Backend API (6w) → `D` Security Pen-Test (2w) → `E` Beta + Fix (4w) → `F` GA Launch (2w)
- Parallel branch: `A` (2w) → `C` Marketing Site (5w) → `F` GA Launch (2w)
- **Critical Path:** `A → B → D → E → F` = **16 weeks**.
- **Float on `C` (Marketing Site):** `16 - (2 + 5 + 2) = 7 weeks`.

**2. Week 8 EVM Checkpoint:**
- Planned completion: 50% (`PV = $100,000`).
- Actual completion: 45% (`EV = $90,000`).
- Actual spend: `AC = $105,000`.
- **Calculations:**
  - `CPI = 90,000 / 105,000 = 0.86` *(over budget)*
  - `SPI = 90,000 / 100,000 = 0.90` *(slightly behind)*
  - `EAC = 200,000 / 0.8571 ≈ $233,333` *(projected \$33k overrun)*
  - `TCPI = (200,000 - 90,000) / (200,000 - 105,000) = 110,000 / 95,000 = 1.16`

**3. Action Plan (RAID Entry + Exec Ask):**
- Cut non-critical dashboard export widget (saves \$18k & 1.5 weeks) **and** request \$15k contingency draw from management reserve.
- Lock **Security Pen-Test** dates 4 weeks in advance (Dependency `D-02`) to protect the critical path.

---

### Mini-Project 3 (Advanced): Multi-Team AI Support Assistant Rollout (Board Pack + Governance)

**Scenario:** 4 product teams (32 engineers, 1 vendor) are launching an LLM-powered Customer Support Copilot across 3 regions under GDPR and SOC 2 scope.

**Board Executive Summary (1-Slide Pack):**
```markdown
## AI Support Copilot — Steering Committee Update (Week 10 of 16)
**Overall Status:** 🟡 AMBER (Schedule on track P85; AI accuracy metric 4 pts below GA gate)

**Progress (Last 2 Weeks)**
- Completed SSO + PII redaction gateway (passed InfoSec review).
- Integrated Zendesk sandbox across 2 pilot regions (60 agents onboarded).
- Cut average draft response time from 4m 10s → 1m 25s in shadow mode.

**KPI & Budget Snapshot**
- Budget: $340k spent of $520k BAC (CPI = 0.98 — Green)
- Forecast GA: **P50:** Jun 18 | **P85:** Jun 30 (Target: Jul 1 — Green)
- Golden-Set Accuracy: **88%** (GA Gate requires **≥ 92%** — Amber)

**Top 2 Risks & Mitigations**
1. Hallucinated refund policy answers (EMV: -$40k) → Restrict Copilot to draft-only HITL mode + RAG citation check.
2. EU Data Residency delay (Dependency: Legal) → Pin EU tenant to Frankfurt region; DPA signed Friday.

**Decision Needed From Board (By Friday)**
- Approve **Option A**: Launch GA as *Draft-Only Copilot (human clicks Send)* on Jun 30 to capture 65% of time savings immediately, while tuning autonomous tier-1 replies for Q4.
```

**ADKAR Rollout Plan:**
- **Awareness:** All-hands video showing real ticket backlog pain.
- **Desire:** Frame Copilot as removing boring copy-paste—*not* replacing agents.
- **Knowledge:** 45-minute live workshops + prompt cheat sheet.
- **Ability:** 2-week supervised shadow period with peer champions on every shift.
- **Reinforcement:** Celebrate top helpful feedback edits weekly; track CSAT & handle time together.

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

Attempt each exercise yourself *before* checking the worked solution.

### Exercise 1 (Beginner): Iron Triangle Trade-off
Your sponsor announces: *"We need to move the launch date 3 weeks earlier, and budget is frozen."* What are your two realistic options to protect quality?

**Solution:**
1. **Reduce Scope (recommended):** Ship a smaller **MVP** containing only must-have features for the earlier date, and move nice-to-have items to Phase 2 (fast follow).
2. **Push back with data:** If every feature is truly mandatory (e.g., legal requirement), show the exact task dependencies proving why the earlier date is impossible without either adding budget (crashing) or sacrificing quality/testing (and get explicit executive risk acceptance in writing).

---

### Exercise 2 (Beginner): Scope Creep Response
During Sprint 3, a Sales VP DMs a developer directly: *"Hey, can you quickly sneak in a CSV export button before Friday?"* How should the PM handle this?

**Solution:**
1. **Acknowledge positively, don't say "no" abruptly:** Thank the VP and confirm you want to help solve the customer need.
2. **Route through the Product Owner / Backlog:** Explain that adding unplanned work mid-sprint risks the committed Sprint Goal.
3. **Present the trade-off clearly:** Offer two choices—(a) prioritize CSV export for the *next* sprint, or (b) swap out an equal-sized story from the *current* sprint with PO sign-off.
4. **Update the team norm:** Kindly remind stakeholders to route requests through the backlog/PO, not direct DMs to developers.

---

### Exercise 3 (Core): Spot the RACI Error
Look at this row for **"Approve Security Release"**:
`PM: A | Tech Lead: A | Security: C | DevOps: R`
What is broken, and how do you fix it?

**Solution:**
- **Error:** There are **two `A` (Accountable)** owners (`PM` and `Tech Lead`). When two people are accountable, nobody truly owns the final call!
- **Fix:** Pick **exactly ONE `A`** (e.g., `Security` or `Sponsor/Release Lead`), make the other consulted (`C`) or informed (`I`), and keep `R` assigned to whoever executes the work.

---

### Exercise 4 (Core): PERT Three-Point Calculation
A mobile data migration has `O = 5 days`, `M = 8 days`, and `P = 17 days`. Calculate the Expected Duration (`E`), Standard Deviation (`SD`), and the ~95% confidence range.

**Solution:**
- $E = \frac{5 + 4(8) + 17}{6} = \frac{54}{6} = \mathbf{9.0\text{ days}}$
- $SD = \frac{17 - 5}{6} = \frac{12}{6} = \mathbf{2.0\text{ days}}$
- **~95% confidence range** ($E \pm 2\,SD$): $9 \pm 4 = \mathbf{5\text{ to }13\text{ days}}$ *(upper bound for safe commitment = 13 days)*.

---

### Exercise 5 (Intermediate): Critical Path & Float
A project has two parallel paths:
- Path 1: `A (4d) → B (7d) → D (3d)`
- Path 2: `A (4d) → C (5d) → D (3d)`
What is the critical path, project duration, and float of Task `C`?

**Solution:**
- Path 1 length = `4 + 7 + 3 = 14 days`.
- Path 2 length = `4 + 5 + 3 = 12 days`.
- **Critical Path:** **`A → B → D` (14 days)**.
- **Float of Task `C`:** `14 - 12 = 2 days`.

---

### Exercise 6 (Intermediate): Basic EVM Diagnosis
A project has `BAC = $80,000`, `PV = $40,000`, `EV = $44,000`, and `AC = $50,000`. Compute `CV`, `SV`, `CPI`, and `SPI`, and state the project status in one sentence.

**Solution:**
- `CV = EV - AC = 44,000 - 50,000 = -$6,000` *(over budget)*
- `SV = EV - PV = 44,000 - 40,000 = +$4,000` *(ahead of schedule)*
- `CPI = 44,000 / 50,000 = 0.88`
- `SPI = 44,000 / 40,000 = 1.10`
- **Diagnosis:** The project is **ahead of schedule** (`SPI = 1.10`), but **over budget** (`CPI = 0.88`)—likely due to overtime, expedited vendors, or higher-cost resources.

---

### Exercise 7 (Intermediate): Sprint Capacity Calculation
A 5-developer team has a 10-day sprint. One developer takes 4 days PTO, and the team averages 32 points at full capacity (50 dev-days). How many story points should they commit to?

**Solution:**
- Available capacity = `50 - 4 = 46 dev-days` = `92%` of normal capacity.
- Adjusted commitment ≈ `32 × 0.92 = 29.4` → commit to **~29 story points** (round down conservatively to protect quality).

---

### Exercise 8 (Advanced): EVM Forecasting (`EAC`, `VAC`, `TCPI`)
Using Exercise 6 (`BAC = $80,000`, `EV = $44,000`, `AC = $50,000`, `CPI = 0.88`), compute `EAC`, `VAC`, and `TCPI` (to hit original `BAC`).

**Solution:**
- `EAC = BAC / CPI = 80,000 / 0.88 = $90,909`
- `VAC = BAC - EAC = 80,000 - 90,909 = -$10,909` *(projected overrun)*
- `TCPI = (BAC - EV) / (BAC - AC) = 36,000 / 30,000 = 1.20` *(must earn \$1.20 of value for every remaining \$1.00 spent to hit original \$80k budget—challenging without de-scoping!).*

---

### Exercise 9 (Advanced): Choosing the Right Contract
You are hiring an external agency for two separate scopes:
(a) Redesigning a fixed 12-page marketing brochure website with finalized copy.
(b) Running a 6-week R&D discovery prototype for an unproven AI feature.
Which contract fits each scope?

**Solution:**
- **(a) Firm Fixed Price (FFP):** Scope is fully defined and stable, shifting execution-overrun risk to the vendor.
- **(b) Time & Materials (T&M) with a Not-to-Exceed (NTE) cap:** Requirements will evolve weekly based on prototype learning; an NTE cap protects your maximum budget while preserving flexibility.

---

### Exercise 10 (Advanced): Quantitative Risk Reserve (`EMV`)
Your launch faces two independent risks:
- Risk 1: 40% chance of a \$25,000 compliance rework cost.
- Risk 2: 10% chance of a \$100,000 vendor delay penalty.
What is the total expected contingency reserve (`EMV`)?

**Solution:**
- Risk 1 EMV = `0.40 × $25,000 = $10,000`
- Risk 2 EMV = `0.10 × $100,000 = $10,000`
- **Total Expected Contingency Reserve:** `$10,000 + $10,000 = $20,000`. *(Note: keep separate **management reserve** for unknown-unknowns.)*

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### 10 Common Beginner Mistakes (And How to Avoid Them)
1. **Starting execution without a signed Charter or Definition of Done.** Agree on scope, success metrics, and authority on Day 1.
2. **Confusing "output" with "outcome."** Shipping 40 features means nothing if customer conversion doesn't improve.
3. **Saying "yes" to every stakeholder request privately.** Protect the team with visible trade-offs and a prioritized backlog.
4. **Hiding Red status ("Watermelon Reporting").** Bad news does not age like wine—escalate early with 2–3 recovery options.
5. **Treating estimates as promises.** Single-point guesses fail constantly; use ranges, PERT, or P85 Monte Carlo forecasts.
6. **Comparing Story Point velocity across different teams.** Velocity is a *local calibration tool*, not a performance scoreboard.
7. **Forgetting the people side (ADKAR).** Technical launch day is the *beginning* of adoption, not the end.
8. **Assigning two `A`s in a RACI matrix.** Always keep exactly one Accountable owner per decision.
9. **Tracking only spend (`AC`) without Earned Value (`EV`).** Always compare cost against *completed work*.
10. **Skipping the Lessons Learned / Retrospective.** Without closing the feedback loop, teams repeat the exact same mistakes on the next project.

### Self-Assessment Mastery Checklist

Check off each capability as you can execute it confidently *without notes*:

**Level 1 — Beginner**
- [ ] Explain Project vs Operations vs Program vs Portfolio and the Iron Triangle trade-offs.
- [ ] Write a crisp one-page Project Snapshot identifying Fixed vs Flexible constraints.

**Level 2 — Core Foundations**
- [ ] Walk through all 5 project lifecycle phases and author a complete Project Charter.
- [ ] Build a deliverable-oriented **100%-rule WBS**.
- [ ] Choose correctly between Waterfall, Scrum, Kanban, and Hybrid—and write a realistic 2-week Sprint Plan.

**Level 3 — Intermediate Builder**
- [ ] Run Planning Poker, calculate **PERT** (`E`, `SD`), and perform a **CPM** forward/backward pass with Float.
- [ ] Build a **Power/Interest Grid**, a valid **RACI** (exactly 1 `A` per row), and maintain a weekly **RAID Log**.
- [ ] Compute and interpret `CV`, `SV`, `CPI`, and `SPI`, and pick the right Agile chart (Burn-Up vs Burn-Down).

**Level 4 — Advanced Mastery**
- [ ] Compare **SAFe, LeSS, and Nexus** and recommend the lightest framework that fits org scale.
- [ ] Forecast project recovery using **`EAC`, `ETC`, `VAC`, and `TCPI`**, and negotiate **FFP vs T&M (NTE) + SLAs**.
- [ ] Quantify contingency reserves with **EMV** and explain **P50 vs P85 Monte Carlo** forecasts.
- [ ] Build an **ADKAR/Kotter** adoption plan, a crisp 1-slide **RAG Board Report**, and an **AI-project governance** checklist.

> **Next Step:** Take one live project you are part of this week and build its **1-page Charter + RAID Log + RACI Matrix**—you will immediately feel the difference in clarity across the entire team!

---

## Appendix A: Ready-to-Use Project Management Templates

Copy and paste these templates straight into Notion, Confluence, Google Docs, or your repository's `docs/pm/` folder. Every field exists for a practical reason—remove nothing until you know why it is there.

### A.1 Formal Change Request Form (Anti-Scope-Creep Shield)

Use this whenever a stakeholder asks for scope, budget, or deadline changes after the baseline is approved.

```markdown
# Change Request — CR-[000]
- **Project Name:**
- **Requested By / Date:**
- **Change Title:**
- **Current Baseline:** (What was originally agreed?)
- **Proposed Change:** (What is being added, removed, or modified?)
- **Business Justification:** (Why now? What value or risk reduction does it bring?)

## Impact Analysis
- **Scope Impact:** [ ] None  [ ] Minor  [ ] Major — Details:
- **Schedule Impact:** +___ days / weeks (Does it touch the Critical Path? Y/N)
- **Cost Impact:** +/- $___ (Contingency draw or new budget?)
- **Quality / Risk Impact:** (New risks or testing required?)
- **Alternatives Considered:** (e.g., defer to Phase 2, swap out equal-effort item)

## Decision
- [ ] Approved   [ ] Deferred to Backlog / Phase 2   [ ] Rejected
- **Approver (Sponsor / CCB):** ___________________   **Date:** __________
```

### A.2 Stakeholder Communication Plan Matrix

Good communication means sending *the right signal at the right cadence*—never flooding executives with daily standup notes or starving engineers of context.

| Stakeholder Group | Information Needed | Channel | Cadence | Owner | Goal / Action Expected |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Executive Sponsor | RAG status, budget/CPI, top risks, decisions | 1-slide email + 20-min sync | Bi-weekly | PM | Unblock escalations & approve CRs |
| Core Delivery Team | Sprint Goal, blockers, priorities, demos | Standup + Slack + Board | Daily | SM / PM | Collaborate & deliver Sprint Goal |
| Legal / Security / Compliance | Data flows, scope changes, audit timelines | Ticket + focused review | Monthly / Gate | PM + Tech Lead | Timely sign-off before GA |
| Customer Support & Sales | Release notes, FAQs, known limitations | Loom demo + wiki page | Pre-launch & GA | PO | Ready to answer customer questions |
| End Users | What changed & how to benefit | In-app banner + email | Launch milestones | Product Mktg | Smooth feature adoption |

### A.3 Probability × Impact Risk Matrix (5×5 Scoring Guide)

Use this rubric so your whole team scores risks consistently instead of arguing over "High" vs "Medium".

| Score | Label | Probability Guide | Cost Impact Guide | Schedule Impact Guide |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Very Low | < 10% chance | < \$2,000 | < 2 days |
| **2** | Low | 10–25% | \$2k – \$10k | 2–5 days |
| **3** | Medium | 26–50% | \$10k – \$30k | 1–2 weeks |
| **4** | High | 51–75% | \$30k – \$75k | 2–4 weeks |
| **5** | Very High | > 75% | > \$75,000 | > 4 weeks |

**Action Thresholds (`P × I`):**
- **15–25 (Critical / Red):** Immediate mitigation plan, named executive owner, reviewed weekly.
- **8–14 (Moderate / Amber):** Active mitigation & contingency plan, reviewed bi-weekly.
- **1–7 (Low / Green):** Watchlist only; accept unless conditions change.

### A.4 Blameless Lessons Learned / Post-Mortem Template

Run this within **1–2 weeks of project close** (or within 48 hours of a major outage/miss). Focus on *systems and processes*, never blaming individuals.

```markdown
# Lessons Learned — [Project Name]
- **Date / Facilitator:**
- **Original Baseline vs Actuals:**
  - Schedule: Planned [Date] vs Actual [Date] (Variance: ___)
  - Budget: BAC [$___] vs Final AC [$___] (CPI: ___)
  - Key Business Metric: Target [___] vs Achieved [___]

## 1. What Went Well (Keep Doing)
- (Specific practice + evidence of why it helped)

## 2. What Did Not Go Well (Stop / Change)
- (Root cause, NOT surface symptom or person's name)

## 3. Surprises & Unplanned Risks
- (What caught us off guard? Would better assumptions/testing have surfaced it?)

## 4. Concrete Action Items for Future Projects
| Action | Owner | Due Date | Verification |
| :--- | :--- | :--- | :--- |
| Example: Add PCI gate checklist to Charter template | PM Lead | Next sprint | Template merged |
```

### A.5 Three Favorite Sprint Retrospective Formats

Rotate formats every few sprints so retrospectives never feel stale:
1. **Start / Stop / Continue:** Classic, fast, great for brand-new teams.
2. **4Ls (Liked, Learned, Lacked, Longed For):** Surfaces missing tools, unclear vision, and learning wins.
3. **Sailboat Exercise:** Draw a boat (the team), **Wind** (what pushes us forward), **Anchors** (what slows us down), **Rocks** (risks ahead), and **Island** (the goal).

---

## Appendix B: Complete Project Management Formula Cheat Sheet

Keep this single-page math reference handy for real projects and certification prep.

| Concept | Formula | How to Interpret |
| :--- | :--- | :--- |
| **PERT Expected (`E`)** | $(O + 4M + P) / 6$ | Weighted average duration favoring Most Likely |
| **PERT Std. Dev. (`SD`)** | $(P - O) / 6$ | Spread/uncertainty; `E ± 2 SD` ≈ 95% confidence |
| **Task Float (Slack)** | $LS - ES$ (or $LF - EF$) | `0` = Critical Path task (cannot slip!) |
| **Cost Variance (`CV`)** | $EV - AC$ | Positive = under budget; Negative = over budget |
| **Schedule Variance (`SV`)** | $EV - PV$ | Positive = ahead; Negative = behind |
| **Cost Perf. Index (`CPI`)** | $EV / AC$ | `≥ 1.0` efficient; `< 1.0` overspending |
| **Schedule Perf. Index (`SPI`)** | $EV / PV$ | `≥ 1.0` on/ahead; `< 1.0` behind schedule |
| **EAC (typical CPI)** | $BAC / CPI$ | Projected total cost if current trend holds |
| **ETC** | $EAC - AC$ | Remaining money needed to finish |
| **VAC** | $BAC - EAC$ | Projected final surplus (+) or overrun (-) |
| **TCPI (for `BAC`)** | $(BAC - EV) / (BAC - AC)$ | Future CPI required to hit original budget |
| **EMV** | $\text{Probability} \times \text{Impact}$ | Expected financial value of a risk or opportunity |
| **Communication Channels** | $n(n - 1) / 2$ | Why big teams slow down (5 ppl = 10; 14 ppl = 91!) |
| **Net Present Value (`NPV`)** | $\sum \frac{\text{Cash Flow}_t}{(1+r)^t} - \text{Cost}$ | Pick projects with highest positive NPV |
| **ROI** | $(\text{Benefit} - \text{Cost}) / \text{Cost}$ | Percentage return on project investment |

### Quick Memory Tips for Meetings & Exams
- **Communication Channels explosion:** Going from 6 to 12 people **doesn't double** communication overhead—it jumps from `15` to `66` channels (more than **4×**)! That is why small cross-functional pods beat giant committees.
- **Crashing vs Fast-Tracking:**
  - **Crashing** = add money/people to Critical Path tasks → **increases Cost**.
  - **Fast-Tracking** = run sequential tasks in parallel → **increases Risk & Rework**.
- **EV Always Comes First:** Every core variance and index formula starts with **`EV`**.
- **Gold Plating ≠ Great Service:** Adding unrequested extra features without approval wastes budget and introduces untested bugs—always delight stakeholders through *quality and predictability*, not secret scope creep.
- **First Question When a Project Turns Amber/Red:** *"What is the smallest scope cut, dependency fix, or budget decision that gets us back to Green with high confidence?"*

---

## Appendix C: Real-World Career & Certification Roadmap

| Experience Stage | Practical Focus | Helpful Credentials (Optional) |
| :--- | :--- | :--- |
| **0–1 Years (Coordinator / Junior PM)** | Meeting hygiene, RAID Logs, Jira/Linear hygiene, crisp status notes | Google PM Certificate, **CAPM**, **PSM I** |
| **2–4 Years (PM / Scrum Master / Delivery Lead)** | End-to-end ownership, stakeholder negotiation, EVM/CPM, cross-team dependencies | **PMP**, **PMI-ACP**, **PSPO I** |
| **5+ Years (Program / Portfolio / Head of Delivery)** | Multi-team scaling, vendor contracts, executive steering, AI & risk governance | **PgMP**, **PfMP**, SAFe SPC (if enterprise) |

> **Final Word:** Certifications open doors, but **calm clarity under ambiguity** builds a career. Ship small wins early, tell the truth with data, treat stakeholders as partners, and protect your team's focus—and every project you touch will feel noticeably lighter and more predictable.

---

## Appendix D: Extended Worked Lab — 8-Task CPM Network & Recovery Compression

Let's walk through a realistic product-release schedule from raw task table to **recovery decision**.

### Step 1 — Raw Activity List & Dependencies

| Task | Deliverable | Duration | Predecessor(s) | Cost to Crash 1 Day |
| :---: | :--- | :---: | :---: | :---: |
| A | Kickoff & Charter Sign-off | 2d | — | — |
| B | UX Wireframes & Prototype | 4d | A | \$1,200 |
| C | Backend Database & API | 6d | A | \$2,000 |
| D | Legal Privacy Review | 3d | A | \$800 |
| E | Frontend Integration | 5d | B, C | \$1,500 |
| F | Security & Load Testing | 3d | E | \$1,800 |
| G | Support Docs & Runbooks | 4d | B | \$600 |
| H | Phased GA Release | 2d | D, F, G | — |

### Step 2 — Forward & Backward Pass Table

| Task | Dur | ES | EF | LS | LF | Float (`LS-ES`) | Critical? |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | 2 | 0 | 2 | 0 | 2 | **0** | **YES** |
| B | 4 | 2 | 6 | 4 | 8 | 2 | No |
| C | 6 | 2 | 8 | 2 | 8 | **0** | **YES** |
| D | 3 | 2 | 5 | 13 | 16 | 11 | No |
| E | 5 | 8 | 13 | 8 | 13 | **0** | **YES** |
| F | 3 | 13 | 16 | 13 | 16 | **0** | **YES** |
| G | 4 | 6 | 10 | 12 | 16 | 6 | No |
| H | 2 | 16 | 18 | 16 | 18 | **0** | **YES** |

- **Critical Path:** **`A → C → E → F → H` = 18 days**.
- Notice why `ES(E) = max(EF(B), EF(C)) = max(6, 8) = 8`.
- Notice why `ES(H) = max(EF(D), EF(F), EF(G)) = max(5, 16, 10) = 16`.

### Step 3 — Recovering 2 Days at Lowest Cost (Smart Crashing)

Suppose the CEO moves the hard trade-show launch from **Day 18 → Day 16** (need to save **2 days**).

1. **Rule:** *Only crash tasks on the **Critical Path*** (crashing `D` or `G` saves zero days!).
2. Compare cost per day saved on critical tasks `C`, `E`, and `F`:
   - `E` (Frontend Integration): **\$1,500/day** ← *Cheapest!*
   - `F` (Security & Load Testing): \$1,800/day
   - `C` (Backend DB & API): \$2,000/day
3. **Crash Day 1:** Crash `E` by 1 day (\$1,500). Total duration drops `18 → 17 days`. Critical path is still `A → C → E → F → H`.
4. **Crash Day 2:** Crash `E` by 1 more day (\$1,500). Total duration drops `17 → 16 days`.
   - **Check parallel paths!** `A → B → E → F → H` was `16` days (`18 - 2`), now `14` days—still safe!
   - **Total minimum recovery cost:** **\$3,000** (cheaper than blindly adding overtime across every team!).

### Key Takeaway
Professional project managers never panic and throw money at every task when a deadline tightens. They map the **Critical Path**, check **parallel paths** after each day compressed, and fund the **cheapest critical-path day saved first**.
