# Engineering Manager: The Complete Zero-to-Hero Learning Course

## Course Overview

An Engineering Manager (EM) is accountable for a team's outcomes: what gets built, how well, how fast, and whether the people building it grow or burn out. The classic beginner mistake is treating management as "senior engineer plus meetings." It is a different craft. As an engineer, your output is your code. As a manager, your output is your team's output — multiplied by clarity, or divided by confusion. Analogy: a player-coach who keeps taking every shot eventually has a team that cannot score without them. The EM's job is to build a team that scores when the manager is on leave.

This guide goes from zero to advanced: 1:1s, feedback, planning, delivery, hiring, performance, conflict, strategy, and managing up. It is written for engineers considering or newly in the role, including hands-on leads of small teams — for example, leading a team of 12 while staying close to architecture and clients. Use placeholders like `[X]%` for metrics you have not verified; never invent team sizes, results, or experience.

## Learning Objectives

By the end you will be able to: run 1:1s that surface problems early; give feedback that changes behaviour without damaging trust; plan quarters and sprints with honest capacity; run delivery rituals that produce signal, not theatre; hire and onboard well; handle underperformance fairly and early; resolve conflict; communicate strategy and trade-offs upward; and measure team health without gaming metrics.

## 10-Week Study Timeline

| Week | Focus | Output |
|---|---|---|
| 1 | Role shift, mindset | Personal management philosophy, one page |
| 2 | 1:1s and feedback | Recorded practice feedback conversation |
| 3 | Planning and estimation | Capacity plan for a sample quarter |
| 4 | Delivery rituals and metrics | Ritual audit of a real or sample team |
| 5 | Hiring and onboarding | Interview loop + 30-60-90 onboarding plan |
| 6 | Performance and difficult conversations | Written feedback examples |
| 7 | Conflict, strategy, managing up | Stakeholder communication plan |
| 8 | Mini-projects | Three project write-ups |
| 9 | Exercises with solutions | Scored answers |
| 10 | Checklist and mock interview | Self-assessment + story bank |

## Table of Contents

- Module 1: Absolute Beginner
- Module 2: Core Foundations
- Module 3: Intermediate Builder
- Module 4: Advanced Mastery
- Module 5: Three Mini-Projects
- Module 6: Ten Practice Exercises with Solutions
- Module 7: Common Beginner Mistakes & Mastery Checklist

# Module 1: Absolute Beginner

## 1.1 What an Engineering Manager Actually Owns

Four accountabilities. **People:** hiring, growth, feedback, retention, team health. **Delivery:** planning, prioritization support, unblocking, predictable shipping. **Technical direction:** architecture quality, technical debt balance, build-versus-buy input — usually with senior engineers, not instead of them. **Communication:** translating between team, product, leadership, and clients; making status, risk, and trade-offs visible early.

What an EM does not own: writing the critical-path code personally, being the smartest person in every design review, or absorbing every escalation. If the team cannot ship during your two-week leave, that is not dedication; it is a design flaw in how you manage.

## 1.2 The Player-to-Coach Shift

Engineers are rewarded for personal output and certainty. Managers are rewarded for team output and for making good decisions with incomplete information. Three shifts hurt most. First, your calendar fills with other people's priorities; you must defend thinking time like a production system defends capacity. Second, feedback about your work arrives slowly and indirectly — a quarter later, in retention numbers and delivery predictability. Third, you must let people do work differently from how you would, as long as outcomes and quality hold. Correcting every approach teaches the team to wait for you.

Hands-on managers — common in small companies and client-facing teams — walk a narrower line: stay technical enough to review architecture and unblock hard problems, but never become the bottleneck on the critical path. Rule of thumb: code on prototypes, tools, and reviews; not on the feature the release depends on.

## 1.3 Vocabulary You Must Own

- **1:1:** recurring private meeting with each report; their agenda first, yours second.
- **Capacity:** real available engineering time after meetings, support, leave, and on-call.
- **Velocity/throughput:** work completed per period; useful for forecasting, dangerous as a target.
- **Tech debt:** future cost borrowed for present speed; managed like financial debt, with interest.
- **Blast radius:** how much breaks when a change or decision goes wrong.
- **Psychological safety:** team belief that speaking up — questions, mistakes, dissent — will not be punished.
- **Managing up:** giving your manager clarity, options, and early warnings so they can help you.
- **Bus factor:** how many people can disappear before the project stalls; raise it deliberately.

