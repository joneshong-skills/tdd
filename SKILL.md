---
name: tdd
description: >-
  This skill should be used when the user wants test-driven development,
  says "TDD", "test-driven", "red green refactor", "write tests first",
  "先寫測試", "測試驅動", "TDD 開發", "幫我用 TDD 做",
  "enforce TDD", "TDD enforcer", "強制 TDD", "幫我守 TDD 紀律",
  or when implementing features or fixing bugs test-first.
  Use --strict flag for strict enforcement mode with violation detection.
version: 1.0.0
tools: Bash, Read, Write, Edit, Grep, Glob
argument-hint: "feature or behavior to implement [--strict]"
---

# TDD — Test-Driven Development

Write the test first. Watch it fail. Write minimal code to pass. Clean up.

## Agent Delegation

- **RED phase**: `worker` agent — write the failing test
- **GREEN phase**: `worker` agent — write minimal implementation
- **REFACTOR phase**: `worker` agent — clean up, keep tests green
- **Test review**: `reviewer` agent — review test quality
- **Violation scan** (strict mode): `explorer` agent — detect orphaned implementation

## Iron Law

```
IF IMPLEMENTATION EXISTS WITHOUT A FAILING TEST -> STOP. REVERT. START AT RED.
```

No production code without a failing test first. This is about the ORDER code is written.
If code was written before the test, delete it and start over.

## When to Use

- New features
- Bug fixes (reproduce with failing test first)
- Behavior changes
- Refactoring (add tests for existing behavior first)

**Exceptions** (ask user first): throwaway prototypes, generated code, config files.

---

## Phase Gates

Phases execute in strict sequence. No skipping. No "I'll add the test later."

```
RED -> (verify fails) -> GREEN -> (verify passes) -> REFACTOR -> (verify still passes) -> REPEAT
```

Each arrow is a gate. You cannot pass without meeting the exit criteria.

---

## RED — Write Failing Test

**Exit criteria: A test exists. It fails. You know why.**

Write ONE minimal test showing what should happen.

**Requirements:**
- One behavior per test (if "and" appears in the name, split it)
- Clear descriptive name (`test_rejects_empty_email`)
- Uses real code, not mocks (unless boundary is an external system)
- Fails because feature is MISSING, not syntax/import error

```python
# Good: clear, one behavior
def test_rejects_empty_email():
    result = submit_form({"email": ""})
    assert result["error"] == "Email required"

# Bad: vague, tests multiple things
def test_validation():
    # tests email AND name AND phone...
```

### Verify RED

**MANDATORY. Never skip.**

```bash
pytest path/to/test.py::test_function_name -v
```

- Test **FAILS** (not errors from typos/imports)
- Failure message matches expectation
- Fails because feature is missing

Test passes immediately? You're testing existing behavior. Fix the test.

---

## GREEN — Minimal Code

**Exit criteria: New test passes. ALL other tests pass. Nothing extra added.**

Write the **simplest** code to make the failing test pass.

Ask: "Could I remove any line and still pass?" If yes, remove it.

```python
# Good: just enough
def submit_form(data):
    if not data.get("email", "").strip():
        return {"error": "Email required"}
    return {"success": True}

# Bad: over-engineered (YAGNI)
def submit_form(data, validators=None, hooks=None, ...):
    ...
```

Don't add features, refactor other code, or "improve" beyond the test.

### Verify GREEN

**MANDATORY.**

```bash
pytest path/to/tests/ -v
```

- New test passes
- All other tests still pass
- No warnings or errors

Test fails? Fix the code, not the test. Regression? Fix implementation.

---

## REFACTOR — Clean Up

**Exit criteria: Code is cleaner. All tests still pass. No new behavior.**

**Allowed:** remove duplication, rename for clarity, extract helpers, simplify conditionals.

**NOT allowed:** add new behavior, change what functions do, add parameters.

```bash
# Must stay green after every change
pytest path/to/tests/ -v
```

If any test breaks: undo the refactor. One change at a time.

