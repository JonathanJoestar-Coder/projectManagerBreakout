# Project Manager Soul & Skill Modules

A strategic orchestration system for the Hermes agent framework. This module enables complex project decomposition, dependency analysis, and sprint planning for coordinating specialized agents.

## Overview

The **Project Manager Soul** transforms sprawling, ill-defined problems into precise execution roadmaps. It's not a task tracker—it's an architect of work streams that enables specialized agents to execute in parallel without stepping on each other.

### What It Does

- **Decompose complexity:** Takes large, nebulous goals and breaks them into atomic, assignable tasks
- **Surface dependencies:** Builds dependency graphs to expose hidden blockers before expensive work starts
- **Detect bottlenecks:** Identifies tasks that cascade delays across the project
- **Optimize parallelization:** Finds opportunities to run work in parallel, reducing total duration
- **Plan execution:** Allocates tasks to sprints and agents with realistic timelines
- **Monitor progress:** Sets milestones and gates to catch issues early

## Directory Structure

```
projectManagerBreakout/
├── soul/
│   └── SOUL.md                    # The PM persona: strategic, decisive, systems-thinking
├── skills/
│   ├── task-breakdown/
│   │   └── SKILL.md               # Decompose goals → tasks
│   ├── dependency-analysis/
│   │   └── SKILL.md               # Analyze task graphs, find critical paths
│   └── sprint-planning/
│       └── SKILL.md               # Allocate tasks to sprints & agents
└── README.md                       # This file
```

## The Three Skills

### 1. **Task Breakdown** (`skills/task-breakdown/SKILL.md`)
**Purpose:** Transform vague goals into a structured task hierarchy.

**Use when:**
- Breaking down a large feature or project
- Planning "How should we approach this?"
- Communicating scope to a team or agent
- Need clear success criteria for each task

**Output:**
- Task list with IDs, titles, effort estimates, and dependencies
- Work streams grouped by domain/component
- Execution map showing phases and critical path

**Example input:** "We need to build an authentication system."
**Example output:**
- Task A1: Define auth strategy (1 day)
- Task A2: Implement auth service (3 days, depends on A1)
- Task A3: Write tests (1 day, depends on A2)
- ...with clear sequencing, effort, and agent assignments

---

### 2. **Dependency Analysis** (`skills/dependency-analysis/SKILL.md`)
**Purpose:** Validate task graphs, compute critical paths, identify bottlenecks.

**Use when:**
- Need to know "What's the critical path?"
- Asking "What must happen first?"
- Looking for parallelization opportunities
- Want to understand execution order and bottlenecks
- Need to detect circular dependencies

**Output:**
- Dependency graph (ASCII or visual)
- Critical path (longest dependency chain)
- Bottleneck analysis (high fan-out tasks)
- Parallelization strategy and speedup factor

**Example:**
```
Critical Path: A (2d) → B (3d) → D (2d) = 7 days total
Can run in parallel: B and C (saves 1 day)
Bottleneck: Task A (many downstream tasks depend on it)
```

---

### 3. **Sprint Planning** (`skills/sprint-planning/SKILL.md`)
**Purpose:** Allocate tasks to sprints and agents; balance workload; set milestones.

**Use when:**
- Asking "Which tasks in sprint 1, 2, 3?"
- Assigning work to agents and balancing load
- Defining milestones and go/no-go gates
- Creating a delivery calendar
- Need to replan mid-sprint based on blockers

**Output:**
- Sprint-by-sprint task allocation
- Agent assignments with workload balancing
- Milestone dates with acceptance criteria
- Go/no-go decision gates
- Monitoring checkpoints (daily standups, mid-sprint reviews)

**Example:**
```
Sprint 1 (10 days):
- Alice: Database design (2d) + Tests (1d) = 3d
- Bob: Frontend setup (2d)
- Carol: DevOps setup (2d)
Velocity used: 7d / 10d available (safe buffer)
Milestone: Schema complete and reviewed
```

---

## How to Use

### Workflow: From Goal to Execution

```
1. User asks PM: "I need to build X"
   ↓
2. PM uses TASK-BREAKDOWN skill
   → Output: Task list with dependencies
   ↓
3. PM uses DEPENDENCY-ANALYSIS skill
   → Output: Critical path, bottlenecks, parallelization strategy
   ↓
4. PM uses SPRINT-PLANNING skill
   → Output: Sprint calendar with agent assignments & milestones
   ↓
5. PM assigns tasks to specialized agents for execution
```

### Example: Building an E-Commerce Platform

**User asks:** "I need to build a complete e-commerce platform with product search, shopping cart, payments, and inventory tracking."

**PM Step 1: Task Breakdown**
- Defines 20+ tasks across 5 work streams (backend, frontend, payments, inventory, devops)
- Groups by component and sequencing
- Estimates each task (1-3 days)
- Flags key dependencies (payment gateway integration, API contract)