## 1.4 Your First Week as a Manager

Meet every report 1:1 and ask three questions: What is working? What is frustrating? What would you change if you had my job for a month? Listen; do not promise fixes on the spot. Meet your product and design partners and learn their goals and pressures. Read the last quarter's plans and incident reports. Ship nothing organizational in week one — no new rituals, no re-org — until you understand why things are as they are. Announce how you will work: 1:1 cadence, how decisions get made, how to reach you, what you will never do (surprise feedback in reviews, public blame). Predictability is the first gift a new manager can give.

# Module 2: Core Foundations

## 2.1 One-on-Ones That Work

Weekly or fortnightly, 30 minutes, never casually cancelled — cancelling tells people they rank below whatever replaced them. Structure: their topics first (career, frustrations, ideas), then project check-in, then your feedback and context. Keep a shared running note; review last time's actions. Questions that surface truth: "What is the most annoying part of your week?" "Where are you blocked that I cannot see?" "What feedback do you have for me?" If every 1:1 is only status, you are wasting the one private channel where early warnings live. Status belongs in writing; 1:1s are for humans.

## 2.2 Feedback: Specific, Timely, Kind, Clear

Use situation–behaviour–impact: "In yesterday's design review (situation), you interrupted Priya twice before she finished (behaviour); she stopped offering the alternative she had prepared, and we lost that option (impact)." Then invite their view, agree the change, and follow up. Praise with the same specificity in public; correct in private, soon, and about behaviour — never identity ("you are careless" teaches nothing; "the migration had no rollback step" teaches everything). Feedback delayed to review season is not feedback; it is an ambush.

## 2.3 Planning With Honest Capacity

Capacity math example: 6 engineers × 10 working days = 60 engineer-days. Subtract meetings and rituals (~15%), support/on-call (~10%), leave and holidays, and a buffer for the unknown (~15%). Realistic feature capacity might be 35–40 days. Plans that ignore this arithmetic are fiction with dates. Estimate in ranges, track forecast accuracy, and communicate confidence: "We will ship the core flow by the 20th with high confidence; the reporting add-on is at risk and here is the trade-off." Leaders trust managers whose forecasts include uncertainty and early warnings far more than managers who are confidently wrong.

Prioritization support: your job is to make trade-offs visible — feature versus debt versus reliability — with costs in the same currency (engineer-weeks, risk, customer impact), then let product leadership decide with full information. Never silently absorb an impossible plan; silent absorption converts a planning problem into a burnout problem.

## 2.4 Delivery Rituals Without Theatre

- **Standup (15 min):** blockers and coordination, not status performance. If it runs long, it is a meeting in disguise.
- **Planning:** commit to a goal and a forecast, not a fantasy list.
- **Review/demo:** show working software to stakeholders; collect decisions, not applause.
- **Retrospective:** one or two owned improvements per cycle, tracked to completion. Retros whose actions never happen teach cynicism.
- **Incident review:** blameless, timeline-based, action items with owners and dates.

Audit every ritual quarterly: what decision or unblock did it produce this month? Rituals that produce neither get shortened or deleted.

## 2.5 Technical Leadership Without Bottlenecking

Set guardrails, not handcuffs: architecture decision records for significant choices, design reviews for high-blast-radius work, coding standards enforced by tooling where possible, and a visible tech-debt register with interest payments scheduled (for example, a fixed slice of capacity each sprint). Delegate design ownership to senior engineers and review their reasoning, not their typing. Your technical credibility comes from asking the question that prevents the outage — failure modes, data migration, rollback, observability — not from winning arguments about frameworks.

# Module 3: Intermediate Builder

## 3.1 Hiring Well

