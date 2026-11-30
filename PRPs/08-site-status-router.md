---
id: 08-site-status-router
title: Site status — local monitor, load levels, acceptingMeetings, router, cap
status: ready
depends_on: [03-data-encrypted-sqlite, 05-bbb-api-client, 06-web-shell-design-system]
group: 2
milestone: v1
confidence: 8/10
---

# PRP 08 — Site status — local monitor, load levels, acceptingMeetings, router, cap

> `depends_on`: **03** — `ISiteSettingsStore` (`GetAcceptingAsync`, `SetAcceptingAsync(setting, audit)` in one
> transaction), the `AcceptingMeetingsSetting` record it created (contracts §3.3, owner 03) and the `SiteSettings`
> row (default accepting, P-15.1); `TempDatabase` for integration tests.
> **05** — `IBbbApiClient.GetMeetingsAsync`, `BbbMeetingSummary` (+ `HasEnded`), `BbbResult<T>` and its cancellation
> rule (caller cancellation throws, HTTP timeout is `Unavailable`), and `FakeBbbServer`. Also uses PRP 02's
> `SiteId`, `SiteInfo`, `ISiteDirectory`, `ActorRef`, `UserRef`, `LiveMeeting`, `MeetingId`, `AuditEntry`,
> `AuditEventType`, `UiText`, `MeetOptions`. **06** — `ServiceRegistration` and `Program.cs` (08 registers its
> services and its hosted `LocalMonitorService` there — see Integration points).

## 1. Goal

Each Meet knows, in memory and without a page request ever calling BBB, how its own site is doing, and can turn any
site's numbers into a state and a routing plan with pure functions. At the end of this PRP: `LocalSiteMonitor` runs
every `Meet:Status:LocalMonitorSeconds` under `LocalMonitorService`, calls `getMeetings` with a 5 s limit, keeps
`bbbHealthy`, meeting/participant/video counts and the running meetings of the last successful reply, tells every
`IBbbMeetingsObserver` after each successful reply, reads whole-VM CPU and memory from `/proc`, and stamps
`checkedAtUtc`; `LoadLevels`, `Staleness`, `SiteRouter` and `LiveMeetingCap` are pure static functions covering
every row of P-14.3 and P-16 with tests at the exact boundaries; `IAcceptingMeetingsState` persists Stop/Resume with
its audit event in one transaction and survives a restart; and `ISiteStatusBoard` gives pages and the router the
local `SiteView` (PRP 09 adds the peers' views through the seam this PRP leaves).

**Definition of done**
- [ ] Every type contracts §3.3 gives to PRP 08 exists, one public type per file, plus `RouteBlock` and
      `AcceptingMeetingsState` (*Contract gaps* 1, 2).
- [ ] `src/Meet.Core/Options/StatusOptions.cs` and `LoadLevelOptions.cs` bind `Meet:Status` and `Meet:LoadLevels`
      with P-18 validation and `ValidateOnStart()`.
- [ ] `src/Meet.Web/Infrastructure/ProcFsHostMetricsReader.cs` and `src/Meet.Web/Background/LocalMonitorService.cs` exist.
- [ ] Every row of P-14.3 and every boundary in §6 passes (`LoadLevels_*`), including exactly 60 % and 100 % of
      each threshold and CPU and memory at 85 %.
- [ ] `Staleness_*` pass for 44 s fresh, 46 s stale, a stuck `checkedAtUtc` and recovery (P-13.2).
- [ ] `SiteRouter_*` matrix passes: every state × {Automatic, picked home, picked other}, tie-break, NoSite reasons.
- [ ] `LiveMeetingCap_*` pass (creator counted, owners not).
- [ ] `LocalSiteMonitor_*` pass against `FakeBbbServer`: healthy, FAILED, timeout, transition logged once,
      observers called only after success.
- [ ] `AcceptingMeetingsState_*` pass on `TempDatabase`: one audit per change, none on a no-op, survives restart.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations*.

## 2. Why

- Every routing decision, every Host on option, every Admin site card and the "site is unavailable" banners read
  this status (*Doc › Web App › Routing and status sharing*, *Choosing a site for a new meeting*). Getting the
  boundaries wrong silently sends meetings to a full site or refuses a site that has room.
- Unblocks **09** (it serves `site-status` from this snapshot and adds peer views to the board), **10** (create
  checks accepting, health and Full on the local snapshot; `RoomReconciler` is an `IBbbMeetingsObserver`),
  **12** (`SiteRouter.Plan`, `LiveMeetingCap`), **14** (load strip and Host on labels from `SiteView`),
  **16** (site cards, Stop/Resume through `IAcceptingMeetingsState`), **17** (Setup shows the options).
- Design: *Doc › Web App › Routing and status sharing* (*Local monitor, every ~10 s*; *Peer sharing, every ~15 s*;
  *Choosing a site for a new meeting*), *Admin page*, *Live meetings per organiser*; canvas `AdminSetup.dc.html`
  (threshold values), `NewRoom.dc.html` (`siteLoad` tweak: Normal / Site Y full / Site X not taking new meetings /
  Site X unavailable), `SiteChoiceB.dc.html`, `Admin.dc.html`, `AdminSiteDown.dc.html`. Rules P-11.1, P-12, P-13.2,
  P-14, P-15, P-16, P-17.5, P-18, P-21, W-40, W-74, W-80, W-81, W-111, W-115, B-30, B-32, B-34.

## 3. Scope

**In scope**
- Status records and ports in `Meet.Core.Status`, routing in `Meet.Core.Routing` (contracts §3.3 rows owned by 08).
- `LocalSiteMonitor`, `SiteStatusBoard` (local view; the peer seam), `AcceptingMeetingsState`, the pure functions.
- `StatusOptions`, `LoadLevelOptions` and their validation (P-18).
- `ProcFsHostMetricsReader` (Meet.Web/Infrastructure) and `LocalMonitorService` (Meet.Web/Background).
- Using PRP 02's W-A20 / W-A21 / via-site texts (`UiText.AuditStoppedNewMeetings`, `AuditResumedNewMeetings`,
  `AuditViaSite`); no new texts.

**Explicitly out of scope** (and the PRP that owns it instead)
- Peer pull, `IPeerStatusCache`, `PeerFeed`, peer `SiteView`s, `GET /internal/site-status`, the W-A30 transition
  audit — **PRP 09**. The board here returns peers as Unavailable with no status until 09 feeds them.
- Reconciling rooms against `getMeetings` (B-31 – B-33) and the start-up sweep (W-106) — **PRP 10** (it implements
  `IBbbMeetingsObserver`).
