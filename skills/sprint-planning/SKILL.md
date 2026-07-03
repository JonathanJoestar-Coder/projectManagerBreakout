---
name: sprint-planning
description: "Allocate tasks to sprints and agents; balance workload; set milestones; monitor progress and replan"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [sprint, sprint-planning, workload-balancing, milestone, execution, monitoring]
    category: project-management
    related_skills: [task-breakdown, dependency-analysis]
---

# Sprint Planning Skill

Convert a dependency-analyzed task list into a sprint plan. Allocate work to agents, balance workload, set realistic milestones, and create monitoring gates to catch issues early.

## When This Skill Activates

Use this skill when the user:
- Asks "Which tasks should we tackle in sprint 1, 2, 3?"
- Wants to assign tasks to agents and balance the workload
- Needs milestone dates and check-in gates
- Asks "What can we launch first? When?"
- Wants to create a runway for parallel work
- Needs to replan mid-sprint based on new information
- Asks "Are we on track?" or "What's blocking progress?"

## Core Concepts

### Sprint
A **sprint** is a fixed time window (typically 1-2 weeks) in which specific tasks are completed. Sprints provide a rhythm for delivery, checkpoints, and course correction.

### Workload Balancing
**Balanced:** Agent A handles 8 days, Agent B handles 8 days, total sprint velocity used evenly.
**Imbalanced:** Agent A handles 2 days, Agent B handles 14 days. → Bottleneck on Agent B.

### Dependencies Across Sprints
Some tasks cannot start until previous sprint is done. Sprint planning must respect this.

```
Sprint 1: Database design (A, 2 days)
Sprint 2: Backend (B, 3 days, depends on Sprint 1 complete)
Sprint 3: Frontend (C, 2 days, depends on Sprint 2 complete)
```

### Milestone
A **milestone** is a gate where the team verifies progress, unblocks downstream work, or makes go/no-go decisions.

```
End of Sprint 1: "Database schema complete and reviewed by team"
Gated by: Test suite passes, stakeholder sign-off
Unlocks: All Sprint 2 backend tasks
```

## Step 1: Establish Sprint Parameters

Before allocating tasks, define:

### Sprint Duration
- **1 week:** Fast feedback, more re-planning, high overhead
- **2 weeks:** Standard balance of feedback and stability
- **3-4 weeks:** More room to absorb uncertainty, but less agility

**Recommendation:** Start with 1 week if you're uncertain about task estimates or dependencies. Move to 2 weeks once you're stable.

### Sprint Velocity
**Velocity** is how much work an agent can realistically complete per sprint.

```
If an agent has 10 working days/sprint and typical projects are 40-60% overhead
(meetings, context switching, blocking issues), useful velocity is 4-6 days.

Example:
- 10 working days/sprint
- 20% meetings/admin
- 20% context switching/interrupts
- Available for focused work: 6 days
→ Sprint velocity: 6 days
```

Ask agents: "In a 10-day sprint, how much work can you realistically complete?" (Honest answers are crucial.)

### Agent Availability
- Is Agent A available full-time, or part-time (4 days/week)?
- Does Agent B have other projects competing for time?
- Are there planned absences (vacation, training, events)?

Adjust velocity accordingly.

### Critical Path Slack
If the critical path is 8 days and your sprint is 10 days, you have 2 days of slack.

**Use this for:**
- Buffer for unexpected blockers
- Additional testing/review
- Documentation and knowledge transfer
- Not: Overloading agents beyond capacity

## Step 2: Allocate Tasks to Sprints

### Starting Point: Critical Path + Dependencies

From dependency analysis, you have:
- Critical path duration
- Tasks that block others
- Slack time
- Bottlenecks

**Example:**
```
Critical Path: A (2d) → B (3d) → D (2d) = 7 days
Non-critical: C (1d, 2d slack)
Bottleneck: B (many downstream tasks)
Sprint window: 10 days
```

### Allocation Strategy

**Strategy 1: Sequential (Safe)**
Allocate sprints strictly along critical path. No parallelization risk.

```
Sprint 1 (Days 1-10):
  - A: Task A (2 days) - Database Design
  - B: Task B (3 days) - Backend Service
  - C: Task C (1 day) - Documentation
  Velocity used: 6/10 days (conservative)

Sprint 2 (Days 11-20):
  - D: Task D (2 days) - Dashboard
  - E: Task E (1 day) - API Tests
  Velocity used: 3/10 days (underutilized)
```

