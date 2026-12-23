# Controle Aulas

**A lesson and payment management system for a private tutor, built around one question: what happens between teaching a lesson and being paid for it?**

I took this project from a problem in my own work to a product in use: requirements, product decisions, acceptance criteria and releases. The code was written with AI and judged by tests, reviews and those criteria.

[Case study](docs/CASE_STUDY.md) · [Architecture](docs/ARCHITECTURE.md) · [Video (MP4)](https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4) · [Leia em português](README.pt-BR.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="Finance screen on desktop and weekly agenda on a phone, both with synthetic data">
</picture>

<sub>Real application screens, synthetic data only. The interface is in Portuguese; the phone outline is added for presentation.</sub>

## The problem

I study Electronic and Computer Engineering at the Federal University of Rio de Janeiro (UFRJ). For about two and a half years I have also taught private lessons in mathematics, physics and chemistry, to students from middle school to the first years of an engineering degree.

As the number of students grew, so did the work of keeping track: recurring and one-off lessons, different addresses, and students who pay after each lesson, by the week or by the month. Google Calendar handled my appointments, but I wanted a more personal tool that connected each lesson to its payment. That is how Controle Aulas began.

A lesson is not just a time slot: it has an agreed price, it can repeat, move or be cancelled, and it may be taught before the money arrives. A calendar knows when it happens. A bank statement knows when money came in. Neither knows which payment settles which lesson.

## The solution

Each lesson is both an appointment and a financial fact, so the system answers three separate questions:

- **How much did I earn?** By the date of the lesson.
- **How much came in?** By the date of the payment.
- **What is still owed?** Lessons already taught and not yet paid.

It also works with tools I already used. Lessons are added to Google Calendar by hand, through a pre-filled link or, for recurring lessons, an `.ics` file, and addresses open in Google Maps.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/cash-vs-accrual-dark.svg">
    <img src="assets/diagrams/cash-vs-accrual-light.svg" width="640" alt="A lesson worth R$ 260 taught on 25 November and paid on 2 December. Accrual counts it in November, cash counts it in December, and it is owed at the end of November.">
  </picture>
</p>

## Engineering highlights

1. **No stored balance to go stale.** What a student owes is computed from the lesson and its active payments. SQL and TypeScript versions of the rule are compared by a test.
2. **A repeated request does not create a second payment.** Each payment runs in one database transaction with a row lock, a unique request key and a ceiling check. [How it works](docs/ARCHITECTURE.md#recording-a-payment)
3. **Corrections keep their history.** An early Undo deleted the payment. A review rejected it, and the application now voids the entry instead. [The full story](docs/CASE_STUDY.md#the-undo-button-that-worked-too-well)
4. **Recurring lessons with real exceptions.** Weekly and biweekly series, where one occurrence can move or be cancelled without breaking the rest, plus `.ics` export.
5. **A faster version was turned down for security.** It would have kept accepting a revoked session key for too long. [What was kept instead](docs/AI_ASSISTED_DEVELOPMENT.md#the-optimisation-that-was-turned-down)

## Product preview

<p align="center">
  <a href="https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4"><img src="assets/demo/controle-aulas-preview.webp" width="800" alt="Animated preview: a pending lesson is paid in full and the finance screen updates"></a>
</p>

A pending lesson is paid in full, and the finance screen follows. [Download the full video](https://github.com/juliomenescal/controle-aulas-case-study/raw/main/assets/demo/controle-aulas-demo.mp4) (MP4, 74 seconds, 5.7 MB, no sound), recorded in the real application with synthetic data.

| Taught, not paid | Paid a week later | Corrected by voiding |
|:---:|:---:|:---:|
| <img src="assets/screenshots/lesson-pending.png" width="240" alt="Lesson of 9 December, R$ 260, payment pending"> | <img src="assets/screenshots/lesson-paid-late.png" width="240" alt="Lesson of 25 November, R$ 260, paid on 2 December"> | <img src="assets/screenshots/payment-void.png" width="240" alt="Lesson paid once, with an earlier entry shown as voided"> |
| The usual kind of pending amount | Settled in full, in another month | Exceptional: a wrong entry stays visible |

Full-size screenshots: [pending lesson](assets/screenshots/lesson-pending.png) · [paid a week later](assets/screenshots/lesson-paid-late.png) · [voided entry](assets/screenshots/payment-void.png)

![Finance screen listing lessons taught and still unpaid, next to the monthly summary](assets/screenshots/receivables.png)

## Where the evidence is

| Area | What to look for | Document |
|---|---|---|
| Product | A real routine turned into requirements, decisions and corrections | [Case study](docs/CASE_STUDY.md) |
| Backend | Transactions, locks, repeated requests and access rules | [Architecture](docs/ARCHITECTURE.md) |
| Financial logic | Cash and accrual, amounts in integer cents, traceable corrections | [Case study](docs/CASE_STUDY.md#one-lesson-two-months) |
| Trade-offs | What was chosen, and what each choice cost | [Engineering decisions](docs/ENGINEERING_DECISIONS.md) |
| Quality | What each group of tests proves, and what it does not | [Quality assurance](docs/QUALITY_ASSURANCE.md) |
| Working with AI | Roles, approval criteria and rejected versions | [AI-assisted development](docs/AI_ASSISTED_DEVELOPMENT.md) |

## Architecture

Built with Next.js 16, React 19, TypeScript, PostgreSQL, Supabase and Tailwind CSS 4, and hosted on Vercel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/architecture-dark.svg">
    <img src="assets/diagrams/architecture-light.svg" width="640" alt="Browser, Next.js server with proxy, read path and write path, and Supabase with Auth and PostgreSQL">
  </picture>
</p>

One Next.js application and one PostgreSQL database. Payment rules that must survive a slow network or a double tap live in the database. More in [Architecture](docs/ARCHITECTURE.md) and [Engineering decisions](docs/ENGINEERING_DECISIONS.md).

## Performance

| Metric | Before | After | Change |
|---|---:|---:|---:|
| Initial JavaScript, Finance screen (gzip) | 319 KiB | 183 KiB | −43% |
| Server response, Week screen | 506 ms | 257 ms | −49% |
| Server response, Finance screen | 543 ms | 299 ms | −45% |

Laboratory results, not production. Server figures use a simulated database at 100 ms per query; at 30 ms the reductions are 44% and 35%. [Method and limits](docs/PERFORMANCE.md)

## Reliability and testing

355 automated tests, all executed and passing on 23 December 2026: 220 for business rules, 86 for the database, 25 for the interface, 14 end to end and 10 for concurrency and data isolation. Coverage is not measured and there is no CI pipeline. [What each group proves](docs/QUALITY_ASSURANCE.md)

## My role and the use of AI

The code was written with Claude Code, and Codex reviewed selected versions separately. I identified the need, defined requirements and expected behaviour, set priorities and acceptance criteria, evaluated results, and decided what was approved, rejected or released. Both tools are AI, so these reviews are not external human audits. [How the process worked](docs/AI_ASSISTED_DEVELOPMENT.md)

## Privacy

The live application holds real information about real students, so its address, code and data are not published here. Every student, amount and address shown was invented for this repository. [Details](docs/PRIVACY.md)

## Project status

A personal project, in use by one person: me. The source code is private and is not part of this repository, which documents the work as a portfolio case.

**Rights.** All rights reserved. You may read and link to this material. No licence is granted to reuse the text, images or application. The diagrams embed a subset of the [Geist](https://github.com/vercel/geist-font) typeface, which has its own licence ([SIL Open Font License 1.1](https://openfontlicense.org/open-font-license-official-text/)).