- The attempt loop, serialising starts per user, cross-site create, `StartOutcome` — **PRP 12** (`MeetingStarter`).
- Host on, load strip, status pills, site cards — **PRPs 14, 16** (they render `SiteView` and `SiteState`).
- `PUT /internal/site-status/accepting-meetings` and the admin role check — **PRP 16**.
- Showing the thresholds and timers on Setup — **PRP 17**.
- Writing threshold values per site into `appsettings.Site.json` — **PRP 21**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Sizing estimate that sets the thresholds (P Q-5, W Q-13) | you | Uses the canvas defaults 120 / 40 / 85 / 85 / 60 as configuration |
| Load test to the sizing target | test | Thresholds stay defaults; the code is unchanged when they change |
| Internal NTP on both VMs (P-13.2 compares clocks) | network / infra | Tests use `FakeTimeProvider`; the lab check waits |
| Lab VMs (whole-VM `/proc` figures in a container) | infra | `/proc` parsing is tested with fixtures; the container check is PRP 21/22 |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Types, owners, seams | `PRPs/ai_docs/contracts.md` §3.3, §4.5, §5 (background schedule), §7 (`Meet:Status:*`, `Meet:LoadLevels:*`) |
| Local monitor | `PRPs/ai_docs/peer-and-routing.md` P-12.1 – P-12.3; `bbb-integration.md` B-30, B-32, B-34 |
| Staleness | P-13.2, P-13.3 |
| Levels and thresholds | P-14.1 – P-14.5; `web-app-spec.md` W-74 |
| acceptingMeetings | P-11.1, P-15; W-113 – W-115; audit W-A20, W-A21 |
| Routing | P-16.1 – P-16.6, P Q-1; W-80, W-81, W-84 |
| Cap | W-40 – W-43, P-17.5, P Q-11 |
| Config validation | P-18 last paragraph; contracts §3.11 row `StatusOptions, LoadLevelOptions` |
| Required tests | P-21 (router, levels, staleness, reconcile-not-here) |
| Design doc | `docs/architecture.html` › Web App › "Routing and status sharing" (all three subsections), "Choosing a site for a new meeting" (two paragraphs under it), "Admin page", "Live meetings per organiser" |
| Canvas | `design/meet-canvas/AdminSetup.dc.html` ("Load levels" rows: Full at 120 people or 40 video streams; Also full at CPU 85% or memory 85%; Busy from 60% of full; Status checked every 10 s / other site 15 s; unavailable after 45 s); `NewRoom.dc.html` `siteLoad` tweak; `Admin.dc.html` (stopped card note W-T93) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §3.1, §3.3, §3.8, §4.5, §5, §7 | Every signature here |
| `src/Meet.Core/Sites/*` (02) | `SiteId`, `SiteInfo`, `ISiteDirectory` (home first in `All`) |
| `src/Meet.Core/Bbb/*` (05) | `IBbbApiClient`, `BbbMeetingSummary.HasEnded`, `BbbResult<T>` |
| `src/Meet.Core/Persistence/ISiteSettingsStore.cs`, `src/Meet.Data/Stores/SiteSettingsStore.cs` (03) | Persistence of the setting and its audit in one transaction |
| `src/Meet.Core/Audit/*` (02) | `AuditEntry`, `AuditEventType.StoppedNewMeetings` / `ResumedNewMeetings` |
| `src/Meet.Core/Text/UiText.cs` (02) | `AuditStoppedNewMeetings`, `AuditResumedNewMeetings`, `AuditViaSite` |
| `src/Meet.Core/Options/MeetOptions.cs` + validator (02) | Validation pattern to copy |
| `src/Meet.Web/Composition/ServiceRegistration.cs`, `Program.cs` (06) | Where to register |
| `tests/Meet.Testing/**` (01, 03, 05) | `TempDatabase`, `FakeBbbServer`, `FixedOptionsMonitor<T>`, `TempFolder` |

### Library / API notes
| Package / API | Used for |
| --- | --- |
| BCL `TimeProvider`, `PeriodicTimer(TimeSpan, TimeProvider)` (.NET 8+), `Task.Delay(TimeSpan, TimeProvider, CancellationToken)` | Monitor cadence and the ~1 s gap between the two `/proc/stat` reads |
| `Microsoft.Extensions.TimeProvider.Testing` 10.0.x — `FakeTimeProvider.Advance` | Every time-based test |
| `Microsoft.Extensions.Hosting.Abstractions` 10.0.x — `BackgroundService` | `LocalMonitorService` (Meet.Web) |
| `Microsoft.Extensions.Options` 10.0.x — `IValidateOptions<T>`, `ValidateOnStart()` | P-18 validation |
| `Microsoft.Extensions.Logging.Abstractions` 10.0.x — `[LoggerMessage]` | Transition logs (event ids 8000–8099) |
| Linux `/proc/stat`, `/proc/meminfo` (RHEL 9 kernel 5.14, read inside the Debian-based aspnet container) | CPU and memory |