Define the role by outcomes for the first year, then design interviews that test those outcomes: a work-sample or coding exercise resembling real work, a design discussion, a collaboration/behavioural round, and a values/communication check. Score against a rubric written before interviews begin; debrief with evidence, not vibes. Sell honestly: candidates who join under false pretences leave within a year and cost more than an empty seat. Track funnel metrics — pass-through rates, time-to-fill, offer-accept rate — to find where your process leaks.

## 3.2 Onboarding: The First 90 Days

Week one: access, environment, a buddy, a small real task shipped to production. Month one: own a small feature end to end, meet every stakeholder, learn the incident history. Month two to three: own a meaningful project, present in a review, propose one improvement. Write this as a 30-60-90 plan with the new hire, check it in 1:1s, and treat slow onboarding as a system bug, not a people bug. Time-to-first-PR and time-to-independent-work are metrics worth watching.

## 3.3 Performance Management Without Surprises

Set expectations in writing at the start of the cycle: outcomes, behaviours, growth areas. Give feedback continuously so the formal review contains no new information. For underperformance: name it early and specifically, agree support (mentoring, scope adjustment, training), set a clear improvement window with measurable checkpoints, and document factually. Avoid the two failure modes — the kind manager who says nothing until termination feels sudden, and the harsh manager whose team hides problems. Fair process protects the person, the team, and you.

## 3.4 Conflict and Difficult Conversations

Most team conflict is misaligned incentives, unclear ownership, or scarce resources wearing personal masks. Diagnose before mediating: What does each side want? What do they fear? What decision right is unclear? Then bring people together with facts, agree the decision process, and close with written ownership. With individuals, separate intent from impact, listen fully before responding, and end with concrete next steps and a follow-up date. Unaddressed conflict does not fade; it compounds and recruits bystanders.

## 3.5 Metrics That Help (and Those That Harm)

Useful team metrics: delivery predictability (forecast versus actual), lead time, change failure rate, incident count and time-to-restore, escaped defects, retention, and a lightweight team-health survey. Harmful metrics: lines of code, individual velocity rankings, hours online, story points as a target. Goodhart's law applies: when a measure becomes a target, it stops measuring. Use metrics as questions ("lead time doubled — what changed?"), never as verdicts on individuals.

# Module 4: Advanced Mastery

## 4.1 Strategy and Roadmaps

A roadmap is a sequence of bets, not a promise list. Connect team work to company outcomes in one sentence each: "This quarter we reduce onboarding time because activation is the company's bottleneck." Use now/next/later horizons to separate commitment from exploration. Revisit quarterly with evidence: which bets paid off, which assumptions died, what changes. Teams execute better when they understand why, and they push back better too — informed pushback is a feature, catching bad plans while they are still cheap.

## 4.2 Managing Up and Across

Your manager needs: early warnings, options with costs, and no surprises in front of their peers. Bring problems with a proposed solution and a clear ask. Across teams, invest in relationships before you need favours: understand peer teams' roadmaps, honour dependencies you create, and negotiate with data about customer impact rather than internal politics. When priorities collide, escalate the trade-off, not the people: "Both cannot land in March; here is what each delay costs; we need a decision by Friday."

## 4.3 Organizational Design and Scaling

As teams grow, structure becomes strategy: team boundaries should follow product/domain boundaries so most work needs no cross-team coordination. Watch span of control (roughly 5–9 reports for most EMs), meeting load, and decision latency. Split teams by mission, not by technology layer, where possible. Every re-org costs a quarter of velocity; spend that currency rarely and explain the why until you are bored of hearing yourself — the team is hearing it for the first time.

## 4.4 Culture, Safety, and Retention

Culture is what gets rewarded, tolerated, and repeated — not what is written on a wall. Model the behaviours: admit your mistakes first, credit publicly, blame processes before people, protect focus time, and enforce sustainable pace during crunch by cutting scope rather than silently spending people's health. Retention is built from growth, fair pay, good work, and a manager who notices. Exit interviews tell you why people left; stay interviews — "what keeps you here, what might make you leave?" — tell you in time to act.

## 4.5 Your Own Growth and Sustainability

