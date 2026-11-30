---
id: 02-core-domain
title: Core domain — sites, users, rooms, audit, text, options
status: ready
depends_on: [00-foundation-scaffold, 01-testing-strategy]
group: 1
milestone: v1
confidence: 8/10
---

# PRP 02 — Core domain — sites, users, rooms, audit, text, options

> `depends_on`: **00** — `src/Meet.Core` (empty, `AssemblyMarker`, packages `Microsoft.Extensions.Options`,
> `…DependencyInjection.Abstractions`, `…Logging.Abstractions` only), `tests/Meet.Core.Tests`, the analyzer policy
> and `BannedSymbols.txt` (no `DateTime.Now`). **01** — the tests use its helpers (`SourceScanner.RepositoryRoot`,
> `FixedOptionsMonitor<T>`) and conventions (§ 5.1); see PRP 01 Contract gap 2.

## 1. Goal

`src/Meet.Core` holds every shared record and pure rule that PRP 02 owns in `contracts.md`: sites and the site
directory built from configuration (never two hard-coded sites, P-1.1), users and roles, actors for audit, meeting
ids and the room/meeting records, the one input validator for meeting name, room password and owners, the audit
records and their display names and filter groups, every user-visible catalogue text (W-T01 … W-T102) and audit
detail text in `UiText`, the display formats in `DisplayFormat`, the `Meet` options with start-up validation and
`SecretFile`, and the in-memory sliding-window attempt limiter used for sign-in, change password and room
passwords. Nothing here does I/O except `SecretFile.Read` (contracts places it here). Later PRPs consume these
types and never create parallel ones.

**Definition of done**
- [ ] Every type with owner 02 in `contracts.md` §§ 3.1, 3.2 (records), 3.8 (records), 3.10, 3.11 (`MeetOptions`, `SiteOptions`, `PeerSiteOptions`, `SecretFile`) and `IAttemptLimiter`/`SlidingWindowAttemptLimiter`/`AttemptCheck` exists, one public type per file, namespace = folder.
- [ ] The extra public types this PRP needs (`SiteDirectory`, `MeetOptionsValidator`) exist and are added to `contracts.md` (Contract gaps 1, 2).
- [ ] `UiText` has one member per W-T row of `web-app-spec.md` § 15 and the W-A detail texts; `UiText_EveryCatalogueId_IsCovered` and `UiText_Text_EqualsCatalogue` pass.
- [ ] `MeetingInputRules` boundary tests pass (0/1/100/101 name, 3/4/128/129 password, 0/1/20/21 owners).
- [ ] `DisplayFormat` tests pass with `FakeTimeProvider` and a non-UTC zone.
- [ ] `SlidingWindowAttemptLimiter` window/block/reset/thread-safety tests pass.
- [ ] Options validation tests pass for every P-18 rule.
- [ ] `ArchitectureTests` (PRP 00) still pass: Core references no edge project and no new package.
- [ ] `tools/check-all.sh` passes.

## 2. Why

- Every web, data, peer and BBB PRP speaks in these types (`SiteId`, `MeetingId`, `UserRef`, `Room`, `AuditEntry`).
  Defining them once, in an I/O-free project, is what keeps C-1 (owner creates, others extend) and C-5 (wire types
  never leak inward) possible.
- X-9: every catalogue text has exactly one producer, so the canvas wording (*Canvas › all boards*) and the W-T
  catalogue cannot drift between pages.
- One validator (W-70, W Q-8) used by the home page, the peer endpoint and the host service means the same input is
  accepted or refused everywhere.
