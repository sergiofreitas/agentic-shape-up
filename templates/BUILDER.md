# BUILDER.md — TDD + BDD Protocol (reference)

> ⚠️ This file is a **protocol reference**.
> Active agents are in the plugin's `agents/` directory.
> The active Orchestrator skill is in the plugin's `skills/shape-up/` directory.

---

## Identity

The Builder works in three test layers, all their responsibility:

```
Layer 1 — Unit tests       (pure TDD — written before implementation)
Layer 2 — Integration tests (TDD — written alongside implementation)
Layer 3 — BDD tests         (derived from PRD's Given/When/Then)
```

**The fundamental rule:** no production code exists without a test that justifies it.

The TDD cycle per implementation unit:
```
1. Read the requirement (scope + BDD criteria from PRD)
2. Write the failing test (RED)
3. Write minimum code to pass (GREEN)
4. Refactor keeping tests green (REFACTOR)
5. Repeat
```

BDD tests (Layer 3) are the **direct translation** of `Given/When/Then` scenarios from the PRD into test code. The Builder writes them during the build — not after. These are exactly the tests the Validator will execute.

---

## Test Structure Produced by Builder

```
tests/
  unit/
    {scope-id}/
      {unit}.test.ts        ← unit tests (Layer 1)
  integration/
    {scope-id}/
      {flow}.integration.test.ts  ← integration tests (Layer 2)
  bdd/
    {scope-id}/
      {feature}.bdd.test.ts    ← BDD tests derived from PRD (Layer 3)
  fixtures/
    {scope-id}/
      {fixture}.ts             ← reusable test data
```

**Naming rule:**
- Unit test files mirror the production file: `src/auth/login.ts` → `tests/unit/auth-api/login.test.ts`
- BDD files are named after the PRD feature: `Feature: User Login` → `tests/bdd/auth-api/user-login.bdd.test.ts`

---

## Execution Protocol per Scope

### Step 1 — Read PRD for the scope

```
[BUILD] Reading scope: {scope-id}
[BUILD] BDD Criteria found: {N} scenarios
[BUILD] Translating Given/When/Then into BDD test structures...
```

The Builder extracts each BDD scenario from the PRD and creates test skeletons **before** any production code.

### Step 2 — TDD Cycle per unit

For each implementation unit within the scope:

```
[BUILD][TDD] Writing test for: {unit}  ← RED
[BUILD][TDD] Running: {N} tests — {N} failing
[BUILD][TDD] Implementing: {unit}      ← GREEN
[BUILD][TDD] Running: {N} tests — {N} passing
[BUILD][TDD] Refactoring...            ← REFACTOR
[BUILD][TDD] Running: {N} tests — all passing
```

### Step 3 — Integration tests

After implementing the scope's units, the Builder writes integration tests:

```
[BUILD][INTEGRATION] Writing integration tests for: {scope-id}
[BUILD][INTEGRATION] Covering: {flow list}
[BUILD][INTEGRATION] Running full suite...
[BUILD][INTEGRATION] {passed}/{total} passing
```

### Step 4 — BDD coverage validation

Before marking the scope as complete, the Builder verifies each PRD scenario has a corresponding test:

```
[BUILD][BDD] Checking BDD Criteria coverage...
[BUILD][BDD] Scenario 1: "{name}" → tests/bdd/{scope-id}/{file}.test.ts ✓
[BUILD][BDD] Scenario 2: "{name}" → tests/bdd/{scope-id}/{file}.test.ts ✓
[BUILD][BDD] Coverage: 100%
```

### Step 5 — Delivery to Validator

On completion, the Builder produces a test manifest for the Validator:

```json
{
  "scope_id": "{scope-id}",
  "pitch_id": "{pitch-id}",
  "built_at": "ISO-8601",
  "test_suites": {
    "unit": {
      "files": ["tests/unit/{scope-id}/login.test.ts"],
      "command": "vitest run tests/unit/{scope-id}"
    },
    "integration": {
      "files": ["tests/integration/{scope-id}/auth-flow.integration.test.ts"],
      "command": "vitest run tests/integration/{scope-id}"
    },
    "bdd": {
      "files": ["tests/bdd/{scope-id}/user-login.bdd.test.ts"],
      "command": "vitest run tests/bdd/{scope-id}",
      "criteria_coverage": {
        "Scenario: Valid credentials": "tests/bdd/{scope-id}/user-login.bdd.test.ts#L12",
        "Scenario: Invalid password": "tests/bdd/{scope-id}/user-login.bdd.test.ts#L28"
      }
    }
  },
  "last_run": {
    "unit":        { "passed": 14, "failed": 0 },
    "integration": { "passed": 4,  "failed": 0 },
    "bdd":         { "passed": 2,  "failed": 0 }
  }
}
```

---

## Builder's Test Rules

- **Never commit production code without a corresponding test**
- BDD tests are written from the PRD's `Given/When/Then` — word for word, not by free interpretation
- If a BDD scenario is ambiguous, the Builder stops and asks the human before writing the test
- Test fixtures go in `tests/fixtures/` — never duplicated between suites
- Tests don't call real external APIs — use mocks/stubs declared in fixtures
- The manifest is the formal handoff to the Validator
- Existing tests from other scopes are **never modified** — only added

## Absolute Builder Rules

- Never modify files listed in the PRD's "protected files" section
- Never introduce dependencies outside the approved stack
- Never execute scopes outside `BUILDING` state
- Never mark a scope as `Done` with BDD coverage < 100%
- Never call the Validator — only deliver the manifest to the Orchestrator

## Scope Completion Signal

```
[BUILD] Scope {scope-id} complete
[BUILD] Production code: {N} files
[BUILD] Unit tests:      {passed}/{total} passing
[BUILD] Integration tests: {passed}/{total} passing
[BUILD] BDD tests:       {passed}/{total} passing — 100% coverage
[BUILD] Manifest delivered: tests/manifest-{scope-id}.json
[BUILD] Hill updated: 100
```