# Architecture

[Back to the overview](../README.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/architecture-dark.svg">
    <img src="../assets/diagrams/architecture-light.svg" width="640" alt="Browser, Next.js server on Vercel with proxy, read and write paths, and Supabase with Auth and PostgreSQL.">
  </picture>
</p>

## Components

| Part | Responsibility |
|---|---|
| **Browser** | React interface, installable on the phone. No service worker, so it needs a connection |
| **Proxy** | Renews the session, checks its signature and applies the allowlist before a page is served |
| **Read path** | Server Components call data queries, then pure calculation rules, then render |
| **Write path** | Server Actions validate input with Zod, confirm the user, then call the database |
| **PostgreSQL** | Constraints, triggers, transactional functions and Row Level Security |

It is one application and one database on purpose. A single user does not need queues, microservices or a separate API.

## Who can see what

Access is checked more than once because each check covers a different mistake:

1. The proxy turns away anyone without a valid session or outside the allowlist. In production an empty list means nobody gets in.
2. Private pages and actions confirm the user again on the server.
3. Row Level Security limits each user to their own rows, including inside the database functions, which run with the caller's permissions.

Tests with two users confirm that one cannot read, pay, void or link records belonging to the other.

## The lesson

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/lesson-lifecycle-dark.svg">
    <img src="../assets/diagrams/lesson-lifecycle-light.svg" width="640" alt="Scheduled, payment pending and paid, plus cancelled, rescheduled and reopened.">
  </picture>
</p>

| What the user sees | What is stored |
|---|---|
| Scheduled | Status `scheduled`, time still ahead |
| To confirm | Status `scheduled`, time already past |
| Payment pending | Status `completed`, active payments below the price |
| Paid | Status `completed`, active payments equal to the amount due |
| Cancelled or not held | Its own status, with an optional fee |

![Student profile with totals, fixed schedule and lesson history](../assets/screenshots/student-profile.png)

The status has four fixed values. The payment situation is never stored. This is not a formal state machine: some transitions are free, so that mistakes can be corrected, while the one-tap flow checks the expected state before it changes anything.

## Money

- Amounts are integers in cents.
- The price is copied to the lesson when it is created. Changing a student's rate does not rewrite the past.
- Amount due = the price, or the fee if the lesson was cancelled or not held.
- Balance = amount due − active payments, never below zero.
- Lesson dates are calculated in the São Paulo time zone. A payment date is a plain calendar date.

One payment belongs to exactly one lesson, so a transfer covering four lessons is entered as four payments.

## Recording a payment

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/payment-integrity-dark.svg">
    <img src="../assets/diagrams/payment-integrity-light.svg" width="640" alt="A payment request goes through a lock, a key check, a balance calculation and a ceiling check in a single transaction.">
  </picture>
</p>

In simplified form:

```text
begin
  lock the lesson
  if this request key was already used:
      same lesson   → return the existing payment
      other lesson  → refuse
  balance = amount due − sum(active payments)
  if nothing is due → refuse
  insert the payment
  trigger: refuse if active payments exceed the amount due
commit
```

What each step is for:

| Situation | Protection |
|---|---|
| The network drops and the phone sends the request again | Unique request key |
| Two taps arrive as two different requests | Lock plus a fresh balance |
| Two devices act on the same lesson | Lock; one-tap requests also state what the screen was showing |
| A larger amount is typed by mistake | Ceiling check in the database |
| Something fails halfway | The whole transaction is undone |

**Limits.** The ceiling is checked when a payment is written. If a price is lowered later, the excess appears as credit. A repeated key returns the first payment even if the second request carried another amount.

## Correcting a payment

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/payment-void-dark.svg">
    <img src="../assets/diagrams/payment-void-light.svg" width="640" alt="Voiding keeps the original entry visible and out of the totals.">
  </picture>
</p>

Voiding uses the same locking order as recording, so the two operations wait for each other instead of colliding. The day the money had been counted loses that amount, and the lesson becomes pending again.

## Recurring lessons

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/recurrence-dark.svg">
    <img src="../assets/diagrams/recurrence-light.svg" width="640" alt="A weekly rule, its occurrences, and the matching entries in the .ics file.">
  </picture>
</p>

- Weekly and biweekly rules, on one or more weekdays.
- Occurrences are created about 70 days ahead when the week is opened. There is no scheduled job.
- Two unique indexes make generation safe to repeat.
- Edits apply to one lesson or to that lesson and the following ones.
- Overlapping lessons produce a warning the user can accept.

Calendar integration is one-way and manual: a pre-filled Google Calendar link or an `.ics` file. The application does not read or update external calendars.

## Trade-offs accepted

| Choice | Gain | Cost |
|---|---|---|
| Rules in SQL and TypeScript | Atomic writes and fast screens | Two implementations to keep aligned, compared by a test |
| No persistent data cache | Figures are recalculated from new server reads | Every screen depends on the network, and separate reads do not share one transactional snapshot |
| Lessons generated on read | No scheduled job to run | A read can trigger a write |
| Manual calendar | No external credentials to protect | No automatic updates |

The reasoning is in [Engineering decisions](ENGINEERING_DECISIONS.md).
