---
id: 15-manage-meeting
title: Manage meeting — who's in, owners, room password, end
status: ready
depends_on: [12-cross-site-start-join-end, 13-rooms-live-now, 14-new-meeting]
group: 3
milestone: v1
confidence: 7/10
---

# PRP 15 — Manage meeting — who's in, owners, room password, end

> `depends_on`: **12** gives `IMeetingGateway` (`JoinAsync`, `EndAsync`), `ManageOutcome<T>`, `MeetingEndpoints` and
> the peer-call/W-A30 patterns this PRP extends. **13** gives the Live now page this page returns to, the Manage link
> on owner cards, the status-notice mechanism it uses for W-T43 (W-67), and the `site.js` poller (U-13.1). **14**
> gives the `_OwnerPicker` partial and `owner-picker.js` this page reuses for "Add an owner". Through
> them: 10 (`IHostedMeetingService`, `HostedMeetingService`, `IRoomPasswordHasher`), 09 (peer client, `/internal`
> group, `PeerRequestContext`, `PeerPairFixture`), 07 (`MeetClaims.FromPrincipal`, sign-in), 06 (shell, design
> system, `HtmlAssert` host), 04 (`IDirectoryService.GetUserAsync`/`SearchUsersAsync`), 03 (`RoomStore`).

## 1. Goal

An owner opens `/meetings/{id}/manage` for a live meeting at either site and sees the canvas *Room* page: the header
with Join and End meeting for everyone, a Who's in the room list that updates by itself, the owners with add and
remove, the room settings with an inline Change for the room password, and the inline End confirmation. Every read and
change goes to the hosting site (locally through `IHostedMeetingService`, remotely through the peer API), which checks
the acting user against its own rows and AD and writes the audit once. Non-owners get 404.

**Definition of done**
- [ ] `IRoomStore.ReplaceOwnersAsync` and `SetPasswordHashAsync` exist and are implemented in `RoomStore`, each one
      transaction with its audit rows.
- [ ] `IHostedMeetingService`/`HostedMeetingService` have `ReplaceOwnersAsync`, `ChangeRoomPasswordAsync`,
      `GetParticipantsAsync`; `ManageResult<T>` exists in `src/Meet.Core/Meetings/`.
- [ ] `IMeetingGateway`/`MeetingGateway` and `IPeerClient`/`PeerClient` have the three matching methods; DTOs
      `ReplaceOwnersDto`, `OwnersDto`, `ChangeRoomPasswordDto`, `ParticipantDto`, `ParticipantsDto` exist and are in
      `PeerJsonContext`; `MeetingEndpoints` maps `PUT …/owners`, `PUT …/password`, `GET …/participants`.
- [ ] `Pages/Meetings/Manage` renders every state in § 6 for a local and a remote meeting, passes `HtmlAssert`, and
      returns 404 to non-owners.
- [ ] Owner changes are audited once per added/removed owner, at the host only; the room password change is audited
      without the password; nothing secret is logged (tests).
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations*.

## 2. Why

- Owners must be able to share the meeting, change the password if it leaks, and end it for everyone, without
  touching BBB's admin (*Doc › Web App › Rooms › Managing a live meeting*).
- Unblocks **23** (the full v1 feature list for the rehearsal) and completes the "Manage" leg of Live now (13).
- Rules: W-90–W-99, W-A11 (by owner), W-A12, W-A13, W-A14, W-T43, W-T82, W-T84, W-T85, W-T86, W-T97; P-10.1–P-10.4,
  P-20.1, P-20.3; U-3.2, U-3.6, U-6.3, U-9.3 (inline panel), U-9.3.2, U-12.7, U-12.8, U-13, U-14.2, U-15; U Q-3, Q-12;
  X-7, X-8; *Canvas › Room* (`changingPassword`; End confirm panel).

## 3. Scope

**In scope**
- Core: `ManageResult<T>`; `IRoomStore` members (extend 03); `IHostedMeetingService`/`HostedMeetingService` members
  (extend 10); `IMeetingGateway`/`MeetingGateway` members (extend 12); `IPeerClient` members (extend 09);
  `MeetingOptions.WhoIsInLimit` (extend 10); `MeetingParticipants.Owners` (extend 02, Contract gap 2); `UiText`
  additions.
- Data: `RoomStore.ReplaceOwnersAsync`, `SetPasswordHashAsync` (extend 03; no migration).
- Peer: five DTOs; three `PeerClient` methods; three host routes in `MeetingEndpoints` (extend 12).
- Web: `Pages/Meetings/Manage.cshtml(.cs)`, `_WhoIsIn.cshtml`, `wwwroot/js/manage.js`, CSS for this page.
- Tests and a `docs/test-plan.md` case.

**Explicitly out of scope** (and the PRP that owns it instead)
- Live now, the OWNER ribbon, the Manage link on cards, the room password dialog — **PRP 13**.
- The owner search combobox markup and `owner-picker.js` — **PRP 14** (`Meetings/_OwnerPicker.cshtml`); this page
  reuses it with its own `SearchOwners` handler (Contract gap 4).