**Strategy 2: Parallel (Optimal)**
Pack parallelizable tasks into the same sprint. Requires clear dependencies.

```
Sprint 1 (Days 1-10):
  - A: Task A (2 days) - Database Design
  Velocity used: 2/10 days

Sprint 2 (Days 11-20):
  - B: Task B (3 days) - Backend (depends on A)
  - C: Task C (1 day) - Frontend (depends on A, independent of B)
  - D: Task E (1 day) - API Endpoints (depends on A)
  Velocity used: 5/10 days (balanced)

Sprint 3 (Days 21-30):
  - D: Task D (2 days) - Dashboard (depends on B, C, E)
  - F: Task F (1 day) - Security Audit
  Velocity used: 3/10 days
```

**Strategy 3: Aggressive (High Risk)**
Overlap tasks where possible. Requires strong coordination.

```
Sprint 1 (Days 1-10):
  - A: Task A (2 days) - Database Design
  - B: Task B (3 days) - Backend starts with mock data on day 1.5
  Velocity used: 5/10 days
  Risk: Backend may need refactoring when schema changes

Sprint 2 (Days 11-20):
  - C: Task C (1 day) - Frontend with mock APIs
  - D: Task D (2 days) - Dashboard (depends on refined B)
  Velocity used: 3/10 days
```

### Allocation Rules

1. **Respect dependencies:** A task cannot start before its dependencies are complete.
2. **Balance workload:** Aim for velocity ≈ 60-80% of available capacity per agent.
3. **Prioritize critical path:** Critical-path tasks get earliest slots and best agents.
4. **Isolate risky tasks:** Assign bottlenecks to sprint boundaries, not mid-sprint.
5. **Leave buffer:** Keep 1-2 days/sprint unallocated for blockers, surprises.

## Step 3: Assign Tasks to Agents

### Agent Specialization Matrix

Create a skills/specialization matrix:

```
Agent  | Specialization | Velocity | Available | Can_Do |
-------|----------------|----------|-----------|--------|
Alice  | Backend        | 6 days   | Full-time | DB, API, Tests |
Bob    | Frontend       | 5 days   | Part-time | UI, UX, Perf |
Carol  | DevOps         | 7 days   | Full-time | Deploy, Infra, Monitoring |
David  | Security       | 4 days   | 2 days/wk | Audit, Penetration, Hardening |
```

### Assignment Rules

1. **Match task to agent expertise:** Backend tasks → backend agent, etc.
2. **Respect velocity:** Don't overload (sum of task estimates > agent velocity).
3. **Distribute risk:** Don't put all critical tasks on one agent.
4. **Enable parallelization:** Assign independent tasks to different agents.

### Example Assignment

```
Sprint 2:
┌─ Alice (Backend, 6d velocity)
│  ├─ Task B (Backend Service, 3d)
│  ├─ Task E (API Endpoints, 1d)
│  └─ Task F (Tests, 1d)
│  Total: 5d ✓
│
├─ Bob (Frontend, 5d velocity)
│  ├─ Task C (Frontend Form, 1d)
│  └─ Task D (Dashboard UI, 2d)
│  Total: 3d ✓
│
└─ Carol (DevOps, 7d velocity)
   ├─ Task G (Staging Deploy, 1d)
   └─ Task H (Monitoring Setup, 1d)
   Total: 2d ✓
```

**Utilization:** 5/6 + 3/5 + 2/7 = 83% + 60% + 28% (balanced, reasonable overhead).

## Step 4: Define Milestones and Gates

### Milestone Template

```
Milestone: [Name]
Date: [End of Sprint N]
Objective: [What must be true?]
Acceptance Criteria:
  - Criterion A (measurable)
  - Criterion B (measurable)
  - Criterion C (tests, sign-offs, etc)
Blockers Resolved:
  - List downstream tasks unblocked by this milestone
Go/No-Go Gate:
  - If any criterion fails, trigger: [escalate | replan | mitigate]
  - Decision: [Proceed to next sprint | Extend this sprint | Pivot]
```

### Example Milestone Plan

