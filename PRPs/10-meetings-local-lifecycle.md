---
id: 10-meetings-local-lifecycle
title: Meetings at this site — create, join, end, callback, backstop
status: ready
depends_on: [04-directory-ldaps, 05-bbb-api-client, 06-web-shell-design-system, 08-site-status-router]
group: 2
milestone: v1
confidence: 7/10
---

# PRP 10 — Meetings at this site — create, join, end, callback, backstop

> `depends_on`: **04** — `IDirectoryService.GetUserAsync` (roles, enabled flag, display name; throws
> `DirectoryUnavailableException`), `FakeDirectory`. **05** — `IBbbApiClient` (create, `BuildJoinUrl`, end,
> `getMeetingInfo`), `BbbMeetingSummary.HasEnded`, `BbbOptions.CallbackBaseUrl`, `FakeBbbServer`. **06** — the host
> (`Program.cs`, `ServiceRegistration`, `appsettings.json`, `MeetWebApplicationFactory`), the user listener and
> forwarded headers (X-17). **08** — `IAcceptingMeetingsState`, `ILocalSiteMonitor` (+ `IBbbMeetingsObserver`, called
> after each successful `getMeetings`), `LoadLevels.IsOverThreshold`, `StatusOptions`. Also PRP 02's records
> (`Room`, `NewRoom`, `MeetingId`, `RoomSettings`, `MeetingEndReason`, `JoinRole`, `MeetingInputRules`,
> `IAttemptLimiter`/`SlidingWindowAttemptLimiter`, `ActorRef`, `AuditEntry`, `UiText`) and PRP 03's `IRoomStore`,
> `IAuditLog`, `TempDatabase`.

## 1. Goal

A meeting can live and die at this site, correctly and exactly once. At the end of this PRP:
`HostedMeetingService` creates a room and its BBB meeting in the B-17 order with every P-8.2 refusal, signs join
links with the role the hosting site decides itself (owner → moderator without a password; others → room password
with a per-user-per-room rate limit → viewer), and ends meetings for owners and admins; `MeetingEndHandler` is the
single idempotent end routine that writes W-A11 once; BBB's end-of-meeting callback at
`/bbb/meeting-ended/{id}?token=…` ends the room once and only with its token; `RoomReconciler` deletes rooms whose
meeting vanished from two consecutive successful `getMeetings` replies and ends Meet-origin orphans; and a start-up
sweep removes rooms left from before a restart. All of it runs against `FakeBbbServer`, `FakeDirectory` and a real
encrypted `TempDatabase`. The pages (13–16) and the peer endpoints (12, 15) call these services; they are not here.

**Definition of done**
- [ ] Every type contracts §3.2 and §3.13 give to PRP 10 exists, one public type per file: `IHostedMeetingService`,
      `HostedMeetingService`, `HostCreateCommand`, `HostCreateResult`, `HostJoinResult`, `HostEndResult`,
      `IMeetingEndHandler`, `MeetingEndHandler`, `IRoomPasswordHasher`, `EndCallbackToken`, `RoomReconciler`,
      `IdentityRoomPasswordHasher`, `StartupSweepService`, `MeetingEndedEndpoint`, `MeetingOptions`.
- [ ] `IHostedMeetingService` declares only the three 10 members (`CreateAsync`, `GetJoinLinkAsync`, `EndAsync`);
      PRP 15 adds its three (C-1).