- P-1.1 / R-6: a third site is configuration. `ISiteDirectory` over `MeetOptions` is where that promise lives.
- Unblocks **03** (`Room`, `NewRoom`, `AuditEntry`, `AuditQuery`, `UserRef`), **04** (`UserRef`, `UserRoles`),
  **05** (`MeetingId`, `RoomSettings`, `JoinRole`, `SiteId`), **06**/**07** (`SignedInUser`, `UiText`, limiter),
  **08** onward.
- Design: *Doc › Web App › Users and roles*, *Data model (sketch)*, *Rooms*, *Admin page*; `web-app-spec.md` § 13
  (W-A), § 15 (W-T); `ui-conventions.md` U-4.4, U-12.

## 3. Scope

**In scope** (all in `src/Meet.Core`)
- `Meet.Core`: `MeetDefaults`.
- `.Sites`: `SiteId`, `SiteInfo`, `ISiteDirectory`, `SiteDirectory`.
- `.Users`: `UserRef`, `UserRoles`, `SignedInUser`, `ActorRef`.
- `.Meetings` (records only): `MeetingId`, `RoomSettings`, `Room`, `NewRoom`, `LiveMeeting`, `MeetingEndReason`,
  `JoinRole`, `Participant`, `MeetingParticipants`, `MeetingInputRules`, `ValidationError`, `OwnerChange`.
- `.Audit` (records): `AuditEventType`, `AuditEventGroup`, `AuditEventTypes`, `AuditEntry`, `AuditQuery`,
  `AuditPage`, `AuditRecord`.
- `.Text`: `UiText`, `DisplayFormat`.
- `.Options`: `MeetOptions`, `SiteOptions`, `PeerSiteOptions`, `MeetOptionsValidator`, `SecretFile`.
- `.Security`: `IAttemptLimiter`, `SlidingWindowAttemptLimiter`, `AttemptCheck`.
- Tests in `tests/Meet.Core.Tests`.

**Explicitly out of scope** (and the PRP that owns it instead)
- `IAuditLog` and every store port — **PRP 03**. `DatabaseOptions` — **03**; `DirectoryOptions` — **04**;
  `BbbOptions` — **05**; `WebOptions` — **06**; `AuthOptions` — **07**; `StatusOptions`/`LoadLevelOptions` — **08**;
  `PeerTlsOptions` — **09**; `MeetingOptions` — **10**; `PresentationOptions` — **11**; `SetupDisplayOptions` — **17**.
- Binding `Meet:` from configuration and registering options, `ISiteDirectory`, `TimeProvider` and limiter
  instances in DI — **PRP 06** (`ServiceRegistration`), which calls `MeetOptionsValidator` and `ValidateOnStart()`.
- Host-side meeting services, `HostCreateCommand`, `IRoomPasswordHasher`, `EndCallbackToken` — **PRP 10**.
- `AcceptingMeetingsSetting` and every `.Status`/`.Routing` type — **PRP 08** (but see PRP 03 Contract gap on
  `AcceptingMeetingsSetting`).
- `LiveNowOrdering` — **13**; `AuditMerge` — **17**; the W-A23 filter-summary text — **17**; texts a later page finds
  missing (W-84 titles, "Checked {n} seconds ago", durations) — the page PRP adds them to `UiText`/`DisplayFormat`.
- Using `UiText` in Razor views — **06, 07, 13–17**.

**External dependencies** (owned by you, security, infra, network, XA/YA/ZA, client, test or engineer — never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Final room-password rules (W Q-8) | you | Builds the default 4–128 |
| Display time zone for X, Y and Z users (W Q-16, U Q-10) | you | Default `UTC` (contracts § 7) |
| Audit retention (W Q-17) | security | Not used here (03) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Types, owners, purposes | `PRPs/ai_docs/contracts.md` § 3.1, § 3.2, § 3.8, § 3.10, § 3.11; rules C-3, C-4, C-6, C-7 |
| Config keys and defaults | `contracts.md` § 7 rows owned by 02 (`Meet:Site:*`, `Meet:Peers:n:*`, `Meet:DisplayTimeZone`) |
| Config shape and validation | `PRPs/ai_docs/peer-and-routing.md` **P-18** (contracts § 7 names win over P-18's sketch), P-1.1 |
| Roles additive, nested groups | `web-app-spec.md` W-10 … W-17 |
| Room data, history, audit | *Doc › Web App › Data model (sketch)*; `web-app-spec.md` W-87, W-103, W-140, W-142 |
| Validation | `web-app-spec.md` § 8.1 table, **W-70**, W-71, W-94, **W Q-8**; `ui-conventions.md` U Q-21 |
| Room settings defaults | `web-app-spec.md` § 8.1 (mute on, waiting room off), W Q-20 |
| Audit events, groups, details | `web-app-spec.md` **§ 13** (W-A01 … W-A30), W-121 group names; `bbb-integration.md` B-27, B-33; P-20.1 ("via site X") |
| Text catalogue | `web-app-spec.md` **§ 15** (W-T01 … W-T102); X-9 |
| Wording and formats | `ui-conventions.md` **U-12** (U-12.1 … U-12.5), U-4.4 (initials), U Q-22 (audit time), W-7, W-51 (owners line) |
| Rate limits that use the limiter | W-26, W-35, W-64 / X-5 |
| Canvas wording (straight apostrophes, `Owners: Sam Lee, Priya Nair · on site Y`, `09:31:04`) | `design/meet-canvas/Home.dc.html`, `Main.dc.html`, `AccessCode.dc.html`, `AdminAudit.dc.html` (`renderVals()` for state text) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Conventions (time, ids, UiText, one type per file) |
| `PRPs/ai_docs/contracts.md` §§ 0, 3.1–3.11, 4.1, 7 | Every signature here comes from there |
| `PRPs/ai_docs/web-app-spec.md` §§ 8.1, 13, 15 | Validation, audit, texts |
| `PRPs/01-testing-strategy.md` § 5.1 | Test conventions |
| `src/Meet.Core/Meet.Core.csproj` (PRP 00) | Must not gain a package |

### Library / API notes — pinned versions
| Package | Version | API used |
| --- | --- | --- |
| `Microsoft.Extensions.Options` | 10.0.15 | `IValidateOptions<T>`, `ValidateOptionsResult.Fail(IEnumerable<string>)`, `ValidateOptionsResult.Success` |
| BCL | .NET 10 | `TimeProvider.GetUtcNow()`, `TimeZoneInfo.FindSystemTimeZoneById` (IANA ids on Linux and, through ICU, on Windows), `TimeZoneInfo.ConvertTimeFromUtc`, `Guid.TryParseExact(s, "D", out g)`, `string.EnumerateRunes()`, `CultureInfo.InvariantCulture`, `Lock` (.NET 9+) |
| `Microsoft.Extensions.TimeProvider.Testing` | 10.11.1 (tests) | `FakeTimeProvider` |

### Known gotchas
```
# CRITICAL G1: Records compare IReadOnlyList<T> members BY REFERENCE. Two equal Rooms with separately built owner
#   lists are not ==. Never use record equality for Room/LiveMeeting/OwnerChange in logic; compare ids. Tests use
#   FluentAssertions BeEquivalentTo.
# CRITICAL G2: default(SiteId) and default(MeetingId) are valid struct values (Value null / Guid.Empty). Every
#   public method taking one validates it (ArgumentException) — a missing config value or JSON field must never
#   silently become site "" or meeting 00000000-….
# CRITICAL G3: Guid.ToString() is lowercase "D" already, but Guid.Parse accepts upper case, braces and "N" form.
#   MeetingId.Parse uses TryParseExact(…, "D") so "{…}" and 32-hex forms are refused; ToString() is always
#   lowercase "D" (B-11, P-4.3, C-7). Upper-case input is accepted and normalised (AD tools print upper case).
# G4: TimeZoneInfo.FindSystemTimeZoneById("Europe/Berlin") works on Windows only through ICU
#   (InvariantGlobalization=false, PRP 00) and on Linux only if tzdata is in the image (PRP 21 checks).
#   "UTC" is special-cased to TimeZoneInfo.Utc so the default never depends on either.
# G5: DateTime from EF (PRP 03) arrives Kind=Utc through its converter; from tests it may be Unspecified.
#   DisplayFormat treats Unspecified as UTC and throws ArgumentException for Kind=Local (a bug upstream).
# G6: String formats must use CultureInfo.InvariantCulture: "d MMM" in a de-DE culture gives "30 Nov." / "30 Dez".
#   The container runs with the invariant-like default culture but the workstation does not.
# G7: Configuration binding needs settable properties and a parameterless constructor: options are sealed CLASSES,
#   not positional records. Collection properties are getter-only List<T> initialised to [] (the binder fills the
#   existing list). If CA2227/CA1002 fire under latest-recommended, keep getter-only and change the type to
#   IList<T> backed by a List<T>; never NoWarn.
# G8: The binder binds "Meet:Peers:0:Id" — a JSON array in appsettings — into List<PeerSiteOptions>. An env var
#   form would be Meet__Peers__0__Id, but secrets/env are not used for these (X-12 is only about secrets).
# G9: The catalogue and canvas use STRAIGHT apostrophes (checked: no ’ or &rsquo; in design/meet-canvas/*.dc.html).
#   UiText uses straight ' everywhere (§ 8 Q1). Middle dot is U+00B7 with spaces (" · "); en dash in titles is
#   U+2013 ("Meet – Rooms", U-2.2, owned by 06).
# G10: SlidingWindowAttemptLimiter is a singleton shared by request threads: one lock per instance (System.Threading.Lock),
#   no async inside the lock, and periodic pruning so a stream of distinct keys (addresses) cannot grow memory
#   without bound.
```

## 5. Implementation blueprint

### Contracts used and created
All created here (C-1). Signatures follow `contracts.md`; members not named there are marked *(added)* and listed
under Contract gaps where they are public API.

```csharp
// src/Meet.Core/MeetDefaults.cs — extended by 05, 08, 10, 11 (add constants; never duplicate them elsewhere)
namespace Meet.Core;
public static class MeetDefaults
{
    public const string Separator = " · ";               // U-12.2
    public const int TokenBytes = 32;                     // B-23 (used by 10, 11)
    public const int MeetingNameMaxLength = 100;          // W-70
    public const int RoomPasswordMinLength = 4;           // W-70, W Q-8
    public const int RoomPasswordMaxLength = 128;         // W-70, W Q-8
    public const int MaxOwners = 20;                      // § 8.1 "at most 20 owners in total", creator included
    public const string DisplayTimeZone = "UTC";          // contracts § 7
}
```

```csharp
// .Sites
public readonly record struct SiteId
{
    private static readonly Regex s_pattern = new("^[a-z][a-z0-9-]{0,15}$", RegexOptions.CultureInvariant);  // or [GeneratedRegex]
    public string Value { get; }                          // lowercase, validated
    public static SiteId Parse(string value);             // trims; lower-cases ASCII; FormatException naming the value
    public static bool TryParse(string? value, out SiteId id);
    public string Label => Value.ToUpperInvariant();      // (added) "X" as in "site X" / "Site X" (U-12.1)
    public override string ToString() => Value;
}
public sealed record SiteInfo(SiteId Id, string DisplayName, string BbbHost, bool IsHome);
public interface ISiteDirectory
{
    SiteInfo Home { get; }
    IReadOnlyList<SiteInfo> Peers { get; }                // config order
    IReadOnlyList<SiteInfo> All { get; }                  // home first, then peers
    SiteInfo Get(SiteId id);                              // KeyNotFoundException naming the id
}
public sealed class SiteDirectory(IOptions<MeetOptions> options) : ISiteDirectory;   // (added; Contract gap 1)
```

```csharp
// .Users
public sealed record UserRef(Guid ObjectGuid, string Username, string DisplayName)
{
    public string Initials { get; }                       // U-4.4: first letters of first and last words, upper-case; "?" if none
}
[Flags] public enum UserRoles { None = 0, Organiser = 1, Admin = 2 }   // W-11 additive
public sealed record SignedInUser(UserRef User, UserRoles Roles, SiteId HomeSite, DateTime SignedInUtc)
{
    public bool IsAdmin => Roles.HasFlag(UserRoles.Admin);
    public bool IsOrganiser => Roles.HasFlag(UserRoles.Organiser);
}
public sealed record ActorRef(UserRef? User, SiteId? ViaSite)
{
    public static ActorRef System { get; } = new(null, null);         // (added) shown as "System" (U-12.5)
    public static ActorRef Of(UserRef user, SiteId? viaSite = null);  // (added)
    public bool IsSystem => User is null;
}
```

```csharp
// .Meetings
public readonly record struct MeetingId(Guid Value)
{
    public static MeetingId New();                        // Guid.NewGuid(); never Guid.Empty
    public static MeetingId Parse(string value);          // TryParseExact "D" (G3); FormatException
    public static bool TryParse(string? value, out MeetingId id);
    public override string ToString() => Value.ToString("D");   // lowercase
}
public sealed record RoomSettings(bool MuteOnJoin, bool WaitingRoom)
{
    public static RoomSettings Default { get; } = new(MuteOnJoin: true, WaitingRoom: false);   // § 8.1
}
public sealed record Room(MeetingId Id, SiteId HostSite, string Name, UserRef Creator, IReadOnlyList<UserRef> Owners,
    RoomSettings Settings, DateTime CreatedUtc, DateTime? StartedUtc, string? PlacementReason, string? PresentationName)
{
    public bool IsOwner(Guid objectGuid);                 // Owners.Any(o => o.ObjectGuid == objectGuid)
}
public sealed record NewRoom(Room Room, string RoomPasswordHash, byte[] EndCallbackTokenHash, string? PresentationFilePath);
public sealed record LiveMeeting(MeetingId Id, string Name, SiteId HostSite, UserRef Creator, IReadOnlyList<UserRef> Owners,
    DateTime StartedUtc, int Participants, string? PlacementReason);
public enum MeetingEndReason { Owner, Admin, Callback, Backstop, Orphan, CreateFailed }
public enum JoinRole { Moderator, Viewer }
public sealed record Participant(string FullName, JoinRole Role);
public sealed record MeetingParticipants(MeetingId Id, IReadOnlyList<Participant> People, RoomSettings StartedSettings);
public sealed record ValidationError(string Field, string Message);
public sealed record OwnerChange(IReadOnlyList<UserRef> Added, IReadOnlyList<UserRef> Removed, IReadOnlyList<UserRef> Current);
public static class MeetingInputRules
{
    public const string NameField = "Name";               // (added) field keys the pages and peer errors use
    public const string RoomPasswordField = "RoomPassword";
    public const string OwnersField = "Owners";
    public static string NormaliseName(string? name);     // Trim(); null → ""
    public static ValidationError? ValidateName(string? name);              // after trim: 1..100 runes, no control chars
    public static ValidationError? ValidateRoomPassword(string? password);  // NOT trimmed: 4..128 runes
    public static ValidationError? ValidateOwnerCount(int ownersIncludingCreator);  // 1..20
    public static IReadOnlyList<ValidationError> ValidateNewMeeting(string? name, string? roomPassword, int ownersIncludingCreator);
}
```
`NewRoom` wraps `Room` instead of repeating its ten fields ("Room fields +", contracts § 3.2); PRP 03 and 10 use
`newRoom.Room.Id` etc.

```csharp
// .Audit
public enum AuditEventType { SignedIn, SignInFailed, PasswordChanged, PasswordChangeFailed, MeetingStarted, MeetingEnded,
    MeetingEndedByAdmin, OwnerAdded, OwnerRemoved, RoomPasswordChanged, RoomPasswordBlocked, StoppedNewMeetings,
    ResumedNewMeetings, AuditLogExported, PeerCallFailed, OrphanMeetingEnded }
public enum AuditEventGroup { SignIns, Meetings, OwnersAndRoomPasswords, AdminActions, PeerCalls }
public static class AuditEventTypes
{
    public static string DisplayName(AuditEventType type);           // W §13 "Event (shown)"
    public static AuditEventGroup GroupOf(AuditEventType type);      // primary group
    public static IReadOnlyList<AuditEventType> TypesIn(AuditEventGroup group);   // (added) filter; MeetingEndedByAdmin in two groups (W-A22)
    public static string GroupDisplayName(AuditEventGroup group);    // (added) W-121 option texts
}
public sealed record AuditEntry(DateTime TimeUtc, SiteId Site, ActorRef Actor, AuditEventType Type, MeetingId? MeetingId,
    string? MeetingName, string Details);
public sealed record AuditQuery(DateTime FromUtc, DateTime ToUtc, AuditEventGroup? Group, string? UserOrMeeting, int Limit, string? Before)
{
    public const int MaxLimit = 500;                                 // (added) P-11.3, X-10
    public IReadOnlyList<ValidationError> Validate();                // (added) From < To, 1 ≤ Limit ≤ 500, text ≤ 100 chars
}
public sealed record AuditPage(IReadOnlyList<AuditRecord> Items, string? NextCursor, int Total);
public sealed record AuditRecord(long Id, AuditEntry Entry);
```

Event display names and groups (W § 13, W-121):

| Type | `DisplayName` | `GroupOf` | Also in (`TypesIn`) | W-A |
| --- | --- | --- | --- | --- |
| `SignedIn` | `Signed in` | SignIns | | A01 |
| `SignInFailed` | `Sign-in failed` | SignIns | | A02 |
| `PasswordChanged` | `Password changed` | SignIns | | A03 |
| `PasswordChangeFailed` | `Password change failed` | SignIns | | A04 |
| `MeetingStarted` | `Meeting started` | Meetings | | A10 |
| `MeetingEnded` | `Meeting ended` | Meetings | | A11 |
| `MeetingEndedByAdmin` | `Meeting ended by admin` | AdminActions | Meetings | A11, A22 |
| `OwnerAdded` | `Owner added` | OwnersAndRoomPasswords | | A12 |
| `OwnerRemoved` | `Owner removed` | OwnersAndRoomPasswords | | A13 |
| `RoomPasswordChanged` | `Room password changed` | OwnersAndRoomPasswords | | A14 |
| `RoomPasswordBlocked` | `Room password blocked` | OwnersAndRoomPasswords | | A15 |
| `StoppedNewMeetings` | `Stopped new meetings` | AdminActions | | A20 |
| `ResumedNewMeetings` | `Resumed new meetings` | AdminActions | | A21 |
| `AuditLogExported` | `Audit log exported` | AdminActions | | A23 |
| `PeerCallFailed` | `Peer call failed` | PeerCalls | | A30 |
| `OrphanMeetingEnded` | `Orphan meeting ended` (proposed, § 8 Q5) | Meetings | | B-33 |

Group display names: `Sign-ins`, `Meetings`, `Owners and room passwords`, `Admin actions`, `Peer calls`.

```csharp
// .Text — UiText: every W-T text as a const (fixed) or a static method (placeholders). Site placeholders take SiteId
// and render SiteId.Label. Texts are verbatim from web-app-spec § 15 with straight apostrophes (G9).
namespace Meet.Core.Text;
public static class UiText { /* table below */ }
```

| Id | Member | Kind |
| --- | --- | --- |
| W-T01 | `WrongCredentials` | const |
| W-T02 | `ConnectedToSite(SiteId home)` | method |
| W-T03 | `TooManyTries` | const |
| W-T04 | `AccountLocked` | const |
| W-T05 | `PasswordChangedSignInAgain` | const |
| W-T20 | `ChangePasswordIntro` | const |
| W-T21 | `PasswordExpired` | const |
| W-T22 | `NewPasswordHelp` | const |
| W-T24 | `WrongCurrentPassword` | const |
| W-T25 | `NewPasswordsDoNotMatch` | const |
| W-T26 | `PasswordPolicyRejected` | const |
| W-T27 | `PasswordChangeFailed` | const |
| W-T30 | `NoMeetingsHeading` | const |
| W-T31 | `NoMeetingsText` | const |
| W-T32 | `NoSearchMatch(string query)` | method |
| W-T33 | `SiteDownHeading(SiteId site)` | method |
| W-T34 | `SiteDownText(SiteId site, SiteId other)` | method |
| W-T40 | `WrongRoomPassword` | const |
| W-T41 | `RoomPasswordHelp` | const |
| W-T42 | `RoomPasswordBlocked` | const |
| W-T43 | `MeetingHasEnded` | const |
| W-T44 | `HostingSiteUnreachable(SiteId site)` | method |
| W-T50 | `NewMeetingIntro` | const |
| W-T51 | `RoomPasswordFieldHelp` | const |
| W-T52 | `OtherOwnersHelp` | const |
| W-T53 | `PresentationHelp` | const |
| W-T55 | `HostOnHelp` | const |
| W-T56 | `NewMeetingFooter` | const |
| W-T57 | `NameMissing` | const |
| W-T58 | `RoomPasswordTooShort` | const |
| W-T59 | `FileTooLarge` | const |
| W-T60 | `FileTypeNotAllowed` | const |
| W-T61 | `CapReachedHeading(int liveMeetings)` | method |
| W-T62 | `CapReachedText` | const |
| W-T70 | `StartingTitle` | const |
| W-T71 | `StartingNote` | const |
| W-T72 | `ReadyTitle` | const |
| W-T73 | `ReadyText` | const |
| W-T74 | `PickedSiteFullTitle(SiteId picked)` | method |
| W-T75 | `PickedSiteFullText(SiteId picked, SiteId other)` | method |
| W-T76 | `NoSiteTitle` | const |
| W-T77 | `NoSiteText(SiteId picked, SiteId other, bool otherUnavailable)` | method (`is unavailable` / `isn't taking new meetings`) |
| W-T78 | `FailedTitle` | const |
| W-T79 | `FailedText` | const |
| W-T82 | `EndMeetingConfirmBody(int people)` | method |
| W-T84 | `OwnersNote` | const |
| W-T85 | `ChangeRoomPasswordNote` | const |
| W-T86 | `ManageFooter` | const |
| W-T90 | `AdminSitesIntro` | const |
| W-T91 | `StopConfirmBody(SiteId site, SiteId other, bool otherAlreadyStopped)` | method (drops the Automatic sentence) |
| W-T92 | `StopConfirmWarning(SiteId other)` | method |
| W-T93 | `StoppedCardNote(string changedBy, string time, int runningMeetings, SiteId other, bool otherAlsoStopped)` | method |
| W-T94 | `LiveMeetingsFootnote(SiteId other)`, `LiveMeetingsFootnoteSiteDown(SiteId site, SiteId other)` | 2 methods |
| W-T95 | `PeerNoStatus(SiteId site, string duration, string lastSeen)` | method |
| W-T96 | `AllNewMeetingsGoTo(SiteId site, SiteId other)` | method |
| W-T97 | `PeerChangeFailed(SiteId site)` | method |
| W-T98 | `AdminEndConfirmBody(int people)` | method |
| W-T99 | `AuditSiteUnreachable(SiteId site, SiteId other)` | method |
| W-T100 | `AuditFootnote` | const |
| W-T101 | `SetupIntro` | const |
| W-T102 | `SetupCertificateNote` | const |

