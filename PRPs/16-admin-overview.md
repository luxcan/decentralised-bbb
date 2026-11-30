---
id: 16-admin-overview
title: Admin — Overview: sites, stop/resume, live meetings, end
status: ready
depends_on: [07-sign-in-change-password, 12-cross-site-start-join-end]
group: 3
milestone: v1
confidence: 7/10
---

# PRP 16 — Admin — Overview: sites, stop/resume, live meetings, end

> `depends_on`: **07** gives sign-in, `MeetClaims.FromPrincipal`, `SignedInUser.IsAdmin`, `MeetPolicies` and the shell
> nav item **Admin** for admins only. **12** gives `IMeetingGateway` (`EndAsync`), `ManageOutcome<T>`, the peer-call
> and W-A30 patterns, and `PeerPairFixture` usage. Through them: 09 (`IPeerClient`, `IPeerStatusCache`,
> `ILiveMeetingsProvider`, `/internal` group, `PeerCallerFilter`, `SiteStatusDto`), 08 (`ISiteStatusBoard`, `SiteView`,
> `SiteState`, `IAcceptingMeetingsState`, `AcceptingMeetingsSetting`, `ILocalSiteMonitor`), 06 (shell, tokens,
> `site.js` poller and dialogs), 10 (host-side end with "by admin").

## 1. Goal

An admin opens `/admin` and sees *Canvas › Admin*: the admin tab strip, one card per site with its health, metrics and
age, **Stop new meetings** (with a confirmation) and **Resume new meetings** (at once) for either site, and every live
meeting at both reachable sites with **End meeting** (with a confirmation). The cards and table refresh by themselves.
When the other site is stale the page shows *Canvas › AdminSiteDown*. A change to the other site goes over the peer API,
is checked against AD at that site, persisted and audited there. Non-admins get 404.

**Definition of done**
- [ ] `Pages/Admin/Index.cshtml(.cs)` with handlers `Sites`, `Stop`, `Resume`, `End`; partials `_AdminTabs`,
      `_SiteCard`, `_LiveMeetingsTable`, `_StopNewMeetingsDialog`, `_EndMeetingDialog`; `wwwroot/js/admin.js`.
- [ ] `AcceptingMeetingsDto`, `AdminEndpoints` (`PUT /internal/site-status/accepting-meetings`),
      `IPeerClient.SetAcceptingMeetingsAsync`, `IMeetingGateway.SetAcceptingMeetingsAsync` exist.
- [ ] Every canvas state in § 6 renders from real data (accepting, confirm stop, not taking, both stopped, stale peer,
      BBB not responding, End dialog), passes `HtmlAssert`, and non-admins get 404 on every handler.
- [ ] Stop/Resume locally and remotely is audited once, at the site whose setting changed; setting the same value is a
      no-op without audit; a peer failure shows W-T97 and writes W-A30.
- [ ] Admin End works for local and remote meetings and is audited `Meeting ended by admin` at the host.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations*.

## 2. Why

- Operators need one place to see both sites and to drain a site before maintenance (*Doc › Web App › Admin page*,
  Overview and "Stop new meetings"; R-2 upgrade runbook uses it).
- Unblocks **17** (Audit and Setup tabs sit under this tab strip and extend `AdminEndpoints`), **23** (runbooks say
  "Stop new meetings at site X").
- Rules: W-110–W-117, W-A11 (by admin), W-A20, W-A21, W-A30, W-T90–W-T98; P-11.1, P-13.2, P-13.3, P-14.3, P-15,
  P-19.1, P-20; U-3.4, U-7.3, U-7.6, U-9.3, U-9.3.1, U-10, U-13, U-14.4, U-15; U Q-15, Q-16; *Canvas › Admin*
  (`siteX`: Accepting / Confirm stop / Not taking new meetings; End alertdialog; both-stopped warning),
  *Canvas › AdminSiteDown*.

## 3. Scope

**In scope**
- Web: the Overview page, its partials and `admin.js`; `_AdminTabs` (shared with 17); CSS for site cards, pills,
  admin tabs and the admin table.
- Peer: `AcceptingMeetingsDto`; `AdminEndpoints` (created here) with the PUT route; `PeerClient.SetAcceptingMeetingsAsync`;
  additive `SiteStatusDto` members for who/when stopped (Contract gap 2).
- Core: `IMeetingGateway.SetAcceptingMeetingsAsync` (extend 12); `DisplayFormat` additions (extend 02); `UiText`
  additions only if missing.
- Tests and a `docs/test-plan.md` case.

**Explicitly out of scope** (and the PRP that owns it instead)
- The Audit log and Setup tabs and their peer routes — **PRP 17** (they reuse `_AdminTabs` and extend
  `AdminEndpoints`).
- Persisting `acceptingMeetings`, auditing W-A20/W-A21, the no-op rule — **PRP 08** (`IAcceptingMeetingsState`); the
  router and New meeting honouring it — **08**, **14**.