```
Milestone 1: Database Schema Complete (End Sprint 1)
Objective: Database schema is designed, reviewed, and ready for backend implementation
Acceptance Criteria:
  - Schema document complete and reviewed by tech lead
  - All 10 tables defined with relationships
  - Performance review: index strategy documented
  - Code review passed
Blockers Resolved:
  - Unblocks Sprint 2: Backend tasks (B, E), Frontend tasks (C, D)
Go/No-Go Gate:
  - Fail: Schema has >3 unresolved design questions → extend Sprint 1 by 2 days
  - Pass: Proceed to Sprint 2 on schedule

Milestone 2: Backend + Frontend Integration (End Sprint 2)
Objective: Backend API working, frontend can consume it without mocks
Acceptance Criteria:
  - All backend endpoints tested and documented (OpenAPI spec)
  - Frontend UI components render with real data
  - End-to-end flow tested (login → dashboard → export)
  - No critical bugs in test results
Blockers Resolved:
  - Unblocks Sprint 3: Deployment, security audit, performance testing
Go/No-Go Gate:
  - Fail: >5 critical bugs or 1 blocker → 3-day extension
  - Pass: Proceed to Sprint 3
```

## Step 5: Create Monitoring and Re-Planning Gates

### Daily Check-In
**Owner:** Sprint lead (project manager or tech lead)
**Cadence:** Daily standup (15 min)
**Questions:**
- What did each agent complete yesterday?
- What's blocking progress today?
- Is the sprint on track, or do we need to replan?

**Action triggers:**
- If a critical task is >1 day behind → escalate immediately
- If a non-critical task is blocked → reassign or remove from sprint

### Mid-Sprint Checkpoint
**Owner:** Project manager
**Cadence:** Mid-sprint (day 5 of 10-day sprint)
**Review:**
- How much velocity has been completed? (Should be ~50%)
- Are critical tasks on pace?
- Any new dependencies or blockers surfaced?

**Action triggers:**
- If <40% of velocity completed → identify blockers, consider scope reduction
- If dependencies changed → rerun dependency analysis, adjust Sprint 2+ plan

### Sprint Retrospective
**Owner:** Team
**Cadence:** End of sprint
**Review:**
- Did we hit our velocity targets?
- What was estimated wrong?
- What processes broke down?
- What will we do differently next sprint?

**Use findings to:**
- Adjust velocity estimates for future sprints
- Improve task definitions
- Identify process/tool gaps

### Re-Planning Triggers

**Trigger 1: Task Takes 2x Estimate**
- Stop work
- Diagnose: Is the task actually bigger, or is there a blocker?
- Replan: Split task, extend sprint, or mark as overflow to next sprint

**Trigger 2: New Dependency Discovered**
- Update dependency graph
- Recompute critical path
- Replan sprints if needed

**Trigger 3: Agent Becomes Unavailable**
- Reassign their tasks to available agent or next sprint
- Recalculate velocity
- If critical path task is orphaned, escalate

**Trigger 4: Scope Creep**
- New requirement emerges
- Evaluate: Does this go into current sprint or next?
- If current: Remove something else (same priority)
- If next: Add to Sprint 3 or later

## Sprint Plan Output Format

Present a complete sprint plan as:

### Overview

```
Project: [Name]
Total Duration: 12 weeks (3 sprints × 4 weeks each)
Critical Path: 8 days → 3 sprints @ 2 weeks each
Parallelization Factor: 1.5x (saves ~2 weeks vs sequential)
Key Risks: Database design (bottleneck), external API approval, team availability

Agents:
- Alice (Backend): 6d/sprint velocity
- Bob (Frontend): 5d/sprint velocity
- Carol (DevOps): 7d/sprint velocity
```

### Sprint 1: Foundation (Weeks 1-2)

```
Duration: 10 working days
Velocity Target: 14 days (distributed across 3 agents)
Critical Path Task: Database Design (must complete)

Assignments:
┌─ Alice: 6d
│  ├─ Task A: Database Design (2d)
│  ├─ Task E: Schema Documentation (1d)
│  └─ Task F: Schema Review (1d)
│  Total: 4d (1d buffer for blockers)
│
├─ Bob: 2d (light sprint, building team context)
│  ├─ Task X: Frontend Setup & Architecture (2d)
│  Total: 2d
│
└─ Carol: 2d
   ├─ Task Y: Dev Environment Setup (1d)
   ├─ Task Z: CI/CD Pipeline (1d)
   Total: 2d

Milestone (End Sprint 1):
- Database schema complete, reviewed, documented
- All developers have working dev environment
- CI/CD pipeline running

Go/No-Go: ✓ Proceed to Sprint 2
```

