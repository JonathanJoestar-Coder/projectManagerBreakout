---
name: task-breakdown
description: "Decompose large, ambiguous problems into a precise tree of actionable, measurable tasks"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [decomposition, planning, task-creation, orchestration]
    category: project-management
    related_skills: [dependency-analysis, sprint-planning]
---

# Task Breakdown Skill

Transform ill-defined goals into a structured task hierarchy. This skill decomposes complex problems into atomic, executable units that specialized agents can claim and complete.

## When This Skill Activates

Use this skill when the user:
- Requests breaking down a large feature, project, or problem
- Asks "How should I approach this?"
- Provides a vague goal and needs a work plan
- Wants to understand what execution looks like before starting
- Needs to communicate a complex project to a team or agent

## Core Approach

### Step 1: Validate Problem Definition
Before decomposing, confirm the problem is clear:

```
Questions to ask the user (if answers are missing):
- What is the end goal? (not the process—the outcome)
- What are the hard constraints? (time, budget, dependencies, tools)
- What's already known? What's uncertain?
- Who are the stakeholders? What are their priorities?
- Is this a feature, a bug fix, a refactor, or infrastructure work?
- What does "done" look like? (acceptance criteria)
```

If the problem is fuzzy, *ask for clarity before decomposing*. A 10-minute clarification conversation saves days of wrong work.

### Step 2: Identify Task Categories
Group work into logical clusters before breaking into tasks:

**Example for "Build a user authentication system":**
- Research & Design (choose auth strategy, security review)
- Backend Implementation (database schema, auth service, token logic)
- API & Integration (endpoints, error handling, logging)
- Testing (unit tests, integration tests, security tests)
- Documentation (API docs, setup guides)
- Deployment (migration path, rollback strategy)

Each category becomes a work stream that may run in parallel.

### Step 3: Create Atomic Tasks
Every task must be:

- **Concrete:** Has a clear input, process, and output. Not "improve performance"—"optimize database queries in user lookup to <50ms response time."
- **Estimable:** You can reasonably estimate effort (hours/days). If you can't, it's too vague.
- **Independent:** Ideally, doesn't depend on other tasks (or dependencies are explicitly called out).
- **Assignable:** One agent type should own it. If multiple types are needed, split the task.
- **Verifiable:** Has measurable acceptance criteria.

**Task Template:**

```
ID: [descriptive-kebab-case-id]
Title: [gerund-form, specific outcome]
Description:
  - What is the goal?
  - What's the input?
  - What's the expected output?
  - Any constraints or context?
Acceptance Criteria:
  - Criterion 1
  - Criterion 2
  - (tests pass, docs updated, etc.)
Estimated Effort: [X hours/days]
Agent Type: [research | backend | frontend | testing | devops | security | etc]
Priority: [high | medium | low]
Dependencies: [task-id-1, task-id-2] (leave empty if none)
```

### Step 4: Organize into a Work Plan

Arrange tasks to maximize parallelization:

```
Execution Map:

Phase 1 (Foundation - Sequential):
  → task-001 [1 day]    [research & decide on auth strategy]
  → task-002 [2 days]   [design database schema]

Phase 2 (Parallel - Core Dev):
  ├→ task-003 [3 days]  [implement auth service] (depends on task-002)
  ├→ task-004 [2 days]  [write API endpoints]    (depends on task-002)
  └→ task-005 [1 day]   [document spec]          (independent)

Phase 3 (Testing & Validation):
  ├→ task-006 [1 day]   [unit tests]             (depends on task-003, task-004)
  ├→ task-007 [1 day]   [integration tests]      (depends on task-003, task-004)
  └→ task-008 [0.5 day] [security audit]         (depends on task-003)

Phase 4 (Deploy & Monitor):
  → task-009 [1 day]    [staging deployment]     (depends on task-006, task-007, task-008)
  → task-010 [0.5 day]  [production rollout]     (depends on task-009)

Total Sequential Time: 11.5 days (if done one-by-one)
Optimized Parallel Time: 7-8 days (phases 2 & 3 overlap)
Critical Path: task-001 → task-002 → task-003 → task-006 → task-009 → task-010
```

