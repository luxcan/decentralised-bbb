# Contracts — the authoritative registry

Every project, namespace, public type, seam, table, configuration key, peer API shape and deployment file the
first version needs, with its **owning PRP**. Order of authority: `CLAUDE.md` → **this file** →
`web-app-spec.md` (W-) → `peer-and-routing.md` (P-) · `bbb-integration.md` (B-) · `deployment.md` (D-) →
`ui-conventions.md` (U-) → `docs/architecture.html` → `design/meet-canvas/*.dc.html` → the PRPs. Where a PRP
disagrees with this file, the PRP is wrong. Where implementation proves this file wrong, fix this file in the same
piece of work and record a *Deviation* in the PRP.

## 0. Rules for using this file

- **C-1 Owner creates, others extend.** Only the owning PRP creates a type's file. A later PRP that adds members
  says so in *Extended by*; it never creates a parallel type.
- **C-2 Search before adding.** A type a PRP needs that is not listed here is either `internal`/`private` to that
  PRP or a missing contract: add it here first, in the same piece of work.
- **C-3 One public type per file**, file name = type name, namespace = folder (`Meet.Core.Meetings` →
  `src/Meet.Core/Meetings/`). Paths are relative to the repository root.
- **C-4 Core is I/O-free.** `Meet.Core` holds the domain, the pure rules (levels, router, validation, text) and the
  application services, and owns every **port** (store, directory, BBB, peer, host metrics). It references only
  `Microsoft.Extensions.*.Abstractions` and `Microsoft.Extensions.Options`. No ASP.NET Core, no EF Core, no LDAP, no
  `HttpClient`.
- **C-5 Wire types never leak inward.** Peer DTOs (`Meet.Peer.Contracts.*Dto`) are mapped to Core records at the
  edge (`PeerClient` on the calling side, `Meet.Web.PeerApi` on the receiving side). BBB XML never leaves
  `Meet.Bbb`. LDAP types never leave `Meet.Directory`. Page models never see a DTO.
- **C-6 Time.** Inject `TimeProvider`; never `DateTime.Now`/`UtcNow` outside composition. Stored and in memory as
  UTC `DateTime` (`DateTimeKind.Utc`) — EF Core's SQLite provider cannot order `DateTimeOffset` (*Doc › Data model
  (sketch)*). On the wire: ISO-8601 with `Z` (P-4.2). Shown in `Meet:DisplayTimeZone` through `DisplayFormat`.
- **C-7 Ids.** Meeting ids and user ids are `Guid`s written as canonical lowercase `D` form on the wire, in BBB
  and in the database (P-4.3, B-11). Users are identified by AD object GUID everywhere (owners, creator, audit,
  BBB `userID`).
- **C-8 Rule ids.** Cite `W-n`, `W-Tnn`, `W-Ann`, `P-n`, `B-n`, `D-n`, `U-n`, `L-n` (lab tests,
  `bbb-integration.md` §11), `T-n` (deployment lab tests), `O-n` (overrides), `R-n` (runbooks), `X-n` (this file
  §1). Open questions are prefixed by their file: `W Q-3`, `P Q-2`, `B OQ-4`, `D OQ-D1`, `U Q-8`. The product-rule
  table in `ui-conventions.md` §1 also uses "P-n"; never cite it — cite the matching W- rule.

## 1. Decisions that settle conflicts between the ai_docs

The ai_docs were written in parallel and disagree in places. These decisions win. **PRP 00 edits the named ai_doc
passages to match** (a one-line "Superseded by contracts X-n" note is enough) so no reader is misled.

| # | Topic | Decision | Overrides |
| --- | --- | --- | --- |
| X-1 | Where peer mutual TLS ends | **In Meet.** HAProxy passes SNI `webapp-<self>.bbb.internal` through unopened (TCP) to Meet's **peer listener** `127.0.0.1:5001` (container port 8443), accepted only from the other site VMs' IPs. Kestrel requires and validates the client certificate itself (P-1.4, P-2.4, P Q-2). No forwarded client-certificate headers exist. | D-30 rows `webapp-*`, D-36, D OQ-D1, D-59 "never mounted except its own peer client key" |
| X-2 | Who issues peer certificates | System O's internal CA issues both the peer **server** certificate (`webapp-<site>.bbb.internal`, serverAuth) and the peer **client** certificate (same SAN, clientAuth), both held by Meet as Docker secrets. The BBB Web CA issues only `x`, `y` and `meet` (P Q-4). | D-55 rows for `webapp-*` |
| X-3 | BBB-facing routes | `GET`/`POST /bbb/meeting-ended/{meetingId:guid}?token=…` and `GET /bbb/presentations/{meetingId:guid}?token=…` on the user listener (B-24, B-38). | W §2 rows "End-of-meeting callback" and "Presentation download" |
| X-4 | Page routes | Razor Pages folder routes with `RouteOptions.LowercaseUrls = true` (§9). | W §2 route column; U-2 casing |
| X-5 | Room password rate limit | 5 wrong tries per (user, room) within **15 minutes** → that user is blocked for that room for **5 minutes** (W-64). | P-9.6, P Q-10 (10 minutes) |
| X-6 | Learning Dashboard | **Kept**: `Meet:Bbb:DisabledFeatures` = `externalVideos,liveTranscription`; adding `learningDashboard` is a config change (B OQ-1, D OQ-D16). | W §9.2 and W Q-11 |
| X-7 | Who's in length | Moderators first, then by name; **20** shown, then `And {n} more.` (W-92). | U Q-8 (50) |
| X-8 | Owner search | From 3 characters, 250 ms debounce, at most **20** results, enabled accounts only, existing owners excluded (W-71, U Q-13 behaviour). | U Q-13 (10 results) |
| X-9 | Where user-visible text lives | Catalogue texts (W-T01…W-T102) are constants/format methods in `Meet.Core.Text.UiText`; one producer per text. Other fixed labels stay in the Razor views. No `.resx` in v1 (U Q-18). | W-6 |
| X-10 | Audit paging across sites | Peer API is keyset (P-11.3: `limit` ≤ 500, `before` cursor, `total`). The Audit tab merges as W-122 describes: each site is asked for its newest `min(page × 50, 500)` matching events; beyond 500 the caller walks `before` cursors. CSV walks cursors until `nextCursor` is null. | W-122 wording |
| X-11 | Configuration root | Every setting lives under `Meet:` (§7). The `Bbb` section of B §5 is `Meet:Bbb`. | B §5 section name |
| X-12 | Secrets | Docker secret files under `/run/secrets/`, read through `*File` path options by `SecretFile.Read` (D-102 allows this form). Never environment variables, never `appsettings`. | — |
| X-13 | Room password hash format | ASP.NET Core Identity `PasswordHasher<T>` V3 format (PBKDF2). On create (P-8) the **home** Meet sends only the hash (W-83). Change password (P-10.2) and join-links (P-9) carry the plain value over mutual TLS, as *Doc › Peer API (sketch)* says. The host hashes or verifies it with the same hasher, and never logs or stores the plain value (`PrintMembers` redaction, W-140). | — |
| X-14 | End over the peer API | `POST /internal/meetings/{id}/end` is owned by PRP 12 (it is needed for abandoned-create cleanup, P-8.6) with the owner-or-admin check (P-10.3). | — |
| X-15 | Expired password at sign-in | The sign-in page stores only the **username** in a Data-Protection-protected, `HttpOnly`, 10-minute cookie `meet_pwchange`; the change-password form asks for the current password again (W-22, W-24). | — |
| X-16 | Health endpoint | `GET /healthz` on the user listener: 200 when the database opened and the key is right; never touches BBB, AD or the peer. The container healthcheck runs `dotnet Meet.Web.dll --healthcheck` (the aspnet image has no curl). | D-100 "path owned by the Meet hosting PRP" |
| X-17 | Behind HAProxy | Meet trusts `X-Forwarded-For`/`X-Forwarded-Proto` only from the Docker bridge gateway of `MEET_NETWORK_SUBNET` (`Meet:Web:KnownProxies`). | — |
| X-18 | Branding paths | `/branding/meet-logo.png`, `/branding/meet-logo-dark.png` served from `wwwroot/branding` on both sites (B §4.1). | — |
| X-19 | Callback base URL | BBB reaches Meet at `https://meet.bbb.internal` through the local HAProxy; bbb-web trusts System O's CA (B OQ-4, O-7). Proven by PRP 22 (L-1, L-2, T-7). | — |
| X-20 | CSP `form-action` | `form-action 'self'` plus `https://<BbbHost>` of every site in `ISiteDirectory.All`. Join is a POST answered with a 302 to `https://<site>.bbb.internal/…` (W-66, U-12.6), and Chrome and current Firefox apply `form-action` to that redirect; `'self'` alone would block every Join. | § 3.13 `SecurityHeadersMiddleware` earlier wording (`form-action 'self'` only) |

## 2. Solution layout

### 2.1 Locked technology

| Decision | Value | Source |
| --- | --- | --- |
| Runtime | **.NET 10** (`net10.0`), ASP.NET Core Razor Pages; SDK pinned by `global.json` to the installed 10.0 feature band, `rollForward: latestFeature` | *Doc › Technology choices*; D-100 |
| Container base | `mcr.microsoft.com/dotnet/aspnet:10.0.<patch>` (exact patch tag, Debian based, non-root `app` UID 1654); build stage `mcr.microsoft.com/dotnet/sdk:10.0.<patch>` | D-100, D-103 |
| Database | `Microsoft.EntityFrameworkCore.Sqlite.Core` 10.0.x + `SQLite3MC.PCLRaw.bundle` **2.7.1 or later, never 2.6.x** + `SQLitePCLRaw.core` **3.0.5**; **never** `SQLitePCLRaw.bundle_e_sqlite3` or `Microsoft.EntityFrameworkCore.Sqlite` (non-Core) | *Doc › Database encryption: how to wire it*; D-110 |
| Migrations | Only `dotnet tool run dotnet-ef migrations add <Name> -p src/Meet.Data -s src/Meet.Web -o Migrations` (local tool in `.config/dotnet-tools.json`) | PRP 03 |
| Directory | `System.DirectoryServices.Protocols` 10.0.x over LDAPS 636; the image installs `libldap` (OpenLDAP client library) | W-21 |
| Tests | xUnit **2.9.x**, `FluentAssertions` **7.2.x** (Apache-2.0; never 8.x), `Microsoft.AspNetCore.Mvc.Testing` 10.0.x, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x, `AngleSharp` 1.x. No mocking library: hand-written fakes | PRP 01 |
| Analyzers | Nullable enabled, warnings as errors, `Microsoft.CodeAnalysis.BannedApiAnalyzers` with `BannedSymbols.txt` | PRP 00 |
| Front end | Hand-written CSS and ES2020 JavaScript in `wwwroot`; no Node.js, npm, bundler, CDN or web fonts | U-14.3 |
| Shell | Bash 5 for RHEL 9; `shellcheck` clean (pinned version on the workstation); `bats-core` 1.11.x for pure shell logic | PRP 00, 01 |
| Upstream | `bigbluebutton/docker` branch `v3.0.39` at a recorded commit SHA; HAProxy official image, current 3.2 LTS, exact tag | D-10, D OQ-D11 |