Managers need feedback too: ask your team, your peers, and your manager, specifically and regularly. Keep a decision journal — decision, reasoning, expected outcome, actual outcome — and review it quarterly; it is the fastest honest teacher available. Protect your own energy with the same capacity math you apply to the team. A burned-out manager makes short-term decisions and spreads anxiety; sustainability is a professional duty, not a perk.

# Module 5: Three Mini-Projects

## Project 1: Ritual and Capacity Audit (1 week)

Take a real or sample team. List every recurring meeting with attendees and hours per week. Compute honest capacity for a two-week sprint using the arithmetic in Module 2. Deliver: a one-page audit naming rituals to keep, shorten, or delete, and a capacity-based forecast for a sample backlog. Success: you can defend every number and every deletion.

## Project 2: Feedback and 1:1 Practice (2 weeks)

Write five feedback examples using situation–behaviour–impact: two praise, two correction, one difficult (missed commitment). Role-play one correction conversation with a peer and record it; score yourself on specificity, listening ratio, and agreed next step. Run a mock 1:1 where the other person brings a hidden frustration; your job is to surface it with questions, not solutions. Success: the other person says they felt heard and knows exactly what happens next.

## Project 3: Quarter Plan With Trade-Offs (1 week)

Given a sample team of six and three competing initiatives (feature, reliability, tech debt), produce a quarter plan: capacity math, sequenced bets, risks, metrics, and a one-page stakeholder update including what will not be done and why. Success: a reader can see the trade-offs, the forecast confidence, and the decision you need from leadership.

# Module 6: Ten Practice Exercises with Solutions

**Exercise 1.** A strong engineer is consistently late with estimates but quality is excellent. First move?
*Solution:* Explore in 1:1 before judging: estimation skill, hidden scope, perfectionism, interruptions? Agree smaller slices, range estimates, and mid-point check-ins. Treat it as a forecasting system to improve, not a character flaw.

**Exercise 2.** Leadership adds a major feature mid-quarter without removing anything. Respond.
*Solution:* Show capacity math and options: delay X, cut Y, add people (with ramp cost), or accept quality/reliability risk — each priced. Get the decision in writing. Never silently absorb.

**Exercise 3.** Two senior engineers publicly disagree on architecture. Your role?
*Solution:* Ensure the decision process is clear: criteria, prototype or data if needed, decision owner, deadline. Let them debate substance vigorously; intervene on behaviour, not opinion. Record the decision and revisit trigger.

**Exercise 4.** A report tells you in a 1:1 they are interviewing elsewhere. React.
*Solution:* Thank them for honesty, ask what is driving it, explore what could change, do not guilt or counter-offer on the spot. Begin quiet succession planning for their critical knowledge regardless of outcome.

**Exercise 5.** Sprint commitments keep missing by 30%. Diagnose.
*Solution:* Check capacity arithmetic (meetings, support, leave), estimation bias, scope creep mid-sprint, and dependency waits. Fix the system: honest capacity, smaller stories, explicit buffer. Do not demand "more commitment."

**Exercise 6.** You must give hard feedback to someone who cries. Approach?
*Solution:* Stay kind and clear; pause, offer water/time, do not retract the message to end discomfort. Separate support from standards: "I believe you can meet this bar, here is the support, here is the timeline." Follow up next day.

**Exercise 7.** A stakeholder bypasses you and assigns work directly to your engineers. Fix?
*Solution:* Address privately with the stakeholder: agree one intake path and why (prioritization visibility). Shield the team meanwhile; teach engineers a polite redirect: "Please route via our board so it gets prioritized fairly."

**Exercise 8.** Your best engineer wants to become a manager; no role exists. Options?
*Solution:* Honest timeline, growth assignments now (tech lead a project, mentor, run a ritual), visibility with leadership, and a development plan. Do not invent a title to retain; broken promises lose people faster.

**Exercise 9.** Incident at 2 a.m.; the on-call engineer is exhausted and it is the third this month. Manager actions?
*Solution:* During: ensure rotation/support, communicate status upward, protect the responder. After: blameless review, fix root causes, rebalance on-call load, compensate time off. Repeated pages are a system design problem.

