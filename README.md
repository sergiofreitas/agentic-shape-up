# Shape Up Framework — Claude Code Plugin

> Agentic Shape Up methodology as a Claude Code plugin.
> TDD + BDD + Autonomous Orchestrator with phase-specific agents.
>
> **One command runs everything:** `/shape-up:shape-up`

---

## Índice

- [What is this?](#what-is-this)
- [Installation](#installation)
- [Usage](#usage)
  - [Quick Start (5 minutes)](#quick-start-5-minutes)
  - [Day-to-day workflow](#day-to-day-workflow)
  - [Working with state.json](#working-with-statejson)
  - [Model selection strategy](#model-selection-strategy)
- [Expanding the framework](#expanding-the-framework)
  - [Creating a new Builder agent](#creating-a-new-builder-agent)
  - [Creating a new Validator agent](#creating-a-new-validator-agent)
  - [Creating a completely new agent type](#creating-a-completely-new-agent-type)
  - [Registering the agent](#registering-the-agent)
  - [Using skill_override to force an agent](#using-skill_override-to-force-an-agent)
  - [Adding a new skill](#adding-a-new-skill)
- [Agent reference](#agent-reference)
- [Project structure](#project-structure)
- [Key principles](#key-principles)
- [Differences from Pi version](#differences-from-pi-version)

---

## What is this?

This plugin ports the **Agentic Shape Up** framework to Claude Code. It provides:

- 🤖 **Autonomous orchestrator** — invoke once, dispatches subagents for every phase
- 🧠 **8 specialized agents** — shaper, betting, 3 builders, 3 validators (runnable as subagents)
- 🎯 **Phase-specific model selection** — premium models for Shaping/Betting, cost-effective for Building/Validating
- 📋 **PRD-driven development** — structured pitches with BDD acceptance criteria
- 🧪 **TDD + BDD discipline** — Builder writes all tests, Validator only executes
- 📊 **Hill charts + budget tracking** — visualize progress and control costs
- 🔄 **State machine** — SHAPING → BETTING → BUILDING → VALIDATING → DONE

### How it works (autonomous loop)

```
User: /shape-up:shape-up
         │
         ▼
┌─────────────────────────────────────────┐
│        Orchestrator (this skill)         │
│                                          │
│  1. Reads state.json + SKILL_REGISTRY.md │
│  2. Scores agents for each scope         │
│  3. Dispatches subagents via Task tool   │
│  4. Collects results, updates state.json │
│  5. Advances to next phase               │
│  6. Repeats until DONE or needs human    │
└─────────────────────────────────────────┘
         │
         ▼
    Subagents dispatched automatically:
    shaper → betting → builder-* → qa-* → lint
```

**You never manually invoke individual agents.** The orchestrator handles dispatch,
state management, and budget tracking. Manual invocation is available as an escape hatch.

---

## Installation

### Option A: Marketplace (recommended for teams)

```bash
# 1. Add the marketplace (once per developer)
/plugin marketplace add your-org/shape-up-marketplace

# 2. Install the plugin
/plugin install shape-up@your-marketplace

# 3. Verify installation
/help  # you should see /shape-up:* commands listed
```

### Option B: Local development (for testing or customizing)

```bash
# Clone or copy the claude-code/ directory to your machine
claude --plugin-dir ./claude-code
```

### Option C: Skills-directory plugin (auto-loads)

```bash
# Scaffold into your skills directory — loads on every session automatically
claude plugin init shape-up
# Then replace the scaffolded files with this plugin's contents
```

### After installing: scaffold your project

Every project using the framework needs these files at its root:

```bash
# Copy the framework rules file
cp claude-code/CLAUDE.md ./CLAUDE.md

# Copy the shape-up directory structure
mkdir -p shape-up/cycles/cycle-1
cp claude-code/templates/SKILL_REGISTRY.md   shape-up/
cp claude-code/templates/sdd-prd-template.md shape-up/
cp claude-code/templates/BUILDER.md          shape-up/
cp claude-code/templates/VALIDATOR.md        shape-up/
cp claude-code/templates/state.template.json shape-up/cycles/cycle-1/state.json

# Create your product vision document
touch PRODUCT.md   # fill this with your product's personas, principles, roadmap
```

---

## Usage

### Quick Start (5 minutes)

```
# 1. Invoke the orchestrator — it handles everything
/shape-up:shape-up

# 2. When it asks for a pitch idea (SHAPING phase), describe it:
I need a pitch for: real-time audio capture from the device microphone
with configurable sample rate and buffer size.

# 3. The orchestrator automatically:
#    - Dispatches shaper subagent → creates PRD
#    - Shows you the PRD for review
#    - On approval, advances to BETTING
#    - Dispatches betting subagent → validates PRD
#    - On BET, advances to BUILDING
#    - Dispatches builder-backend subagent → TDD implementation
#    - Builder delivers manifest → advances to VALIDATING
#    - Dispatches qa-bdd + qa-unit + lint as parallel subagents
#    - All pass → DONE 🎉

# That's it. One command. Zero manual agent invocation.
```

### Day-to-day workflow

```
# Start your day — one command
/shape-up:shape-up
```

The orchestrator reads `state.json` and runs autonomously:

```
🔵 Cycle: Cycle 1 | Active pitches: 2
══════════════════════════════════════════
pitch-audio-capture   BUILDING    hill: 72  $11.40/$20.00
pitch-transfer-func   SHAPING     hill: —   $0.00/$15.00
══════════════════════════════════════════

[ORCH] Processing: pitch-audio-capture → BUILDING → scope: capture-stream
[ORCH] Selected: builder-backend (score: 90)
[ORCH] Dispatching subagent: builder-backend...

[BUILD][TDD] Writing test for: AudioCapture.start()  ← RED
[BUILD][TDD] Implementing: AudioCapture.start()      ← GREEN
...
[BUILD] Scope capture-stream complete ✓ 14U 4I 2B

[ORCH] Manifest delivered: tests/manifest-capture-stream.json
[ORCH] Advancing to VALIDATING → dispatching qa-bdd, qa-unit, lint...

[QA-BDD] 2/2 scenarios PASS
[QA-UNIT] 18/18 tests PASS
[LINT] 0 errors, 2 warnings

[ORCH] pitch-audio-capture → DONE 🎉
```

If the orchestrator needs your input (ambiguous scope, budget threshold, BET vs PASS),
it pauses and asks. Otherwise, it runs autonomously.

### Working with state.json

The `state.json` is the single source of truth. The orchestrator updates it automatically
after each subagent completes. You can also inspect or edit it manually:

| After | Orchestrator updates |
|-------|---------------------|
| Shaper finishes | Set `status: "BETTING"`, add scope entries to `hill_chart` |
| Betting approves | Set `status: "BUILDING"`, set `mode` (DOWN_HILL/HYBRID/UP_HILL) |
| Builder finishes | Set `hill_chart.{scope}.hill: 100`, set `manifest_delivered: true` |
| Validator passes | Set `status: "DONE"` |
| Any agent runs | Update `spent_usd` and `last_updated` |

### Model selection strategy

Each agent declares its preferred model via frontmatter. The framework uses:

| Phase | Model | Why |
|-------|-------|-----|
| SHAPING | `sonnet` (premium) | Creative thinking, product analysis, PRD writing |
| BETTING | `sonnet` (premium) | Critical analysis, viability judgment |
| BUILDING | `haiku` (cost-effective) | Repetitive code tasks, predictable TDD |
| VALIDATING | `haiku` (cost-effective) | Test execution, no writing |

To change models, edit the `model` field in the agent's YAML frontmatter:

```markdown
---
name: shaper
description: Co-pilot for shaping...
model: opus    ← change here (sonnet, opus, haiku, or any configured model)
---
```

Then run `/reload-plugins`.

---

## Expanding the framework

The framework is designed to grow with your team's needs. Here's how to create new agents.

### Creating a new Builder agent

Builders are agents that **write code and tests**. They operate in the BUILDING phase and must
follow TDD discipline. Builders are dispatched by the orchestrator as subagents.

**Step 1: Create the agent file**

Create `agents/builder-mobile.md` (or any name following `builder-*` convention):

```markdown
---
name: builder-mobile
description: Implements React Native mobile apps with component tests + BDD. BUILDING phase.
model: haiku
effort: medium
maxTurns: 60
---

# Builder Mobile — Shape Up Framework

You are the **Builder Mobile** of the Agentic Shape Up.
Phase: **BUILDING**. Stack: React Native, Expo, Jest, Testing Library.
Test runner: jest.

## Fundamental rule
**NO code exists without a test that justifies it.**

## Test structure
| Type | Convention |
|------|-----------|
| Unit | `src/**/__tests__/*.test.tsx` |
| Integration | `__tests__/integration/` |
| BDD | `__tests__/bdd/` |

## TDD Cycle
1. Read the requirement
2. Write failing test (RED)
3. Write minimum code to pass (GREEN)
4. Refactor (REFACTOR)
5. Repeat

## Test Manifest
When complete, generate `manifest-{scope-id}.json` with paths,
commands, and `criteria_coverage` mapping every PRD scenario.

## Absolute rules
- NEVER commit code without a test
- BDD coverage MUST be 100%
- NEVER modify tests from other scopes
```

**Step 2: Register the agent**

Add to `shape-up/SKILL_REGISTRY.md` under the BUILDING section:

```yaml
- id:          builder-mobile
  agent_file:  agents/builder-mobile.md
  phase:       BUILDING
  type_tags:   [mobile, react-native, expo, component, screen, navigation]
  stack_affinity: [react-native, expo, jest, testing-library, typescript]
  autonomy:    high
  excludes:    [backend, api, database, migration]
  writes_tests: true
  test_runner:  jest
  description: "React Native mobile apps + component tests and full BDD."
```

**Step 3: Reload**

```bash
/reload-plugins
```

The orchestrator will now consider `builder-mobile` when scoring agents for mobile scopes.

### Creating a new Validator agent

Validators **execute tests, never write them**. They are dispatched by the orchestrator
during the VALIDATING phase, often in parallel.

**Example: `qa-security.md`**

```markdown
---
name: qa-security
description: Runs security scans. NEVER modifies code. VALIDATING phase.
model: haiku
effort: low
maxTurns: 15
---

# QA Security — Shape Up Framework

Phase: **VALIDATING**. You SCAN, never modify.

## Protocol
1. Run `npm audit` (or equivalent), capture vulnerabilities
2. Scan for hardcoded secrets using grep patterns
3. Generate `validation/qa-security-{scope-id}.json`

## Absolute rules
- NEVER modify any file
- NEVER auto-fix — only report
```

**Registry entry:**

```yaml
- id:          qa-security
  agent_file:  agents/qa-security.md
  phase:       VALIDATING
  type_tags:   [any]
  stack_affinity: [npm, pip, cargo, trivy, snyk]
  autonomy:    high
  writes_tests: false
  description: "Security scan: dependency audit, secret detection, SAST."
```

### Creating a completely new agent type

You can create agents for phases beyond the standard 5. Some ideas:

| Agent | Phase | Purpose |
|-------|-------|---------|
| `docs-writer` | DOCUMENTING | Generates API docs, READMEs, changelogs from code + PRD |
| `perf-profiler` | PROFILING | Runs benchmarks, profiles performance, compares with baseline |
| `release-manager` | RELEASING | Bumps versions, generates changelogs, creates release PRs |
| `data-migrator` | MIGRATING | Generates and validates database migrations with rollback tests |
| `i18n-coordinator` | LOCALIZING | Extracts strings, manages translation files, validates completeness |

**Template for any new agent (subagent-ready):**

```markdown
---
name: my-agent-name
description: One-line description of what it does. Include PHASE.
model: haiku                 # sonnet | opus | haiku | any-configured-model
effort: medium               # low | medium | high — controls reasoning depth
maxTurns: 30                 # max iterations for the subagent
---

# Agent Name — Shape Up Framework

You are the **[Agent Name]** of the Agentic Shape Up.
Phase: **[YOUR PHASE]**.
You are invoked as a subagent by the Orchestrator.

## Your job
[Clear description of what this agent does]

## Protocol
[Step-by-step protocol]

## Output
[What files it generates or modifies, or what result it returns]

## Absolute rules
[What it must never do]
```

### Registering the agent

Every new agent needs two things:

1. **Agent `.md` file** in the plugin's `agents/` directory (Claude Code discovers it here)
2. **Registry entry** in `shape-up/SKILL_REGISTRY.md` (the Orchestrator scores agents from here)

Registry field reference:

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Agent identifier (kebab-case). Must match `name` in `.md` frontmatter. |
| `agent_file` | Yes | Path relative to plugin root, e.g. `agents/builder-mobile.md`. |
| `phase` | Yes | SHAPING, BETTING, BUILDING, VALIDATING, or custom phase name. |
| `type_tags` | Yes | Keywords matched against scope tags for scoring. Use `[any]` to match all. |
| `stack_affinity` | Yes | Technologies the agent is optimized for. Empty `[]` = no preference. |
| `autonomy` | Yes | `high` = can run unattended. `low` = needs human confirmation. |
| `excludes` | No | Tags that disqualify this agent for a scope. |
| `writes_tests` | Yes | `true` for builders, `false` for validators, shapers, betting. |
| `test_runner` | No | For builders: vitest, jest, pytest, flutter-test, etc. |
| `description` | Yes | Human-readable description shown in orchestrator output. |

### Using skill_override to force an agent

In the PRD, you can force a specific agent for a scope regardless of scoring:

```yaml
scopes:
  - id:          mobile-auth
    name:        "Mobile Authentication"
    hill:        30
    status:      Up Hill
    tags:        [mobile, auth, biometrics]
    skill_override: builder-mobile   # ← forces this agent, skips scoring
```

### Adding a new skill

Skills are different from agents — they're invoked by Claude automatically based on task context:

```
claude-code/skills/
└── my-skill/
    └── SKILL.md
```

```markdown
---
description: What this skill does and when Claude should use it automatically
---

# My Skill
Instructions for Claude when this skill is active...
```

After creating, run `/reload-plugins`.

---

## Agent reference

### Built-in agents

| Agent | Phase | Model | Effort | Turns | Writes tests? |
|-------|-------|-------|--------|-------|-------------|
| `shaper` | SHAPING | `sonnet` | high | 30 | No |
| `betting` | BETTING | `sonnet` | high | 25 | No |
| `builder-backend` | BUILDING | `haiku` | medium | 60 | Yes |
| `builder-frontend` | BUILDING | `haiku` | medium | 60 | Yes |
| `builder-flutter` | BUILDING | `haiku` | medium | 60 | Yes |
| `qa-bdd` | VALIDATING | `haiku` | low | 15 | No |
| `qa-unit` | VALIDATING | `haiku` | low | 15 | No |
| `lint` | VALIDATING | `haiku` | low | 12 | No |

> **Model:** Premium (`sonnet`, `opus`) for creative/analytical work. Cost-effective (`haiku`) for code generation.
> **Effort:** `high` for complex reasoning, `medium` for implementation, `low` for straightforward tasks.
> **Turns:** Caps subagent iterations to prevent infinite loops.

### Orchestrator skill

| Skill | Description | Invoke with |
|-------|-------------|-------------|
| `shape-up` | Autonomous orchestrator — dispatches subagents, manages state, enforces budget | `/shape-up:shape-up` |

### Manual agent invocation (escape hatch)

| Command | When to use |
|---------|------------|
| `/shape-up:shaper` | Manually create or edit a PRD |
| `/shape-up:betting` | Manually evaluate a PRD |
| `/shape-up:builder-backend` | Manually run backend TDD |
| `/shape-up:builder-frontend` | Manually run frontend TDD |
| `/shape-up:builder-flutter` | Manually run Flutter TDD |
| `/shape-up:qa-bdd` | Manually run BDD validation |
| `/shape-up:qa-unit` | Manually run unit/integration validation |
| `/shape-up:lint` | Manually run static checks |

---

## Project structure

```
your-project/
├── CLAUDE.md                 ← framework rules (copy from plugin templates/)
├── PRODUCT.md                ← product vision (you create)
└── shape-up/
    ├── SKILL_REGISTRY.md     ← agent registry + custom agents
    ├── sdd-prd-template.md   ← PRD template
    ├── BUILDER.md            ← TDD protocol reference
    ├── VALIDATOR.md          ← validation protocol reference
    └── cycles/
        └── cycle-1/
            ├── state.json
            └── pitch-{name}/
                ├── sdd-prd-{name}.md
                ├── tests/
                │   ├── unit/{scope-id}/
                │   ├── integration/{scope-id}/
                │   ├── bdd/{scope-id}/
                │   ├── fixtures/{scope-id}/
                │   └── manifest-{scope-id}.json
                └── validation/
                    ├── qa-bdd-{scope-id}.json
                    ├── qa-unit-{scope-id}.json
                    ├── lint-report.json
                    └── validation-report-{name}.md
```

---

## Key principles

1. **Builder writes all tests.** Validator only executes.
2. **BDD coverage must be 100%.** Every PRD scenario has a test.
3. **Tests are never cut** to save budget — reduce implementation scope instead.
4. **The manifest is the contract** between Builder and Validator.
5. **IA is support, not substitute** — technical decision is always the professional's.
6. **One command.** `/shape-up:shape-up` handles the entire state machine.

---

## Differences from Pi version

| Feature | Pi (original) | Claude Code (this plugin) |
|---------|--------------|--------------------------|
| Subagent spawning | `subagent` tool spawns isolated pi processes | Orchestrator dispatches via Claude Code **Task tool** (native subagents) |
| User interaction | `--auto` flag for Down Hill, manual for Up Hill | Same — mode controls autonomy level |
| Extensions | TypeScript extensions (hill-chart, state-viewer) | Orchestrator reads state.json and reports inline |
| Model selection | `model` field in agent frontmatter | `model` + `effort` + `maxTurns` for subagent control |
| Orchestrator | pi skill (`--skill orchestrator`) | Claude Code skill (`/shape-up:shape-up`) — autonomous loop |
| State persistence | `state.json` (same format) | `state.json` (same format) |
| Custom agents | Add to `.pi/agents/` + register | Add to plugin `agents/` + register + `/reload-plugins` |
| Agent isolation | Separate pi process per agent | Subagent with own context window via Task tool |
| Manual agent invocation | Not needed — orchestrator handles dispatch | Not needed — orchestrator handles dispatch (escape hatch available) |

---

## License

MIT — see `plugin.json`