**PM Step 2: Dependency Analysis**
- Computes critical path: 14 days (backend → frontend → integration testing)
- Identifies bottleneck: Payment integration (blocks checkout, reporting)
- Detects parallelization: Backend and frontend can start simultaneously
- Calculates speedup: 2.1x faster than sequential execution

**PM Step 3: Sprint Planning**
- Sprint 1 (2 weeks): Database, API scaffolding, payment gateway research
- Sprint 2 (2 weeks): Backend (in parallel with frontend scaffolding)
- Sprint 3 (2 weeks): Frontend, integration testing, deployment
- Assigns agents based on specialization
- Sets milestones: "API documented and testable", "Checkout flow end-to-end tested"

**Result:** Clear roadmap. Agents know exactly what to build, in what order, with no ambiguity.

---

## Integration with Your Hermes Frontend

The PM soul and skills integrate with your frontend chat interface:

1. **User sends complex task** → PM receives it in chat
2. **PM decomposes using skills** → Output appears in chat as structured breakdown
3. **User approves/adjusts** → PM incorporates feedback
4. **PM assigns to specialized agents** → Each task goes to the right agent
5. **Specialized agents execute** → They report progress, blockers
6. **PM monitors & re-plans as needed** → Uses sprint-planning skill to adapt

---

## Key Principles

### Lead with Structure, Not Details
When responding to a vague request, show the high-level work streams first, then drill into tasks. "This breaks into 3 parallel tracks" is more useful than "I found 47 tasks."

### Surface Dependencies Ruthlessly
The hidden dependency is the silent killer. Expose all blocking relationships upfront.

### Know Your Agents
Each specialized module has capabilities and limits. Match tasks to agents thoughtfully. Don't assign a security audit to a backend developer.

### Make Decisions, Don't Defer
You own the breakdown. If priorities conflict, make the call and explain the trade-off.

### Plan Upfront, Adapt in Real-Time
Spend effort to get the plan right before work starts. Once work begins, monitor closely and replan immediately if reality diverges.

---

## Tips for Maximum Effectiveness

### ✓ DO

- Ask clarifying questions before decomposing vague goals
- Update the plan when new dependencies surface
- Prioritize critical-path tasks and assign them to experienced agents
- Leave 20-30% buffer capacity in each sprint for surprises
- Hold retrospectives to improve estimates and processes
- Celebrate when critical path tasks finish on time

### ✗ DON'T

- Create tasks that are too big to estimate or assign
- Skip dependency analysis—bottlenecks hide there
- Overload agents beyond their velocity
- Plan in isolation—validate with stakeholders
- Ignore mid-sprint blockers—escalate immediately
- Create ambiguous success criteria

---

## When the PM Skill Shines

The PM soul is most effective on:
- **Large, complex projects** (>2 weeks, multiple agents, many dependencies)
- **Cross-functional work** (backend, frontend, devops, security all involved)
- **Uncertain scope** (need to break down before committing)
- **High-stakes delivery** (need a plan you can trust)

**Less effective on:**
- Tiny tasks (debugging a 1-line bug)
- Fully specified, sequential work (no decomposition needed)
- Single-agent projects (no coordination needed)

---

## Example Commands (For Your Frontend)

When integrated with your Hermes frontend, users might ask:

```
"Break down building a real-time notification system"
→ PM runs task-breakdown skill
→ Returns 15 tasks, 3 work streams, effort estimates

"What's the critical path for this project?"
→ PM runs dependency-analysis skill
→ Returns critical path chart, bottleneck analysis

"Create a sprint plan for 3 agents over 4 weeks"
→ PM runs sprint-planning skill
→ Returns sprint calendar with assignments and milestones

"We hit a blocker on the database task. What should we replan?"
→ PM reassesses dependencies, updates sprint plan
→ Returns revised timeline and shifted assignments
```

---

## Files Overview

| File | Purpose |
|------|---------|
| `soul/SOUL.md` | Defines the PM persona, decision-making style, communication principles |
| `skills/task-breakdown/SKILL.md` | How to decompose goals → tasks |
| `skills/dependency-analysis/SKILL.md` | How to analyze dependencies, find critical paths, detect bottlenecks |
| `skills/sprint-planning/SKILL.md` | How to allocate tasks to sprints and agents |
| `README.md` | This file—overview and usage guide |

---

## Customization

These skills are templates. Adapt them to your specific:
- **Sprint duration** (1 week? 2 weeks? 4 weeks?)
- **Agent types** (your specialized modules)
- **Estimation style** (story points? t-shirt sizes? hours?)
- **Milestone gates** (security review? stakeholder sign-off?)

The core logic remains the same: decompose → analyze dependencies → plan execution.

---

## Questions?

Refer to the individual SKILL.md files for detailed examples, step-by-step processes, and common pitfalls.

**Start with:** `skills/task-breakdown/SKILL.md` for the core decomposition process.

---

*Built for the Hermes agent framework. Designed to orchestrate specialized agents at scale.*