Package versions are central in `Directory.Packages.props`. PRP 00 pins the exact 10.0.x patch that matches the
installed SDK; every `Microsoft.*` 10.0.x package uses that same patch.

### 2.2 Repository tree

```
Meet.sln                              classic .sln
global.json  Directory.Build.props  Directory.Packages.props  NuGet.config  .editorconfig
.gitignore  .gitattributes            LF for *.sh, *.cfg, *.template, Dockerfile; CRLF not used (PRP 00)
BannedSymbols.txt                     applied to src/** (PRP 00)
.config/dotnet-tools.json             dotnet-ef 10.0.x (PRP 03)
src/
  Meet.Core/          domain, pure rules, application services, ports, options, UiText — references nothing in src
  Meet.Bbb/           BBB API client: signer, query builder, XML parsing — references Core
  Meet.Directory/     LDAPS sign-in, change password, lookups, search — references Core
  Meet.Data/          EF Core + SQLite3MC: DbContext, entities, migrations, stores, backup — references Core
  Meet.Peer/          peer API DTOs, routes, headers, mTLS HttpClient, PeerClient — references Core
  Meet.Web/           ASP.NET Core host: Razor Pages, peer API endpoints, BBB endpoints, background
                      services, composition root, wwwroot — references all of the above
tests/
  Meet.Testing/       shared test support (class library referenced by every test project)
  Meet.Core.Tests/  Meet.Bbb.Tests/  Meet.Directory.Tests/  Meet.Data.Tests/  Meet.Peer.Tests/  Meet.Web.Tests/
deploy/               see §10
tools/                developer checks: check-shell.sh (shellcheck + bats), check-all.sh (PRP 00/01)
docs/                 architecture.html, greenlight-comparison.md, test-plan.md (01), lab-proofs.md (22),
                      install-guide.md and runbooks/ (23)
design/meet-canvas/   UI prototype (reference only, never shipped)
PRPs/                 this PRP set
```

### 2.3 Projects and namespaces

| Project | Namespace roots | Owner | Notes |
| --- | --- | --- | --- |
| `src/Meet.Core` | `Meet.Core`, `.Sites`, `.Users`, `.Meetings`, `.Routing`, `.Status`, `.Peers`, `.Bbb`, `.Directory`, `.Persistence`, `.Audit`, `.Presentations`, `.Security`, `.Text`, `.Options` | 00 creates; 02 fills; 03–17 extend | No I/O (C-4) |
| `src/Meet.Bbb` | `Meet.Bbb` | 00 creates; 05 fills | Implements `Meet.Core.Bbb.IBbbApiClient` |
| `src/Meet.Directory` | `Meet.Directory` | 00 creates; 04 fills | Implements `Meet.Core.Directory.IDirectoryService` |
| `src/Meet.Data` | `Meet.Data`, `.Entities`, `.Stores`, `.Migrations`, `.Maintenance` | 00 creates; 03 fills | Implements `Meet.Core.Persistence.*` |
| `src/Meet.Peer` | `Meet.Peer`, `.Contracts`, `.Security` | 00 creates; 09 fills; 12, 15–17 extend | Implements `Meet.Core.Peers.IPeerClient`; `.Contracts` is also used by `Meet.Web.PeerApi` |
| `src/Meet.Web` | `Meet.Web`, `.Composition`, `.Hosting`, `.Security`, `.Infrastructure`, `.Background`, `.PeerApi`, `.BbbEndpoints`, `.Maintenance`, `.Pages.*` | 00 creates; 03, 06–17 fill | The only project that names concrete implementations (`Composition/`) |
| `tests/Meet.Testing` | `Meet.Testing`, `.Fakes`, `.Html`, `.Certificates`, `.Data`, `.Web` | 00 creates; 01 fills; owners add fakes (§3.12) | Referenced by every test project |
| `tests/Meet.*.Tests` | mirror the project under test | 00 creates; every PRP adds | Test names `Method_Condition_Expectation` |

**Dependency direction** (enforced by `ArchitectureTests` in `Meet.Web.Tests`, PRP 00):

```
            Meet.Core
     ↗     ↗     ↑     ↖      ↖
Meet.Bbb Meet.Directory Meet.Data Meet.Peer
     ↖     ↖     ↑     ↗      ↗
             Meet.Web  (composition root)
```

Bbb, Directory, Data and Peer never reference each other or Web. Core references none of them.

## 3. Public types

`Kind` abbreviations: rec = record, rrs = readonly record struct, sc = static class, cls = class, ifc = interface.

### 3.1 Core root, sites, users — PRP 02

| Type | Namespace | Kind | Purpose | Extended by |
| --- | --- | --- | --- | --- |
| `MeetDefaults` | `Meet.Core` | sc | The ONE place for default values that are not configuration: hash format version, token sizes (32 bytes), separator `" · "`, BBB fixed parameters that never change (`record=false`…) | 05, 08, 10, 11 |
| `AssemblyMarker` | `Meet.Core` | sc | Reflection anchor for architecture tests (00) | — |
| `SiteId` | `.Sites` | rrs (`string Value`) | Lowercase site id (`"x"`); `Parse` validates `^[a-z][a-z0-9-]{0,15}$` | — |
| `SiteInfo` | `.Sites` | rec | `SiteId Id`, `string DisplayName` (`"Site X"`), `string BbbHost` (`"x.bbb.internal"`), `bool IsHome` | — |
| `ISiteDirectory` | `.Sites` | ifc | `SiteInfo Home`, `IReadOnlyList<SiteInfo> Peers`, `IReadOnlyList<SiteInfo> All` (home first), `SiteInfo Get(SiteId)`; built from `MeetOptions` | — |
| `UserRef` | `.Users` | rec | `Guid ObjectGuid`, `string Username` (sAMAccountName), `string DisplayName`; `Initials` (U-4.4) | — |
| `UserRoles` | `.Users` | `[Flags]` enum | `None, Organiser, Admin` (W-11 additive) | — |
| `SignedInUser` | `.Users` | rec | `UserRef User`, `UserRoles Roles`, `SiteId HomeSite`, `DateTime SignedInUtc`; `IsAdmin`, `IsOrganiser` | — |
| `ActorRef` | `.Users` | rec | Who did something for audit: `UserRef? User` (null = `System`), `SiteId? ViaSite` (set when the call came over the peer API, P-20.1). A username-only actor (failed sign-in, expired-password change) is `new UserRef(Guid.Empty, username, username)`; `AuditLog` stores it with `UserGuid` NULL and the username kept (07 task 15) | 07 |

### 3.2 Meetings and rooms — PRP 02 (records), PRP 10 (host services)

| Type | Namespace | Kind | Purpose | Owner | Extended by |
| --- | --- | --- | --- | --- | --- |
| `MeetingId` | `.Meetings` | rrs (`Guid Value`) | `New()` (random), `Parse`, `ToString()` lowercase `D` (B-11) | 02 | — |
| `RoomSettings` | `.Meetings` | rec | `bool MuteOnJoin`, `bool WaitingRoom`; `Default` = mute on, waiting room off (W §8.1) | 02 | — |
| `Room` | `.Meetings` | rec | A stored room: `MeetingId Id`, `SiteId HostSite`, `string Name`, `UserRef Creator`, `IReadOnlyList<UserRef> Owners` (creator first), `RoomSettings Settings`, `DateTime CreatedUtc`, `DateTime? StartedUtc`, `string? PlacementReason` (W-87), `string? PresentationName`; `IsOwner(Guid)` | 02 | 11 (`PresentationName` filled) |
| `NewRoom` | `.Meetings` | rec | What `IRoomStore.AddAsync` inserts: `Room` fields + `string RoomPasswordHash`, `byte[] EndCallbackTokenHash`, `string? PresentationFilePath` | 02 | 11 |
| `LiveMeeting` | `.Meetings` | rec | One Live now row (local or from a peer feed): `MeetingId Id`, `string Name`, `SiteId HostSite`, `UserRef Creator`, `IReadOnlyList<UserRef> Owners`, `DateTime StartedUtc`, `int Participants`, `string? PlacementReason` | 02 | — |
| `MeetingEndReason` | `.Meetings` | enum | `Owner, Admin, Callback, Backstop, Orphan, CreateFailed` (B-27; W-A11 detail text via `UiText`) | 02 | — |
| `JoinRole` | `.Meetings` | enum | `Moderator, Viewer` | 02 | — |
| `Participant` | `.Meetings` | rec | `string FullName`, `JoinRole Role` (W-92) | 02 | — |
| `MeetingParticipants` | `.Meetings` | rec | `MeetingId Id`, `IReadOnlyList<Participant> People`, `RoomSettings StartedSettings`; `IReadOnlyList<UserRef> Owners` (15) | 02 | 15 |
| `MeetingInputRules` | `.Meetings` | sc | The ONE validator for name (1–100 after trim), room password (4–128), owners (≤ 20 incl. creator, ≥ 1); returns `IReadOnlyList<ValidationError>` with `UiText` messages (W-70, W Q-8) | 02 | — |
| `ValidationError` | `.Meetings` | rec | `string Field`, `string Message` | 02 | — |
| `OwnerChange` | `.Meetings` | rec | `IReadOnlyList<UserRef> Added`, `Removed`, `Current` | 02 | — |
| `IHostedMeetingService` | `.Meetings` | ifc | Host-side operations on rooms at THIS site (§4.6) | 10 | 11, 15 |
| `HostedMeetingService` | `.Meetings` | cls | Implementation (B-17, B-21, W-62–W-65, W-101) | 10 | 11, 15 |
| `HostCreateCommand`, `HostCreateResult` | `.Meetings` | rec | Input/outcome of a host-side create (§4.6) | 10 | 11 |
| `HostJoinResult` | `.Meetings` | rec | `Joined(Uri JoinUrl, JoinRole Role)`, `PasswordRequired`, `WrongPassword`, `Blocked(TimeSpan RetryAfter)`, `NotFound`, `UserNotAllowed`, `BbbUnavailable` | 10 | — |
| `HostEndResult` | `.Meetings` | enum | `Ended, NotFound, NotAllowed, BbbUnavailable` | 10 | — |
| `IMeetingEndHandler` / `MeetingEndHandler` | `.Meetings` | ifc / cls | B-27: the single, idempotent end routine | 10 | 11 (file delete) |
| `IRoomPasswordHasher` | `.Security` | ifc | `string Hash(string password)`, `bool Verify(string hash, string attempt)` (X-13) | 10 | — |
| `EndCallbackToken` | `.Security` | sc | `Create()` → (token base64url, SHA-256 hash); `Hash(string)`; `Matches(byte[] storedHash, string token)` constant-time (B-23) | 10 | — |
| `IAttemptLimiter` | `.Security` | ifc | `AttemptCheck Check(string key)`, `void RecordFailure(string key)`, `void Reset(string key)` | 02 | — |
| `SlidingWindowAttemptLimiter` | `.Security` | cls | In-memory implementation over `TimeProvider`: N failures in window → blocked for duration; one instance per policy | 02 | — |
| `AttemptCheck` | `.Security` | rrs | `bool Allowed`, `TimeSpan RetryAfter` | 02 | — |
| `RoomReconciler` | `.Meetings` | cls | Implements `IBbbMeetingsObserver`: B-31 grace and two-miss rule, B-33 orphans, W-106 start-up sweep | 10 | — |
| `IMeetingGateway` | `.Meetings` | ifc | HOME-side facade: one call per user action, local via `IHostedMeetingService` or remote via `IPeerClient` by host site (§4.7) | 12 | 15, 16 |
| `MeetingGateway` | `.Meetings` | cls | Implementation; writes W-A30 on peer failures (P-20.3) | 12 | 15, 16 |
| `JoinOutcome`, `EndOutcome`, `ManageOutcome<T>` | `.Meetings` | rec | Gateway results the pages map to texts (W-67, W-T43, W-T44, W-T97); members in §4.7 (as PRP 12 §5 defines them) | 12 | 15 |
| `ManageResult<T>` | `.Meetings` | rec | Host-side manage result: `Ok(T) \| NotFound \| NotOwner \| NotAllowed \| LastOwner \| Invalid(errors) \| BbbUnavailable` | 15 | — |