- Peer status pull, staleness, the feed — **PRP 09**; local monitor and metrics — **PRP 08**.
- The host-side end routine and the owner-or-admin decision — **PRP 10**; `POST …/end` — **PRP 12**.
- Admin joining meetings (not offered, W-15, W-117, U Q-25).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Admin AD group named and populated (W Q-2) | you; lab AD: infra | `FakeDirectory` groups in tests |
| Peer certificates; VM-to-VM 443 | security; network | `PeerPairFixture`; lab waits |
| NTP on both VMs (ages compare clocks, P-13.2) | network / infra | Ages may be off by clock skew; tests use `FakeTimeProvider` |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` § 12 intro, § 12.1 W-110–W-117, § 13 W-A11, W-A20, W-A21, W-A30, § 15 W-T90–W-T98, § 16 rows "Who records Stopped new meetings", "Admin live meetings…", "Resume confirmation"; § 17 Q-7, Q-14 |
| Peer rules | `PRPs/ai_docs/peer-and-routing.md` P-4.2 (ages from the caller's receive time), P-11.1, P-13.2–P-13.4, P-14.3, P-15.1–P-15.3, P-19.1, P-19.2, P-20.1, P-20.3 |
| UI | `PRPs/ai_docs/ui-conventions.md` U-1 rows Admin – Overview and Admin while a site is down, U-3.3, U-3.4, U-3.6 (site cards 420 px), U-5.1 (attention vs caution), U-6 (danger-outline, danger, `aria-haspopup`), U-7.3 (pills), U-7.6 (site card incl. unavailable variant), U-7.6.1, U-9.1–U-9.3, U-9.3.1, U-10 (tables), U-10.3, U-11.2.2, U-13, U-14.2, U-14.4, U-15; § 16 Q-15, Q-16 |
| Seams and names | `PRPs/ai_docs/contracts.md` § 3.3 (`SiteView`, `IAcceptingMeetingsState` extended by 16), § 3.13 `AdminEndpoints`, § 4.7 (`SetAcceptingMeetingsAsync`), § 4.8, § 8 rows `PUT /internal/site-status/accepting-meetings`, `AcceptingMeetingsDto`, § 9 `/admin` row and the 404 paragraph |
| Design doc | `docs/architecture.html` › Web App › "Admin page" (Overview, Stop new meetings); › "Routing and status sharing" (Local monitor, Peer sharing); › "User flows" › "6. When a site is down"; › "Peer API (sketch)" row `PUT /internal/site-status/accepting-meetings` |
| Canvas | `design/meet-canvas/Admin.dc.html` (markup + `renderVals()`: `xNote`, `stopBody`, `bothOff`), `AdminSiteDown.dc.html` |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §§ 3.3, 3.4, 4.7, 4.8, 8, 9 | Signatures |
| `src/Meet.Core/Status/ISiteStatusBoard.cs`, `SiteView.cs`, `SiteState.cs`, `IAcceptingMeetingsState.cs`, `AcceptingMeetingsSetting.cs`, `ILocalSiteMonitor.cs` (08, 09) | What each card reads; how `SiteView.Accepting` is filled for the local and the peer site |
| `src/Meet.Core/Peers/ILiveMeetingsProvider.cs`, `IPeerStatusCache.cs`, `PeerFeed.cs` (09) | Table rows; peer freshness and `LastSeenUtc` |
| `src/Meet.Core/Meetings/MeetingGateway.cs`, `ManageOutcome.cs` (12) | Where `SetAcceptingMeetingsAsync` goes; W-A30 helper |
| `src/Meet.Peer/PeerClient.cs`, `Contracts/SiteStatusDto.cs`, `PeerRoutes.cs` (09) | Add the PUT; extend the status DTO |
| `src/Meet.Web/PeerApi/StatusEndpoints.cs`, `PeerCallerFilter.cs`, `PeerProblem.cs` (09) | Status DTO producer; acting-user context |
| `src/Meet.Web/Security/MeetPolicies.cs`, `MeetClaims.cs` (07) | Admin check; how 07 turns a role failure into 404 (contracts § 9) |
| `src/Meet.Web/Pages/Shared/_Layout.cshtml`, `_StatusPill.cshtml`, `_Notice.cshtml`, `Icons/*`, `wwwroot/js/site.js` (06) | Shell, pill partial, dialog helpers, poller |
| `src/Meet.Core/Text/UiText.cs`, `DisplayFormat.cs` (02) | W-T90–W-T98 members; time formats |

### Library / API notes (pinned by PRP 00)
| Package / API | Used for |
| --- | --- |
| ASP.NET Core Razor Pages 10.0.x (named handlers, `Partial`, anti-forgery), minimal API `MapPut` in the `/internal` group | Page and peer route |
| Native `<dialog>` + `showModal()` (Chrome/Edge 109, Firefox 115 ESR) | Stop and End alertdialogs (U-9.1) |
| `System.Text.Json` source generation (`PeerJsonContext`) | `AcceptingMeetingsDto`, extended `SiteStatusDto` |
| Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x, AngleSharp 1.x | § 6 |

### Known gotchas
```
# CRITICAL G1: The target site records Stopped/Resumed (W-115, W § 16 first row, P-20.1). For the other site the home
#   Meet ONLY calls PUT /internal/site-status/accepting-meetings; it never writes W-A20/W-A21 itself. The host's
#   IAcceptingMeetingsState.SetAsync(value, ActorRef(adminFromAd, ViaSite: caller)) persists and audits once, and is a
#   no-op (no audit, 200) for the current value (P-11.1).
# CRITICAL G2: The host decides "admin" from AD (P-3.2, W-17): PeerRequestContext.ActingUser.Roles has Admin, else 403
#   not-admin. Never read a role from the body or a header.
# CRITICAL G3: Ages. U-7.6.1 says "from checkedAtUtc"; P-4.2 (higher authority) says the caller's receive time, never
#   the peer's clock alone. Use: local age = now − Local.Status.CheckedAtUtc; peer age = (now − ReceivedUtc) +
#   clamp(ReceivedUtc − Status.CheckedAtUtc, 0, StaleAfter). Both read TimeProvider, so tests are exact.
# CRITICAL G4: W-116: the peer's meetings are fetched FRESH from the peer when the page opens (OnGet calls
#   IPeerClient.GetLiveMeetingsAsync for each fresh peer), then the polled handler reads the cached feed. This is the
#   one allowed page-time peer read (P-13.5 otherwise). The result is NOT written into IPeerStatusCache (written only
#   by the pull service). If the fresh fetch fails, fall back to the fresh cached feed; if the peer is stale, list only
#   local meetings (P-13.3).
# CRITICAL G5: Dialogs live OUTSIDE the polled region (U-13.6), so a refresh never closes an open confirm. They are
#   filled from data-* attributes on the button that opens them; texts are rendered server-side with UiText (W-T91,
#   W-T92, W-T98) into those attributes and copied with textContent (never innerHTML: meeting names are user text).
# G6: No live region on refreshed content (U-11.2.2). U-10.3 asks for a role="status" notice above a combined table
#   when the peer is down, which would sit in the refreshed region: resolved by § 8 Q4 (footnote only, as drawn).
# G7: The other site for W-T91/W-T93/W-T96 texts: compute from ISiteDirectory.All minus the card's site (P-1.1: never
#   hard-code two sites). With one other site (v1) it is that site; with more, the first eligible (§ 8 Q6).
# G8: "Healthy · taking all new meetings" (W-111) = this card's state is Light or Busy AND every other site is
#   Unavailable. A peer that is merely stopped does not trigger it.
# G9: A card whose BBB is down but whose Meet answers (fresh status, bbbHealthy=false): pill
#   "Unavailable · BBB not responding" (W-112), the U Q-16 sentence, no stats, and Stop/Resume STILL offered (the web
#   app can take the change). A stale peer card: the AdminSiteDown variant (W-T95 + three bullets), no button.
# G10: Resume is a plain POST form, no dialog (W-114, U-9.3.1). Stop and End buttons carry aria-haspopup="dialog".
#   Without script the Stop/End buttons do nothing (U Q-19 accepted): render them type="button".
# G11: Page and handlers: 404 for non-admins on GET AND on every POST/handler (W § 12, contracts § 9). Use 07's
#   mechanism; if 07 has none, `if (!me.IsAdmin) return NotFound();` first in each handler.
# G12: Admin End (W-117) goes through IMeetingGateway.EndAsync. The HOST decides whether the actor ended it as owner
#   or admin (PRP 10). An admin who is also an owner is recorded "ended by an owner" (§ 8 Q5).
# G13: The W-T93 note needs who stopped a site and when. SiteStatusDto (09) carries only acceptingMeetings, so the
#   peer card can't say "Stopped by {name} at {HH:mm}" — Contract gap 2 adds two additive members.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ---------- Meet.Peer.Contracts (CREATE / EXTEND) ----------
public sealed record AcceptingMeetingsDto(bool AcceptingMeetings);                             // CREATE (contracts § 8, owner 16)
// EXTEND SiteStatusDto (owner 09) — Contract gap 2, additive (P-4.1):
//   string? AcceptingChangedBy  (display name),  DateTime? AcceptingChangedAtUtc

// ---------- IPeerClient (EXTEND, owner 09) ----------
Task<PeerResult<bool>> SetAcceptingMeetingsAsync(SiteId peer, Guid actor, bool accepting, CancellationToken cancellationToken);  // P-11.1, 10 s

// ---------- IMeetingGateway (EXTEND, owner 12) ----------
Task<ManageOutcome<bool>> SetAcceptingMeetingsAsync(SignedInUser admin, SiteId site, bool accepting, CancellationToken cancellationToken);
//   local site  → IAcceptingMeetingsState.SetAsync(accepting, new ActorRef(admin.User, null)) → Ok(changed)
//   other site  → IPeerClient.SetAcceptingMeetingsAsync → Ok(true) | 403 → NotAllowed | 5xx/transport → Unavailable(site) + W-A30 ("Accepting meetings")

// ---------- Meet.Web.PeerApi (CREATE; contracts § 3.13, owner 16, extended by 17) ----------
public static class AdminEndpoints
{
    public static RouteGroupBuilder MapAdminEndpoints(this RouteGroupBuilder internalGroup);   // PUT /site-status/accepting-meetings
}

// ---------- Meet.Core.Text.DisplayFormat (EXTEND, owner 02) ----------
public static string Duration(TimeSpan span);   // "45 seconds", "1 minute", "2 minutes", "1 hour", "3 hours" (whole units, floor)
public static string SecondsAgo(TimeSpan age);  // "1 second ago", "{n} seconds ago", then "{n} minutes ago" from 120 s

// ---------- Web (page and partials) ----------
// src/Meet.Web/Pages/Admin/Index.cshtml(.cs): public sealed class IndexModel : PageModel
//   OnGetAsync, OnGetSitesAsync (partial _OverviewLive), OnPostStopAsync(string site), OnPostResumeAsync(string site),
//   OnPostEndAsync(string site, Guid meetingId)
// src/Meet.Web/Pages/Admin/_AdminTabs.cshtml       model: internal enum AdminTab { Overview, Audit, Setup }
// src/Meet.Web/Pages/Admin/_OverviewLive.cshtml    the polled region: Sites section + Live meetings section
// src/Meet.Web/Pages/Admin/_SiteCard.cshtml        model: internal sealed record SiteCardView (built by SiteCardViews.Build)
// src/Meet.Web/Pages/Admin/_LiveMeetingsTable.cshtml
// src/Meet.Web/Pages/Admin/_StopNewMeetingsDialog.cshtml, _EndMeetingDialog.cshtml
// src/Meet.Web/Pages/Admin/SiteCardViews.cs        internal static: SiteView + board + time → SiteCardView (pure, unit-tested)
// src/Meet.Web/wwwroot/js/admin.js
```

`SiteCardView` (internal, view model): `SiteId Site`, `string Title` (`Site X`), `bool IsHome`, `CardVariant Variant`
(`Healthy`, `BbbDown`, `Stale`), `string PillText`, `PillKind Pill` (`Ok`, `Caution`, `Attention`), stats (meetings,
people, video, CPU, memory, or null), `string? StoppedNote` (W-T93), `string AgeLine`, `string? StaleLine` (W-T95),
`bool ShowBullets`, `ButtonKind Button` (`None`, `Stop`, `Resume`), `string StopTitle`, `string StopBody`,
`string? StopWarning` (W-T92).

### Task list — in order
1. **CREATE** `src/Meet.Peer/Contracts/AcceptingMeetingsDto.cs`; **MODIFY** `SiteStatusDto.cs` (two additive
   members), `PeerJsonContext.cs`, `PeerRoutes.cs` (`AcceptingMeetings = "/internal/site-status/accepting-meetings"`).
2. **MODIFY** PRP 09's `StatusEndpoints` — fill the two new members from `IAcceptingMeetingsState.Current`
   (`ChangedBy?.DisplayName`, `ChangedUtc`); **MODIFY** PRP 09's status mapping in `PeerClient` so the peer's
   `SiteView.Accepting` carries them (a `UserRef` with the display name only and an empty GUID is acceptable for
   display; record the shape in *Deviations*).
3. **MODIFY** `src/Meet.Core/Peers/IPeerClient.cs`, `src/Meet.Peer/PeerClient.cs` — `SetAcceptingMeetingsAsync` (PUT,
   `OtherTimeoutSeconds`, no retry; 200 → `Success(body.AcceptingMeetings)`).
4. **CREATE** `src/Meet.Web/PeerApi/AdminEndpoints.cs` (pseudocode below); **MODIFY** 09's `/internal` group mapping
   to call `MapAdminEndpoints()`.
5. **MODIFY** `src/Meet.Core/Meetings/IMeetingGateway.cs`, `MeetingGateway.cs` — `SetAcceptingMeetingsAsync`.
6. **MODIFY** `src/Meet.Core/Text/DisplayFormat.cs` — `Duration`, `SecondsAgo` (+ tests); **MODIFY** `UiText.cs` only
   for missing W-T90–W-T98 producers (W-T91 with and without the Automatic sentence; W-T93 both endings; W-T94 both
   variants) and W-112/U Q-16 lines (`Unavailable · BBB not responding`, `BBB on site X isn't responding. Web app X is
   up.` — `// W-112, U Q-16 (proposed)`).
7. **CREATE** `src/Meet.Web/Pages/Admin/SiteCardViews.cs` (pseudocode below) and the partials and page (structure
   below). `_AdminTabs` renders `<nav aria-label="Admin sections">` with `asp-page` links `/Admin/Index`,
   `/Admin/Audit`, `/Admin/Setup` and `aria-current="page"` on the current one (U-3.4); 17 links to pages it creates.
8. **CREATE** `src/Meet.Web/wwwroot/js/admin.js` — poll `?handler=Sites` every 15 s into `#overview-live` (site.js
   poller, `data-focus-key` restore: `stop-{site}`, `resume-{site}`, `end-{meetingId}`); open the Stop/End dialogs
   with `showModal()`, copying `data-*` texts with `textContent` and setting the hidden inputs (`site`, `meetingId`);
   initial focus on the safe button (Cancel / Keep it running, U-9.2); Escape = Cancel; focus returns to the opener or
   to the `<h1>` if it vanished in a refresh (U-9.2.4).
9. **MODIFY** `src/Meet.Web/wwwroot/css/site.css` — admin tabs (U-3.4), site-card grid `minmax(min(420px,100%),1fr)`,
   card, unavailable variant (2 px `--meet-load-busy` border, 19 px 23 px padding), pills per U-7.3 with distinct
   markers, stats `<dl>` 3-column grid, caution note, admin table (U-10, `min-width: 820px`, wrapper `overflow-x:auto`).
10. **CREATE** tests (§ 6); **UPDATE** `docs/test-plan.md` — "Stop new meetings at the other site from Admin; New
    meeting shows it as not taking; Automatic starts at this site; the audit row is at the other site; Resume".

### Pseudocode for the non-obvious parts
```csharp
// AdminEndpoints — inside 09's /internal group (mTLS, PeerCallerFilter)
group.MapPut("/site-status/accepting-meetings", async (AcceptingMeetingsDto body, PeerRequestContext peer,
        IAcceptingMeetingsState state, CancellationToken ct) =>
{
    var user = peer.ActingUser;                                            // resolved in AD by PeerCallerFilter (P-3.2)
    if (user is null || !user.Roles.HasFlag(UserRoles.Admin)) return PeerProblem.Forbidden(PeerErrorCodes.NotAdmin);   // G2
    await state.SetAsync(body.AcceptingMeetings, new ActorRef(user.User, peer.CallingSite), ct);   // persists + audits once; no-op if same (G1)
    return Results.Json(new AcceptingMeetingsDto(state.Current.Accepting), PeerJsonContext.Default.AcceptingMeetingsDto);
});

// SiteCardViews.Build(SiteView view, IReadOnlyList<SiteView> all, SiteId home, DateTime nowUtc, TimeZoneInfo zone, StatusOptions o) → SiteCardView
//   zone = MeetOptions.ResolveDisplayTimeZone() (02), read once in IndexModel's ctor (contracts § 3.10)
var others = all.Where(v => v.Site.Id != view.Site.Id).ToList();
var other = others.FirstOrDefault();                                                             // G7
bool othersUnavailable = others.Count > 0 && others.All(v => v.State == SiteState.Unavailable);
bool othersNotTaking   = others.Count > 0 && others.All(v => v.State is SiteState.Unavailable or SiteState.NotAccepting);
bool stale = view.Site.Id != home && !IsFresh(view);                                             // P-13.2 via SiteView (09)
if (stale)
    return Stale(title, pill: "Unavailable", staleLine: view.LastSeenUtc is { } seen
        ? UiText.PeerNoStatus(view.Site, DisplayFormat.Duration(nowUtc - seen), DisplayFormat.TimeWithSeconds(seen, zone))   // W-T95
        : null, bullets: true, button: None);                                                   // § 8 Q7 when never seen
if (view.Status is { BbbHealthy: false })
    return BbbDown(pill: "Unavailable · BBB not responding", line: UiText.BbbNotResponding(view.Site), age, button: StopOrResume); // G9
var pill = view.State == SiteState.NotAccepting ? ("Healthy · not taking new meetings", Caution)
         : othersUnavailable ? ("Healthy · taking all new meetings", Ok)                         // G8
         : ("Healthy · accepting meetings", Ok);
// Full/Busy/Light are all "Healthy · accepting meetings" here: the Overview shows health and the admin setting, not the load level.
var note = view.State == SiteState.NotAccepting && view.Accepting is { } a
    ? UiText.StoppedCardNote(a.ChangedBy?.DisplayName, DisplayFormat.Time(a.ChangedUtc, zone), view.Status!.Meetings, other, otherAlsoStopped: othersNotTaking)  // W-T93 (02)
    : null;
var age = view.Site.Id == home
    ? $"Checked {DisplayFormat.SecondsAgo(nowUtc - view.Status!.CheckedAtUtc)}"
    : UiText.PeerStatusAge(view.Site, DisplayFormat.SecondsAgo(PeerAge(view, nowUtc, o)));      // G3
var stopBody = UiText.StopConfirmBody(view.Site, other, includeAutomaticSentence: !othersNotTaking);   // W-T91
var warning  = othersNotTaking ? UiText.StopConfirmWarning(other) : null;                            // W-T92, P-15.3

// IndexModel.OnGetAsync
if (!Me.IsAdmin) return NotFound();                                                              // G11
var rows = (await _live.GetLocalAsync(ct)).ToList();
var footnote = FootnoteKind.FetchedOnOpen;
foreach (var peer in _sites.Peers)
{
    if (!_board.Get(peer.Id) is fresh) { footnote = FootnoteKind.PeerUnavailable; continue; }   // stale: local only (P-13.3)
    var fresh = await _peers.GetLiveMeetingsAsync(peer.Id, ct);                                  // G4
    rows.AddRange(fresh.IsSuccess ? fresh.Value : _cache.Get(peer.Id).Meetings);
}
Model = Build(_board, rows.OrderBy(m => m.StartedUtc), footnote);
// OnGetSitesAsync (poll): same, but peer rows from ILiveMeetingsProvider.GetAllAsync() (cached feed), and returns
//   Partial("_OverviewLive", model). Footnote: W-T94 variant 1 while every peer is fresh, variant 2 when one is stale.

// OnPostStopAsync(site) / OnPostResumeAsync(site)
if (!Me.IsAdmin) return NotFound();
var siteId = SiteId.Parse(site);  _sites.Get(siteId)  // unknown site → NotFound()
var r = await _gateway.SetAcceptingMeetingsAsync(Me, siteId, accepting: false /* true for Resume */, ct);
return r switch
{
    ManageOutcome<bool>.Ok => RedirectToPage(),                                                  // PRG
    ManageOutcome<bool>.Unavailable u => await RenderWithNoticeAsync(UiText.PeerChangeFailed(u.Site)),   // W-T97 (W-A30 written by the gateway)
    ManageOutcome<bool>.NotAllowed => NotFound(),                                                // AD says not admin any more
    _ => await RenderWithNoticeAsync(UiText.PeerChangeFailed(siteId)),
};

