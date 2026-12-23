# Engineering decisions

[Back to the overview](../README.md)

Each entry gives the context, what was chosen and what it cost. The technical solutions were developed with AI assistance; see [AI-assisted development](AI_ASSISTED_DEVELOPMENT.md) for who did what.

## 1. Compute what is owed instead of storing it

**Context.** Lessons change: they are cancelled, repriced, moved. A stored balance would need updating each time.
**Decision.** No receivables table. The balance comes from the lesson and its active payments.
**Cost.** No due dates or invoice numbers, and the rule has to be fast enough to run on every read.

## 2. Void payments, do not delete them

**Context.** Undo removed the payment and its history.
**Decision.** Keep the row, mark it as voided, exclude it from totals.
**Alternative.** A reversing entry with its own date, as in accounting. It is more complete, and more than this project needs.
**Cost.** A month already reviewed can change when one of its payments is voided. There is no period closing.

## 3. Put payment rules in the database

**Context.** Phones retry, users double tap, and two requests can arrive together.
**Decision.** Lock, key, balance and ceiling run in one transaction.
**Cost.** Logic in SQL is harder to read for some teams and needs its own tests.

## 4. Write the balance rule twice and compare

**Context.** SQL lists every open lesson efficiently, while TypeScript builds the dashboard.
**Decision.** Keep both, with a test that compares them on 120 random lessons.
**Cost.** Any change to the rule touches two places.

## 5. Store each recurring lesson

**Context.** A calculated occurrence has nowhere to keep a price, a status or a payment.
**Decision.** Generate real lessons about ten weeks ahead.
**Cost.** Generation must be repeatable without duplicates, and a cancelled occurrence must be kept.

## 6. Drop the Google Calendar API

**Context.** The first version had code for a direct integration. It meant tokens to protect and configuration to maintain, and it was only ever tested with simulations.
**Decision.** Replace it with links and `.ics` files.
**Cost.** Changes made later must be updated by hand in the external calendar.

## 7. Never trade key revocation for speed

**Context.** After hours idle, opening the app waited for the public keys that verify the session.
**Decision.** Start fetching them earlier and keep the library's own ten-minute validity. Do not store them anywhere else.
**Cost.** A smaller gain than the rejected version, which held keys for longer.

## 8. Defer charts instead of removing them

**Context.** The finance screen loaded the chart library before showing any number.
**Decision.** Load charts and sliding panels when needed.
**Cost.** Someone who scrolls to the charts still downloads them. Total transfer on that screen did not fall.

## 9. Turn off a build cache that could not be trusted

**Context.** A release reported success and served old CSS. Two of four builds reproduced it.
**Decision.** Disable the bundler's disk cache for production builds. Five builds without it showed no recurrence.
**Cost.** Slower builds. The sample is small: it points to the cause without proving it statistically.