### 3.3 Status, levels, routing — PRP 08 (PRP 09 adds the peer side)

| Type | Namespace | Kind | Purpose | Owner | Extended by |
| --- | --- | --- | --- | --- | --- |
| `SiteStatusSnapshot` | `.Status` | rec | P-6 fields: `SiteId Site`, `bool BbbHealthy`, `bool AcceptingMeetings`, `int Meetings`, `int Participants`, `int VideoStreams`, `int CpuPercent`, `int MemoryPercent`, `DateTime CheckedAtUtc` | 08 | — |
| `HostMetrics` | `.Status` | rrs | `int CpuPercent`, `int MemoryPercent` | 08 | — |
| `IHostMetricsReader` | `.Status` | ifc | `Task<HostMetrics> ReadAsync(CancellationToken)` (P-12.1 step 3) | 08 | — |
| `ILocalSiteMonitor` | `.Status` | ifc | `SiteStatusSnapshot Current`, `IReadOnlyDictionary<MeetingId, BbbMeetingSummary> RunningMeetings` (last successful getMeetings), `Task CheckAsync(CancellationToken)` | 08 | — |
| `LocalSiteMonitor` | `.Status` | cls | One check: getMeetings → counts → observers → metrics → snapshot; logs health transitions once (P-12.2) | 08 | — |
| `IBbbMeetingsObserver` | `.Status` | ifc | `Task OnMeetingsAsync(IReadOnlyList<BbbMeetingSummary>, CancellationToken)`; called after each SUCCESSFUL getMeetings | 08 | implemented by 10 |
| `SiteState` | `.Status` | enum | `Light, Busy, Full, NotAccepting, Unavailable` (P-14.3) | 08 | — |
| `SiteView` | `.Status` | rec | `SiteInfo Site`, `SiteState State`, `SiteStatusSnapshot? Status`, `DateTime? ReceivedUtc`, `DateTime? LastSeenUtc`, `double LoadRatio`, `AcceptingMeetingsSetting? Accepting` | 08 | 09 |
| `LoadLevels` | `.Status` | sc | Pure P-14.2/P-14.3: `SiteState StateOf(SiteStatusSnapshot?, bool fresh, LoadLevelOptions)`, `double LoadRatio(...)` | 08 | — |
| `Staleness` | `.Status` | sc | Pure P-13.2: `bool IsFresh(DateTime receivedUtc, DateTime checkedAtUtc, DateTime nowUtc, TimeSpan staleAfter)` | 08 | — |
| `ISiteStatusBoard` | `.Status` | ifc | `SiteView Local`, `IReadOnlyList<SiteView> All` (home first), `SiteView Get(SiteId)` | 08 | 09 |
| `SiteStatusBoard` | `.Status` | cls | Combines local monitor + `IPeerStatusCache` (09) | 08 | 09 |
| `AcceptingMeetingsSetting` | `.Status` | rec | `bool Accepting`, `UserRef? ChangedBy`, `DateTime? ChangedUtc` (W-115). Created by 03 because `ISiteSettingsStore` (03) uses it and 03 runs first | 03 | — (used by 08) |
| `IAcceptingMeetingsState` | `.Status` | ifc | `AcceptingMeetingsSetting Current`, `Task<bool> SetAsync(bool accepting, ActorRef actor, CancellationToken)` (persists, audits W-A20/W-A21 once; no-op when unchanged, P-11.1) | 08 | 16 |
| `HostChoice` | `.Routing` | rec | `Automatic` or `Site(SiteId)` | 08 | — |
| `SiteRouter` | `.Routing` | sc | Pure P-16: `RoutePlan Plan(HostChoice, SiteId home, IReadOnlyList<SiteView>)`; eligibility, home-first, least-loaded order, tie → home | 08 | — |
| `RoutePlan` | `.Routing` | rec | `IReadOnlyList<SiteId> Candidates`, `bool AskBeforeSwitch`, `RouteBlock? Block` (`NoSite` with per-site reasons, `AskSwitch(SiteId other, SiteState pickedState)`) | 08 | — |
| `LiveMeetingCap` | `.Routing` | sc | Pure W-40: `int CountFor(Guid creator, IEnumerable<LiveMeeting>)`, `bool IsReached(int count, int max)` | 08 | — |
| `IMeetingStarter` | `.Routing` | ifc | `Task<StartOutcome> StartAsync(SignedInUser organiser, StartMeetingInput input, CancellationToken)` — cap check, plan, attempt loop, local or peer create (P-16, P-17.5) | 12 | — |
| `MeetingStarter` | `.Routing` | cls | Implementation; serialises starts per user (P-17.5); abandoned-create cleanup (P-8.6) | 12 | — |
| `StartMeetingInput` | `.Routing` | rec | Name, plain room password (hashed inside), other owners, settings, `HostChoice`, optional `PresentationUpload` | 12 | — |
| `StartOutcome` | `.Routing` | rec | `Ready(MeetingId, SiteId, string Name, IReadOnlyList<UserRef> Owners, Uri JoinUrl)`, `AskSwitch(SiteId picked, SiteId other, SiteState pickedState)`, `NoSite(SiteId? Picked, IReadOnlyDictionary<SiteId, SiteState> Reasons)`, `Failed`, `CapReached(IReadOnlyList<LiveMeeting>)`, `Invalid(IReadOnlyList<ValidationError>)` (W §9.3) | 12 | — |

### 3.4 Peers — PRP 09

| Type | Namespace | Kind | Purpose | Owner | Extended by |
| --- | --- | --- | --- | --- | --- |
| `IPeerClient` | `Meet.Core.Peers` | ifc | One method per peer call (§4.8) | 09 | 12, 15, 16, 17 |
| `PeerResult<T>` | `.Peers` | rec | `Success(T Value)` or `Failure(PeerFailure)`; `IsSuccess` | 09 | — |
| `PeerFailure` | `.Peers` | rec | `PeerFailureKind Kind` (`Timeout, Unreachable, TlsRefused, Problem, InvalidResponse`), `int? Status`, `string? Code` (P-4.4), `TimeSpan? RetryAfter`; `AuditText` (`timed out`/`refused`/`error`, W-A30) | 09 | — |
| `PeerFeed` | `.Peers` | rec | `SiteStatusSnapshot? Status`, `IReadOnlyList<LiveMeeting> Meetings`, `DateTime? StatusReceivedUtc`, `DateTime? FeedReceivedUtc`, `DateTime? LastSeenUtc`, `bool Fresh` | 09 | — |
| `IPeerStatusCache` | `.Peers` | ifc | `PeerFeed Get(SiteId)`; written only by the pull service | 09 | — |
| `PeerPuller` | `.Peers` | cls | One pull cycle for every peer (P-13.1, P-13.4); audits availability transitions once (P-20.3) | 09 | — |
| `ILiveMeetingsProvider` | `.Peers` | ifc | `Task<IReadOnlyList<LiveMeeting>> GetLocalAsync(CancellationToken)` (rooms confirmed running, P-7.1); `Task<LiveMeetingsView> GetAllAsync(CancellationToken)` (local + fresh peer feeds) | 09 | — |
| `LiveMeetingsView` | `.Peers` | rec | `IReadOnlyList<LiveMeeting> Meetings`, `IReadOnlyList<SiteInfo> UnavailableSites` | 09 | — |
| `LiveNowOrdering` | `Meet.Core.Meetings` | sc | Pure W-52: owner meetings first, then the rest, each by start time ascending | 13 | — |

### 3.5 BBB port — PRP 05 (implemented in `Meet.Bbb`)

| Type | Namespace | Kind | Purpose |
| --- | --- | --- | --- |
| `IBbbApiClient` | `Meet.Core.Bbb` | ifc | §4.4 |
| `BbbResult<T>` | `.Bbb` | rec | `Success(T)`, `ApiError(string MessageKey, string Message)`, `Unavailable(string Reason)` (B-5) |
| `BbbCreateMeetingRequest` | `.Bbb` | rec | `MeetingId`, `Name`, `RoomSettings`, `Uri EndedCallbackUrl`, `Uri? PresentationUrl`, `string? PresentationName`, `SiteId Site` (B §4.1) |
| `BbbCreated` | `.Bbb` | rec | `MeetingId`, `DateTime CreateTimeUtc` |
| `BbbJoinRequest` | `.Bbb` | rec | `MeetingId`, `UserRef User`, `JoinRole Role`, `bool AsGuest`, `string RoomName` (B §4.2) |
| `BbbEnded` | `.Bbb` | rec | `bool WasRunning` (false when BBB answered `notFound`) |
| `BbbMeetingSummary` | `.Bbb` | rec | `MeetingId? Id` (null when not a GUID), `string RawMeetingId`, `Name`, `Running`, `HasBeenForciblyEnded`, `long EndTime`, `ParticipantCount`, `VideoCount`, `ModeratorCount`, `ListenerCount`, `VoiceParticipantCount`, `DateTime CreateTimeUtc`, `IReadOnlyDictionary<string,string> Metadata` (lowercase keys) (B-34) |
| `BbbMeetingInfo` | `.Bbb` | rec | `BbbMeetingSummary Summary`, `IReadOnlyList<BbbAttendee> Attendees` |
| `BbbAttendee` | `.Bbb` | rec | `FullName`, `UserId`, `JoinRole Role` |

### 3.6 Directory port — PRP 04 (implemented in `Meet.Directory`)

