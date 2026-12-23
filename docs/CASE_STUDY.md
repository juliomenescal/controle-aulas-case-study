# Case study

[Back to the overview](../README.md)

This is the story of how a scheduling problem turned out to be a problem of states, dates and money, and of the corrections made along the way.

## The need

I study Electronic and Computer Engineering at UFRJ, the Federal University of Rio de Janeiro, and for about two and a half years I have also taught private lessons in mathematics, physics and chemistry. My students range from middle school and high school to the first years of an engineering degree.

As their number grew, the routine became harder to organise. Some lessons repeat and others happen once, they take place at different addresses, and some students pay after each lesson while others pay weekly or monthly. Lessons are normally paid in full, though not always on the day they are taught. What is pending is usually a lesson already given.

I used Google Calendar for my appointments, and it did that job. What I missed was a tool shaped around my own work, where the lesson, the student, the place and the payment were connected. That is where the idea for Controle Aulas came from.

The system had to show, in one place, what is planned for the week, what has been earned, what has come in, and which lessons are still unpaid. It also had to leave room for familiar tools: lessons can be added to Google Calendar by hand, through a pre-filled link or an `.ics` file for recurring series, and an address opens in Google Maps, which takes care of directions.

<p align="center"><img src="../assets/screenshots/week-mobile.png" width="280" alt="Weekly agenda on a phone, with lessons scheduled, pending and paid"></p>

## Why a calendar was not enough

Lesson and payment are independent facts. A lesson can have been completed without the payment having arrived, and that is an ordinary situation, not an error.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/lesson-lifecycle-dark.svg">
    <img src="../assets/diagrams/lesson-lifecycle-light.svg" width="640" alt="A lesson goes from scheduled to payment pending to paid. It can also be cancelled, rescheduled or reopened.">
  </picture>
</p>

That one observation led to most of the model:

- A scheduled lesson is a forecast. It never counts as revenue.
- If its time passes and nobody confirms it, it leaves the forecast and waits for confirmation. The system does not assume it happened.
- A completed lesson is revenue on the day it was taught, and an amount owed until it is paid.
- The payment has its own date, and cash follows that date.

## One lesson, two months

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/cash-vs-accrual-dark.svg">
    <img src="../assets/diagrams/cash-vs-accrual-light.svg" width="640" alt="A lesson taught in November and paid in December appears in November for accrual and in December for cash.">
  </picture>
</p>

Take a R$ 260 lesson taught on 25 November and paid on 2 December. Asking "how much did I make in November?" has two correct answers, depending on whether the question is about work or about money. The interface shows both and explains how each figure is calculated.

![Finance screen with cash received, pending, forecast and a projection chart](../assets/screenshots/finance-desktop.png)

For any period, the amount earned, meaning the amount due for its completed lessons and any cancellation fees, equals the part already settled plus the balance still pending. That identity follows from the definitions, and a test checks it with 400 pseudo-random lessons to catch regressions. Anything paid above the amount due is credit and stays outside this sum.

Partial payments, early payments and cancellation fees are supported as well. They are rare in practice, so they shaped the rules but not the main screens.

## Series that do not behave

A weekly lesson sounds simple until one student moves Thursday to Saturday. Each occurrence needs its own price, status and payment, so occurrences are stored as real lessons, generated about ten weeks ahead.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/recurrence-dark.svg">
    <img src="../assets/diagrams/recurrence-light.svg" width="640" alt="A weekly rule with one rescheduled and one cancelled occurrence, and how each one appears in the .ics file.">
  </picture>
</p>

<p align="center"><img src="../assets/screenshots/recurrence-exception.png" width="280" alt="A recurring Thursday lesson moved to Saturday 26 December"></p>

An occurrence that moves keeps its original date in the series. One that is cancelled stays in the database, so the generator does not bring it back. A review found that the first `.ics` export ignored rescheduled lessons; the export now excludes the original time and adds the moved lesson as its own event.

## The Undo button that worked too well

Voiding a payment is a rare operation, not part of a normal day. It is also where the most instructive defect was found.

**The problem.** In an early version, pressing Undo after recording a payment deleted the row. The totals were right afterwards, and the screen looked correct.

**Why it mattered.** The record that money had been registered, and then corrected, was gone. If a figure changed, nothing would explain why.

**How it was found.** A separate review by Codex gave the version a NO-GO before release and named this as a reason.

**The change.** The application now voids the payment. The original entry stays, marked with the date and author, both set by the server. Totals count only active payments, so the lesson goes back to pending and can be paid again.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/payment-void-dark.svg">
    <img src="../assets/diagrams/payment-void-light.svg" width="640" alt="The first version deleted the entry. The current version keeps it, marked as voided, next to the correct one.">
  </picture>
</p>

**What protects it.** A voided payment cannot be edited or reactivated, an attempt to void twice changes nothing, and a lesson with payment history cannot be deleted through the application. Seventeen database tests cover voiding, including a failure halfway through and an attempt by another user.

**What it is not.** It is a traceable correction in a personal system. It is not double-entry bookkeeping or an immutable ledger.

**The principle.** Correcting a financial record should add information, not remove it.

## When faster was wrong

Two other cases came from optimisation work.

- Running reads in parallel made screens faster, but right after new recurring lessons were generated the week showed 18 lessons instead of 28. The data is now read again whenever something was generated, and a test covers it.
- A change to speed up opening the app would have kept accepting a revoked session key. It was rejected. [The details](AI_ASSISTED_DEVELOPMENT.md#the-optimisation-that-was-turned-down)

## Results

- One place for schedule, students, prices and payments, in use for real lessons.
- Earned, received and owed kept as separate figures, with their rules tested.
- 43% less initial JavaScript on the finance screen since the first week of the project, and 35% to 49% shorter server responses on the two main screens in the laboratory. [Performance](PERFORMANCE.md)
- 355 automated tests, all executed. [Quality assurance](QUALITY_ASSURANCE.md)

Time saved and errors avoided were not measured, so neither is claimed.

## Lessons that apply elsewhere

1. Ask what is a fact and what is derived. Store the first and compute the second.
2. Give every date a meaning. "When" had three answers here: planned, taught and paid.
3. Look hardest at the paths nobody uses daily. That is where the deleted payment was.
4. A correct result on screen does not prove a correct process underneath.
5. Decide in advance what a review is allowed to block.

## What is still open

No continuous integration, no offline mode, one user, and calendar export that must be repeated by hand when a lesson changes. The `.ics` files are tested by the project's own cases, not by an external validator, and there is no recorded import test on Google or Apple calendars.