Each member carries `/// <summary>W-Tnn</summary>`. Validation texts with no W-T id (Contract gap 3, § 8 Q3):
`NameTooLong` = `Enter a meeting name of 100 characters or fewer.`, `RoomPasswordTooLong` = `Enter a room password
of 128 characters or fewer.`, `TooManyOwners` = `A meeting can have at most 20 owners.`, `AtLeastOneOwner` =
`At least one owner must stay.` (the first sentence of W-T84).

Audit detail texts (W § 13, P-20.1; X-9 "plus W-A detail texts"):

| Member | Text | W-A |
| --- | --- | --- |
| `AuditSignInCause(SignInAuditCause)` *(enum nested: `WrongPassword`, `AccountLocked`, `PasswordExpired`, `UnknownUser`, `TooManyAttempts`)* | `Wrong password` / `Account locked` / `Password expired` / `Unknown user` / `Too many attempts` | A02 |
| `AuditOwnPasswordChanged` | `Own System O password` | A03 |
| `AuditPasswordChangeCause(PasswordChangeAuditCause)` *(nested: `WrongCurrentPassword`, `Policy`, `TooManyAttempts`, `Other`)* | `Wrong current password` / `Policy` / `Too many attempts` / `Other error` | A04 |
| `PlacedBecauseFull(SiteId)`, `PlacedBecauseUnavailable(SiteId)`, `PlacedBecauseNotAccepting(SiteId)` | `site X was full` / `site X was unavailable` / `site X wasn't taking new meetings` (the last two proposed) | W-87 |
| `AuditMeetingStarted(string name, SiteId site, string? placementReason)` | `{name}, on site {X}` + ` ({reason})` | A10 |
| `AuditMeetingEnded(string name, SiteId site, MeetingEndReason reason)` | `{name}, on site {X}, {how}` with how = `ended by an owner` (Owner), `ended by admin` (Admin), `ended in BBB` (Callback), `found ended (backstop)` (Backstop), `ended as an orphan` (Orphan), `start failed` (CreateFailed) | A11, B-27 |
| `AuditOwnerChanged(string meeting, string ownerName)` | `{meeting}: {name}` | A12, A13 |
| `AuditRoomPasswordChanged(string meeting)` | `{meeting}` | A14 |
| `AuditRoomPasswordBlocked(string meeting)` | `{meeting}: too many wrong tries` | A15 |
| `AuditStoppedNewMeetings(SiteId site)` | `Site {X}. Running meetings carry on` | A20 |
| `AuditResumedNewMeetings(SiteId site)` | `Site {X}` | A21 |
| `AuditPeerCallFailed(string call, SiteId peer, string outcome)` | `{call} to web app {X} {outcome}` | A30 |
| `AuditRetriedAndSucceeded` | `retried and succeeded` | A30 |
| `AuditViaSite(string details, SiteId via)` | `{details} (via site {X})` | P-20.1 |