### Known gotchas
```
# CRITICAL G1 — floating-point boundaries. "Busy from 60 %" and "Full at L ≥ 1" must hold EXACTLY at 72/120, 24/40,
#   120/120, 40/40. Decide every threshold with integer cross-multiplication, never with a double compare:
#     full:  participants * 1 >= FullAtParticipants  ||  videoStreams >= FullAtVideoStreams
#            || cpu >= FullAtCpuPercent || memory >= FullAtMemoryPercent
#     busy:  participants * 100 >= BusyFromPercent * FullAtParticipants
#            || videoStreams * 100 >= BusyFromPercent * FullAtVideoStreams
#   LoadRatio (double) is ONLY for ordering in the router and for display; never for a level decision.
#   (long arithmetic: 100 * int.MaxValue overflows int.)

# CRITICAL G2 — /proc/stat columns. The first line is "cpu  user nice system idle iowait irq softirq steal guest
#   guest_nice". guest and guest_nice are ALREADY included in user and nice: summing all ten double-counts.
#   total = user+nice+system+idle+iowait+irq+softirq+steal; idle = idle+iowait; CPU% = 100 × Δ(total−idle) / Δtotal.
#   Δtotal == 0 (two reads in the same jiffy) → keep the previous value. Older kernels have fewer columns: treat
#   missing ones as 0. Values are in USER_HZ ticks; only the ratio matters.

# CRITICAL G3 — /proc in a container shows the WHOLE VM (Docker does not isolate /proc/stat or /proc/meminfo).
#   That is what the design wants (*Doc › Local monitor*). Never use System.Diagnostics.Process, Environment
#   .ProcessorCount-based maths, cgroup files or GC.GetGCMemoryInfo (they show Meet's own container) (P-12.1).
#   MemAvailable (not MemFree) is the right "available" figure (kernel ≥ 3.14). memory% = 100 × (1 − Avail/Total).

# G4 — the workstation is Windows: /proc does not exist under `dotnet run`. ProcFsHostMetricsReader takes its root
#   ("/proc") in the constructor; when /proc/stat is missing it returns HostMetrics(0, 0) and logs ONE warning
#   ("host metrics unavailable: /proc/stat not found"). Not an exception per cycle, not silence.

# G5 — the getMeetings time limit is the monitor's own (BbbCheckTimeoutSeconds = 5), shorter than the BBB client's
#   RequestTimeout (10). Use a linked CTS. When OUR CTS fires the client throws OperationCanceledException (PRP 05
#   G4); catch it `when (!stoppingToken.IsCancellationRequested)` and treat it as unhealthy. Let a stopping-token
#   cancellation end the service.

# G6 — "running" in BBB is not "listed". A meeting created but not yet joined has running=false and is still a live
#   meeting (B-21, W-T73 "It's now in Live now"). RunningMeetings = every summary with a GUID id that has NOT ended
#   (!HasEnded), whatever `running` says. Ended-but-still-listed meetings are excluded.

# G7 — RunningMeetings and the counts come from the last SUCCESSFUL reply only (B-32, P-19.4). A failed check
#   keeps the previous RunningMeetings (so PRP 09's feed does not flicker to empty), sets BbbHealthy=false (which
#   makes the site Unavailable and hides its meetings, P Q-6) and still updates CheckedAtUtc and the metrics.

# G8 — observers run after a successful reply only, sequentially, each in its own try/catch. One observer throwing
#   (PRP 10's reconciler hitting a locked database) must not stop the others, the metrics or the snapshot.
#   Log it at Error with the observer type name; never rethrow out of CheckAsync.

# G9 — IAcceptingMeetingsState.Current must be loaded BEFORE the first request. Hosted services registered in
#   builder.Services start (StartAsync) before Kestrel accepts connections; do the load in
#   LocalMonitorService.StartAsync (await it, then base.StartAsync), not inside ExecuteAsync, which runs concurrently.

# G10 — Staleness uses the CALLER's clock for "age" and the peer's clock only for the stuck-monitor check (P-4.2,
#   P-13.2). For the local site, receivedUtc == checkedAtUtc (P-12.3). Exactly 45 s is still fresh ("at most").

# G11 — Two Stop clicks (two admins, or the peer API and a page) race. Serialise SetAsync with a SemaphoreSlim and
#   compare with the current value inside the lock, so the no-op rule (P-11.1) and "audit once" hold.

# G12 — "Automatic → home first when eligible" (P-16.3.1) then "every next attempt by lowest L, tie home"
#   (P-16.3.2). When home is eligible it is first even if a peer has a lower L. Equal L between two peers (a third
#   site) → order by SiteId for determinism.

# NOT problems — do not defend against them:
#   - Levels up to ~15 s old for peers: the create call decides (P-16.4). No re-check here.
#   - A third site: everything iterates ISiteDirectory.All; nothing here assumes two sites (P-1.1).
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ===== CREATED: src/Meet.Core/Status/ (namespace Meet.Core.Status), one file each — contracts §3.3 =====
public sealed record SiteStatusSnapshot(SiteId Site, bool BbbHealthy, bool AcceptingMeetings, int Meetings,
    int Participants, int VideoStreams, int CpuPercent, int MemoryPercent, DateTime CheckedAtUtc);   // P-6
public readonly record struct HostMetrics(int CpuPercent, int MemoryPercent);
public interface IHostMetricsReader { Task<HostMetrics> ReadAsync(CancellationToken cancellationToken); }
public interface ILocalSiteMonitor
{
    SiteStatusSnapshot Current { get; }
    IReadOnlyDictionary<MeetingId, BbbMeetingSummary> RunningMeetings { get; }   // last SUCCESSFUL getMeetings (G6, G7)
    Task CheckAsync(CancellationToken cancellationToken);
}
public interface IBbbMeetingsObserver
{
    Task OnMeetingsAsync(IReadOnlyList<BbbMeetingSummary> meetings, CancellationToken cancellationToken);
}
public enum SiteState { Light, Busy, Full, NotAccepting, Unavailable }          // P-14.3
public sealed record SiteView(SiteInfo Site, SiteState State, SiteStatusSnapshot? Status, DateTime? ReceivedUtc,
    DateTime? LastSeenUtc, double LoadRatio, AcceptingMeetingsSetting? Accepting);
public static class LoadLevels
{
    public static SiteState StateOf(SiteStatusSnapshot? status, bool fresh, LoadLevelOptions options);
    public static double LoadRatio(SiteStatusSnapshot status, LoadLevelOptions options);   // P-14.2, ordering only (G1)
    public static bool IsOverThreshold(SiteStatusSnapshot status, LoadLevelOptions options); // Full rule (G1)
}
public static class Staleness
{
    public static bool IsFresh(DateTime receivedUtc, DateTime checkedAtUtc, DateTime nowUtc, TimeSpan staleAfter);
}
public interface ISiteStatusBoard
{
    SiteView Local { get; }
    IReadOnlyList<SiteView> All { get; }        // home first, then ISiteDirectory.Peers order
    SiteView Get(SiteId site);                  // ArgumentException for an unknown site
}
public sealed class SiteStatusBoard : ISiteStatusBoard { /* see pseudocode; PRP 09 extends */ }
public interface IAcceptingMeetingsState
{
    AcceptingMeetingsSetting Current { get; }
    Task LoadAsync(CancellationToken cancellationToken);                       // ADDED here (Contract gaps 2, G9)
    Task<bool> SetAsync(bool accepting, ActorRef actor, CancellationToken cancellationToken);   // true = changed
}
public sealed class AcceptingMeetingsState : IAcceptingMeetingsState { }        // ADDED (Contract gaps 1)
public sealed class LocalSiteMonitor : ILocalSiteMonitor { }

// ===== CREATED: src/Meet.Core/Routing/ (namespace Meet.Core.Routing) =====
public sealed record HostChoice(SiteId? Site)                                  // null = Automatic
{
    public static HostChoice Automatic { get; } = new((SiteId?)null);
    public static HostChoice For(SiteId site) => new(site);
    public bool IsAutomatic => Site is null;
}
public abstract record RouteBlock                                              // ADDED (Contract gaps 1)
{
    private RouteBlock() { }
    public sealed record NoSite(IReadOnlyList<SiteReason> Reasons) : RouteBlock;       // every site and why
    public sealed record AskSwitch(SiteId Other, SiteState PickedState) : RouteBlock;  // W-74, W-84
    public sealed record SiteReason(SiteId Site, SiteState State);
}
public sealed record RoutePlan(IReadOnlyList<SiteId> Candidates, bool AskBeforeSwitch, RouteBlock? Block);
public static class SiteRouter
{
    public static RoutePlan Plan(HostChoice choice, SiteId home, IReadOnlyList<SiteView> sites);   // pure, P-16.6
    public static bool IsEligible(SiteState state) => state is SiteState.Light or SiteState.Busy;  // P-16.1
}
public static class LiveMeetingCap
{
    public static int CountFor(Guid creator, IEnumerable<LiveMeeting> meetings);  // distinct by Id, Creator only
    public static bool IsReached(int count, int max) => count >= max;             // W-40
}

// ===== CREATED: src/Meet.Core/Options/ =====
public sealed class StatusOptions          // "Meet:Status" — P-12, P-13, contracts §7
{
    public int LocalMonitorSeconds { get; set; } = 10;
    public int PeerPullSeconds { get; set; } = 15;
    public int StaleAfterSeconds { get; set; } = 45;
    public int BbbCheckTimeoutSeconds { get; set; } = 5;
    public int CpuSampleMilliseconds { get; set; } = 1000;   // the "about 1 s" between /proc/stat reads (Contract gaps 6)
}
public sealed class LoadLevelOptions       // "Meet:LoadLevels" — P-14.1
{
    public int FullAtParticipants { get; set; } = 120;
    public int FullAtVideoStreams { get; set; } = 40;
    public int FullAtCpuPercent { get; set; } = 85;
    public int FullAtMemoryPercent { get; set; } = 85;
    public int BusyFromPercent { get; set; } = 60;
}

// ===== CREATED: src/Meet.Web/ =====
// Infrastructure/ProcFsHostMetricsReader.cs   : IHostMetricsReader   (ctor: string procRoot, TimeProvider, IOptions<StatusOptions>, ILogger)
// Background/LocalMonitorService.cs           : BackgroundService    (ctor: ILocalSiteMonitor, IAcceptingMeetingsState, TimeProvider, IOptions<StatusOptions>, ILogger)

// ===== USED (owned elsewhere) =====
// 03: ISiteSettingsStore.GetAcceptingAsync(ct) / SetAcceptingAsync(AcceptingMeetingsSetting, AuditEntry, ct)
// 03: Meet.Core.Status.AcceptingMeetingsSetting(bool Accepting, UserRef? ChangedBy, DateTime? ChangedUtc) — USE,
//     owner 03 (contracts §3.3; PRP 03 Contract gap 1). Do not create it again (C-1).
// 05: IBbbApiClient.GetMeetingsAsync(ct) → BbbResult<IReadOnlyList<BbbMeetingSummary>>
// 02: ISiteDirectory.Home/Peers/All/Get, LiveMeeting, ActorRef, AuditEntry, AuditEventType, UiText
// 09 (later): IPeerStatusCache, PeerFeed — NOT referenced here (C-1)
```

