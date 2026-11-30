---
id: 14-new-meeting
title: New meeting — form, Host on, load strip, cap, start dialog
status: ready
depends_on: [11-presentations, 12-cross-site-start-join-end, 13-rooms-live-now]
group: 4
milestone: v1
confidence: 6/10
---

# PRP 14 — New meeting — form, Host on, load strip, cap, start dialog

> **11** — `PresentationUpload`, `PresentationRules` (W-T59/W-T60), `Meet:Presentations:MaxBytes` (30 MiB); the
> upload is stored and handed to BBB by the starter, not by this page.
> **12** — `IMeetingStarter.StartAsync` → `StartOutcome` (cap re-check, routing plan, attempt loop, local or peer
> create, per-user serialisation, P-16, P-17.5), `StartMeetingInput`, `IMeetingGateway.JoinAsync` for **Join meeting**.
> **13** — Live now is where Cancel, Back to Live now and the no-script fallback land; `JoinOutcomeMapping`; card
> texts (`OwnersLine`, "on site Y", `People`). Through 13 → 07/09/08: `MeetPolicies.Organiser`, `MeetClaims`,
> `ILiveMeetingsProvider`, `ISiteStatusBoard`, `SiteRouter`, `LiveMeetingCap`, `LoadLevels`.

## 1. Goal

An organiser opens `/meetings/new` (canvas `NewRoom.dc.html`, Host on = option B of `SiteChoiceB.dc.html`) and sees
a two-column form: Meeting name, Room password, Other owners (AD search with chips), Presentation (optional, 30 MB)
on the left; Host on (Automatic or a site, with a live load strip), Mute people when they join (on) and Use a
waiting room (off) on the right. At the cap of 2 live meetings they see the cap panel with Join and Manage for
those meetings and Start is disabled. **Start meeting** opens the start dialog, which shows Starting, then one of
Ready, picked-site-now-full (asks before switching), No site, or Failed; Close or Cancel returns to the form with
every value still there. **Join meeting** sends the organiser to BBB as moderator in the same tab. Nothing here
decides routing or creates rooms: that is PRP 12; this PRP shows the inputs and the outcomes exactly.

**Definition of done**
- [ ] `Pages/Meetings/New.cshtml(.cs)` with handlers `OnGetAsync`, `OnGetLoadAsync`, `OnGetSearchOwnersAsync`,
      `OnPostStartAsync`, `OnPostJoinAsync` (contracts § 9); partials `_LoadStrip`, `_StartDialog`, `_CapNotice`,
      `_OwnerPicker`, `_NewMeetingStatus`; `wwwroot/js/new-meeting.js`, `wwwroot/js/owner-picker.js`.
- [ ] One `Meet.Web.Tests` case per canvas state: `atLimit`; `startState` Form / Starting / Ready / Site Y now full /
      Failed and the No site variant; `siteLoad` Normal / Site Y full / Site X not taking new meetings / Site X
      unavailable — each rendered from real status or a real `StartOutcome`.
- [ ] Host on option texts and disabled states match W-74/W-75 for every `SiteState`.
- [ ] Every `StartOutcome` case maps to its dialog state and texts (§ 5 table), with tests.
- [ ] Owner search: organisers only, from 3 characters, ≤ 20 results, self and chosen owners excluded (X-8).
- [ ] No room password is echoed in any HTML or JSON response, and no join URL leaves the server except as a 302.
- [ ] Non-organisers get 404 (contracts § 9).
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs the lab".

## 2. Why

- Starting a meeting is the organiser's whole job in Meet; the start dialog is where the two-site routing becomes
  visible without promising a site (U-8.4, W-80–W-82).
- Unblocks **23** (the feature list is complete for the bundle) and the README milestone "After 14" (Phase 2–3 gate
  in *Doc › Implementation Plan*).
- Design: *Doc › Web App › User flows › 2. Start a new meeting (organiser)*; *› Live meetings per organiser*;
  *› Routing and status sharing › Choosing a site for a new meeting*; canvas `NewRoom.dc.html`, `SiteChoiceB.dc.html`;
  rules W-40–W-43, W-70–W-75, W-80–W-88, W §9.3, U-7.4, U-8, U-9.5, U-11.1, U-11.3, X-8.

## 3. Scope

**In scope**
- The New meeting page, its five handlers, partials and two scripts; the Host on option and load-strip texts; the
  cap panel; the start dialog; the owner picker in "chips" mode; field-level validation display; the no-script
  fallback (U-14.3(3)); the request-size limit for this page.

**Explicitly out of scope** (owner)
- Routing, eligibility, cap re-check, attempt loop, hashing the room password, peer create, abandoned-create cleanup —
  **PRP 12** (`IMeetingStarter`). Level and load-ratio maths — **PRP 08** (`LoadLevels`, `SiteRouter`).
- Validation rules for name, password, owners — **PRP 02** (`MeetingInputRules`); file type/size/signature —
  **PRP 11** (`PresentationRules`). This PRP displays their `ValidationError`s.