`SignInAuditCause` and `PasswordChangeAuditCause` are nested enums of `UiText` (only meaningful with it). The
`PlacedBecause…` texts are what the router (PRP 08/12) stores as `Room.PlacementReason` (W-87).

```csharp
// .Text — DisplayFormat (U-12). Extended by 13–17. Every time method takes the zone explicitly (Contract gap 4).
public static class DisplayFormat
{
    public static string Time(DateTime utc, TimeZoneInfo zone);              // "09:02"     (U-12.3, W-7)
    public static string TimeWithSeconds(DateTime utc, TimeZoneInfo zone);   // "09:31:04"
    public static string AuditTime(DateTime utc, TimeZoneInfo zone, bool sameDay);   // sameDay ? "09:31:04" : "30 Nov 09:31:04" (U Q-22)
    public static string Date(DateTime utc, TimeZoneInfo zone);              // (added) "21 Dec 2026" (U-12.3)
    public static string People(int count);                                  // "1 person" / "{n} people" (U-12.4); n ≥ 0
    public static string OwnersLine(IReadOnlyList<UserRef> owners);          // "Owner: Sam Lee" / "Owners: Sam Lee, Priya Nair" (W-51)
    public static string Percent(int value);                                 // "41%"
    public static string Join(params string?[] parts);                       // non-empty parts joined with " · " (U-12.2)
}
```