- Join and end mechanics, `POST …/end`, abandoned creates — **PRP 12** (used here).
- Host-side create, join, the end routine B-27 and the owner-or-admin end check — **PRP 10**.
- Admin ending any meeting — **PRP 16**.
- Changing mute or waiting room (inside BBB only, W-96) and recording (never, W-85) — not built anywhere.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| AD users and groups, a DC on LDAPS 636 (owner lookups, search) | you (groups), System O AD team; lab AD: infra | `FakeDirectory` in tests |
| Peer certificates (remote manage) | security | `PeerPairFixture` with `TestCertificateAuthority` |
| Browser floor Chrome/Edge 109, Firefox 115 ESR (U-9.1, U-14.3) | XA, YA, ZA | Plain ES2020 already targets it |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` § 10 W-90–W-99; W-95 (removed owner keeps BBB role), W-101 (end), § 13 W-A11–W-A14, § 15 W-T43, W-T82, W-T84–W-T86, W-T97; § 17 Q-12 |
| Peer rules | `PRPs/ai_docs/peer-and-routing.md` P-10.1 (owners), P-10.2 (password), P-10.3 (end, PRP 12), P-10.4 (participants), P-3.2, P-4.4, P-20.1, P-20.3 |
| BBB | `PRPs/ai_docs/bbb-integration.md` B-21 (getMeetingInfo), § 6 (`BbbMeetingInfo.Attendees`), § 9 (BBB can't demote; doesn't know the site) |
| UI | `PRPs/ai_docs/ui-conventions.md` U-1 row "Manage meeting", U-3.2, U-3.6 (main/aside flex, who's-in grid 220 px), U-5.5 (48 px hero buttons, 32 px remove), U-6 (danger-outline, `.btn--link`), U-9.3 row "End meeting for everyone", U-9.3.2, U-11.1 (labels, autocomplete `new-password`), U-12.5, U-12.7, U-12.8, U-13.1–U-13.4, U-14.2, U-14.4, U-15, § 15 C-3, § 16 Q-3, Q-12, Q-13 |
| Seams and names | `PRPs/ai_docs/contracts.md` § 3.2, § 3.7 (`IRoomStore` extended by 15), § 4.2, § 4.6, § 4.7, § 4.8, § 7 `Meet:Meetings:WhoIsInLimit`, § 8 rows owned by 15, § 9 Manage row, X-7, X-8 |
| Design doc | `docs/architecture.html` › Web App › "Rooms" › "Managing a live meeting"; › "Peer API (sketch)" rows `PUT …/owners`, `PUT …/password`, `GET …/participants`; › "User flows" › "5. Leave or end a meeting" |
| Canvas | `design/meet-canvas/Room.dc.html` (markup + `renderVals()`: `changing`, `confirmingEnd`); state tweak `changingPassword`; the End confirm panel |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §§ 3.2, 4.2, 4.6–4.8, 8, 9 | Signatures |
| `src/Meet.Core/Meetings/HostedMeetingService.cs` (10, 11) | How 10 checks roles from rows/AD, builds `ActorRef`, writes audit, maps BBB results |
| `src/Meet.Core/Meetings/MeetingGateway.cs`, `ManageOutcome.cs` (12) | Local/remote split, W-A30 writing, outcome shapes |
| `src/Meet.Web/PeerApi/MeetingEndpoints.cs` (12) | Where the three routes go |
| `src/Meet.Data/Stores/RoomStore.cs` (03) | Transaction pattern used by `MarkStartedAsync`/`EndAsync` |
| `src/Meet.Core/Meetings/MeetingInputRules.cs` (02) | Room password and owner-count rules (W-70, W Q-8) |
| `src/Meet.Web/Pages/Index.cshtml(.cs)`, `wwwroot/js/site.js`, `live-now.js` (13, 06) | Status notice after redirect (W-T43), poller and `data-focus-key` restore |
| `src/Meet.Web/Pages/Meetings/_OwnerPicker.cshtml`, `wwwroot/js/owner-picker.js` (14) | Reuse for "Add an owner" |
| `src/Meet.Web/Pages/Shared/_Layout.cshtml`, `_Notice.cshtml`, `Icons/*`, `wwwroot/css/site.css` (06) | Shell, notice partial, tokens, button classes |
| `tests/Meet.Testing/**` | `MeetWebApplicationFactory.SignInAsAsync`, `HtmlAssert`, `PeerPairFixture`, `FakeBbbServer` (scripted `getMeetingInfo` attendees), `FakeDirectory` |

### Library / API notes (pinned by PRP 00)
| Package / API | Used for |
| --- | --- |
| ASP.NET Core Razor Pages 10.0.x: named handlers (`OnGetParticipantsAsync`, `OnPostAddOwnerAsync` …), `Partial("_WhoIsIn", model)`, `TempData`, `[BindProperty]` | Page |
| EF Core 10.0.x (`Meet.Data`): `Database.BeginTransactionAsync`, `ExecuteDeleteAsync` | Store methods |
| `Microsoft.AspNetCore.Identity.PasswordHasher<T>` via `IRoomPasswordHasher` (10, X-13) | Host hashes the new room password |
| Browser: `fetch`, `<template>`-free partial swap (U-13.1), `HTMLElement.hidden`, `focus()` | `manage.js` (ES2020, no framework) |
| Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x, AngleSharp 1.x | § 6 |

### Known gotchas
```
# CRITICAL G1: Ownership is decided by the HOST's rows (W-62, P-3.2). The page asks the host on every load
#   (GetParticipantsAsync, which after Contract gap 2 also returns the current owners) and returns 404 unless the
#   signed-in user is in that owner list. The host allows participants for owners OR admins (P-10.4), so an admin
#   who is not an owner gets data back — the PAGE must still 404 (W-90). Never decide from the Live now feed alone.
# CRITICAL G2: Replace-owners is "send the full new list" (P-10.1). Build it from the owner list returned by the
#   LATEST host read in the same request (call GetParticipantsAsync, then ReplaceOwnersAsync), never from the page
#   the user loaded minutes ago: otherwise an owner added by someone else meanwhile is silently removed. The host
#   additionally serialises owner/password mutations per meeting (SemaphoreSlim keyed by MeetingId, one container
#   per site, D-1), computes the diff inside the lock, and audits exactly that diff.
# CRITICAL G3: IHostedMeetingService's manage methods take only `Guid actor`, so the host cannot fill
#   ActorRef.ViaSite (P-20.1 "via site X"). This PRP adds a `SiteId? viaSite` parameter before the token
#   (Contract gap 1); the peer endpoints pass PeerRequestContext.CallingSite, the gateway passes null.
# CRITICAL G4: The new room password travels in the mTLS body (P-10.2) and is hashed only at the host. It must not be
#   logged by either side, kept in TempData/ModelState for re-display, echoed into the page (U-12.6), or appear in
#   ChangeRoomPasswordDto.ToString() (override PrintMembers). On a validation error the field re-renders EMPTY.
# CRITICAL G5: Remove-yourself (allowed, W-94): after Ok, the user is no longer an owner — redirect to Rooms with
#   "You're no longer an owner of {name}." (U Q-12). Rendering Manage again would 404 the user's own action.
# G6: Last owner: the remove button is hidden when one owner remains (U Q-12/U-14.4, brief), and the host still
#   refuses an empty list with LastOwner/409 last-owner (W-94, P-10.1). Test both layers.
# G7: Who's in comes from getMeetingInfo (B-21). A meeting that BBB no longer knows answers NotFound at the host
#   (→ ManageOutcome.Ended). The poll handler then stores W-T43 in the status notice and answers 404; manage.js
#   navigates to "/" (W-99). The handler NEVER redirects a fetch (a redirect would swap the Rooms page into the
#   who's-in box).
# G8: Sort order (W-92, X-7): moderators first, then by name with StringComparer.InvariantCultureIgnoreCase; show the
#   first Meet:Meetings:WhoIsInLimit (20), then "And {n} more.". Duplicate names (two tabs) are shown as BBB lists
#   them. No site of origin (BBB doesn't know it, B § 9).
# G9: The poller swaps only the who's-in region (U-13.1). The inline End panel and the inline password form live
#   OUTSIDE it, so a refresh never closes them or eats typed text (U-13.6). No live region on the refreshed list
#   (U-11.2.2).
# G10: Owner search on Manage needs its own handler: the New meeting page's SearchOwners is organiser-only (PRP 14),
#   but owners need not be organisers (W-14). Manage's handler requires the user to be an owner of THIS meeting by
#   local rows or the fresh feed (cheap; the add itself is checked by the host) and excludes current owners (X-8).
# G11: The header's "{n} people" and W-T82's "All {n} people" use the participant count from the same
#   getMeetingInfo answer, so the two numbers agree on the page.
# G12: Every POST handler re-checks ownership through the host call it makes (the host refuses non-owners with
#   NotOwner → NotAllowed); the page never trusts a hidden field for anything but the target owner id.
# G13: W-3 (web-app-spec, higher authority) says the tab title is "Meet – Manage meeting"; U-2.2 says
#   "Meet – <meeting name>". Use W-3's text (canvas <title> agrees).
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ---------- Meet.Core.Persistence.IRoomStore (EXTEND, owner 03; contracts § 4.2 rows marked 15) ----------
Task<OwnerChange?> ReplaceOwnersAsync(MeetingId id, IReadOnlyList<UserRef> owners, IReadOnlyList<AuditEntry> audit, CancellationToken cancellationToken);
//   one transaction: delete RoomOwners rows not in `owners`, insert new ones (AddedUtc = audit time), keep AddedUtc of kept rows,
//   insert every audit row; returns (Added, Removed, Current) with Current ordered creator-first then AddedUtc; null = no room
Task<bool> SetPasswordHashAsync(MeetingId id, string hash, AuditEntry changed, CancellationToken cancellationToken);
//   one transaction: update Rooms.RoomPasswordHash + insert the W-A14 row; false = no room

// ---------- Meet.Core.Meetings (CREATE) — host-side result, contracts § 4.6 ----------
public abstract record ManageResult<T>
{
    public sealed record Ok(T Value) : ManageResult<T>;
    public sealed record NotFound : ManageResult<T>;
    public sealed record NotOwner : ManageResult<T>;
    public sealed record NotAllowed : ManageResult<T>;           // owner-or-admin check failed (participants)
    public sealed record LastOwner : ManageResult<T>;
    public sealed record Invalid(IReadOnlyList<ValidationError> Errors) : ManageResult<T>;
    public sealed record BbbUnavailable : ManageResult<T>;
}

// ---------- IHostedMeetingService (EXTEND, owner 10; + viaSite per Contract gap 1) ----------
Task<ManageResult<OwnerChange>> ReplaceOwnersAsync(MeetingId id, Guid actor, IReadOnlyList<Guid> ownerIds, SiteId? viaSite, CancellationToken cancellationToken);
Task<ManageResult<bool>> ChangeRoomPasswordAsync(MeetingId id, Guid actor, string newPassword, SiteId? viaSite, CancellationToken cancellationToken);
Task<ManageResult<MeetingParticipants>> GetParticipantsAsync(MeetingId id, Guid actor, SiteId? viaSite, CancellationToken cancellationToken);   // viaSite unused (no audit); kept for one rule, contracts § 4.6

// ---------- IMeetingGateway (EXTEND, owner 12) ----------
Task<ManageOutcome<OwnerChange>> ReplaceOwnersAsync(SignedInUser user, SiteId host, MeetingId id, IReadOnlyList<Guid> ownerIds, CancellationToken cancellationToken);
Task<ManageOutcome<bool>> ChangeRoomPasswordAsync(SignedInUser user, SiteId host, MeetingId id, string newPassword, CancellationToken cancellationToken);
Task<ManageOutcome<MeetingParticipants>> GetParticipantsAsync(SignedInUser user, SiteId host, MeetingId id, CancellationToken cancellationToken);

// ---------- IPeerClient (EXTEND, owner 09) ----------
Task<PeerResult<IReadOnlyList<UserRef>>> ReplaceOwnersAsync(SiteId peer, Guid actor, MeetingId id, IReadOnlyList<Guid> ownerIds, CancellationToken cancellationToken);
Task<PeerResult<bool>> ChangeRoomPasswordAsync(SiteId peer, Guid actor, MeetingId id, string newPassword, CancellationToken cancellationToken);
Task<PeerResult<MeetingParticipants>> GetParticipantsAsync(SiteId peer, Guid actor, MeetingId id, CancellationToken cancellationToken);

// ---------- Meet.Core.Meetings.MeetingParticipants (EXTEND, owner 02; Contract gap 2) ----------
// MeetingParticipants(MeetingId Id, IReadOnlyList<Participant> People, RoomSettings StartedSettings, IReadOnlyList<UserRef> Owners)

// ---------- Meet.Core.Options.MeetingOptions (EXTEND, owner 10) ----------
public int WhoIsInLimit { get; set; } = 20;                     // Meet:Meetings:WhoIsInLimit (X-7); validated 1–200

// ---------- Meet.Peer.Contracts (CREATE; contracts § 8) ----------
public sealed record ReplaceOwnersDto(IReadOnlyList<Guid> OwnerIds);
public sealed record OwnersDto(IReadOnlyList<PersonDto> Owners);
public sealed record ChangeRoomPasswordDto(string NewPassword);                 // PrintMembers redacts NewPassword (G4)
public sealed record ParticipantDto(string FullName, string Role);              // "moderator" | "viewer"
public sealed record ParticipantsDto(Guid MeetingId, IReadOnlyList<ParticipantDto> Participants,
    RoomSettingsDto StartedSettings, IReadOnlyList<PersonDto> Owners);          // `owners` additive (Contract gap 2)

// ---------- Web ----------
// src/Meet.Web/Pages/Meetings/Manage.cshtml(.cs): public sealed class ManageModel : PageModel
//   route "/meetings/{id:guid}/manage" (folder route + @page "{id:guid}/manage" under Pages/Meetings, X-4 lowercase)
//   OnGetAsync, OnGetParticipantsAsync, OnGetSearchOwnersAsync(q), OnPostJoinAsync, OnPostEndAsync,
//   OnPostAddOwnerAsync(Guid ownerId), OnPostRemoveOwnerAsync(Guid ownerId), OnPostPasswordAsync
// src/Meet.Web/Pages/Meetings/_WhoIsIn.cshtml (model: internal sealed record WhoIsInView(IReadOnlyList<Participant> Shown, int More))
// src/Meet.Web/Pages/Meetings/WhoIsInList.cs: internal static class — Order(people, limit) → WhoIsInView (G8)
// src/Meet.Web/wwwroot/js/manage.js
```

### Task list — in order
1. **MODIFY** `src/Meet.Core/Meetings/MeetingParticipants.cs` (02) — add `Owners` (Contract gap 2); fix PRP 02's
   tests that construct it. **MODIFY** `src/Meet.Core/Options/MeetingOptions.cs` (10) — `WhoIsInLimit` + validation.
   Update `contracts.md` § 3.2 and § 3.11 "Extended by 15".
2. **MODIFY** `src/Meet.Core/Persistence/IRoomStore.cs` and `src/Meet.Data/Stores/RoomStore.cs` — the two methods
   (one `BeginTransactionAsync` each, as `EndAsync` does). No migration: columns exist (contracts § 6).
3. **CREATE** `src/Meet.Core/Meetings/ManageResult.cs`; add its row to `contracts.md` § 3.2 (Contract gap 3).
4. **MODIFY** `src/Meet.Core/Meetings/IHostedMeetingService.cs`, `HostedMeetingService.cs` — the three methods
   (pseudocode below), the per-meeting mutation lock, and `viaSite` (Contract gap 1).
5. **CREATE** the five DTOs in `src/Meet.Peer/Contracts/`; **MODIFY** `PeerJsonContext.cs`, `PeerRoutes.cs`
   (`Owners`, `Password`, `Participants` routes).
6. **MODIFY** `src/Meet.Core/Peers/IPeerClient.cs`, `src/Meet.Peer/PeerClient.cs` — the three methods: PUT/PUT/GET,
   `OtherTimeoutSeconds` (10), no retry (P-4.6), map `OwnersDto`/`ParticipantsDto` to Core with 09's `PersonDto`
   mapping, roles `"moderator"`/`"viewer"` ↔ `JoinRole`; unknown role → `InvalidResponse`.
7. **MODIFY** `src/Meet.Web/PeerApi/MeetingEndpoints.cs` — the three host routes (pseudocode below).
8. **MODIFY** `src/Meet.Core/Meetings/IMeetingGateway.cs`, `MeetingGateway.cs` — the three methods; mapping table
   below; W-A30 on transport/5xx with call names `Owners`, `Room password`, `Participants` (P-20.3).
9. **MODIFY** `src/Meet.Core/Text/UiText.cs` — add, only if missing: W-A12/W-A13 details `{meeting}: {name}`, W-A14
   `{meeting}`, with the "via site X" suffix PRP 10 uses (P-20.1); `NoLongerOwner(string meeting)` = `You're no longer
   an owner of {name}.` (`// U Q-12, no W-T id` — Contract gap 5); `ManageStartedLine(time, site, people)` =
   `Started {HH:mm} · running on site {site}'s server · {n} people` (W-91) if 13 did not add an equivalent.
10. **CREATE** `src/Meet.Web/Pages/Meetings/WhoIsInList.cs`, `_WhoIsIn.cshtml`, `Manage.cshtml`, `Manage.cshtml.cs`
    (page structure below). Reuse `_Notice`, icon partials, `_OwnerPicker` (14) for Add an owner.
11. **CREATE** `src/Meet.Web/wwwroot/js/manage.js` — (a) poll `?handler=Participants` every 15 s through `site.js`'s
    poller (U-13.2/U-13.3; pause when hidden); on 404 → `location.assign("/")` (G7); (b) `data-toggle="end-confirm"`
    shows the inline panel, focuses "Keep it running"; Keep/Escape hides it and focuses "End meeting for everyone"
    (U-9.3.2); (c) `data-toggle="change-room-pw"` shows the inline form (`Change` hidden while open, as the canvas
    `notChanging`), focuses the input; Cancel/Escape hides it, clears the input, returns focus to Change;
    (d) owner picker: initialise `owner-picker.js` in "post" mode → submit the `AddOwner` form with the chosen id.
12. **MODIFY** `src/Meet.Web/wwwroot/css/site.css` — classes for the hero row (48 px buttons), who's-in grid
    (`repeat(auto-fit, minmax(min(220px, 100%), 1fr))`), main/aside flex (`999 1 560px` / `1 1 280px`), inline
    danger panel (`--meet-danger-bg`, `--meet-danger-panel-border`, radius 6, padding 16), inline form on
    `--meet-surface-subtle`. Tokens only; no hex outside `:root` (U-5).
13. **CREATE** tests (§ 6); **UPDATE** `docs/test-plan.md` — "Manage a meeting at the other site: add an owner, the
    new owner joins as moderator from the other site; change the room password, an old-password join fails; End
    for everyone" (lab, cross-site).

### Pseudocode for the non-obvious parts
```csharp
// HostedMeetingService.ReplaceOwnersAsync(id, actor, ownerIds, viaSite, ct)
await using var _ = await _mutations.LockAsync(id, ct);                  // G2: per-meeting SemaphoreSlim
var room = await _rooms.FindAsync(id, ct);
if (room is null) return new ManageResult<OwnerChange>.NotFound();
if (!room.IsOwner(actor)) return new ManageResult<OwnerChange>.NotOwner();               // host rows only (P-10.1)
var wanted = ownerIds.Distinct().ToList();
if (wanted.Count == 0) return new ManageResult<OwnerChange>.LastOwner();                // W-94
if (MeetingInputRules.<owner-count rule>(wanted.Count) is { Count: > 0 } errs) return new ...Invalid(errs);   // ≤ 20 (W Q-8)
var kept = room.Owners.Where(o => wanted.Contains(o.ObjectGuid)).ToList();
var added = new List<UserRef>();
foreach (var g in wanted.Except(room.Owners.Select(o => o.ObjectGuid)))                 // only NEW ids are looked up (§ 8 Q4)
{
    var u = await _directory.GetUserAsync(g, ct);                                       // DirectoryUnavailableException propagates
    if (u is null || !u.Enabled) return new ...Invalid([new ValidationError("owners", <W-? see § 8 Q5>)]);
    added.Add(u.User);
}
var removed = room.Owners.Where(o => !wanted.Contains(o.ObjectGuid)).ToList();
if (added.Count == 0 && removed.Count == 0) return new ...Ok(new OwnerChange([], [], room.Owners));   // no-op, no audit
var actorRef = new ActorRef(await ActorUserAsync(actor, room, ct), viaSite);           // UserRef from rows, else AD
var now = _time.GetUtcNow().UtcDateTime;
var audit = added.Select(a => Entry(now, OwnerAdded, room, UiText.OwnerChangedDetails(room.Name, a.DisplayName, viaSite)))
    .Concat(removed.Select(r => Entry(now, OwnerRemoved, room, UiText.OwnerChangedDetails(room.Name, r.DisplayName, viaSite)))).ToList();
var change = await _rooms.ReplaceOwnersAsync(id, kept.Concat(added).ToList(), audit, ct);
return change is null ? new ...NotFound() : new ...Ok(change);

// HostedMeetingService.ChangeRoomPasswordAsync(id, actor, newPassword, viaSite, ct)
// lock(id) → FindAsync → NotFound | !IsOwner → NotOwner → MeetingInputRules password rule (4–128) → Invalid
// → hash = _hasher.Hash(newPassword) → SetPasswordHashAsync(id, hash, Entry(RoomPasswordChanged, details W-A14), ct)
// → false → NotFound | true → Ok(true). The attempt limiter is not reset (blocked users stay blocked for their 5 min).

// HostedMeetingService.GetParticipantsAsync(id, actor, viaSite, ct)
// room = FindAsync → NotFound
// allowed = room.IsOwner(actor) || (await _directory.GetUserAsync(actor, ct))?.Roles.HasFlag(UserRoles.Admin) == true  (P-10.4)
// !allowed → NotAllowed
// info = await _bbb.GetMeetingInfoAsync(id, ct):
//   Success s → if s.Summary.HasBeenForciblyEnded || s.Summary.EndTime != 0 → NotFound   (B-21 "ended")
//               else Ok(new MeetingParticipants(id, s.Attendees.Select(a => new Participant(a.FullName, a.Role)).ToList(),
//                                                room.Settings, room.Owners))
//   ApiError("notFound") → NotFound;  Unavailable → BbbUnavailable

// MeetingEndpoints (extend 12) — inside the /internal group (mTLS + PeerCallerFilter)
group.MapPut("/meetings/{id:guid}/owners", async (Guid id, ReplaceOwnersDto body, PeerRequestContext peer, IHostedMeetingService hosted, CancellationToken ct) =>
    await hosted.ReplaceOwnersAsync(new MeetingId(id), peer.ActingUser!.User.ObjectGuid, body.OwnerIds ?? [], peer.CallingSite, ct) switch
    {
        ManageResult<OwnerChange>.Ok ok   => Results.Json(new OwnersDto(ok.Value.Current.Select(PersonDto.From).ToList()), PeerJsonContext.Default.OwnersDto),
        ManageResult<OwnerChange>.NotFound => PeerProblem.NotFound(PeerErrorCodes.MeetingNotFound),
        ManageResult<OwnerChange>.NotOwner => PeerProblem.Forbidden(PeerErrorCodes.NotOwner),
        ManageResult<OwnerChange>.LastOwner => PeerProblem.Conflict(PeerErrorCodes.LastOwner),
        ManageResult<OwnerChange>.Invalid i => PeerProblem.InvalidRequest(i.Errors),
        _ => PeerProblem.Unavailable(PeerErrorCodes.BbbUnavailable),
    });
// PUT …/password → Ok 204 | NotFound 404 | NotOwner 403 not-owner | Invalid 400. Never log the body.
// GET …/participants → Ok 200 ParticipantsDto | NotFound 404 | NotAllowed 403 not-owner | BbbUnavailable 503 bbb-unavailable.
// DirectoryUnavailableException → 503 directory-unavailable through PRP 09's mapping.

// MeetingGateway mapping (local ManageResult → ManageOutcome; remote PeerResult → ManageOutcome)
// local:  Ok → Ok | NotFound → Ended | NotOwner/NotAllowed → NotAllowed | LastOwner → LastOwner | Invalid → Invalid
//         | BbbUnavailable → Unavailable(home) ; DirectoryUnavailableException → Unavailable(home)
// remote: Success → Ok (owners: new OwnerChange([], [], current) — the host audited the diff; pages use Current)
//         | 404 → Ended | 403 → NotAllowed | 409 last-owner → LastOwner | 400 → Invalid([]) | 5xx/transport → Unavailable(host) + W-A30

// ManageModel.OnGetAsync(Guid id)
var me = MeetClaims.FromPrincipal(User);
var host = await ResolveHostAsync(id);              // local room row → home; else fresh feed (ILiveMeetingsProvider.GetAllAsync) → its HostSite; else null
if (host is null) return NotFound();
var r = await _gateway.GetParticipantsAsync(me, host.Value, mid, ct);
switch (r)
{
    case ManageOutcome<MeetingParticipants>.Ok ok when ok.Value.Owners.Any(o => o.ObjectGuid == me.User.ObjectGuid):
        Fill(ok.Value, host.Value); return Page();                          // G1
    case ManageOutcome<MeetingParticipants>.Ended:
        SetStatus(UiText.MeetingGone /* W-T43 */); return RedirectToPage("/Index");   // W-99
    case ManageOutcome<MeetingParticipants>.Unavailable u:
        SetStatus(UiText.SiteUnreachable(u.Site) /* W-T44 */); return RedirectToPage("/Index");
    default: return NotFound();                                             // not an owner (incl. admins), W-90
}
// Name and StartedUtc: local Room, or the feed's LiveMeeting. People: ok.Value.People.Count (G11).

