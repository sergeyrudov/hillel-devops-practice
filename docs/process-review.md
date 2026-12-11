# Team Process Review: CALMS and DORA

## Context

A team of 6 (4 devs, 1 QA, 1 lead), Scrum, 2-week sprints.

## Path of one change

| # | Step | Who | Work | Wait |
|---|---|---|---|---|
| 1 | Backlog → sprint planning | Lead | 1 h | ~5 days |
| 2 | Development | Dev | 1 day | ~1 day (9 tasks for 4 devs) |
| 3 | CI unit tests | CI | 25 min | — |
| 4 | Code review | Dev | 30 min | 2–3 days |
| 5 | Manual regression on staging | QA | 2 days | ~4 days (release batch, staging queue) |
| 6 | Deploy, 23 manual steps | One engineer only | 2 h | ~1 day (Thursday window) |

Longest wait: between merge and prod, then code review.

## CALMS

- **Culture 2/5** — after the payment outage they looked for who "pressed the wrong button"; no postmortem.
- **Automation 2/5** — only unit tests in CI; regression and deploy are manual.
- **Lean 2/5** — review takes 2–3 days, 9 tasks in progress for 4 devs, one shared staging with a queue.
- **Measurement 1/5** — just an uptime ping; the last outage was found via the support chat.
- **Sharing 1/5** — only one engineer can deploy, the wiki is a year old, no postmortems or runbooks.

## DORA

| Metric | Value | How |
|---|---|---|
| Deployment frequency | ~1/week (5 in Nov) | measured |
| Change lead time | ~2 weeks | estimated |
| Change fail rate | ~60% (3 of 5) | estimated |
| Rework rate | 40% (2 of 5) | measured |
| Recovery time | 3 h | measured |

**Weakest spot:** Measurement + Sharing → high change fail rate and slow recovery. No monitoring means failures are found late; one deployer means big weekly batches that break.

## Improvements

1. Alerts on 5xx and failed payments + one-command rollback → recovery time from 3 h to under 30 min.
2. Deploy script in CI + a second person who can deploy → higher deployment frequency, shorter lead time.
3. Automated payment regression in CI + WIP limit of 2 per dev → lead time minus 2–3 days, lower change fail rate.
