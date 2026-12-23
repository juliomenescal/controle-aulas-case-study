# AI-assisted development

[Back to the overview](../README.md)

The code in this project was written with AI. This page explains who did what, and why that did not mean accepting whatever was generated.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/diagrams/ai-workflow-dark.svg">
    <img src="../assets/diagrams/ai-workflow-light.svg" width="640" alt="The owner defines the need, Claude Code implements, automated checks run, Codex reviews selected versions, and the owner approves or rejects.">
  </picture>
</p>

## Roles

| Who | Contribution |
|---|---|
| **Me** | The idea, the problem, requirements, expected behaviour, product priorities, acceptance criteria, evaluation of results, and approval or rejection of changes and releases |
| **Claude Code** | Implementation, tests, fixes and technical proposals |
| **Codex** | Separate reviews of selected versions, including the ones that blocked a release |

I do not claim to have written the code by hand or to have run every check personally. The initial architecture and stack came out of the assisted process.

## How requirements became software

Requirements came from a real tutoring routine and became observable behaviour. A lesson taught last month and paid today does not change last month's earnings. A double tap does not record two payments. A cancelled lesson leaves the agenda but not the history.

The approval criteria looked at expected behaviour, automated checks, open blocking findings, and whether the change weakened security, privacy or financial history to gain something else.

## What the reviews changed

| Finding | Outcome |
|---|---|
| Undo deleted payments | NO-GO. Replaced by voiding |
| Calendar export ignored rescheduled lessons | Same review. Fixed, with tests |
| An access rule did not check the recurring series | Fixed. The suggested fix compared a column with itself and was always true, which Claude Code caught while applying it |
| A performance claim could not be reproduced | The claim is not used here |

The third row is worth a second look: the review was useful and also partly wrong. Neither tool was the final authority.

## The optimisation that was turned down

**The goal.** After hours without use, opening the app was slow. Part of the wait was fetching the public keys used to verify the session.

**The fast version.** It stored those keys in a longer-lived cache.

**The problem.** Keys can be revoked. With that cache, a key revoked by the authentication service could still have been accepted long after it stopped being valid.

**The decision.** Rejected and removed before release. A faster opening does not justify accepting a credential that should no longer work.

**What was kept.** The app starts the same request earlier, while the session is being renewed, and does not extend how long a key is trusted. The library can still trust a key it already holds for up to ten minutes, so revocation is not instant. After that, if the key service is unavailable, the user gets an error, not an old key. Tests cover this behaviour, so a later change cannot quietly bring the cache back.

The gain is smaller, and that was accepted.

## What this shows, and what it does not

It shows a process: turning a need into requirements, judging results against them, and stopping a change that looked good on the surface.

It does not show hand-written code or an audit by independent people, and it does not suggest that AI review replaces them.
