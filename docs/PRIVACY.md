# Privacy

[Back to the overview](../README.md)

Controle Aulas is in use and holds information about real students. This repository was written from scratch so that none of it could end up here.

## What is not here

The source code and its history, the address of the live application, credentials, database copies, project identifiers, internal reports, and any information about real students, lessons or payments.

## Where the screenshots and video come from

They show the real application running in a separate environment:

1. A clean copy of one version, with no environment files.
2. A new local database, empty except for the application's structure.
3. A demonstration account that exists only in that database.
4. Data created for this repository. Nothing was exported from the real system or adapted from it.
5. A browser session limited to the local machine, with no external requests.

The environment was discarded afterwards. For the video, the clock was fixed on 23 December 2026 and a cursor was drawn to follow the real mouse events, because the recording browser does not show one. The payment in the video was actually written to that database.

## The synthetic data

Six fictitious students have common Brazilian names: João, Lucas, Julia, Rafael, Gabriel and Ana. The names were chosen without consulting real records, so any match with a real person is a coincidence. The only address is "Rua Fictícia, 10", and no phone numbers or emails appear.

The scenario follows how the application is normally used:

| | |
|---|---:|
| Completed lessons | 122 |
| Active payments, all in full | 118 |
| Partial payments | 0 |
| Completed lessons awaiting payment | 4 (R$ 650) |
| Payments received in a later month than the lesson | 7 |
| Voided payments | 1 |

Prices and totals are invented and say nothing about real income. The totals on screen were compared with a separate calculation in the database.

## Interactive demo

There is none. A public demo would need its own project and its own data, fully separate from the live application. Nobody will be given access to the real one for evaluation.

## Found something?

If you notice anything here that looks like real personal information, please open an issue without repeating the information itself.
