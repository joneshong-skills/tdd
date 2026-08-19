# Common TDD Rationalizations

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