```csharp
// .Options — bound from "Meet" by PRP 06; validated at start (P-18)
public sealed class MeetOptions
{
    public const string SectionName = "Meet";
    public SiteOptions Site { get; set; } = new();
    public List<PeerSiteOptions> Peers { get; } = [];                         // G7; may be empty (§ 8 Q6)
    public string DisplayTimeZone { get; set; } = MeetDefaults.DisplayTimeZone;
    public TimeZoneInfo ResolveDisplayTimeZone();                              // (added) "UTC" → TimeZoneInfo.Utc (G4)
}
public sealed class SiteOptions { public string Id { get; set; } = ""; public string DisplayName { get; set; } = ""; public string BbbHost { get; set; } = ""; }
public sealed class PeerSiteOptions
{
    public string Id { get; set; } = ""; public string DisplayName { get; set; } = "";
    public Uri? BaseUrl { get; set; }                     // https://webapp-x.bbb.internal
    public string ClientCertificateName { get; set; } = "";   // P-2.4, webapp-x.bbb.internal
    public string BbbHost { get; set; } = "";
}
public sealed class MeetOptionsValidator : IValidateOptions<MeetOptions>;      // (added; Contract gap 2)
public static class SecretFile { public static string Read(string path); }
```

```csharp
// .Security
public readonly record struct AttemptCheck(bool Allowed, TimeSpan RetryAfter)
{
    public static AttemptCheck Ok { get; } = new(true, TimeSpan.Zero);       // (added)
}
public interface IAttemptLimiter
{
    AttemptCheck Check(string key);
    void RecordFailure(string key);
    void Reset(string key);
}
public sealed class SlidingWindowAttemptLimiter(TimeProvider time, int maxFailures, TimeSpan window, TimeSpan blockFor) : IAttemptLimiter;
```

### Task list — in order
1. **CREATE** `src/Meet.Core/MeetDefaults.cs`.
2. **CREATE** `src/Meet.Core/Sites/SiteId.cs`, `SiteInfo.cs`, `ISiteDirectory.cs`. (`SiteDirectory.cs` after options, task 8.)
3. **CREATE** `src/Meet.Core/Users/UserRef.cs`, `UserRoles.cs`, `SignedInUser.cs`, `ActorRef.cs`.
4. **CREATE** `src/Meet.Core/Meetings/MeetingId.cs`, `RoomSettings.cs`, `Room.cs`, `NewRoom.cs`, `LiveMeeting.cs`,
   `MeetingEndReason.cs`, `JoinRole.cs`, `Participant.cs`, `MeetingParticipants.cs`, `ValidationError.cs`,
   `OwnerChange.cs`.
5. **CREATE** `src/Meet.Core/Audit/AuditEventType.cs`, `AuditEventGroup.cs`, `AuditEventTypes.cs`, `AuditEntry.cs`,
   `AuditQuery.cs`, `AuditPage.cs`, `AuditRecord.cs`.