// OnPostAddOwnerAsync(Guid ownerId) / OnPostRemoveOwnerAsync(Guid ownerId)  (G2)
// fresh = GetParticipantsAsync → must be Ok and include me, else same handling as GET
// list = fresh.Owners.Select(o => o.ObjectGuid) (+ ownerId | − ownerId)
// r = ReplaceOwnersAsync(me, host, id, list):
//   Ok → if !r.Current.Contains(me) → SetStatus(UiText.NoLongerOwner(name)); Redirect "/" (G5)  else Redirect to GET (PRG)
//   LastOwner → re-render with W-T84 as an attention notice in the Owners section
//   Invalid → re-render; the search field shows "Choose a person from the search results." (fixed label, X-9)
//   Unavailable(site) → re-render with W-T97 (remote) / W-T44 (local), nothing changed
//   Ended → W-T43 → "/" ; NotAllowed → NotFound()

// OnPostPasswordAsync([BindProperty] NewRoomPassword)
// MeetingInputRules password rule at home first (W-143) → error: re-render with the inline form open
//   (data-open-on-load), field error W-T58, aria-invalid, input EMPTY (G4)
// gateway.ChangeRoomPasswordAsync → Ok → PRG to GET | Invalid → as above | Unavailable → W-T97/W-T44 | Ended → "/" with W-T43
// ModelState.Remove(nameof(NewRoomPassword)) before any re-render so the value is never echoed