- Host-side create, BBB parameters (`muteOnStart`, `guestPolicy`, `record=false`) — **PRP 10, 05**.
- Owner add/remove on a running meeting (picker in "post" mode) — **PRP 15** (extends `_OwnerPicker`).
- Site options A and C of the canvas — never built (W-73, U-1).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Sizing estimate and load test that set the thresholds (W Q-13, P Q-5) | you / test | Uses the configured defaults (120 people / 40 videos / 85 % / busy 60 %) |
| Virus-scanning policy for uploads (W Q-9) | you / security | Type, signature and size checks only (11) |
| Lab VMs X and Y with BBB, both Meets, certificates for the peer API | infra, security | Unit and integration tests with fakes; Level 3 waits |
| Lab AD with organiser users and other users to name as owners | infra | `FakeDirectory` / dev users |
| Confirm or trim the feature list (W Q-21) | you | Builds everything in W §8–§9 |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Form, Host on, cap | `web-app-spec.md` W-70–W-75 (§ 8.1, § 8.2), W-40–W-43 (§ 8.3); texts W-T50–W-T62 |
| Start dialog | W §9.3 table, W-80–W-88; texts W-T70–W-T79 |
| Routing semantics shown | `peer-and-routing.md` P-14.3 (state order), P-14.4, P-16.1–P-16.5, P-17.5, P-19.1 |
| UI | `ui-conventions.md` U-2.2 ("Meet – New meeting"), U-3.1 (main 1040 px), U-3.2 (back link), U-3.6 (380 px columns), U-6.5, U-7.4 (chips), U-8.1–U-8.5, U-9.1, U-9.2, U-9.5, U-11.1 (fields, file, checkboxes), U-11.1.1, U-11.1.2, U-11.3, U-12.6, U-13.2, U-14.3(3)–(5); Q-5, Q-13, Q-26 |
| Types, routes | `contracts.md` § 3.3 (`SiteView`, `SiteState`, `LoadLevels`, `SiteRouter`, `RoutePlan`, `HostChoice`, `LiveMeetingCap`, `IMeetingStarter`, `StartMeetingInput`, `StartOutcome`), § 3.9 (`PresentationUpload`, `PresentationRules`), § 4.3 (`SearchUsersAsync`), § 7 (`Meet:Meetings:MaxLiveMeetingsPerOrganiser`, `Meet:Presentations:MaxBytes`, `Meet:Directory:SearchMinChars`/`SearchMaxResults`), § 9 (`/meetings/new` handlers), X-8 |
| Design doc | `docs/architecture.html` › Web App › "User flows" › "2. Start a new meeting (organiser)" (incl. "When the meeting goes to the other site" and "Presentation (optional)"); › "Live meetings per organiser"; › "Routing and status sharing" › "Choosing a site for a new meeting" |
| Canvas | `design/meet-canvas/NewRoom.dc.html` (tweaks `atLimit`; `startState` Form/Starting/Ready/Site Y now full/Failed — "Site Y now full" becomes "No site" when site X is off; `siteLoad` Normal/Site Y full/Site X not taking new meetings/Site X unavailable; `renderVals()` gives every label), `SiteChoiceB.dc.html` |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` | Names and signatures |
| `src/Meet.Core/Routing/*` (08, 12) | Exact `StartMeetingInput`, `StartOutcome` cases, `RoutePlan`, `HostChoice` |
| `src/Meet.Core/Status/SiteView.cs`, `LoadLevels.cs`, `ISiteStatusBoard.cs` (08/09) | `State`, `LoadRatio`, `Status.Participants` |
| `src/Meet.Core/Meetings/MeetingInputRules.cs`, `ValidationError.cs` (02); `Presentations/PresentationRules.cs` (11) | Field names in `ValidationError.Field` and their texts |
| `src/Meet.Web/Pages/Index.cshtml(.cs)`, `JoinOutcomeMapping.cs`, `wwwroot/js/live-now.js` (13) | Join mapping, card texts, how a page uses `Meet.poller` |
| `src/Meet.Web/wwwroot/js/site.js` (06) | `Meet.dialogs`, `Meet.poller` (`refreshNow`), `Meet.postForm` |
| `design/meet-canvas/NewRoom.dc.html` lines 37–256 | Markup, wording, start-dialog structure |

### Library / API notes
- **ASP.NET Core 10.0.x Razor Pages**: handlers `OnGetLoadAsync` (`?handler=Load`), `OnGetSearchOwnersAsync`
  (`?handler=SearchOwners&q=…&exclude=…`), `OnPostStartAsync` (multipart), `OnPostJoinAsync`; `IFormFile`
  (`FileName`, `Length`, `OpenReadStream()`); `JsonResult` (System.Text.Json, camelCase by default for Razor Pages);
  `RequestSizeLimitAttribute`, `RequestFormLimitsAttribute` (`MultipartBodyLengthLimit`) added as page filters by an
  `AddPageApplicationModelConvention` in `ServiceRegistration`.
- **Browser** (floor Chrome/Edge 109, Firefox 115 ESR): `FormData(form)` + `formData.set(…)`, `fetch` with the
  antiforgery header (`Meet.postForm`), `<dialog>`, `AbortController`, `HTMLInputElement.files[0].size`,
  ARIA 1.2 combobox (`role="combobox"` on the `<input>`, `aria-controls`, `aria-expanded`, `aria-activedescendant`,
  `role="listbox"`/`"option"`).
- Air gap: nothing fetched except Meet's own handlers.

### Known gotchas
```
# CRITICAL G1 — A selected but DISABLED <option> is not submitted (HTML form data set skips disabled options). Per
#   U-8.5 the user's pick stays selected even when the poll disables it, so FormData would silently drop HostOn and
#   the server would see "nothing chosen". new-meeting.js always does formData.set("HostOn", select.value)
#   (select.value still returns the disabled selected option's value), and the server treats a missing HostOn as a
#   validation error — NEVER as Automatic (that would be the silent switch W-80 forbids).
# CRITICAL G2 — The join URL in StartOutcome.Ready never goes to the browser (U-12.6, P-9.4). The Start JSON carries
#   meetingId + hostSite only; "Join meeting" is a full-page POST to ?handler=Join, which asks IMeetingGateway.JoinAsync
#   (owner → moderator, no password) and answers 302 in the same tab. Drop Ready's JoinUrl on the floor; never log it.
# CRITICAL G3 — Kestrel's default MaxRequestBodySize is 30,000,000 bytes, below a 30 MiB file (31,457,280) plus the
#   other fields. Add RequestSizeLimit and RequestFormLimits(MultipartBodyLengthLimit) = MaxBytes + 1 MiB to THIS page
#   only (convention in ServiceRegistration, value from Meet:Presentations:MaxBytes). A too-large body answers 413:
#   the script shows W-T59 on the file field.
# G4 — One dialog, five states, unique ids. U-9.5 draws <h2 id="start-h"> in every state; five copies would duplicate
#   the id (HtmlAssert fails, aria-labelledby breaks). Render ONE <h2 id="start-h" tabindex="-1"> and one icon slot;
#   state bodies are sections toggled with `hidden`; JS sets the heading text and moves focus to it on every state
#   change (U-9.2(1)).
# G5 — Texts come from the server. The Start JSON carries the final title/body/button texts (UiText), so the script
#   only assigns textContent: no wording, plural or site name is composed in JS (X-9, U-12).
# G6 — Starting ignores Escape (U-9.2(3)): set dialog.dataset.noEscape = "1" while the request is in flight. Ready also
#   ignores Escape (§ 8 Q-6): closing it would invite a second Start and a second meeting.
# G7 — Keeping values (U-9.5.1, W-86): the fetch path never reloads, so the file input and the room password stay as
#   typed. The no-script fallback re-renders from the server: passwords and the file are NOT re-rendered (W-70,
#   browsers forbid setting a file input) — documented in § 8 Q-2.
# G8 — Room password field: autocomplete="new-password" (U-11.1). Never `value=`; Razor's password input never renders
#   one. The Ready dialog says "Set · tell people yourself", never the password.
# G9 — The load strip and options refresh every ~15 s (U-8.5) WITHOUT replacing the <select>: the poller swaps a hidden
#   data region and the cap region; new-meeting.js copies option text/disabled by value and leaves the selection.
# G10 — Owner search results race: a slow answer for "sle" must not overwrite results for "slee". Abort the previous
#   fetch (AbortController) and ignore any answer whose query no longer matches the input.
# G11 — Starts are serialised per user by 12 (P-17.5), but the button must also be disabled while a request is in
#   flight so a double click sends one request.
# G12 — The cap counts meetings CREATED by the user at both sites from the cache (W-40, P Q-11: stale peer → local
#   only). A creator who removed themselves as owner (W-94) still counts but has no Manage right: render Manage in
#   the cap list only when the user is still among the owners.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// USED (contracts § 3.3, § 4.3, § 4.7; exact shapes from the owning PRPs)
Task<StartOutcome> StartAsync(SignedInUser organiser, StartMeetingInput input, CancellationToken ct);   // 12
// StartMeetingInput (12): Name, plain RoomPassword, other owner ids, RoomSettings, HostChoice, PresentationUpload?
// StartOutcome (12): Ready(MeetingId, SiteId, string Name, IReadOnlyList<UserRef> Owners, Uri JoinUrl)
//   | AskSwitch(SiteId Picked, SiteId Other, SiteState PickedState) | NoSite(…per-site reasons) | Failed
//   | CapReached(IReadOnlyList<LiveMeeting>) | Invalid(IReadOnlyList<ValidationError>)
RoutePlan SiteRouter.Plan(HostChoice choice, SiteId home, IReadOnlyList<SiteView> sites);          // 08, pure
int LiveMeetingCap.CountFor(Guid creator, IEnumerable<LiveMeeting> meetings);                       // 08
bool LiveMeetingCap.IsReached(int count, int max);                                                  // 08
Task<IReadOnlyList<UserRef>> SearchUsersAsync(string text, int maxResults, CancellationToken ct);   // 04
Task<JoinOutcome> JoinAsync(SignedInUser user, SiteId host, MeetingId id, string? attempt, CancellationToken ct); // 12
// ISiteStatusBoard.All (home first), ILiveMeetingsProvider.GetAllAsync, MeetingOptions.MaxLiveMeetingsPerOrganiser,
// PresentationOptions.MaxBytes, DirectoryOptions.SearchMinChars / SearchMaxResults.
```

No new public type. Internal to `Meet.Web` (Contract gap 1): `Meet.Web.Pages.Meetings.NewMeetingViewModel`,
`HostOnOptionModel(string Value, string Text, bool Disabled, string? PredictedSiteLabel)`, `LoadRowModel(string
SiteName, string BarClasses, string Label)`, `CapNoticeModel`, `StartOutcomeResponse` (the JSON record below),
`StartOutcomePresenter` (pure: `StartOutcome` → `StartOutcomeResponse`), `HostOnPresenter` (pure: `SiteView`s +
`RoutePlan` → options and load rows).

### Start JSON (`StartOutcomeResponse`, camelCase, U-14.3(5))
```json
{ "state": "Ready | PickedSiteFull | NoSite | Failed | CapReached | Invalid",
  "title": "…", "text": "…",                       // final UiText strings (G5); absent for CapReached/Invalid
  "meetingId": "…", "hostSite": "y",               // Ready only (for the Join POST); never a URL (G2)
  "rows": { "meeting": "…", "runningOn": "site Y's server", "owners": "Sam Lee, Priya Nair", "roomPassword": "Set · tell people yourself" },
  "otherSite": "x", "switchLabel": "Start on site X",   // PickedSiteFull only
  "errors": [ { "field": "name|roomPassword|owners|presentation|hostOn", "message": "…" } ] }   // Invalid only
```

### Outcome → dialog (W §9.3, U-9.5, P-16.5)

| `StartOutcome` | Dialog state | Title / body | Buttons |
| --- | --- | --- | --- |
| (request in flight) | Starting | W-T70; steps `Site chosen` ✓, `Starting on {predicted site}'s server` (spinner, bold), `Opening the meeting` (ring); note W-T71; `aria-live="polite"` on the list | none; Escape ignored |
| `Ready` | Ready | W-T72; `<dl>` Meeting / Running on / Owners / Room password `Set · tell people yourself`; W-T73 | **Join meeting** (POST `?handler=Join`, 302 same tab), **Back to Live now** (`<a href="/">`) |
| `AskSwitch(picked, other, Full)` | Picked site now full | W-T74 / W-T75 | **Start on site {other}** (re-runs Start with Host on = other), **Cancel** |
| `AskSwitch(…, Unavailable or NotAccepting)` | same | W-84 variants: `Site {picked} is now unavailable` / `Site {picked} isn't taking new meetings`, body adjusted (§ 8 Q-3) | same |
| `NoSite` | No site | W-T76 / W-T77 (picked) or the Automatic variant (§ 8 Q-4) | **Try again**, **Close** |
| `Failed` | Failed | W-T78 / W-T79 | **Try again**, **Close** |
| network error / 5xx | Failed | W-T78 / proposed "didn't answer" text (§ 8 Q-5) | **Try again**, **Close** |
| `CapReached` | — (dialog closes) | cap panel appears (poll refreshed at once), Start disabled, focus to the panel | — |
| `Invalid` or 413 | — (dialog closes) | field errors (U-11.1.1), focus to the first invalid field | — |

### Host on and load strip (U-8, W-74, W-75)

| `SiteView.State` | Option text (`· your site` appended for home) | Disabled | Bar class | Bar width | Label |
| --- | --- | --- | --- | --- | --- |
| Light | `Site X · light` | no | `bar-fill--light` | `LoadRatio` to the nearest 5 % | `Light · {People(n)}` |
| Busy | `Site Y · busy` | no | `bar-fill--busy` | same | `Busy · {People(n)}` |
| Full | `Site Y · full` | yes | `bar-fill--full` | 100 % | `Full · {People(n)}` |
| NotAccepting | `Site X · not taking new meetings` | yes | `bar-fill--off` | real load (U Q-26) | `Not taking new meetings` |
| Unavailable | `Site X · unavailable` | yes | `bar-fill--off` | 0 % | `Unavailable` |

Automatic (value `auto`, first, selected by default): `plan = SiteRouter.Plan(HostChoice.Automatic, home, board.All)`;
first candidate = home → `Automatic (your site, {Y}, while it has room)`; first candidate another site →
`Automatic (site {X} right now)`; no candidate → `Automatic (no site has room right now)` (§ 8 Q-4). The option
carries `data-predicted-site="site Y"` for the Starting step text. Sites are listed in site-id order (canvas: X then
Y), § 8 Q-7. People `n` = `Status.Participants`. Width class `bar-fill--w{0..100}` from 06.

### Task list — in order
1. **EXTEND** `UiText` / `DisplayFormat` (02) where missing, W id in a comment: W-T50–W-T62, W-T70–W-T79, the W-84
   variants, level words (`light`/`busy`/`full`/`not taking new meetings`/`unavailable` and capitalised), option and
   Automatic texts (W-74, W-75), `Set · tell people yourself`, `{site}'s server`, the proposed texts of § 8 (Q-3, Q-4,
   Q-5, Q-8, Q-9). For "site X" / "your site, Y" use `SiteInfo.Id.Label` (02), or `SiteId.Label` where the value is a
   `SiteId` (Contract gap 5); no new helper.
2. **CREATE** `src/Meet.Web/Pages/Meetings/HostOnPresenter.cs` and `StartOutcomePresenter.cs` (internal, pure) with
   unit tests first: they hold every rule of the two tables above, so the Razor views and the JSON only print.
3. **CREATE** `src/Meet.Web/Pages/Meetings/NewMeetingViewModel.cs` (internal records listed above).
4. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` — inside `AddRazorPages`:
   `o.Conventions.AddPageApplicationModelConvention("/Meetings/New", m => { m.Filters.Add(new
   RequestSizeLimitAttribute(limit)); m.Filters.Add(new RequestFormLimitsAttribute { MultipartBodyLengthLimit = limit
   }); })` with `limit = Meet:Presentations:MaxBytes + 1 048 576` (G3).
5. **CREATE** `src/Meet.Web/Pages/Meetings/New.cshtml.cs` — `[Authorize(Policy = MeetPolicies.Organiser)]` (404 for
   others via 07). Constructor: `ISiteStatusBoard`, `ISiteDirectory`, `ILiveMeetingsProvider`, `IMeetingStarter`,
   `IMeetingGateway`, `IDirectoryService`, `IOptions<MeetingOptions>`, `IOptions<PresentationOptions>`,
   `IOptions<DirectoryOptions>`. Bound form properties (`[BindProperty]`): `Name`, `RoomPassword`, `OtherOwnerIds`
   (`List<Guid>`), `HostOn` (string), `MuteOnJoin` (default true), `WaitingRoom` (default false), `Presentation`
   (`IFormFile?`). Handlers (pseudocode below). `ViewData["Title"] = "New meeting"`, `Nav = "Rooms"` (U-3.3),
   `MainClass = "shell-main--form"`.
6. **CREATE** `src/Meet.Web/Pages/Meetings/New.cshtml` — order as canvas:
   page head (`<a href="/">Rooms</a>` back link, `<h1>New meeting</h1>`, lead W-T50, U-3.2); `<div id="cap-region"
   tabindex="-1">` with `_CapNotice` when at the cap; `<form id="new-meeting-form" method="post"
   enctype="multipart/form-data" asp-page-handler="Start" class="card form-card">` (keep native validation) with two
   columns (`.form-columns`, 380 px tracks, gap 24/40):
   - left: Meeting name (`<label>` wraps, `id="meeting-name"`, `name="Name"`, `required`, `aria-required="true"`,
     `maxlength="100"`); Room password (`id="room-password"`, `type="password"`, `required`, `aria-required`,
     `minlength="4"`, `maxlength="128"`, `autocomplete="new-password"`, `aria-describedby="room-pw-hint"`; hint W-T51
     below the field); `_OwnerPicker` (label `Other owners` + `Optional`, hint W-T52 between label and input,
     `data-search-url="/meetings/new?handler=SearchOwners"`); Presentation (`<label for="deck">Presentation
     <span class="field__optional">Optional</span></label>`, hint W-T53, `.file-drop` with `<input id="deck"
     name="Presentation" type="file" accept=".pdf,.docx,.pptx,.xlsx,.odt,.odp,.ods,.png,.jpg,.jpeg"
     aria-describedby="deck-hint" data-max-bytes="{MaxBytes}">`).
   - right: Host on (`<label>` wraps `<select id="host-on" name="HostOn">` built by `HostOnPresenter`; `<div
     id="load-strip-region">` with `_LoadStrip`; hint W-T55 13 px muted); `<fieldset class="plain"><legend>Meeting
     settings</legend>` two checkbox labels (`MuteOnJoin` checked by default; `WaitingRoom` with the description
     `A moderator lets each person in.` on a new line, U-11.1).
   - footer actions (border-top): `<button type="submit" id="start-button" class="btn btn--primary" [disabled at
     cap]>Start meeting</button>` then `<a class="btn btn--secondary" href="/">Cancel</a>` (U-6.2, U-6.5).
   After the form: `<p class="muted">` W-T56; `<div id="new-meeting-data" hidden>` with `_NewMeetingStatus`'s
   option data; `_StartDialog`; `@section Scripts` → `owner-picker.js`, `new-meeting.js` (`defer`).
7. **CREATE** partials in `src/Meet.Web/Pages/Meetings/`:
   - `_LoadStrip.cshtml` — `<div class="load-strip" role="group" aria-label="Current load at each site">`, one
     `.load-row` per `LoadRowModel` (site name 600; `<span class="bar" aria-hidden="true"><span class="bar-fill
     {classes}"></span></span>`; label). No inline width (06 G11).
   - `_NewMeetingStatus.cshtml` — the poll answer: `<div id="load-strip-region">…</div>`, `<div
     id="new-meeting-data">` (one `<span data-value data-text data-disabled data-predicted-site>` per option, the
     cap flag `data-at-cap`), `<div id="cap-region">…</div>`.
   - `_CapNotice.cshtml` — `_Notice` kind `BannerAction` (`role="alert"`, U-11.3) with W-T61 (`{n}` = the count) and
     W-T62, then `<ul class="cap-list">` rows: name (600), `on site {Y} · {People(n)}`, a Join POST form
     (`asp-page-handler="Join"`, button styled `.btn--link`, `aria-label="Join {name}"`) and, when still an owner
     (G12), `<a href="/meetings/{id}/manage" aria-label="Manage {name}">Manage</a>`.
   - `_OwnerPicker.cshtml` — model `OwnerPickerModel(string InputId, string SearchUrl, IReadOnlyList<UserRef>
     Selected)`: `<label for="owners">Other owners <span class="field__optional">Optional</span></label>`, `<span
     id="owners-hint">` W-T52, `<input id="owners" type="text" role="combobox" aria-autocomplete="list"
     aria-expanded="false" aria-controls="owners-listbox" aria-describedby="owners-hint" autocomplete="off"
     placeholder="Search by name or username" data-search-url="…" data-min-chars="3">`, `<ul id="owners-listbox"
     role="listbox" class="listbox" hidden aria-label="Matching people"></ul>`, `<span id="owners-status"
     class="visually-hidden" role="status"></span>`, `<div id="owners-chips" class="chips">` with one chip per
     selected owner (U-7.4: name + `<button type="button" class="chip__remove" aria-label="Remove {name}">` + hidden
     `<input type="hidden" name="OtherOwnerIds" value="{guid}">`).
   - `_StartDialog.cshtml` — `<dialog id="start-dialog" class="dialog" aria-labelledby="start-h">`; icon slot
     (`data-icon` ok/attention/spinner, `aria-hidden`); ONE `<h2 id="start-h" tabindex="-1">` (G4); sections
     `data-state="Starting|Ready|PickedSiteFull|NoSite|Failed"`, all `hidden`: Starting → `<ol class="steps"
     aria-live="polite">` three steps (texts from UiText; the middle one has `data-field="startingOn"`) + W-T71;
     Ready → `<dl class="kv">` with `data-field` dd's + W-T73 + `<form method="post" asp-page-handler="Join">`
     (hidden `meetingId`, `hostSite`; `<button type="submit" class="btn btn--primary">Join meeting</button>`) +
     `<a class="btn btn--secondary" href="/">Back to Live now</a>`; PickedSiteFull → `<p data-field="text">` +
     `<button type="button" data-action="switch" class="btn btn--primary">` + `<button type="button"
     data-action="close" class="btn btn--secondary">Cancel</button>`; NoSite / Failed → text + **Try again**
     (`data-action="retry"`) + **Close** (`data-action="close"`). Left-aligned action rows (U-6.5).
8. **CREATE** `src/Meet.Web/wwwroot/js/owner-picker.js` — generic for any `[role="combobox"][data-search-url]`
   (15 reuses it): debounce 250 ms; below `data-min-chars` hide the list; `fetch(url + "&q=" + encodeURIComponent(q)
   + "&exclude=" + ids)` with `X-Meet-Fetch` and an `AbortController` (G10); render `<li role="option" id="owners-opt-n"
   aria-selected="false">` with `textContent` = display name and a muted `textContent` username; ArrowDown/ArrowUp move
   `aria-activedescendant`, Enter or click adds a chip (dispatches `owner-picked` with `{id, displayName}`; in chips
   mode the script itself appends the chip and hidden input), Escape closes the list (a second Escape clears the
   input); `aria-expanded` mirrors the list; `owners-status` says `{n} results` / `No one found` / the 503 text
   (§ 8 Q-8); chip remove button removes the chip and returns focus to the input. 401 → `location.reload()`.
9. **CREATE** `src/Meet.Web/wwwroot/js/new-meeting.js` (pseudocode below).
10. **ADD** CSS to `site.css` (tokens only): `.form-card` (padding 28), `.form-columns`, `.cap-list`, `.listbox`
    (menu shadow `--meet-shadow-menu`, U-5.1), `.listbox [aria-selected="true"]`, `.steps` states, `.kv`, `.file-drop`
    if 06 did not.
11. **CREATE** tests (§ 6), with test-local stubs in `tests/Meet.Web.Tests/NewMeeting/`: `StubMeetingStarter`
    (scripted `StartOutcome`, records the `StartMeetingInput`), `FixedHostMetricsReader` (`IHostMetricsReader`).
12. **UPDATE** `docs/test-plan.md` — `TP-W14-1` … `TP-W14-5` (Level 3 list).

### Pseudocode for the non-obvious parts
```csharp
// New.OnGetAsync / OnGetLoadAsync share Build():
var user = MeetClaims.FromPrincipal(User);
var sites = _board.All;                                             // cached status (P-13.5), home first
var plan = SiteRouter.Plan(HostChoice.Automatic, _directory.Home.Id, sites);
var (options, rows) = HostOnPresenter.Present(sites, plan, home: _directory.Home.Id);
var live = await _live.GetAllAsync(ct);                              // cache only
var mine = live.Meetings.Where(m => m.Creator.ObjectGuid == user.User.ObjectGuid).ToList();
var atCap = LiveMeetingCap.IsReached(LiveMeetingCap.CountFor(user.User.ObjectGuid, live.Meetings), _meetings.MaxLiveMeetingsPerOrganiser);
// OnGetLoadAsync → Partial("_NewMeetingStatus", model)

// New.OnPostStartAsync
bool fetch = FetchRequest.IsFetch(Request);
var host = ParseHostOn(HostOn);                                      // "auto" → Automatic; known site id → Site(id); else error (G1)
var errors = new List<ValidationError>();
if (host is null) errors.Add(new("hostOn", UiText.ChooseWhereItRuns));          // proposed § 8 Q-9
var owners = (OtherOwnerIds ?? []).Distinct().Where(id => id != user.User.ObjectGuid).Take(50).ToList();  // boundary
if (errors.Count > 0) return Answer(StartOutcomeResponse.Invalid(errors));
var upload = Presentation is { Length: > 0 } f
    ? new PresentationUpload(f.FileName, f.Length, _ => Task.FromResult(f.OpenReadStream()))
    : null;
var outcome = await _starter.StartAsync(user, new StartMeetingInput(/* 12's shape: Name, RoomPassword, owners,
    new RoomSettings(MuteOnJoin, WaitingRoom), host, upload */), ct);