// OnPostEndAsync(site, meetingId)
if (!Me.IsAdmin) return NotFound();
var r = await _gateway.EndAsync(Me, SiteId.Parse(site), new MeetingId(meetingId), ct);           // 12; host audits "by admin" (G12)
// Ended → RedirectToPage(); Unavailable(s) → render W-T97 for a peer site, W-T44 for this site; NotAllowed → NotFound()
// RenderWithNoticeAsync re-runs OnGet's loading and returns Page() with an attention notice role="alert" above the Sites section.
```

```html
<!-- Index.cshtml (Admin – Overview). One <h1>; dialogs outside #overview-live (G5). Title "Meet – Admin". -->
<h1>Admin</h1>
<partial name="_AdminTabs" model="AdminTab.Overview" />
@if (Model.Notice is not null) { <partial name="_Notice" model="Model.Notice" /> }        <!-- role="alert", caused by the user's POST -->
<div id="overview-live" data-poll="?handler=Sites">  <partial name="_OverviewLive" model="Model.Live" />  </div>
<partial name="_StopNewMeetingsDialog" />   <partial name="_EndMeetingDialog" />

<!-- _OverviewLive.cshtml -->
<section aria-labelledby="sites-h">
  <h2 id="sites-h">Sites</h2>
  <p>@(Model.PeerDownBanner ?? UiText.AdminSitesIntro)</p>              <!-- W-T96 replaces W-T90, as AdminSiteDown draws (§ 8 Q3) -->
  <div class="site-grid"> @foreach card: <partial name="_SiteCard" model="card" /> </div>