// OnPostEndAsync → gateway.EndAsync(me, host, id) (12) → Ended → Redirect "/" (W-98)
//   | Unavailable → re-render with W-T97/W-T44 | NotAllowed → NotFound()
// OnPostJoinAsync → gateway.JoinAsync(me, host, id, null) → Redirect(url) → return Redirect(url.ToString()) (302, same tab, W-66)
//   | PasswordRequired (no longer an owner) → Redirect "/" | Ended → "/" with W-T43 | Unavailable → re-render W-T44
// OnGetParticipantsAsync → Ok & owner → Partial("_WhoIsIn", WhoIsInList.Order(p.People, _options.WhoIsInLimit))
//   | Ended → SetStatus(W-T43); return NotFound()  (G7) | Unavailable → StatusCode(503) (poller keeps old content, U-13.3)
//   | otherwise NotFound()
// OnGetSearchOwnersAsync(string q) → owner by local rows or fresh feed (G10), q.Length ≥ 3 (X-8), SearchUsersAsync(q, 20)
//   minus current owners → JSON [{id, displayName, username}] in the shape PRP 14's picker expects
```

```html
<!-- Manage.cshtml structure (tokens and classes per U-3, U-6, U-7.7, U-9.3; texts from UiText or fixed labels) -->
<div class="page-head"> <a asp-page="/Index">Rooms</a> <h1>@Model.Name</h1> <p class="lead">You're an owner of this meeting</p> </div>
<div class="manage">
  <div class="manage__main card">
    <section aria-labelledby="live-h">
      <h2 id="live-h"><span class="dot dot--live" aria-hidden="true"></span>Meeting live</h2>
      <p>@UiText.ManageStartedLine(...)</p>                                            <!-- W-91 -->
      <form method="post" asp-page-handler="Join"><button type="submit" class="btn btn--primary btn--lg">Join</button></form>
      <button type="button" class="btn btn--danger-outline btn--lg" data-toggle="end-confirm" aria-expanded="false"
              aria-controls="end-panel">End meeting for everyone</button>
      <div id="end-panel" role="alertdialog" aria-labelledby="end-h" aria-describedby="end-d" hidden>
        <strong id="end-h">End the meeting for everyone?</strong> <span id="end-d">@UiText W-T82(n)</span>
        <form method="post" asp-page-handler="End"><button type="submit" class="btn btn--danger">End meeting</button></form>
        <button type="button" class="btn btn--secondary" data-close="end-confirm">Keep it running</button>  <!-- focused on open -->
      </div>
      <h3>Who's in the room</h3>
      <div id="who" data-poll="?handler=Participants">@await Html.PartialAsync("_WhoIsIn", Model.WhoIsIn)</div>  <!-- no aria-live -->
    </section>
  </div>
  <aside class="manage__aside card">
    <section aria-labelledby="owners-h"> <h2 id="owners-h">Owners</h2>
      <ul> each owner: name + "(you)"; when Owners.Count > 1: <form method="post" asp-page-handler="RemoveOwner">
           <input type="hidden" name="ownerId" value="…"><button type="submit" class="btn btn--icon" aria-label="Remove {name} as owner">x-icon</button></form></ul>
      <partial name="_OwnerPicker" model="…label 'Add an owner', mode post, handler AddOwner…" />
      <p class="note">@W-T84</p>
    </section>
    <h2>Room settings</h2>
    <dl class="kv"> Room password | Set · owners don't need it + <button type="button" class="btn--link" data-toggle="change-room-pw">Change</button>
                    Mute on join | On|Off · change it in the meeting
                    Waiting room | On|Off · change it in the meeting
                    Recording | Never </dl>                                                   <!-- W-96, U-12.7, U-12.8 -->
    <form id="change-room-pw" method="post" asp-page-handler="Password" hidden>
      <label for="new-room-pw">New room password</label>
      <input id="new-room-pw" name="NewRoomPassword" type="password" required aria-required="true" minlength="4" maxlength="128"
             autocomplete="new-password" aria-describedby="new-room-pw-note">
      <p id="new-room-pw-note">@W-T85</p>
      <button type="submit" class="btn btn--primary btn--sm">Save password</button>
      <button type="button" class="btn btn--secondary btn--sm" data-close="change-room-pw">Cancel</button>
    </form>
    <p class="note">@W-T86</p>
  </aside>
