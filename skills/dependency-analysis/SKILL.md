---
name: dependency-analysis
description: "Build and validate task dependency graphs; detect bottlenecks, critical paths, and parallelization opportunities"
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [dependencies, graph-analysis, scheduling, bottleneck-detection, critical-path]
    category: project-management
    related_skills: [task-breakdown, sprint-planning]
---

# Dependency Analysis Skill

Analyze task dependencies to build an execution graph. Detect circular dependencies, compute critical paths, identify bottlenecks, and recommend parallelization strategies.

## When This Skill Activates

Use this skill when the user:
- Asks "What's the critical path?" or "What must happen first?"
- Wants to know which tasks can run in parallel
- Needs to understand execution order and sequencing
- Asks "What's the bottleneck here?" or "How long will this really take?"
- Wants to detect circular dependencies or impossible task orders
- Needs a visual or textual dependency graph

## Core Concepts

### Dependency Types

**Hard Dependency (Blocking):** Task B cannot start until Task A is complete.
```
A → B (B waits for A)
```

**Soft Dependency (Informational):** Task B *should* know the outcome of Task A, but can start in parallel with buffer time.
```
A ~~→ B (B can start early, should verify A's output)
```

**Parallel Tasks:** Tasks with no dependencies between them can start simultaneously.
```
A ⊢→ C (A and B run in parallel, both feed into C)
B ⊣
```

### Critical Path

The **critical path** is the longest sequence of dependent tasks. It determines the project's minimum completion time. Any delay on the critical path delays the entire project.

**Example:**
```
Task A: 2 days
Task B: 3 days (depends on A)
Task C: 1 day (depends on A)

Critical path: A → B (5 days total)
Non-critical: A → C (3 days, has 2 days of slack)
```

### Slack Time (Float)

**Slack** is the delay a non-critical task can absorb without delaying the project.

In the example above:
- Task C has 2 days of slack (can start late, tasks can take extra time)
- Task B has 0 days of slack (any delay pushes the project)

### Bottleneck

A **bottleneck** is a task that many downstream tasks depend on. If it's delayed, the cascade is severe.

**Example bottleneck:**
```
Database Schema Design ← depends on here
↓ (many tasks depend on this)
├─ Backend Service
├─ API Endpoints  
├─ Frontend Form
└─ Migration Script
```

If schema design is delayed 1 week, all 4 downstream tasks are blocked.

## Step 1: Build the Dependency Graph

### Input Format (from Task Breakdown)

Start with a task list with dependencies:

```
ID | Title | Effort | Dependencies
---|-------|--------|---------------
A  | Design DB Schema | 2d | —
B  | Implement Auth Service | 3d | A
C  | Write API Endpoints | 2d | A
D  | Create Dashboard | 2d | B, C
E  | Write Tests | 1d | B, C
F  | Security Audit | 1d | B, C, E
G  | Deploy | 1d | D, F
```

### Build the Graph

Represent as edges:

```
A → B
A → C
B → D
C → D
B → E
C → E
E → F
B → F
D → G
F → G
```

Visualize it:

```
     ┌─── B ─┐
    /        ├─→ D ─┐
   A         │      ├─→ G
    \        ├─→ E ──┐
     └─── C ─┤      /
            └─→ F ─┘
```

## Step 2: Detect Problems

### Circular Dependency (Deadlock)

**Problem:** Task A depends on B, and B depends on A.

```
A ↔ B (A → B → A, infinite wait)
```

**Detection:** Run a cycle-detection algorithm. Any cycle is a blocker.

**Solution:** Break the cycle by:
1. Redefining task boundaries
2. Splitting work into phases
3. Clarifying the actual dependency (one might not be real)

**Example:**
```
❌ A: "Implement API" depends on B: "Write tests"
   B: "Write tests" depends on A: "Implement API"
   → Circular!

✅ A1: "Implement API" (no dependency)
   B1: "Write unit tests" (depends on A1)
   A2: "Refactor API based on test feedback" (depends on B1)
```

### Unreachable Tasks (Orphans)