RoomPassword = null;                                                 // never kept, never echoed (G8)
var response = StartOutcomePresenter.Present(outcome, _directory, chosen: host);   // drops Ready.JoinUrl (G2)
return Answer(response);
// Answer: fetch → new JsonResult(response);
//         no script → Ready: StatusMessage.Set(Success, UiText.MeetingReadyNoScript(name)); Redirect("/") (U-14.3(3));
//                     CapReached/Invalid/others: re-render Page() with errors + a page notice (title + text),
//                     values kept except RoomPassword and Presentation (W-70, G7).

// New.OnGetSearchOwnersAsync(string? q, string? exclude)
q = q?.Trim();
if (q is null || q.Length < _dir.SearchMinChars) return new JsonResult(Array.Empty<object>());
if (q.Length > 64) return BadRequest();
var skip = ParseGuids(exclude, max: 20).Append(user.User.ObjectGuid).ToHashSet();
try { var found = await _directoryService.SearchUsersAsync(q, _dir.SearchMaxResults + skip.Count, ct);
      return new JsonResult(found.Where(u => !skip.Contains(u.ObjectGuid)).Take(_dir.SearchMaxResults)
          .Select(u => new { id = u.ObjectGuid, displayName = u.DisplayName, username = u.Username })); }   // X-8