| Type | Namespace | Kind | Purpose |
| --- | --- | --- | --- |
| `IDirectoryService` | `Meet.Core.Directory` | ifc | §4.3 |
| `SignInResult` | `.Directory` | rec | `Succeeded(UserRef, UserRoles)`, `Failed(SignInFailure)` |
| `SignInFailure` | `.Directory` | enum | `InvalidCredentials` (unknown, wrong, disabled — one message W-T01), `Locked`, `PasswordExpired`, `MustChangePassword`, `DirectoryUnavailable` |
| `PasswordChangeResult` | `.Directory` | enum | `Changed, WrongCurrentPassword, PolicyRejected, Locked, DirectoryUnavailable, OtherError` (W-34) |
| `DirectoryUser` | `.Directory` | rec | `UserRef User`, `bool Enabled`, `UserRoles Roles` |
| `DirectoryUnavailableException` | `.Directory` | cls | Thrown by lookups when no DC answers; mapped to 503 `directory-unavailable` |

### 3.7 Persistence ports — PRP 03 (implemented in `Meet.Data`)

| Type | Namespace | Kind | Purpose | Extended by |
| --- | --- | --- | --- | --- |
| `IRoomStore` | `Meet.Core.Persistence` | ifc | §4.2 | 11 (`GetPresentationPathAsync`), 15 (owners, password) |
| `IUserStore` | `.Persistence` | ifc | `Task UpsertSignInAsync(UserRef, DateTime utc, CancellationToken)` (W-25) | — |
| `ISiteSettingsStore` | `.Persistence` | ifc | `Task<AcceptingMeetingsSetting> GetAcceptingAsync(...)`, `Task SetAcceptingAsync(AcceptingMeetingsSetting, AuditEntry, CancellationToken)` (one transaction) | — |
| `IDatabaseMaintenance` | `.Persistence` | ifc | `Task<BackupResult> BackupAsync(CancellationToken)`, `Task<bool> VerifyAsync(string path, CancellationToken)`, `Task RekeyAsync(string newKeyHex, CancellationToken)`, `Task PruneBackupsAsync(CancellationToken)` (D-113, D-114) | — |
| `BackupResult` | `.Persistence` | rec | `string Path`, `long Bytes`, `bool Verified`, `TimeSpan Duration` | — |
| `EndedRoom` | `.Persistence` | rec | What `IRoomStore.EndAsync` deleted: `Room`, `string? PresentationFilePath` | — |

### 3.8 Audit — PRP 02 (records), PRP 03 (store)

| Type | Namespace | Kind | Purpose | Owner | Extended by |
| --- | --- | --- | --- | --- | --- |
| `AuditEventType` | `Meet.Core.Audit` | enum | `SignedIn, SignInFailed, PasswordChanged, PasswordChangeFailed, MeetingStarted, MeetingEnded, MeetingEndedByAdmin, OwnerAdded, OwnerRemoved, RoomPasswordChanged, RoomPasswordBlocked, StoppedNewMeetings, ResumedNewMeetings, AuditLogExported, PeerCallFailed, OrphanMeetingEnded` (W §13, B-33) | 02 | — |
| `AuditEventGroup` | `.Audit` | enum | `SignIns, Meetings, OwnersAndRoomPasswords, AdminActions, PeerCalls`; `AuditEventTypes.GroupOf(type)` | 02 | — |
| `AuditEventTypes` | `.Audit` | sc | Group mapping and display names (`Signed in`, …) | 02 | — |
| `AuditEntry` | `.Audit` | rec | `DateTime TimeUtc`, `SiteId Site`, `ActorRef Actor`, `AuditEventType Type`, `MeetingId? MeetingId`, `string? MeetingName`, `string Details` — **never** a password, attempt, hash, token or join URL (W-140) | 02 | — |
| `AuditQuery` | `.Audit` | rec | `DateTime FromUtc`, `DateTime ToUtc`, `AuditEventGroup? Group`, `string? UserOrMeeting`, `int Limit` (1–500), `string? Before` (opaque cursor) | 02 | — |
| `AuditPage` | `.Audit` | rec | `IReadOnlyList<AuditRecord> Items`, `string? NextCursor`, `int Total` | 02 | — |
| `AuditRecord` | `.Audit` | rec | `AuditEntry` + `long Id` | 02 | — |
| `IAuditLog` | `.Audit` | ifc | `Task WriteAsync(AuditEntry, CancellationToken)`, `Task<AuditPage> QueryAsync(AuditQuery, CancellationToken)`, `Task<int> DeleteOlderThanAsync(DateTime utc, CancellationToken)` | 03 | — |
| `AuditMerge` | `.Audit` | sc | Pure X-10 merge of several sites' pages, newest first; slice a page; total = sum | 17 | — |

### 3.9 Presentations — PRP 11

| Type | Namespace | Kind | Purpose |
| --- | --- | --- | --- |
| `PresentationUpload` | `Meet.Core.Presentations` | rec | `string FileName`, `long Length`, `Func<CancellationToken, Task<Stream>> OpenAsync` |
| `PresentationRules` | `.Presentations` | sc | Pure B-35: extension allow-list, signature check on the first bytes, size ≤ `PresentationMaxBytes`, safe display name; returns `ValidationError?` with W-T59/W-T60 |
| `IPresentationStore` | `.Presentations` | ifc | `Task<string> SaveAsync(MeetingId, PresentationUpload, CancellationToken)` (returns path), `Task DeleteAsync(MeetingId, CancellationToken)`, `Stream OpenRead(string path)`, `Task<int> SweepAsync(IReadOnlySet<MeetingId> keep, CancellationToken)` (B-36, B-37) |
| `IPresentationLinkSigner` | `.Presentations` | ifc | `string CreateToken(MeetingId)`, `bool Validate(MeetingId, string token)` (B-38, 15 min, reusable) |

### 3.10 Text and formats — PRP 02

| Type | Namespace | Kind | Purpose | Extended by |
| --- | --- | --- | --- | --- |
| `UiText` | `Meet.Core.Text` | sc | Every W-T text as a constant or format method named after its id's meaning (`WrongCredentials` = W-T01, `SiteDownHeading(site)` = W-T33…), plus W-A detail texts (X-9) | 07, 10, 12–17 add any text they find missing, with its W-T id in a comment |
| `DisplayFormat` | `.Text` | sc | `Time(DateTime utc, TimeZoneInfo zone)` `HH:mm`, `TimeWithSeconds(DateTime utc, TimeZoneInfo zone)`, `AuditTime(DateTime utc, TimeZoneInfo zone, bool sameDay)`, `Date(DateTime utc, TimeZoneInfo zone)` (02; zone from `MeetOptions.ResolveDisplayTimeZone()`); `Duration(TimeSpan)`, `SecondsAgo(TimeSpan)` (16); `People(int)` (`1 person`/`{n} people`), `OwnersLine(owners)` (`Owner:`/`Owners:`), `Percent(int)`, `Join(params string[])` with `" · "` (U-12) | 13–17 |

### 3.11 Options — `Meet.Core.Options` (bound from `Meet:` sections, §7)

| Type | Section | Owner | Validated at start |
| --- | --- | --- | --- |
| `MeetOptions` | `Meet` (`Site`, `Peers`, `DisplayTimeZone`) | 02 | site id not among peers; unique peer ids; `https` base URLs (P-18) |
| `SiteOptions`, `PeerSiteOptions` | `Meet:Site`, `Meet:Peers:n` | 02 | — |
| `DatabaseOptions` | `Meet:Database` | 03 | key file readable, 64 hex chars |
| `DirectoryOptions` | `Meet:Directory` | 04 | ≥ 1 server, base DN, group DNs |
| `BbbOptions` | `Meet:Bbb` | 05 | B §5 |
| `WebOptions` | `Meet:Web` | 06 | — |
| `AuthOptions` | `Meet:Auth` | 07 | — |
| `StatusOptions`, `LoadLevelOptions` | `Meet:Status`, `Meet:LoadLevels` | 08 | `StaleAfterSeconds ≥ 2 × PeerPullSeconds`; `BusyFromPercent` 1–99 |
| `PeerTlsOptions` | `Meet:PeerTls` | 09 | files readable (skipped when `Meet:Peers` is empty); POCO here, validator internal in `Meet.Peer` (C-4) |
| `MeetingOptions` | `Meet:Meetings` (extended by 15: `WhoIsInLimit`) | 10 | cap ≥ 1 |
| `PresentationOptions` | `Meet:Presentations` | 11 | folder writable |
| `SetupDisplayOptions` | `Meet:Setup` | 17 | — |

`SecretFile` (`Meet.Core.Options`, sc, PRP 02): `string Read(string path)` — reads, trims one trailing newline,
throws `InvalidOperationException` naming the path (never the content) when missing or empty.

### 3.12 Other projects