</section>
<section aria-labelledby="live-h">
  <h2 id="live-h">Live meetings (@Model.Rows.Count)</h2>
  <partial name="_LiveMeetingsTable" model="Model.Rows" />
  <p class="note">@Model.Footnote</p>                                      <!-- W-T94 variant 1 or 2 -->
</section>

<!-- _SiteCard.cshtml (U-7.6) -->
<article class="site-card @(stale||bbbDown ? "site-card--unavailable" : "")">
  <div class="site-card__head"><h3>Site X @if (IsHome) {<span class="muted">this site</span>}</h3> <partial name="_StatusPill" … /></div>
  stats: <dl class="stats"><div><dt>Meetings</dt><dd>4</dd></div> … People, Video streams, CPU (41%), Memory (38%) </dl>
  stopped: <p class="caution-note">@StoppedNote</p>
  stale:   <p>@StaleLine</p><ul><li>Meetings that were running on site X have ended, and their rooms are gone.</li>
           <li>New meetings start on site Y.</li><li>Users at site X can't reach Meet until their VM is back.</li></ul>
  <div class="site-card__foot"><p class="muted">@AgeLine</p>
    Stop:   <button type="button" class="btn btn--secondary btn--sm" aria-haspopup="dialog" aria-label="Stop new meetings at site X"
                    data-dialog-open="stop" data-site="x" data-focus-key="stop-x"
                    data-stop-title="Stop new meetings at site X?" data-stop-body="@StopBody" data-stop-warning="@StopWarning">Stop new meetings</button>
    Resume: <form method="post" asp-page-handler="Resume"><input type="hidden" name="site" value="x">
            <button type="submit" class="btn btn--secondary btn--sm" aria-label="Resume new meetings at site X" data-focus-key="resume-x">Resume new meetings</button></form>
  </div>
