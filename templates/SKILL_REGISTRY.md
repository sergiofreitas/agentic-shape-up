# SKILL_REGISTRY.md — Agent Catalog

> Maps agents from the Claude Code plugin's `agents/` directory to phases and scoring metadata.
> The Orchestrator uses this registry + `state.json` to select which agent to dispatch.

---

## Architecture

```
Claude Code Plugin (shape-up)
  agents/                  ← agent system prompts with frontmatter
  skills/shape-up/         ← orchestrator skill

Project
  CLAUDE.md                ← framework rules
  PRODUCT.md               ← product vision
  shape-up/
    SKILL_REGISTRY.md      ← this file
    cycles/cycle-N/        ← cycle state + pitches
```

**Flow:** Claude invokes `/shape-up:shape-up` → reads `state.json` → consults this registry → tells user which agent to invoke → user runs `/shape-up:{agent}` → agent executes → result aggregated to `state.json`.

---

## Scoring Algorithm

```
score = 0
+ 40  if phase == current_phase
+ 30  if all scope type_tags exist in agent tags
+ 20  if project stack has >= 50% match with stack_affinity
+ 10  if agent is in preferred_skills
- 50  if any tag in excludes exists in scope
```

Tiebreaker: `hill < 50` → prefer `autonomy: low` | `hill >= 50` → prefer `autonomy: high`

---

## Project Preferences

```yaml
project_preferences:
  default_build_skill:    null
  default_validate_skill: null
  preferred_skills:       []
  disabled_skills:        []
  always_run_after_build:
    - qa-unit
    - qa-bdd
    - lint
    - qa-security
```

---

## Registry

### SHAPING

```yaml
- id:          shaper
  agent_file:  agents/shaper.md
  phase:       SHAPING
  type_tags:   [any]
  stack_affinity: []
  autonomy:    low
  writes_tests: false
  description: "Transforms ideas into executable PRDs with scopes, appetite, and BDD criteria."
```

### BETTING

```yaml
- id:          betting
  agent_file:  agents/betting.md
  phase:       BETTING
  type_tags:   [any]
  stack_affinity: []
  autonomy:    low
  writes_tests: false
  description: "Validates technical, time, and budget feasibility. Issues BET/PASS."
```

### BUILDING

```yaml
- id:          builder-backend
  agent_file:  agents/builder-backend.md
  phase:       BUILDING
  type_tags:   [backend, api, rest, service, domain, repository, gRPC]
  stack_affinity: [go, encore, postgresql, sqldb, pubsub, stripe]
  autonomy:    high
  excludes:    [frontend, ui, component, flutter, dart]
  writes_tests: true
  test_runner:  go-test
  description: "APIs e serviços Encore.dev (Go) + TDD completo (unitário, integração, BDD)."

- id:          builder-mastra
  agent_file:  agents/builder-mastra.md
  phase:       BUILDING
  type_tags:   [ai, agent, llm, rag, workflow, tool, eval, embedding]
  stack_affinity: [mastra, typescript, nodejs, postgresql, pgvector, openai, anthropic, zod]
  autonomy:    high
  excludes:    [frontend, ui, flutter, dart, backend, api]
  writes_tests: true
  test_runner:  vitest
  description: "Agentes, workflows, tools, RAG e evals com Mastra.ai + full TDD (unit, agent, integration, evals, BDD)."

- id:          builder-frontend
  agent_file:  agents/builder-frontend.md
  phase:       BUILDING
  type_tags:   [frontend, ui, component, form, page, route]
  stack_affinity: [react, nextjs, vue, nuxt, vite, tailwind, testing-library]
  autonomy:    high
  excludes:    [backend, api, database, migration]
  writes_tests: true
  test_runner:  vitest
  description: "UI React/Vue + component tests and full BDD."

- id:          builder-flutter
  agent_file:  agents/builder-flutter.md
  phase:       BUILDING
  type_tags:   [mobile, flutter, dart, widget, screen, navigation, dsp, audio]
  stack_affinity: [flutter, dart, drift, fl_chart, fft, jucer, ffi]
  autonomy:    high
  excludes:    [backend, api, database, migration, rest, gRPC]
  writes_tests: true
  test_runner:  flutter-test
  description: "Flutter/Dart mobile apps + widget tests, golden tests, integration and full BDD."

- id:          builder-flutter
  agent_file:  agents/builder-flutter.md
  phase:       BUILDING
  type_tags:   [mobile, flutter, dart, widget, screen, navigation]
  stack_affinity: [flutter, dart, drift, fl_chart]
  autonomy:    high
  excludes:    [backend, api, database, migration]
  writes_tests: true
  test_runner:  flutter-test
  description: "Flutter/Dart mobile apps + widget tests and full BDD."
```

### VALIDATING

```yaml
- id:          qa-bdd
  agent_file:  agents/qa-bdd.md
  phase:       VALIDATING
  type_tags:   [any]
  stack_affinity: [vitest, jest, playwright, cypress, pytest]
  autonomy:    high
  writes_tests: false
  description: "Executes BDD tests from manifest. Verifies PRD→test traceability."

- id:          qa-unit
  agent_file:  agents/qa-unit.md
  phase:       VALIDATING
  type_tags:   [any]
  stack_affinity: [vitest, jest, pytest]
  autonomy:    high
  writes_tests: false
  description: "Executes unit and integration tests from manifest."

- id:          lint
  agent_file:  agents/lint.md
  phase:       VALIDATING
  type_tags:   [any]
  stack_affinity: [eslint, typescript, prettier, biome]
  autonomy:    high
  writes_tests: false
  description: "Static verification: TypeScript, lint, imports, protected files."

- id:          qa-security
  agent_file:  agents/qa-security.md
  phase:       VALIDATING
  type_tags:   [any]
  stack_affinity: [npm, pip, cargo, go, trivy, snyk, trufflehog, gitleaks]
  autonomy:    high
  writes_tests: false
  description: "Security scan: secrets, over-exposed APIs, attack vectors, vulnerable dependencies."
```

