# PRPs — Product Requirement Prompts

A **PRP** is a PRD plus curated codebase intelligence plus an agent runbook: the minimum packet an implementing
agent (Claude Code) needs to ship production-ready code **in one pass**.

> A PRD says *what* and *why*. A PRP adds *where in this repo*, *with which APIs and pinned versions*, *what will
> bite you*, and *how you prove it works* — on the workstation and, for deployment work, in the lab.

This set covers the **first version** of the air-gapped two-site BigBlueButton deployment: the **Meet** web app
(*Doc › Web App › Features for the first version*) and every Setup checklist item owned by **"us"** (*Doc ›
Checklist*): the bbb-docker pin and overrides, the VM preparation script, HAProxy, the Meet container, the site
scripts, the offline bundle, the installation guide and runbooks, and the lab proofs. Items owned by **you,
security, infra, network, XA/YA/ZA, client, test or engineer** are **external dependencies**: PRPs name them as
prerequisites and never schedule them as tasks. "Not in v1" items (scheduling, invitations, per-room branding,
guest-only rooms, device certificates) are out of scope, but no PRP may block their seams (device-certificate
`verify` options in HAProxy's crt-list, D-38; a third site as configuration, P-1.1, R-6).

## How to use one

```
Implement PRPs/10-meetings-local-lifecycle.md
```

The agent must: read `CLAUDE.md` → read the PRP top to bottom → read every file in its §4 Context (always
`PRPs/ai_docs/contracts.md` first) → follow the §5 task list in order → run the §6 validation loop until every
level passes → tick the §1 definition-of-done boxes → set `status: done` in the front matter.

**Never start a PRP whose `depends_on` are not `done`.** A PRP whose Level 3 needs the lab or an external team may
be set `done` with those checks listed under *Deviations* as "needs the lab / needs a human"; the next lab run of a
later PRP (or PRP 22) closes them.

## Conventions

- **Filenames** `NN-slug.md`. `NN` is a **stable id, not a running order**. It was assigned roughly in dependency
  order; a PRP added later takes the next free number even if it runs earlier. A number never changes:
  `contracts.md`, other PRPs' `depends_on` and test names cite it. **Execution order is the Index below and each
  row's `Depends on`, never the number** (deployment PRPs 18–20 run early, beside the web app).
- **Front matter** (`id`, `title`, `status`, `depends_on`, `group`, `milestone`, `confidence`) is authoritative.
  Where a table here disagrees with a PRP's front matter, the front matter wins and the table is the bug.
- **Status** `draft` → `ready` → `in-progress` → `done`. **Milestone** `v1` for this set.
- **Template** `templates/prp_base.md`. Shared, reusable context in `ai_docs/`.
- **Section shape** (match the template): front matter · dependency notes · §1 Goal + Definition of done
  checkboxes · §2 Why (value, what it unblocks, doc/canvas/rule references) · §3 Scope in / out **with the owning
  PRP for each out** + external dependencies table · §4 Context (design references, files to read, library/image
  notes with pinned versions, a **verified gotchas** block) · §5 Blueprint (contracts used/created, ordered task
  list with exact paths, pseudocode only where the approach matters, integration points) · §6 Validation loop
  (Level 1 build/format/shellcheck, Level 2 named tests `Method_Condition_Expectation`, Level 3 run it on the
  workstation and/or the lab) · §7 Anti-patterns · §8 Open questions **with defaults** · *Contract gaps* ·
  *Deviations* (filled while building).
- **Open questions never block.** Every decision the doc leaves open sits in §8 with a default; the agent proceeds
  on the default and flags it.
- **Ownership.** Every type, table, config key, route, peer DTO and `deploy/` file a PRP creates is listed in
  `contracts.md` with that PRP as owner. A PRP never creates something another PRP owns; it extends it and says so.
- **Testing.** Every PRP's §6 conforms to PRP 01 (testing strategy): naming, fakes, traits, the encrypted temp
  database, the throwaway CA, HTML checks, shellcheck and bats, and `docs/test-plan.md` lab cases.
- **Rule ids.** Cite rules instead of paraphrasing them into a second copy that will drift:

  | Prefix | Source | Example |
  | --- | --- | --- |
  | `W-n`, `W-Tnn`, `W-Ann`, `W Q-n` | `ai_docs/web-app-spec.md` (behaviour, text, audit, open questions) | `W-62`, `W-T40`, `W-A11` |
  | `P-n`, `P Q-n` | `ai_docs/peer-and-routing.md` | `P-9.2`, `P-16.3` |
  | `B-n`, `L-n`, `B OQ-n` | `ai_docs/bbb-integration.md` (rules, lab tests) | `B-27`, `L-1` |
  | `D-n`, `O-n`, `R-n`, `T-n`, `D OQ-Dn` | `ai_docs/deployment.md` (rules, overrides, runbooks, lab tests) | `D-44`, `O-1`, `R-2` |
  | `U-n`, `A-n`, `U Q-n` | `ai_docs/ui-conventions.md` (UI, accessibility) | `U-9.4`, `A-12` |
  | `C-n`, `X-n` | `ai_docs/contracts.md` (registry rules, conflict decisions) | `X-1` |

  The product-rule table in `ui-conventions.md` §1 reuses "P-n"; never cite it — cite the W- rule instead.
- **Design doc.** Cite `docs/architecture.html` as *Doc › Tab › Section heading*; grep the heading and read the
  range. Never copy long passages into a PRP.

## Index

Rows are in **execution order**. Every `Depends on` cell is the PRP's own `depends_on` and is the complete
declared edge list. **Group** = the writer group that authored the PRP (related PRPs share a writer).

| # | PRP | Depends on | Group | Confidence |
| --- | --- | --- | --- | --- |
| 00 | [Foundation — solution scaffold, repo rules, deploy skeleton](00-foundation-scaffold.md) | — | 1 | 9/10 |
| 01 | [Testing strategy (living)](01-testing-strategy.md) | 00 | 1 | 8/10 |
| 02 | [Core domain — sites, users, rooms, audit, text, options](02-core-domain.md) | 00, 01 | 1 | 8/10 |
| 18 | [bbb-docker pin, .env template, generate-compose, image pins, overrides](18-bbb-docker-pin-env-overrides.md) | 00 | 5 | 6/10 |
| 19 | [VM preparation script, Hyper-V reference, CIS exceptions, lab definitions](19-vm-preparation-lab-network.md) | 00 | 5 | 5/10 |
| 20 | [HAProxy front door and certificate requests](20-haproxy-front-door.md) | 18 | 5 | 7/10 |
| 03 | [Data — encrypted SQLite, schema, stores, backups, retention](03-data-encrypted-sqlite.md) | 01, 02 | 1 | 7/10 |
| 04 | [Directory — LDAPS sign-in, roles, lookups, search, change password](04-directory-ldaps.md) | 01, 02 | 1 | 6/10 |
| 05 | [BBB API client — signing, create, join URL, end, getMeetings, getMeetingInfo](05-bbb-api-client.md) | 01, 02 | 2 | 8/10 |
| 06 | [Web host, shell layout and design system](06-web-shell-design-system.md) | 02, 03, 04, 05 | 4 | 8/10 |
| 07 | [Sign in, sign out, change password, roles](07-sign-in-change-password.md) | 03, 04, 06 | 4 | 7/10 |
| 08 | [Site status — local monitor, load levels, acceptingMeetings, router, cap](08-site-status-router.md) | 03, 05, 06 | 2 | 8/10 |
| 09 | [Peer API — mutual TLS, client, status and Live now feed, peer pull](09-peer-api-mtls.md) | 04, 06, 08 | 2 | 6/10 |
| 10 | [Meetings at this site — create, join, end, callback, backstop](10-meetings-local-lifecycle.md) | 04, 05, 06, 08 | 2 | 7/10 |
| 21 | [Meet container image, site rendering, install and verify scripts](21-meet-image-site-scripts.md) | 09, 18, 19, 20 | 5 | 6/10 |
| 11 | [Presentations — validation, storage, signed fetch, cleanup](11-presentations.md) | 10 | 3 | 7/10 |
| 22 | [Spike — lab proofs (BBB callback, uploads, settings mount, container)](22-spike-lab-proofs.md) | 07, 10, 11, 21 | 2 | 5/10 |
| 12 | [Starting meetings and cross-site create, join and end](12-cross-site-start-join-end.md) | 09, 10, 11 | 3 | 6/10 |
| 13 | [Rooms page — Live now, join and room password dialog](13-rooms-live-now.md) | 07, 09, 12 | 4 | 7/10 |
| 14 | [New meeting — form, Host on, load strip, cap, start dialog](14-new-meeting.md) | 11, 12, 13 | 4 | 6/10 |
| 15 | [Manage meeting — who's in, owners, room password, end](15-manage-meeting.md) | 12, 13, 14 | 3 | 7/10 |
| 16 | [Admin — Overview: sites, stop/resume, live meetings, end](16-admin-overview.md) | 07, 12 | 3 | 7/10 |
| 17 | [Admin — Audit log and Setup](17-admin-audit-setup.md) | 16 | 3 | 7/10 |
| 23 | [Offline bundle, installation guide and runbooks](23-offline-bundle-runbooks.md) | 14, 15, 17, 22 | 5 | 6/10 |

**01 is a living PRP.** It depends only on `00`, is referenced by every other PRP's §6, and is never "finished"
ahead of the rest: it builds the shared test support (`Meet.Testing`: throwaway CA, temp folder, HTML and source
scanners, options helpers), the shell test harness and `docs/test-plan.md`, and specifies the fakes that their
owning PRPs build (`TempDatabase` 03, `FakeDirectory` 04, `FakeBbbServer` 05, `MeetWebApplicationFactory` 06,
`FakePeerClient` and `PeerPairFixture` 09). Every later PRP adds cases.

**22 produces a report, not product code.** `docs/lab-proofs.md` holds a proven / not-proven table with evidence for
everything the doc says must be proven in the lab (`contracts.md` § 11). Code is written on the documented defaults
before the proofs; 22 records each result, applies small confirmed fixes (an override mount, a callback method), and
lists anything larger as a follow-up PRP. PRPs 03, 04, 05, 10, 11, 18, 19, 20 and 21 cite the proof they await in
their §8.

## Dependency graph

```
FOUNDATION                       DEPLOYMENT (runs beside the web app from the start)
00 foundation                    00 ──┬── 18 bbb-docker pin/.env/overrides ── 20 HAProxy front door
├── 01 testing strategy (living)      └── 19 VM preparation + lab definitions
└── 02 core domain (00, 01)                            │
    ├── 03 data (encrypted SQLite) ─────┐              │
    ├── 04 directory (LDAPS)            │              │
    └── 05 BBB API client               │              │
                                        ▼              │
WEB CORE   06 web host + shell (02, 03, 04, 05)        │
           ├── 07 sign in + change password (03, 04, 06)
           08 site status + router (03, 05, 06)        │
           ├── 09 peer API mTLS (04, 06, 08) ──────────┼──► 21 Meet image + site scripts (09, 18, 19, 20)
           └── 10 meetings at this site (04, 05, 06, 08)        │
               └── 11 presentations (10)                        │
                   ├──────────────────────────────────────► 22 lab proofs (07, 10, 11, 21)
                   └── 12 start + cross-site (09, 10, 11)              │
PAGES                  ├── 13 Rooms / Live now (07, 09, 12)            │
                       │   ├── 14 New meeting (11, 12, 13)             │
                       │   └── 15 Manage meeting (12, 13, 14)          │
                       └── 16 Admin Overview (07, 12)                  │
                           └── 17 Admin Audit + Setup (16)             │
HANDOVER                                   23 bundle + guide + runbooks (14, 15, 17, 22) — last
```

The graph draws the spine; **the Index's `Depends on` column is the complete edge list** (some edges, such as
13 ← 07, are drawn only once).

**Critical path to v1:**
`00 → 01 → 02 → 03 → 06 → 08 → 10 → 11 → 12 → 13 → 14 → 15 → 23` (04 and 05 must finish before 06; 09 runs beside
10; 16–17 run beside 14–15; the deployment chain `18 → 20 → 21 → 22` must finish before 23 and should start on day
one, because lab VMs and certificates from infra and security sit on the project's real critical path).

## Demoable milestones

| After | What can be shown | Plan phase gate (*Doc › Implementation Plan*) |
| --- | --- | --- |
| 07 | Sign in with a lab AD account (or the fake directory), change password, sign out (the Rooms page arrives with 13) | — |
| 21 | Lab VM Y, then X, built only from the repo scripts: BBB answers `getMeetings` through `https://y.bbb.internal`, Meet is healthy, the two Meets fetch each other's `site-status` over mutual TLS | Phase 2 (BBB at a lab site) |
| 14 | An organiser starts a meeting (Automatic or picked site), it appears in Live now at both sites, owners join as moderator, others with the room password as viewer, cross-site, and the room disappears when the meeting ends | Phase 2–3 ("a meeting works at one lab site", then cross-site) |
| 17 | The whole first-version feature list: Manage meeting, Admin Overview, Audit log with CSV, Setup | Phase 3 (web app end to end) |
| 23 | Offline bundle, installation guide and runbooks ready for the air-gap rehearsal by an engineer [engineer, infra] | Phase 4 (rehearsal) |

## Shared context (`ai_docs/`)

| File | Contents |
| --- | --- |
| `contracts.md` | **The authoritative registry.** Conflict decisions (X-1 … X-19), solution layout and pinned technology, every public type with file, owner and "extended by", the seam signatures (room store, directory, BBB client, status board, host-side meetings, home-side gateway, peer client), background schedule, every SQLite table and column, every configuration key and Docker secret, the peer API routes and DTOs, web routes, every `deploy/` artefact with its owner, and the lab proofs consumed later. Read it first. |
| `web-app-spec.md` | Product rules for Meet (W-1 … W-143): pages, roles, sign-in, change password, Live now, joining, New meeting, routing and the start dialog, Manage meeting, ending and deleting rooms, Admin, audit events (W-A), the text catalogue (W-T), known discrepancies, open questions, external dependencies. |
| `peer-and-routing.md` | Multi-site behaviour (P-1 … P-21): names and HAProxy SNI, mutual TLS, acting user, wire conventions and error codes, every peer endpoint, local monitor, peer pull and staleness, load levels, acceptingMeetings, routing, cross-site create and join, configuration, site-down cases, audit of peer activity, required tests. |
| `bbb-integration.md` | Everything Meet does with BBB 3.0 (B-1 … B-42): allowed calls, checksum signing with golden vectors, create and join parameters, the end-of-meeting callback and its token, the getMeetings backstop, presentations, limits, the bbb-docker settings the client relies on, lab tests L-1 … L-17. |
| `deployment.md` | How a site is built and run (D-1 … D-115): ports, repo layout, bbb-docker pin and `.env`, overrides O-1 … O-7, HAProxy, coturn, DNS, certificates, VM preparation, Hyper-V, Meet container and secrets, database encryption and backups, offline bundle, lab, runbooks R-1 … R-6, `verify-site.sh`, lab tests T-1 … T-10. |
| `ui-conventions.md` | Razor Pages UI (U-1 … U-15): screen inventory and state tweaks, routes, layout, account menu, design tokens, buttons, cards, load strip, dialogs, tables, forms and notices, wording and formats, live updates with plain JavaScript, prototype-to-Razor mapping, accessibility rules and tests. |

**Authority order** (highest first): `CLAUDE.md` → `ai_docs/contracts.md` → `ai_docs/web-app-spec.md` →
`ai_docs/peer-and-routing.md` · `ai_docs/bbb-integration.md` · `ai_docs/deployment.md` →
`ai_docs/ui-conventions.md` → `docs/architecture.html` → `design/meet-canvas/*.dc.html` → `docs/greenlight-comparison.md`
(advisory) → the individual PRPs. Where two ai_docs disagree, `contracts.md` § 1 decides; a conflict it does not
list is a contract gap: add it there first.