</article>

<!-- _LiveMeetingsTable.cshtml (U-10) -->
<div class="table-card"><table class="table table--live">
  <caption class="visually-hidden">Live meetings at both sites, oldest first</caption>
  <thead><tr><th scope="col">Meeting</th><th scope="col">Owners</th><th scope="col">Running on</th><th scope="col">Started</th>
             <th scope="col">People</th><th scope="col"><span class="visually-hidden">Actions</span></th></tr></thead>
  <tbody> row: <td>name</td><td>owners joined ", "</td><td>Site Y @if (reason) {<span class="muted">(site X was full)</span>}</td>
          <td>HH:mm</td><td>n</td>
          <td><button type="button" class="btn btn--danger-outline btn--xs" aria-haspopup="dialog" aria-label="End meeting: {name}"
                      data-dialog-open="end" data-site="y" data-meeting-id="…" data-focus-key="end-…"
                      data-end-title="End {name} for everyone?" data-end-body="@W-T98(n)">End meeting</button></td></tbody>
</table></div>

<!-- _StopNewMeetingsDialog.cshtml (U-9.3) -->
<dialog id="stop" role="alertdialog" aria-labelledby="stop-h" aria-describedby="stop-d" class="dialog">
  <h2 id="stop-h"></h2> <p id="stop-d"></p> <div role="alert" class="notice notice--attention" hidden data-stop-warning-box></div>
  <form method="post" asp-page-handler="Stop"><input type="hidden" name="site">
    <button type="button" class="btn btn--secondary" data-dialog-cancel autofocus>Cancel</button>
    <button type="submit" class="btn btn--danger">Stop new meetings</button></form>