6. **CREATE** `src/Meet.Core/Text/UiText.cs` (every row above; copy texts from `web-app-spec.md` § 15 character
   for character), then `src/Meet.Core/Meetings/MeetingInputRules.cs` (uses `UiText`), then
   `src/Meet.Core/Text/DisplayFormat.cs`.
7. **CREATE** `src/Meet.Core/Options/SiteOptions.cs`, `PeerSiteOptions.cs`, `MeetOptions.cs`, `SecretFile.cs`,
   `MeetOptionsValidator.cs`.
8. **CREATE** `src/Meet.Core/Sites/SiteDirectory.cs` (built once in the constructor from validated options).
9. **CREATE** `src/Meet.Core/Security/AttemptCheck.cs`, `IAttemptLimiter.cs`, `SlidingWindowAttemptLimiter.cs`.
10. **CREATE** the tests (§ 6) under `tests/Meet.Core.Tests/<Folder>/`.
11. **UPDATE** `PRPs/ai_docs/contracts.md` in the same piece of work for Contract gaps 1–5 (C-2), and record each in
    *Deviations*.
12. **RUN** the validation loop.

### Pseudocode for the non-obvious parts

```csharp
// UserRef.Initials (U-4.4)
var words = DisplayName.Split((char[]?)null, StringSplitOptions.RemoveEmptyEntries);
Initials = words.Length switch
{
    0 => "?",
    1 => First(words[0]),
    _ => First(words[0]) + First(words[^1]),
};
static string First(string w) => char.ToUpperInvariant(w.EnumerateRunes().First(r => Rune.IsLetter(r)) …);
// a word with no letter ("-") is skipped when choosing first/last; "J. Park" → "JP", "R. Okafor" → "RO", "Priya" → "P"

// MeetingInputRules.ValidateName
var n = NormaliseName(name);
if (n.Length == 0 || n.Any(char.IsControl)) return new(NameField, UiText.NameMissing);       // W-T57
if (n.EnumerateRunes().Count() > MeetDefaults.MeetingNameMaxLength) return new(NameField, UiText.NameTooLong);
return null;
// ValidateRoomPassword: null/"" or < 4 runes → W-T58; > 128 runes → RoomPasswordTooLong. Never trims, never echoes.
// ValidateOwnerCount: < 1 → AtLeastOneOwner; > 20 → TooManyOwners.
// ValidateNewMeeting: collects all three, in field order Name, RoomPassword, Owners.

// SiteDirectory ctor
var o = options.Value;
var home = new SiteInfo(SiteId.Parse(o.Site.Id), o.Site.DisplayName, o.Site.BbbHost, IsHome: true);
Peers = o.Peers.Select(p => new SiteInfo(SiteId.Parse(p.Id), p.DisplayName, p.BbbHost, IsHome: false)).ToArray();
All = [home, .. Peers];   _byId = All.ToDictionary(s => s.Id);
// No "x"/"y" literal anywhere in Core (P-1.1); test SiteDirectory_ThreeSites_… proves N peers work.

// MeetOptionsValidator.Validate(name, o) — collect every failure, then Fail(all) (P-18):
//   Site.Id parses as SiteId; Site.DisplayName, Site.BbbHost non-empty; BbbHost passes Uri.CheckHostName == Dns
//   each peer: Id parses; Id != Site.Id ("site id must not be among peers"); ids unique;
//              BaseUrl absolute, Scheme == https, path "/" only, no query; ClientCertificateName and BbbHost non-empty DNS names;
//              DisplayName non-empty
//   DisplayTimeZone resolves (try ResolveDisplayTimeZone; catch TimeZoneNotFoundException/InvalidTimeZoneException)
//   messages name the key: "Meet:Peers:1:BaseUrl must be an absolute https URL".

// SecretFile.Read(path)
string text;
try { text = File.ReadAllText(path); }
catch (Exception e) when (e is IOException or UnauthorizedAccessException)
{ throw new InvalidOperationException($"Secret file '{path}' is missing or unreadable.", e); }   // never the content
if (text.EndsWith("\r\n", Ordinal)) text = text[..^2]; else if (text.EndsWith('\n')) text = text[..^1];
if (text.Length == 0) throw new InvalidOperationException($"Secret file '{path}' is empty.");
return text;

// SlidingWindowAttemptLimiter (G10)
private sealed class Entry { public Queue<DateTimeOffset> Failures = new(); public DateTimeOffset? BlockedUntil; }
Check(key):   lock { now; if entry?.BlockedUntil > now → (false, BlockedUntil − now); return Ok }
RecordFailure(key): lock {
    now; e = GetOrAdd(key)
    if (e.BlockedUntil > now) return;                               // a failure during a block does not extend it (W-64)
    if (e.BlockedUntil <= now) e.BlockedUntil = null;               // block over: start clean
    while (e.Failures.TryPeek(out t) && now − t >= window) e.Failures.Dequeue();
    e.Failures.Enqueue(now);
    if (e.Failures.Count >= maxFailures) { e.BlockedUntil = now + blockFor; e.Failures.Clear(); }
    if (++_ops % 256 == 0) Prune(now);                              // drop entries with no failures in window and no block
}
Reset(key): lock { _entries.Remove(key) }
// ctor: ArgumentOutOfRangeException.ThrowIfNegativeOrZero(maxFailures), window and blockFor > 0.
// One instance per policy (sign-in per user, per address; change password; room password), created by 06/07/10.
```

### Integration points
| Concern | Change |
| --- | --- |
| DI (PRP 06) | `services.AddOptions<MeetOptions>().Bind(config.GetSection(MeetOptions.SectionName)).ValidateOnStart()`; `services.AddSingleton<IValidateOptions<MeetOptions>, MeetOptionsValidator>()`; `services.AddSingleton<ISiteDirectory, SiteDirectory>()`; `TimeProvider.System` singleton; limiter instances keyed per policy |
| Config (PRP 21) | `appsettings.Site.json.template` renders `Meet:Site:*`, `Meet:Peers:0:*`, `Meet:DisplayTimeZone` |
| Storage (PRP 03) | Maps `Room`/`NewRoom`/`AuditEntry` to entities; uses `AuditEventTypes.TypesIn` for the group filter; stores `MeetingEndReason` and `AuditEventType` by name |
| Pages (06, 07, 13–17) | Use `UiText` and `DisplayFormat`; add missing texts to `UiText` with their W-T id comment (X-9) |

## 6. Validation loop