### Sprint 2: Core Implementation (Weeks 3-4)

```
Depends on: Sprint 1 complete
Velocity Target: 14 days

Assignments:
┌─ Alice: 6d
│  ├─ Task B: Backend Service (3d, depends on Sprint 1 Task A)
│  ├─ Task E: API Endpoints (1.5d)
│  └─ Task F: Backend Tests (1.5d)
│  Total: 6d
│
├─ Bob: 5d
│  ├─ Task C: Frontend Components (2d, independent)
│  ├─ Task D: Dashboard UI (2d, depends on Alice Task E ~50% done)
│  └─ Task G: E2E Test Setup (1d)
│  Total: 5d
│
└─ Carol: 2d
   ├─ Task H: Staging Environment (1d)
   ├─ Task I: Monitoring Setup (1d)
   Total: 2d

Milestone (End Sprint 2):
- Backend API complete and tested
- Frontend UI renders with real data
- E2E flow tested (login → dashboard → export)
- Staging environment ready
- No critical bugs

Go/No-Go: ✓ Proceed to Sprint 3
```

### Sprint 3: Launch Ready (Weeks 5-6)

```
Depends on: Sprint 2 complete
Velocity Target: 10 days (lower scope, higher quality focus)

Assignments:
┌─ Alice: 3d
│  ├─ Task J: Performance Optimization (2d)
│  └─ Task K: Security Hardening (1d, supports Carol's audit)
│  Total: 3d
│
├─ Bob: 2d
│  ├─ Task L: UX Polish (1d)
│  └─ Task M: Accessibility Review (1d)
│  Total: 2d
│
└─ Carol: 5d
   ├─ Task N: Security Audit (2d)
   ├─ Task O: Production Deployment (2d)
   ├─ Task P: Runbook & Monitoring (1d)
   Total: 5d

Milestone (End Sprint 3):
- Security audit passed
- Performance benchmarks met
- All monitoring and alerts configured
- Production deployment successful
- Runbook reviewed and team trained

Go/No-Go: ✓ Launch or delay for specific fixes
```

## Common Pitfalls

### ❌ Pitfall 1: Overloading in Early Sprints
**Bad:** Pack the first sprint with all critical tasks.
**Good:** Spread critical tasks across sprints, leave buffers.

### ❌ Pitfall 2: Not Respecting Dependencies
**Bad:** Assign Sprint 2 tasks that depend on Sprint 1 before Sprint 1 is planned.
**Good:** Review dependency graph before sprint planning. If dependency is ready by mid-Sprint 1, start that task in Sprint 1.5.

### ❌ Pitfall 3: Ignoring Velocity Reality
**Bad:** Assign 10 days of work to an agent with 6-day velocity.
**Good:** Respect velocity. If work > velocity, push to next sprint or hire.

### ❌ Pitfall 4: No Contingency Time
**Bad:** Fill 100% of agent capacity with allocated tasks.
**Good:** Leave 20-30% unallocated for blockers, interrupts, review cycles.

### ❌ Pitfall 5: Rigid Sprints
**Bad:** "These 10 days are locked. We will finish everything."
**Good:** Sprints are containers. If a critical issue arises, re-prioritize and replan.

## Integration with Other Skills

### With Task Breakdown
1. Task Breakdown defines all tasks
2. Sprint Planning allocates them to sprints and agents
3. Feedback: If a sprint is overloaded, ask Task Breakdown to re-scope or re-prioritize

### With Dependency Analysis
1. Dependency Analysis computes critical path and parallelization potential
2. Sprint Planning uses this to sequence sprints intelligently
3. Feedback: If sprints exceed critical path, review dependency analysis for missed parallelization

## Quick Reference: Sprint Planning Checklist

- [ ] Sprint duration defined (1/2/3 weeks?)
- [ ] Agent velocity estimated for each agent
- [ ] Tasks allocated to sprints respecting dependencies
- [ ] Workload balanced across agents (60-80% utilization)
- [ ] Critical path tasks prioritized and assigned to experienced agents
- [ ] 20-30% buffer capacity left for blockers/surprises
- [ ] Milestones defined with clear acceptance criteria
- [ ] Go/No-Go gates established
- [ ] Daily check-in and mid-sprint re-planning processes defined
- [ ] Team reviewed and agreed on the sprint plan

Use this skill to transform a task list and dependency graph into a realistic, achievable execution calendar.