</dialog>
<!-- _EndMeetingDialog.cshtml: same shape: h2 end-h, p end-d, hidden site + meetingId, Keep it running (autofocus), End meeting (danger) -->
```

### Integration points
| Concern | Change |
| --- | --- |
| Peer API | `PUT /internal/site-status/accepting-meetings` in `AdminEndpoints` (new class, 17 extends); `AcceptingMeetingsDto`; client method; `SiteStatusDto` additive members |
| Gateway | `SetAcceptingMeetingsAsync` (extend 12); W-A30 call name `Accepting meetings` |
| Razor | `Pages/Admin/Index.cshtml(.cs)`, partials listed, `SiteCardViews.cs`; route `/admin` (X-4) |
| JS/CSS | `wwwroot/js/admin.js`; admin classes in `site.css` (tokens only) |
| Text | `UiText` W-T90–W-T98 producers if missing; W-112/U Q-16 lines; `DisplayFormat.Duration`, `SecondsAgo` |
| Shared with 17 | `_AdminTabs` partial, `AdminEndpoints` class |

## 6. Validation loop

Conforms to PRP 01.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `Duration_Boundaries_FormatsWholeUnits` (`[Theory]` 1 s, 59 s, 60 s, 119 s, 120 s, 3,599 s, 3,600 s) | `Meet.Core.Tests` | `1 second`, `59 seconds`, `1 minute`, `1 minute`, `2 minutes`, `59 minutes`, `1 hour` | W-T95 |
| `SecondsAgo_Boundaries_Formats` | Core | `1 second ago`, `{n} seconds ago`, `2 minutes ago` | W-111 |
| `Build_LocalAccepting_HealthyAcceptingWithCheckedAge` | `Meet.Web.Tests` (`Admin/SiteCardViewsTests.cs`, `FakeTimeProvider`) | pill text/kind, `Checked 3 seconds ago`, Stop button | W-111 |
| `Build_PeerFresh_AgeUsesReceiveTimePlusPeerLag` | Web | (now − received) + (received − checked) | P-4.2, G3 |
| `Build_PeerStopped_NotTakingPillAndStoppedNoteWithNameAndTime` | Web | W-T93 first ending; Resume button | W-114, W-T93 |
| `Build_BothStopped_NoteEndingAndStopWarning` | Web | W-T93 second ending; W-T92 on the other card's dialog; Automatic sentence dropped | P-15.3, W-T91 |
| `Build_OtherSiteUnavailable_TakingAllNewMeetings` / `Build_OtherSiteStoppedOnly_StillAcceptingMeetings` | Web | G8 | W-111 |
| `Build_PeerStale_UnavailableVariantW_T95BulletsNoButton` | Web | `No status from web app X for 2 minutes. Last seen at 09:14:02.` | W-112, P-13.3 |
| `Build_PeerBbbDown_BbbNotRespondingWithButton` / `Build_LocalBbbDown_BbbNotResponding` | Web | G9 | W-112, U Q-16 |
| `AcceptingMeetings_Put_AdminInAd_PersistsAndAuditsAtHostOnly` | Web (Integration, `PeerPairFixture`) | host row W-A20 with `ViaSite`; caller none; host setting false after restart of the host (re-create host from same db) | P-11.1, W-115, G1 |
| `AcceptingMeetings_Put_SameValue_200AndNoAudit` | Web (Integration) | — | P-11.1 |
| `AcceptingMeetings_Put_NotAdminInAd_403NotAdmin` | Web (Integration; caller session is admin, `FakeDirectory` at host says no) | host ignores the caller's view | P-3.2, G2 |
| `AcceptingMeetings_OnUserListener_Returns404` | Web (Integration) | — | P-1.5 |
| `SiteStatus_Get_CarriesWhoAndWhenStopped` | Web (Integration) | additive members filled | Contract gap 2 |
| `Admin_Get_NonAdmin_Returns404` / `Admin_PostStop_NonAdmin_Returns404` / `Admin_PostEnd_NonAdmin_Returns404` / `Admin_GetSites_NonAdmin_Returns404` | Web (Integration) | — | W § 12, G11 |
| `Admin_Get_BothHealthy_RendersCanvasAdmin` | Web (Integration, `MeetWebApplicationFactory` + `FakePeerClient`) | h1, tab strip with `aria-current` on Overview, two cards (home `this site`), W-T90, table headers with `scope="col"`, caption, rows, W-T94 variant 1 | U-1 Admin |
| `Admin_Get_SiteXNotTaking_RendersResumeAndNote` | Web (Integration) | canvas tweak `siteX = Not taking new meetings` | U-1 |
| `Admin_Get_StopDialogMarkup_IsAlertdialogCancelFirstAndFocused` | Web (Integration) | `role="alertdialog"`, ids exist, Cancel `autofocus`, danger submit | U-9.3, canvas `Confirm stop` |
| `Admin_Get_PeerStale_RendersAdminSiteDown` | Web (Integration) | W-T96 intro, unavailable card, local rows only, W-T94 variant 2 | W-112, U-10.3 |
| `Admin_Get_PeerMeetingsFetchedFreshOnOpen_PollUsesFeed` | Web (Integration, `FakePeerClient` call counts) | GET → 1 `GetLiveMeetingsAsync`; `?handler=Sites` → 0 | W-116, G4 |
| `Admin_Get_FreshFetchFails_FallsBackToCachedFeed` | Web (Integration) | rows from the cache | G4 |
| `Admin_Get_PlacementReason_ShownInRunningOn` | Web (Integration) | `Site Y (site X was full)` | W-116, W-87 |
| `Admin_Get_NoJoinOrManageControls` | Web (Integration) | no `Join`/`Manage` text or link | W-117 |
| `Admin_PostStop_Local_SetsFalseAuditsOnceRedirects` / `Admin_PostResume_Local_ActsWithoutConfirm` | Web (Integration) | 302 to `/admin`; one W-A20 / W-A21 | W-113, W-114 |
| `Admin_PostStop_Remote_CallsPeerAndNoLocalAudit` | Web (Integration, `PeerPairFixture`) | audit at the peer only | G1 |
| `Admin_PostStop_PeerUnreachable_ShowsW_T97AndAuditsW_A30` | Web (Integration, `FakePeerClient` timeout) | notice text; one W-A30 `Accepting meetings to web app X timed out` with the admin as user | W-115, P-20.3 |
| `Admin_PostEnd_LocalMeeting_EndedByAdminAudited` / `Admin_PostEnd_RemoteMeeting_AuditedAtHost` | Web (Integration; `FakeBbbServer`; `PeerPairFixture`) | room gone; W-A11 `Meeting ended by admin` at host | W-117, G12 |
| `Admin_EndDialogMarkup_KeepItRunningFocusedDangerEnd` | Web (Integration) | U-9.3 row 1 | U-9.3 |
| `Admin_AllStates_PassHtmlAssert` | Web (Integration) | U-15.1 checks; Admin nav current | U-15 |
| `Admin_Title_IsMeetAdmin` | Web (Integration) | `Meet – Admin` | W-3 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, development fakes, signed in as a fake admin):
- [ ] `/admin` matches *Canvas › Admin*; metrics and ages change by themselves within ~15 s; no refresh-timing text.
- [ ] Stop new meetings → dialog with focus on Cancel; Escape closes and focus returns to the button; confirm →
      card shows `Healthy · not taking new meetings`, the note and Resume; Resume acts at once.
- [ ] End meeting on a row → alertdialog, focus on Keep it running; confirm → row gone.
- [ ] Stop the fake peer (development setting or fixture switch from PRP 09): within ~45 s the AdminSiteDown variant
      appears and the table lists local meetings only.
- [ ] Keyboard only; 320 px width: no sideways page scroll, the table scrolls inside its card (U-3.7, U-10).

Lab (needs PRP 21 and the lab; record under *Deviations* until run):
- [ ] The `docs/test-plan.md` case from task 10 passes from Y acting on X, then from X acting on Y.

## 7. Anti-patterns

- Don't audit a stop/resume at the calling site, or twice (G1). Don't trust a caller's role (G2).
- Don't compute a peer's age from its `checkedAtUtc` alone (G3) or from page-load time (U-7.6.1).
- Don't call the peer from the polled handler; only the first GET fetches peer meetings fresh (G4).
- Don't put dialogs inside the refreshed region, don't set `innerHTML` with meeting names (G5), don't add live regions
  to refreshed content (G6).
- Don't show Join or Manage, room passwords or join links to admins here (W-15, W-117).
- Don't hard-code "X" and "Y"; site names come from configuration (U-1.2, P-1.1).
- Don't page the live meetings table (U Q-15).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | W Q-7: confirmation for Resume new meetings | no | None; acts at once (W-114, canvas) | you |
| 2 | U Q-15 / W Q-14: page the live meetings table | no | No paging; all rows | you |
| 3 | W-112: where W-T96 goes — "a banner over the cards" (W) or replacing the Sites intro (canvas `AdminSiteDown`) | no | Replace the intro paragraph as drawn (no extra banner) | you |
| 4 | U-10.3 (a `role="status"` notice above a combined table when the peer is down) vs U-11.2.2 (no live regions in refreshed content) | no | Footnote W-T94 variant 2 only, as drawn; no live region (record in `ui-conventions.md` § 15) | you |
| 5 | Admin who is also an owner presses End: recorded as "by admin" or "by an owner"? | no | Host decides (PRP 10): owner wins → `ended by an owner` | you |
| 6 | W-T91/W-T93 "site {other}" with more than two sites | no | v1 has two; with more, name the first other eligible site (P-1.1) | you |
| 7 | A peer never seen since this Meet started (no `LastSeenUtc`) | no | Unavailable card with the three bullets and no W-T95 line | you |
| 8 | W-112 text for "BBB down, Meet up" | no | Pill `Unavailable · BBB not responding`; line `BBB on site X isn't responding. Web app X is up.` (U Q-16); Stop/Resume still offered | you |
| 9 | Order of live meetings rows | no | Start time ascending (canvas sample) | you |

