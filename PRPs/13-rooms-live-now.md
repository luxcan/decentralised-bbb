---
id: 13-rooms-live-now
title: Rooms page — Live now, join and room password dialog
status: ready
depends_on: [07-sign-in-change-password, 09-peer-api-mtls, 12-cross-site-start-join-end]
group: 4
milestone: v1
confidence: 7/10
---

# PRP 13 — Rooms page — Live now, join and room password dialog

> **07** — signed-in user (`MeetClaims.FromPrincipal`), `Organiser` role for the New meeting button, 401 for script
> requests when signed out, `SignInAsAsync` in tests.
> **09** — `ILiveMeetingsProvider.GetAllAsync` → `LiveMeetingsView` (local rooms confirmed running + fresh peer
> feeds, `UnavailableSites`), read from the cache only (P-7.3); `FakePeerClient` in tests.
> **12** — `IMeetingGateway.JoinAsync` → `JoinOutcome` (local via `IHostedMeetingService`, remote via P-9), which
> decides owner, password, rate limit and role at the hosting site (W-62).
> (Through 07 → 06: shell, `_Notice`, icons, `site.js` dialogs and poller, `StatusMessage`, `PageTitle`.)

## 1. Goal

`/` is the Rooms page of canvas `Home.dc.html`: **Live now** lists every running meeting at both sites as cards
(owner meetings first, each group oldest first), with search, the New meeting button for organisers, the
empty state, and one "Site X is unavailable" banner per site that is down. The list updates by itself about every
15 s from Meet's own cache. **Join** on an owner card sends the browser straight to BBB as moderator; on any other
card it opens the room password dialog (canvas `AccessCode.dc.html`), and the right password sends the browser to
BBB as viewer, in the same tab. Wrong password, too many tries, an ended meeting and an unreachable hosting site
each show their own message. No join URL or room password ever appears in HTML, a log or the database.

**Definition of done**
- [ ] `Meet.Core.Meetings.LiveNowOrdering` exists (contracts § 3.4, owner 13) with its unit tests.
- [ ] `Pages/Index.cshtml(.cs)` with handlers `OnGetAsync`, `OnGetCardsAsync`, `OnPostJoinAsync`; partials
      `_LiveNowUpdate`, `_LiveNowGrid`, `_MeetingCard`, `_SiteDownBanner`, `_RoomPasswordDialog`; `wwwroot/js/live-now.js`.
- [ ] One `Meet.Web.Tests` case per canvas state: `Home` `roomPassword` Closed / Open / Wrong password,
      `isOrganiser` true / false, `meetings` Some / None; `AccessCode` (dialog open); `RoomsSiteDown` (banner +
      dialog states).
- [ ] Join outcomes mapped as in § 5 (owner redirect, password dialog, wrong, blocked, ended, unreachable,
      password-required-while-cache-said-owner), each with a test.
- [ ] `LiveNow_AnyState_NoJoinUrlOrPasswordInHtmlOrLogs` passes.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 lab case ticked, or listed under *Deviations* as "needs the lab".

## 2. Why

- Live now is the only way into a meeting (rooms have no links, W-1, *Doc › Web App › Rooms*) and the page every
  user lands on after sign-in and after leaving BBB (W-66, `logoutURL`).
- Unblocks **14** (New meeting returns to it; reuses the join mapping and card texts), **15** (Manage is opened from
  owner cards), **16** (shares the site-down wording), the README milestone "After 14".
- Design: *Doc › Web App › Rooms*, *› Live now*, *› User flows › 1. Sign in* (step 4), *› 3. Join a meeting at your
  own site*, *› 4. Join a meeting hosted at the other site*, *› 6. When a site is down*; canvas `Home.dc.html`,
  `AccessCode.dc.html`, `RoomsSiteDown.dc.html`; rules W-50–W-59, W-60–W-67, P-7.3, P-9.5, P-19.1, U-7.1, U-7.2,
  U-9.4, U-13.5, U-13.6.

## 3. Scope

**In scope**
- `LiveNowOrdering` (Core, pure).
- The Rooms page: heading row (h1 **Live now**, search, New meeting), banners, card grid, empty state, no-match line,
  room password dialog, Join POST handler, Cards handler for the poller, `live-now.js`.
- Card and dialog texts through `UiText` / `DisplayFormat` (extend them where a W-T text or format is missing).
- `docs/test-plan.md` lab case for Live now across X, Y and Z clients.

**Explicitly out of scope** (owner)
- Building the Live now data (local rooms confirmed running, peer feed pull, staleness, `UnavailableSites`) —
  **PRP 09** (`ILiveMeetingsProvider`, `PeerPuller`).
- Owner/password/rate-limit/role decisions and join URL signing — **PRP 10** (host side), **PRP 12** (gateway,
  `JoinOutcome`), **PRP 05** (`BuildJoinUrl`). This PRP only maps outcomes to the page.