**Exercise 10.** Write a status update for a slipping project.
*Solution:* "Goal: launch checkout v2. Status: at risk. Done: payment flow, fraud checks. Slipping: tax integration, vendor delay of ~2 weeks. Impact: launch moves from 10th to ~24th unless we cut multi-currency (saves 1 week) or accept manual tax fallback. Recommendation: cut multi-currency to phase two. Decision needed by Friday (owner: Product)."

# Module 7: Common Beginner Mistakes & Mastery Checklist

## Top 12 Common Beginner Mistakes

1. Staying the hero coder; becoming the team's bottleneck.
2. Cancelling 1:1s whenever delivery pressure rises.
3. Saving feedback for review season.
4. Planning with fantasy capacity and no buffer.
5. Silently absorbing impossible scope instead of pricing trade-offs.
6. Running rituals that produce no decisions or unblocks.
7. Hiring by gut feel without a rubric or work sample.
8. Treating onboarding as the new hire's private problem.
9. Avoiding underperformance conversations until they become crises.
10. Using metrics as individual verdicts or targets to game.
11. Surprising your own manager in front of leadership.
12. Neglecting your own feedback, growth, and sustainability.

## Self-Assessment Mastery Checklist

- [ ] My 1:1s surface problems before they become escalations.
- [ ] I give specific feedback within days, praise publicly, correct privately.
- [ ] My plans show honest capacity math and forecast confidence.
- [ ] Every ritual I run produces decisions or unblocks.
- [ ] I hire against a written rubric with work samples.
- [ ] New hires ship in week one and have a 30-60-90 plan.
- [ ] Performance reviews contain no surprises.
- [ ] I address conflict by diagnosing incentives and ownership.
- [ ] I use metrics as questions, never individual targets.
- [ ] Leadership hears risks from me first, with options priced.
- [ ] My team can ship during my leave.
- [ ] I keep a decision journal and seek feedback on myself.

## What to Do Next

Run Project 1 on your current or a sample team this week. Then practise one feedback conversation and one capacity-based plan. Management compounds like interest: small weekly improvements in clarity, feedback, and forecasting produce teams that deliver predictably and people who stay and grow. That is the whole craft — and it is learnable, one honest week at a time.

## Appendix: Interview Readiness and Story Bank

EM interviews test judgement through stories. Prepare six: a delivery you rescued or re-planned, a hard feedback conversation, a conflict you resolved, a hire you are proud of, a technical trade-off you owned, and a failure you learned from. Structure each as situation, your specific actions, result with honest numbers or placeholders, and what changed afterwards. Expect probes on team size, your exact role versus the team's, and metrics — answer precisely; for example, leading a team of 12 while staying hands-on with architecture and clients is a clear, defensible claim, while inflated numbers collapse under one follow-up. Also prepare your management philosophy in five sentences: how you run 1:1s, give feedback, plan, and measure health. Close by asking about the team's current pain, the manager's expectations at 90 days, and how success is measured. Those questions show you already think like the person they are hiring.

## Appendix B: Scripts, Templates & Deep Dives

### The Stay Interview (30 minutes, twice a year)

Ask each report: What do you look forward to when you start work? What are you learning here, and what do you want to learn next? What would make your job better this quarter? When did you last think about leaving, and what triggered it? What can I do more or less of as your manager? Listen without defending. Act on one item per person within a month and report back; a stay interview with no visible follow-up teaches people to stop answering honestly. Retention work done here costs an afternoon; replacement hiring costs a quarter.

### Delegation Ladder

Delegate in stages as trust and skill grow: (1) research and recommend, I decide; (2) decide and inform me before acting; (3) act and inform me after; (4) act fully, we review outcomes together. Name the stage explicitly for each responsibility — most delegation failures are really ambiguity failures, where the manager thinks stage 3 and the engineer fears stage 1. Move people up the ladder deliberately; it is how senior engineers and future managers are made, and how your own calendar gets reclaimed for work only you can do.

### Running a Blameless Incident Review

Within a few days of a significant incident, gather responders and stakeholders. Build the timeline from logs and chat, minute by minute, before discussing causes. Ask: what did the system make easy, what did it make hard, where did detection lag, where did communication break? Ban "human error" as a root cause — it is a symptom of a system that allowed one action to cause that much damage. End with three to five action items, each with an owner and a date, and review them in the next team meeting until closed. Teams that review incidents this way page less often within a quarter; teams that assign blame simply stop reporting near-misses, which are free lessons.