catch (DirectoryUnavailableException) { return StatusCode(503, new { error = "directory-unavailable" }); }

// New.OnPostJoinAsync(Guid meetingId, string hostSite) — Ready dialog and cap rows
//   known site check (as 13) → _gateway.JoinAsync(user, host, id, attempt: null) → JoinOutcomeMapping (13):
//   Redirect → 302 same tab (G2); anything else → StatusMessage + Redirect("/") with the mapped text.
```

```js
// new-meeting.js
const form = document.getElementById("new-meeting-form");
const select = document.getElementById("host-on");
const start = document.getElementById("start-button");
const dialog = document.getElementById("start-dialog");
const heading = dialog.querySelector("#start-h");

form.addEventListener("submit", (e) => { e.preventDefault(); if (!clientChecks()) return; run(); });

function clientChecks() {                 // U-11.1.2: file size; native required/minlength via form.reportValidity()
  clearFieldErrors();
  const file = document.getElementById("deck").files[0];
  if (file && file.size > Number(document.getElementById("deck").dataset.maxBytes)) {
    showFieldError("deck", dataText("fileTooLarge")); return false;            // W-T59 text from a data attribute
  }
  return form.reportValidity();
}

async function run() {
  start.disabled = true;                                                     // G11
  show("Starting"); dialog.dataset.noEscape = "1";                           // G6
  setText("startingOn", predictedSiteLabel());                               // selected option or Automatic's data-predicted-site
  Meet.dialogs.open(dialog, start); heading.focus();
  const data = new FormData(form); data.set("HostOn", select.value);         // G1
  let r;
  try { r = await Meet.postForm(form, data); } catch { return showResult({ state: "Failed", title: dataText("failedTitle"), text: dataText("noAnswer") }); }
  if (r.status === 413) { close(); showFieldError("deck", dataText("fileTooLarge")); return; }   // G3
  if (!r.ok) return showResult({ state: "Failed", title: dataText("failedTitle"), text: dataText("noAnswer") });
  showResult(await r.json());
}