### Task list — in order
1. **CREATE** `src/Meet.Core/Options/StatusOptions.cs`, `LoadLevelOptions.cs` and their validators. PRP 02 keeps
   validators `internal` beside an `AddMeet…` extension; 08 has no such extension and registers through PRP 06's
   `ServiceRegistration`, so make `StatusOptionsValidator` and `LoadLevelOptionsValidator` public
   `IValidateOptions<T>` classes like `MeetOptionsValidator` (*Contract gaps* 4). Rules (P-18): `LocalMonitorSeconds` 2–300; `PeerPullSeconds` 2–300;
   `StaleAfterSeconds ≥ 2 × PeerPullSeconds`; `StaleAfterSeconds ≥ 2 × LocalMonitorSeconds` (so the local site does
   not go stale between two checks — *Contract gaps* 6); `BbbCheckTimeoutSeconds` 1 to `LocalMonitorSeconds − 1`;
   `CpuSampleMilliseconds` 100–5000 and `< LocalMonitorSeconds × 1000 − BbbCheckTimeoutSeconds × 1000`;
   all thresholds ≥ 1; CPU and memory caps 1–100; `BusyFromPercent` 1–99.
2. **CREATE** `src/Meet.Core/Status/` records and interfaces: `SiteStatusSnapshot`, `HostMetrics`,
   `IHostMetricsReader`, `ILocalSiteMonitor`, `IBbbMeetingsObserver`, `SiteState`, `SiteView`,
   `IAcceptingMeetingsState`, `ISiteStatusBoard`. `AcceptingMeetingsSetting` already exists (PRP 03); use it.
3. **CREATE** `src/Meet.Core/Status/LoadLevels.cs` and `Staleness.cs` (pure; pseudocode below).
4. **CREATE** `src/Meet.Core/Routing/HostChoice.cs`, `RouteBlock.cs`, `RoutePlan.cs`, `SiteRouter.cs`,
   `LiveMeetingCap.cs` (pure).
5. **CREATE** `src/Meet.Core/Status/AcceptingMeetingsState.cs` (pseudocode below). It uses PRP 02's
   `UiText.AuditStoppedNewMeetings(SiteId)` (W-A20), `UiText.AuditResumedNewMeetings(SiteId)` (W-A21) and
   `UiText.AuditViaSite(details, via)` (P-20.1); do not add parallel texts.
6. **CREATE** `src/Meet.Core/Status/LocalSiteMonitor.cs` (pseudocode below) with internal `StatusLog.cs`
   (`[LoggerMessage]`, event ids 8000–8099).
7. **CREATE** `src/Meet.Core/Status/SiteStatusBoard.cs` — local view now; peers as Unavailable with no status; the
   `internal static SiteView ViewOf(...)` helper PRP 09 reuses (pseudocode below).
8. **CREATE** `src/Meet.Web/Infrastructure/ProcFsHostMetricsReader.cs` with internal pure parsers
   `ProcStatParser.TryParseCpuLine(string line, out CpuTimes times)` and
   `MemInfoParser.TryParse(string text, out long totalKb, out long availableKb)` in the same folder (internal,
   `InternalsVisibleTo Meet.Web.Tests`).
9. **CREATE** `src/Meet.Web/Background/LocalMonitorService.cs` (G9; `PeriodicTimer` over `TimeProvider`; one check
   immediately at start, then every `LocalMonitorSeconds`; catch and log per cycle, contracts §5).
10. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` (06) — Integration points.
11. **CREATE** tests (§6): `tests/Meet.Core.Tests/Status/*`, `tests/Meet.Core.Tests/Routing/*`,
    `tests/Meet.Web.Tests/Infrastructure/ProcFsHostMetricsReaderTests.cs` with fixtures under
    `tests/Meet.Web.Tests/Fixtures/proc/` (`stat-a`, `stat-b`, `stat-old-kernel`, `meminfo`, `meminfo-no-available`),
    `tests/Meet.Data.Tests/Status/AcceptingMeetingsStateTests.cs` (integration, real `TempDatabase` and
    `SiteSettingsStore`).
12. **UPDATE** `docs/test-plan.md` — lab case `TP-STATUS-01`: on lab VM Y under a known CPU load (`stress-ng` is
    not on the VM; use the pilot meeting load), Admin › Overview CPU/memory match `top`/`free` within 5 points
    (checked by PRP 16's Level 3; this PRP adds the case).
13. **RUN** §6; tick §1; set `status: done`.

### Pseudocode for the non-obvious parts
```csharp
// LoadLevels.StateOf — P-14.3, first match wins; G1 integer maths
public static SiteState StateOf(SiteStatusSnapshot? s, bool fresh, LoadLevelOptions o)
{
    if (s is null || !fresh || !s.BbbHealthy) return SiteState.Unavailable;
    if (!s.AcceptingMeetings) return SiteState.NotAccepting;
    if (IsOverThreshold(s, o)) return SiteState.Full;
    if ((long)s.Participants * 100 >= (long)o.BusyFromPercent * o.FullAtParticipants
        || (long)s.VideoStreams * 100 >= (long)o.BusyFromPercent * o.FullAtVideoStreams) return SiteState.Busy;
    return SiteState.Light;
}
public static bool IsOverThreshold(SiteStatusSnapshot s, LoadLevelOptions o) =>
    s.Participants >= o.FullAtParticipants || s.VideoStreams >= o.FullAtVideoStreams          // L ≥ 1
    || s.CpuPercent >= o.FullAtCpuPercent || s.MemoryPercent >= o.FullAtMemoryPercent;        // safety cap
public static double LoadRatio(SiteStatusSnapshot s, LoadLevelOptions o) =>
    Math.Max((double)s.Participants / o.FullAtParticipants, (double)s.VideoStreams / o.FullAtVideoStreams);

// Staleness.IsFresh — P-13.2 (both conditions), G10
public static bool IsFresh(DateTime receivedUtc, DateTime checkedAtUtc, DateTime nowUtc, TimeSpan staleAfter) =>
    nowUtc - receivedUtc <= staleAfter && receivedUtc - checkedAtUtc <= staleAfter;
```

```csharp
// SiteRouter.Plan — P-16, P Q-1 (skip full sites)
public static RoutePlan Plan(HostChoice choice, SiteId home, IReadOnlyList<SiteView> sites)
{
    // ArgumentException: sites empty, home not in sites, picked site not in sites, duplicate site ids
    var eligible = sites.Where(v => IsEligible(v.State));
    if (!choice.IsAutomatic)                                                    // P-16.2
    {
        var picked = sites.Single(v => v.Site.Id == choice.Site);
        if (IsEligible(picked.State)) return new([picked.Site.Id], AskBeforeSwitch: true, Block: null);
        var other = OrderByLoad(eligible.Where(v => v.Site.Id != picked.Site.Id), home).FirstOrDefault();
        return other is null
            ? new([], true, new RouteBlock.NoSite(Reasons(sites)))
            : new([], true, new RouteBlock.AskSwitch(other.Site.Id, picked.State));
    }
    var homeView = sites.Single(v => v.Site.Id == home);                         // P-16.3
    var rest = OrderByLoad(eligible.Where(v => v.Site.Id != home), home);
    var ordered = (IsEligible(homeView.State) ? rest.Prepend(homeView) : rest).Select(v => v.Site.Id).ToList();
    return ordered.Count == 0
        ? new([], false, new RouteBlock.NoSite(Reasons(sites)))
        : new(ordered, AskBeforeSwitch: false, Block: null);
}
// OrderByLoad: OrderBy(LoadRatio).ThenBy(v => v.Site.Id == home ? 0 : 1).ThenBy(v => v.Site.Id.Value, Ordinal) (G12)
// Reasons: every site (home first) with its state — the start dialog names each one (W-T77, P-16.5)
```

```csharp
// LocalSiteMonitor.CheckAsync — P-12.1 order: getMeetings → counts → observers → metrics → snapshot
public async Task CheckAsync(CancellationToken stoppingToken)
{
    await _gate.WaitAsync(stoppingToken);                                       // one check at a time
    try
    {
        BbbResult<IReadOnlyList<BbbMeetingSummary>> result;
        using (var limit = CancellationTokenSource.CreateLinkedTokenSource(stoppingToken))
        {
            limit.CancelAfter(TimeSpan.FromSeconds(_status.BbbCheckTimeoutSeconds));   // uses TimeProvider via ctor CTS (see note)
            try { result = await _bbb.GetMeetingsAsync(limit.Token); }
            catch (OperationCanceledException) when (!stoppingToken.IsCancellationRequested)   // G5
            { result = new BbbResult<IReadOnlyList<BbbMeetingSummary>>.Unavailable("timeout"); }
        }
        var healthy = result is BbbResult<IReadOnlyList<BbbMeetingSummary>>.Success;
        if (result is BbbResult<IReadOnlyList<BbbMeetingSummary>>.Success ok)
        {
            var live = ok.Value.Where(m => !m.HasEnded).ToList();               // G6
            _counts = (live.Count, live.Sum(m => m.ParticipantCount), live.Sum(m => m.VideoCount));
            _running = live.Where(m => m.Id is not null)
                           .ToDictionary(m => m.Id!.Value, m => m).AsReadOnly();
            foreach (var observer in _observers)                               // G8: after success only
            {
                try { await observer.OnMeetingsAsync(ok.Value, stoppingToken); }
                catch (Exception ex) when (ex is not OperationCanceledException || !stoppingToken.IsCancellationRequested)
                { StatusLog.ObserverFailed(_logger, observer.GetType().Name, ex); }
            }
        }
        LogTransition(healthy, result);                                         // once per change (P-12.2)
        var metrics = await _metrics.ReadAsync(stoppingToken);                  // ~1 s
        _current = new SiteStatusSnapshot(_home, healthy, _accepting.Current.Accepting,
            _counts.Meetings, _counts.Participants, _counts.Videos,
            metrics.CpuPercent, metrics.MemoryPercent, _time.GetUtcNow().UtcDateTime);   // G7: counts kept on failure
    }
    finally { _gate.Release(); }
}
// Note: CancelAfter uses the system clock. To make the 5 s limit testable with FakeTimeProvider, create the CTS with
// new CancellationTokenSource(TimeSpan.FromSeconds(n), _time) and link it with CreateLinkedTokenSource(stopping, cts.Token).
// Counts on failure: keep the last successful counts (a down BBB is Unavailable anyway; the counts are only shown).
// _current / _running are replaced atomically (Volatile.Write of an immutable object); readers never lock.
// Initial Current (before the first check): BbbHealthy=false, zeros, CheckedAtUtc = DateTime.MinValue (Kind Utc)
//   → Unavailable until the first check (P-12.3).
// LogTransition: first result logs once (Information "BBB healthy" / Warning "BBB not responding: {reason}");
//   afterwards only when healthy flips. Reason = Unavailable.Reason or ApiError.MessageKey — never the message text.
```

```csharp
// ProcFsHostMetricsReader.ReadAsync — P-12.1 step 3, G2 – G4
var first = ReadCpu();                                     // File.ReadLinesAsync(Path.Combine(_root, "stat")).First()
await Task.Delay(TimeSpan.FromMilliseconds(_status.CpuSampleMilliseconds), _time, ct);
var second = ReadCpu();
var dTotal = second.Total - first.Total; var dIdle = second.Idle - first.Idle;
var cpu = dTotal <= 0 ? _lastCpu : (int)Math.Round(100.0 * (dTotal - dIdle) / dTotal);
var mem = MemInfoParser.TryParse(text, out var total, out var avail) && total > 0
    ? (int)Math.Round(100.0 * (1.0 - (double)avail / total)) : _lastMemory;     // missing MemAvailable → last value + one warning
return new HostMetrics(Math.Clamp(cpu, 0, 100), Math.Clamp(mem, 0, 100));
```

```csharp
// AcceptingMeetingsState — P-11.1, P-15, W-115, G9, G11
public async Task LoadAsync(CancellationToken ct) => _current = await _store.GetAcceptingAsync(ct);
public async Task<bool> SetAsync(bool accepting, ActorRef actor, CancellationToken ct)
{
    await _lock.WaitAsync(ct);
    try
    {
        if (_current.Accepting == accepting) return false;                     // no-op, no audit (P-11.1)
        var now = _time.GetUtcNow().UtcDateTime;
        var setting = new AcceptingMeetingsSetting(accepting, actor.User, now);
        var site = _sites.Home;
        var audit = new AuditEntry(now, site.Id, actor,
            accepting ? AuditEventType.ResumedNewMeetings : AuditEventType.StoppedNewMeetings,
            MeetingId: null, MeetingName: null,
            Details: WithVia(accepting ? UiText.AuditResumedNewMeetings(site.Id)
                                       : UiText.AuditStoppedNewMeetings(site.Id), actor));   // W-A20 / W-A21
        await _store.SetAcceptingAsync(setting, audit, ct);                    // ONE transaction (03)
        _current = setting;                                                    // only after commit
        return true;
    }
    finally { _lock.Release(); }
}
// Current before LoadAsync: throw InvalidOperationException("not loaded") — a bug, caught by tests, never a silent default.
// WithVia(details, actor) = actor.ViaSite is { } via ? UiText.AuditViaSite(details, via) : details   (P-20.1, PRP 02)
```

```csharp
// SiteStatusBoard — local now; the seam PRP 09 fills
public SiteView Local => ViewOf(_sites.Home, _monitor.Current, _monitor.Current.CheckedAtUtc,
    _monitor.Current.CheckedAtUtc, _accepting.Current, Now);
public IReadOnlyList<SiteView> All => _sites.All.Select(s => s.IsHome ? Local : PeerView(s)).ToList();
private SiteView PeerView(SiteInfo site) =>                                    // PRP 09 replaces the body with the cache
    new(site, SiteState.Unavailable, Status: null, ReceivedUtc: null, LastSeenUtc: null, LoadRatio: 0, Accepting: null);
internal static SiteView ViewOf(SiteInfo site, SiteStatusSnapshot? status, DateTime? receivedUtc,
    DateTime? lastSeenUtc, AcceptingMeetingsSetting? accepting, DateTime nowUtc, StatusOptions s, LoadLevelOptions o)
{
    var fresh = status is not null && receivedUtc is not null
        && Staleness.IsFresh(receivedUtc.Value, status.CheckedAtUtc, nowUtc, TimeSpan.FromSeconds(s.StaleAfterSeconds));
    return new SiteView(site, LoadLevels.StateOf(status, fresh, o), status, receivedUtc, lastSeenUtc,
        status is null ? 0 : LoadLevels.LoadRatio(status, o), accepting);
}
// For the local site, AcceptingMeetings in the snapshot can be up to one cycle old; the view's State uses the
// snapshot, but SiteView.Accepting carries IAcceptingMeetingsState.Current. To make Stop take effect at once
// locally, ViewOf for the LOCAL site substitutes status with `status with { AcceptingMeetings = accepting.Accepting }`.
```

### Integration points
| Concern | Change |
| --- | --- |
| DI (`ServiceRegistration`, 06) | `services.AddOptions<StatusOptions>().Bind(cfg.GetSection("Meet:Status")).ValidateOnStart()` (+ validator); same for `LoadLevelOptions` / `Meet:LoadLevels`; `AddSingleton<IHostMetricsReader>(sp => new ProcFsHostMetricsReader("/proc", …))`; `AddSingleton<ILocalSiteMonitor, LocalSiteMonitor>()`; `AddSingleton<IAcceptingMeetingsState, AcceptingMeetingsState>()`; `AddSingleton<ISiteStatusBoard, SiteStatusBoard>()`; `AddHostedService<LocalMonitorService>()`. Observers: `LocalSiteMonitor` takes `IEnumerable<IBbbMeetingsObserver>`; PRP 10 registers `AddSingleton<IBbbMeetingsObserver, RoomReconciler>()` |
| Options | `Meet:Status:*`, `Meet:LoadLevels:*` (contracts §7); defaults in code; per-site values from `appsettings.Site.json` (21) |
| Pages (14, 16) | Read `ISiteStatusBoard` only; never `ILocalSiteMonitor.CheckAsync` from a request (P-13.5) |
| Peer (09) | 09 serves `GET /internal/site-status` from `ILocalSiteMonitor.Current`; replaces `PeerView` with `ViewOf(site, feed.Status, feed.StatusReceivedUtc, feed.LastSeenUtc, …)` from `IPeerStatusCache`; `ILiveMeetingsProvider.GetLocalAsync` reads `RunningMeetings` |
| Meetings (10) | `HostedMeetingService.CreateAsync` checks `IAcceptingMeetingsState.Current`, `ILocalSiteMonitor.Current.BbbHealthy` and `LoadLevels.IsOverThreshold(Current, …)` in P-8.2 order |
| Starter (12) | `SiteRouter.Plan(choice, home, board.All)`, `LiveMeetingCap.CountFor(user, GetAllAsync().Meetings)` |
| Admin (16) | `IAcceptingMeetingsState.SetAsync` after its admin check |

## 6. Validation loop

Conforms to PRP 01. Pure tests need no host; `FakeTimeProvider` everywhere time matters.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests

Default options for the tables: Full 120 people / 40 videos / CPU 85 / memory 85, Busy from 60 %. "OK" snapshot =
healthy, accepting, 0 people, 0 videos, CPU 10, memory 10.

| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `StateOf_NullStatus_Unavailable` | Core.Tests | — | P-14.3 |
| `StateOf_NotFresh_Unavailable` | Core.Tests | even when every number is Light | P-14.3 |
| `StateOf_BbbUnhealthy_Unavailable` | Core.Tests | beats NotAccepting and Full | P-14.3 first match |
| `StateOf_NotAccepting_NotAcceptingEvenWhenFull` | Core.Tests | accepting=false + 200 people → NotAccepting | P-14.3 |
| `StateOf_Boundary_ReturnsExpectedState` (`[Theory]`) | Core.Tests | participants 71 → Light, **72 → Busy**, 119 → Busy, **120 → Full**; videos 23 → Light, **24 → Busy**, 39 → Busy, **40 → Full**; CPU 84 → Light, **85 → Full**; memory 84 → Light, **85 → Full** | P-14.2, P-21, G1 |
| `StateOf_BusyFrom1And99_Boundaries` | Core.Tests | BusyFrom 1: 2 people (2×100 ≥ 1×120) → Busy, 1 → Light; BusyFrom 99: 119 → Busy, 118 → Light | G1 |
| `StateOf_NonRoundThreshold_NoFloatingPointDrift` | Core.Tests | FullAtParticipants 7, BusyFrom 60: 5 people (500 ≥ 420) Busy, 4 (400 < 420) Light | G1 |
| `LoadRatio_MaxOfPeopleAndVideo` | Core.Tests | 60 people, 30 videos → 0.75 | P-14.2 |
| `IsFresh_44sOld_True` / `IsFresh_46sOld_False` / `IsFresh_Exactly45s_True` | Core.Tests | — | P-13.2, P-21 |
| `IsFresh_StuckCheckedAt_False` | Core.Tests | received now, checkedAt 46 s before received → stale | P-13.2 |
| `IsFresh_Recovery_TrueAfterNewPull` | Core.Tests | stale, then a new received/checkedAt pair → fresh | P-21 |
| `Plan_Matrix_ReturnsExpectedPlan` (`[Theory]` over home state × other state × {Automatic, picked home, picked other}, 5 × 5 × 3 = 75 rows generated from a table in the test) | Core.Tests | candidates, `AskBeforeSwitch`, block kind and `PickedState` per P-16.2/P-16.3 | P-16, P-21 |
| `Plan_AutomaticHomeEligible_HomeFirstEvenIfBusierThanPeer` | Core.Tests | home Busy (L .9), peer Light (L .1) → [home, peer] | P-16.3.1, G12 |
| `Plan_AutomaticHomeFull_PeersByLowestLoad` | Core.Tests | three sites (config-only third site): order by L | P-16.3.2, P-1.1 |
| `Plan_AutomaticEqualLoad_HomeFirst` | Core.Tests | home and peer both Busy with identical L → [home, peer]; and with three sites where home is Full and two peers tie → ordered by site id | P-16.3 tie, G12 |
| `Plan_PickedIneligibleOtherEligible_AskSwitchWithPickedState` | Core.Tests | picked Full → `AskSwitch(other, Full)`; NotAccepting and Unavailable likewise | P-16.2, W-84 |
| `Plan_PickedIneligibleNoneEligible_NoSiteWithEveryReason` | Core.Tests | reasons list every site with its state, home first | P-16.5, W-T77 |
| `Plan_AutomaticNoneEligible_NoSite` | Core.Tests | — | P-16.3.4 |
| `Plan_UnknownPickedSite_Throws` | Core.Tests | — | — |
| `CountFor_CountsCreatorNotOwners` | Core.Tests | user is owner of 3 others' meetings, creator of 1 → 1 | W-40 |
| `CountFor_LocalAndPeerDuplicates_CountedOnce` | Core.Tests | same `MeetingId` twice → 1 | W-40 |
| `IsReached_AtMax_True` | Core.Tests | 2 of 2 → true; 1 of 2 → false | W-40 |
| `StatusOptions_StaleLessThanTwicePull_Fails` / `LoadLevelOptions_BusyFrom100_Fails` / `_ZeroThreshold_Fails` | Core.Tests | messages name the key | P-18 |
| `CheckAsync_Healthy_SetsCountsRunningAndCheckedAt` (`FakeBbbServer` with two Meet meetings, one ended, one foreign non-GUID) | Core.Tests | `BbbHealthy`, `Meetings` = 2 (non-ended incl. foreign), people/video sums, `RunningMeetings` = 1 (GUID, not ended), `CheckedAtUtc` = fake now | P-12.1, G6 |
| `CheckAsync_CreatedNotJoined_IsRunningMeeting` | Core.Tests | `running=false`, not ended → in `RunningMeetings` | G6, B-21 |
| `CheckAsync_FailedReply_UnhealthyKeepsLastRunningMeetings` | Core.Tests | `FailNext(getMeetings, "checksumError")` after a good check → `BbbHealthy` false, `RunningMeetings` unchanged, `CheckedAtUtc` advanced | B-32, G7 |
| `CheckAsync_Timeout_Unhealthy` | Core.Tests | `DelayNext(getMeetings, 6 s)` with `FakeTimeProvider` advanced 5 s → unhealthy, no exception | P-12.1, G5 |
| `CheckAsync_StoppingTokenCancelled_Throws` | Core.Tests | — | G5 |
| `CheckAsync_Failure_ObserversNotCalled` | Core.Tests | recording observer has 0 calls after a FAILED check, 1 after the next success | IBbbMeetingsObserver contract |
| `CheckAsync_ObserverThrows_OthersStillCalledAndSnapshotSet` | Core.Tests | — | G8 |
| `CheckAsync_HealthFlipsTwice_LogsEachTransitionOnce` | Core.Tests | 5 failing checks → 1 warning; recovery → 1 information | P-12.2 |
| `Board_Local_UsesAcceptingImmediately` | Core.Tests | after `SetAsync(false)` the local view is NotAccepting before the next check | W-113 |
| `Board_All_HomeFirstPeersUnavailableUntilPrp09` | Core.Tests | — | seam |
| `Board_LocalSnapshotOlderThanStaleAfter_Unavailable` | Core.Tests | no check for 46 s → Unavailable | P-12.3 |
| `TryParseCpuLine_FullLine_ExcludesGuestColumns` | Web.Tests | fixture `stat-a`; total excludes guest/guest_nice | G2 |
| `TryParseCpuLine_OldKernelFewerColumns_Parses` | Web.Tests | — | G2 |
| `ReadAsync_TwoSamples_CpuIsBusyDeltaOverTotalDelta` (`stat-a` then `stat-b`, known 37 %) | Web.Tests | 37 | P-12.1 |
| `ReadAsync_SameSampleTwice_KeepsPreviousCpu` | Web.Tests | Δtotal 0 | G2 |
| `ReadAsync_MemInfo_UsesMemAvailable` (`meminfo`: Total 16 000 000 kB, Available 6 400 000 kB → 60) | Web.Tests | 60 | P-12.1, G3 |
| `ReadAsync_ProcMissing_ReturnsZeroAndWarnsOnce` (root = empty `TempFolder`) | Web.Tests | 3 reads → 1 warning | G4 |
| `HostMetricsSource_UsesNoProcessApis` (`SourceScanner` over `src/Meet.Web/Infrastructure/ProcFsHostMetricsReader.cs` and `src/Meet.Core/Status/**`) | Web.Tests | no `System.Diagnostics.Process`, `GC.GetGCMemoryInfo`, `cgroup` | P-12.1, G3 |
| `SetAsync_Change_PersistsAndAuditsOnce` `[Trait("Category","Integration")]` | Data.Tests | `SiteSettings` row, one `StoppedNewMeetings` audit row with the W-A20 detail and the actor | W-115, W-A20 |
| `SetAsync_SameValue_NoOpNoAudit` (Integration) | Data.Tests | returns false; audit count unchanged | P-11.1 |
| `SetAsync_ConcurrentStops_OneAudit` (Integration) | Data.Tests | 10 parallel `SetAsync(false)` → 1 audit row | G11 |
| `LoadAsync_AfterRestart_ReturnsPersistedSetting` (Integration; new state instance on the same file) | Data.Tests | accepting=false with ChangedBy/ChangedUtc | W-115 |
| `SetAsync_ViaPeer_DetailsNameViaSite` (Integration) | Data.Tests | `ActorRef.ViaSite = x` → details contain the via text | P-20.1 |
| `LocalMonitorService_Start_LoadsAcceptingBeforeFirstCheck` (`[Trait("Category","Integration")]`, host with fakes) | Web.Tests | `Current` readable right after `StartAsync` | G9 |

```bash
dotnet test tests/Meet.Core.Tests -c Release
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation: `dotnet run --project src/Meet.Web` (fake BBB, PRP 06's development settings):
- [ ] Debug log shows one getMeetings per 10 s and no warning spam; stopping the fake (development switch, if PRP 06
      provides one) logs exactly one "BBB not responding" and one recovery line.
- [ ] One warning "host metrics unavailable: /proc/stat not found" on Windows, then silence (G4).

Lab (after PRP 21 deploys the container to VM Y; record under *Deviations* until then):
```bash
ssh lab-y 'docker logs meet 2>&1 | grep -E "BBB (healthy|not responding)"'   # one line per transition
ssh lab-y 'top -bn1 | head -5; free -m'                                       # compare with Admin › Overview (PRP 16)
```
- [ ] CPU and memory on Admin › Overview match the VM (not the container) within 5 points (G3, `TP-STATUS-01`).
- [ ] `docker stop` of BBB's nginx: within one cycle the local site is Unavailable; start it: back within one cycle.

## 7. Anti-patterns

- Don't decide a level with a `double` comparison (G1).
- Don't call BBB, the peer or `/proc` from a page request; pages read `ISiteStatusBoard` (P-13.5).
- Don't use `Process`, cgroup files or GC info for CPU/memory (P-12.1, G3).
- Don't delete or hide anything on a failed `getMeetings`; don't call observers on failure (B-32, G7, G8).
- Don't log a failing check every cycle (P-12.2).
- Don't create `IPeerStatusCache`, `PeerFeed` or any peer type here (C-1; PRP 09 owns them).
- Don't make the router talk to HTTP or the database; it is a pure function (P-16.6).
- Don't count owners for the cap (W-40); don't exempt admins (W-43).
- Don't audit a no-op Stop/Resume or write the audit outside the setting's transaction (P-11.1, 03).
- Don't default `Current` silently to "accepting" before it is loaded (G9).
- Don't hard-code two sites (P-1.1).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Threshold values (P Q-5, W Q-13) | no | 120 people / 40 videos / CPU 85 / memory 85 / Busy from 60 % (canvas `AdminSetup`) | you (sizing), test (load test) |
| 2 | Smooth CPU before the cap applies (P Q-7)? | no | No smoothing: latest sample | you |
| 3 | Different thresholds per site (P Q-15)? | no | Same values for every site in v1, read from this site's config | you |
| 4 | On Automatic, may a full site take a meeting when none is under the threshold (P Q-1)? | no | No: Full is ineligible; *NoSite* | you |
| 5 | What `meetings` in `site-status` counts (P-6 says "running BBB meetings") | no | Every meeting in the reply that has not ended, including created-not-joined and non-Meet meetings (they hold capacity, B-33) | — |
| 6 | Interval between the two `/proc/stat` reads | no | 1000 ms (`Meet:Status:CpuSampleMilliseconds`) | — |
| 7 | Cap when the peer feed is stale (P Q-11) | no | Count what `ILiveMeetingsProvider.GetAllAsync` returns (local + fresh peers only); applied by PRP 12 | you |
| 8 | Counts shown while BBB is down | no | Last successful counts are kept but the site is Unavailable, so only Admin shows them | — |

## Contract gaps raised by this PRP

1. **Missing rows in contracts §3.3:** `RouteBlock` (`.Routing`, abstract rec with nested `NoSite`, `AskSwitch`,
   `SiteReason`; owner 08) — `RoutePlan` names it but the table does not list it; and `AcceptingMeetingsState`
   (`.Status`, cls, owner 08, implementation of `IAcceptingMeetingsState` over `ISiteSettingsStore`).
2. **`IAcceptingMeetingsState.LoadAsync(CancellationToken)`** added (G9): `Current` is synchronous and the store is
   async, so something must load it before the first request. Add the member to the §3.3 row.
3. **Board seam.** The brief asks for a seam "so 09 only registers it"; contracts §3.3 says `SiteStatusBoard` is
   *extended by* 09 and `IPeerStatusCache` is 09's type, which 08 cannot reference (C-1). Resolution here: 08 ships
   `SiteStatusBoard.ViewOf(...)` (internal static) and a `PeerView` method returning Unavailable; 09 adds an
   `IPeerStatusCache` constructor parameter and replaces `PeerView`'s body. Contracts §3.3's row should say this.
4. **Public options validators** `StatusOptionsValidator`, `LoadLevelOptionsValidator` (`Meet.Core.Options`, cls, 08):
   PRP 02's rule keeps validators internal beside an `AddMeet…` extension, but 08's options are registered in PRP 06's
   `ServiceRegistration`, which must name them. Add the rows (as 02 did for `MeetOptionsValidator`).
5. **`LoadLevels.IsOverThreshold`** is a public member not in the §3.3 purpose column; PRP 10 needs it for P-8.2's
   `site-full` check on the local snapshot.
6. **New key `Meet:Status:CpuSampleMilliseconds`** (default 1000) and the extra rule `StaleAfterSeconds ≥ 2 ×
   LocalMonitorSeconds` are not in contracts §7 / §3.11. Add them.
7. **P-18's sample keys** (`Site.BbbBaseUrl`, `PeerTls.*Path`) differ from contracts §7 (`Meet:Bbb:*`,
   `Meet:PeerTls:*File`); contracts wins — P-18 needs the "Superseded" note (PRP 00's job).

## Deviations

(empty — filled while building)