### Capacity Planning Worked Example

Team: 6 engineers, two-week sprint, 10 working days each = 60 engineer-days. Deductions: rituals and meetings 15% (9 days), support and on-call 10% (6 days), one engineer on leave 3 days, interviews and hiring 2 days, buffer for unknowns 15% of remaining (~6 days). Honest feature capacity ≈ 34 engineer-days. If the proposed sprint backlog estimates 50 days, the plan is not ambitious; it is false. Present options: cut to 34 days of highest-value work, extend the timeline, or reduce support load by fixing the top recurring ticket. This arithmetic, shown calmly with options, is the single most credibility-building artefact a manager produces. Stakeholders may still choose overload — but now it is their informed choice with named consequences, not your silent failure.

### Career Conversations

Twice a year, separate from performance reviews, ask: Where do you want to be in two years? Which skills does that require? Which assignments here build them? What will we deliberately do this quarter? Write the plan down and revisit it. Engineers rarely leave only for money; they leave when growth stalls and nobody noticed. A manager who tracks growth as carefully as delivery keeps people through the hard quarters — and develops the senior engineers every roadmap silently depends on.

### Managing a Hands-On Team Without Becoming the Bottleneck

Many leads of small or client-facing teams still code. The discipline: choose work that is important but not on the release critical path — prototypes, internal tools, thorny investigations, reviews. Pair instead of taking over. Document decisions so knowledge spreads. If you notice tickets waiting on you, that is data: redistribute, delegate with the ladder above, or cut your coding load that week. Your scarcest resource is not your code; it is your attention across people, delivery, and stakeholders. Spend it where only you can act, and make everything else runnable by the team without you. That is the difference between a lead the team depends on and a manager who multiplies the team.

### The Manager's Weekly Rhythm

A sustainable week has a shape. Monday: review the board, the forecast, and last week's commitments; send stakeholders a short written status before they ask. Tuesday to Thursday: 1:1s, design reviews, unblocking, and one protected block for thinking — roadmap, hiring pipeline, a difficult conversation you are preparing. Friday: retrospective actions check, feedback notes written while memory is fresh, next week's risks named, and a short self-review: What did I learn about my team? Which decision am I avoiding? Who needs recognition? What will I do differently next week? Managers who keep this rhythm rarely feel blindsided, because the rhythm forces early contact with reality: slipping forecasts, quiet frustrations, and decisions aging without owners. Protect the rhythm during crunch by shortening rituals rather than deleting the feedback and reflection that prevent the next crunch. Your calendar is your strategy made visible; if it contains no time for people, planning, or thinking, then those things are not actually your strategy, whatever you intended.

### Glossary for Quick Revision

- **Blast radius:** scope of damage when a change fails.
- **Bus factor:** people who can disappear before work stalls.
- **Capacity:** real available time after meetings, support, and leave.
- **Decision journal:** log of decisions, reasoning, and outcomes for learning.
- **Delegation ladder:** stages from recommend-to-me to act-independently.
- **Forecast confidence:** how sure a date is, stated honestly with risks.
- **Goodhart's law:** a measure turned into a target stops measuring well.
- **Psychological safety:** belief that speaking up will not be punished.
- **Stay interview:** conversation about why someone remains and might leave.
- **Tech debt:** borrowed speed repaid later with interest.

### One-Page Philosophy Template

Write yours in five sentences and revisit quarterly. Example skeleton: "My job is team outcomes and team growth, in that order on hard days. I run weekly 1:1s, give feedback within days, and keep reviews surprise-free. I plan with honest capacity and price trade-offs instead of absorbing them silently. I measure delivery, quality, and health — and treat metrics as questions. If the team cannot ship without me, I have designed my job wrong." A written philosophy turns daily decisions from mood into policy, and gives your team a fair standard to hold you to.

Revisit it after every hard quarter, update what experience taught you, and share the revision with your team openly.

Consistency here builds durable team trust.