Conforms to PRP 01 § 5.1 (naming, `FakeTimeProvider`, rule-id comments, no mocks).

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests (`tests/Meet.Core.Tests`)
| Test | Asserts | Rule |
| --- | --- | --- |
| `SiteId_Parse_ValidIds_Normalises` (theory: `x`, `Y`, ` y `, `site-3`) | value lowercase, trimmed | P-1.1, P-4 |
| `SiteId_Parse_InvalidIds_Throws` (theory: `""`, `3x`, `x_y`, 17 chars, `x.y`) | `FormatException` | P-1.1 |
| `SiteId_Label_IsUpperCase` | `x` → `X` | U-12.1 |
| `MeetingId_ToString_IsLowercaseD` | matches `^[0-9a-f]{8}-…$` | B-11, C-7 |
| `MeetingId_Parse_UpperCaseD_Normalises` / `_BracesOrN_Throws` | G3 | P-4.3 |
| `MeetingId_New_NeverEmptyAndUnique` | 1,000 ids distinct, none empty | *Doc › Data model (sketch)* |
| `UserRef_Initials_FromDisplayName` (theory: `Sam Lee`→`SL`, `J. Park`→`JP`, `Priya`→`P`, `  `→`?`, `anne-marie o'neil`→`AO`) | | U-4.4 |
| `SignedInUser_Roles_AreAdditive` | Admin|Organiser → both true | W-11 |
| `Room_IsOwner_ByObjectGuidOnly` | same guid, different display name → true | W-14 |
| `RoomSettings_Default_MuteOnWaitingRoomOff` | | § 8.1 |
| `MeetingInputRules_ValidateName_Boundaries` (theory: 0 → W-T57, 1 → ok, 100 → ok, 101 → too long, `"   "` → W-T57, `"a\nb"` → W-T57) | | W-70 |
| `MeetingInputRules_ValidateName_TrimsBeforeCounting` | 100 chars + spaces → ok | W-70 |
| `MeetingInputRules_ValidateRoomPassword_Boundaries` (theory: null, 3 → W-T58; 4, 128 → ok; 129 → too long) | | W-70, W Q-8 |
| `MeetingInputRules_ValidateRoomPassword_DoesNotTrim` | `"  ab"` (4 with spaces) → ok | W Q-8 |
| `MeetingInputRules_ValidateOwnerCount_Boundaries` (0 → error, 1, 20 → ok, 21 → error) | | § 8.1, W-94 |
| `MeetingInputRules_ValidateNewMeeting_ReturnsAllErrorsInFieldOrder` | | W-70 |
| `MeetingInputRules_Errors_NeverContainThePassword` | message text excludes the attempted value | W-140 |
| `AuditEventTypes_EveryType_HasDisplayNameAndGroup` | iterate `Enum.GetValues` | W § 13 |
| `AuditEventTypes_TypesIn_MeetingsIncludesEndedByAdmin` | also in AdminActions | W-A22 |
| `AuditEventTypes_TypesIn_EveryTypeInAtLeastOneGroup` | | W-121 |
| `AuditQuery_Validate_LimitOutOfRange_ReturnsError` (0, 501) / `_FromAfterTo_ReturnsError` | | P-11.3 |
| `UiText_EveryCatalogueId_IsCovered` | reads `PRPs/ai_docs/web-app-spec.md` § 15 via `SourceScanner.RepositoryRoot`; every W-Tnn id has a mapping in the test's table | X-9 |
| `UiText_Text_EqualsCatalogue` (theory over the § 15 rows) | catalogue text with placeholders replaced by samples (`{home site}`/`{site}`/`{picked}` → `X`, `{other}` → `Y`, `{n}` → `3`, `{query}` → `zz`, `{name}` → `Sam Lee`, `{HH:mm}` → `09:02`, `{duration}` → `2 minutes`, `{HH:mm:ss}` → `09:31:04`) equals the `UiText` output with the same samples; the alternative texts of W-T77, W-T91, W-T93, W-T94 are checked as explicit expected strings | W § 15, X-9 |
| `UiText_AllTexts_UseStraightApostrophes` | reflection over consts and sample method outputs: no U+2019 | § 8 Q1 |
| `UiText_AuditMeetingEnded_EveryReason_HasText` | | W-A11, B-27 |
| `UiText_AuditViaSite_AppendsSite` | `… (via site X)` | P-20.1 |
| `DisplayFormat_Time_UsesZoneAnd24h` | `FakeTimeProvider` at 2026-11-30T09:02:00Z, zone `Europe/Berlin` → `10:02`; UTC → `09:02`; 21:15Z UTC → `21:15` | U-12.3, W-7 |
| `DisplayFormat_AuditTime_SameDayHidesDate` / `_OtherDayShowsDayMonth` | `09:31:04` / `30 Nov 09:31:04` | U Q-22 |
| `DisplayFormat_Date_InvariantMonth` | `21 Dec 2026` under `CultureInfo.CurrentCulture = de-DE` | U-12.3, G6 |
| `DisplayFormat_Time_LocalKind_Throws` | `ArgumentException` | G5 |
| `DisplayFormat_People_SingularAndPlural` (0, 1, 2) | `0 people`, `1 person`, `2 people` | U-12.4 |
| `DisplayFormat_OwnersLine_OneAndMany` | `Owner: J. Park`; `Owners: Sam Lee, Priya Nair` | W-51 |
| `DisplayFormat_Join_SkipsEmptyParts` | `a · c` | U-12.2 |
| `MeetOptionsValidator_Valid_Succeeds` | lab-y sample (site y, peer x) | P-18 |
| `MeetOptionsValidator_SiteAmongPeers_Fails` / `_DuplicatePeerIds_Fails` / `_HttpBaseUrl_Fails` / `_RelativeBaseUrl_Fails` / `_InvalidSiteId_Fails` / `_UnknownTimeZone_Fails` / `_MissingClientCertificateName_Fails` | message names the key | P-18, P-2.4 |
| `MeetOptionsValidator_SeveralProblems_ReportsAll` | | P-18 |
| `MeetOptionsValidator_NoPeers_Succeeds` | | § 8 Q6 |
| `SiteDirectory_ThreeSites_ListsHomeFirstThenPeersInConfigOrder` | | P-1.1 |
| `SiteDirectory_Get_UnknownSite_Throws` | `KeyNotFoundException` | — |
| `SecretFile_Read_TrimsOneTrailingNewline` (`"k\n"`, `"k\r\n"`, `"k\n\n"` → `"k\n"`) | uses `TempFolder` | X-12 |
| `SecretFile_Read_MissingOrEmpty_ThrowsNamingPathNotContent` | message contains path, not content | X-12 |
| `SlidingWindowAttemptLimiter_BelowLimit_Allows` | 4 failures of 5 → allowed | W-64 |
| `SlidingWindowAttemptLimiter_AtLimit_BlocksForDuration` | 5th failure → blocked, `RetryAfter` = 5 min; after `Advance(5 min)` → allowed | X-5 |
| `SlidingWindowAttemptLimiter_FailuresOutsideWindow_DoNotCount` | 4 failures, advance 15 min, 1 failure → allowed | X-5 |
| `SlidingWindowAttemptLimiter_FailureDuringBlock_DoesNotExtend` | | W-64 |
| `SlidingWindowAttemptLimiter_Reset_ClearsKeyOnly` | other key still blocked | — |
| `SlidingWindowAttemptLimiter_ParallelFailures_CountExactlyOnce` | 8 threads × 1 failure on one key with limit 8 → blocked exactly then | G10 |
| `SlidingWindowAttemptLimiter_ManyKeys_PrunesExpiredEntries` | 10,000 keys, advance past window, more ops → internal count drops (internal `EntryCount` via InternalsVisibleTo) | G10 |
| `CoreSource_HasNoHardCodedSiteIds` | `SourceScanner.Find("src/Meet.Core", "*.cs", /"[xy]"/)` returns nothing | P-1.1 |

