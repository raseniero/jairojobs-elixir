# Architecture Overview

**Last updated:** 2026-11-29 (the deployment on Fly.io: Managed Postgres, jairojobs.com, the operator's commands)

Living document. Update when a spec adds or changes a context, boundary, or integration.
Richer diagrams live in `diagrams/src/*.puml` (rendered to `diagrams/out/*.svg`; see `docs/README.md`).

## Shape

Single Phoenix 1.8 application (`jairojobs`), server-rendered with LiveView, backed by
PostgreSQL, deployed as an Elixir release on Fly.io.

```mermaid
flowchart LR
    Browser -->|HTTP / WebSocket| Endpoint[JairojobsWeb.Endpoint]
    Endpoint --> Router[JairojobsWeb.Router]
    Router --> Live[LiveViews / Controllers]
    Live --> Contexts[Jairojobs.* contexts]
    Contexts --> Repo[Jairojobs.Repo]
    Repo --> PG[(PostgreSQL)]
    Contexts --> Mailer[Jairojobs.Mailer / Swoosh]
```

## C4 views

**Level 1 — System context**

![System context](diagrams/out/c4-context-system.svg)

**Level 2 — Containers** (live on Fly.io; CV storage not built, still TBD — spec 006)

![Containers](diagrams/out/c4-container-system.svg)

*Sources: `diagrams/src/c4-context-system.puml`, `diagrams/src/c4-container-system.puml`.*

## Layers

| Layer | Namespace | Rule |
|---|---|---|
| Web | `JairojobsWeb.*` | Routing, LiveViews, controllers, components, layouts. No business logic, no direct `Repo` calls. |
| Domain | `Jairojobs.*` | Phoenix contexts: public API for each bounded area. Owns schemas, changesets, queries. |
| Infra | `Jairojobs.Repo`, `Jairojobs.Mailer`, `Jairojobs.Release` | Adapters to Postgres and email; `Release` is what the operator runs in production, where Mix is not installed. |

## Contexts

Names come from the glossary in [spec 000](../specs/000-product-overview/spec.md).
Status becomes *Implemented* when the introducing spec is Done.

| Context | Responsibility | Introduced by spec | Status |
|---|---|---|---|
| `Jairojobs.Accounts` | Users, authentication (password + magic link), roles (candidate / employer / admin), `Scope`, admin promotion, business details of accounts that post listings | 001 | Implemented |
| `Jairojobs.Regions` | Admin-managed list of PH regions/cities: slugs, hide / show, launch-region seed; active regions are what other contexts offer users | 002 | Implemented |
| `Jairojobs.Listings` | Employer job listings, lifecycle (draft → pending → published → closed, plus rejected and taken down), salary range, free-tier limit of 3 open listings; Admin moderation (queue, approve, reject, take down, edit) and the emails about each decision; what the public may read: the lists of Published listings, search, and each listing's public address | 003, 004, 005 | Employer side (003), moderation (004) and the public pages (005) implemented |
| `Jairojobs.Profiles` | Candidate profile + CV upload | 006 | Planned |
| `Jairojobs.Applications` | Candidate applies to listing; email delivery (phase 1), on-platform tracking (phase 2) | 007, 009 | Planned |
| `Jairojobs.Billing` | Employer subscriptions; varies the open-listing limit by plan | 011 | Future |
| `Jairojobs.Gigs` (name TBD) | Freelance gig marketplace | 012 | Future |

### Context dependencies

Arrows mean "depends on / references". Keep this acyclic.

```mermaid
flowchart TD
    Accounts
    Regions
    Listings --> Accounts
    Listings --> Regions
    Profiles --> Accounts
    Applications --> Listings
    Applications --> Profiles
    Applications --> Accounts
    Billing -.future.-> Accounts
    Billing -.future.-> Listings
```

## Cross-cutting

- **Auth:** `mix phx.gen.auth` (`Jairojobs.Accounts`) with the `Scope` pattern; email + password
  **and** magic link; roles `candidate` / `employer` / `admin`. Admin created via privileged
  mechanism only. Details in spec 001.
- **Authorization:** every context function touching private data takes the current `Scope`
  first (constitution §4.3) and checks role and ownership itself; the router is never the
  only guard. The router groups LiveViews into one `live_session` per audience, each with a
  matching plug and `on_mount` hook in `JairojobsWeb.UserAuth`:

  | `live_session` | Who gets in | Routes | Since |
  |---|---|---|---|
  | `:current_user` | anyone; scope mounted if logged in | sign-up, log-in; the public lists of jobs, `/` and `/jobs/<region>` (005) | 001 |
  | `:require_authenticated_user` | any logged-in account | `/users/settings` | 001 |
  | `:require_admin` | Admins | `/admin`, `/admin/regions…`, `/admin/listings…` (004) | 001 (first used by 002) |
  | `:require_poster` | Employers and Admins | `/my/listings…`, `/my/business` | 003 |

  A visitor is sent to log in and returned afterwards; a signed-in account without the
  right role is sent home with a message.

  Not every public page is a LiveView. A listing's public page,
  `/jobs/<region>/<listing>` (spec 005), is a controller route in the same scope and
  `:browser` pipeline, outside any `live_session`: it must be able to answer "gone",
  "moved" and "not found", and nothing on it needs a live connection. The pipeline puts
  `current_scope` on the connection, as for every page.

  `/sitemap.xml` (spec 005) goes through no pipeline at all: it is XML for search
  engines, with no session, no cookie and no layout.
- **Background jobs:** none. Evaluate Oban via ADR when a spec needs it (constitution §5).
- **Email:** Swoosh; local adapter in dev (`/dev/mailbox`); Resend in production from
  `hello@jairojobs.com` (ADR-0005). Sent by a notifier module beside the context that owns
  the event (`Accounts.UserNotifier`, `Listings.ListingNotifier`), after the change it
  reports has been committed, so a mail failure never undoes it. A context cannot build web
  addresses: the screen passes in a function that does.
- **File storage (CVs):** TBD in spec 006 (local disk vs object storage).
- **Search engines and chat apps (spec 005):** they only read. A public page says what it
  is in its `<head>` (`JairojobsWeb.Seo`): a description, its one address, the text
  preview of a shared link, and a listing's job details in the format search engines
  publish. Narrowed lists, a hidden region's list and a listing that is no longer listed
  ask not to be listed; the last is answered as "gone". Nothing is sent to anyone, and no
  third-party script is on any page.
- **Observability:** Phoenix LiveDashboard at `/dev/dashboard` (dev only).

## Request flow (typical LiveView page)

1. Router matches a `live` route inside a `live_session` (applies auth hooks).
2. `mount/3` loads data via a context function scoped to the current user.
3. Events → `handle_event/3` → context function → `{:noreply, socket}` with updated assigns.
4. PubSub broadcasts (if any) → `handle_info/2` → re-render.

## Deployment

Live at `https://jairojobs.com` since 2026-11-27: an Elixir release in a Docker image on Fly.io
([ADR-0003](../decisions/0003-fly-io-deployment.md)), with Fly Managed Postgres
([ADR-0007](../decisions/0007-fly-managed-postgres.md)). Commands are in the README, "Production".

- **App:** `jairojobs` in `sin`, one machine, described by `Dockerfile` and `fly.toml`. The
  machine may stop when nothing is connected and starts on the next request. With one machine,
  a deploy refuses requests for a few seconds.
- **Database:** `jairojobs-db`, Postgres 17, Developer plan, reachable only on Fly's private
  network. It pauses after 15 minutes with no client, so the production Repo is set to wait
  for it to wake (`config/runtime.exs`). Fly keeps one daily backup for one day, with no
  point-in-time restore ([ADR-0008](../decisions/0008-correct-backup-retention.md)).
- **Migrations:** run before each release takes over (`release_command` in `fly.toml`,
  `Jairojobs.Release.migrate/0`).
- **Addresses:** every full address is built from `PHX_HOST` (`jairojobs.com`). The hosts in
  `REDIRECT_HOSTS` (`www.jairojobs.com`, `jairojobs.fly.dev`) are sent there with a 301 by
  `JairojobsWeb.Plugs.CanonicalHost`, first in the endpoint, because the LiveView socket
  accepts only the configured host.
- **Operator's commands:** `Jairojobs.Release` seeds the launch regions and promotes or demotes
  Admins, run through `fly ssh console` (REQ-001-10, REQ-002-5).
- **Incoming mail:** mail to `@jairojobs.com` goes to Resend's incoming-mail service. The app
  does not read it.
