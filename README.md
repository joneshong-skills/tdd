<h1 align="center">TDD</h1>

<p align="center">
  <a href="README.md"><b>English</b></a> |
  <a href="README.zh.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/joneshong-skills/tdd/blob/main/LICENSE"><img src="https://img.shields.io/github/license/joneshong-skills/tdd?style=flat-square" alt="License"></a>
  <a href="https://github.com/joneshong-skills/tdd/stargazers"><img src="https://img.shields.io/github/stars/joneshong-skills/tdd?style=flat-square" alt="Stars"></a>
  <img src="https://img.shields.io/badge/version-1.1.0-blue?style=flat-square" alt="Version">
</p>

<p align="center">Test-Driven Development enforcer -- write the test first, watch it fail, write minimal code to pass, clean up.</p>

---

## Features

- **Red-Green-Refactor State Machine** -- enforces the canonical TDD cycle with explicit gate checks between phases
- **Iron Law Enforcement** -- no production code without a failing test first; violations trigger immediate revert
- **Strict Mode** -- optional `--strict` flag activates violation scanning, orphaned implementation detection, and enforced revert protocol
- **Bug Fix Pattern** -- structured workflow for reproducing bugs with failing tests before applying fixes
- **Agent-Delegated Phases** -- worker agent handles RED/GREEN/REFACTOR, reviewer validates tests, explorer scans for violations
- **Verification Checklist** -- built-in checklist ensuring test-before-implementation, proper failure reasons, minimal code, and no regressions

## Usage

**Trigger phrases**: "TDD", "test-driven", "red green refactor", "write tests first", "enforce TDD", "strict TDD"

```bash
# Standard TDD cycle
tdd "user registration validates email format"

# Strict enforcement mode
tdd "payment processing handles refunds" --strict

# Bug fix with TDD
tdd "fix: login fails when email has uppercase"
```

## Workflow

1. **RED** -- Write ONE minimal test for ONE behavior; run it and confirm it fails because the feature is missing (not syntax/import errors)
2. **GREEN** -- Write the minimum code to make the new test pass; verify all existing tests still pass; remove any line that could be deleted without breaking tests
3. **REFACTOR** -- Clean up (remove duplication, rename, extract helpers) without adding new behavior; all tests must stay green after every change
4. **REPEAT** -- Return to RED with the next behavior; if implementation was written without a failing test, REVERT and restart at RED

## Integration

| Skill | Relationship |
|-------|-------------|
| **systematic-debugging / four-step-debug** | When a test reveals unexpected failure |
| **verification-before-completion** | No TDD cycle is done until the checklist is clear |
| **code-review-interceptor** | After GREEN, triggers a quality checkpoint before REFACTOR |
| **skill-tester** | T4 runtime checks |

## Installation

1. Clone or copy the skill directory to `~/.claude/skills/tdd/`
2. The skill is auto-discovered by Claude Code via `SKILL.md`
3. Optional: review `references/rationalizations.md` for common TDD excuses and rebuttals

## License

[MIT](LICENSE)
