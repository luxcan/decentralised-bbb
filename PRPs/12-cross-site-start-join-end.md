---
id: 12-cross-site-start-join-end
title: Starting meetings and cross-site create, join and end
status: ready
depends_on: [09-peer-api-mtls, 10-meetings-local-lifecycle, 11-presentations]
group: 3
milestone: v1
confidence: 6/10
---

# PRP 12 — Starting meetings and cross-site create, join and end

> `depends_on`: **09** gives the mutual-TLS peer listener, the `/internal` route group with `PeerCallerFilter`
> and `PeerRequestContext` (calling site + acting user looked up in AD, P-3), `PeerProblem` (P-4.4), `PeerRoutes`,
> `PeerHeaders`, `PeerErrorCodes`, `PeerJsonContext`, `PeerClient` with its timeouts and `PeerFailure` mapping,
> `IPeerStatusCache`, `ILiveMeetingsProvider`, `FakePeerClient` and `PeerPairFixture`. **10** gives
> `IHostedMeetingService` (`CreateAsync`, `GetJoinLinkAsync`, `EndAsync`), `HostCreateCommand`/`HostCreateResult`,
> `HostJoinResult`, `HostEndResult`, `IRoomPasswordHasher`, `MeetingEndHandler`. **11** gives `PresentationUpload`,
> `PresentationRules`, the `CreateAsync` presentation branch and `PresentationRequestLimits`. Through them: 08
> (`SiteRouter`, `RoutePlan`, `HostChoice`, `LiveMeetingCap`, `ISiteStatusBoard`, `SiteState`), 04
> (`IDirectoryService`), 03 (`IRoomStore`, `IAuditLog`), 02 (`MeetingInputRules`, `UiText`, records).

## 1. Goal

An organiser's home Meet can start a meeting at whichever site the router and the create call's answer allow, and any
user's home Meet can join or end a meeting that runs at either site. At the end of this PRP: `IMeetingStarter`
implements the whole start (validate, re-check the cap, hash the room password once at home, serialise per user, plan
with `SiteRouter`, attempt local or remote creates, never switch silently from a picked site, fall back silently on
Automatic, clean up abandoned remote creates) and returns a `StartOutcome` the New meeting page (14) maps to its
dialog; `IMeetingGateway` turns "join" and "end" into one call each, local through `IHostedMeetingService` or remote
through `IPeerClient`, and audits failed peer calls (W-A30); the hosting Meet answers `POST /internal/meetings`
(multipart, up to 30 MB + 1 MB), `POST /internal/meetings/{id}/join-links` and `POST /internal/meetings/{id}/end`,
deciding every role itself from AD and its own rows. No page is built here.

**Definition of done**
- [ ] Peer DTOs `RoomSettingsDto`, `CreateMeetingDto`, `CreatedMeetingDto`, `JoinLinkRequestDto`, `JoinLinkDto`
      exist in `src/Meet.Peer/Contracts/` and are registered in `PeerJsonContext`.
- [ ] Core records `RemoteCreateRequest`, `RemoteCreated`, `RemoteJoinLink` exist in `src/Meet.Core/Peers/`;
      `StartMeetingInput`, `StartOutcome`, `IMeetingStarter`, `MeetingStarter` in `src/Meet.Core/Routing/`;
      `IMeetingGateway`, `MeetingGateway`, `JoinOutcome`, `EndOutcome`, `ManageOutcome<T>` in `src/Meet.Core/Meetings/`
      (one public type per file).
- [ ] `IPeerClient`/`PeerClient` have `CreateMeetingAsync`, `GetJoinLinkAsync`, `EndMeetingAsync` (extending 09).
- [ ] `MeetingEndpoints` maps the three host routes inside PRP 09's peer-only `/internal` group, with the create route
      under `PresentationRequestLimits`.
- [ ] The start matrix (P-21) passes: every create result × Automatic / picked home / picked other; `AskSwitch` is
      never silent; cap re-check race; abandoned-create cleanup; per-user serialisation.
- [ ] Cross-site create, join and end pass through `PeerPairFixture` with `FakeBbbServer` at the host; the host ignores
      any role the caller might claim; only a password **hash** crosses on create.
- [ ] No join URL, room password, attempt or hash appears in any log or audit row (log-capture tests).
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations* (cross-site in the lab needs PRP 21 and the lab).

## 2. Why