**Problem:** A task has no path to completion because all its dependencies can never be satisfied.

```
Task A depends on B
Task B depends on C
Task C depends on A
← All three are orphaned
```

**Detection:** If a task has no incoming edges, it's a starting point ✓. If it has incoming edges but is unreachable, flag it.

## Step 3: Compute Critical Path

The **critical path** is the longest dependency chain from start to finish.

### Algorithm

1. Calculate **earliest start** (ES) and **earliest finish** (EF) for each task:
   ```
   ES(task) = max(EF(all dependencies)) or 0 if no dependencies
   EF(task) = ES(task) + duration
   ```

2. Calculate **latest start** (LS) and **latest finish** (LF) working backward:
   ```
   LF(task) = min(LS(all dependent tasks)) or project end if no dependents
   LS(task) = LF(task) - duration
   ```

3. Calculate **slack** for each task:
   ```
   Slack(task) = LS(task) - ES(task)
   ```
   If slack = 0, the task is on the critical path.

### Example Calculation

```
Tasks:
A: 2d, no deps       → ES=0, EF=2
B: 3d, depends on A  → ES=2, EF=5
C: 1d, depends on A  → ES=2, EF=3
D: 2d, depends on B,C → ES=5, EF=7

Working backward from project end (7 days):
D: LF=7, LS=5
B: LF=5, LS=2
C: LF=5, LS=4
A: LF=2, LS=0

Slack:
A: 0-0 = 0 ← critical
B: 2-2 = 0 ← critical
C: 4-2 = 2 ← can be delayed 2 days
D: 5-5 = 0 ← critical

Critical path: A → B → D (7 days)
Non-critical: A → C (can slip 2 days without affecting project)
```

### Output

```
Critical Path: A (2d) → B (3d) → D (2d)
Duration: 7 days
Slack Tasks: C (2 days of slack)

If executed optimally with parallelization:
- Days 0-2: A
- Days 2-5: B + C (parallel)
- Days 5-7: D
```

## Step 4: Identify Bottlenecks

A **bottleneck** is a task that:
1. Has many downstream dependents (high **fan-out**)
2. Is on or near the critical path
3. Has low slack (little room for delay)

### Detection

Count incoming and outgoing edges:

```
Task | In-Edges | Out-Edges | On Critical Path | Is Bottleneck?
-----|----------|-----------|------------------|----------------
A    | 0        | 2         | Yes              | Yes (start + critical)
B    | 1        | 2         | Yes              | Yes (critical + fans out)
C    | 1        | 1         | No               | No (low fan-out)
D    | 2        | 1         | Yes              | No (not high fan-out)
```

**High-risk bottleneck:** B (many dependents, on critical path, any delay cascades).

### Mitigation for Bottlenecks

1. **Add buffer:** Schedule bottleneck tasks earlier or longer.
2. **Parallelize:** Can any downstream tasks start early with partial info?
3. **Assign strong agent:** Bottleneck tasks should go to your most reliable agents.
4. **Mock dependencies:** Can downstream tasks work with mock outputs from the bottleneck?
5. **Parallelize the bottleneck itself:** If B is slow, can it be split into B1 and B2 that run in parallel?

## Step 5: Recommend Parallelization

### Identify Parallelizable Tasks

Tasks with no dependencies between them can run simultaneously:

```
✓ Parallelizable:
  - A and B have no shared dependencies
  - Starting A doesn't depend on B's outcome
  - Starting B doesn't depend on A's outcome

✗ Not parallelizable:
  - C depends on A
  - D depends on C
  - (C must wait for A; D must wait for C)
```

### Compute Speedup

**Sequential time:** Sum of all task durations
**Parallel time:** Length of the critical path

**Speedup factor:** Sequential / Parallel

```
Sequential: 2+3+1+2 = 8 days
Parallel: 7 days (critical path A → B → D)
Speedup: 8/7 = 1.14x (14% faster than sequential)

With optimal parallelization:
- Days 0-2: Run A alone
- Days 2-5: Run B + C together (2-day speedup)
- Days 5-7: Run D
```