function showResult(o) {
  delete dialog.dataset.noEscape; start.disabled = isAtCap();
  switch (o.state) {
    case "Ready": fillReady(o); show("Ready"); dialog.dataset.noEscape = "1"; break;          // § 8 Q-6
    case "PickedSiteFull": fill(o); show("PickedSiteFull"); break;
    case "NoSite": case "Failed": fill(o); show(o.state); break;
    case "CapReached": close(); Meet.poller.refreshNow().then(() => document.getElementById("cap-region").focus()); return;
    case "Invalid": close(); o.errors.forEach((x) => showFieldError(fieldId(x.field), x.message)); focusFirstInvalid(); return;
  }
  heading.textContent = o.title; heading.focus();                            // U-9.2(1) — every state change
}
dialog.addEventListener("click", (e) => {
  const a = e.target.closest("[data-action]"); if (!a) return;
  if (a.dataset.action === "close") close();
  if (a.dataset.action === "retry") run();
  if (a.dataset.action === "switch") { select.value = currentResult.otherSite; run(); }   // re-run with that site picked
});
// close(): dialog.close() → 06 returns focus to the Start button; every field keeps its value (U-9.5.1).
// Poll: Meet.poller.start({ url: "/meetings/new?handler=Load", regions: ["load-strip-region", "new-meeting-data", "cap-region"],
//        onSwap: syncOptions })  — syncOptions copies text/disabled by value from #new-meeting-data, keeps select.value,
//        sets start.disabled from data-at-cap (G9).
// Field errors (U-11.1.1): <span id="{field}-error" class="field__error"> after the control, added to aria-describedby,
//        aria-invalid="true"; removed on the next run.
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | none new (page model uses existing services) |
| Razor Pages options | request-size convention for `/Meetings/New` in `ServiceRegistration` (G3) |
| Razor | `Pages/Meetings/New.cshtml(.cs)`, `_LoadStrip`, `_StartDialog`, `_CapNotice`, `_OwnerPicker`, `_NewMeetingStatus` |
| JS | `new-meeting.js`, `owner-picker.js` (generic; 15 reuses it with its own `data-search-url`) |
| Core text | `UiText`/`DisplayFormat` additions with W ids |
| Live now | Cancel, Back to Live now and the no-script Ready land on `/` (13); its `StatusMessage` slot (06) shows the fallback status |