- The New meeting page and its button's target — **PRP 14**. Manage meeting — **PRP 15**.
- The poller, dialogs, notices, shell — **PRP 06**. Session expiry behaviour — **PRP 07**.
- `PersonDto.username` on the peer feed (W-53 username search for the other site's owners) — **PRP 09** (§ 8 Q-1).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Lab clients on the X, Y and Z client networks with current browsers | infra | Level 3 waits; workstation checks run with the dev fakes |
| DNS views resolving `meet.bbb.internal` per site; `x`/`y.bbb.internal` for the join redirect | network (lab: infra); XA, YA, ZA in production | Join redirect proven in the lab only |
| System O CA trusted by laptops (so the redirect to `https://x.bbb.internal` has no certificate warning) | XA, YA, ZA (via you) | Lab CA on lab clients (infra) |
| Peer client and server certificates (otherwise each site lists only its own meetings) | security | Banner "Site X is unavailable" shows; tests use `FakePeerClient` |
| Pilot on the Windows 7 browser floor (`<dialog>`, ES2020) | test | Floor assumed (Chrome/Edge 109, Firefox 115 ESR) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `web-app-spec.md` W-50–W-59 (Live now), W-60–W-68 (joining), W-T30–W-T34, W-T40–W-T44, W §16 |
| Peer behaviour | `peer-and-routing.md` P-7 (feed content, P-7.3 cache only), P-9 (join-links, P-9.5 cache disagreement), P-13.2–P-13.3 (stale = not listed), P-19.1 (site-down cases), P Q-6 |
| UI | `ui-conventions.md` U-2.2 ("Meet – Rooms"), U-3.1, U-3.6 (320 px grid), U-6.2–U-6.4, U-7.1, U-7.2, U-7.5, U-9.1, U-9.2, U-9.4, U-11.2, U-12.1–U-12.6, U-13.1–U-13.6, U-14.4, U-15; Q-6, Q-7, Q-14 |
| Types and routes | `contracts.md` § 3.2 (`LiveMeeting`, `IMeetingGateway`, `JoinOutcome`), § 3.4 (`ILiveMeetingsProvider`, `LiveMeetingsView`, `LiveNowOrdering`), § 3.10 (`UiText`, `DisplayFormat`), § 4.7, § 8 (`PersonDto.username` proposed), § 9 (`/`, handler `Cards`, POST `Join`) |
| Design doc | `docs/architecture.html` › Web App › "Rooms", "Where room data lives", "Live now", "User flows" › "1. Sign in", "3. Join a meeting at your own site", "4. Join a meeting hosted at the other site", "6. When a site is down"; › "Trust between the web apps" |
| Canvas | `design/meet-canvas/Home.dc.html` (tweaks `roomPassword` Closed/Open/Wrong password, `isOrganiser`, `meetings` Some running/None running), `AccessCode.dc.html` (dialog open by default; title `Meet – Room password` is the board's name, the real page title stays `Meet – Rooms`), `RoomsSiteDown.dc.html` (banner above the heading row; `roomPassword` tweaks) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` | Names and signatures |
| `src/Meet.Core/Meetings/LiveMeeting.cs`, `JoinOutcome.cs`, `IMeetingGateway.cs` (02, 12) | Exact record shapes and outcome cases — the § 5 mapping follows 12's real case names |
| `src/Meet.Core/Peers/ILiveMeetingsProvider.cs`, `LiveMeetingsView.cs` (09) | Cache read API |
| `src/Meet.Core/Text/UiText.cs`, `DisplayFormat.cs` (02) | Existing producers for W-T30–W-T44, `People`, `Time`, `OwnersLine`, `Join` |
| `src/Meet.Web/wwwroot/js/site.js`, `Pages/Shared/_Layout.cshtml`, `_Notice.cshtml` (06/07) | `Meet.poller`, `Meet.dialogs`, `Meet.postForm`, layout sections, notice model |
| `tests/Meet.Testing/Fakes/FakePeerClient.cs` (09), `FakeBbbServer.cs` (05), `Web/MeetWebApplicationFactory.cs` (06/07/09) | Scripted outcomes, sign-in helper |
| `design/meet-canvas/Home.dc.html` lines 35–120 | Card, ribbon, dialog markup and wording |

### Library / API notes
- **ASP.NET Core 10.0.x Razor Pages**: named handlers (`OnGetCardsAsync` → `?handler=Cards`,
  `OnPostJoinAsync` → `<form method="post" asp-page-handler="Join">`), `Partial(name, model)`, `Redirect(string)`,
  `RedirectToPage()`, `TempData` (cookie provider configured by 06), `[BindProperty]` not used for Join (parameters).
- **Plain ES2020** in `wwwroot/js/live-now.js`, loaded `defer` in `@section Scripts`; uses `window.Meet.poller`,
  `window.Meet.dialogs` (06). `String.prototype.toLocaleLowerCase()`, `Element.closest`, `CSS.escape` (Chrome 46+,
  Firefox 31+).
- Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `HtmlAssert` (AngleSharp 1.x), `FakeTimeProvider`.

### Known gotchas
```
# CRITICAL G1 — The join URL is a bearer link (P-9.4, U-12.6). Only the 302 Location header may carry it. Never put
#   it in TempData, a view model, a log message, an exception or an audit row. 06 lowered
#   Microsoft.AspNetCore.Mvc.Infrastructure (RedirectResultExecutor logs "redirecting to <url>") to Warning; keep it.
#   The test LiveNow_AnyState_NoJoinUrlOrPasswordInHtmlOrLogs captures every log message.
# CRITICAL G2 — Join must be a full-page POST answered with 302 to https://<site>.bbb.internal/… in the SAME tab
#   (W-66). Not fetch (that would expose the URL to script and cannot navigate), not target="_blank". The CSP's
#   form-action must list the BBB hosts or the browser blocks the redirect (PRP 06 G1, contracts X-20).
# G3 — Refreshed region vs dialog (U-13.6). The dialog lives OUTSIDE #live-now-grid; the poller never closes it.
#   Use event delegation on the grid container: buttons inside are replaced every ~15 s.
# G4 — Re-POST on refresh. A failed Join that re-renders from the POST leaves the URL at /?handler=Join and F5 would
#   resend it (with the password). Use Post/Redirect/Get: store {meetingId, hostSite, kind} — never the password —
#   in TempData and redirect to "/"; OnGetAsync re-opens the dialog with the error (data-open-on-load).
# G5 — Ended meetings from the other site stay in the cached feed until the next peer pull (≤ 15 s). After an
#   "ended" outcome, filter that meeting id out of THIS render (TempData carries it) so the card disappears now
#   (W-67); the next feed drops it for good (the host deleted the room, P-9.2 step 5).
# G6 — Owner from the cache, decision at the host (W-62, P-9.5). Show the dialog only when the cached owners do not
#   include the user. Send a password attempt only when the cache says "not owner" (P-9.1). If the host answers
#   PasswordRequired for a cached owner, open the dialog (no error text).
# G7 — data-search must not be the only place names are encoded: Razor HTML-encodes attribute values; never build
#   card HTML in JS. The no-match message is built with textContent from a server template (no innerHTML).
# G8 — No live region on refreshed content (U-11.2.2). The grid and banner containers have no aria-live. The banner
#   element itself keeps role="status" (U-11.2 table) — inserted by a refresh it may be announced once; that is the
#   intended "site went down" signal.
# G9 — Search state survives refreshes: live-now.js re-applies the filter in the poller's onSwap callback, and the
#   poller restores focus by data-focus-key (join-{id}, manage-{id}) so a keyboard user is not thrown to <body>.
# G10 — A password attempt longer than 128 characters (W-70 upper bound) or empty is never sent to the host:
#   longer → treated as wrong without a peer call; empty → dialog re-opens without an error.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// USED (contracts § 3.2, § 3.4, § 4.7)
public sealed record LiveMeeting(MeetingId Id, string Name, SiteId HostSite, UserRef Creator,
    IReadOnlyList<UserRef> Owners, DateTime StartedUtc, int Participants, string? PlacementReason);
public sealed record LiveMeetingsView(IReadOnlyList<LiveMeeting> Meetings, IReadOnlyList<SiteInfo> UnavailableSites);
Task<LiveMeetingsView> GetAllAsync(CancellationToken cancellationToken);                       // ILiveMeetingsProvider (09)
Task<JoinOutcome> JoinAsync(SignedInUser user, SiteId host, MeetingId id, string? roomPasswordAttempt,
    CancellationToken cancellationToken);                                                     // IMeetingGateway (12)

// CREATED (contracts § 3.4, owner 13) — src/Meet.Core/Meetings/LiveNowOrdering.cs
namespace Meet.Core.Meetings;
public static class LiveNowOrdering
{
    // W-52: meetings where `viewer` is an owner first, then the rest; each group by StartedUtc ascending,
    // ties by Name (ordinal, case-insensitive) then Id, so the order is stable between refreshes.
    public static IReadOnlyList<LiveMeeting> Order(IEnumerable<LiveMeeting> meetings, Guid viewer);
    public static bool IsOwner(LiveMeeting meeting, Guid viewer);   // Owners.Any(o => o.ObjectGuid == viewer)
}
```

Internal to `Meet.Web` (Contract gaps 2): `Meet.Web.Pages.LiveNowViewModel`, `MeetingCardModel`,
`RoomPasswordDialogModel`, and `Meet.Web.Pages.JoinOutcomeMapping` (maps `JoinOutcome` → redirect / dialog state /
page notice; reused by PRP 14's `Join` handler and the cap list).

### Join outcome mapping (follow 12's case names; collapse rows if 12 merges cases)

| `JoinOutcome` (12) | Response | Shown | Rule |
| --- | --- | --- | --- |
| Joined (join URL, role) | `302` to the URL | BBB in the same tab | W-60, W-61, W-66 |
| PasswordRequired | PRG → dialog open, no error | dialog | P-9.5, G6 |
| WrongPassword | PRG → dialog open, W-T40, field empty | `role="alert"` in the dialog | W-61 |
| Blocked (retry after) | PRG → dialog open, W-T42 | alert in the dialog | W-64 |
| NotFound / meeting ended | PRG → no dialog, card filtered out, W-T43 page notice | `role="alert"` above the grid | W-67, G5 |
| Peer unreachable / timeout / TLS refused | PRG → no dialog, W-T44 with the hosting site | page notice | W-67 |
| Hosting BBB unavailable (`bbb-unavailable`) | PRG → no dialog, proposed text § 8 Q-5 | page notice | P-19.2 |
| User not allowed (disabled in AD at the host) | PRG → no dialog, proposed text § 8 Q-6 | page notice | P-3.2 |

### Card content (U-7.1, W-51)

| Part | Value |
| --- | --- |
| `<article class="card [card--owner]" data-search="…" data-meeting-id="{id}">` | owner variant when `LiveNowOrdering.IsOwner` |
| Ribbon (owners) | `<span class="ribbon">OWNER</span>` first child (U-7.2) |
| `<h2>` | meeting name |
| Meta `<p>` | `DisplayFormat.Join(DisplayFormat.OwnersLine(owners), "on site " + m.HostSite.Label)` → `Owners: R. Okafor, Sam Lee · on site X` |
| Status `<p>` | `.dot` (`aria-hidden`) + `DisplayFormat.Join(DisplayFormat.People(n), "since " + DisplayFormat.Time(started, zone))` → `31 people · since 08:45` (`zone` = `MeetOptions.ResolveDisplayTimeZone()`, 02; contracts § 3.10) |
| Owner actions | `<form method="post" asp-page-handler="Join">` (hidden `meetingId`, `hostSite`) with `<button type="submit" class="btn btn--primary btn--sm" aria-label="Join {name}" data-focus-key="join-{id}">Join</button>` and `<a class="btn btn--secondary btn--sm" href="/meetings/{id}/manage" aria-label="Manage {name}" data-focus-key="manage-{id}">Manage</a>` |
| Non-owner action | same form; `<button type="submit" class="btn btn--primary btn--sm btn--start" aria-label="Join {name}" aria-haspopup="dialog" data-room-password data-meeting-name="{name}" data-meeting-meta="{dialog meta}" data-focus-key="join-{id}">` + `_Lock` icon + `Join` |
| `data-search` | lower-case: name, every owner display name and username, joined by `\n` (W-53) |
| Dialog meta | `DisplayFormat.Join(OwnersLine, "on site " + m.HostSite.Label, People(n))` → `Owner: J. Park · on site Y · 9 people` (U-9.4) |

### Task list — in order
1. **CREATE** `src/Meet.Core/Meetings/LiveNowOrdering.cs` and its tests in `tests/Meet.Core.Tests/Meetings/`.
2. **EXTEND** `src/Meet.Core/Text/UiText.cs` / `DisplayFormat.cs` (02) only where missing, each with its W id in a
   comment: W-T30, W-T31, W-T32 (`NoLiveMeetingsMatch(string query)` and a `{query}` template form for the client),
   W-T33/W-T34 (`SiteDownHeading(site)`, `SiteDownText(site, other)`), W-T40–W-T44, the two proposed texts of § 8
   Q-5/Q-6, and the short "site Y" helper (07 Contract gap 3; reuse it if 07 added it).
3. **CREATE** `src/Meet.Web/Pages/LiveNowViewModel.cs` (internal records: `LiveNowViewModel(IReadOnlyList<MeetingCardModel>
   Cards, IReadOnlyList<SiteDownBannerModel> Banners, bool IsOrganiser, RoomPasswordDialogModel? Dialog, NoticeModel?
   Notice)`, `MeetingCardModel`, `SiteDownBannerModel`, `RoomPasswordDialogModel(MeetingId Id, SiteId Host, string
   Name, string Meta, string? ErrorText, string ReturnFocusKey)`) and a static `LiveNowViewModel.Build(LiveMeetingsView,
   SignedInUser, ISiteDirectory, TimeZoneInfo zone, MeetingId? hideId)` — pure, unit-tested; `IndexModel` reads `zone`
   from `MeetOptions.ResolveDisplayTimeZone()` (02) once in its ctor.
4. **CREATE** `src/Meet.Web/Pages/JoinOutcomeMapping.cs` (internal static): `JoinFollowUp Map(JoinOutcome, SiteInfo
   host)` → `Redirect(Uri)` | `Dialog(string? errorText)` | `Notice(string text)` + whether to hide the card; the
   table above is its test list. The URL never leaves the `Redirect` case (G1).
5. **CREATE** `src/Meet.Web/Pages/Index.cshtml.cs` (`IndexModel`, `[Authorize]` via the fallback policy):
   - `OnGetAsync(CancellationToken)`: `view = await _live.GetAllAsync(ct)`; read TempData `Meet.Join` (`{id, host,
     kind}`); `Model = LiveNowViewModel.Build(…)`; when kind is a dialog kind and the meeting is still listed, fill
     `Dialog` (open on load); when a notice kind, fill `Notice` and hide the card for `Ended` (G5).
     `ViewData["Title"] = "Rooms"`, `ViewData["Nav"] = "Rooms"`.
   - `OnGetCardsAsync(CancellationToken)`: same build without TempData; `return Partial("_LiveNowUpdate", model)`.
     Never calls the peer (P-7.3): `GetAllAsync` reads the cache.
   - `OnPostJoinAsync(Guid meetingId, string hostSite, string? roomPassword, CancellationToken)` (pseudocode below).
6. **CREATE** `src/Meet.Web/Pages/Index.cshtml` — `@page`, `@model IndexModel`:
   ```
   <div id="live-now-banners">  <partial _SiteDownBanner for each> </div>      (above the heading row, canvas)
   <div class="page-row">  <h1>Live now</h1>
       <div class="page-row__tools">
           <label class="search"> _Search icon <span class="visually-hidden">Search live meetings</span>
               <input type="search" id="live-now-search" placeholder="Search by meeting or owner" autocomplete="off"></label>
           @if (organiser) <a class="btn btn--primary" href="/meetings/new"> _Plus New meeting</a>     (W-54)
       </div></div>
   @if (Model.Notice) <partial _Notice>                                         (join outcome, role="alert")
   <p id="live-now-nomatch" class="muted" hidden data-template="@UiText template for W-T32"></p>
   <div id="live-now-grid"> <partial _LiveNowGrid> </div>
   <partial _RoomPasswordDialog model="Model.Dialog ?? empty">                   (outside the refreshed regions, G3)
   @section Scripts { <script src="~/js/live-now.js" defer asp-append-version="true"></script> }
   ```
7. **CREATE** partials in `src/Meet.Web/Pages/Shared/`:
   - `_LiveNowUpdate.cshtml` — the two refreshable regions only: `<div id="live-now-banners">…</div><div
     id="live-now-grid">…</div>` (06's poller swaps elements by id).
   - `_LiveNowGrid.cshtml` — cards in `<div class="grid-cards">` (320 px tracks, U-3.6), or the empty state (U-7.1.2):
     `<div class="card empty-state"><h2>` W-T30 `</h2><p>` W-T31 `</p></div>` when there are no cards.
   - `_MeetingCard.cshtml` — the card table above. Every Join form carries the antiforgery token (Razor form tag helper).
   - `_SiteDownBanner.cshtml` — `_Notice` kind `Banner` (`role="status"`, warning icon, bold W-T33 title, W-T34 text
     with `{other}` = the home site).
   - `_RoomPasswordDialog.cshtml` — `<dialog id="room-password-dialog" class="dialog dialog--narrow"
     aria-labelledby="room-pw-h" aria-describedby="room-pw-meta" [data-open-on-load data-return-focus-key="join-{id}"]>`;
     `<h2 id="room-pw-h">Join {name}</h2>`, `<p id="room-pw-meta">{meta}</p>`, optional `<div class="notice
     notice--error" role="alert">` (W-T40 or W-T42); `<form method="post" asp-page-handler="Join">` with hidden
     `meetingId`, `hostSite`; `<label for="room-pw">Room password</label>`, `<input id="room-pw" name="roomPassword"
     type="password" required aria-required="true" autocomplete="off" maxlength="128" aria-describedby="room-pw-hint"
     autofocus>`, `<span id="room-pw-hint">` W-T41; actions right-aligned: `<button type="button" class="btn
     btn--secondary" data-dialog-close>Cancel</button>` `<button type="submit" class="btn btn--primary">Join
     meeting</button>` (U-9.4, U-6.5). The dialog is always present (empty values when closed) so script can fill it.
8. **CREATE** `src/Meet.Web/wwwroot/js/live-now.js` (pseudocode below).
9. **MODIFY** `src/Meet.Web/wwwroot/css/site.css` (extend 06's file; classes only, tokens only): `.page-row`,
   `.page-row__tools`, `.btn--start` (icon before label), `.card--owner .card__title { padding-right: 56px }` if
   06 did not add it. No new token, no hex.
10. **CREATE** tests (§ 6) and a test-local `StubLiveMeetingsProvider` in `tests/Meet.Web.Tests/LiveNow/` for the
    rendering cases (the join cases use the real 09/10/12 stack with `FakePeerClient` and `FakeBbbServer`).
11. **UPDATE** `docs/test-plan.md` — `TP-W13-1` (both sites' meetings seen from X, Y and Z clients), `TP-W13-2`
    (owner joins a remote meeting as moderator without a password), `TP-W13-3` (non-owner wrong/right password),
    `TP-W13-4` (stop VM X: banner appears within ~45 s, X meetings disappear; restart: banner goes away).

### Pseudocode for the non-obvious parts
```csharp
// IndexModel.OnPostJoinAsync
// SiteId has Parse (02); match against configured sites instead of catching its exception:
var hostInfo = _sites.All.FirstOrDefault(s => string.Equals(s.Id.Value, hostSite, StringComparison.Ordinal));
if (hostInfo is null) return BadRequest();                                     // boundary
var host = hostInfo.Id;
var user = MeetClaims.FromPrincipal(User);
var view = await _live.GetAllAsync(ct);                                        // cache only
var listed = view.Meetings.FirstOrDefault(m => m.Id.Value == meetingId && m.HostSite == host);
var ownerByCache = listed is not null && LiveNowOrdering.IsOwner(listed, user.User.ObjectGuid);
string? attempt = ownerByCache ? null : roomPassword;                           // P-9.1, G6
if (attempt is { Length: > 128 }) return Prg(meetingId, host, JoinFollowUpKind.Wrong);                    // G10, no call
if (!ownerByCache && string.IsNullOrEmpty(attempt) && listed is not null)
    return Prg(meetingId, host, JoinFollowUpKind.PasswordRequired);            // non-owner without a password
var outcome = await _gateway.JoinAsync(user, host, new MeetingId(meetingId), attempt, ct);
roomPassword = attempt = null;                                                 // never kept (W-22 spirit, W-140)
var next = JoinOutcomeMapping.Map(outcome, _sites.Get(host));
return next switch
{
    JoinFollowUp.Redirect r => Redirect(r.Url.AbsoluteUri),                    // 302, same tab (G1, G2)
    _ => Prg(meetingId, host, next.Kind),                                      // TempData "Meet.Join" = {id, host, kind}; RedirectToPage()
};
```

```js
// live-now.js
const grid = document.getElementById("live-now-grid");
const dialog = document.getElementById("room-password-dialog");
const search = document.getElementById("live-now-search");
const noMatch = document.getElementById("live-now-nomatch");

grid.addEventListener("click", (e) => {                       // delegation survives refreshes (G3)
  const btn = e.target.closest("button[data-room-password]");
  if (!btn) return;                                          // owner Join: plain submit → 302
  e.preventDefault();
  const form = btn.form;
  dialog.querySelector("#room-pw-h").textContent = "Join " + btn.dataset.meetingName;
  dialog.querySelector("#room-pw-meta").textContent = btn.dataset.meetingMeta;
  dialog.querySelector('input[name="meetingId"]').value = form.elements.meetingId.value;
  dialog.querySelector('input[name="hostSite"]').value = form.elements.hostSite.value;
  dialog.querySelector(".notice")?.remove();                 // no stale error from an earlier attempt
  dialog.querySelector("#room-pw").value = "";
  Meet.dialogs.open(dialog, btn);                            // focus → #room-pw (autofocus), U-9.2
});

function applyFilter() {                                     // U-13.5, W-53
  const q = search.value.trim().toLocaleLowerCase();
  const cards = grid.querySelectorAll("article[data-search]");
  let shown = 0;
  cards.forEach((c) => { const hit = !q || c.dataset.search.includes(q); c.hidden = !hit; if (hit) shown++; });
  const none = q && cards.length > 0 && shown === 0;
  noMatch.hidden = !none; grid.hidden = !!none;              // U Q-7: message in place of the grid
  if (none) noMatch.textContent = noMatch.dataset.template.replace("{query}", search.value.trim());   // textContent (G7)
}
search.addEventListener("input", applyFilter);
Meet.poller.start({ url: "/?handler=Cards", intervalMs: 15000,
                    regions: ["live-now-banners", "live-now-grid"], onSwap: applyFilter });              // G9
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | none new (page model takes `ILiveMeetingsProvider`, `IMeetingGateway`, `ISiteDirectory`, `IOptions<MeetOptions>` for the display zone) |
| Razor | `Pages/Index.cshtml(.cs)`, `Shared/_LiveNowUpdate`, `_LiveNowGrid`, `_MeetingCard`, `_SiteDownBanner`, `_RoomPasswordDialog` |
| JS | `wwwroot/js/live-now.js` (`Meet.poller`, `Meet.dialogs` from 06) |
| CSS | a few layout classes in `site.css` (tokens only) |
| Core | `LiveNowOrdering`; `UiText`/`DisplayFormat` additions |
| Later PRPs | 14 reuses `JoinOutcomeMapping` and the card meta texts for its cap list; 15 links from `manage-{id}` |

## 6. Validation loop

Conforms to PRP 01. Page tests: `tests/Meet.Web.Tests/LiveNow/`, `[Trait("Category","Integration")]`, signed in
with `SignInAsAsync`. Pure tests: `tests/Meet.Core.Tests/Meetings/`, `tests/Meet.Web.Tests/LiveNow/` (view model,
mapping).

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `Order_OwnerMeetingsFirst_ThenOthers` | Meet.Core.Tests | canvas set (Cross-site training 08:45 owner, Weekly operations sync 09:02 owner, Maintenance planning 09:10, Safety briefing 09:20) keeps that order | W-52 |
| `Order_WithinGroup_OldestStartFirst` | Meet.Core.Tests | — | W-52, U Q-6 |
| `Order_SameStart_TieBrokenByNameThenId` | Meet.Core.Tests | stable | W-52 |
| `Order_ViewerOwnsNone_AllByStart` / `Order_Empty_ReturnsEmpty` | Meet.Core.Tests | — | W-52 |
| `IsOwner_ViewerAmongOwners_True` / `_CreatorOnlyButRemovedAsOwner_False` | Meet.Core.Tests | ownership is the owners list, not the creator | W-14 |
| `ViewModel_OwnerCard_HasRibbonManageAndPasswordFreeJoin` | Meet.Web.Tests | — | W-51, W-60 |
| `ViewModel_NonOwnerCard_HasDialogJoin` | Meet.Web.Tests | — | W-61 |
| `ViewModel_MetaLine_OneAndSeveralOwners` | Meet.Web.Tests | `Owner: J. Park · on site Y`, `Owners: R. Okafor, Sam Lee · on site X` | W-51 |
| `ViewModel_StatusLine_PeopleAndSince` | Meet.Web.Tests | `1 person · since 09:02`, `14 people · since 09:02` in `Meet:DisplayTimeZone` | U-12.3, U-12.4 |
| `ViewModel_SearchText_HasNameOwnerNamesAndUsernames` | Meet.Web.Tests | lower-case, includes `slee` for a local owner | W-53 |
| `LiveNow_SomeMeetings_RendersCardsInOrder` (canvas `meetings` = Some running, `roomPassword` = Closed) | Meet.Web.Tests | 4 `<article>`s in order; owner cards first with `OWNER`; title `Meet – Rooms`; `<h1>Live now`; Rooms nav `aria-current` | W-50–W-52 |
| `LiveNow_NoMeetings_RendersEmptyState` (`meetings` = None running) | Meet.Web.Tests | W-T30 `<h2>`, W-T31 text; no `<article>` | W-56 |
| `LiveNow_Organiser_ShowsNewMeetingButton` / `LiveNow_NonOrganiser_HidesNewMeetingButton` (`isOrganiser`) | Meet.Web.Tests | link `/meetings/new` present only for the Organiser role (also hidden for an admin who is not an organiser) | W-54, W-11 |
| `LiveNow_Cards_JoinAndManageAccessibleNames` | Meet.Web.Tests | `aria-label="Join {name}"`, `"Manage {name}"`; `aria-haspopup="dialog"` only on non-owner Join; every button has `type` | U-6.3, U-6.4 |
| `LiveNow_PeerStale_ShowsBannerAndOnlyLocalMeetings` (`RoomsSiteDown`) | Meet.Web.Tests | `FakePeerClient` fails until stale → banner `Site X is unavailable` + W-T34 with `site Y`, `role="status"`, above the `<h1>`; no X meeting | W-58, P-13.3 |
| `LiveNow_PeerRecovers_BannerGoneOnNextCards` | Meet.Web.Tests | after a good pull, `?handler=Cards` has no banner | W-58, P-19.3 |
| `LiveNow_PeerBbbUnhealthy_ShowsBannerAndHidesItsMeetings` | Meet.Web.Tests | status `bbbHealthy=false` → banner, no X meetings | P Q-6 |
| `LiveNow_PageView_MakesNoPeerCall` | Meet.Web.Tests | GET `/` and 5× `?handler=Cards` → `FakePeerClient` recorded no call from the page (only the pull service's) | P-7.3, W-55 |
| `Cards_Handler_ReturnsBothRegionsOnly` | Meet.Web.Tests | response has `#live-now-banners` and `#live-now-grid`, no `<html>`, no layout | U-13.1 |
| `Cards_SignedOutFetch_Returns401` | Meet.Web.Tests | `X-Meet-Fetch: 1` without cookie → 401 | U-13.4 |
| `LiveNow_Page_HasNoRefreshTimingText` | Meet.Web.Tests | no "refresh", "seconds", "updated" text in the page | W-4, U-7.1.3 |
| `LiveNow_SearchNoMatchTemplate_IsRendered` | Meet.Web.Tests | `#live-now-nomatch[data-template]` = `No live meetings match "{query}".` and `hidden` | W-53, U Q-7 |
| `LiveNow_RegionsAreNotLiveRegions` | Meet.Web.Tests | no `aria-live` on `#live-now-grid`/`#live-now-banners` | U-11.2.2 |
| `Join_LocalOwner_RedirectsToModeratorJoinUrl` | Meet.Web.Tests | real stack, `FakeBbbServer` running meeting → 302 to `https://y.bbb.internal/bigbluebutton/api/join?…role=MODERATOR…`; no password asked | W-60, W-66 |
| `Join_RemoteOwner_RedirectsViaPeer` | Meet.Web.Tests | `FakePeerClient.GetJoinLinkAsync` → 302 to the returned URL; attempt sent = null | W-63, P-9.1 |
| `Join_NonOwnerRightPassword_RedirectsAsViewer` | Meet.Web.Tests | 302; role viewer | W-61 |
| `Join_NonOwnerWithoutPassword_OpensDialog` (canvas `roomPassword` = Open; `AccessCode`) | Meet.Web.Tests | PRG → GET renders dialog with `data-open-on-load`, `<h2>Join Maintenance planning`, meta `Owner: J. Park · on site Y · 9 people`, W-T41 hint, autofocus on `#room-pw` | W-61, U-9.4 |
| `Join_WrongPassword_ReopensDialogWithErrorAndEmptyField` (canvas `roomPassword` = Wrong password) | Meet.Web.Tests | W-T40 `role="alert"` in the dialog; `#room-pw` has no `value` | W-61 |
| `Join_Blocked_ShowsTooManyTries` | Meet.Web.Tests | 6th wrong try → W-T42 in the dialog | W-64, X-5 |
| `Join_MeetingEnded_RemovesCardAndShowsNotice` | Meet.Web.Tests | `NotFound` → W-T43 page notice, card absent although the stub cache still lists it | W-67, G5 |
| `Join_HostUnreachable_ShowsSiteCantBeReached` | Meet.Web.Tests | `FakePeerClient` timeout → W-T44 `Site X can't be reached right now…` | W-67 |
| `Join_CachedOwnerButHostSaysPasswordRequired_OpensDialog` | Meet.Web.Tests | P-9.5 | P-9.5 |
| `Join_CachedNonOwnerButHostSaysOwner_RedirectsAsModerator` | Meet.Web.Tests | P-9.5 second sentence | P-9.5 |
| `Join_UnknownHostSite_Returns400` | Meet.Web.Tests | `hostSite=z` → 400 | boundary |
| `Join_OverlongPassword_TreatedAsWrongWithoutCall` | Meet.Web.Tests | 129 chars → W-T40, no gateway/peer call | G10 |
| `Join_WithoutAntiforgery_Returns400` | Meet.Web.Tests | — | W-5 |
| `Join_FailedAttempt_RefreshDoesNotResubmit` | Meet.Web.Tests | failure answers 302 to `/` (PRG), TempData holds no password | G4 |
| `JoinOutcomeMapping_EveryCase_MapsAsTable` (theory) | Meet.Web.Tests | the § 5 table | W-60–W-67 |
| `LiveNow_AnyState_NoJoinUrlOrPasswordInHtmlOrLogs` | Meet.Web.Tests | across all cases above: no `bigbluebutton/api/join`, `checksum=` or the test password in any page body, TempData cookie value, audit row or captured log | G1, U-12.6, W-140 |
| `LiveNow_AllStates_PassHtmlAssert` (theory) | Meet.Web.Tests | U-15.1 for every state above (one `<h1>`, labels, ids unique incl. `room-pw-h`/`room-pw-meta`/`room-pw-hint`, no `style=`, no inline script) | U-15.1 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, dev fakes; start meetings through the dev BBB or after 14 exists):
- [ ] Cards match `Home.dc.html` at 1280 px and reflow to one column at 320 px without sideways scroll.
- [ ] Type in search: cards filter; a nonsense query shows the no-match line; wait 15 s: the filter stays applied
      and focus stays on a Join button that had focus.
- [ ] Keyboard: Tab to a non-owner Join, Enter → dialog, focus in Room password; Escape → dialog closes, focus back on
      that Join (U-9.2); a wrong password re-opens the dialog with the error and focus in the field.

Lab [lab, test; clients by infra] (Y first, then X; both sites up):
- [ ] `TP-W13-1` a Y client, a Z client and an X client each see the meetings of both sites in Live now.
- [ ] `TP-W13-2` an owner on a Y client joins an X-hosted meeting: lands in BBB X as moderator, same tab; leaving
      returns to `https://meet.bbb.internal/` (Live now at Y).
- [ ] `TP-W13-3` a non-owner: wrong password → W-T40; right password → viewer.
- [ ] `TP-W13-4` stop VM X (or its Meet): within ~45 s Y shows the banner and only Y meetings; start it again: the
      banner goes away by itself.
- [ ] The Join redirect is not blocked by the CSP in Chrome, Edge and Firefox (`TP-W06-2`).

## 7. Anti-patterns

- Don't call the peer, BBB or AD to render the page, the Cards handler or search (P-7.3); only Join calls out.
- Don't render, store, log or put in TempData a join URL or a room password (G1, W-140).
- Don't open BBB in a new tab or via `window.location` from script (W-66, G2).
- Don't decide the role on the home site: the cache only decides whether to ask for a password (W-62).
- Don't add any text about refresh timing (W-4) or an `aria-live` on the refreshed regions (U-11.2.2).
- Don't build card HTML in JavaScript or use `innerHTML` with user text (G7).
- Don't list a meeting from a stale or BBB-down site (P-13.3, P Q-6), or a BBB meeting with no room row (W-57; 09).
- Don't create a second Live now data path; extend `ILiveMeetingsProvider` (09) if something is missing.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Search by owner username for the other site's meetings (W-53): `PersonDto` has no `username` | no | Add `username` to `PersonDto` (additive, contracts § 8 "proposed", owner 09); until it ships, peer owners are searchable by display name only and local ones by both | PRP 09 / you |
| 2 | Order within the owner and non-owner groups (U Q-6) | no | Start time ascending, ties by name then id | you |
| 3 | Search with no match (U Q-7) | no | W-T32 in place of the grid; empty-state card unchanged when nothing runs | you |
| 4 | Dialog title: W-61 says "title = meeting name", canvas/U-9.4 say "Join {name}" | no | `Join {name}` (canvas wording; contains the name) | you |
| 5 | Message when the hosting site's BBB is down (P-19.2 gives a user text, the W-T catalogue none) | no | Proposed `This meeting's server isn't available right now. Try again in a moment.` | you |
| 6 | Message when the host says the user is not allowed (disabled in AD since sign-in) | no | Proposed `You can't join this meeting. Contact the helpdesk if this keeps happening.` | you |
| 7 | Banner when only BBB at the peer is down: U Q-16 says no Rooms banner, P Q-6 hides the meetings | no | Show the W-T33/W-T34 banner for every `UnavailableSites` entry (09 decides membership), so meetings never vanish without a reason | you |
| 8 | Behaviour without script (U Q-19) | no | Owner Join works (plain POST); non-owner Join posts and gets PRG with the dialog marked open, which needs script; the `<noscript>` banner explains | you |

## Contract gaps raised by this PRP

1. **Join redirect vs CSP `form-action`** — resolved by contracts X-20 (PRP 06 G1); this page is where it bites.
2. **Internal page types** `LiveNowViewModel`, `MeetingCardModel`, `SiteDownBannerModel`, `RoomPasswordDialogModel`,
   `JoinOutcomeMapping` (owner 13, internal; `JoinOutcomeMapping` reused by 14) — add to § 3.13.
3. **`JoinOutcome` cases.** contracts § 3.2 names `JoinOutcome` without its cases. This PRP needs at least: joined
   (URL, role), password required, wrong password, blocked (retry after), not found/ended, hosting site unreachable,
   hosting BBB unavailable, user not allowed. Write the cases into § 3.2 (owner 12). **Resolved:** contracts § 4.7
   now lists `JoinOutcome`'s cases (owner 12).
4. **Texts** for § 8 Q-5 and Q-6 are not in the W-T catalogue; add them (proposed ids W-T45, W-T46) to
   `web-app-spec.md` § 15 with `UiText` producers.
5. **W-61 vs U-9.4 dialog title** (§ 8 Q-4) — resolve in W-61's wording.
6. **U Q-16 vs P Q-6** on the Rooms banner when only BBB is down (§ 8 Q-7) — add an X- decision in § 1.
7. **U-13.6 vs W-67** for an ended meeting while the dialog is open: U-13.6 shows "This meeting has ended." in the
   dialog, W-67 closes it and shows W-T43 on the page. This PRP follows W-67 (higher authority); edit U-13.6.

## Deviations

Filled while building.
