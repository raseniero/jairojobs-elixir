# 0008 — Correction to ADR-0007: the Developer plan keeps one day of backups

**Status:** Accepted
**Date:** 2026-11-29
**Supersedes:** ADR-0007, in part (its statement about backups; the rest stands)
**Superseded by:** —

## Context

ADR-0007 says the Developer plan of Fly Managed Postgres keeps "a daily backup kept for ten
days". That is the figure for the larger plans. Fly's page for the Developer plan says one full
backup a day, kept for **one day**, with no point-in-time restore
(https://docs.fly.io/postgres/developer-plan.md, read 2026-11-27). On 2026-11-29 Fly listed one
backup for `jairojobs-db`.

The choice of Managed Postgres was made with the wrong figure in view, so it is recorded here
rather than left to be found when a restore is needed.

## Decision

- Production stays on the Developer plan while the site is in development, with one day of
  backups.
- Before data that cannot be lost is kept there, the owner decides between moving to a plan
  that keeps backups longer and taking our own (`pg_dump`). It is listed in `TODO.md`.

## Consequences

**Positive**
- The recorded risk matches the real one.

**Negative / trade-offs**
- Damage noticed more than about a day later cannot be undone from Fly's backups.

## Alternatives considered

- **Edit ADR-0007** — rejected; an accepted ADR is not edited (`docs/README.md`, ADRs).
- **Move to the Basic plan now** — it keeps backups for ten days and restores to a point in
  time, at $38 a month; not justified while the site is in development.