| Type | Project / namespace | Kind | Purpose | Owner |
| --- | --- | --- | --- | --- |
| `BbbApiClient` | `Meet.Bbb` | cls | `IBbbApiClient` over a named `HttpClient` `"bbb"` | 05 |
| `BbbChecksumSigner` | `Meet.Bbb` | sc | Pure B-7–B-10: `string Sign(string call, string query, string secret, BbbChecksumAlgorithm)` | 05 |
| `BbbQueryBuilder` | `Meet.Bbb` | cls | Ordered, RFC 3986-encoded query (B-8); `Build()` | 05 |
| `BbbCallName` | `Meet.Bbb` | sc | The five allowed call names (B-2) | 05 |
| `BbbChecksumAlgorithm` | `Meet.Bbb` | enum | `Sha1, Sha256, Sha384, Sha512` | 05 |
| `BbbServiceCollectionExtensions` | `Meet.Bbb` | sc | `AddMeetBbb(IServiceCollection, IConfiguration)` | 05 |
| `LdapDirectoryService` | `Meet.Directory` | cls | `IDirectoryService` over LDAPS (W-21, W-31, W-32, W-71) | 04 |
| `CachingDirectoryService` | `Meet.Directory` | cls | Decorator: `GetUserAsync` cached ≤ 60 s (P-3.2) | 04 |
| `LdapFilter` | `Meet.Directory` | sc | RFC 4515 escaping and the filters used (nested groups `1.2.840.113556.1.4.1941`, W-12) | 04 |
| `AdBindError` | `Meet.Directory` | sc | Parses AD's `data 52e/532/533/701/773/775` sub-codes into `SignInFailure` | 04 |
| `UsernameNormaliser` | `Meet.Directory` | sc | `user`, `DOMAIN\user`, `user@domain` → sAMAccountName (W-21) | 04 |
| `DirectoryServiceCollectionExtensions` | `Meet.Directory` | sc | `AddMeetDirectory(...)` | 04 |
| `MeetDbContext` | `Meet.Data` | cls | EF Core context, tables §6; also `IDataProtectionKeyContext` | 03 |
| `UserEntity`, `RoomEntity`, `RoomOwnerEntity`, `MeetingEntity`, `AuditEventEntity`, `SiteSettingsEntity` | `Meet.Data.Entities` | cls | One per table | 03 |
| `EncryptedConnectionFactory` | `Meet.Data` | cls | Builds the SQLite3MC connection string (`cipher=sqlcipher&legacy=4`, `Password` from the key, busy timeout, pooling) (D-110) | 03 |
| `DatabaseInitializer` | `Meet.Data` | cls | Encryption header check → open → `sqlite_master` read → migrate → `PRAGMA journal_mode=WAL` (*Doc › Database encryption*) | 03 |
| `DatabaseEncryptionException` | `Meet.Data` | cls | Thrown when the file is plaintext or the key is wrong; start-up fails | 03 |
| `RoomStore`, `UserStore`, `SiteSettingsStore`, `AuditLog`, `DatabaseMaintenance` | `Meet.Data.Stores` / `.Maintenance` | cls | Port implementations | 03 |
| `DataServiceCollectionExtensions` | `Meet.Data` | sc | `AddMeetData(...)` | 03 |
| `PeerClient` | `Meet.Peer` | cls | `IPeerClient` over named `HttpClient`s `peer:<siteId>`, one per configured peer (`PeerClient.ClientName(SiteId)`, PRP 09 G8); maps DTOs ↔ Core; adds `Meet-Acting-User`, `Meet-Request-Id`; P-4.5 timeouts; never retries a mutation (P-4.6) | 09 |
| `PeerCertificateValidator` | `Meet.Peer.Security` | cls | Shared chain/EKU/SAN validation against the configured trust anchor (custom trust store) for BOTH directions (P-2.3, P-2.4); `SiteId? IdentifyPeer(X509Certificate2)` | 09 |
| `PeerCertificateLoader` | `Meet.Peer.Security` | sc | Loads PEM cert + key from secret files; re-exports to PKCS#12 in memory (Linux `SslStream` needs it) | 09 |
| `PeerRoutes`, `PeerHeaders`, `PeerErrorCodes` | `Meet.Peer.Contracts` | sc | Route templates, header names, P-4.4 codes | 09 |
| `*Dto` types | `Meet.Peer.Contracts` | rec | §8 | 09, 12, 15, 16, 17 |
| `PeerJsonContext` | `Meet.Peer.Contracts` | cls | `System.Text.Json` source-generated context, camelCase, unknown members ignored (P-4.1) | 09 |
| `PeerServiceCollectionExtensions` | `Meet.Peer` | sc | `AddMeetPeerClient(...)` | 09 |

### 3.13 Meet.Web (host)

| Type / file | Namespace | Purpose | Owner | Extended by |
| --- | --- | --- | --- | --- |
| `Program.cs` | — | Host build; `--healthcheck` and `maintenance <command>` modes | 00 | 03, 06, 07, 08, 09 |
| `ServiceRegistration` | `.Composition` | The only place that names concrete implementations | 06 | every later web PRP |
| `KestrelSetup` | `.Hosting` | User listener `http://0.0.0.0:{Meet:Web:UserPort}` (8080); peer listener `https://0.0.0.0:{Meet:PeerTls:ListenPort}` (8443) with `RequireCertificate` (PRP 09 adds it, only when `Meet:Peers` is non-empty); `IsPeerRequest` = `ITlsConnectionFeature` present (never a port check) | 06 | 09 |
| `ForwardedHeadersSetup` | `.Hosting` | X-17 | 06 | — |
| `HealthEndpoints` | `.Hosting` | `/healthz` (X-16) | 06 | — |
| `HealthCheckCommand` | `.Hosting` | `--healthcheck` mode | 06 | — |
| `SecurityHeadersMiddleware` | `.Security` | CSP `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; frame-ancestors 'none'; form-action 'self' https://<BbbHost>` for every site in `ISiteDirectory.All` (de-duplicated, sorted; X-20), `X-Content-Type-Options`, `Referrer-Policy: same-origin` | 06 | — |
| `MeetClaims` | `.Security` | Claim names + `SignedInUser FromPrincipal(ClaimsPrincipal)` | 07 | — |
| `MeetPolicies` | `.Security` | Authorization policies `Admin`, `Organiser` | 07 | — |
| `UserListenerOnlyFilter` / `PeerListenerOnlyFilter` | `.Security` | P-1.5: `/internal/*` 404 on the user listener; pages 404 on the peer listener | 09 | — |
| `PeerCallerFilter` | `.PeerApi` | Endpoint filter: maps the client certificate to a peer `SiteId`, reads `Meet-Acting-User`, resolves it with `IDirectoryService` (P-3.2), sets `PeerRequestContext` | 09 | — |
| `PeerRequestContext` | `.PeerApi` | Calling site, acting `DirectoryUser?`, request id | 09 | — |
| `PeerProblem` | `.PeerApi` | RFC 7807 + `code` results (P-4.4) | 09 | — |
| `StatusEndpoints`, `MeetingsFeedEndpoints` | `.PeerApi` | P-6, P-7 | 09 | — |
| `MeetingEndpoints` | `.PeerApi` | P-8, P-9, P-10.3 | 12 | 15 (P-10.1, P-10.2, P-10.4) |
| `AdminEndpoints` | `.PeerApi` | P-11.1 | 16 | 17 (P-11.2, P-11.3) |
| `MeetingEndedEndpoint` | `.BbbEndpoints` | B-25 | 10 | — |
| `PresentationEndpoint` | `.BbbEndpoints` | B-38 | 11 | — |
| `ProcFsHostMetricsReader` | `.Infrastructure` | `IHostMetricsReader` from `/proc/stat` (two reads ~1 s apart) and `/proc/meminfo` (P-12.1) | 08 | — |
| `IdentityRoomPasswordHasher` | `.Infrastructure` | `IRoomPasswordHasher` over `PasswordHasher<object>` (X-13) | 10 | — |
| `FilePresentationStore` | `.Infrastructure` | `IPresentationStore` under `Meet:Presentations:Path` | 11 | — |
| `DataProtectionPresentationLinkSigner` | `.Infrastructure` | `IPresentationLinkSigner` with `ITimeLimitedDataProtector` | 11 | — |
| `LocalMonitorService` | `.Background` | Runs `ILocalSiteMonitor.CheckAsync` every `LocalMonitorSeconds` | 08 | — |
| `PeerPullService` | `.Background` | Runs `PeerPuller` every `PeerPullSeconds` | 09 | — |
| `StartupSweepService` | `.Background` | W-106 + B-37 at start | 10 | 11 |
| `BackupService` | `.Background` | Daily backup + prune (D-114) | 03 | — |
| `AuditRetentionService` | `.Background` | Daily delete older than `AuditRetentionDays` (W-125) | 03 | — |
| `MaintenanceCommand` | `.Maintenance` | `maintenance backup|verify <file>` (may run through `docker exec`); `maintenance rekey --new-key-file <path>` only with Meet stopped, in a one-off `docker compose -p meet run --rm --no-deps meet …` container (D-113, R-5, PRP 03 G14/G20) | 03 | — |
| Razor pages and partials | `.Pages.*` | §9 and U-14.2 | 06, 07, 13–17 | — |

### 3.14 Test support (`tests/Meet.Testing`)

Specified by PRP 01; each item is **built by** the PRP in brackets.

| Type | Purpose |
| --- | --- |
| `TestCertificateAuthority` (01) | Throwaway root + issuing CA; issues server/client certs with chosen SAN, EKU, validity; PEM export for secret-file tests |
| `TempFolder` (01) | Per-test directory, deleted on dispose |
| `SourceScanner` (01) | Text scans of the repo (banned patterns, hex colours outside tokens, inline styles) |
| `HtmlAssert` (01) | AngleSharp checks of U-15.1 (one `<h1>`, labels, ids, button types, no `style=`, no inline script, no external URL, no secrets) |
| `TempDatabase` (03) | Encrypted SQLite in a `TempFolder` with a random key; real `MeetDbContext` |
| `FakeDirectory` (04) | In-memory `IDirectoryService`: users, groups, passwords, expired/locked flags, unavailability switch |
| `FakeBbbServer` (05) | `HttpMessageHandler` verifying checksums with the test secret; scripted meetings, failures, latency; records calls |
| `MeetWebApplicationFactory` (06) | `WebApplicationFactory<Program>` with `FakeDirectory`, `FakeBbbServer`, `FakeTimeProvider`, `TempDatabase`, fake peer; `SignInAsAsync(user, roles)` (07 adds) |
| `FakePeerClient` (09) | Scripted `IPeerClient` results per call; records calls |
| `PeerPairFixture` (09) | Two in-process Meet hosts on real Kestrel ports with certificates from `TestCertificateAuthority` (mTLS integration) |
| `FixedOptionsMonitor<T>` (01) | Options in tests |

## 4. Seams (exact signatures)

All methods take a `CancellationToken cancellationToken` last (omitted below for width). All are async unless shown.

### 4.1 Clock and options

`TimeProvider` (BCL) is the clock seam; tests use `FakeTimeProvider`. Options are `IOptions<T>` validated with
`ValidateOnStart()`; no option is re-read at runtime (P Q-16: restart to change).

### 4.2 Room store — PRP 03

```csharp
namespace Meet.Core.Persistence;
public interface IRoomStore
{
    Task AddAsync(NewRoom room);                                   // Rooms + RoomOwners, one transaction; StartedUtc null
    Task<Room?> FindAsync(MeetingId id);
    Task<IReadOnlyList<Room>> ListAsync();                         // every room row at this site
    Task<string?> GetPasswordHashAsync(MeetingId id);
    Task MarkStartedAsync(MeetingId id, DateTime startedUtc, AuditEntry started);   // + Meetings history row + audit, one tx (B-17 step 4)
    Task DeleteUnstartedAsync(MeetingId id);                       // create failed: room + owners, no history (B-17)
    Task<bool> ConsumeEndCallbackTokenAsync(MeetingId id, string token);           // constant-time; clears the hash on match (B-25)
    Task<EndedRoom?> EndAsync(MeetingId id, DateTime endedUtc, MeetingEndReason reason, AuditEntry ended); // B-27, one tx; null = no room
    Task<OwnerChange?> ReplaceOwnersAsync(MeetingId id, IReadOnlyList<UserRef> owners, IReadOnlyList<AuditEntry> audit); // 15
    Task<bool> SetPasswordHashAsync(MeetingId id, string hash, AuditEntry changed); // 15
}
```

### 4.3 Directory — PRP 04

```csharp
namespace Meet.Core.Directory;
public interface IDirectoryService
{
    Task<SignInResult> SignInAsync(string username, string password);
    Task<PasswordChangeResult> ChangePasswordAsync(string username, string currentPassword, string newPassword, bool expired);
    Task<DirectoryUser?> GetUserAsync(Guid objectGuid);           // null = no such user; throws DirectoryUnavailableException
    Task<IReadOnlyList<UserRef>> SearchUsersAsync(string text, int maxResults); // enabled users only (W-71)
}
```

### 4.4 BBB — PRP 05