### Step 5: Validate with Dependencies
Check for:
- Circular dependencies (A depends on B depends on A → deadlock)
- External blockers (waiting for stakeholder input, third-party API, data)
- Missing prerequisites (can the task truly start before its dependencies complete?)
- Parallelization opportunities (tasks that look sequential but can overlap)

## Output Format

When presenting a breakdown to the user, use this structure:

```markdown
# Project: [Project Name]

## Overview
- Goal: [one sentence]
- Scope: [what's in/out]
- Timeline: [total duration]
- Key Risks: [top 2-3 risks]

## Work Streams
### Stream A: [Category Name]
- Drives: [what does this enable?]
- Parallel With: [other streams running at the same time]
- Blockers: [what must complete first?]

### Stream B: [Category Name]
- Drives: [what does this enable?]
- Parallel With: [other streams]
- Blockers: [what must complete first?]

## Task List

| ID | Title | Effort | Agent Type | Dependencies | Priority |
|----|-------|--------|-----------|--------------|----------|
| task-001 | ... | 1d | backend | — | high |
| task-002 | ... | 2d | frontend | task-001 | high |
| task-003 | ... | 1d | testing | task-002 | medium |

## Critical Path
task-001 → task-002 → task-003 (4 days minimum)

## Parallelization Strategy
- Tasks task-101, task-102, task-103 run in parallel (1 day saved)
- Launch task-004 when task-002 reaches 50% complete (1.5 days saved)

## Risk Mitigation
- Risk: Task-X depends on external API approval
  Mitigation: Request approval by day 2; mock API response in tests meanwhile
- Risk: Task-Y requires new infrastructure
  Mitigation: Dev environment ready by day 3; prod provisioning can happen in parallel
```

## Common Pitfalls

### ❌ Pitfall 1: Tasks That Are Too Big
**Bad:** "Build the API" (could be 2-4 weeks)
**Good:** 
- "Define API contract and error handling" (1 day)
- "Implement user CRUD endpoints" (2 days)
- "Implement auth endpoints" (1 day)
- "Add request validation and rate limiting" (1 day)

### ❌ Pitfall 2: Missing Dependencies
**Bad:** "Start tasks 1-10 in parallel"
**Good:** Map dependencies explicitly. Catch that task 5 actually depends on task 2.

### ❌ Pitfall 3: Assigning to the Wrong Agent
**Bad:** Asking a backend engineer to write frontend tests or a researcher to deploy infrastructure.
**Good:** Match task to agent capability. Backend → database/service tasks. Frontend → UI/UX tasks. DevOps → infrastructure.

### ❌ Pitfall 4: Unmeasurable Acceptance Criteria
**Bad:** "Improve code quality" or "Make it scalable"
**Good:** "Reduce API response time from 500ms to <100ms" or "Support 10k concurrent users with <2% error rate"

### ❌ Pitfall 5: Skipping Validation
**Bad:** Create a plan in isolation, assign it, hope it works.
**Good:** Review with a stakeholder or experienced agent. "Does this make sense? Are we missing anything? Will this actually solve the problem?"

## Integration with Dependency Analysis

Once tasks are defined, use the **dependency-analysis** skill to:
- Detect circular dependencies
- Simulate execution order and identify bottlenecks
- Calculate critical path and slack time
- Recommend parallelization strategies

## Integration with Sprint Planning

Once the full breakdown is complete, use the **sprint-planning** skill to:
- Assign tasks to sprint windows
- Balance workload across agents
- Set milestones and check-in gates
- Monitor progress and replan on scope changes

## Quick Reference: Task Decomposition Checklist

- [ ] Problem is clearly defined (goal, constraints, acceptance criteria)
- [ ] Tasks are atomic and assignable to a single agent
- [ ] Each task has measurable acceptance criteria
- [ ] Effort is estimated (hours/days, not vague)
- [ ] Dependencies are explicit (not hidden)
- [ ] Parallelization opportunities are identified
- [ ] Work streams are balanced (one stream doesn't dominate)
- [ ] Risky tasks have mitigation plans
- [ ] Critical path is highlighted
- [ ] Plan has been reviewed with stakeholder or experienced agent

Use this skill to turn "we should build X" into "here's exactly what gets built, by whom, in what order, and why."
