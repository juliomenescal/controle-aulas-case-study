# Quality assurance

[Back to the overview](../README.md)

## What was executed

All results are from 23 December 2026, on isolated copies of the same version, without production credentials. The 355 tests passed across separate runs, not in a single one, and the last two groups used the disposable stack. The test runner output for all five groups is kept privately.

| Group | Tests | Passed | Runs against |
|---|---:|---:|---|
| Business rules | 220 | 220 | Pure functions, synthetic data |
| Database | 86 | 86 | PostgreSQL in WebAssembly, with the project's real migrations |
| Interface | 25 | 25 | Chromium, desktop and phone sizes, sample data in memory |
| End to end | 14 | 14 | The full application with login, in development mode, on a disposable local Supabase stack |
| Concurrency and isolation | 10 | 10 | Real parallel requests to the same disposable stack |
| **Total** | **355** | **355** | |

Type checking, linting and the production build also completed without errors.

One end-to-end test creates the test account. Its first run failed because the local stack had email confirmation turned off, unlike the environment it was written for. It passed once confirmation was enabled. No application code changed.

## What each group can prove

**Business rules** cover amounts, dates, time zones, periods and calendar files. They do not know that a database exists.

**Database** tests run the real migrations, so constraints, triggers and Row Level Security are exercised. Authentication is simulated and there is only one connection, so they say nothing about simultaneous requests.

**Concurrency** tests fill that gap:

- Five simultaneous payments for one lesson, each with its own key: exactly one is recorded.
- Five simultaneous retries with the same key: one payment, and successful requests all receive that same payment.
- Simultaneous amounts that would exceed the price: the excess is refused.
- Five simultaneous voids: one takes effect, and none fails.
- Voiding and paying at the same time: the total never exceeds the amount due.

**End to end** tests follow the daily flow: scheduled, payment pending, paid, plus login, voiding, calendar export and narrow screens.

## Tests worth reading about

| Test | Why it exists |
|---|---|
| SQL and TypeScript give the same balance | Two implementations of one rule must not drift apart |
| Earned = received for the lesson + pending | Protects the meaning of the main figures |
| Voiding fails halfway | The payment must stay active, not half voided |
| A user links a lesson to another student's series | Regression test for an access rule that was corrected |
| Each active lesson appears once in the `.ics` file | Regression test for exports that ignored rescheduled lessons |
| Session keys never enter a persistent cache | Protects a security decision from a future optimisation |

## AI reviews

Selected versions were reviewed by Codex, separately from the implementation. Some received a NO-GO and were corrected before release. These reviews found real problems, and one proposed fix was itself wrong and had to be corrected.

They are reviews by an AI tool working from project context. They are not an external human audit, a certification or a penetration test.

## Not covered

- Code coverage is not measured, so no percentage is given.
- There is no continuous integration. Checks are run by hand.
- Interface tests use Chromium emulating a phone, not Safari on an iPhone.
- Calendar files are checked by the project's own cases, not by an external validator.
- Load and scale were not tested.