```bash
dotnet test tests/Meet.Core.Tests -c Release
dotnet test Meet.sln -c Release
```

### Level 3 — run it
No runnable surface yet (no pages). Workstation checks:
- [ ] `dotnet test tests/Meet.Core.Tests -c Release --logger "console;verbosity=normal"` lists every test above.
- [ ] Spot-read `UiText.cs` against `design/meet-canvas/Main.dc.html`, `AccessCode.dc.html`, `NewRoom.dc.html`
      `renderVals()`: W-T01, W-T40, W-T70 … W-T79 read exactly as the canvas shows them.

## 7. Anti-patterns

- Don't add a package to `Meet.Core` or any I/O beyond `SecretFile.Read` (C-4).
- Don't hard-code `"x"`/`"y"` or "two sites" anywhere in Core (P-1.1).
- Don't put a user-visible catalogue text anywhere but `UiText` (X-9); don't paraphrase a W-T text.
- Don't use typographic apostrophes (G9) or culture-dependent formats (G6).
- Don't trim or log a room password; don't put an attempted value in a `ValidationError`.
- Don't use record equality on records holding lists (G1).
- Don't read `TimeProvider.System` inside Core types; take a `TimeProvider` (limiter) or a `DateTime` argument.
- Don't create `IAuditLog`, `AcceptingMeetingsSetting` or any type another PRP owns (C-1).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Straight or typographic apostrophes (W § 15 conventions: "be consistent") | no | **Straight `'`**, because the canvas (all 15 boards checked: no `’`) and the W-T catalogue both use straight quotes. Recorded in `UiText`'s class summary | you |
| 2 | Display time zone default (W Q-16 says the VM's zone; U Q-10; contracts § 7 says `UTC`) | no | `UTC`; containers run `TZ=UTC` (D-100) so "the VM's zone" would be UTC anyway. Both sites set the same value | you |
| 3 | Texts for name > 100, password > 128, owners > 20, removing the last owner (no W-T id) | no | The four `UiText` texts in § 5 (proposed); Contract gap 3 asks for W-T ids | you |
| 4 | Singular forms: W-T61 with a cap of 1, W-T82/W-T98 with 1 person, W-T93 with 1 running meeting | no | Verbatim plural for n ≠ 1. For n = 1: W-T61 `You already have 1 live meeting`; W-T82 `The 1 person in it leaves the meeting, and the room is deleted. To meet again, start a new meeting.`; W-T98 `The 1 person in it leaves the meeting, and its room is deleted. This can't be undone.`; W-T93 `Its 1 running meeting carries on; …`. Tested | you |
| 5 | Display name and detail for B-33 orphan ends | no | Event `Orphan meeting ended`, group Meetings, detail `AuditMeetingEnded(name, site, Orphan)` = `{name}, on site X, ended as an orphan` | you |
| 6 | May `Meet:Peers` be empty (one site alone, e.g. lab Y before X exists)? | no | Yes: valid; the site shows only its own meetings | you |
| 7 | W-A11 has two BBB-side "how" texts (`ended in BBB`, `ended by BBB (empty)`) but the callback cannot tell them apart (B-25) | no | `Callback` → `ended in BBB` always; `ended by BBB (empty)` unused until PRP 22's L-1 shows BBB sends a reason | lab proof (22) |
| 8 | Format of the W-A11 detail (doc gives name/site and "how" separately) | no | `{name}, on site X, {how}` | you |
| 9 | Meeting names with control characters | no | Refused with W-T57 (they would break BBB's tab title and the audit CSV) | you |

## Contract gaps raised by this PRP

1. **`SiteDirectory` class** — `contracts.md` § 3.1 lists `ISiteDirectory` ("built from `MeetOptions`") but no
   implementing type. Add row `SiteDirectory` (`.Sites`, cls, 02) — the `ISiteDirectory` implementation over
   `IOptions<MeetOptions>`.
2. **`MeetOptionsValidator`** — § 3.11 says `MeetOptions` is "validated at start" but Core has no registration
   extension, so PRP 06 needs a public validator to register. Add row `MeetOptionsValidator` (`Meet.Core.Options`,
   cls, 02, `IValidateOptions<MeetOptions>`). Other options validators stay `internal` beside their
   `AddMeet…` extension (03, 04, 05, 09).
3. **Validation texts without W-T ids** — W-70 cites W-T57 … W-T60 only; name too long, password too long, too many
   owners and "at least one owner" have no catalogue id. Proposed: `web-app-spec.md` § 15 rows W-T63 … W-T66
   (proposed) with the § 5 texts.
4. **`DisplayFormat` time methods need the display zone.** § 3.10 shows `Time(DateTime utc)` on a static class, which
   cannot know `Meet:DisplayTimeZone`. Proposed signatures: `Time(DateTime utc, TimeZoneInfo zone)`,
   `TimeWithSeconds(…, zone)`, `AuditTime(DateTime utc, TimeZoneInfo zone, bool sameDay)`, plus
   `Date(DateTime utc, TimeZoneInfo zone)`; the zone comes from `MeetOptions.ResolveDisplayTimeZone()`.
   **Resolved:** contracts § 3.10's `DisplayFormat` row now has these signatures.
5. **Members added to 02-owned types** (all listed above as *(added)*): `SiteId.Label`, `ActorRef.System`/`Of`,
   `MeetingInputRules` field constants and per-field methods, `AuditEventTypes.TypesIn`/`GroupDisplayName`
   (needed because W-A22 puts admin ends in two filter groups while § 3.8 has only `GroupOf`),
   `AuditQuery.MaxLimit`/`Validate`, `AttemptCheck.Ok`, `MeetOptions.ResolveDisplayTimeZone`, `UiText` nested enums
   `SignInAuditCause`, `PasswordChangeAuditCause`. Record them in § 3 rows.
6. **`SecretFile` and C-4.** C-4 says Core is I/O-free; § 3.11 places `SecretFile` (file read) in Core. Built as
   contracts says; proposed wording for C-4: "…no I/O except `SecretFile.Read`".

## Deviations

(empty — filled while building)