```csharp
namespace Meet.Core.Bbb;
public interface IBbbApiClient
{
    Task<BbbResult<BbbCreated>> CreateMeetingAsync(BbbCreateMeetingRequest request);
    Uri BuildJoinUrl(BbbJoinRequest request);                      // pure; never logged (B-18, B-6)
    Task<BbbResult<BbbEnded>> EndMeetingAsync(MeetingId id);
    Task<BbbResult<IReadOnlyList<BbbMeetingSummary>>> GetMeetingsAsync();
    Task<BbbResult<BbbMeetingInfo>> GetMeetingInfoAsync(MeetingId id);
}
```

### 4.5 Status — PRP 08

`ILocalSiteMonitor`, `IBbbMeetingsObserver`, `ISiteStatusBoard`, `IAcceptingMeetingsState`, `IHostMetricsReader` as in
§3.3. `SiteRouter.Plan` and `LoadLevels.StateOf` are pure static functions (P-16.6).

### 4.6 Host-side meetings — PRP 10 (11, 15 extend)

```csharp
namespace Meet.Core.Meetings;
public sealed record HostCreateCommand(MeetingId Id, string Name, UserRef Creator, IReadOnlyList<Guid> OtherOwnerIds,
    string RoomPasswordHash, RoomSettings Settings, PresentationUpload? Presentation /* (added by 11) */, string? PlacementReason,
    ActorRef Actor);   // PRP 10 creates the record WITHOUT Presentation; PRP 11 adds it (PresentationUpload is 11's)
public abstract record HostCreateResult; // Created(Room, Uri ModeratorJoinUrl) | NotOrganiser | Invalid(errors) | NotAccepting
                                          // | BbbUnavailable | SiteFull | MeetingExists | TooLarge | BbbFailed(messageKey)
public interface IHostedMeetingService
{
    Task<HostCreateResult> CreateAsync(HostCreateCommand command);                              // 10 (11: presentation)
    Task<HostJoinResult> GetJoinLinkAsync(MeetingId id, Guid actor, string? roomPasswordAttempt, SiteId? viaSite);  // 10
    Task<HostEndResult> EndAsync(MeetingId id, Guid actor, SiteId? viaSite);                    // 10; owner or admin (W-101)
    Task<ManageResult<OwnerChange>> ReplaceOwnersAsync(MeetingId id, Guid actor, IReadOnlyList<Guid> ownerIds, SiteId? viaSite);   // 15
    Task<ManageResult<bool>> ChangeRoomPasswordAsync(MeetingId id, Guid actor, string newPassword, SiteId? viaSite);              // 15
    Task<ManageResult<MeetingParticipants>> GetParticipantsAsync(MeetingId id, Guid actor, SiteId? viaSite);                     // 15
}
public interface IMeetingEndHandler { Task<bool> EndAsync(MeetingId id, MeetingEndReason reason, ActorRef actor); }
```

The host checks every role itself from AD and its own rows (W-17, P-3.2); `actor` is only an AD object GUID.
**`viaSite` rule (decided once):** every method that takes an actor takes `SiteId? viaSite` before the token. Peer
endpoints (12's and 15's `MeetingEndpoints`) pass `PeerRequestContext.CallingSite`; the home-side gateway passes
`null`. The host puts it into `ActorRef.ViaSite`, so every audit event caused over the peer API carries P-20.1's
"via site X". PRP 10 creates `GetJoinLinkAsync` and `EndAsync` with it (PRP 10 gap 2).
`ManageResult<T>` (15, row in §3.2) = `Ok(T) | NotFound | NotOwner | NotAllowed | LastOwner | Invalid(errors) | BbbUnavailable`.

### 4.7 Home-side gateway — PRP 12 (15, 16 extend)

```csharp
namespace Meet.Core.Meetings;
public interface IMeetingGateway
{
    Task<JoinOutcome> JoinAsync(SignedInUser user, SiteId host, MeetingId id, string? roomPasswordAttempt); // 12
    Task<EndOutcome> EndAsync(SignedInUser user, SiteId host, MeetingId id);                               // 12
    Task<ManageOutcome<OwnerChange>> ReplaceOwnersAsync(SignedInUser user, SiteId host, MeetingId id, IReadOnlyList<Guid> ownerIds); // 15
    Task<ManageOutcome<bool>> ChangeRoomPasswordAsync(SignedInUser user, SiteId host, MeetingId id, string newPassword);           // 15
    Task<ManageOutcome<MeetingParticipants>> GetParticipantsAsync(SignedInUser user, SiteId host, MeetingId id);                  // 15
    Task<ManageOutcome<bool>> SetAcceptingMeetingsAsync(SignedInUser admin, SiteId site, bool accepting);                         // 16
}
// Outcome records (owner 12, members as in PRP 12 §5; each nested sealed record derives from its parent):
// JoinOutcome      = Redirect(Uri JoinUrl, JoinRole Role) | PasswordRequired | WrongPassword | Blocked(TimeSpan RetryAfter)
//                    | Ended | Unavailable(SiteId Site) | NotAllowed
// EndOutcome       = Ended | NotAllowed | Unavailable(SiteId Site)
// ManageOutcome<T> = Ok(T Value) | Ended | NotAllowed | LastOwner | Invalid(IReadOnlyList<ValidationError> Errors)
//                    | Unavailable(SiteId Site)
// StartOutcome.NoSite(SiteId? Picked, IReadOnlyDictionary<SiteId, SiteState> Reasons)   (§3.3)
```

### 4.8 Peer client — PRP 09 (12, 15, 16, 17 extend)

```csharp
namespace Meet.Core.Peers;
public interface IPeerClient
{
    Task<PeerResult<SiteStatusSnapshot>> GetSiteStatusAsync(SiteId peer);                                     // 09, P-6
    Task<PeerResult<IReadOnlyList<LiveMeeting>>> GetLiveMeetingsAsync(SiteId peer);                          // 09, P-7
    Task<PeerResult<RemoteCreated>> CreateMeetingAsync(SiteId peer, Guid actor, RemoteCreateRequest request); // 12, P-8
    Task<PeerResult<RemoteJoinLink>> GetJoinLinkAsync(SiteId peer, Guid actor, MeetingId id, string? attempt);// 12, P-9
    Task<PeerResult<bool>> EndMeetingAsync(SiteId peer, Guid actor, MeetingId id);                           // 12, P-10.3 (404 → true)
    Task<PeerResult<IReadOnlyList<UserRef>>> ReplaceOwnersAsync(SiteId peer, Guid actor, MeetingId id, IReadOnlyList<Guid> ownerIds); // 15
    Task<PeerResult<bool>> ChangeRoomPasswordAsync(SiteId peer, Guid actor, MeetingId id, string newPassword); // 15
    Task<PeerResult<MeetingParticipants>> GetParticipantsAsync(SiteId peer, Guid actor, MeetingId id);       // 15
    Task<PeerResult<bool>> SetAcceptingMeetingsAsync(SiteId peer, Guid actor, bool accepting);               // 16
    Task<PeerResult<SiteSetup>> GetSetupAsync(SiteId peer, Guid actor);                                      // 17
    Task<PeerResult<AuditPage>> GetAuditAsync(SiteId peer, Guid actor, AuditQuery query);                    // 17
}
```

`RemoteCreateRequest`, `RemoteCreated`, `RemoteJoinLink` (12) and `SiteSetup` (17) are Core records in
`Meet.Core.Peers` mirroring the DTOs of §8.

## 5. Background schedule

| Service | Interval | Owner | Rule |
| --- | --- | --- | --- |
| `LocalMonitorService` | `Meet:Status:LocalMonitorSeconds` (10) | 08 | P-12, B-30 |
| `PeerPullService` | `Meet:Status:PeerPullSeconds` (15) | 09 | P-13 |
| `StartupSweepService` | once at start, after the first successful getMeetings | 10 | W-106, B-37 |
| `BackupService` | daily at `Meet:Database:BackupTimeUtc` (02:00) | 03 | D-114 |
| `AuditRetentionService` | daily | 03 | W-125 |

All use `PeriodicTimer` over `TimeProvider`, catch and log per cycle, and never run on a page request (P-13.5).

## 6. Database (`/data/meet.db`, one file per site) — tables created by PRP 03's `InitialCreate`

Encrypted with SQLite3 Multiple Ciphers, SQLCipher 4 scheme (D-110). Guids are stored as lowercase TEXT, times as
UTC `DateTime` (TEXT, `DateTimeKind.Utc` on read through a value converter). A later PRP that needs a column adds
its own migration with `dotnet ef migrations add`.

| Table | Column | Type | Notes | Owner |
| --- | --- | --- | --- | --- |
| `Users` | `Id` | INTEGER PK | | 03 |
| | `ObjectGuid` | TEXT unique | AD object GUID | |
| | `Username` | TEXT | sAMAccountName | |
| | `DisplayName` | TEXT | from AD | |
| | `LastSignInUtc` | TEXT | written by 07 | |
| `Rooms` | `MeetingId` | TEXT PK | = BBB `meetingID` (B-11) | 03 |
| | `HostSite` | TEXT | always this site | |
| | `Name` | TEXT | ≤ 100 | |
| | `CreatorGuid`, `CreatorUsername`, `CreatorDisplayName` | TEXT | | |
| | `RoomPasswordHash` | TEXT | X-13; never leaves except P-8 inbound | |
| | `MuteOnJoin`, `WaitingRoom` | INTEGER (bool) | start values (W-96) | |
| | `CreatedUtc` | TEXT | | |
| | `StartedUtc` | TEXT null | set after BBB create SUCCESS | |
| | `EndCallbackTokenHash` | BLOB null | SHA-256; cleared on use (B-23) | |
| | `PresentationFilePath`, `PresentationName` | TEXT null | B-36 | |
| | `PlacementReason` | TEXT null | W-87 | |
| `RoomOwners` | `MeetingId` | TEXT FK → Rooms, cascade | PK (`MeetingId`, `UserGuid`) | 03 |
| | `UserGuid`, `Username`, `DisplayName` | TEXT | | |
| | `AddedUtc` | TEXT | | |
| `Meetings` | `Id` | TEXT PK | history; kept after the room (W-142) | 03 |
| | `HostSite`, `Name`, `CreatorGuid`, `CreatorDisplayName` | TEXT | | |
| | `StartedUtc` | TEXT | | |
| | `EndedUtc`, `EndReason`, `PlacementReason` | TEXT null | `EndReason` = `MeetingEndReason` name | |
| `AuditLog` | `Id` | INTEGER PK | keyset cursor = (`TimeUtc`, `Id`) | 03 |
| | `TimeUtc` | TEXT | index (`TimeUtc` DESC, `Id` DESC) | |
| | `Site` | TEXT | recording site | |
| | `UserGuid`, `Username`, `UserDisplayName` | TEXT null | null = `System` | |
| | `ViaSite` | TEXT null | P-20.1 | |
| | `EventType` | TEXT | `AuditEventType` name; index (`EventType`, `TimeUtc`) | |
| | `MeetingId`, `MeetingName` | TEXT null | | |
| | `Details` | TEXT | never a secret (W-140) | |
| `SiteSettings` | `Id` | INTEGER PK (always 1) | | 03 |
| | `AcceptingMeetings` | INTEGER (bool) | default 1 (P-15.1) | |
| | `ChangedByGuid`, `ChangedByDisplayName` | TEXT null | W-T93 | |
| | `ChangedByUsername` | TEXT null | completes `AcceptingMeetingsSetting.ChangedBy` (`UserRef`) (PRP 03 gap 2) | |
| | `ChangedUtc` | TEXT null | | |
| `DataProtectionKeys` | `Id`, `FriendlyName`, `Xml` | EF Core Data Protection | auth cookie, `meet_pwchange`, presentation tokens survive restarts | 03 |