- [ ] Create: success, every refusal in P-8.2 order, BBB failure removes the room, idempotent repeat (P-8.5) — tests pass.
- [ ] Join matrix (owner / viewer / wrong / blocked / ended / AD disabled / caller role ignored) passes.
- [ ] Callback: valid once; replay, wrong room, wrong token, no room → 200 and no change — tests pass.
- [ ] End is idempotent and W-A11 is written exactly once per meeting, whatever path ends it.
- [ ] Reconciler: grace, two-miss, failure deletes nothing, orphan after two sightings — tests pass.
- [ ] No log record in any test contains a room password, attempt, hash, callback token or join URL.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations* (lab proofs are PRP 22's).

## 2. Why

- This is the heart of "rooms are one-off": a room exists only while its meeting runs and is deleted when it ends,
  by the callback with `getMeetings` as the backstop (*Doc › Web App › Rooms*, *Meetings*, *BBB API client*,
  *User flows* 2, 3, 5). Every join decision is made here by the hosting site (*Trust between the web apps*).
- Unblocks **11** (presentation file on create and its deletion in the end handler), **12** (local branch of the
  gateway and starter; peer endpoints call these services), **13** (Join), **14** (Ready dialog's moderator link),
  **15** (manage operations added to the same service), **16** (admin End), **22** (callback proofs).
- Design: *Doc › Web App › Rooms* (*Where room data lives*), *Meetings*, *User flows* 2 (step 3), 3, 4 (host side),
  5, 6; *BBB API client*; *Data model (sketch)*; *Trust between the web apps*; canvas `AccessCode.dc.html`
  (wrong password and blocked texts W-T40/W-T42), `NewRoom.dc.html` (`startState` Ready → moderator join),
  `FlowMap.dc.html` ("Meeting ends … room deleted"). Rules W-60 – W-68, W-85, W-87, W-100 – W-106, W-140, B-11,
  B-17, B-20 – B-33, P-8.2 – P-8.5, P-9.2, P-10.3, P-19.4, X-3, X-5, X-13, X-19.

## 3. Scope

**In scope**
- Host-side services in `Meet.Core.Meetings` and `Meet.Core.Security` (contracts §3.2 rows owned by 10, §4.6).
- `IdentityRoomPasswordHasher` (`Meet.Web.Infrastructure`), `MeetingEndedEndpoint` (`Meet.Web.BbbEndpoints`),
  `StartupSweepService` (`Meet.Web.Background`), `MeetingOptions` (`Meet.Core.Options`).
- `UiText` additions for W-A10, W-A11, W-A15 and orphan details if PRP 02 did not add them.
- Logging configuration so the callback token never reaches a log (G1).

**Explicitly out of scope** (and the PRP that owns it instead)
- Presentation validation, storage, the signed fetch URL, `TooLarge`, deleting the file after commit and the B-37
  folder sweep — **PRP 11** (it extends `CreateAsync`, `MeetingEndHandler` and `StartupSweepService`).
- Choosing the site, the cap, cross-site create/join/end, `IMeetingGateway`, the peer endpoints `POST
  /internal/meetings`, `join-links`, `end`, abandoned-create cleanup (P-8.6) — **PRP 12**.
- Owners, room password change, who's in (`ReplaceOwnersAsync`, `ChangeRoomPasswordAsync`, `GetParticipantsAsync`,
  `ManageResult<T>`) — **PRP 15**.
- The Join button, room password dialog and messages — **PRP 13**; New meeting page — **PRP 14**; admin End — **PRP 16**.
- `getMeetings` scheduling and health — **PRP 08**; the BBB client — **PRP 05**.
- Proving the callback method, parameters, signature and reachability on 3.0.39 (L-1, L-2, T-7) — **PRP 22**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Lab AD with organiser/admin groups and test users | infra | `FakeDirectory` in every test |
| `meet.bbb.internal` certificate and bbb-web trusting System O's CA (O-7, X-19) | security (cert), us via PRP 18 (trust) | Callback tested in-process; lab proof is PRP 22 |
| Confirm the first-version feature list (W Q-21) | you | Builds the spec as written |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Types, seams | `PRPs/ai_docs/contracts.md` §3.2 (10 rows), §3.13 (10 rows), §4.2 (`IRoomStore`), §4.3, §4.4, §4.6, §5, §7 (`Meet:Meetings:*`), §9 (`/bbb/meeting-ended`) |
| Decisions | X-3 (route), X-5 (rate limit), X-13 (hash format), X-19 (callback base URL) |
| Create | `bbb-integration.md` B-11, B-12, B-17; `peer-and-routing.md` P-8.2 (order of checks), P-8.3, P-8.5; `web-app-spec.md` W-82, W-83, W-87, W §9.2 |
| Join | B-18 – B-22; P-9.2 (order), P-9.6 (superseded by X-5); W-60 – W-68 |
| End, callback, backstop | B-23 – B-33; W-100 – W-106; P-10.3; P-19.4; W Q-22 |
| Audit | W §13 rows W-A10, W-A11, W-A15; B-33 (`OrphanMeetingEnded`); P-20.1 (once, at the host, "via site X") |
| Design doc | `docs/architecture.html` › Web App › "Rooms" (+ "Where room data lives"), "Meetings", "User flows" › "2. Start a new meeting" (step 3), "3. Join a meeting at your own site", "4. Join a meeting hosted at the other site" (host part), "5. Leave or end a meeting", "BBB API client" (third bullet: the callback and its token), "Data model (sketch)" (Rooms and Meetings rows; meetingID paragraph), "Meeting screen (BBB client)" › "To decide" (`endWhenNoModerator`) |
| Canvas | `design/meet-canvas/AccessCode.dc.html` (`renderVals()` wrong/blocked texts), `NewRoom.dc.html` (`startState` = Ready: "Join meeting" as moderator), `FlowMap.dc.html` |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §3.2, §3.7, §3.8, §4.2, §4.6 | Exact signatures |
| `src/Meet.Core/Meetings/*` (02) | `Room.IsOwner`, `NewRoom`, `MeetingInputRules` (its exact method names), `MeetingEndReason` |
| `src/Meet.Core/Security/IAttemptLimiter.cs`, `SlidingWindowAttemptLimiter.cs` (02) | Limiter semantics: does `Check` after the Nth `RecordFailure` report blocked? |
| `src/Meet.Core/Persistence/IRoomStore.cs`, `src/Meet.Data/Stores/RoomStore.cs` (03) | Transactions; `EndAsync` returns null when no row was deleted (and then writes no audit); `ConsumeEndCallbackTokenAsync` |
| `src/Meet.Core/Bbb/*`, `src/Meet.Bbb/BbbApiClient.cs` (05) | Results, `HasEnded`, retry behaviour |
| `src/Meet.Core/Status/*` (08) | Monitor, accepting state, `LoadLevels.IsOverThreshold`, observer contract |
| `src/Meet.Core/Text/UiText.cs` (02) | Audit detail texts |
| `src/Meet.Web/Program.cs`, `Composition/ServiceRegistration.cs`, `appsettings.json` (06) | Pipeline, DI, log levels |
| `tests/Meet.Testing/**` | `TempDatabase`, `FakeDirectory`, `FakeBbbServer`, `MeetWebApplicationFactory` |

### Library / API notes
| Package / API | Used for |
| --- | --- |
| `Microsoft.AspNetCore.Identity.PasswordHasher<TUser>` (in the ASP.NET Core shared framework, `Microsoft.Extensions.Identity.Core` 10.0.x) — `HashPassword(user, password)`, `VerifyHashedPassword(user, hash, attempt)` → `Failed / Success / SuccessRehashNeeded`; V3 format = PBKDF2 (HMAC-SHA512, 100 000 iterations by default since .NET 7) | `IdentityRoomPasswordHasher` (X-13). Meet.Web references the shared framework already, so no package is added |
| `System.Security.Cryptography.RandomNumberGenerator.GetBytes(32)`, `SHA256.HashData`, `CryptographicOperations.FixedTimeEquals`, `System.Buffers.Text.Base64Url.EncodeToString` (.NET 9+) | `EndCallbackToken` (B-23) |
| ASP.NET Core rate limiting: `services.AddRateLimiter(o => o.AddPolicy("bbb-callback", ctx => RateLimitPartition.GetFixedWindowLimiter(ip, _ => new FixedWindowRateLimiterOptions { PermitLimit = 30, Window = 1 min, QueueLimit = 0 })))`, `app.UseRateLimiter()`, `.RequireRateLimiting("bbb-callback")`, `OnRejected` | Callback limit (B-25.6) |
| Minimal APIs `MapMethods(pattern, ["GET","POST"], handler)`, route constraint `{meetingId:guid}`, `.AllowAnonymous()`, `.DisableAntiforgery()` | `MeetingEndedEndpoint` |
| `Microsoft.Extensions.TimeProvider.Testing` — `FakeTimeProvider` | Grace, windows, blocks |

### Known gotchas
```
# CRITICAL G1 — ASP.NET Core's hosting diagnostics log every request line WITH the query string at Information:
#   "Request starting HTTP/1.1 GET http://…/bbb/meeting-ended/<id>?token=<token>…" (category
#   Microsoft.AspNetCore.Hosting.Diagnostics). That writes the single-use token to the container log (B-6, CLAUDE.md).
#   PRP 06 sets "Logging:LogLevel:Microsoft.AspNetCore.Hosting.Diagnostics": "Warning" in appsettings.json; verify
#   it is there (add it if not) and assert it with a log-capture test (Callback_AnyOutcome_TokenNeverLogged). Never enable UseHttpLogging/W3C logging. PRP 11's presentation
#   URL has the same problem and relies on this setting.

# CRITICAL G2 — W-A11 exactly once. Callback, backstop, owner end and admin end can race for the same room.
#   The guarantee is IRoomStore.EndAsync: one transaction that deletes the row and writes the audit, returning null
#   when there was no row (03). MeetingEndHandler builds the AuditEntry from a FindAsync read first; if EndAsync
#   returns null, another path won — return false and write nothing. Never write the audit yourself after EndAsync.

# CRITICAL G3 — the start-up sweep must not eat a room created a moment ago. The first getMeetings reply can be
#   REQUESTED before a create completes and ARRIVE after it. The sweep only ends started rooms with
#   StartedUtc < the sweep's own start time (process start) and deletes unstarted rooms with CreatedUtc < that time.

# CRITICAL G4 — the 5th wrong password. With X-5 (5 wrong in 15 min → blocked 5 min) decide the 5th try's answer
#   explicitly: RecordFailure, then Check; if now blocked, audit W-A15 ONCE (the transition) and return
#   Blocked(retryAfter). Refused tries during the block never call RecordFailure again (no extension, no second
#   audit). A correct password during the block is refused (W-64). Read PRP 02's limiter for whether Check after
#   the 5th RecordFailure already reports blocked; adapt, do not re-implement the limiter.

# G5 — check order matters and is normative. Create: P-8.2 (organiser → valid → accepting → BBB healthy → not full →
#   id unused). Join: P-9.2 (room → user in AD → owner → rate limit → attempt → getMeetingInfo → sign). Tests assert
#   order with inputs that fail two checks at once.

# G6 — idempotent create (P-8.5) is "same meetingId + same acting user + room started and still running".
#   Anything else with an existing id → MeetingExists. BBB's own duplicateWarning (05 G6) covers the BBB side.
#   Serialise CreateAsync with one SemaphoreSlim per site so check-then-insert cannot race (creates are rare).

# G7 — a create that timed out may still have created the BBB meeting. After Unavailable (the client already
#   retried once, B-12) delete the room and return BbbUnavailable; the meeting, if it exists, is a Meet-origin
#   orphan: B-33 ends it after two sightings, and BBB ends it after 5 minutes anyway (B-29).

# G8 — the callback is anonymous and reachable by anyone who can reach meet.bbb.internal. It must reveal nothing:
#   always 200 with an empty body, same timing path for every outcome (hash + constant-time compare happen in
#   ConsumeEndCallbackTokenAsync even when the room does not exist is NOT required — but never return early with a
#   different status). Reject tokens longer than 64 characters before hashing (a 32-byte base64url token is 43).

# G9 — all callbacks come through the local HAProxy, so after ForwardedHeaders (X-17) the "source address" of every
#   callback is the same (the VM's own path from bbb-web). B-25.6's 30/min per address is then a per-site limit.
#   That is acceptable (more than 30 meeting ends a minute is not a v1 load; the backstop catches the rest), and the
#   rejection must still answer 200 (OnRejected sets 200, empty body) so BBB sees nothing different.

# G10 — malformed stored hash. PasswordHasher.VerifyHashedPassword throws FormatException for a hash that is not
#   base64. A hash arriving from a peer (P-8.1) is validated on create: non-empty, base64, first byte 0x01 (V3
#   marker) → otherwise Invalid. Verify still wraps FormatException → false + one Error log (never the hash).

# G11 — BBB's notFound on end is success (B-28, 05 G7: BbbEnded(WasRunning:false)). Any other ApiError or Unavailable
#   on end → the room stays and the caller gets BbbUnavailable.

# G12 — the end handler runs inside an IBbbMeetingsObserver call (reconciler) and inside request handlers. It must
#   not call ILocalSiteMonitor.CheckAsync (deadlock on 08's gate) and must not call BBB (the caller already did).

# NOT problems — do not defend against them:
#   - A removed owner keeps the BBB moderator role until they rejoin (B §9). Nothing to do here.
#   - Join links are reusable until the meeting ends (B §9); they are returned, never stored or logged.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ===== CREATED: src/Meet.Core/Meetings/ (namespace Meet.Core.Meetings) — contracts §3.2, §4.6 =====
public sealed record HostCreateCommand(MeetingId Id, string Name, UserRef Creator, IReadOnlyList<Guid> OtherOwnerIds,
    string RoomPasswordHash, RoomSettings Settings, PresentationUpload? Presentation, string? PlacementReason, ActorRef Actor);
// PresentationUpload is PRP 11's record (Meet.Core.Presentations). If PRP 11 is not done yet, it does not exist:
// see Task 2 — create HostCreateCommand WITHOUT the Presentation member and PRP 11 adds it (Contract gaps 1).

public abstract record HostCreateResult
{
    private HostCreateResult() { }
    public sealed record Created(Room Room, Uri ModeratorJoinUrl) : HostCreateResult;
    public sealed record NotOrganiser : HostCreateResult;
    public sealed record Invalid(IReadOnlyList<ValidationError> Errors) : HostCreateResult;
    public sealed record NotAccepting : HostCreateResult;
    public sealed record BbbUnavailable : HostCreateResult;
    public sealed record SiteFull : HostCreateResult;
    public sealed record MeetingExists : HostCreateResult;
    public sealed record TooLarge : HostCreateResult;                  // produced by PRP 11 only
    public sealed record BbbFailed(string MessageKey) : HostCreateResult;
}
public abstract record HostJoinResult
{
    private HostJoinResult() { }
    public sealed record Joined(Uri JoinUrl, JoinRole Role) : HostJoinResult;
    public sealed record PasswordRequired : HostJoinResult;
    public sealed record WrongPassword : HostJoinResult;
    public sealed record Blocked(TimeSpan RetryAfter) : HostJoinResult;
    public sealed record NotFound : HostJoinResult;
    public sealed record UserNotAllowed : HostJoinResult;
    public sealed record BbbUnavailable : HostJoinResult;
}
public enum HostEndResult { Ended, NotFound, NotAllowed, BbbUnavailable }

public interface IHostedMeetingService                                 // 10's members only; 15 adds three (C-1)
{
    Task<HostCreateResult> CreateAsync(HostCreateCommand command, CancellationToken cancellationToken);
    Task<HostJoinResult> GetJoinLinkAsync(MeetingId id, Guid actor, string? roomPasswordAttempt, SiteId? viaSite, CancellationToken cancellationToken);
    Task<HostEndResult> EndAsync(MeetingId id, Guid actor, SiteId? viaSite, CancellationToken cancellationToken);   // owner or admin (W-101)
    // viaSite (contracts §4.6 rule): peer endpoints pass PeerRequestContext.CallingSite, the home-side gateway null
}
public sealed class HostedMeetingService : IHostedMeetingService
{
    public HostedMeetingService(IRoomStore rooms, IDirectoryService directory, IBbbApiClient bbb,
        IMeetingEndHandler endHandler, IRoomPasswordHasher hasher, IAttemptLimiter roomPasswordLimiter,
        IAcceptingMeetingsState accepting, ILocalSiteMonitor monitor, ISiteDirectory sites, IAuditLog audit,
        IOptions<BbbOptions> bbbOptions, IOptions<LoadLevelOptions> levels, IOptions<StatusOptions> status,
        TimeProvider time, ILogger<HostedMeetingService> logger);
}
public interface IMeetingEndHandler
{
    Task<bool> EndAsync(MeetingId id, MeetingEndReason reason, ActorRef actor, CancellationToken cancellationToken);  // true = ended now
}
public sealed class MeetingEndHandler : IMeetingEndHandler { }        // B-27; PRP 11 adds the file delete after commit
public sealed class RoomReconciler : IBbbMeetingsObserver { }         // B-31 – B-33

// ===== CREATED: src/Meet.Core/Security/ =====
public interface IRoomPasswordHasher { string Hash(string password); bool Verify(string hash, string attempt); }   // X-13
public static class EndCallbackToken                                   // B-23
{
    public static (string Token, byte[] Hash) Create();                // 32 random bytes → base64url (43 chars); SHA-256 of its UTF-8
    public static byte[] Hash(string token);
    public static bool Matches(byte[] storedHash, string token);       // CryptographicOperations.FixedTimeEquals
}

// ===== CREATED: src/Meet.Core/Options/MeetingOptions.cs — contracts §7 =====
public sealed class MeetingOptions                                     // "Meet:Meetings"
{
    public int MaxLiveMeetingsPerOrganiser { get; set; } = 2;          // W-40 (read by 12)
    public int RoomPasswordFailures { get; set; } = 5;                 // X-5
    public int RoomPasswordWindowMinutes { get; set; } = 15;
    public int RoomPasswordBlockMinutes { get; set; } = 5;
    public int ReconcileGraceSeconds { get; set; } = 30;               // B-31
    // WhoIsInLimit (20) is added by PRP 15
}

// ===== CREATED: src/Meet.Web =====
// Infrastructure/IdentityRoomPasswordHasher.cs : IRoomPasswordHasher over PasswordHasher<object>
// BbbEndpoints/MeetingEndedEndpoint.cs         : static Map(IEndpointRouteBuilder) — B-25
// Background/StartupSweepService.cs            : IBbbMeetingsObserver, runs once (W-106, G3); PRP 11 extends (B-37)

// ===== USED =====
// IRoomStore (03): AddAsync, FindAsync, ListAsync, GetPasswordHashAsync, MarkStartedAsync, DeleteUnstartedAsync,
//                  ConsumeEndCallbackTokenAsync, EndAsync
// IAuditLog (03): WriteAsync — only for W-A15 and OrphanMeetingEnded (no room row involved)
// IBbbApiClient (05); IDirectoryService (04); IAcceptingMeetingsState, ILocalSiteMonitor, LoadLevels (08)
```

### Task list — in order
1. **CREATE** `src/Meet.Core/Options/MeetingOptions.cs` + validator (02's pattern): all values ≥ 1;
   `RoomPasswordBlockMinutes ≤ RoomPasswordWindowMinutes × 4` (sanity); `ReconcileGraceSeconds` 5–600.
2. **CREATE** `src/Meet.Core/Meetings/HostCreateCommand.cs`, `HostCreateResult.cs`, `HostJoinResult.cs`,
   `HostEndResult.cs`, `IHostedMeetingService.cs`, `IMeetingEndHandler.cs`. `GetJoinLinkAsync` and `EndAsync` take
   `SiteId? viaSite` before the token (contracts §4.6 `viaSite` rule). If `Meet.Core.Presentations
   .PresentationUpload` does not exist yet (PRP 11 runs after 10), create `HostCreateCommand` without the
   `Presentation` member and leave `TooLarge` unused; PRP 11 adds the member (record it in *Deviations*).
3. **CREATE** `src/Meet.Core/Security/IRoomPasswordHasher.cs`, `EndCallbackToken.cs`.
4. **USE** PRP 02's audit texts — do not add parallel ones: `UiText.AuditMeetingStarted(name, SiteId, placementReason)`
   (W-A10, W-87), `UiText.AuditMeetingEnded(name, SiteId, MeetingEndReason)` (W-A11; also the B-33 orphan detail with
   `MeetingEndReason.Orphan`), `UiText.AuditRoomPasswordBlocked(name)` (W-A15), `UiText.AuditViaSite(details, via)`
   (P-20.1). If one is missing, add it to `UiText` with its W-A id in a comment (contracts §3.10 lists 10).
5. **CREATE** `src/Meet.Core/Meetings/MeetingEndHandler.cs` (pseudocode).
6. **CREATE** `src/Meet.Core/Meetings/HostedMeetingService.cs` (+ internal `MeetingLog.cs`, `[LoggerMessage]`
   event ids 10000–10099) (pseudocode). `GetJoinLinkAsync` and `EndAsync` put `viaSite` into `ActorRef.ViaSite` of
   the W-A15 and W-A11 entries they cause, so a peer-initiated join block or end carries "via site X" (P-20.1).
7. **CREATE** `src/Meet.Core/Meetings/RoomReconciler.cs` (pseudocode).
8. **CREATE** `src/Meet.Web/Infrastructure/IdentityRoomPasswordHasher.cs` (G10).
9. **CREATE** `src/Meet.Web/BbbEndpoints/MeetingEndedEndpoint.cs` (pseudocode) and **MODIFY** `Program.cs` (06):
   `AddRateLimiter` policy `bbb-callback` (G9), `app.UseRateLimiter()` after routing, `MeetingEndedEndpoint.Map(app)`.
10. **CREATE** `src/Meet.Web/Background/StartupSweepService.cs` (pseudocode, G3).
11. **CHECK** `src/Meet.Web/appsettings.json` (06) has `"Microsoft.AspNetCore.Hosting.Diagnostics": "Warning"` under
    `Logging:LogLevel` (G1); add it only if missing.
12. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` (Integration points).
13. **CREATE** the tests of §6.
14. **UPDATE** `docs/test-plan.md` — lab cases `TP-MEET-01` (local create → appears in Live now → owner joins as
    moderator, other user joins with the room password as viewer), `TP-MEET-02` (each end path deletes the room within
    one cycle: End for everyone, moderator End in BBB, last person leaves (≈ 1 min), nobody joins (5 min)),
    `TP-MEET-03` (restart Meet with a meeting running elsewhere ended → room gone after start). PRP 22 runs the
    callback-specific proofs (L-1, L-2).
15. **RUN** §6; tick §1; set `status: done`.

### Pseudocode for the non-obvious parts
```csharp
// HostedMeetingService.CreateAsync — B-17, P-8.2, P-8.3, P-8.5
await _createLock.WaitAsync(ct);                                         // G6
try
{
    var creator = await _directory.GetUserAsync(cmd.Creator.ObjectGuid, ct);  // DirectoryUnavailableException propagates (→ 503)
    if (creator is null || !creator.Enabled || !creator.Roles.HasFlag(UserRoles.Organiser))
        return new HostCreateResult.NotOrganiser();                       // P-8.2 step 1 (host decides, W-17)
    var errors = Validate(cmd);                                           // MeetingInputRules: name, owner count ≤ 20 incl. creator;
    if (errors.Count > 0) return new HostCreateResult.Invalid(errors);    // + hash format (G10); plain password was checked at home (W-83)
    if (!_accepting.Current.Accepting) return new HostCreateResult.NotAccepting();
    var local = _monitor.Current;
    if (!local.BbbHealthy || !Staleness.IsFresh(local.CheckedAtUtc, local.CheckedAtUtc, Now, StaleAfter))
        return new HostCreateResult.BbbUnavailable();
    if (LoadLevels.IsOverThreshold(local, _levels)) return new HostCreateResult.SiteFull();
    var existing = await _rooms.FindAsync(cmd.Id, ct);
    if (existing is not null)                                             // P-8.5
        return existing.Creator.ObjectGuid == cmd.Creator.ObjectGuid && existing.StartedUtc is not null
               && await IsStillRunningAsync(existing.Id, ct)
            ? new HostCreateResult.Created(existing, ModeratorUrl(existing, creator.User))
            : new HostCreateResult.MeetingExists();
    var owners = await ResolveOwnersAsync(creator.User, cmd.OtherOwnerIds, ct);   // AD by GUID; unknown/disabled → Invalid("owners")
    if (owners is HostCreateResult.Invalid bad) return bad;
    var (token, tokenHash) = EndCallbackToken.Create();
    var now = Now;
    await _rooms.AddAsync(new NewRoom(/* Room fields: Id, HostSite = home, Name.Trim(), Creator = creator.User,
        Owners (creator first), Settings, CreatedUtc = now, StartedUtc = null, PlacementReason, PresentationName = null */,
        RoomPasswordHash: cmd.RoomPasswordHash, EndCallbackTokenHash: tokenHash, PresentationFilePath: null), ct);
    var callback = new Uri(_bbb.CallbackBaseUrl, $"/bbb/meeting-ended/{cmd.Id}?token={token}");   // X-3, X-19; token not logged
    var result = await _bbbClient.CreateMeetingAsync(new BbbCreateMeetingRequest(cmd.Id, name, cmd.Settings, callback,
        PresentationUrl: null, PresentationName: null, Site: home), ct);                        // PRP 11 fills the two
    switch (result)
    {
        case BbbResult<BbbCreated>.Success:
            var started = Now;
            await _rooms.MarkStartedAsync(cmd.Id, started, new AuditEntry(started, home, cmd.Actor,
                AuditEventType.MeetingStarted, cmd.Id, name,
                WithVia(UiText.AuditMeetingStarted(name, home, cmd.PlacementReason), cmd.Actor)), ct);   // W-A10, W-87, P-20.1
            var room = (await _rooms.FindAsync(cmd.Id, ct))!;
            return new HostCreateResult.Created(room, ModeratorUrl(room, creator.User));
        case BbbResult<BbbCreated>.ApiError e:
            await _rooms.DeleteUnstartedAsync(cmd.Id, ct);  MeetingLog.CreateFailed(..., e.MessageKey);
            return new HostCreateResult.BbbFailed(e.MessageKey);
        default:                                                          // Unavailable (G7)
            await _rooms.DeleteUnstartedAsync(cmd.Id, ct);  MeetingLog.CreateFailed(..., "unavailable");
            return new HostCreateResult.BbbUnavailable();
    }
    // If MarkStartedAsync throws after BBB SUCCESS: best-effort _bbbClient.EndMeetingAsync(id), DeleteUnstartedAsync,
    // log Error, rethrow (the caller answers 500; nothing half-created is left).
}
finally { _createLock.Release(); }
// ModeratorUrl(room, user) = _bbbClient.BuildJoinUrl(new BbbJoinRequest(room.Id, user, JoinRole.Moderator, AsGuest: false, room.Name))
// IsStillRunningAsync(id) = getMeetingInfo SUCCESS && !Summary.HasEnded
```

```csharp
// HostedMeetingService.GetJoinLinkAsync — P-9.2, W-60 – W-65, X-5, B-21
var room = await _rooms.FindAsync(id, ct);
if (room is null) return new HostJoinResult.NotFound();                                    // 1
var user = await _directory.GetUserAsync(actor, ct);                                        // 2 (Unavailable exception → 503)
if (user is null || !user.Enabled) return new HostJoinResult.UserNotAllowed();
JoinRole role;
if (room.IsOwner(actor)) role = JoinRole.Moderator;                                         // 3: attempt ignored (W-62)
else
{
    var key = $"{actor:D}:{id}";                                                            // per user AND room (W-64)
    var check = _limiter.Check(key);
    if (!check.Allowed) return new HostJoinResult.Blocked(check.RetryAfter);                // 4: no RecordFailure (G4)
    if (string.IsNullOrEmpty(roomPasswordAttempt)) return new HostJoinResult.PasswordRequired();
    var hash = await _rooms.GetPasswordHashAsync(id, ct);
    if (hash is null) return new HostJoinResult.NotFound();                                 // ended meanwhile
    if (!_hasher.Verify(hash, roomPasswordAttempt))
    {
        _limiter.RecordFailure(key);
        var after = _limiter.Check(key);
        if (after.Allowed) { MeetingLog.WrongRoomPassword(_logger, id, actor); return new HostJoinResult.WrongPassword(); }
        var blockedBy = new ActorRef(user.User, viaSite);                                   // P-20.1
        await _audit.WriteAsync(new AuditEntry(Now, home, blockedBy, AuditEventType.RoomPasswordBlocked,
            id, room.Name, WithVia(UiText.AuditRoomPasswordBlocked(room.Name), blockedBy)), ct);   // W-A15, once per block
        return new HostJoinResult.Blocked(after.RetryAfter);
    }
    _limiter.Reset(key);                                                                    // §8 Q4
    role = JoinRole.Viewer;
}
var info = await _bbbClient.GetMeetingInfoAsync(id, ct);                                    // 5 (B-21)
switch (info)
{
    case BbbResult<BbbMeetingInfo>.Success s when !s.Value.Summary.HasEnded: break;
    case BbbResult<BbbMeetingInfo>.Success:
    case BbbResult<BbbMeetingInfo>.ApiError { MessageKey: "notFound" }:
        await _endHandler.EndAsync(id, MeetingEndReason.Backstop, ActorRef.System, ct);     // room gone at once (B-21)
        return new HostJoinResult.NotFound();
    default: return new HostJoinResult.BbbUnavailable();                                    // other ApiError / Unavailable
}
var url = _bbbClient.BuildJoinUrl(new BbbJoinRequest(id, user.User, role,                    // 6: AD display name, GUID userID
    AsGuest: role == JoinRole.Viewer && room.Settings.WaitingRoom, room.Name));             // B-16
return new HostJoinResult.Joined(url, role);                                                // never logged (B-6)
// ActorRef.System = new ActorRef(null, null) — use 02's helper if it has one.
```

```csharp
// HostedMeetingService.EndAsync — W-101, B-28, P-10.3
var room = await _rooms.FindAsync(id, ct);
if (room is null) return HostEndResult.NotFound;                       // callers treat as success (P-10.3)
var user = await _directory.GetUserAsync(actor, ct);
if (user is null || !user.Enabled) return HostEndResult.NotAllowed;
MeetingEndReason reason;
if (room.IsOwner(actor)) reason = MeetingEndReason.Owner;              // owner wins over admin (detail "by an owner")
else if (user.Roles.HasFlag(UserRoles.Admin)) reason = MeetingEndReason.Admin;
else return HostEndResult.NotAllowed;
var ended = await _bbbClient.EndMeetingAsync(id, ct);
if (ended is not BbbResult<BbbEnded>.Success) return HostEndResult.BbbUnavailable;     // G11: the room stays
await _endHandler.EndAsync(id, reason, new ActorRef(user.User, viaSite), ct);          // at once, no wait for the callback; P-20.1
return HostEndResult.Ended;                                                             // also when another path won the race
```

```csharp
// MeetingEndHandler.EndAsync — B-27, W-103, W-105, G2, G12
var room = await _rooms.FindAsync(id, ct);
if (room is null) return false;                                        // no-op, idempotent
var now = Now;
var type = reason == MeetingEndReason.Admin ? AuditEventType.MeetingEndedByAdmin : AuditEventType.MeetingEnded;
var audit = new AuditEntry(now, home, actor, type, id, room.Name,
    WithVia(UiText.AuditMeetingEnded(room.Name, home, reason), actor));   // WithVia: UiText.AuditViaSite when actor.ViaSite is set
var ended = await _rooms.EndAsync(id, now, reason, audit, ct);         // one tx: Meetings.EndedUtc/EndReason, audit, owners, room
if (ended is null) return false;                                       // another path won (G2)
MeetingLog.MeetingEnded(_logger, id, reason);
// PRP 11 adds here, AFTER commit: if (ended.PresentationFilePath is not null) delete it; failure → log, the sweep removes it.
return true;
```

```csharp
// RoomReconciler.OnMeetingsAsync — B-31 – B-33 (called only after a SUCCESSFUL getMeetings, 08)
var now = Now;
var reply = meetings.Where(m => m.Id is not null).ToDictionary(m => m.Id!.Value);
var rooms = await _rooms.ListAsync(ct);
foreach (var room in rooms.Where(r => r.StartedUtc is not null))
{
    if (now - room.StartedUtc!.Value <= Grace) { _misses.Remove(room.Id); continue; }   // B-31 grace
    var gone = !reply.TryGetValue(room.Id, out var m) || m.HasEnded;
    if (!gone) { _misses.Remove(room.Id); continue; }
    var count = _misses[room.Id] = _misses.GetValueOrDefault(room.Id) + 1;
    if (count >= 2) { await _endHandler.EndAsync(room.Id, MeetingEndReason.Backstop, ActorRef.System, ct); _misses.Remove(room.Id); }
}
foreach (var stale in _misses.Keys.Except(rooms.Select(r => r.Id)).ToList()) _misses.Remove(stale);   // ended elsewhere
var roomIds = rooms.Select(r => r.Id).ToHashSet();
foreach (var m in reply.Values.Where(m => !m.HasEnded && !roomIds.Contains(m.Id!.Value)
             && m.Metadata.GetValueOrDefault("bbb-origin") == MeetDefaults.BbbOrigin
             && m.Metadata.GetValueOrDefault("bbb-origin-site") == home.Value))            // B-33: only Meet's, only ours
{
    var seen = _orphans[m.Id!.Value] = _orphans.GetValueOrDefault(m.Id.Value) + 1;
    if (seen < 2) continue;
    var result = await _bbbClient.EndMeetingAsync(m.Id.Value, ct);
    if (result is BbbResult<BbbEnded>.Success)
        await _audit.WriteAsync(new AuditEntry(now, home, ActorRef.System, AuditEventType.OrphanMeetingEnded, m.Id, m.Name,
            UiText.AuditMeetingEnded(m.Name, home, MeetingEndReason.Orphan)), ct);
    _orphans.Remove(m.Id.Value);
}
// Drop orphan counters for ids not in this reply. Counters are in memory (contracts §6 last paragraph).
// Meetings without Meet's metadata are never ended (B-33). A failed getMeetings never reaches here (B-32).
```

```csharp
// MeetingEndedEndpoint — B-25, X-3, G1, G8, G9
app.MapMethods("/bbb/meeting-ended/{meetingId:guid}", ["GET", "POST"], async (Guid meetingId, HttpRequest req,
        IRoomStore rooms, IMeetingEndHandler end, ILogger<MeetingEndedEndpointLog> log, CancellationToken ct) =>
    {
        var id = new MeetingId(meetingId);
        var token = req.Query["token"].ToString();
        var extra = req.Query.Keys.Where(k => k != "token").Order().ToArray();               // names only, for L-1 evidence
        MeetingLog.CallbackReceived(log, req.Method, id, extra);                             // never the token or values
        if (req.Query.TryGetValue("meetingID", out var bbbId) && !string.Equals(bbbId, id.ToString(), StringComparison.OrdinalIgnoreCase))
        { MeetingLog.CallbackRejected(log, id, "meetingID mismatch"); return Results.Ok(); }
        if (token.Length is 0 or > 64 || !await rooms.ConsumeEndCallbackTokenAsync(id, token, ct))   // constant-time in the store
        { MeetingLog.CallbackRejected(log, id, "no room or token mismatch"); return Results.Ok(); }
        await end.EndAsync(id, MeetingEndReason.Callback, ActorRef.System, ct);
        return Results.Ok();                                                                 // always 200, empty body
    })
   .AllowAnonymous().DisableAntiforgery().RequireRateLimiting("bbb-callback");
// Rate limiter OnRejected: context.HttpContext.Response.StatusCode = 200; one Warning per window (G9).
// MeetingEndedEndpointLog: use the endpoint class itself as the logger category (static class → ILoggerFactory.CreateLogger("Meet.Web.BbbEndpoints.MeetingEndedEndpoint")).
```

```csharp
// StartupSweepService : IBbbMeetingsObserver — W-106, G3 (runs on the FIRST successful getMeetings only)
private readonly DateTime _startedUtc;  private int _done;               // set in the ctor from TimeProvider
public async Task OnMeetingsAsync(IReadOnlyList<BbbMeetingSummary> meetings, CancellationToken ct)
{
    if (Interlocked.Exchange(ref _done, 1) == 1) return;
    var live = meetings.Where(m => m.Id is not null && !m.HasEnded).Select(m => m.Id!.Value).ToHashSet();
    foreach (var room in await _rooms.ListAsync(ct))
    {
        if (room.StartedUtc is null && room.CreatedUtc < _startedUtc)
            await _rooms.DeleteUnstartedAsync(room.Id, ct);                // a create interrupted by the restart
        else if (room.StartedUtc < _startedUtc && !live.Contains(room.Id))
            await _endHandler.EndAsync(room.Id, MeetingEndReason.Backstop, ActorRef.System, ct);
    }
    // PRP 11 adds B-37 here: delete presentations/ folders with no room row.
}
```

### Integration points
| Concern | Change |
| --- | --- |
| DI (`ServiceRegistration`) | `AddOptions<MeetingOptions>().Bind("Meet:Meetings").ValidateOnStart()`; `AddSingleton<IRoomPasswordHasher, IdentityRoomPasswordHasher>()`; `AddSingleton<IMeetingEndHandler, MeetingEndHandler>()`; `AddSingleton<IHostedMeetingService>(sp => new HostedMeetingService(…, roomPasswordLimiter: new SlidingWindowAttemptLimiter(options.RoomPasswordFailures, Window, Block, time), …))` (one limiter instance for this policy, 02); `AddSingleton<RoomReconciler>()` + `AddSingleton<IBbbMeetingsObserver>(sp => sp.GetRequiredService<RoomReconciler>())`; same pattern for `StartupSweepService`. Stores are whatever lifetime 03 registered: if 03's stores are scoped, resolve them through `IServiceScopeFactory` inside the singletons |
| Pipeline (`Program.cs`, 06) | `AddRateLimiter` (`bbb-callback`), `UseRateLimiter()`, `MeetingEndedEndpoint.Map(app)` on the user listener (PRP 09's `PeerListenerOnlyFilter` keeps it off the peer listener) |
| Config (`appsettings.json`, 06) | `Logging:LogLevel:Microsoft.AspNetCore.Hosting.Diagnostics = Warning` (G1); `Meet:Meetings` defaults live in code |
| Peer API (12, 15) | Endpoints map `HostCreateResult` / `HostJoinResult` / `HostEndResult` to P-4.4 codes; they pass `ActorRef.ViaSite` in `HostCreateCommand.Actor` and `PeerRequestContext.CallingSite` as `viaSite` to `GetJoinLinkAsync` / `EndAsync` (contracts §4.6) |
| Pages (13–16) | Through `IMeetingGateway` (12), never directly for remote rooms |
| Presentations (11) | Extends `HostCreateCommand`, `CreateAsync` (validate, save, `TooLarge`, URL), `MeetingEndHandler` (file delete), `StartupSweepService` (B-37) |

## 6. Validation loop

Conforms to PRP 01. Service tests use `TempDatabase` (real encrypted SQLite, `[Trait("Category","Integration")]`),
`FakeDirectory`, `FakeBbbServer` behind the real `BbbApiClient`, `FakeTimeProvider`, and a stub
`ILocalSiteMonitor` / `IAcceptingMeetingsState` (hand-written fakes in the test project).

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `CreateAsync_ValidOrganiser_SavesRoomCreatesMeetingAuditsAndReturnsModeratorLink` | Core.Tests | room started, `Meetings` history row, one W-A10 with `{name}, on site Y`, BBB create recorded with `meetingEndedURL` = `{CallbackBaseUrl}/bbb/meeting-ended/{id}?token=…`, join URL role MODERATOR | B-17, W-87 |
| `CreateAsync_PlacementReason_InAuditDetails` | Core.Tests | ` (site X was full)` | W-87 |
| `CreateAsync_ViaPeer_DetailsSayVia` | Core.Tests | `ActorRef.ViaSite = x` | P-20.1 |
| `CreateAsync_NotOrganiserInAd_NotOrganiser` (caller claims nothing; AD says participant) | Core.Tests | nothing stored, no BBB call | P-8.2, W-17 |
| `CreateAsync_DisabledCreator_NotOrganiser` | Core.Tests | — | P-8.2 |
| `CreateAsync_InvalidName_Invalid` / `_TooManyOwners_Invalid` / `_UnknownOtherOwner_Invalid` / `_MalformedHash_Invalid` | Core.Tests | field errors | W-70, G10 |
| `CreateAsync_NotAccepting_NotAccepting` | Core.Tests | — | P-8.2, P-15.2 |
| `CreateAsync_BbbUnhealthy_BbbUnavailable` | Core.Tests | — | P-8.2 |
| `CreateAsync_OverThreshold_SiteFull` | Core.Tests | 120 people | P-8.2 |
| `CreateAsync_TwoFailingChecks_ReportsTheEarlierInOrder` (`[Theory]`: not-organiser + not-accepting → NotOrganiser; not-accepting + full → NotAccepting; unhealthy + full → BbbUnavailable) | Core.Tests | — | G5 |
| `CreateAsync_SameIdSameCreatorRunning_ReturnsCreatedWithoutNewRoom` | Core.Tests | one room, one audit, BBB create count unchanged | P-8.5 |
| `CreateAsync_SameIdOtherCreator_MeetingExists` | Core.Tests | — | P-8.2 |
| `CreateAsync_BbbApiError_DeletesRoomReturnsBbbFailed` | Core.Tests | no room, no history, no W-A10 | B-17 |
| `CreateAsync_BbbUnavailable_DeletesRoomReturnsBbbUnavailable` | Core.Tests | client retried once (05), room gone | B-12, G7 |
| `CreateAsync_ConcurrentSameId_OneRoom` | Core.Tests | 2 parallel → one Created, one Created-or-MeetingExists | G6 |
| `CreateAsync_NeverSendsPasswordOrHashToBbb` | Core.Tests | FakeBbbServer parameters contain neither | W-140 |
| `GetJoinLinkAsync_Owner_ModeratorIgnoresAnyAttempt` (wrong attempt sent) | Core.Tests | Joined, MODERATOR, no guest | W-60, W-62 |
| `GetJoinLinkAsync_NonOwnerNoAttempt_PasswordRequired` | Core.Tests | no failure recorded | P-9.2 |
| `GetJoinLinkAsync_NonOwnerRightPassword_Viewer` | Core.Tests | VIEWER; `fullName` = AD display name; `userID` = GUID | W-61, W-65 |
| `GetJoinLinkAsync_WaitingRoomOn_ViewerIsGuestOwnerIsNot` | Core.Tests | — | B-16 |
| `GetJoinLinkAsync_WrongPassword_WrongPassword` | Core.Tests | — | W-61 |
| `GetJoinLinkAsync_FifthWrongInWindow_BlockedAndAuditedOnce` | Core.Tests | 5th → Blocked(≈5 min); one W-A15; 6th (right password) → Blocked, still one W-A15 | X-5, W-64, W-68, G4 |
| `GetJoinLinkAsync_AfterBlockExpires_RightPasswordJoins` (advance 5 min) | Core.Tests | — | X-5 |
| `GetJoinLinkAsync_WrongTriesOutsideWindow_NotBlocked` (4 tries, advance 16 min, 4 more) | Core.Tests | — | X-5 |
| `GetJoinLinkAsync_BlockIsPerUserAndRoom` | Core.Tests | user A blocked in room 1; A in room 2 and B in room 1 unaffected | W-64 |
| `GetJoinLinkAsync_MeetingEndedInBbb_NotFoundAndRoomDeleted` | Core.Tests | `MarkEnded` in fake → NotFound; room gone; one W-A11 | B-21 |
| `GetJoinLinkAsync_MeetingNotFoundInBbb_NotFoundAndRoomDeleted` | Core.Tests | — | B-21 |
| `GetJoinLinkAsync_CreatedNotJoinedYet_Joins` (`running=false`) | Core.Tests | — | B-21 |
| `GetJoinLinkAsync_AdDisabledUser_UserNotAllowed` / `_UnknownUser_UserNotAllowed` | Core.Tests | — | P-9.2 |
| `GetJoinLinkAsync_DirectoryDown_Throws` | Core.Tests | `DirectoryUnavailableException` | P-3.2 |
| `GetJoinLinkAsync_NoRoom_NotFound` | Core.Tests | — | P-9.2 |
| `GetJoinLinkAsync_AdminNotOwner_ViewerWithPassword` | Core.Tests | admins are not moderators | W-15 |
| `EndAsync_Owner_EndsInBbbDeletesRoomAuditsOwner` | Core.Tests | W-A11 `ended by an owner` | W-101 |
| `EndAsync_AdminNotOwner_AuditsMeetingEndedByAdmin` | Core.Tests | — | W-117 |
| `EndAsync_NeitherOwnerNorAdmin_NotAllowed` | Core.Tests | room kept, no BBB call | P-10.3 |
| `EndAsync_BbbNotFound_StillDeletesRoom` | Core.Tests | — | B-28 |
| `EndAsync_BbbUnavailable_RoomStays` | Core.Tests | — | B-28, G11 |
| `EndAsync_Twice_SecondNotFoundAndOneAudit` | Core.Tests | — | W-105 |
| `EndHandler_ConcurrentCallbackAndBackstop_OneAudit` | Core.Tests | 10 parallel `EndAsync` → 1 true, 9 false, 1 W-A11 | G2, W-105 |
| `EndHandler_NoRoom_NoOp` | Core.Tests | — | B-27 |
| `Callback_ValidToken_EndsOnce` (MeetWebApplicationFactory, real endpoint) | Web.Tests | 200 empty; room gone; W-A11 `ended in BBB`, user System | B-25, W-102 |
| `Callback_Replay_200NoChange` | Web.Tests | second identical call: 200, still one audit | B-25 |
| `Callback_TokenOfOtherRoom_200NoChange` | Web.Tests | — | B-25 |
| `Callback_WrongToken_200NoChange` / `_MissingToken_` / `_TooLongToken_` | Web.Tests | — | B-25, G8 |
| `Callback_NoRoom_200` | Web.Tests | — | B-25 |
| `Callback_Post_Works` | Web.Tests | — | B-25.2 |
| `Callback_ExtraParametersAndMatchingMeetingId_Accepted` / `_MismatchingMeetingId_Ignored` | Web.Tests | — | B-25.2 |
| `Callback_NonGuidPath_404` | Web.Tests | route constraint | X-3 |
| `Callback_31stRequestInAMinute_200NoChange` | Web.Tests | rate limited, still 200 | B-25.6, G9 |
| `Callback_AnyOutcome_TokenNeverLogged` (capture all categories incl. `Microsoft.AspNetCore.*`) | Web.Tests | token string absent from every record | G1, B-6 |
| `Callback_Logs_MethodAndParameterNames` | Web.Tests | `GET`, `["meetingID"]` — for L-1 | PRP 22 |
| `Reconciler_WithinGrace_NothingEnded` | Core.Tests | started 20 s ago, missing → kept | B-31 |
| `Reconciler_MissingOnce_Kept_MissingTwice_Ended` | Core.Tests | W-A11 `found ended (backstop)` | B-31, W-104 |
| `Reconciler_MissingThenBack_CounterReset` | Core.Tests | miss, present, miss → kept | B-31 |
| `Reconciler_ListedButEnded_CountsAsMissing` | Core.Tests | `hasBeenForciblyEnded` | B-31 |
| `Reconciler_FailedGetMeetings_DeletesNothing` (through `LocalSiteMonitor` with FakeBbbServer failing 5 times) | Core.Tests | room kept | B-32, P-19.4, P-21 |
| `Reconciler_OrphanSeenTwice_EndedAndAudited` | Core.Tests | BBB `end` called once; one `OrphanMeetingEnded` | B-33 |
| `Reconciler_OrphanOfOtherSiteOrNoMetadata_NeverEnded` | Core.Tests | — | B-33 |
| `Reconciler_UnstartedRoom_Ignored` | Core.Tests | create in progress | B-31 |
| `StartupSweep_FirstReply_EndsStaleRoomsDeletesUnstarted` | Web.Tests | — | W-106 |
| `StartupSweep_RoomCreatedAfterStart_Kept` | Web.Tests | G3 | G3 |
| `StartupSweep_SecondReply_DoesNothing` | Web.Tests | — | W-106 |
| `EndCallbackToken_Create_43CharsBase64UrlAndMatchingHash` / `_Matches_WrongToken_False` | Core.Tests | — | B-23 |
| `IdentityRoomPasswordHasher_RoundTrip_AndV3Marker` / `_MalformedHash_FalseNoThrow` | Web.Tests | first byte 0x01 | X-13, G10 |
| `MeetingsSource_NoSecretsLogged` (`SourceScanner` over `src/Meet.Core/Meetings/**`, `src/Meet.Web/BbbEndpoints/**`: no logger call argument named `token`, `attempt`, `password`, `hash`, `joinUrl`) | Web.Tests | — | CLAUDE.md |
| `MeetingOptions_Defaults_MatchContracts` | Core.Tests | 2 / 5 / 15 / 5 / 30 | contracts §7 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation: `dotnet run --project src/Meet.Web` (fakes). Until PRPs 13/14 exist there is no page; drive the service
through the `Meet.Web.Tests` end-to-end test `Lifecycle_CreateJoinCallback_RoomGone` (create → owner link → viewer
link with password → POST the callback URL captured from `FakeBbbServer` → room gone, one W-A10, one W-A11).
- [ ] That test passes and its captured logs contain no token, password or join URL.

Lab (after PRP 21; PRP 22 records the callback proofs). On lab VM Y with a lab organiser:
- [ ] `TP-MEET-01` – `TP-MEET-03` pass once PRP 14's page exists (or through the peer API after PRP 12); listed under
      *Deviations* until then.

## 7. Anti-patterns

- Don't log, store or return in an error a room password, attempt, hash, callback token or join URL (B-6, W-140).
- Don't take the caller's word for a role; look the actor up in AD and use this site's rows (W-17, P-3.2).
- Don't write W-A11 outside `IRoomStore.EndAsync`'s transaction or more than once (G2).
- Don't delete anything on a failed `getMeetings` (B-32); don't end non-Meet meetings (B-33).
- Don't send `endWhenNoModerator` or end meetings for any reason outside W-100 (W Q-10).
- Don't answer the callback with anything but 200 and an empty body (B-25.5).
- Don't create a room after calling BBB; the room (with the token hash) is saved first (B-17).
- Don't reuse a meeting id across sessions or retry create with a new id (B-11, B-12).
- Don't create `IMeetingGateway`, peer endpoints or presentation code here (C-1; 12, 11).
- Don't call `ILocalSiteMonitor.CheckAsync` from a request or the end handler (G12, P-13.5).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Does BBB 3.0.39 sign `meetingEndedURL` (B OQ-3, L-1, W Q-22)? | no | Rely on Meet's own single-use token (B-26); verify any signature in addition only if PRP 22 finds one | lab proof (PRP 22) |
| 2 | Callback method and extra parameters on 3.0.39 (L-1) | no | GET and POST accepted; extra parameters tolerated; `meetingID` must match when present | lab proof (PRP 22) |
| 3 | Meet-origin BBB meetings with no room (B OQ-11) | no | End after two consecutive sightings and audit `OrphanMeetingEnded` | you |
| 4 | Does a correct room password reset the failure count? | no | Yes (`Reset` on success); a block still runs to its end | you |
| 5 | The 5th wrong try's answer | no | `Blocked` (W-T42) on the try that triggers the block (G4) | you |
| 6 | `endWhenNoModerator` (W Q-10, B OQ-2) | no | Off; not sent | you |
| 7 | Second end, callback or backstop for a deleted room (W-105) | no | No-op that succeeds; one W-A11 | — |
| 8 | Callback limit and reply (B OQ-13) | no | 30 a minute per source address (effectively per site, G9); rejected requests also get 200 | — |
| 9 | Grace before the backstop counts a miss (B-31) | no | 30 s (`Meet:Meetings:ReconcileGraceSeconds`) | — |
| 10 | Audit a failed create (B-17 says "audits the failure"; W §13 has no such event) | no | Structured log only (`MeetingLog.CreateFailed` with the messageKey); no audit row | you |
| 11 | Joins and failed tries audited (P Q-9, W-68) | no | Not audited; a block is (W-A15) | you |

## Contract gaps raised by this PRP

1. **`HostCreateCommand.Presentation`** names PRP 11's `PresentationUpload`, which does not exist when PRP 10 runs
   (11 depends on 10). Resolution: 10 creates the record without that member; 11 adds it. **Resolved:** contracts
   §4.6 marks the member "(added by 11)".
2. **"via site X" for end and join over the peer API (P-20.1).** `IHostedMeetingService.EndAsync(MeetingId, Guid,
   CancellationToken)` takes only a GUID, so the host cannot record "via site X" in W-A11 for a peer-initiated end
   (P-10.3), nor W-A15 for a peer-initiated join. Proposed fix: add `SiteId? viaSite` to `EndAsync` and
   `GetJoinLinkAsync` (PRP 12 passes `PeerRequestContext.CallingSite`). **Resolved:** contracts §4.6 now has
   `SiteId? viaSite` on both and the `viaSite` rule; §5 above implements it.
3. **No audit event for a failed create** (B-17 step 5) and `MeetingEndReason.CreateFailed` has no user: 10 never
   uses it. Either add an `AuditEventType` (for example `MeetingStartFailed`) or drop `CreateFailed`.
4. **Meeting id reuse (B-11).** `IRoomStore` has no way to ask whether a `Meetings` history row exists for an id, so a
   peer could (in theory) reuse an ended meeting's id; `MarkStartedAsync` would then fail on the primary key after BBB
   created the meeting. The create path handles that failure (ends the BBB meeting, deletes the room), but a
   `Task<bool> MeetingIdUsedAsync(MeetingId)` on `IRoomStore` (03) would refuse it up front as `MeetingExists`.
5. **`HostCreateResult` and `HostJoinResult` have no directory-unavailable case;** `DirectoryUnavailableException`
   propagates and the endpoint/page maps it to 503 `directory-unavailable` / a generic message. State this in §4.6.
6. **`HostJoinResult` has no `BbbFailed`;** a non-`notFound` `ApiError` from `getMeetingInfo` maps to `BbbUnavailable`.
7. **`StartupSweepService` is an `IBbbMeetingsObserver`**, not a hosted service, so it runs exactly on the first
   successful reply (contracts §5 "once at start, after the first successful getMeetings"). Contracts §3.13 lists it
   under `.Background`; keep the folder, note the shape.
8. **Logging configuration** `Microsoft.AspNetCore.Hosting.Diagnostics = Warning` (G1) is set by PRP 06; contracts §7
   should list it as a required setting (10 and 11 rely on it to keep tokens out of logs).
9. **W §2 routes** `/callbacks/meeting-ended` and `/presentations/{token}` are superseded by X-3; check PRP 00 added
   the note.

## Deviations

(empty — filled while building)