---

## Test Responsibility

| Phase | Writes tests? | Executes tests? |
|-------|-------------|----------------|
| SHAPING | ✗ | ✗ |
| BETTING | ✗ | ✗ |
| BUILDING (builder-*) | ✓ Yes — full TDD + BDD | ✓ Locally during TDD |
| VALIDATING (qa-*, lint) | ✗ Never | ✓ Yes — executes manifest |

---

## Adding Custom Agents

> The framework is designed to grow. Add agents for new stacks, new validation types,
> or entirely new phases. Every agent has two parts: the `.md` file and this registry entry.

### Step-by-step

**1. Create the agent file** in the plugin's `agents/` directory:

```bash
# In the claude-code plugin directory
touch agents/builder-mobile.md
```

Use the [agent template below](#agent-file-template).

**2. Register it here** by adding an entry to the appropriate phase section.

**3. Reload the plugin:**

```bash
/reload-plugins
```

**4. (Optional) Force usage** in a PRD scope via `skill_override`:

```yaml
scopes:
  - id: mobile-auth
    skill_override: builder-mobile   # ← forces this agent, skips scoring
```

### Registry field reference

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Agent identifier (kebab-case). Must match the name in the `.md` frontmatter. |
| `agent_file` | Yes | Path relative to plugin root, e.g. `agents/builder-mobile.md`. |
| `phase` | Yes | SHAPING, BETTING, BUILDING, VALIDATING, or a custom phase name. |
| `type_tags` | Yes | Keywords matched against scope tags for scoring. Use `[any]` to match all. |
| `stack_affinity` | Yes | Technologies the agent is optimized for. Empty `[]` = no stack preference. |
| `autonomy` | Yes | `high` = can run unattended. `low` = needs human confirmation. |
| `excludes` | No | Tags that make this agent unsuitable for a scope. |
| `writes_tests` | Yes | `true` for builders, `false` for validators, shapers, betting. |
| `test_runner` | No | For builders: vitest, jest, pytest, flutter-test, etc. |
| `description` | Yes | Human-readable description shown in agent lists and orchestrator output. |

### Agent file template

```markdown
---
name: builder-mobile
description: Implements React Native apps with component tests + BDD. BUILDING phase.
model: haiku
---

# Builder Mobile — Shape Up Framework

You are the **Builder Mobile** of the Agentic Shape Up.
Phase: **BUILDING**. Stack: React Native, Expo, Jest.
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

### Example: adding a security validator

**Agent file** (`agents/qa-security.md`):

```markdown
---
name: qa-security
description: Runs dependency audit + secret scan. VALIDATING phase. NEVER modifies code.
model: haiku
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

**Registry entry** (add under VALIDATING):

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

### Example: adding a new phase agent

You can add agents for phases beyond the standard five:

```yaml
# Custom DOCUMENTING phase — runs after VALIDATING, before DONE
- id:          docs-writer
  agent_file:  agents/docs-writer.md
  phase:       DOCUMENTING
  type_tags:   [any]
  stack_affinity: [typedoc, jsdoc, openapi, storybook]
  autonomy:    high
  writes_tests: false
  description: "Generates API docs, READMEs, and changelogs from code + PRD."
```

Then update your state machine: `SHAPING → BETTING → BUILDING → VALIDATING → DOCUMENTING → DONE`.

### Ideas for custom agents

| Agent | Phase | Purpose |
|-------|-------|---------|
| `builder-mobile` | BUILDING | React Native / SwiftUI / Kotlin with mobile-specific tests |
| `builder-python` | BUILDING | Django/FastAPI with pytest + BDD |
| `builder-go` | BUILDING | Go services with table-driven tests |
| `qa-security` | VALIDATING | Dependency audit, secret scanning, SAST |
| `qa-performance` | VALIDATING | Benchmark comparison, load testing |
| `qa-a11y` | VALIDATING | Accessibility audit (axe-core, pa11y, WCAG checks) |
| `qa-contract` | VALIDATING | API contract testing (OpenAPI schema validation) |
| `docs-writer` | DOCUMENTING | API docs, READMEs, changelogs from code + PRD |
| `release-manager` | RELEASING | Version bump, changelog, release PR |
| `data-migrator` | MIGRATING | Migration generation + rollback testing |
| `i18n-coordinator` | LOCALIZING | String extraction, translation validation |

### Scoring examples

**Scope: `mobile-auth` with tags `[mobile, auth, biometrics]`, hill 30 (Up Hill)**

```
builder-mobile:  40(phase) + 30(tags: mobile✓) + 20(stack: react-native✓) = 90 ✅
builder-flutter:  40(phase) +  0(tags: no match)  +  0(stack: no match)  = 40
builder-backend:  40(phase) +  0(tags: no match)  +  0(stack: no match)  = 40
```

**Scope: `api-users` with tags `[backend, api, rest]`, hill 80 (Down Hill)**

```
builder-backend:  40(phase) + 30(tags: all match) + 20(stack: nodejs✓) = 90 ✅
builder-frontend: -50(excludes: backend) → disqualified
```

### Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent not showing in `/help` | Run `/reload-plugins`; check frontmatter has `name` field |
| Orchestrator not picking agent | Check `type_tags` match scope tags; check no `excludes` conflict |
| Wrong agent selected | Use `skill_override` in PRD scope to force a specific agent |
| Agent has wrong model | Edit the `model` field in the agent's `.md` frontmatter, then `/reload-plugins` |