### Identify Early-Start Opportunities

Some tasks can start before their dependencies are 100% complete:

```
Dependency: "B depends on A's database schema"

Options:
1. B waits for A to finish (3 days lost)
2. B starts with mock schema, switches to real schema when A finishes (overlap saves 1 day)
3. B and A work together, iterate (saves time, adds communication overhead)

Recommendation: Option 2 if B's implementation is robust to schema changes.
```

## Output Format

Present dependency analysis as:

### 1. Dependency Graph (Text or ASCII Art)

```
     ┌─── B ─┐
    /        ├─→ D ─┐
   A         │      ├─→ G (END)
    \        ├─→ E ──┐
     └─── C ─┤      /
            └─→ F ─┘
```

### 2. Critical Path Report

```
Critical Path: A (2d) → B (3d) → D (2d) → G (1d)
Total Duration: 8 days
Slack Tasks: C (2d slack), E (1d slack), F (0.5d slack)

If any critical task is delayed, the project is delayed.
```

### 3. Bottleneck Analysis

```
Bottleneck: Task B (Database Schema Design)
- In: 1 (depends on A)
- Out: 3 (B, C, D all depend on this)
- On Critical Path: Yes
- Risk: 1-day delay cascades to 3 downstream tasks

Mitigation: Assign best engineer. Start 2 days earlier. Mock schema for parallel work.
```

### 4. Parallelization Strategy

```
Option A: Sequential (safer)
Timeline: A (2d) → B (3d) → C (2d) → D (1d) = 8 days

Option B: Optimal Parallel
- Days 1-2: A (database schema)
- Days 2-5: B + C (backend + api, parallel)
- Days 5-7: D (dashboard, waits for B+C)
- Days 7-8: G (deploy)
Timeline: 8 days (critical path unchanged, but C gets 2d slack)

Option C: Early-Start (aggressive)
- Day 1-2: A
- Day 1.5-3.5: B starts with mock data (overlaps with A)
- Day 2-4: C starts after A finishes
- Day 4-6: D (waits for B+C)
- Day 6-7: G
Timeline: 7 days (saves 1 day vs sequential)
```

## Common Patterns

### Pattern 1: All Tasks Depend on One
```
"Many tasks depend on a single database design task"

Risk: Very high bottleneck
Solution: 
- Start DB design immediately
- Plan buffer time (underestimate less likely)
- Prepare mock data so downstream tasks can start early
```

### Pattern 2: Multiple Independent Tracks
```
"Frontend and backend can develop in parallel"

Opportunity: High parallelization potential
Solution:
- Define API contract early (shared dependency)
- Let frontend and backend go in parallel
- Merge and test at end
```

### Pattern 3: Cone of Work (Many → Few)
```
"5 tasks feed into 1 final task"

Risk: Moderate, final task can't start until all 5 complete
Solution:
- Start final task's planning immediately (don't wait for 5 to finish)
- Aim to finish the 5 before the final task's estimated start
```

## Integration with Other Skills

### With Task Breakdown
1. Task Breakdown creates the task list
2. Dependency Analysis validates it (detects circular dependencies, computes critical path)
3. Feedback loop: If bottleneck detected, replan in Task Breakdown

### With Sprint Planning
1. Dependency Analysis computes the critical path and timelines
2. Sprint Planning allocates tasks to sprints and agents, respecting dependencies
3. Sprint Planning ensures agents assigned to critical path have highest priority

## Quick Reference: Dependency Analysis Checklist

- [ ] Dependency graph is built and visualized
- [ ] Circular dependencies detected and resolved
- [ ] Critical path calculated and highlighted
- [ ] Slack times computed for each task
- [ ] Bottlenecks identified and mitigation strategies in place
- [ ] Parallelization opportunities highlighted
- [ ] Speedup factor calculated (parallel vs sequential)
- [ ] Early-start opportunities flagged
- [ ] Report provided in clear, actionable format

Use this skill to turn a task list into an optimized execution plan.