## 6. Validation loop

Conforms to PRP 01. Page tests in `tests/Meet.Web.Tests/NewMeeting/`, `[Trait("Category","Integration")]`, signed in
with `SignInAsAsync(organiser, UserRoles.Organiser)`. Status-driven cases use the real `SiteStatusBoard`: local
status from `FakeBbbServer` (participants, video streams) + `FixedHostMetricsReader`, peer status from
`FakePeerClient`; run `ILocalSiteMonitor.CheckAsync` and one `PeerPuller` cycle before the request.
Outcome-mapping cases use `StubMeetingStarter`; two end-to-end cases use the real 12 stack.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `HostOnPresenter_EveryState_OptionTextAndDisabled` (theory over `SiteState` × home/not home) | Meet.Web.Tests | the Host on table | W-74, U-8.1 |
| `HostOnPresenter_AutomaticHomeFirst_SaysYourSite` | Meet.Web.Tests | `Automatic (your site, Y, while it has room)` | W-75 |
| `HostOnPresenter_AutomaticHomeFull_NamesOtherSite` | Meet.Web.Tests | `Automatic (site X right now)` | W-75 |
| `HostOnPresenter_NoEligibleSite_AutomaticSaysNoRoom` | Meet.Web.Tests | proposed text | § 8 Q-4 |
| `HostOnPresenter_LoadRows_WidthLevelAndPeople` | Meet.Web.Tests | Light 0.38 → `w40`; Full → `w100`; Unavailable → `w0`; NotAccepting keeps real width; `Busy · 84 people`; `1 person` | U-8.2, U Q-26 |
| `StartOutcomePresenter_EveryCase_MapsAsTable` (theory) | Meet.Web.Tests | state, title, text, buttons per the outcome table | W §9.3 |
| `StartOutcomePresenter_AskSwitchReasons_UseW84Titles` | Meet.Web.Tests | full / unavailable / not taking | W-84 |
| `StartOutcomePresenter_Ready_HasNoUrl` | Meet.Web.Tests | serialised JSON has no `http`, no `join` | G2 |
| `NewMeeting_NonOrganiser_Returns404` | Meet.Web.Tests | participant and admin-only users | contracts § 9, W-11 |
| `NewMeeting_Form_RendersCanvasFields` (canvas `startState` = Form) | Meet.Web.Tests | title `Meet – New meeting`; back link; `<h1>`; W-T50; labels, `Optional` on owners and presentation; hints linked by `aria-describedby` (`room-pw-hint`, `owners-hint`, `deck-hint`); `accept` list; mute checked, waiting room unchecked; Start + Cancel; W-T56; `HtmlAssert` | W-70, U-11.1 |
| `NewMeeting_SiteLoadNormal_OptionsAndStrip` (`siteLoad` = Normal) | Meet.Web.Tests | X light 52 people, Y busy 84 people; options `Automatic (your site, Y, while it has room)`, `Site X · light`, `Site Y · busy · your site`; none disabled | W-74, W-75 |
| `NewMeeting_SiteYFull_HomeOptionDisabledAndAutomaticNamesX` (`siteLoad` = Site Y full) | Meet.Web.Tests | `Site Y · full · your site` disabled; `Automatic (site X right now)`; `Full · 118 people`, `w100` | W-74, W-75 |
| `NewMeeting_SiteXNotTaking_OptionDisabled` (`siteLoad` = Site X not taking new meetings) | Meet.Web.Tests | `Site X · not taking new meetings` disabled; label `Not taking new meetings`; grey bar | W-74, P-15.2 |
| `NewMeeting_SiteXUnavailable_OptionDisabled` (`siteLoad` = Site X unavailable) | Meet.Web.Tests | peer stale → `Site X · unavailable` disabled; `Unavailable`; `w0` | W-74, P-13.3 |
| `NewMeeting_LoadStrip_IsGroupWithName` | Meet.Web.Tests | `role="group"`, `aria-label="Current load at each site"`, bars `aria-hidden` | U-8.2 |
| `NewMeeting_AtCap_ShowsPanelAndDisablesStart` (`atLimit`) | Meet.Web.Tests | 2 meetings created by the user (one local, one in the peer feed) → `role="alert"` W-T61 `You already have 2 live meetings`, W-T62, rows `on site Y · 14 people` with Join and Manage; Start `disabled` | W-40, W-41, U-11.3 |
| `NewMeeting_OwnerOfOthersMeetings_NotCountedForCap` | Meet.Web.Tests | named owner of 2 meetings created by someone else → no cap | W-40 |
| `NewMeeting_AdminAndOrganiser_NotExemptFromCap` | Meet.Web.Tests | — | W-43 |
| `NewMeeting_CapRowCreatorNoLongerOwner_HidesManage` | Meet.Web.Tests | — | G12 |
| `Load_Handler_ReturnsStripDataAndCapRegions` | Meet.Web.Tests | three region ids, no layout; option data per site | U-8.5 |
| `Load_SignedOutFetch_Returns401` | Meet.Web.Tests | — | U-13.4 |
| `Start_Ready_ReturnsReadyJsonWithRows` (`startState` = Ready) | Meet.Web.Tests | `StubMeetingStarter` Ready → `state: Ready`, title W-T72, rows (Meeting, `site Y's server`, owners, `Set · tell people yourself`), `meetingId`, `hostSite`, no URL | W §9.3, G2 |
| `Start_PickedSiteFull_ReturnsAskSwitch` (`startState` = Site Y now full) | Meet.Web.Tests | W-T74 `Site Y is now full`, W-T75, `switchLabel` `Start on site X` | W-80, P-16.2 |
| `Start_PickedSiteFullOtherOff_ReturnsNoSite` (Site Y now full + X off) | Meet.Web.Tests | W-T76, W-T77 with `isn't taking new meetings` / `is unavailable` | W §9.3 |
| `Start_Failed_ReturnsFailed` (`startState` = Failed) | Meet.Web.Tests | W-T78, W-T79 | W §9.3 |
| `Start_CapReachedMeanwhile_ReturnsCapReached` | Meet.Web.Tests | — | W-42 |
| `Start_Invalid_ReturnsFieldErrors` | Meet.Web.Tests | empty name → W-T57 on `name`; 3-char password → W-T58; field names map to input ids | W-70 |
| `Start_HostOnMissing_IsInvalidNotAutomatic` | Meet.Web.Tests | no `HostOn` field → error; `StubMeetingStarter` not called | G1, W-80 |
| `Start_UnknownHostSite_IsInvalid` | Meet.Web.Tests | `HostOn=z` → error | boundary |
| `Start_PassesInputToStarter` | Meet.Web.Tests | name, password, owners (self removed, duplicates removed), mute/waiting flags, `HostChoice.Site(x)`, presentation name and length reach `StartMeetingInput` | W-70–W-73 |
| `Start_PresentationOverLimit_Returns413` | Meet.Web.Tests | 30 MiB + 2 MiB body → 413; 30 MiB file accepted (G3) | U-11.1.2 |
| `Start_WithoutAntiforgery_Returns400` | Meet.Web.Tests | — | W-5 |
| `Start_NoScriptReady_RedirectsToLiveNowWithStatus` | Meet.Web.Tests | form POST without `X-Meet-Fetch` → 302 `/`; Live now shows the status | U-14.3(3) |
| `Start_NoScriptInvalid_ReRendersWithErrorsAndWithoutPassword` | Meet.Web.Tests | name kept; password input has no value; `aria-invalid` and `{field}-error` ids linked | W-70, U-11.1.1 |
| `Start_EndToEndLocal_CreatesRoomAndShowsInLiveNow` | Meet.Web.Tests | real starter, `FakeBbbServer` → Ready; Live now lists it as owner card | W-82 |
| `Start_EndToEndPickedPeerFails_AsksBeforeSwitch` | Meet.Web.Tests | real starter, X picked, `FakePeerClient` create 409 `site-full`, Y eligible → `PickedSiteFull`; nothing created at Y | W-80, P-16.2 |
| `Join_ReadyDialog_RedirectsAsModerator` | Meet.Web.Tests | POST `?handler=Join` → 302 `…role=MODERATOR…` | W §9.3 Ready |
| `StartDialog_Markup_HasAllStatesOneHeading` (`startState` = Starting) | Meet.Web.Tests | one `#start-h` `tabindex="-1"`; sections for the five states; Starting has W-T70 steps `Site chosen`, `Opening the meeting`, W-T71, `aria-live="polite"` | U-9.5, G4 |
| `SearchOwners_TwoChars_ReturnsEmptyWithoutDirectoryCall` | Meet.Web.Tests | `FakeDirectory` saw no search | X-8 |
| `SearchOwners_Results_Max20_ExcludeSelfAndChosen` | Meet.Web.Tests | 30 matches → 20; self and `exclude` ids absent | X-8, W-71 |
| `SearchOwners_DisabledAccounts_NotReturned` | Meet.Web.Tests | relies on 04's enabled-only search | W-71 |
| `SearchOwners_DirectoryDown_Returns503` | Meet.Web.Tests | — | § 8 Q-8 |
| `SearchOwners_NonOrganiser_Returns404` / `_SignedOutFetch_Returns401` | Meet.Web.Tests | — | contracts § 9 |
| `SearchOwners_QueryOver64_Returns400` | Meet.Web.Tests | — | boundary |
| `OwnerPicker_Markup_IsAria12Combobox` | Meet.Web.Tests | `role="combobox"`, `aria-controls` → existing listbox id, `aria-expanded="false"`, `aria-autocomplete="list"`; chips have `Remove {name}` | U-7.4, U Q-13 |
| `NewMeeting_AnyState_NoPasswordOrJoinUrlInResponses` | Meet.Web.Tests | across all cases: no test room password and no `bigbluebutton/api/join` in any HTML or JSON body, TempData cookie or captured log | U-12.6, W-140 |
| `NewMeeting_AllStates_PassHtmlAssert` (theory) | Meet.Web.Tests | U-15.1 | U-15.1 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (dev fakes, `slee`):
- [ ] The page matches `NewRoom.dc.html` at 1280 px; at 320 px the columns stack with no sideways scroll.
- [ ] Owner search: type `pn` (nothing), `pna` (results), arrows + Enter add a chip, the chip's remove button works,
      Escape closes the list — keyboard only.