## Contract gaps raised by this PRP

1. **`IMeetingGateway.SetAcceptingMeetingsAsync` covers the local site too.** § 4.7 does not say; this PRP routes the
   local site through `IAcceptingMeetingsState` inside the gateway so the page has one call. Note it in § 4.7.
2. **W-T93 for the peer needs who and when.** `SiteStatusDto` (09) has only `acceptingMeetings`. This PRP adds the
   additive members `acceptingChangedBy` (display name) and `acceptingChangedAtUtc` (P-4.1), filled by 09's
   `StatusEndpoints` and mapped into the peer's `SiteView.Accepting`. Update § 8 (`SiteStatusDto`, extended by 16) and
   P-6's table.
3. **Ages: U-7.6.1 vs P-4.2.** The two ai_docs disagree on how a peer card's age is computed; § 1 has no X-row. This
   PRP follows P-4.2 (G3). Add an X-row.
4. **U-10.3 vs U-11.2.2** (§ 8 Q4) is an internal conflict in `ui-conventions.md`; add it to its § 15.
5. **`DisplayFormat.Duration` and `SecondsAgo`** are new members (§ 3.10 already lists 16 as an extender); add them to
   the row's purpose text. **Resolved:** § 3.10's `DisplayFormat` row now lists `Duration(TimeSpan)` and
   `SecondsAgo(TimeSpan)` (16).
6. **U-2.1's 403 vs § 9's 404.** Already settled by § 9's last paragraph; this PRP follows 404 and relies on 07's
   mechanism. If 07 left no reusable mechanism, record which one 16 used so 17 copies it.

## Deviations