### Repeat

Next failing test for the next behavior.

---

## Bug Fix Pattern

1. **RED** — Write test that reproduces the bug
2. **Verify RED** — Confirm test fails showing the bug
3. **GREEN** — Fix the bug with minimal code
4. **Verify GREEN** — Bug test passes, no regressions

Never fix bugs without a failing test first.

---

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll test after" | Tests-after never catch what you assumed. You need to SEE it fail. |
| "Too simple to test" | Simple code breaks. The cycle takes 30 seconds. Do it. |
| "Need to explore first" | Fine. Throw away exploration code. Then start at RED. |
| "Test is hard to write" | Hard to test = hard to use. Simplify the design. |
| "TDD slows me down" | TDD is faster than debugging. |
| "Just this once" | Discipline only works if it's always. One exception trains the next. |
| "Keep code as reference" | You'll adapt instead of rewrite. Delete means delete. |
| "Already have it working" | Working code without a seen-to-fail test is unverified. Revert. |

## Red Flags — STOP Immediately

- Implementation code exists before any test was written
- A test passes on the first run (before any implementation)
- Can't explain what the test failure message means
- GREEN phase added more than minimum to pass
- REFACTOR phase changed what a function does
- Multiple behaviors in one test
- "Just this once" rationalization appears

---

## Verification Checklist

Before marking any TDD cycle complete:

- [ ] Test was written BEFORE implementation
- [ ] Watched the test FAIL (with expected failure reason)
- [ ] Failure was "missing feature", not syntax/import error
- [ ] Wrote MINIMUM code to pass — nothing more
- [ ] New test passes
- [ ] All previously passing tests still pass
- [ ] REFACTOR did not add new behavior
- [ ] All tests still pass after refactor
- [ ] Edge cases and error paths covered

---

## Strict Mode

Activates when user says `--strict`, `enforce TDD`, `守紀律`, or `強制 TDD`.

In strict mode, the enforcer actively scans for violations and applies the revert protocol.

### Violation Detection

| Situation | Violation Type | Action |
|-----------|---------------|--------|
| Implementation written before test | Phase skip | Stop. Delete implementation. Go to RED. |
| Test passes immediately (never seen failing) | Unverified RED | Delete test. Rewrite to actually fail. |
| Multiple behaviors added in GREEN | Scope creep | Revert to single behavior. Extras need own RED cycle. |
| Refactoring added new behavior | Phase confusion | Revert new behavior. Needs RED cycle. |
| "I'll test later" said aloud | Pre-violation | Stop immediately. Do not write implementation. |

### Violation Response Protocol

1. **STOP** — Do not continue in the current direction
2. **IDENTIFY** — Name it: "Implementation exists without a failing test for [behavior X]"
3. **REVERT** — Delete or stash the orphaned implementation code
4. **RESTART at RED** — Write the failing test first

```bash
# Stash implementation for reference (optional)
git stash push -m "orphaned-impl-before-tdd-revert"
# Then write the test first
```

### Scanning for Orphaned Implementation

Use `explorer` agent to detect violations before starting:

```bash
# Check if test file exists for the module
ls tests/ | grep <module_name>

# Check for functions/classes with no corresponding test
grep -r "def " src/<module>.py | grep -v "test_"
```

If implementation exists without test coverage: write a **characterization test** first
(tests what it currently does) to establish RED coverage, then proceed with TDD for new behavior.

---

## Scope

This skill enforces DISCIPLINE (order of operations), not framework choice.
Works with pytest, jest, go test, rspec, or any test runner.

## Integration

- **systematic-debugging** / **four-step-debug** — debug skills when test reveals unexpected failure
- **verification-before-completion** — no TDD cycle done until checklist is clear
- **code-review-interceptor** — after GREEN, trigger code quality checkpoint before REFACTOR
- **code-review** — reviewer checks that test preceded implementation
- **skill-tester** — T4 Runtime checks

## Continuous Improvement

After every invocation:

1. **Reflect** — What worked, what caused friction
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```