- [ ] Start: Starting → Ready; **Join meeting** reaches the dev BBB page as moderator; **Back to Live now** shows the
      meeting as an owner card. Escape does nothing in Starting and Ready.
- [ ] A 31 MB file shows W-T59 before upload. Close after No site/Failed (force with config) keeps every value,
      including the password and the file.
- [ ] With 2 meetings running the cap panel appears and Start is disabled.

Lab [lab, test; VMs by infra, certificates by security] (Y first, then X):
- [ ] `TP-W14-1` organiser at Y starts on Automatic → runs on Y; Live now at X and Y lists it within ~15 s.
- [ ] `TP-W14-2` Host on = Site X → runs on X (cross-site create, P-17.2); Join lands in BBB X as moderator.
- [ ] `TP-W14-3` set `Meet:LoadLevels:FullAtParticipants` low at Y (config change through the repo scripts), fill Y:
      Host on shows `Site Y · full · your site` disabled and Automatic names X; Starting a meeting picked on Y after
      it filled shows "Site Y is now full" and asks.
- [ ] `TP-W14-4` stop VM X: within ~45 s `Site X · unavailable`; Automatic still works on Y; picked X is disabled.
- [ ] `TP-W14-5` a presentation of ~29 MB uploads and opens as the first slides (with PRP 22's L-10 result).

## 7. Anti-patterns

- Don't route, re-check eligibility or pick a fallback site in the page or the script; show `StartOutcome` (12 decides).
- Don't switch sites silently: a missing or disabled Host on value is an error, never Automatic (G1, W-80).
- Don't send the join URL, the room password or its hash to the browser in any form (G2, G8).
- Don't compose wording, plurals or site names in JavaScript (G5); don't use `innerHTML` with server or user text.
- Don't call AD, BBB or the peer from `OnGetAsync`/`OnGetLoadAsync` (status and Live now come from caches, P-13.5).
- Don't duplicate `MeetingInputRules` or `PresentationRules` with DataAnnotations; display their errors.
- Don't build options A or C of the site-choice canvas (W-73).
- Don't raise Kestrel's global body-size limit; only this page's (G3).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Start-dialog step labels: doc "room saved / starting on the chosen site's server / getting the join link" vs canvas (U Q-5, U C-1) | no | Canvas labels: `Site chosen`, `Starting on {site}'s server`, `Opening the meeting`; cosmetic, not streamed (U-9.5.2) | you |
| 2 | Keeping the file after a full reload (W-86 says the home Meet keeps the upload "for the life of the form post") | no | With script the browser keeps the file and resends it on Try again; after a no-script re-render the user re-selects the file (browsers cannot pre-fill a file input). Recorded, no server-side upload cache in v1 | you |
| 3 | Picked-site-now-full when the reason is not "full" (W-84) | no | Titles `Site {picked} is now unavailable` / `Site {picked} isn't taking new meetings`; body `Site {picked}, which you picked in Host on, {became unavailable | stopped taking new meetings} after you opened this form, so your meeting hasn't started yet. Site {other} has room.` | you |
| 4 | No site on Automatic (W-T77 is written for a picked site) and the Automatic option text when nothing is eligible | no | Body `No site can take a new meeting right now: {per-site reasons joined}. Nothing was created. Your details are kept; try again in a few minutes.`; option `Automatic (no site has room right now)` | you |
| 5 | Network error or no answer during Starting (the meeting may exist) | no | Failed state with `Meet didn't answer in time. Check Live now before trying again: the meeting may have started.` | you |
| 6 | Escape in the Ready state | no | Ignored (Join or Back to Live now only), so a second Start cannot follow by accident | you |
| 7 | Order of sites in Host on and the load strip | no | By site id (canvas: X then Y); Automatic first | you |
| 8 | Owner search when AD is unreachable | no | 503 → status text `Can't search for people right now. Try again in a moment.` | you |
| 9 | Host on missing or unknown at submit | no | Field error `Choose where the meeting runs.` | you |
| 10 | Site-wide defaults or locks for mute and waiting room | no | Settled by W Q-20 (`web-app-spec.md` § 17): not in v1; form defaults mute on, waiting room off | W Q-20 |
| 11 | No-script Ready status text | no | `Your meeting {name} is ready. Join it from Live now.` (success, `role="status"`) | you |

## Contract gaps raised by this PRP

1. **Internal page types** `NewMeetingViewModel`, `HostOnOptionModel`, `LoadRowModel`, `CapNoticeModel`,
   `OwnerPickerModel`, `StartOutcomeResponse`, `HostOnPresenter`, `StartOutcomePresenter` (owner 14, internal) — add
   to § 3.13.
2. **`StartOutcome.NoSite` reasons and `StartMeetingInput` fields** are described in prose in § 3.3. This PRP needs
   `NoSite` to carry per-site `SiteState` reasons and the picked site (or null for Automatic) to build W-T77; write the
   exact members into § 3.3 (owner 12).
3. **Owner search for Manage.** `_OwnerPicker`/`owner-picker.js` are generic (`data-search-url`), but contracts § 9
   gives `SearchOwners` only to `/meetings/new`, which is organisers-only, while any owner (not only organisers) may
   add owners on Manage (W-93). PRP 15 needs its own `SearchOwners` handler on `/meetings/{id}/manage`; add it to § 9.
4. **Proposed texts** of § 8 Q-3, Q-4, Q-5, Q-8, Q-9, Q-11 are not in the W-T catalogue; add ids to
   `web-app-spec.md` § 15.
5. **Short site label** (W-75 "your site, Y", "site X"). Resolved: use `SiteInfo.Id.Label` (PRP 02, `x` → `X`), or
   `SiteId.Label` where the value is a `SiteId`, as PRP 07 Contract gap 3 and PRP 13 do. No second helper.
6. **U-14.3(5) state names**: contracts and U list `Ready | PickedSiteFull | NoSite | Failed`; this page also returns
   `CapReached` and `Invalid` (W-42, W-70). Add them to U-14.3(5).
7. **Request-size limit** for `/meetings/new` (Kestrel default 30,000,000 bytes < 30 MiB) is not in contracts or
   D-100; record it beside `Meet:Presentations:MaxBytes` in § 7, and HAProxy (PRP 20) must not cap request bodies
   below it.

## Deviations

Filled while building.