Rate-limit counters, the reconcile two-miss counters and the peer caches are in memory only (one container per
site, D-1); a restart resets them.

## 7. Configuration

Non-secret values come from `appsettings.json` (defaults, PRP 06) and `/run/config/appsettings.Site.json`
(rendered per site by `render-site.sh`, PRP 21). Secrets come only from files (X-12).

| Key | Default | Owner | Rule |
| --- | --- | --- | --- |
| `Meet:Site:Id`, `:DisplayName`, `:BbbHost` | — (`y`, `Site Y`, `y.bbb.internal`) | 02 | P-18 |
| `Meet:Peers:n:Id`, `:DisplayName`, `:BaseUrl`, `:ClientCertificateName`, `:BbbHost` | — | 02 | P-18, P-2.4 |
| `Meet:DisplayTimeZone` | `UTC` | 02 | W-7, W Q-16 |
| `Meet:Database:Path` | `/data/meet.db` | 03 | D-110 |
| `Meet:Database:KeyFile` | `/run/secrets/meet_db_key` | 03 | D-102 |
| `Meet:Database:BusyTimeoutSeconds` | `5` | 03 | *Doc › Database* |
| `Meet:Database:BackupFolder` / `BackupTimeUtc` / `BackupKeep` | `/backups` / `02:00` / `14` | 03 | D-114 |
| `Meet:Database:AuditRetentionDays` | `365` | 03 | W Q-17 |
| `Meet:Directory:Servers` | — (DC host names, own site first) | 04 | D-101 |
| `Meet:Directory:Port` / `UseLdaps` | `636` / `true` | 04 | W-21 |
| `Meet:Directory:BaseDn`, `:ServiceAccountDn`, `:ServiceAccountPasswordFile` | — / — / `/run/secrets/ldap_service_password` | 04 | |
| `Meet:Directory:AdminGroupDn`, `:OrganiserGroupDn` | — | 04 | W-13 |
| `Meet:Directory:AdminGroupName`, `:OrganiserGroupName` | `Meet-Admins`, `Meet-Organisers` (display) | 04 | W-130 |
| `Meet:Directory:NetBiosDomain` | `""` (empty = any `DOMAIN\` prefix accepted) | 04 | W-21 |
| `Meet:Directory:LookupCacheSeconds` / `SearchMinChars` / `SearchMaxResults` / `TimeoutSeconds` | `60` / `3` / `20` / `5` | 04 | P-3.2, X-8 |
| `Meet:Bbb:*` | B §5 (`ApiBaseUrl`, `PublicBaseUrl`, `SharedSecretFile`, `ChecksumAlgorithm`, `RequestTimeout`, `CallbackBaseUrl`, `LogoUrl`, `DarkLogoUrl`, `LogoutUrl` (`https://meet.bbb.internal/`), `ExpireWhenLastUserLeftMinutes`, `ExpireIfNoUserJoinedMinutes`, `DisabledFeatures`, `Welcome`) | 05 | B §5, X-6, X-11 |
| `Meet:Web:KnownProxies` | — (bridge gateway, e.g. `172.31.250.1`) | 06 | X-17 |
| `Meet:Web:Version` | from assembly informational version | 06 | W-127 |
| `Meet:Web:UserPort` | `8080` | 06 | X-1, D-100; 0 = dynamic (tests only) |
| `Meet:Dev:UseFakes`, `Meet:Dev:Users:n:*` (`Username`, `DisplayName`, `Password`, `Roles`, `Expired`) | `false` / — | 06 | Development only: refused outside Development |
| `Meet:Auth:SessionHours` | `8` | 07 | W-27 |
| `Meet:Auth:SignInFailuresPerUser` / `PerAddress` / `WindowMinutes` | `10` / `30` / `15` | 07 | W-26 |
| `Meet:Auth:ChangePasswordAttemptsPerUser` | `5` | 07 | W-35 |
| `Meet:Status:LocalMonitorSeconds` / `PeerPullSeconds` / `StaleAfterSeconds` / `BbbCheckTimeoutSeconds` | `10` / `15` / `45` / `5` | 08 | P-12, P-13 |
| `Meet:Status:CpuSampleMilliseconds` | `1000` | 08 | P-12.1 (gap between the two `/proc/stat` reads) |
| `Meet:LoadLevels:FullAtParticipants` / `FullAtVideoStreams` / `FullAtCpuPercent` / `FullAtMemoryPercent` / `BusyFromPercent` | `120` / `40` / `85` / `85` / `60` | 08 | P-14.1 |
| `Meet:PeerTls:TrustAnchorFile` | `/run/config/ca-bundle.pem` | 09 | P-2.3 |
| `Meet:PeerTls:ServerCertificateFile` / `ServerKeyFile` | `/run/secrets/peer_server_cert` / `peer_server_key` | 09 | X-1, X-2 |
| `Meet:PeerTls:ClientCertificateFile` / `ClientKeyFile` | `/run/secrets/peer_client_cert` / `peer_client_key` | 09 | P-2.3 |
| `Meet:PeerTls:ListenPort` | `8443` | 09 | X-1; 0 = dynamic (`PeerPairFixture`) |
| `Meet:PeerTls:ConnectTimeoutSeconds` / `ReadTimeoutSeconds` / `CreateTimeoutSeconds` / `OtherTimeoutSeconds` | `3` / `5` / `45` / `10` | 09 | P-4.5 |
| `Meet:Meetings:MaxLiveMeetingsPerOrganiser` | `2` | 10 | W-40 |
| `Meet:Meetings:RoomPasswordFailures` / `RoomPasswordWindowMinutes` / `RoomPasswordBlockMinutes` | `5` / `15` / `5` | 10 | X-5 |
| `Meet:Meetings:ReconcileGraceSeconds` | `30` | 10 | B-31 |
| `Meet:Meetings:WhoIsInLimit` | `20` | 15 | X-7 |
| `Meet:Presentations:Path` / `MaxBytes` / `LinkLifetime` | `/data/presentations` / `31457280` / `00:15:00` | 11 | B-35–B-38 |
| `Meet:Setup:HttpsCertificateFile` | `/run/config/certs/meet.crt` | 17 | W-127, D-59 |
| `Meet:Setup:BbbVersion` | rendered from `bbb-docker.lock` (`3.0.39 · <sha7>`) | 17 | D-101 |

**Docker secrets** (`/run/secrets/<name>`, mode 0400, owner UID 1654, D-102, D-103):

| Secret | Contents | Read by |
| --- | --- | --- |
| `meet_db_key` | 64 hex characters (256-bit) | 03 |
| `bbb_shared_secret` | = bbb-docker `.env` `SHARED_SECRET` | 05 |
| `ldap_service_password` | read-only service account password | 04 |
| `peer_server_cert`, `peer_server_key` | `webapp-<site>` serverAuth cert + chain (PEM) and key | 09 |
| `peer_client_cert`, `peer_client_key` | `webapp-<site>` clientAuth cert + chain (PEM) and key | 09 |

**Public config mounts** (read-only): `/run/config/appsettings.Site.json`, `/run/config/ca-bundle.pem` (also
`SSL_CERT_FILE`, D-104, and `LDAPTLS_CACERT` for libldap, which ignores `SSL_CERT_FILE`; both set in
`deploy/meet/compose.yml` by PRP 21, PRP 04 G3), `/run/config/certs/meet.crt`.

**Cookies** (all HttpOnly and Secure; names per PRP 07 G8):

| Cookie | Purpose | Owner |
| --- | --- | --- |
| `meet_auth` | Authentication cookie | 07 |
| `meet_pwchange` | Expired-password change ticket (X-15) | 07 |
| `meet_af` | Antiforgery | 06 |
| `meet_tmp` | TempData | 06 |

## 8. Peer API

Base `https://webapp-<host>.bbb.internal`, peer listener only (P-1.5, X-1). JSON camelCase, unknown members ignored,
additive changes only (P-4.1). Headers (`PeerHeaders`): `Meet-Acting-User` (AD object GUID, every call except
P-6/P-7), `Meet-Request-Id` (new GUID, logged by both sides). Errors: RFC 7807 + `code` from P-4.4
(`PeerErrorCodes`).

| Route (`PeerRoutes`) | Request DTO | Response DTO | Owner |
| --- | --- | --- | --- |
| `GET /internal/site-status` | — | `SiteStatusDto` | 09 |
| `GET /internal/meetings?live=true` | — | `LiveMeetingsDto` | 09 |
| `POST /internal/meetings` (multipart: `meeting` JSON + optional `presentation` file) | `CreateMeetingDto` | 201 `CreatedMeetingDto` | 12 |
| `POST /internal/meetings/{id}/join-links` | `JoinLinkRequestDto` | `JoinLinkDto` | 12 |
| `POST /internal/meetings/{id}/end` | `{}` | 204 | 12 |
| `PUT /internal/meetings/{id}/owners` | `ReplaceOwnersDto` | `OwnersDto` | 15 |
| `PUT /internal/meetings/{id}/password` | `ChangeRoomPasswordDto` | 204 | 15 |
| `GET /internal/meetings/{id}/participants` | — | `ParticipantsDto` | 15 |
| `PUT /internal/site-status/accepting-meetings` | `AcceptingMeetingsDto` | `AcceptingMeetingsDto` | 16 |
| `GET /internal/setup` | — | `SetupDto` | 17 |
| `GET /internal/audit?fromUtc&toUtc&eventType&user&meeting&limit&before` | — | `AuditPageDto` | 17 |

DTOs (`Meet.Peer.Contracts`, all `sealed record`):

| DTO | Members | Owner |
| --- | --- | --- |
| `SiteStatusDto` | `site`, `bbbHealthy`, `acceptingMeetings`, `meetings`, `participants`, `videoStreams`, `cpuPercent`, `memoryPercent`, `checkedAtUtc` (P-6); `acceptingChangedBy?` (display name), `acceptingChangedAtUtc?` (16, additive) | 09, extended by 16 |
| `PersonDto` | `id` (GUID), `displayName`, `username?` (additive; search by username W-53) | 09 |
| `LiveMeetingDto` | `meetingId`, `name`, `hostSite`, `creator` (`PersonDto`), `owners` (`PersonDto[]`), `startedAtUtc`, `participants`, `placementReason?` | 09 |
| `LiveMeetingsDto` | `site`, `meetings` (`LiveMeetingDto[]`) | 09 |
| `RoomSettingsDto` | `muteOnJoin`, `waitingRoom` | 12 |
| `CreateMeetingDto` | `meetingId`, `name`, `ownerIds`, `roomPasswordHash`, `settings`, `presentationName?`, `placementReason?` (P-8.1) | 12 |
| `CreatedMeetingDto` | `meetingId`, `hostSite`, `name`, `owners`, `joinUrl` (P-8.4) | 12 |
| `JoinLinkRequestDto` | `roomPasswordAttempt?` | 12 |
| `JoinLinkDto` | `joinUrl`, `role` (`moderator`/`viewer`) | 12 |
| `ReplaceOwnersDto` / `OwnersDto` | `ownerIds` / `owners` (`PersonDto[]`) | 15 |
| `ChangeRoomPasswordDto` | `newPassword` | 15 |
| `ParticipantDto` / `ParticipantsDto` | `fullName`, `role` / `meetingId`, `participants`, `startedSettings` (`RoomSettingsDto`), `owners` (`PersonDto[]`, additive) | 15 |
| `AcceptingMeetingsDto` | `acceptingMeetings` | 16 |
| `CertificateInfoDto` | `kind` (`peer-client`/`peer-server`/`https`), `name`, `expiresAtUtc` | 17 |
| `SetupDto` | `site`, `address`, `webAppVersion`, `bbbVersion`, `certificates`, `limits`, `loadLevels`, `timers`, `groups` (P-11.2) | 17 |
| `AuditMeetingDto` | `id`, `name?` | 17 |
| `AuditItemDto` / `AuditPageDto` | `id`, `timeUtc`, `site`, `user` (`PersonDto?`), `action`, `meeting` (`AuditMeetingDto?`), `details` / `items`, `nextCursor`, `total` | 17 |

A join URL is never logged, stored or put in a page (P-9.4, U-12.6); the room password and hash are never
returned (W-140).

## 9. Web routes

| Route | Page / endpoint | Listener | Who | Owner |
| --- | --- | --- | --- | --- |
| `/` | `Pages/Index` (Live now; handler `Cards`; POST `Join`) | user | signed in | 13 |
| `/account/signin` | `Pages/Account/SignIn` | user | anonymous | 07 |
| `/account/signout` | POST only | user | signed in | 07 |
| `/account/changepassword` | `Pages/Account/ChangePassword` (dialog fallback; `?expired=1` bare layout) | user | signed in, or holding `meet_pwchange` | 07 |
| `/meetings/new` | `Pages/Meetings/New` (handlers `Start` JSON, `Load`, `SearchOwners`, `Join`) | user | organisers | 14 |
| `/meetings/{id:guid}/manage` | `Pages/Meetings/Manage` (handlers `Participants`, `AddOwner`, `RemoveOwner`, `Password`, `End`, `Join`) | user | owners (404 otherwise, W-90) | 15 |
| `/admin` | `Pages/Admin/Index` (handlers `Sites`, `Stop`, `Resume`, `End`) | user | admins (404 otherwise) | 16 |
| `/admin/audit` | `Pages/Admin/Audit` (handler `Csv`) | user | admins | 17 |
| `/admin/setup` | `Pages/Admin/Setup` | user | admins | 17 |
| `/bbb/meeting-ended/{meetingId:guid}` | `MeetingEndedEndpoint` (GET, POST; anonymous; always 200) | user | BBB | 10 |
| `/bbb/presentations/{meetingId:guid}` | `PresentationEndpoint` (anonymous; token) | user | BBB | 11 |
| `/branding/*` | static | user | anyone | 06 |
| `/healthz` | liveness (X-16) | user | container | 06 |
| `/internal/*` | §8 | **peer only** | peer certificate | 09 |

Role checks for pages: a page the role does not allow returns **404** for Manage and Admin (W-90, W §12) and
redirects to Sign in when signed out; U-2.1's "403" is read as 404 for these pages.

## 10. Deployment artefacts (`deploy/`)

Every file that changes a VM is here; VMs change only by running these (D-0, *Lab › Everything goes through the
repo*). Shell scripts are Bash, `set -euo pipefail`, idempotent, shellcheck-clean, source `deploy/scripts/lib/common.sh`.

| Path | Purpose | Owner | Extended by |
| --- | --- | --- | --- |
| `deploy/scripts/lib/common.sh` | `log`, `die`, `require_root`, `require_cmd`, `load_site_env`, `render_template` (envsubst with an explicit variable list), `confirm_sha` | 00 | 18–23 |
| `deploy/tests/` | bats tests and fixtures for pure shell functions | 01 | 18–23 |
| `tools/check-shell.sh` | shellcheck every `*.sh` + run bats | 00 | 01 |
| `deploy/upstream/bbb-docker.lock` | repo URL, branch, commit SHA, submodule SHAs (D-10) | 18 | — |
| `deploy/upstream/fetch-bbb-docker.sh` | clone/checkout the locked SHA with submodules; fail on mismatch | 18 | — |
| `deploy/upstream/compose/docker-compose.yml` | committed generate-compose output (D-14) | 18 | 22 (if per-site) |
| `deploy/upstream/images.lock` | name, tag, image ID, digest, source for every image (D-15) | 18 | 20 (haproxy), 21 (aspnet, sdk, meet) |
| `deploy/upstream/pin-images.sh` | list, pull, record, fail on floating tags | 18 | — |
| `deploy/sites/site.env.template`, `lab-x.env`, `lab-y.env` | per-site non-secret values (D-12, D-80) | 18 | 19, 20, 21 |
| `deploy/bbb/env.template` | bbb-docker `.env` (D-11) | 18 | — |
| `deploy/bbb/overrides/README.md` | override register (D-20) | 18 | 22 |
| `deploy/bbb/overrides/docker-compose.override.yml`, `coturn/turnserver.conf`, `html5/bbb-html5.yml`, `freeswitch/*`, `patches/*.diff`, `bbb-web/ca-trust.sh` | O-1 … O-7 | 18 | 22 (L-3 fallback, O-7 method) |
| `deploy/host/prepare-vm.sh`, `deploy/host/lib/*.sh`, `deploy/host/files/*` | VM preparation (D-60–D-68) | 19 | — |
| `deploy/cis/exceptions.md`, `deploy/cis/tailoring.xml` | CIS exceptions and SSG tailoring (D-69) | 19 | 22 |
| `deploy/hyperv/New-SiteVm.ps1` | reference VM settings for [infra] (section 11) | 19 | — |
| `deploy/lab/` (`router/nftables.conf`, `dns/New-LabDnsViews.ps1`, `ad/lab-users.csv`, `ad/New-LabAdSeed.ps1`, `README.md`) | reproducible lab definitions for [infra] (D-90–D-92) | 19 | — |
| `deploy/haproxy/compose.yml`, `haproxy.cfg.template`, `crt-list.template` | front door (D-30–D-38, X-1) | 20 | — |
| `deploy/scripts/new-csr.sh` | key + CSR on the VM (D-57) | 20 | — |
| `deploy/meet/Dockerfile` | multi-stage image build, context = repo root | 21 | — |
| `deploy/meet/compose.yml` | Meet container (D-100, X-1 ports 5000 and 5001) | 21 | — |
| `deploy/meet/appsettings.Site.json.template` | §7 per-site values | 21 | — |
| `deploy/scripts/render-site.sh`, `new-secrets.sh`, `install-site.sh`, `verify-site.sh`, `backup-config.sh` | R-1 steps and D-95 checks | 21 | 22, 23 |
| `deploy/lab/proofs/*` | helper scripts used by the lab proofs | 22 | — |
| `deploy/bundle/build-bundle.sh`, `verify-bundle.sh` | offline bundle (D-81–D-86) | 23 | — |
| `docs/test-plan.md` | pilot, cross-site, web app and lab test cases with pass/fail (living) | 01 | every PRP with a lab check |
| `docs/lab-proofs.md` | proven / not-proven table with evidence (§11) | 22 | — |
| `docs/install-guide.md`, `docs/runbooks/{install,upgrade,backup-restore,certificate-renewal,key-rotation,add-a-site}.md` | engineer documents (R-1–R-6) | 23 | — |
| `docs/certificates/trust-pack.md`, `deploy/scripts/trust-pack.sh` | trust pack for XA, YA, ZA (*Doc › Establishing server certificates* step 7): subjects, SHA-256 fingerprints, validity, `bbb.internal` constraint, test address, contact | 23 | — |

Host paths (D-62) and container mounts: `/srv/secure/meet/data` → `/data`, `/srv/secure/meet/backups` → `/backups`,
`/srv/secure/secrets/*` → `/run/secrets/*`, `/srv/secure/config/meet/` → `/run/config/`. Published ports:
`127.0.0.1:5000:8080` (user) and `127.0.0.1:5001:8443` (peer).

## 11. Lab proofs consumed later (PRP 22 → `docs/lab-proofs.md`)

| Proof | Default until proven | Consumers |
| --- | --- | --- |
| L-1 callback method, parameters, signature on 3.0.39 | GET, no signature, token only (B-26) | 10 |
| L-2 / T-7 / O-7 bbb-web reaches `https://meet.bbb.internal` and trusts the CA | works via mounted CA (D-24) | 10, 11, 18 |
| L-3 where `bbb-html5.yml` is mounted | compose override mount; else `clientSettingsOverrideJsonUrl` served by Meet (a new endpoint, added by 22 only if needed) | 18 |
| L-10 presentation types offline, Collabora off; real upload limit | all B-35 types accepted; B OQ-17 | 11 |
| L-8, L-11–L-16 BBB parameters | as `bbb-integration.md` §4 | 05 |
| D-14 / D OQ-D33 generate-compose per site or shared | shared | 18 |
| SQLite3MC native library in the image, Zetetic opens the file, backup/restore/rekey with WAL (D-112, D-114, T-8) | online backup API with the same key | 03, 21 |
| LDAPS from the container; expired-password change with the service account (W-32); AD sub-codes | as PRP 04 | 04, 07 |
| HAProxy non-root binding (D-37), SELinux labels (D-68) | as PRPs 19–21 | 19–21 |
| Forwarded headers with `"userland-proxy": false` (D-65): on lab VM Y with D-65's `daemon.json`, curl through HAProxy to `127.0.0.1:5000` and `127.0.0.1:5001` both answer; the `RemoteIpAddress` Meet logs equals the rendered `Meet:Web:KnownProxies` (X-17); a laptop request's logged client address is the laptop's, not the gateway (a `verify-site.sh` check, 21) | loopback publishes work through Docker's iptables hairpin NAT (`route_localnet`) and Meet sees the bridge gateway. If the proof fails: turn `userland-proxy` back on and record a CIS Docker exception in `deploy/cis/exceptions.md` | 06, 07, 19, 21 |