</div>
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | Nothing new beyond the extended services (already registered by 10, 12, 09) |
| Options | `Meet:Meetings:WhoIsInLimit` (20) on `MeetingOptions` (extend 10) |
| Peer API | `PUT /internal/meetings/{id}/owners`, `PUT …/password`, `GET …/participants` in `MeetingEndpoints`; DTOs; client methods |
| Data | `RoomStore` methods; no migration |
| Razor | `Pages/Meetings/Manage.cshtml(.cs)`, `_WhoIsIn.cshtml`, `WhoIsInList.cs`; reuse `_OwnerPicker` (14), `_Notice`, icons |
| JS/CSS | `wwwroot/js/manage.js` (loaded with `defer`, `asp-append-version`), classes in `site.css` |
| Status notice | The mechanism PRP 13 uses to show W-T43 on Rooms after a redirect (Contract gap 6) |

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
| `ReplaceOwnersAsync_AddAndRemove_OneTransactionWithAuditRows` | `Meet.Data.Tests` (Integration, `TempDatabase`) | rows, `AddedUtc` kept for kept owners, audit rows present; a forced failure rolls back both | P-10.1 |
| `ReplaceOwnersAsync_NoRoom_ReturnsNull` / `SetPasswordHashAsync_NoRoom_ReturnsFalse` | Data | — | — |
| `SetPasswordHashAsync_UpdatesHashAndWritesOneAuditRowWithoutPassword` | Data | audit `Details` = meeting name | W-A14, W-140 |
| `ReplaceOwnersAsync_ActorNotOwner_ReturnsNotOwner` | `Meet.Core.Tests` (or 10's test home for `HostedMeetingService`) | — | P-10.1 |
| `ReplaceOwnersAsync_EmptyList_ReturnsLastOwner` | Core | — | W-94 |
| `ReplaceOwnersAsync_NewIdUnknownOrDisabledInAd_ReturnsInvalid` | Core | `FakeDirectory` | P-10.1 |
| `ReplaceOwnersAsync_TwentyOneOwners_ReturnsInvalid` | Core | — | W Q-8 |
| `ReplaceOwnersAsync_AddOneRemoveOne_AuditsOneEventEach` | Core | exactly 2 rows, types W-A12/W-A13, details `{meeting}: {name}` | W-A12, W-A13 |
| `ReplaceOwnersAsync_SameList_NoAudit` | Core | no rows | P-10.1 |
| `ReplaceOwnersAsync_ConcurrentChanges_SerialisedAndAuditedOnce` | Core | two parallel calls, final list = both applied when built from fresh reads | G2 |
| `ReplaceOwnersAsync_ViaPeer_ActorHasViaSite` | Core | `ActorRef.ViaSite = x` | P-20.1, G3 |
| `ChangeRoomPasswordAsync_Owner_StoresNewHashOldNoLongerVerifies` | Core | `Verify(new)` true, old false | P-10.2 |
| `ChangeRoomPasswordAsync_ThreeCharacters_ReturnsInvalid` / `_NotOwner_ReturnsNotOwner` | Core | — | W-97 |
| `GetParticipantsAsync_AdminNotOwner_ReturnsOk` / `_NeitherOwnerNorAdmin_ReturnsNotAllowed` | Core | P-10.4 | P-10.4 |
| `GetParticipantsAsync_BbbNotFound_ReturnsNotFound` / `_BbbDown_ReturnsBbbUnavailable` | Core | — | B-21 |
| `GetParticipantsAsync_ReturnsStartedSettingsAndOwnersFromRows` | Core | settings are the create values | W-96 |
| `Order_ModeratorsFirstThenByName_TruncatesAtLimit` | `Meet.Web.Tests` (`WhoIsInList`) | 25 people → 20 shown, `More` = 5, moderators first, case-insensitive name order | W-92, X-7 |
| `ChangeRoomPasswordDto_ToString_RedactsPassword` | `Meet.Peer.Tests` | — | G4 |
| `PeerClient_ParticipantsUnknownRole_ReturnsInvalidResponse` | Peer | — | P-4.1 |
| `Owners_Put_CrossSite_HostAuditsOnceCallerNone` | Web (Integration, `PeerPairFixture`) | host: one W-A12 with `ViaSite`; caller: no W-A12 | P-20.1 |
| `Owners_Put_CallerClaimsIgnored_NonOwnerGets403` | Web (Integration) | P-3.2 | W-17 |
| `Owners_Put_EmptyList_409LastOwner` | Web (Integration) | — | W-94 |
| `Password_Put_CrossSite_204AndBodyNeverLogged` | Web (Integration, log capture both hosts) | new password absent from logs | G4, W-140 |
| `Participants_Get_CrossSite_ReturnsNamesRolesSettingsOwners` | Web (Integration, `FakeBbbServer` attendees) | — | P-10.4 |
| `Manage_Get_LocalOwner_RendersCanvasStructure` | Web (Integration, `MeetWebApplicationFactory`) | `<h1>` name; `You're an owner of this meeting`; `Meeting live`; started line; Join and End buttons; who's-in; owners with `(you)`; settings rows with On/Off and `Recording · Never`; W-T84, W-T86 | W-91–W-96 |
| `Manage_Get_RemoteOwner_RendersViaPeer` | Web (Integration, `PeerPairFixture`) | same structure; data from host | W-90 |
| `Manage_Get_NonOwner_Returns404` / `Manage_Get_AdminNotOwner_Returns404` / `Manage_Get_UnknownMeeting_Returns404` | Web (Integration) | G1 | W-90 |
| `Manage_Get_SignedOut_RedirectsToSignIn` | Web (Integration) | — | contracts § 9 |
| `Manage_Get_ChangingPasswordState_FormHiddenUntilToggledAndHasLabelNoteAutocomplete` | Web (Integration, AngleSharp) | canvas tweak `changingPassword`: `hidden` form present, `autocomplete="new-password"`, `aria-describedby` → W-T85 | U-1, U-11.1 |
| `Manage_Get_EndPanel_IsAlertdialogWithLabelsAndBothButtons` | Web (Integration) | `role="alertdialog"`, `aria-labelledby`/`aria-describedby` ids exist, End is a submit in a POST form, Keep is `type="button"` | U-9.3, C-4 |
| `Manage_Get_OneOwner_NoRemoveButton` / `Manage_Get_TwoOwners_RemoveButtonsNamed` | Web (Integration) | `aria-label="Remove {name} as owner"` | W-93, U Q-12 |
| `Manage_PostRemoveLastOwner_HostRefusesAndNoticeShown` | Web (Integration; post crafted by the test) | 409 path → W-T84 notice; owners unchanged | G6 |
| `Manage_PostRemoveSelf_RedirectsToRoomsWithNoLongerOwnerNotice` | Web (Integration) | Rooms shows the U Q-12 text | G5 |
| `Manage_PostAddOwner_BuildsListFromFreshHostRead` | Web (Integration; owner added at the host between load and post) | both owners kept | G2 |
| `Manage_PostPassword_Invalid_ReRendersFormOpenFieldEmptyErrorW_T58` | Web (Integration) | value not echoed; `aria-invalid` | G4, U-11.1.1 |
| `Manage_PostPassword_PeerUnreachable_ShowsW_T97AndAuditsW_A30` | Web (Integration, `FakePeerClient`) | nothing changed | W-T97, P-20.3 |
| `Manage_PostEnd_EndsAndRedirectsToRooms` (local and remote) | Web (Integration) | room gone; W-A11 `ended by an owner` at host | W-98, W-101 |
| `Manage_PostJoin_Owner_RedirectsToModeratorUrlNotInBody` | Web (Integration) | 302 `Location` on `PublicBaseUrl`; body has no URL | W-66, U-12.6 |
| `Manage_GetParticipants_MeetingEnded_Returns404AndSetsW_T43` | Web (Integration) | next GET `/` shows W-T43 | W-99, G7 |
| `Manage_GetSearchOwners_NonOrganiserOwner_GetsResultsExcludingOwners` / `_TwoCharacters_ReturnsEmpty` | Web (Integration) | X-8 | G10 |
| `Manage_AllStates_PassHtmlAssert` | Web (Integration) | U-15.1 list; no room password or join URL in HTML | U-15 |
| `Manage_Title_IsMeetManageMeeting` | Web (Integration) | `<title>Meet – Manage meeting</title>` | W-3, G13 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, development fakes; sign in as a fake owner):
- [ ] Start a meeting (PRP 14 page, or 10's dev path), open Manage from Live now: matches *Canvas › Room*; the who's-in
      list changes within ~15 s when the fake BBB's attendees change; no refresh text anywhere (W-4).
- [ ] Change: inline form opens, focus in the field; Cancel/Escape closes and focus returns to Change; a 3-character
      password shows W-T58 with the field empty.
- [ ] End meeting for everyone: panel opens with focus on Keep it running; Escape returns focus; End → Rooms, meeting
      gone.
- [ ] Remove the other owner, then yourself is not possible (button hidden); add one back via search; remove yourself
      with two owners → Rooms with "You're no longer an owner of …".
- [ ] Keyboard only through all of the above (U-15); 320 px width has no sideways scroll (U-3.7).

Lab (cross-site; needs PRP 21/22 and the lab; record under *Deviations* until run):
- [ ] The `docs/test-plan.md` case from task 13 passes from site X for a meeting hosted at Y.

## 7. Anti-patterns

- Don't decide ownership from the Live now feed or a hidden field (G1, G12); the host's rows decide.
- Don't build the replacement owner list from the page as it was loaded (G2).
- Don't echo, log or store the new room password; don't put it in TempData or the audit row (G4, W-140).
- Don't audit owner or password changes at the calling site (P-20.1); don't audit participants reads (P-20.4).
- Don't show which site a participant joined from; BBB doesn't know it (W-92).
- Don't offer controls for mute, waiting room or recording (W-96, U-12.7, U-12.8).
- Don't put the inline End panel or password form inside the polled region (G9); no live region on who's-in.
- Don't use `#B3261E` (canvas-only colour, U-5.1.2); the danger fill is `--meet-danger` (C-3).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | U Q-3: End confirm inline or modal, and which red | no | Inline panel as drawn, `--meet-danger`, focus on Keep it running, button order as drawn (End, Keep) | you |
| 2 | W-94: may an owner remove themselves? | no | Yes, no confirm; then Rooms with "You're no longer an owner of {name}." (U Q-12) | you |
| 3 | W Q-12 / X-7: who's-in length | no | 20, then `And {n} more.` (`Meet:Meetings:WhoIsInLimit`) | you |
| 4 | P-10.1 "every id resolves to an AD user": look up kept owners too? | no | Only newly added ids are looked up (and must be enabled); kept owners come from the host's rows, so a disabled existing owner never blocks removing someone else | you |
| 5 | Text when the host refuses an added owner (disabled since the search) | no | Fixed view label under the search: "Choose a person from the search results." (not a catalogue text) | you |
| 6 | W-94 says "disabled" remove button on the last owner; U Q-12 says hidden | no | Hidden (U-14.4, brief); the host still refuses (G6) | you |
| 7 | Tab title: W-3 `Meet – Manage meeting` vs U-2.2 `Meet – <meeting name>` | no | `Meet – Manage meeting` (W outranks U; canvas agrees) | you |
| 8 | Show a success notice after Save password? | no | No (canvas shows none); the form closes | you |

## Contract gaps raised by this PRP

1. **No via-site on host manage methods.** `IHostedMeetingService.ReplaceOwnersAsync`/`ChangeRoomPasswordAsync` take
   `Guid actor` only, so P-20.1's "via site X" cannot be recorded. This PRP adds `SiteId? viaSite` before the token
   (§ 5). Resolved in contracts § 4.6: every `IHostedMeetingService` method that takes an actor
   (`GetJoinLinkAsync`, `EndAsync`, `ReplaceOwnersAsync`, `ChangeRoomPasswordAsync`, `GetParticipantsAsync`) takes
   `SiteId? viaSite` before the token; PRP 10 creates them that way and PRP 12's peer endpoints pass
   `PeerRequestContext.CallingSite`. No further change here.
2. **The page cannot read a remote meeting's owners from the host.** No peer call returns owners except `PUT …/owners`.
   To decide ownership from host rows (W-90, G1) and to build the full replacement list from fresh data (G2), this
   PRP adds `IReadOnlyList<UserRef> Owners` to `MeetingParticipants` (02) and an additive `owners` (`PersonDto[]`) to
   `ParticipantsDto` (P-4.1 allows additive members). Update § 3.2 and § 8. **Resolved:** contracts § 3.2
   (`MeetingParticipants.Owners`, 15) and § 8 (`ParticipantsDto.owners`, additive) now have them.
3. **`ManageResult<T>` has no row in § 3.2** (only § 4.6 prose names it). Add: `ManageResult<T>`, `.Meetings`, rec,
   owner 15, members as in § 5. **Resolved:** the row is in contracts § 3.2.
4. **Owner search on Manage.** § 9 lists Manage handlers without `SearchOwners`, and the shared `_OwnerPicker`
   belongs to 14. This PRP adds `SearchOwners` to Manage (owners only, G10) and reuses 14's picker; `14-new-meeting`
   is now in this PRP's `depends_on` (README Index row 15 and graph updated).
5. **Text without a catalogue id.** `You're no longer an owner of {name}.` (U Q-12) and the W-91 started line need
   `UiText` members; add a W-T row (next free id) to `web-app-spec.md` § 15.
6. **No cross-page status notice contract.** W-99 (and W-67 for 13) require "send the user to Rooms with W-T43", and
   U Q-12 needs the same for self-removal; `contracts.md` names no mechanism. This PRP uses PRP 13's (TempData key
   read by `Pages/Index`); write it into § 3.13 (owner 13) so 15, 16 and 17 share one.
7. **`MeetingOptions` "Extended by"** in § 3.11 should list 15 (`WhoIsInLimit`). **Resolved:** § 3.11 now does.

## Deviations