- Routing with fallback and cross-site create/join is the reason the two sites exist (*Doc › Architecture › The
  constraint everything follows from*; *Doc › Web App › Routing and status sharing* › "Choosing a site for a new
  meeting"; *Doc › Web App › User flows* › 2 "When the meeting goes to the other site", 4 "Join a meeting hosted at
  the other site").
- Unblocks **13** (Live now Join and the room password dialog call `IMeetingGateway.JoinAsync`), **14** (New meeting
  calls `IMeetingStarter.StartAsync` and renders `StartOutcome`), **15** (Manage extends the gateway and endpoints),
  **16** (Admin End uses `EndAsync`; Stop/Resume extends the gateway), **22** (cross-site lab proofs).
- Rules: W-40–W-43, W-62–W-67, W-80–W-88, W-101, W-A30; P-3, P-4.4–P-4.8, P-8, P-9, P-10.3, P-16, P-17, P-20, P-21;
  B-17, B-20, B-21; X-13, X-14; *Canvas › NewRoom* (`startState`, `siteLoad`), *Canvas › Home/AccessCode* (join).

## 3. Scope

**In scope**
- Core: `StartMeetingInput`, `StartOutcome`, `IMeetingStarter`, `MeetingStarter`; `IMeetingGateway` (methods owned
  by 12), `MeetingGateway`, `JoinOutcome`, `EndOutcome`, `ManageOutcome<T>`; `RemoteCreateRequest`, `RemoteCreated`,
  `RemoteJoinLink`; `UiText` additions (placement reasons, W-84 variants, W-A30 call names if missing).
- Peer: the five DTOs; `IPeerClient`/`PeerClient` methods `CreateMeetingAsync`, `GetJoinLinkAsync`,
  `EndMeetingAsync`; `PeerRoutes` constants for them.
- Web: `MeetingEndpoints` (create, join-links, end); DI.
- Tests (P-21 subset owned here) and `docs/test-plan.md` cross-site cases.

**Explicitly out of scope** (and the PRP that owns it instead)
- The New meeting page, the start dialog, Host on, the load strip, the cap panel — **PRP 14**.
- The Live now page, its cards, the room password dialog and the Join POST — **PRP 13** (it calls `JoinAsync`).
- Host-side create, join and end logic (B-17, B-21, W-62–W-65, idempotent P-8.5, owner-or-admin end) —
  **PRP 10** (`HostedMeetingService`); this PRP only exposes it over the peer API.
- `PUT …/owners`, `PUT …/password`, `GET …/participants` and the gateway/client methods for them — **PRP 15**.
- `PUT /internal/site-status/accepting-meetings` and `SetAcceptingMeetingsAsync` — **PRP 16**; setup and audit —
  **PRP 17**.
- mTLS, the peer listener, `PeerCallerFilter`, timeouts, status pull, feed cache — **PRP 09**.
- Router purity and level computation (`SiteRouter.Plan`, `LoadLevels`) — **PRP 08**.
- Presentation validation and storage — **PRP 11**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Peer client and server certificates for web app X and Y (P-2.2, X-2) | security | `PeerPairFixture` uses `TestCertificateAuthority`; lab cross-site waits |
| DNS `webapp-x/y.bbb.internal`, VM-to-VM TCP 443 without TLS inspection | network (lab: infra) | Lab check waits |
| AD organiser and admin groups, read-only service account, test users | you (groups), infra (lab AD) | `FakeDirectory` in tests |
| Lab VMs X and Y built by PRP 21 | infra (VMs) | Level 3 lab check waits |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` W-40–W-43 (cap), W-62–W-67 (join), W-80–W-88 (routing, start dialog), § 9.3 (states), W-101 (end), W-A10, W-A11, W-A30, W-T43, W-T44, W-T74–W-T79 |
| Peer rules | `PRPs/ai_docs/peer-and-routing.md` P-3 (acting user), P-4.4 (codes), P-4.5 (timeouts), P-4.6 (retries), P-4.7, P-4.8, P-5, P-8 (create), P-9 (join-links), P-10.3 (end), P-16 (routing), P-17 (summary, P-17.5 serialise), P-19, P-20.1, P-20.3, P-21; P Q-1, Q-11 |
| BBB rules | `PRPs/ai_docs/bbb-integration.md` B-17, B-20, B-21, B-28 |
| Seams and names | `PRPs/ai_docs/contracts.md` § 3.2 (rows owned by 12), § 3.3 (`IMeetingStarter`, `MeetingStarter`, `StartMeetingInput`, `StartOutcome`), § 4.6, § 4.7, § 4.8, § 8 (rows owned by 12), X-13, X-14 |
| UI the outcomes feed | `PRPs/ai_docs/ui-conventions.md` U-9.5 (start dialog), U-9.4 (room password dialog), U-12.6 (join URL never in HTML) |
| Design doc | `docs/architecture.html` › Web App › "Choosing a site for a new meeting"; › "User flows" › "2. Start a new meeting (organiser)", "3. Join a meeting at your own site", "4. Join a meeting hosted at the other site", "5. Leave or end a meeting", "6. When a site is down"; › "Trust between the web apps"; › "Peer API (sketch)"; › "Live meetings per organiser" |
| Canvas | `design/meet-canvas/NewRoom.dc.html` `renderVals()` (`askSwitch`, `noSite`, `xWhy`), `AccessCode.dc.html` |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §§ 3.2, 3.3, 3.4, 4.6–4.8, 8 | Every signature here |
| `src/Meet.Core/Routing/SiteRouter.cs`, `RoutePlan.cs`, `HostChoice.cs`, `LiveMeetingCap.cs` (PRP 08) | `Plan(choice, home, views)` returns candidates and blocks; reuse, never re-implement eligibility |
| `src/Meet.Core/Meetings/HostedMeetingService.cs` (PRPs 10, 11) | What `CreateAsync` checks (organiser, accepting, full, P-8.5) and returns; `GetJoinLinkAsync`, `EndAsync` |
| `src/Meet.Peer/PeerClient.cs`, `Contracts/PeerRoutes.cs`, `PeerHeaders.cs`, `PeerErrorCodes.cs`, `PeerJsonContext.cs` (PRP 09) | Where to add methods; how a problem response becomes `PeerFailure(Problem, status, code, retryAfter)`; per-call timeout mechanism |
| `src/Meet.Web/PeerApi/PeerCallerFilter.cs`, `PeerRequestContext.cs`, `PeerProblem.cs`, and the `/internal` group mapping (PRP 09) | Where `MeetingEndpoints` plugs in |
| `src/Meet.Core/Peers/ILiveMeetingsProvider.cs`, `IPeerStatusCache.cs` (PRP 09) | Cap counting from the cached feed (P-7.3) |
| `src/Meet.Core/Text/UiText.cs` (PRP 02; 09 may have added W-A30 text) | Reuse the W-A30 detail producer; add only missing texts |
| `src/Meet.Web/Infrastructure/PresentationRequestLimits.cs` (PRP 11) | Upload limits for the create route |
| `tests/Meet.Testing/Fakes/FakePeerClient.cs`, `Web/PeerPairFixture.cs` (PRP 09), `FakeBbbServer` (05), `FakeDirectory` (04) | Test support |

### Library / API notes (pinned by PRP 00)
| Package / API | Used for |
| --- | --- |
| `System.Net.Http.MultipartFormDataContent`, `StringContent(json, Encoding.UTF8, "application/json")`, `StreamContent` (BCL, .NET 10) | Create request body (P-8.1) |
| `System.Text.Json` source generation (`PeerJsonContext`, PRP 09) | DTO (de)serialisation; unknown members ignored (P-4.1) |
| `Microsoft.AspNetCore.Http.HttpRequest.ReadFormAsync`, `IFormFile`, `IFormCollection` (ASP.NET Core 10.0.x) | Host reads the multipart create |
| `Microsoft.AspNetCore.Http.BadHttpRequestException` (`StatusCode` 413) | Body over the limit |
| `System.Threading.SemaphoreSlim`, `System.Collections.Concurrent.ConcurrentDictionary` | Per-user start serialisation (P-17.5) |
| Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x | § 6 |

### Known gotchas
```
# CRITICAL G1: A picked site that refuses or fails MUST NOT lead to a create anywhere else in the same StartAsync
#   (W-80, P-16.2). The page re-submits with HostChoice.Site(other) only after the user presses "Start on site X".
#   Automatic, and only Automatic, tries the next eligible site silently (W-81, P-16.3).
# CRITICAL G2: The cap re-check (W-42) must count what the feeds can't see yet:
#   - local: IRoomStore.ListAsync() rows by Creator (includes rooms whose getMeetings confirmation is up to 10 s away
#     and creates in flight), NOT ILiveMeetingsProvider.GetLocalAsync() (confirmed only, P-7.1);
#   - peer: the FRESH feed only (ILiveMeetingsProvider.GetAllAsync() drops stale peers, P Q-11), by Creator;
#   - plus this starter's in-memory "started remotely in the last 60 s" list for the user, for meetings the next
#     feed pull has not brought yet. Dedupe by MeetingId.
#   Without the last two, three quick starts alternating sites pass a cap of 2.
# CRITICAL G3: Serialise starts per user (P-17.5): one SemaphoreSlim per AD object GUID, acquired BEFORE the cap
#   check and released after the outcome. A second click waits, then sees the cap. Use WaitAsync(cancellationToken)
#   so an aborted request does not hold the slot.
# CRITICAL G4: Hash the room password ONCE, at home, before any create (X-13, W-83), with IRoomPasswordHasher. The
#   same hash goes to a local HostCreateCommand and to every remote attempt. The plain password never enters a
#   peer DTO, a record that is logged, or an exception message.
# CRITICAL G5: C# records print every member in ToString(). StartMeetingInput (plain password), RemoteCreateRequest
#   (hash) and JoinLinkRequestDto (attempt) MUST override PrintMembers (or ToString) to redact those members, so an
#   accidental log of the record leaks nothing. Tests assert the redaction.
# CRITICAL G6: Use a NEW MeetingId for each SITE attempted, and the SAME MeetingId only to retry the same site
#   (P-8.5). Re-using one id at a second site after an abandoned create at the first would give two BBB meetings with
#   one id, and the abandoned-create end (P-8.6) would target the wrong one.
# CRITICAL G7: The create call's answer decides, not the cached status (P-16.4). The status only orders candidates.
# G8: Abandoned create (P-8.6) = a remote create that ended in Timeout, Unreachable, TlsRefused or InvalidResponse
#   (the host may or may not have created it). A Problem answer (4xx/5xx with a code) is definite: the host already
#   deleted the room (P-8.3). After the user's NEXT successful start (this request or a later one within 10 minutes),
#   send POST …/end for every abandoned (site, id) of that user once, best effort; 404 is success; a failure is only
#   logged (it ends by itself after 5 minutes, B-29).
# G9: Retry policy (P-4.6): the PeerClient never retries. MeetingStarter retries a remote create ONCE with the same
#   MeetingId only when the first attempt failed fast with Unreachable/InvalidResponse (under 10 s); never after a
#   Timeout (the user already waited 45 s). A success after that retry writes W-A30 "… retried and succeeded".
# G10: Peer 4xx answers that are business results (403 password-required/wrong-password, 404, 409, 429) are not
#   "failed peer calls": W-A30 is written only for transport failures and 5xx (P-20.3). Never audit a join.
# G11: The join URL is a bearer link (P-9.4, U-12.6): never log it, store it, put it in a DTO field the browser sees,
#   or include it in an exception. The caller validates that a returned joinUrl is https and its host equals that
#   peer's configured BbbHost (PeerSiteOptions.BbbHost); anything else is InvalidResponse.
# G12: The host reads the multipart create with IFormFile (buffered), so PresentationUpload.OpenAsync can be called
#   again (PRP 11 G9). The JSON part is a form FIELD named "meeting" (no filename), read from form["meeting"], not a
#   file. A body over the limit surfaces as BadHttpRequestException with StatusCode 413 while reading the form: map
#   it to PeerProblem 413 too-large. Re-validate EVERYTHING at the host (P-8.2, B-35): name, owners, settings,
#   presentation — CreateAsync does it; never skip it because "the caller already checked".
# G13: The host takes the acting user from PeerRequestContext (resolved in AD by PeerCallerFilter, P-3.2), never from
#   the body. CreateMeetingDto has no creator field on purpose. ActorRef.ViaSite = the calling site (P-20.1).
# G14: MeetingStarter is a singleton (it owns the per-user locks and the abandoned/recent lists). Every dependency must
#   be singleton-safe. If PRP 10 registered HostedMeetingService as scoped, take IServiceScopeFactory and create a
#   scope per attempt; never capture a scoped service in the singleton.
# G15: Peer 400 invalid-request carries `errors`; PeerFailure (PRP 09) has only Kind/Status/Code/RetryAfter. A host
#   400 on create therefore maps to StartOutcome.Invalid with ONE generic error built from the field the home
#   validation cannot see (presentation) — in practice home validation catches everything first.
```
```
# NOT problems — do not defend against them:
#   - Two different users starting at the same moment: their locks are independent; the host's load check and the
#     create's answer handle capacity.
#   - A peer feed that lists a meeting the host has just ended: join/end then answer 404 → Ended (W-67).
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ---------- Meet.Core.Peers (CREATE; contracts § 4.8 note) ----------
public sealed record RemoteCreateRequest(MeetingId Id, string Name, IReadOnlyList<Guid> OtherOwnerIds,
    string RoomPasswordHash, RoomSettings Settings, PresentationUpload? Presentation, string? PlacementReason)
{   // G5: PrintMembers redacts RoomPasswordHash
}
public sealed record RemoteCreated(MeetingId Id, SiteId HostSite, string Name, IReadOnlyList<UserRef> Owners, Uri JoinUrl); // JoinUrl never logged
public sealed record RemoteJoinLink(Uri JoinUrl, JoinRole Role);

// ---------- IPeerClient (EXTEND, owner 09; contracts § 4.8 rows marked 12) ----------
Task<PeerResult<RemoteCreated>> CreateMeetingAsync(SiteId peer, Guid actor, RemoteCreateRequest request, CancellationToken cancellationToken);      // P-8, 45 s
Task<PeerResult<RemoteJoinLink>> GetJoinLinkAsync(SiteId peer, Guid actor, MeetingId id, string? attempt, CancellationToken cancellationToken);    // P-9, 10 s
Task<PeerResult<bool>> EndMeetingAsync(SiteId peer, Guid actor, MeetingId id, CancellationToken cancellationToken);                                // P-10.3, 404 → Success(true)

// ---------- Meet.Core.Routing (CREATE) ----------
public sealed record StartMeetingInput(string Name, string RoomPassword, IReadOnlyList<Guid> OtherOwnerIds,
    RoomSettings Settings, HostChoice HostOn, PresentationUpload? Presentation)
{   // G5: PrintMembers redacts RoomPassword
}

public abstract record StartOutcome   // W § 9.3; one nested sealed record per state (C-3 allows tightly coupled nested types)
{
    public sealed record Ready(MeetingId Id, SiteId Site, string Name, IReadOnlyList<UserRef> Owners, Uri JoinUrl) : StartOutcome; // JoinUrl: never serialised to the browser
    public sealed record AskSwitch(SiteId Picked, SiteId Other, SiteState PickedState) : StartOutcome;                         // W-80, W-84
    public sealed record NoSite(SiteId? Picked, IReadOnlyDictionary<SiteId, SiteState> Reasons) : StartOutcome;                // W-T76/W-T77
    public sealed record Failed : StartOutcome;                                                                                // W-T78/W-T79
    public sealed record CapReached(IReadOnlyList<LiveMeeting> Meetings) : StartOutcome;                                       // W-41, W-42
    public sealed record Invalid(IReadOnlyList<ValidationError> Errors) : StartOutcome;                                        // W-70
}

public interface IMeetingStarter
{
    Task<StartOutcome> StartAsync(SignedInUser organiser, StartMeetingInput input, CancellationToken cancellationToken);
}
public sealed class MeetingStarter : IMeetingStarter;   // singleton (G14)

// ---------- Meet.Core.Meetings (CREATE) ----------
public abstract record JoinOutcome
{
    public sealed record Redirect(Uri JoinUrl, JoinRole Role) : JoinOutcome;   // page answers 302 at once (W-66, P-9.4)
    public sealed record PasswordRequired : JoinOutcome;                       // show the dialog (W-61, P-9.5)
    public sealed record WrongPassword : JoinOutcome;                          // W-T40
    public sealed record Blocked(TimeSpan RetryAfter) : JoinOutcome;           // W-T42 (X-5)
    public sealed record Ended : JoinOutcome;                                  // W-T43
    public sealed record Unavailable(SiteId Site) : JoinOutcome;               // W-T44 (peer unreachable, its BBB or AD down)
    public sealed record NotAllowed : JoinOutcome;                             // user unknown/disabled in AD at the host
}
public abstract record EndOutcome
{
    public sealed record Ended : EndOutcome;                                   // includes "was already gone" (P-10.3 404)
    public sealed record NotAllowed : EndOutcome;
    public sealed record Unavailable(SiteId Site) : EndOutcome;                // W-T97 (remote) / W-T44 (local BBB down)
}
public abstract record ManageOutcome<T>                                        // created here (contracts § 3.2 owner 12); used by 15, 16
{
    public sealed record Ok(T Value) : ManageOutcome<T>;
    public sealed record Ended : ManageOutcome<T>;                             // W-T43
    public sealed record NotAllowed : ManageOutcome<T>;
    public sealed record LastOwner : ManageOutcome<T>;                         // W-94
    public sealed record Invalid(IReadOnlyList<ValidationError> Errors) : ManageOutcome<T>;
    public sealed record Unavailable(SiteId Site) : ManageOutcome<T>;          // W-T97 / W-T44
}

public interface IMeetingGateway   // contracts § 4.7 — methods owned by 12; 15 and 16 add theirs
{
    Task<JoinOutcome> JoinAsync(SignedInUser user, SiteId host, MeetingId id, string? roomPasswordAttempt, CancellationToken cancellationToken);
    Task<EndOutcome> EndAsync(SignedInUser user, SiteId host, MeetingId id, CancellationToken cancellationToken);
}
public sealed class MeetingGateway : IMeetingGateway;   // writes W-A30 (P-20.3)

// ---------- Meet.Peer.Contracts (CREATE; contracts § 8) ----------
public sealed record RoomSettingsDto(bool MuteOnJoin, bool WaitingRoom);
public sealed record CreateMeetingDto(Guid MeetingId, string Name, IReadOnlyList<Guid> OwnerIds, string RoomPasswordHash,
    RoomSettingsDto Settings, string? PresentationName, string? PlacementReason);          // PrintMembers redacts RoomPasswordHash
public sealed record CreatedMeetingDto(Guid MeetingId, string HostSite, string Name, IReadOnlyList<PersonDto> Owners, string JoinUrl);
public sealed record JoinLinkRequestDto(string? RoomPasswordAttempt);                      // PrintMembers redacts the attempt
public sealed record JoinLinkDto(string JoinUrl, string Role);                             // "moderator" | "viewer"

// ---------- Meet.Web.PeerApi (CREATE; contracts § 3.13) ----------
public static class MeetingEndpoints
{
    public static RouteGroupBuilder MapMeetingEndpoints(this RouteGroupBuilder internalGroup, PresentationOptions presentations);
}
```

`PeerRoutes` (09) gains `Meetings = "/internal/meetings"`, `JoinLinks = "/internal/meetings/{id:guid}/join-links"`,
`EndMeeting = "/internal/meetings/{id:guid}/end"` and a `string For(MeetingId)` formatter per route if 09's pattern
has one. Multipart part names `meeting` and `presentation` are `const string`s in `PeerRoutes` (one producer).

### Task list — in order
1. **CREATE** `src/Meet.Peer/Contracts/RoomSettingsDto.cs`, `CreateMeetingDto.cs`, `CreatedMeetingDto.cs`,
   `JoinLinkRequestDto.cs`, `JoinLinkDto.cs`; **MODIFY** `PeerJsonContext.cs` (`[JsonSerializable]` for each) and
   `PeerRoutes.cs` (routes and part names). Override `PrintMembers` where G5 says.
2. **CREATE** `src/Meet.Core/Peers/RemoteCreateRequest.cs`, `RemoteCreated.cs`, `RemoteJoinLink.cs`.
3. **MODIFY** `src/Meet.Core/Peers/IPeerClient.cs` — add the three methods (exact signatures above).
4. **MODIFY** `src/Meet.Peer/PeerClient.cs` — implement them (pseudocode below): headers `Meet-Acting-User`,
   `Meet-Request-Id` via 09's helper; create timeout `CreateTimeoutSeconds` (45), others `OtherTimeoutSeconds` (10);
   no retry; map 201/200/204; `EndMeetingAsync` maps 404 `meeting-not-found` to `Success(true)`; validate returned join
   URLs (G11); never log URLs or bodies.
5. **CREATE** `src/Meet.Core/Meetings/JoinOutcome.cs`, `EndOutcome.cs`, `ManageOutcome.cs` (generic; file name
   `ManageOutcome.cs`), `IMeetingGateway.cs`, `MeetingGateway.cs`.
6. **CREATE** `src/Meet.Core/Routing/StartMeetingInput.cs`, `StartOutcome.cs`, `IMeetingStarter.cs`,
   `MeetingStarter.cs` (pseudocode below).
7. **MODIFY** `src/Meet.Core/Text/UiText.cs` — add only what is missing (search first):
   `PlacementReason(SiteInfo site, SiteState state)` → `site X was full` / `site X wasn't taking new meetings` /
   `site X was unavailable` (W-87, W-A10 example); W-84 variants `PickedSiteTitle(SiteInfo picked, SiteState state)`
   (`Site Y is now full` W-T74, `Site Y is now unavailable`, `Site Y isn't taking new meetings`) and
   `PickedSiteText(picked, other, state)` (W-T75 for Full; for the other two the same sentence with "filled up"
   replaced by "became unavailable" / "stopped taking new meetings" — mark `// W-84 (proposed)`); peer call names for
   W-A30 (`Create meeting`, `Join link`, `End meeting`) if PRP 09 did not add a call-name list.
8. **CREATE** `src/Meet.Web/PeerApi/MeetingEndpoints.cs` (pseudocode below). **MODIFY** PRP 09's `/internal` group
   mapping — call `MapMeetingEndpoints(presentationOptions)`.
9. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` — `AddSingleton<IMeetingStarter, MeetingStarter>()`,
   `AddSingleton<IMeetingGateway, MeetingGateway>()` (or scoped if G14's fallback applies; say which in *Deviations*).
10. **VERIFY** P-8.5 in `HostedMeetingService.CreateAsync` (PRP 10): same id + same creator (= actor) + started room →
    `Created` with a fresh moderator join URL and nothing new stored; otherwise `MeetingExists`. If PRP 10 did not
    implement it, add it there (extension of 10's service) and record a *Deviation*.
11. **CREATE** the tests in § 6; **UPDATE** `docs/test-plan.md` — cross-site cases (next free ids): "Start at the
    other site on Automatic when home is stopped", "Picked site full → ask, start on the other", "Join a meeting at
    the other site as owner and as viewer", "End a meeting at the other site from Manage/Admin" (lab, PRP 22 runs).

### Pseudocode for the non-obvious parts
```csharp
// MeetingStarter.StartAsync(organiser, input, ct)
if (!organiser.IsOrganiser) return new StartOutcome.Failed();                     // page never offers it; defence
var gate = _locks.GetOrAdd(organiser.User.ObjectGuid, _ => new SemaphoreSlim(1, 1));
await gate.WaitAsync(ct);                                                          // G3
try
{
    var errors = MeetingInputRules.Validate(...name, password, 1 + distinct other owners...);   // PRP 02's API
    if (input.Presentation is { } p) errors = errors.Concat(await CheckPresentationAsync(p, ct)); // PresentationRules: name/size + head (PRP 11)
    if (errors.Count > 0) return new StartOutcome.Invalid(errors);

    var mine = await CountLiveMeetingsAsync(organiser, ct);                        // G2
    if (LiveMeetingCap.IsReached(mine.Count, _meetings.MaxLiveMeetingsPerOrganiser)) return new StartOutcome.CapReached(mine);

    var hash = _hasher.Hash(input.RoomPassword);                                   // G4, once
    var home = _sites.Home.Id;
    var plan = SiteRouter.Plan(input.HostOn, home, _board.All);                   // PRP 08, pure
    if (plan.Block is RouteBlock.AskSwitch a) return new StartOutcome.AskSwitch(a.Picked..., a.Other, a.PickedState); // picked ineligible at submit
    if (plan.Block is RouteBlock.NoSite n) return new StartOutcome.NoSite(PickedOf(input.HostOn), n.Reasons);

    var attempted = 0;
    foreach (var site in plan.Candidates)
    {
        attempted++;
        var id = MeetingId.New();                                                  // G6: new id per site
        var reason = PlacementReasonFor(input.HostOn, home, site, attemptsSoFar);  // W-87: only Automatic, only away from home
        var result = site == home
            ? await CreateLocalAsync(organiser, input, id, hash, reason, ct)
            : await CreateRemoteAsync(organiser, input, site, id, hash, reason, ct);  // includes the G9 single retry
        if (result is AttemptResult.Created c)
        {
            RememberRecentRemote(organiser, c);                                    // G2, 60 s
            await EndAbandonedAsync(organiser, except: c.Id, ct);                  // G8
            return new StartOutcome.Ready(c.Id, site, c.Name, c.Owners, c.JoinUrl);
        }
        if (result is AttemptResult.Invalid inv) return new StartOutcome.Invalid(inv.Errors);   // retrying elsewhere won't help
        if (result is AttemptResult.Refused { Definite: false }) RememberAbandoned(organiser, site, id);
        if (plan.AskBeforeSwitch)                                                  // picked site: never silent (G1)
        {
            var other = SiteRouter.Plan(HostChoice.Automatic, home, _board.All).Candidates.FirstOrDefault(s => s != site);
            return other is null
                ? new StartOutcome.NoSite(site, ReasonsFromBoard(result.StateHint))
                : new StartOutcome.AskSwitch(site, other.Value, result.StateHint);   // Full / NotAccepting / Unavailable
        }
        // Automatic: next candidate silently (W-81)
    }
    return attempted == 0 ? new StartOutcome.NoSite(null, ReasonsFromBoard()) : new StartOutcome.Failed();
}
finally { gate.Release(); }

// AttemptResult (private): Created(MeetingId Id, string Name, IReadOnlyList<UserRef> Owners, Uri JoinUrl)
//   | Invalid(errors) | Refused(SiteState StateHint, bool Definite)
// Local HostCreateResult →  Created → Created;  Invalid/TooLarge → Invalid (TooLarge = W-T59);
//   SiteFull → Refused(Full, true); NotAccepting → Refused(NotAccepting, true); BbbUnavailable/BbbFailed → Refused(Unavailable, true);
//   NotOrganiser / MeetingExists → Refused(Unavailable, true) and log (should not happen)
// Remote PeerResult → Success → Created (owners mapped by 09's PersonDto mapping);
//   Problem 409 site-full → Refused(Full,true); 409 not-accepting → Refused(NotAccepting,true);
//   503 bbb-unavailable / 502 bbb-failed / 503 directory-unavailable → Refused(Unavailable,true);
//   400 invalid-request → Invalid([generic presentation/name error], G15); 413 too-large → Invalid([W-T59]);
//   403 not-organiser / user-not-allowed → Refused(Unavailable,true) (log Warning: AD disagrees with the sign-in roles);
//   Timeout / Unreachable / TlsRefused / InvalidResponse → Refused(Unavailable, Definite: false) + W-A30 (G8–G10)

// CreateLocalAsync: new HostCreateCommand(id, input.Name, organiser.User, input.OtherOwnerIds, hash, input.Settings,
//   input.Presentation, reason, new ActorRef(organiser.User, ViaSite: null)) → _hosted.CreateAsync(command, ct)
// CreateRemoteAsync: new RemoteCreateRequest(id, input.Name, input.OtherOwnerIds, hash, input.Settings, input.Presentation, reason)
//   var started = _time.GetTimestamp();
//   var r = await _peers.CreateMeetingAsync(site, organiser.User.ObjectGuid, request, ct);
//   if (r is failure { Kind: Unreachable or InvalidResponse } && _time.GetElapsedTime(started) < 10 s)
//       r = await _peers.CreateMeetingAsync(site, organiser.User.ObjectGuid, request, ct);   // same id (P-8.5, G9)
//   audit W-A30 once: failure text, or "retried and succeeded"

// CountLiveMeetingsAsync (G2) → IReadOnlyList<LiveMeeting> (for CapReached, W-41 panel)
//   local  = (await _rooms.ListAsync(ct)).Where(r => r.Creator.ObjectGuid == me).Select(ToLiveMeeting)   // participants from ILocalSiteMonitor.RunningMeetings or 0
//   remote = (await _live.GetAllAsync(ct)).Meetings.Where(m => m.HostSite != home && m.Creator.ObjectGuid == me)
//   recent = _recentRemote[me].Where(x => x.At > now - 60 s && remote.All(m => m.Id != x.Id))
//   return local ∪ remote ∪ recent, distinct by Id; LiveMeetingCap.CountFor(me, list) gives the count

// EndAbandonedAsync(organiser, except, ct): for each (site, id, at) in _abandoned[me] where at > now − 10 min and id != except:
//   remove it first (once), then try { await _peers.EndMeetingAsync(site, me, id, ct) } — failures only logged (P-8.6)

// MeetingGateway.JoinAsync(user, host, id, attempt, ct)
if (host == _sites.Home.Id)
    return (await _hosted.GetJoinLinkAsync(id, user.User.ObjectGuid, attempt, viaSite: null, ct)) switch   // home side: null (contracts §4.6)
    {
        HostJoinResult.Joined j          => new JoinOutcome.Redirect(j.JoinUrl, j.Role),
        HostJoinResult.PasswordRequired  => new JoinOutcome.PasswordRequired(),
        HostJoinResult.WrongPassword     => new JoinOutcome.WrongPassword(),
        HostJoinResult.Blocked b         => new JoinOutcome.Blocked(b.RetryAfter),
        HostJoinResult.NotFound          => new JoinOutcome.Ended(),
        HostJoinResult.UserNotAllowed    => new JoinOutcome.NotAllowed(),
        HostJoinResult.BbbUnavailable    => new JoinOutcome.Unavailable(host),
    };
var r = await _peers.GetJoinLinkAsync(host, user.User.ObjectGuid, id, attempt, ct);
// Success → Redirect; Problem 403 password-required → PasswordRequired (P-9.5: cache said owner, host disagrees);
// 403 wrong-password → WrongPassword; 429 → Blocked(RetryAfter ?? 5 min); 404 → Ended; 403 user-not-allowed → NotAllowed;
// 5xx, Timeout, Unreachable, TlsRefused, InvalidResponse → Unavailable(host) + W-A30 with the acting user (G10)

// MeetingGateway.EndAsync(user, host, id, ct)
// local: _hosted.EndAsync(id, me, viaSite: null) → Ended | NotFound → Ended | NotAllowed → NotAllowed | BbbUnavailable → Unavailable(home)
// remote: _peers.EndMeetingAsync(host, me, id) → Success → Ended (404 already mapped to true by the client);
//         403 → NotAllowed; 5xx/transport → Unavailable(host) + W-A30

// W-A30 entry (calling site records it, P-20.3):
// new AuditEntry(now, _sites.Home.Id, new ActorRef(user.User, null), AuditEventType.PeerCallFailed, id, meetingName?,
//                UiText.PeerCallFailed(callName, _sites.Get(host), failure.AuditText))   // reuse 09's producer

// MeetingEndpoints (inside 09's /internal group: mTLS, PeerCallerFilter, PeerRequestContext)
group.MapPost("/meetings", CreateAsync).WithPresentationUploadLimits(presentations);   // PRP 11 helper; P-4.8
group.MapPost("/meetings/{id:guid}/join-links", JoinLinkAsync);
group.MapPost("/meetings/{id:guid}/end", EndAsync);

static async Task<IResult> CreateAsync(HttpRequest request, PeerRequestContext peer, IHostedMeetingService hosted, CancellationToken ct)
{
    IFormCollection form;
    try { form = await request.ReadFormAsync(ct); }
    catch (BadHttpRequestException e) when (e.StatusCode == StatusCodes.Status413PayloadTooLarge) { return PeerProblem.TooLarge(); }
    catch (Exception e) when (e is BadHttpRequestException or InvalidDataException or IOException) { return PeerProblem.InvalidRequest(); }
    var dto = Deserialize(form[PeerRoutes.MeetingPart], PeerJsonContext.Default.CreateMeetingDto);   // null/invalid → 400
    var file = form.Files.GetFile(PeerRoutes.PresentationPart);
    if (file is not null && dto.PresentationName is null) return PeerProblem.InvalidRequest();
    var upload = file is null ? null : new PresentationUpload(dto.PresentationName!, file.Length, _ => Task.FromResult(file.OpenReadStream()));
    var command = new HostCreateCommand(new MeetingId(dto.MeetingId), dto.Name, peer.ActingUser!.User, dto.OwnerIds,
        dto.RoomPasswordHash, new RoomSettings(dto.Settings.MuteOnJoin, dto.Settings.WaitingRoom), upload,
        dto.PlacementReason, new ActorRef(peer.ActingUser.User, peer.CallingSite));        // G13, P-20.1
    return await hosted.CreateAsync(command, ct) switch
    {
        HostCreateResult.Created c   => Results.Json(ToCreatedDto(c), PeerJsonContext.Default.CreatedMeetingDto, statusCode: 201),
        HostCreateResult.NotOrganiser => PeerProblem.Forbidden(PeerErrorCodes.NotOrganiser),
        HostCreateResult.Invalid i    => PeerProblem.InvalidRequest(i.Errors),
        HostCreateResult.NotAccepting => PeerProblem.Conflict(PeerErrorCodes.NotAccepting),
        HostCreateResult.SiteFull     => PeerProblem.Conflict(PeerErrorCodes.SiteFull),
        HostCreateResult.MeetingExists => PeerProblem.Conflict(PeerErrorCodes.MeetingExists),
        HostCreateResult.BbbUnavailable => PeerProblem.Unavailable(PeerErrorCodes.BbbUnavailable),
        HostCreateResult.TooLarge     => PeerProblem.TooLarge(),
        HostCreateResult.BbbFailed    => PeerProblem.BadGateway(PeerErrorCodes.BbbFailed),
    };
}
// JoinLinkAsync: body JoinLinkRequestDto (≤ 1 MB, P-4.8 JSON default from 09);
//   hosted.GetJoinLinkAsync(id, peer.ActingUser!.User.ObjectGuid, dto.RoomPasswordAttempt, peer.CallingSite, ct)   // contracts §4.6 viaSite, P-20.1
//   HostJoinResult → 200 JoinLinkDto(joinUrl, "moderator"|"viewer")
//   | 403 password-required | 403 wrong-password | 429 too-many-attempts + Retry-After (whole seconds, rounded up)
//   | 404 meeting-not-found | 403 user-not-allowed | 503 bbb-unavailable. Never log the attempt or the URL.
// EndAsync: hosted.EndAsync(id, peer.ActingUser!.User.ObjectGuid, peer.CallingSite, ct)   // contracts §4.6 viaSite, P-20.1
//   HostEndResult → Ended 204 | NotFound 404 meeting-not-found | NotAllowed 403 not-owner | BbbUnavailable 503.
// (PeerProblem helper names follow PRP 09; use whatever it exposes.)

// PeerClient.CreateMeetingAsync
using var content = new MultipartFormDataContent();
content.Add(new StringContent(JsonSerializer.Serialize(dto, PeerJsonContext.Default.CreateMeetingDto), Encoding.UTF8, "application/json"),
            PeerRoutes.MeetingPart);
if (request.Presentation is { } p)
    content.Add(new StreamContent(await p.OpenAsync(ct)), PeerRoutes.PresentationPart, PresentationRules.SafeDisplayName(p.FileName));
// POST with CreateTimeoutSeconds; 201 → CreatedMeetingDto → RemoteCreated (G11 host check on JoinUrl)
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `IMeetingStarter` → `MeetingStarter`, `IMeetingGateway` → `MeetingGateway` (singletons, G14) |
| Peer API | Three routes in `MeetingEndpoints` inside 09's `/internal` group; DTOs in `PeerJsonContext`; client methods in `PeerClient` |
| Request limits | `WithPresentationUploadLimits` on `POST /internal/meetings` only (PRP 11) |
| Pages | None here. 13 calls `JoinAsync`; 14 calls `StartAsync` and `JoinAsync` (Ready → Join meeting as owner, fresh link); 15/16 call `EndAsync` |
| Audit | W-A30 at the caller (gateway, starter); W-A10/W-A11 at the host (PRP 10, with `ViaSite`) |
| Text | `UiText` placement-reason, W-84, W-A30 call-name additions (with W ids in comments) |

## 6. Validation loop

Conforms to PRP 01. Core tests use hand-written, test-local fakes for `IHostedMeetingService`, `ISiteStatusBoard`,
`ILiveMeetingsProvider`, `IRoomStore` and `IAuditLog` (internal classes in `Meet.Core.Tests/Routing/Fakes/`), plus
`FakePeerClient` (09) and `FakeTimeProvider`.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `StartAsync_CreateResultMatrix_MapsToOutcome` (`[Theory]`: {Automatic, picked home, picked other} × {success, site-full, not-accepting, bbb-unavailable, timeout} × other site {eligible, ineligible}) | `Meet.Core.Tests` (`Routing/MeetingStarterTests.cs`) | Automatic: next site silently, `Failed` when all fail; picked: `AskSwitch(picked, other, state)` or `NoSite`; success: `Ready` | P-16, P-21 |
| `StartAsync_PickedSiteFails_NeverCallsAnotherSite` | Core | `FakePeerClient` and local fake record exactly one create | W-80, G1 |
| `StartAsync_PickedSiteIneligibleAtSubmit_ReturnsAskSwitchWithoutAnyCreate` | Core | zero creates | P-16.2 |
| `StartAsync_AutomaticHomeLight_CreatesLocallyWithoutPlacementReason` | Core | local command, `PlacementReason` null | P-16.3, W-87 |
| `StartAsync_AutomaticHomeFull_CreatesAtPeerWithReasonSiteWasFull` | Core | `RemoteCreateRequest.PlacementReason` = `site Y was full` | W-87 |
| `StartAsync_AutomaticLocalCreateFails_TriesPeerWithNewMeetingId` | Core | second attempt has a different id | W-81, G6 |
| `StartAsync_NoSiteEligible_ReturnsNoSiteWithPerSiteStates` | Core | reasons dictionary | P-16.3, W-T77 |
| `StartAsync_AtCap_ReturnsCapReachedAndCreatesNothing` | Core | list = the user's meetings | W-41, W-42 |
| `StartAsync_CapCountsUnconfirmedLocalRoomsAndRecentRemoteStarts` | Core | room row not yet in `GetLocalAsync` counts; remote started 20 s ago not in feed counts; 61 s later it doesn't | G2 |
| `StartAsync_PeerFeedStale_CountsLocalOnly` | Core | stale peer's meetings ignored | P Q-11 |
| `StartAsync_OwnerOfOthersMeeting_DoesNotCountTowardsCap` | Core | creator only | W-40 |
| `StartAsync_TwoConcurrentStartsSameUserAtCapMinusOne_SecondReturnsCapReached` | Core | serialised | P-17.5, G3 |
| `StartAsync_TwoUsersConcurrently_RunInParallel` | Core | second user not blocked by the first's slow create | G3 |
| `StartAsync_RemoteCreate_SendsHashOnlyNeverPlainPassword` | Core | `FakePeerClient` request: hash verifies with `IRoomPasswordHasher.Verify`; no member equals the plain text; hasher called once for two attempts | X-13, W-83, G4 |
| `StartMeetingInput_ToString_RedactsRoomPassword` / `RemoteCreateRequest_ToString_RedactsHash` / `JoinLinkRequestDto_ToString_RedactsAttempt` | Core / `Meet.Peer.Tests` | secret absent from `ToString()` | G5 |
| `StartAsync_RemoteUnreachableFast_RetriesOnceWithSameMeetingId` | Core | two calls, same id; W-A30 "retried and succeeded" on success | P-4.6, P-8.5, G9 |
| `StartAsync_RemoteTimeout_NotRetried` | Core | one call | G9 |
| `StartAsync_AbandonedCreateThenSuccessElsewhere_EndsAbandonedOnce` | Core | one `EndMeetingAsync` for the abandoned (site, id); not repeated on the next start | P-8.6, G8 |
| `StartAsync_AbandonedEndFails_OnlyLogged` | Core | start still `Ready` | P-8.6 |
| `StartAsync_DefiniteRefusal_IsNotTreatedAsAbandoned` | Core | 409 site-full → no end sent | G8 |
| `StartAsync_InvalidInput_ReturnsInvalidWithoutRoutingOrHashing` | Core | errors; no create, no hash | W-70 |
| `StartAsync_PresentationWrongSignature_ReturnsInvalidAtHome` | Core | 30 MB never sent | B-35, W-72 |
| `StartAsync_PeerFailure_WritesOnePeerCallFailedAuditWithActingUser` | Core | one W-A30 row, user = organiser, details `Create meeting to web app X timed out` | P-20.3 |
| `JoinAsync_LocalOwner_ReturnsModeratorRedirect` | Core (`Meetings/MeetingGatewayTests.cs`) | `Redirect(_, Moderator)` | W-60 |
| `JoinAsync_RemoteCacheSaysOwnerHostSaysPasswordRequired_ReturnsPasswordRequired` | Core | P-9.5 | W-62 |
| `JoinAsync_RemoteWrongPassword_ReturnsWrongPasswordAndNoAudit` | Core | no audit row | W-68, G10 |
| `JoinAsync_Remote429_ReturnsBlockedWithRetryAfter` | Core | `RetryAfter` from header | X-5 |
| `JoinAsync_Remote404_ReturnsEnded` | Core | W-67 | W-T43 |
| `JoinAsync_RemoteTimeout_ReturnsUnavailableAndAuditsW_A30` | Core | `Unavailable(x)`, one W-A30 | W-T44 |
| `EndAsync_RemoteNotFound_ReturnsEnded` / `EndAsync_RemoteUnreachable_ReturnsUnavailableAndAudits` / `EndAsync_RemoteForbidden_ReturnsNotAllowed` | Core | P-10.3 mapping | P-10.3 |
| `CreateMeetingAsync_WithPresentation_SendsMeetingJsonPartAndFilePart` | `Meet.Peer.Tests` (stub `HttpMessageHandler`) | part names, JSON camelCase, file name safe | P-8.1 |
| `CreateMeetingAsync_JoinUrlOnOtherHost_ReturnsInvalidResponse` | Peer | `https://evil/…` and `http://y.bbb.internal/…` refused | G11 |
| `CreateMeetingAsync_409SiteFull_ReturnsProblemWithCode` | Peer | `PeerFailure(Problem, 409, "site-full")` | P-4.4 |
| `CreateMeetingAsync_Server503_IsNotRetried` | Peer | handler called once | P-4.6 |
| `GetJoinLinkAsync_429_MapsRetryAfter` | Peer | seconds → `TimeSpan` | P-9.2 |
| `EndMeetingAsync_404MeetingNotFound_ReturnsSuccessTrue` | Peer | P-10.3 | X-14 |
| `PeerClient_JoinCalls_NeverLogUrlOrAttempt` | Peer (log capture) | no `joinUrl`, attempt or `api/join` text | P-9.4 |
| `CreateMeeting_CrossSite_RoomOnlyAtHostAndJoinUrlOnHostBbb` | `Meet.Web.Tests` (Integration, `PeerPairFixture`, `FakeBbbServer` at host) | host room row; caller has none; URL host `y.bbb.internal` | P-17.1, P-17.2 |
| `CreateMeeting_ActingUserNotOrganiserInAd_Returns403NotOrganiser` | Web (Integration) | caller-side roles ignored | P-3.2, W-17 |
| `CreateMeeting_Presentation30MiBExactly_Accepted` / `CreateMeeting_BodyOverLimit_Returns413TooLarge` | Web (Integration, real Kestrel in the fixture) | 31,457,280-byte file → 201; MaxBytes + 1 MB + 1 → 413 `too-large` | P-4.8, PRP 11 G1 |
| `CreateMeeting_RenamedExe_Returns400AndNoRoom` | Web (Integration) | host re-validates | B-35 |
| `CreateMeeting_SameIdSameActor_Returns201AndCreatesNothingNew` | Web (Integration) | one room, one BBB create | P-8.5 |
| `CreateMeeting_SameIdOtherActor_Returns409MeetingExists` | Web (Integration) | — | P-4.4 |
| `CreateMeeting_HostNotAccepting_409` / `_HostFull_409SiteFull` / `_HostBbbDown_503` / `_BbbFails_502AndNoRoomOrFile` | Web (Integration) | P-8.2, P-8.3 | P-21 |
| `CreateMeeting_Started_AuditedOnceAtHostWithViaSite` | Web (Integration) | host W-A10 has `ViaSite = x`; caller has no W-A10 | P-20.1 |
| `JoinLinks_Owner_ModeratorAndAttemptIgnored` / `_NonOwnerNoAttempt_403PasswordRequired` / `_WrongAttempt_403WrongPassword` / `_FiveWrong_429WithRetryAfter` / `_MeetingEnded_404AndRoomDeleted` / `_UnknownUser_403UserNotAllowed` | Web (Integration) | P-9.2 order | P-9, P-21 |
| `End_Owner_204RoomDeleted` / `End_AdminNotOwner_204AuditedByAdmin` / `End_Other_403` / `End_Unknown_404` | Web (Integration) | P-10.3; one W-A11 at host | X-14, W-101 |
| `CrossSite_AttemptsJoinUrlsAndHash_NotInAnyLog` | Web (Integration, log capture on both hosts) | none of: plain password, hash, attempt, join URL | W-140, G11 |
| `InternalMeetings_OnUserListener_Returns404` | Web (Integration) | P-1.5 | P-1.5 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation: no page yet (13/14 add them). Run the `PeerPairFixture` integration tests above and confirm in the test
output that two hosts on real Kestrel ports performed a create, a join and an end over mutual TLS.
- [ ] `dotnet test tests/Meet.Web.Tests --filter "FullyQualifiedName~CreateMeeting_CrossSite"` passes.

Lab (needs PRP 21, the lab and peer certificates; run Y first, then X; record under *Deviations* until done):
- [ ] With site X stopped for new meetings (PRP 16's Stop, or a helper from `deploy/lab/proofs/` owned by 22), start
      on Automatic at X: the room is at Y and Live now at both sites shows it within about 15 s; join from X as owner
      (moderator) and as another user with the room password (viewer).
- [ ] Kill Meet Y mid-create (`docker stop`): X's dialog shows Failed/AskSwitch per the choice; after Y returns, no
      orphan room remains at Y after 5 minutes.

## 7. Anti-patterns

- Don't switch from a picked site without the user's click (W-80). Don't try a site twice in one start except the
  single same-id retry (G9).
- Don't send, log or keep the plain room password beyond `StartAsync`; don't put a join URL anywhere but the
  `Location` header the page returns (PRP 13/14).
- Don't read the cap from `GetLocalAsync` only, and don't call the peer for the cap (P-7.3); use rows, the cached
  feed and the recent list (G2).
- Don't trust the caller at the host: no role, creator or owner flag from the body or headers other than the acting
  user's GUID resolved in AD (P-3.2).
- Don't audit a join, a wrong password or a 404 as a peer failure (G10). Don't audit the same change at both sites.
- Don't create `ManageOutcome<T>` methods for owners/password/participants/accepting here; 15 and 16 add them.
- Don't build HTML or texts in the starter: it returns `StartOutcome`; PRP 14 renders.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | P Q-1: on Automatic, may a full site take a meeting when no site is under the threshold? | no | No: full sites are skipped; `NoSite` (P-16.3, canvas) | you |
| 2 | P Q-11: cap counting when the peer feed is stale | no | Local rows + this starter's recent remote starts only; a stale peer may hide one meeting | you |
| 3 | W-84: reason-specific titles when the picked site is unavailable or not taking new meetings | no | Yes: `Site Y is now unavailable`, `Site Y isn't taking new meetings`, bodies adjusted (proposed wording in `UiText`) | you |
| 4 | Automatic retry of a remote create (P-4.6 allows it for create) | no | Once, same id, only after a fast transport failure (< 10 s), never after a timeout (G9) | you |
| 5 | Placement reason after the user accepts AskSwitch (picked home was full, started on the other) | no | No reason recorded: the user chose the site; reasons are for Automatic fallback only (W-87) | you |
| 6 | Host's AD says the organiser is no longer an organiser (group removed since sign-in) | no | `Failed` in the dialog; logged at Warning; the next sign-in removes New meeting (W-10) | you |
| 7 | How long to remember abandoned creates and recent remote starts | no | 10 minutes and 60 seconds (BBB ends an unjoined meeting after 5 minutes; a feed pull is ≤ 15 s + 10 s) | — |

## Contract gaps raised by this PRP

1. **`StartOutcome.NoSite(...)` and the outcome records have no member lists in `contracts.md`.** This PRP defines
   `NoSite(SiteId? Picked, IReadOnlyDictionary<SiteId, SiteState> Reasons)`, and the members of `JoinOutcome`,
   `EndOutcome` and `ManageOutcome<T>` (§ 5). Write them into § 3.2/§ 3.3 in the same piece of work. **Resolved:**
   contracts § 3.3 (`StartOutcome`) and § 4.7 (outcome records) now carry these members.
2. **`ManageOutcome<T>` vs `ManageResult<T>`.** § 3.2 lists `ManageOutcome<T>` with owner 12 (extended by 15), while
   § 4.6 describes `ManageResult<T>` (host side) as PRP 15's but § 3.2 has no row for it. This PRP creates
   `ManageOutcome<T>` (home side, the gateway's result) with the members above so 15 and 16 compile against one
   shape; PRP 15 creates `ManageResult<T>` and adds its § 3.2 row. **Resolved:** contracts § 3.2 now has the
   `ManageResult<T>` row (owner 15).
3. **`PeerFailure` carries no field errors.** A host 400 `invalid-request` lists `errors` (P-4.4), but
   `PeerFailure` (09) has only `Code`. This PRP maps a remote 400 to one generic error (G15). If PRP 14 needs the
   host's field errors, add `IReadOnlyList<ValidationError>? Errors` to `PeerFailure` (additive, owner 09).
4. **`UiText` texts not in the W-T catalogue:** placement reasons (W-87/W-A10 examples) and the W-84 variants. Add
   them to `web-app-spec.md` § 15 as proposed W-T rows (next free ids) so the catalogue stays the single list (X-9).
5. **P-8.5 owner.** `contracts.md` § 3.2 gives `HostedMeetingService` (10) the create, and § 8 gives the route to 12;
   P-8.5's idempotent retry is host logic, so it belongs to `CreateAsync` (10). Task 10 verifies it; record the owner
   in § 4.6's comment.

## Deviations

