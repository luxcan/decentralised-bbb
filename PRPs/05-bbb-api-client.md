---
id: 05-bbb-api-client
title: BBB API client — signing, create, join URL, end, getMeetings, getMeetingInfo
status: ready
depends_on: [01-testing-strategy, 02-core-domain]
group: 2
milestone: v1
confidence: 8/10
---

# PRP 05 — BBB API client — signing, create, join URL, end, getMeetings, getMeetingInfo

> `depends_on`: **02** — `MeetingId` (lowercase `D` form, B-11), `RoomSettings`, `UserRef`, `JoinRole`, `SiteId`,
> `MeetDefaults` (fixed BBB values live there, this PRP extends it), `SecretFile`, `BbbOptions`' home namespace
> `Meet.Core.Options`, and the options-validation pattern 02 set for `MeetOptions`. PRP 00 created the empty
> `src/Meet.Bbb` project, `tests/Meet.Bbb.Tests`, `Directory.Packages.props` and `BannedSymbols.txt`. **01** — created
> `Meet.Testing` (`TempFolder`, `SourceScanner`, `FixedOptionsMonitor<T>`), into which this PRP adds `FakeBbbServer`.

## 1. Goal

Meet can talk to its own site's BigBlueButton 3.0 server, and only through the five calls the design allows. At the
end of this PRP: the BBB port `Meet.Core.Bbb.IBbbApiClient` and its records exist exactly as `contracts.md` §3.5 and
§4.4; `src/Meet.Bbb` implements them with `BbbApiClient` over the named `HttpClient` `"bbb"`, a pure
`BbbChecksumSigner`, an RFC 3986 `BbbQueryBuilder`, `BbbCallName`, `BbbChecksumAlgorithm` and `AddMeetBbb`;
`BbbOptions` binds `Meet:Bbb` and fails start-up on a bad value or an empty secret; every `create` sends exactly
the `bbb-integration.md` §4.1 parameter set with recording off; join URLs carry exactly the §4.2 set on the public
host; XML replies become `BbbResult<T>` without ever throwing for `FAILED`; logs never contain a URL, query,
checksum, token or secret; and `tests/Meet.Testing/Fakes/FakeBbbServer.cs` lets every later PRP run against a
checksum-verifying fake BBB. Nothing here needs a real BBB server; PRP 22 confirms the parameters in the lab.

**Definition of done**
- [ ] `src/Meet.Core/Bbb/` holds `IBbbApiClient`, `BbbResult<T>`, `BbbCreateMeetingRequest`, `BbbCreated`,
      `BbbJoinRequest`, `BbbEnded`, `BbbMeetingSummary`, `BbbMeetingInfo`, `BbbAttendee`, one public type per file,
      signatures exactly as `contracts.md` §3.5/§4.4.
- [ ] `src/Meet.Core/Options/BbbOptions.cs` binds `Meet:Bbb` (B §5 minus the presentation keys, X-11) with
      `ValidateOnStart()`; an empty or missing secret file fails start-up with a message naming the path only.
- [ ] `src/Meet.Bbb/` holds `BbbApiClient`, `BbbChecksumSigner`, `BbbQueryBuilder`, `BbbCallName`,
      `BbbChecksumAlgorithm`, `BbbServiceCollectionExtensions` (+ internal `BbbXmlReader`, `BbbLog`).
- [ ] `BbbChecksumSigner_GoldenVector_*` pass for the three B-10 vectors and the SHA-1/384/512 vectors of §6.
- [ ] `CreateMeeting_*` parameter-matrix tests pass for mute × waiting room × presentation (8 cases); no forbidden
      parameter is ever sent (B-13, B-14).
- [ ] `BuildJoinUrl_*` role/guest/host matrix passes (B-16, B-19, B-20, B-22).
- [ ] XML fixture tests pass for `SUCCESS`, `FAILED/notFound`, `FAILED/checksumError`, empty `getMeetings`
      (`noMeetings`), `getMeetingInfo` with attendees, and `create` `duplicateWarning`.
- [ ] `BbbCallName_AllowedSet_IsExactlyTheFiveCalls` and `BbbSource_HasNoRecordingCallNames` pass (B-2).
- [ ] `BbbApiClient_AnyCall_LogsNeitherSecretNorChecksumNorQuery` passes (B-3, B-6).
- [ ] `tests/Meet.Testing/Fakes/FakeBbbServer.cs` exists and verifies checksums with its own hashing code.
- [ ] `tools/check-all.sh` passes (build, format, tests).
- [ ] Level 3 workstation check ticked; lab confirmation (L-4 … L-16) listed under *Deviations* as "PRP 22".

## 2. Why

- Every meeting action in Meet (start, join, end, Live now counts, who's in, the backstop) goes through this client.
  The design doc calls it "the one part that doesn't depend on any open decision" and asks that it be fully
  unit-tested (*Doc › Web App › BBB API client*), so it is built early and exactly.
- Unblocks **08** (`GetMeetingsAsync` for health, counts and `RunningMeetings`), **10** (create, join URL, end,
  `getMeetingInfo`), **11** (presentation parameters), **15** (who's in from `getMeetingInfo`), **17** (the Setup tab
  shows `Meet:Bbb` end timers), **22** (the parameter set it confirms in the lab), and every test that needs a BBB
  (`FakeBbbServer`, used by `MeetWebApplicationFactory` in 06).
- Design: *Doc › Web App › BBB API client*, *Meeting screen (BBB client)* (+ *Limits*, *To decide*), *Data model
  (sketch)*, *Routing and status sharing › Local monitor, every ~10 s*; canvas `NewRoom.dc.html` (presentation
  types), `FlowMap.dc.html` (join opens BBB in the same tab). Rules B-1 – B-22, B-34, X-6, X-11, X-12, X-18, W-65,
  W-85, W §9.2.

## 3. Scope

**In scope**
- The BBB port in `Meet.Core.Bbb` (contracts §3.5) and `BbbOptions` in `Meet.Core.Options` (§3.11, §7).
- `src/Meet.Bbb`: signer, query builder, call names, algorithm enum, client, XML reading, logging, DI extension.
- Extending `MeetDefaults` (02) with the fixed BBB values that never change (B §4.1 "always" constants).
- `FakeBbbServer` in `tests/Meet.Testing/Fakes` (contracts §3.14, specified by PRP 01).
- Unit tests in `tests/Meet.Bbb.Tests` (signing, encoding, parameters, parsing, logging, timeouts).

**Explicitly out of scope** (and the PRP that owns it instead)
- When to create, join or end, room rows, the callback endpoint and its token, the end routine and the backstop
  reconciler (B-17, B-21, B-23 – B-33) — **PRP 10**. This PRP only takes the callback URL as an input.
- Calling `getMeetings` every 10 s, health, load counts and observers (B-30) — **PRP 08**.
- Presentation validation, storage and the signed fetch URL (B-35 – B-38) — **PRP 11**; this PRP only sends
  `preUploadedPresentation` / `preUploadedPresentationName` when the request carries them.
- Who's-in mapping and ordering (W-92, X-7) — **PRP 15**.
- `bbb-html5.yml`, recording-off at the bbb-docker level, CA trust in bbb-web (B-42, §10) — **PRP 18**; the
  `clientSettingsOverrideJsonUrl` fallback, only if the lab needs it — **PRP 22**.
- The `/branding/*.png` files (X-18) — **PRP 06**.
- Rendering `Meet:Bbb` values into `appsettings.Site.json` and the `bbb_shared_secret` file — **PRP 21**.
- Lab confirmation of every parameter (L-4 – L-16) — **PRP 22**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Confirm the `bbb.internal` zone (every default URL in B §5) | you | Uses the sample names; values are configuration |
| Server certificates for `x`, `y`, `meet.bbb.internal` from the internal CA (B-4) | security | Unit tests use `FakeBbbServer` (no TLS); the lab check waits for PRP 21's site |
| Lab VMs, lab CA and DNS | infra | Level 3 lab part is PRP 22's |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Port, records, signatures | `PRPs/ai_docs/contracts.md` §3.5, §3.12 (Meet.Bbb rows), §4.4 |
| Config keys, secret | `contracts.md` §7 (`Meet:Bbb:*`, `bbb_shared_secret`), X-11, X-12 |
| Every rule this PRP implements | `PRPs/ai_docs/bbb-integration.md` B-1 – B-22, B-34, §4.1, §4.2, §5, §6, §8 items 1–5 |
| Open questions with defaults | `bbb-integration.md` §12 OQ-1, OQ-7, OQ-8, OQ-9, OQ-10, OQ-14, OQ-15, OQ-18, OQ-19 |
| Product view of the same parameters | `PRPs/ai_docs/web-app-spec.md` W-65, W-85, §9.2 |
| Design doc | `docs/architecture.html` › Web App › "BBB API client"; "Meeting screen (BBB client)" (table rows Branding, Roles, Join muted, Audio, Waiting room, Recording, Features off, Leaving, Ending, End callback, Presentation, Layout); "Limits"; "To decide"; "Data model (sketch)" (meetingID paragraph) |
| Canvas | `design/meet-canvas/NewRoom.dc.html` (presentation help text and types; no state tweak applies to this PRP) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Air-gap, secret and logging rules; build commands |
| `PRPs/ai_docs/contracts.md` §0, §3.5, §3.11, §3.12, §4.4, §7 | Every name and signature in this PRP |
| `PRPs/ai_docs/bbb-integration.md` (whole file, 450 lines) | The normative rules; this PRP cites them, never restates them |
| `src/Meet.Core/Meetings/MeetingId.cs`, `RoomSettings.cs`, `JoinRole.cs`, `src/Meet.Core/Users/UserRef.cs`, `src/Meet.Core/Sites/SiteId.cs` (02) | Types the records use |
| `src/Meet.Core/MeetDefaults.cs` (02) | Extend with the fixed BBB constants; do not create a second constants class |
| `src/Meet.Core/Options/SecretFile.cs`, `MeetOptions.cs` and its validator (02) | Secret reading and the validation pattern to copy |
| `Directory.Packages.props`, `BannedSymbols.txt`, `src/Meet.Bbb/Meet.Bbb.csproj` (00) | Pins; add `Microsoft.Extensions.Http` if absent |
| `tests/Meet.Testing/**` (01) | `SourceScanner`, `FixedOptionsMonitor<T>`, folder layout for fakes |
| `PRPs/01-testing-strategy.md` | Test naming, traits, fake conventions |

### Library / API notes (pinned in `Directory.Packages.props`; PRP 00 pins the 10.0.x patch)
| Package | Project | API used |
| --- | --- | --- |
| `Microsoft.Extensions.Http` 10.0.x | Meet.Bbb | `AddHttpClient("bbb", …)`, `IHttpClientFactory.CreateClient("bbb")`, `IHttpClientBuilder.RemoveAllLoggers()` (8.0+), `ConfigurePrimaryHttpMessageHandler` |
| `Microsoft.Extensions.Options.ConfigurationExtensions` 10.0.x | Meet.Bbb | `AddOptions<BbbOptions>().Bind(config.GetSection("Meet:Bbb")).ValidateOnStart()` |
| `Microsoft.Extensions.Logging.Abstractions` 10.0.x | Meet.Bbb | `[LoggerMessage]` source generator |
| BCL `System.Security.Cryptography` | Meet.Bbb | `SHA1.HashData`, `SHA256.HashData`, `SHA384.HashData`, `SHA512.HashData`, `Convert.ToHexStringLower` (.NET 9+) |
| BCL `System.Uri` | Meet.Bbb | `Uri.EscapeDataString` (RFC 3986 unreserved set, UTF-8, space → `%20`) |
| BCL `System.Xml` / `System.Xml.Linq` | Meet.Bbb | `XmlReader.Create(stream, new XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit, XmlResolver = null, Async = true })`, `XDocument.LoadAsync` |
| `Microsoft.Extensions.TimeProvider.Testing` 10.0.x | tests | `FakeTimeProvider` for durations |
| `Microsoft.Extensions.Diagnostics.Testing` 10.0.x | tests | `FakeLogCollector` / `FakeLogger` to capture log output (if PRP 01 chose another capture helper, use that one) |
| BBB 3.0.39 (bigbluebutton/docker `v3.0.39`) | runtime | API at `https://<site>.bbb.internal/bigbluebutton/api/` |

Air gap: the client calls only `Meet:Bbb:ApiBaseUrl` (its own VM). No other host, ever (B-1).

### Known gotchas
```
# CRITICAL G1 — '+' for space breaks every checksum.
#   WebUtility.UrlEncode / HttpUtility.UrlEncode / FormUrlEncodedContent encode space as '+'. BBB hashes the query
#   string exactly as received, so a '+' gives checksumError only for names with spaces. Use Uri.EscapeDataString
#   only (it implements RFC 3986's unreserved set A-Z a-z 0-9 - . _ ~ and writes %20). A SourceScanner test bans
#   UrlEncode and FormUrlEncodedContent in src/Meet.Bbb.

# CRITICAL G2 — the hashed string must be the sent string, byte for byte (B-8).
#   Build the query ONCE (BbbQueryBuilder.Build()), hash that string, append "&checksum=…" (or "checksum=…" when
#   empty, B-9). Never rebuild it from a dictionary, never re-encode it, never pass it through Uri.ToString()
#   (ToString UNESCAPES). Create the request with new Uri(apiBase, call + "?" + query + …) and let HttpClient send
#   uri.PathAndQuery. FakeBbbServer re-hashes request.RequestUri.Query (raw, escaped form) to prove it.

# CRITICAL G3 — IHttpClientFactory logs the full request URI (with ?checksum=… and, for create, the callback token
#   inside meetingEndedURL) at Information under "System.Net.Http.HttpClient.bbb.*". .NET 9+ redacts query strings in
#   those logs by default, but that is an opt-out switch away from leaking. Call .RemoveAllLoggers() on the "bbb"
#   client builder; BbbLog writes the one structured line per call that B-6 allows.

# CRITICAL G4 — caller cancellation is not a timeout.
#   HttpClient.Timeout throws TaskCanceledException whose InnerException is TimeoutException, while the CALLER's
#   token being cancelled throws OperationCanceledException with that token. Map only the first to
#   BbbResult.Unavailable("timeout"): catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested).
#   Let the caller's cancellation propagate (PRP 08's monitor cancels with its own 5 s CTS and treats that as unhealthy).

# G5 — an empty getMeetings is a SUCCESS with <messageKey>noMeetings</messageKey> and an empty <meetings/>.
#   Treat returncode SUCCESS as success regardless of messageKey; never map noMeetings to ApiError.

# G6 — a repeated create with the same meetingID answers SUCCESS with <messageKey>duplicateWarning</messageKey>
#   (BBB returns the existing meeting). That is what makes B-12's one retry safe; map it to Success.

# G7 — end of an unknown meeting is FAILED/notFound. EndMeetingAsync maps exactly that to
#   Success(new BbbEnded(WasRunning: false)) (contracts §3.5); every other FAILED stays ApiError.

# G8 — BBB lowercases metadata element names in replies (<bbb-origin>, <bbb-origin-site>, <bbb-origin-room-name>;
#   L-14 confirms). Store keys with ToLowerInvariant(); values as returned. Never trust a key's case.

# G9 — createTime and endTime are Unix epoch MILLISECONDS (long). createTime → DateTimeOffset.FromUnixTimeMilliseconds(v)
#   .UtcDateTime (DateTimeKind.Utc, C-6). endTime 0 means "not ended".

# G10 — meetingID in a reply may be any string for meetings Meet did not create (another tool, a manual test).
#   BbbMeetingSummary.Id is MeetingId? — null unless Guid.TryParseExact(raw, "D") succeeds AND raw equals its own
#   lowercase form. RawMeetingId always keeps the string. Such meetings still count towards load (B-33).

# G11 — XML hardening. Use XmlReaderSettings { DtdProcessing = Prohibit, XmlResolver = null }; an HTML error page
#   (nginx 502) is unparsable → Unavailable("unparsable"), never an exception out of the client.

# G12 — BbbOptions lives in Meet.Core.Options (contracts §3.11), and Core cannot see Meet.Bbb's BbbChecksumAlgorithm
#   enum (C-4). Keep ChecksumAlgorithm a string in the options ("sha256" default); the validator and BbbApiClient
#   parse it with BbbChecksumAlgorithmParser (internal, Meet.Bbb) — case-insensitive sha1|sha256|sha384|sha512.

# G13 — Uri(baseUri, relative) drops the last path segment when the base does not end with '/'.
#   Validate ApiBaseUrl ends with "/bigbluebutton/api/" (trailing slash). PublicBaseUrl is a bare origin
#   ("https://x.bbb.internal", no path); join is built as new Uri(publicBase, "bigbluebutton/api/join?…").

# G14 — The secret is never an options value that can be dumped. BbbOptions holds SharedSecretFile (a path, X-12).
#   The validator reads it with SecretFile.Read to check it is non-empty and forgets it; BbbApiClient reads it once
#   in its constructor into a private readonly field. Never put it in an exception message, log, ToString or record.

# G15 — FakeBbbServer is returned by ConfigurePrimaryHttpMessageHandler as a SHARED instance. IHttpClientFactory
#   disposes handlers when their lifetime ends (default 2 min), which would dispose the fake mid-test.
#   FakeBbbServer overrides Dispose(bool) to do nothing (its state is test-owned).

# NOT problems — do not defend against them:
#   - Join links are reusable until the meeting ends (a BBB property, B §9). They are never logged (B-6), that is all.
#   - BBB accepts GET for create with every §4.1 parameter including preUploadedPresentation (it fetches the URL).
#   - SHA-256 is accepted by BBB 3.0 by default (supportedChecksumAlgorithms); L-11 only confirms it.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ===== CREATED here: src/Meet.Core/Bbb/ (namespace Meet.Core.Bbb), one file each — contracts §3.5, §4.4 =====
public interface IBbbApiClient
{
    Task<BbbResult<BbbCreated>> CreateMeetingAsync(BbbCreateMeetingRequest request, CancellationToken cancellationToken);
    Uri BuildJoinUrl(BbbJoinRequest request);                                   // pure; never logged (B-18, B-6)
    Task<BbbResult<BbbEnded>> EndMeetingAsync(MeetingId id, CancellationToken cancellationToken);
    Task<BbbResult<IReadOnlyList<BbbMeetingSummary>>> GetMeetingsAsync(CancellationToken cancellationToken);
    Task<BbbResult<BbbMeetingInfo>> GetMeetingInfoAsync(MeetingId id, CancellationToken cancellationToken);
}

public abstract record BbbResult<T>                                            // B-5
{
    private BbbResult() { }
    public sealed record Success(T Value) : BbbResult<T>;
    public sealed record ApiError(string MessageKey, string Message) : BbbResult<T>;
    public sealed record Unavailable(string Reason) : BbbResult<T>;            // "timeout" | "transport" | "http-<code>" | "unparsable"
    public bool IsSuccess => this is Success;
}

public sealed record BbbCreateMeetingRequest(MeetingId MeetingId, string Name, RoomSettings Settings,
    Uri EndedCallbackUrl, Uri? PresentationUrl, string? PresentationName, SiteId Site);
public sealed record BbbCreated(MeetingId MeetingId, DateTime CreateTimeUtc);
public sealed record BbbJoinRequest(MeetingId MeetingId, UserRef User, JoinRole Role, bool AsGuest, string RoomName);
public sealed record BbbEnded(bool WasRunning);
public sealed record BbbMeetingSummary(MeetingId? Id, string RawMeetingId, string Name, bool Running,
    bool HasBeenForciblyEnded, long EndTime, int ParticipantCount, int VideoCount, int ModeratorCount,
    int ListenerCount, int VoiceParticipantCount, DateTime CreateTimeUtc,
    IReadOnlyDictionary<string, string> Metadata)                             // keys lowercase (G8)
{
    public bool HasEnded => HasBeenForciblyEnded || EndTime != 0;             // B-21, B-31 use this one definition
}
public sealed record BbbMeetingInfo(BbbMeetingSummary Summary, IReadOnlyList<BbbAttendee> Attendees);
public sealed record BbbAttendee(string FullName, string UserId, JoinRole Role);
```
`BbbMeetingSummary.HasEnded` is the one place the "ended" test lives (B-21, B-31); PRPs 08 and 10 call it.
`BbbResult<T>` uses nested case records in one file (a tightly coupled helper set, allowed by C-3).

```csharp
// ===== CREATED here: src/Meet.Core/Options/BbbOptions.cs — contracts §3.11, §7, B §5, X-11 =====
namespace Meet.Core.Options;
public sealed class BbbOptions
{
    public const string SectionName = "Meet:Bbb";
    public Uri ApiBaseUrl { get; set; } = null!;              // https://<site>.bbb.internal/bigbluebutton/api/ (G13)
    public Uri PublicBaseUrl { get; set; } = null!;           // https://<site>.bbb.internal (B-19)
    public string SharedSecretFile { get; set; } = "/run/secrets/bbb_shared_secret";
    public string ChecksumAlgorithm { get; set; } = "sha256"; // G12, B-7, B OQ-8
    public TimeSpan RequestTimeout { get; set; } = TimeSpan.FromSeconds(10);   // B-4
    public Uri CallbackBaseUrl { get; set; } = new("https://meet.bbb.internal");  // B-24, X-19 (used by 10, 11)
    public Uri LogoUrl { get; set; } = new("https://meet.bbb.internal/branding/meet-logo.png");      // X-18
    public Uri DarkLogoUrl { get; set; } = new("https://meet.bbb.internal/branding/meet-logo-dark.png");
    public Uri LogoutUrl { get; set; } = new("https://meet.bbb.internal/");                         // W-1, W-66
    public int ExpireWhenLastUserLeftMinutes { get; set; } = 1;                // B-29
    public int ExpireIfNoUserJoinedMinutes { get; set; } = 5;                  // B-29
    public string DisabledFeatures { get; set; } = "externalVideos,liveTranscription";   // X-6
    public string Welcome { get; set; } = "Welcome to <b>%%CONFNAME%%</b>.";   // B OQ-15
}
```
`LogoutUrl` is not in B §5's table; it is the fixed `logoutURL` value of B §4.1 made configurable so a test can
assert it and a future site rename needs no code change. It is listed under *Contract gaps* (C-2). The
presentation keys of B §5 (`PresentationMaxBytes`, `PresentationLinkLifetime`) are **not** here: contracts §7 puts
them under `Meet:Presentations` (PRP 11).

```csharp
// ===== CREATED here: src/Meet.Bbb/ (namespace Meet.Bbb) — contracts §3.12 =====
public enum BbbChecksumAlgorithm { Sha1, Sha256, Sha384, Sha512 }

public static class BbbCallName                                   // B-2: the ONLY call names the client can emit
{
    public const string Create = "create";
    public const string Join = "join";
    public const string End = "end";
    public const string GetMeetings = "getMeetings";
    public const string GetMeetingInfo = "getMeetingInfo";
    public static IReadOnlySet<string> All { get; } = new HashSet<string>(StringComparer.Ordinal)
        { Create, Join, End, GetMeetings, GetMeetingInfo };
}

public static class BbbChecksumSigner                             // pure, B-7 – B-10
{
    public static string Sign(string call, string query, string secret, BbbChecksumAlgorithm algorithm);
    // throws ArgumentException when call is not in BbbCallName.All or secret is empty
}

public sealed class BbbQueryBuilder                               // B-8: ordered, RFC 3986, never '+'
{
    public BbbQueryBuilder Add(string name, string value);        // name must be non-empty, ASCII, no '=' or '&'
    public BbbQueryBuilder Add(string name, bool value);          // "true" / "false" lowercase
    public BbbQueryBuilder Add(string name, int value);           // invariant culture
    public BbbQueryBuilder Add(string name, Uri value);           // value.AbsoluteUri, encoded as a value (B-8)
    public string Build();                                        // "a=1&b=x%20y" (no leading '?'), "" when empty
}

public sealed class BbbApiClient : IBbbApiClient
{
    public BbbApiClient(IHttpClientFactory httpClientFactory, IOptions<BbbOptions> options,
        IOptions<MeetOptions> meetOptions, TimeProvider timeProvider, ILogger<BbbApiClient> logger);
}

public static class BbbServiceCollectionExtensions
{
    public static IServiceCollection AddMeetBbb(this IServiceCollection services, IConfiguration configuration);
}
```

```csharp
// ===== EXTENDED here: src/Meet.Core/MeetDefaults.cs (02) — add, do not create a second constants class =====
public const string BbbOrigin = "Meet";                     // meta_bbb-origin (W §16: "Meet", not "meet")
public const string BbbMeetingLayout = "SMART_LAYOUT";      // B §4.1
public const string BbbGuestPolicyAsk = "ASK_MODERATOR";    // B-16
public const string BbbGuestPolicyAccept = "ALWAYS_ACCEPT"; // B-16, B OQ-10
public const string BbbClientTitlePrefix = "Meet – ";       // U+2013, B §4.2, W-3
```
(`record=false`, `allowStartStopRecording=false`, `autoStartRecording=false` are literal `false` values in
`BbbApiClient.BuildCreateQuery` with no switch, B-14; they need no named constant.)

### Task list — in order
1. **CHECK** `Directory.Packages.props` for `Microsoft.Extensions.Http`, `Microsoft.Extensions.Options.ConfigurationExtensions`,
   `Microsoft.Extensions.Logging.Abstractions`, `Microsoft.Extensions.Diagnostics.Testing` at the pinned 10.0.x
   patch; **MODIFY** to add any that are missing (same patch as the other `Microsoft.*` packages). **MODIFY**
   `src/Meet.Bbb/Meet.Bbb.csproj` to reference them (no version attribute) and `<InternalsVisibleTo Include="Meet.Bbb.Tests" />`.
2. **CREATE** the nine files in `src/Meet.Core/Bbb/` exactly as above. No XML, no `HttpClient`, no BBB parameter
   names in Core (C-4, C-5).
3. **CREATE** `src/Meet.Core/Options/BbbOptions.cs` and its validator following PRP 02's pattern for `MeetOptions`
   (search `src/Meet.Core/Options` for `IValidateOptions`; if 02 used a nested `Validator` class, do the same). The
   validator checks (B §5 last paragraph): `ApiBaseUrl` absolute `https` ending in `/bigbluebutton/api/` (G13);
   `PublicBaseUrl` absolute `https` with path `/` only; `CallbackBaseUrl`, `LogoUrl`, `DarkLogoUrl`, `LogoutUrl`
   absolute `https`; `ChecksumAlgorithm` one of `sha1|sha256|sha384|sha512` (case-insensitive); `RequestTimeout`
   between 1 s and 60 s; both expire minutes ≥ 1; `DisabledFeatures` matches `^[A-Za-z]+(,[A-Za-z]+)*$` (empty
   allowed); `Welcome` ≤ 500 chars; and `SecretFile.Read(SharedSecretFile)` returns a non-empty string (catch its
   `InvalidOperationException` and report the **path** only, G14).
4. **EXTEND** `src/Meet.Core/MeetDefaults.cs` with the five constants above.
5. **CREATE** `src/Meet.Bbb/BbbChecksumAlgorithm.cs`, `BbbCallName.cs`, `BbbQueryBuilder.cs`,
   `BbbChecksumSigner.cs`, and internal `BbbChecksumAlgorithmParser.cs` (`bool TryParse(string, out
   BbbChecksumAlgorithm)`; also used by the validator in Meet.Bbb's `AddMeetBbb`, see Integration points).
6. **CREATE** internal `src/Meet.Bbb/BbbXmlReader.cs` — parses a reply stream into `BbbResult<T>` (pseudocode below).
7. **CREATE** internal `src/Meet.Bbb/BbbLog.cs` — `[LoggerMessage]` methods (pseudocode below).
8. **CREATE** `src/Meet.Bbb/BbbApiClient.cs` — `BuildCreateQuery`, `BuildJoinUrl`, `SendAsync<T>`, the five calls,
   the one create retry (B-12, B OQ-18).
9. **CREATE** `src/Meet.Bbb/BbbServiceCollectionExtensions.cs` — `AddMeetBbb` (Integration points).
10. **CREATE** `tests/Meet.Bbb.Tests/Fixtures/*.xml` — recorded-shape replies (§6 list), lab-only values.
11. **CREATE** `tests/Meet.Testing/Fakes/FakeBbbServer.cs` (+ `FakeBbbMeeting.cs`, `FakeBbbCall.cs` as public helper
    records in the same folder; they belong to the fake, C-3 helper exception) — pseudocode below.
12. **CREATE** the tests of §6 in `tests/Meet.Bbb.Tests/` (`BbbChecksumSignerTests`, `BbbQueryBuilderTests`,
    `BbbCreateParametersTests`, `BbbJoinUrlTests`, `BbbReplyParsingTests`, `BbbApiClientTransportTests`,
    `BbbLoggingTests`, `BbbOptionsTests`, `BbbSourceRulesTests`, `FakeBbbServerTests`).
13. **UPDATE** `docs/test-plan.md` — add lab cases `TP-BBB-01` … for L-4 – L-9, L-11 – L-16 pointing at PRP 22
    (one line each: what to do, pass condition, rule), if PRP 01 has not already listed them.
14. **RUN** §6 until green; tick §1; set `status: done`.

### Pseudocode for the non-obvious parts
```csharp
// BbbChecksumSigner.Sign — B-7, B-9
var input = Encoding.UTF8.GetBytes(call + query + secret);          // query WITHOUT '?', WITHOUT checksum
byte[] hash = algorithm switch
{
    BbbChecksumAlgorithm.Sha1 => SHA1.HashData(input),
    BbbChecksumAlgorithm.Sha256 => SHA256.HashData(input),
    BbbChecksumAlgorithm.Sha384 => SHA384.HashData(input),
    BbbChecksumAlgorithm.Sha512 => SHA512.HashData(input),
    _ => throw new ArgumentOutOfRangeException(nameof(algorithm)),
};
return Convert.ToHexStringLower(hash);                              // lowercase hex (B-7)

// BbbQueryBuilder.Add(name, value): _parts.Add(name + "=" + Uri.EscapeDataString(value));   // G1
// BbbQueryBuilder.Build(): string.Join('&', _parts)
```

```csharp
// BbbApiClient.BuildCreateQuery — exactly B §4.1, in this order, nothing else (B-13). Not sent, ever:
// attendeePW, moderatorPW, moderatorOnlyMessage, endWhenNoModerator, duration, maxParticipants, any recording
// or callback parameter other than meetingEndedURL.
var q = new BbbQueryBuilder()
    .Add("meetingID", r.MeetingId.ToString())                       // lowercase D (B-11)
    .Add("name", r.Name)
    .Add("record", false)                                           // B-14: literal, no switch
    .Add("allowStartStopRecording", false)
    .Add("autoStartRecording", false)
    .Add("muteOnStart", r.Settings.MuteOnJoin)                      // B-15: always explicit
    .Add("guestPolicy", r.Settings.WaitingRoom ? MeetDefaults.BbbGuestPolicyAsk : MeetDefaults.BbbGuestPolicyAccept)
    .Add("meetingExpireWhenLastUserLeftInMinutes", o.ExpireWhenLastUserLeftMinutes)
    .Add("meetingExpireIfNoUserJoinedInMinutes", o.ExpireIfNoUserJoinedMinutes)
    .Add("meetingEndedURL", r.EndedCallbackUrl)                     // contains ?token=… → encoded as a value (B-8)
    .Add("logoutURL", o.LogoutUrl)
    .Add("logo", o.LogoUrl)
    .Add("darklogo", o.DarkLogoUrl);
if (o.DisabledFeatures.Length > 0) q.Add("disabledFeatures", o.DisabledFeatures);   // X-6
q.Add("meetingLayout", MeetDefaults.BbbMeetingLayout)
 .Add("welcome", o.Welcome);                                        // B OQ-15
if (r.PresentationUrl is not null)                                  // only with a file (PRP 11)
{
    q.Add("preUploadedPresentation", r.PresentationUrl);
    q.Add("preUploadedPresentationName", r.PresentationName ?? throw new ArgumentException(...));
}
q.Add("meta_bbb-origin", MeetDefaults.BbbOrigin)
 .Add("meta_bbb-origin-site", r.Site.Value)
 .Add("meta_bbb-origin-room-name", r.Name);                         // never passwords, hashes, tokens, owners
// ArgumentException (programming error, B-5) when: Name blank or > 100 chars; EndedCallbackUrl not absolute https;
// PresentationUrl set without PresentationName or vice versa.
```

```csharp
// BbbApiClient.BuildJoinUrl — B §4.2, on PublicBaseUrl (B-19). Pure, no I/O, never logged.
var q = new BbbQueryBuilder()
    .Add("meetingID", r.MeetingId.ToString())
    .Add("fullName", r.User.DisplayName)                            // AD display name (B §4.2, W-65)
    .Add("userID", r.User.ObjectGuid.ToString("D"))                 // B OQ-9: AD object GUID, lowercase
    .Add("role", r.Role == JoinRole.Moderator ? "MODERATOR" : "VIEWER");   // B-20
if (r.AsGuest)
{
    if (r.Role == JoinRole.Moderator) throw new ArgumentException("An owner never joins as guest (B-16).");
    q.Add("guest", true);                                           // non-owners with the waiting room on only
}
q.Add("redirect", true)
 .Add("userdata-bbb_client_title", MeetDefaults.BbbClientTitlePrefix + r.RoomName)
 .Add("userdata-bbb_auto_join_audio", true)
 .Add("userdata-bbb_skip_echotest_if_previous_device", true);
var query = q.Build();
return new Uri(_publicBase, "bigbluebutton/api/join?" + query + "&checksum=" + Sign(BbbCallName.Join, query));
// Not sent: password, avatarURL, createTime (B §4.2).
```

```csharp
// BbbApiClient.SendAsync<T> — one call, one log line, never throws for FAILED (B-5)
private async Task<BbbResult<T>> SendAsync<T>(string call, string query, MeetingId? id,
    Func<XElement, BbbResult<T>> map, CancellationToken ct)
{
    var checksum = BbbChecksumSigner.Sign(call, query, _secret, _algorithm);
    var uri = new Uri(_apiBase, call + "?" + (query.Length == 0 ? "" : query + "&") + "checksum=" + checksum);
    var started = _time.GetTimestamp();
    BbbResult<T> result;
    try
    {
        using var client = _factory.CreateClient("bbb");                  // Timeout = RequestTimeout
        using var response = await client.GetAsync(uri, HttpCompletionOption.ResponseHeadersRead, ct);
        if (!response.IsSuccessStatusCode)
            result = new BbbResult<T>.Unavailable("http-" + (int)response.StatusCode);
        else
        {
            await using var body = await response.Content.ReadAsStreamAsync(ct);
            result = await BbbXmlReader.ReadAsync(body, map, ct);          // Unavailable("unparsable") on bad XML
        }
    }
    catch (OperationCanceledException) when (!ct.IsCancellationRequested)  // G4: HttpClient.Timeout
    { result = new BbbResult<T>.Unavailable("timeout"); }
    catch (HttpRequestException ex)
    { result = new BbbResult<T>.Unavailable("transport"); _log.TransportFailed(call, ex.HttpRequestError); }
    BbbLog.CallCompleted(_logger, call, id?.ToString(), Outcome(result), MessageKey(result),
        (long)_time.GetElapsedTime(started).TotalMilliseconds);
    return result;
}
```

```csharp
// BbbXmlReader — B-5, G5 – G11
// <response><returncode>SUCCESS|FAILED</returncode>…<messageKey/><message/></response>
// root not <response> or no <returncode> → Unavailable("unparsable")
// FAILED → ApiError(messageKey ?? "unknown", message ?? "")       (caller-specific remaps below)
// SUCCESS → map(root)
// getMeetings:   root.Element("meetings")?.Elements("meeting") ?? [] → ReadSummary each (G5: noMeetings = [])
// getMeetingInfo: root itself is the meeting → ReadSummary(root) + root.Element("attendees")?.Elements("attendee")
//                 → BbbAttendee(fullName, userID, role == "MODERATOR" ? Moderator : Viewer)
// create:        BbbCreated(Parse(meetingID), FromUnixMs(createTime))  (duplicateWarning is SUCCESS, G6)
// end:           SUCCESS → BbbEnded(true); FAILED with messageKey "notFound" → Success(BbbEnded(false)) (G7)
// ReadSummary(e): meetingID, meetingName, running, hasBeenForciblyEnded, endTime, participantCount, videoCount,
//   moderatorCount, listenerCount, voiceParticipantCount, createTime; metadata = e.Element("metadata")?.Elements()
//   .ToDictionary(x => x.Name.LocalName.ToLowerInvariant(), x => x.Value) ?? empty (G8). Missing numeric element → 0;
//   non-numeric → the whole reply is Unavailable("unparsable") (BBB never sends that; it means a proxy page).
```

```csharp
// BbbLog — B-6: call name, meeting id, outcome, messageKey, duration. NEVER uri, query, checksum, secret, token,
// fullName, join URL. Event ids 5000–5099 reserved for PRP 05.
[LoggerMessage(5001, LogLevel.Debug,   "BBB {Call} {MeetingId} {Outcome} {MessageKey} in {DurationMs} ms")]
public static partial void CallCompleted(ILogger l, string call, string? meetingId, string outcome, string? messageKey, long durationMs);
[LoggerMessage(5002, LogLevel.Warning, "BBB {Call} failed: {Outcome} {MessageKey} after {DurationMs} ms")]
public static partial void CallFailed(ILogger l, string call, string? meetingId, string outcome, string? messageKey, long durationMs);
[LoggerMessage(5003, LogLevel.Information, "BBB create for {MeetingId} retried once after {Reason}")]
public static partial void CreateRetried(ILogger l, string meetingId, string reason);
[LoggerMessage(5004, LogLevel.Warning, "BBB {Call} transport error {Error}")]
public static partial void TransportFailed(ILogger l, string call, HttpRequestError error);
// getMeetings succeeds every 10 s: Debug, never Information. Failures are logged here once per CALL; PRP 08
// logs the health TRANSITION once (P-12.2). Do not add a second per-cycle warning there.
```

```csharp
// CreateMeetingAsync — B-12, B OQ-18: one retry on Unavailable, same meetingID, same query string
var query = BuildCreateQuery(request).Build();
var result = await SendAsync(BbbCallName.Create, query, request.MeetingId, ReadCreated, ct);
if (result is BbbResult<BbbCreated>.Unavailable u)
{
    BbbLog.CreateRetried(_logger, request.MeetingId.ToString(), u.Reason);
    result = await SendAsync(BbbCallName.Create, query, request.MeetingId, ReadCreated, ct);
}
return result;                                                       // never a new id (B-12)
```

```csharp
// FakeBbbServer : HttpMessageHandler (tests/Meet.Testing/Fakes) — contracts §3.14
public sealed class FakeBbbServer : HttpMessageHandler
{
    public const string TestSecret = "lab-secret-not-real";          // B-10's made-up secret
    public FakeBbbServer(string algorithm = "sha256", TimeProvider? time = null);
    public IReadOnlyList<FakeBbbCall> Calls { get; }                 // (Call, IReadOnlyList<KeyValuePair<string,string>> Parameters decoded, bool ChecksumValid)
    public FakeBbbMeeting AddMeeting(string rawMeetingId, string name, IDictionary<string,string>? metadata = null);
    public void AddAttendee(string rawMeetingId, string fullName, string userId, string role);
    public void SetCounts(string rawMeetingId, int participants, int videos, int moderators = 0);
    public void MarkEnded(string rawMeetingId);                      // hasBeenForciblyEnded=true, endTime=now
    public void Remove(string rawMeetingId);                         // gone from getMeetings
    public void FailNext(string call, string messageKey, string message = "scripted"); // FAILED reply once
    public void RespondWithStatus(string call, HttpStatusCode status);                  // e.g. 502 HTML page
    public void DelayNext(string call, TimeSpan delay);              // honours the request's CancellationToken
    public void ThrowNext(string call, Exception exception);         // e.g. new HttpRequestException(...)
    public int CallCount(string call);
    // SendAsync: path must be /bigbluebutton/api/{call}; call ∉ the five → 404.
    // Re-hashes the RAW query (request.RequestUri.Query without '?', minus the trailing "&checksum=…") with its OWN
    // SHA code (never Meet.Bbb's signer: no tautology). Mismatch → FAILED/checksumError, recorded ChecksumValid=false.
    // create: duplicate id → SUCCESS + duplicateWarning; new id → meeting with running=false, metadata from meta_*
    //         params (keys lowercased, G8), createTime = time.GetUtcNow() ms.
    // end: unknown → FAILED/notFound; known → MarkEnded + SUCCESS/sentEndMeetingRequest.
    // getMeetings: all meetings not Removed (ended ones keep their flags until Remove, like BBB shortly after end);
    //              none → SUCCESS + <meetings/> + noMeetings (G5).
    // getMeetingInfo: unknown → FAILED/notFound; else the meeting with <attendees>.
    protected override void Dispose(bool disposing) { }               // G15
}
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `AddMeetBbb(services, configuration)`: `services.AddOptions<BbbOptions>().Bind(configuration.GetSection(BbbOptions.SectionName)).ValidateOnStart()` + the validator; `services.AddHttpClient("bbb", c => c.Timeout = <RequestTimeout from options>).RemoveAllLoggers()` (G3) — read the timeout through `IOptions<BbbOptions>` in the `(sp, client)` overload; `services.AddSingleton<IBbbApiClient, BbbApiClient>()`. No `ServerCertificateCustomValidationCallback`, ever (B-4): the default handler validates against the container trust (`SSL_CERT_FILE=/run/config/ca-bundle.pem`, D-104, set by PRP 21) |
| Composition (06) | `ServiceRegistration` calls `services.AddMeetBbb(configuration)` (06 owns the file; if 06 is not done yet, 06 adds the call — record it in 06's task list via *Contract gaps*) |
| Options | `Meet:Bbb` keys as contracts §7; defaults above; `appsettings.json` (06) carries none of them except defaults already in code; per-site values come from `appsettings.Site.json` (21) |
| Test host (06) | `MeetWebApplicationFactory` replaces the primary handler: `services.AddHttpClient("bbb").ConfigurePrimaryHttpMessageHandler(() => fakeBbbServer)` and points `SharedSecretFile` at a `TempFolder` file containing `FakeBbbServer.TestSecret` |
| Consumers | 08 `GetMeetingsAsync` (with its own 5 s CTS, G4); 10 create/join/end/info; 15 attendees; 22 confirms parameters |
| Deploy (21) | `bbb_shared_secret` secret file = bbb-docker `.env` `SHARED_SECRET` (D-102); `Meet:Bbb:ApiBaseUrl`, `PublicBaseUrl`, `CallbackBaseUrl` rendered per site |

## 6. Validation loop

Conforms to PRP 01 (testing strategy): `Method_Condition_Expectation`, hand-written fakes only, xUnit 2.9.x,
FluentAssertions 7.2.x.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
All in `tests/Meet.Bbb.Tests` unless noted. Secret = `lab-secret-not-real` everywhere.

**Golden checksum vectors** (B-10; SHA-1/384/512 computed with `sha1sum`/`sha384sum`/`sha512sum` over the same
`call + query + secret` strings and recorded here, so the table is the test data):

| Call | Query | Algorithm | Checksum |
| --- | --- | --- | --- |
| `getMeetings` | *(empty)* | sha256 | `da9b55c86e24d4ec74f4ac590127a8b359e5879a40ad85bee6d2e34948581211` |
| `getMeetingInfo` | `meetingID=7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f` | sha256 | `f37f4ae136f6c6042e6b30f500b44f971c7285d6665a6bcb56e55fd1729548cc` |
| `create` | `name=Weekly%20sync&meetingID=7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f&record=false` | sha256 | `fbb72a692f06527e9686fbff3e6d22e92af36b4705822bca720f472ad0ec7474` |
| `getMeetings` | *(empty)* | sha1 | `c3c585f0cf2b38fd3aa515e65184d8fda479becc` |
| `getMeetingInfo` | as above | sha1 | `dd1fa1f56deed69c737f2b441aa5f7f8f4676aa2` |
| `create` | as above | sha1 | `482a6699b612f57f824f6eff4cbbc1a12d66a2bc` |
| `getMeetings` | *(empty)* | sha384 | `5f04df7a062aca58f4af8b36d968bb9b80d9842d9337b837272479d41c433891f8f09fa4aed87121f34efd88d0ccf414` |
| `create` | as above | sha384 | `500336a1a2ca59c187f9cfb9d6695f9f95ee692605a721a9751558bdfd1209bec7e6a437efe084f409b6c8584773cfec` |
| `getMeetings` | *(empty)* | sha512 | `042e660439ae386e310681d2a67024f0d10170378c0b7ff226a7bed48926a30bc2ab42974d3adf23ff9ab07555d247ce1da6575ab544ee9e239d0665a36b9a6f` |
| `create` | as above | sha512 | `a1fe9f91777f30c225626ecf08e146d653e0c613c0f1ad3a1b1b9fb982a91f0f44f0f4723b1b84817b52a2e8028af60edb87fd4e40bd76197847054adf586bf2` |

**Encoding vectors** (B-8; computed with Python `urllib.parse.quote(s, safe="-._~")`, which is RFC 3986):

| Input | Encoded |
| --- | --- |
| `Café & Co = 1+1` | `Caf%C3%A9%20%26%20Co%20%3D%201%2B1` |
| `Meet – Weekly sync` (U+2013) | `Meet%20%E2%80%93%20Weekly%20sync` |
| `Welcome to <b>%%CONFNAME%%</b>.` | `Welcome%20to%20%3Cb%3E%25%25CONFNAME%25%25%3C%2Fb%3E.` |
| `https://meet.bbb.internal/bbb/meeting-ended/7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f?token=Ab-_9` | `https%3A%2F%2Fmeet.bbb.internal%2Fbbb%2Fmeeting-ended%2F7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f%3Ftoken%3DAb-_9` |
| `a~b.c_d-e` | `a~b.c_d-e` (unchanged) |
| `日本` | `%E6%97%A5%E6%9C%AC` |

| Test | Asserts | Rule |
| --- | --- | --- |
| `Sign_GoldenVector_ReturnsExpectedChecksum` (`[Theory]` over the 10 rows) | exact lowercase hex | B-7, B-10 |
| `Sign_CallNotAllowed_Throws` | `getRecordings` → `ArgumentException` | B-2 |
| `Sign_EmptySecret_Throws` | — | B-3 |
| `Build_EncodingVector_MatchesRfc3986` (`[Theory]` over the 6 rows) | exact string | B-8 |
| `Build_Space_NeverPlus` | no `+` in output for any input containing a space | B-8 |
| `Build_KeepsInsertionOrder` | `b=1&a=2` stays in that order | B-8 |
| `Build_NoParameters_ReturnsEmpty` and `GetMeetings_NoParameters_SendsOnlyChecksum` (FakeBbbServer records `checksum=` as the whole query) | — | B-9 |
| `CreateMeeting_MuteWaitingPresentationMatrix_SendsExactParameterSet` (`[Theory]` 2 × 2 × 2) | parameter **names in order** equal the B §4.1 list for that case; values: `muteOnStart` = setting, `guestPolicy` = `ASK_MODERATOR`/`ALWAYS_ACCEPT`, presentation pair present only with a file | B-13, B-15, B-16 |
| `CreateMeeting_Always_SendsRecordingOffTriple` | `record=false`, `allowStartStopRecording=false`, `autoStartRecording=false` on every case | B-14, W-85 |
| `CreateMeeting_Always_SendsNoForbiddenParameter` | none of `attendeePW`, `moderatorPW`, `moderatorOnlyMessage`, `endWhenNoModerator`, `duration`, `maxParticipants`, any name containing `record` other than the three, `meta_` beyond the three | B §4.1 "Not sent" |
| `CreateMeeting_Always_SendsFixedValues` | expire 1/5, `logoutURL=https://meet.bbb.internal/`, both logos (X-18), `disabledFeatures=externalVideos,liveTranscription`, `meetingLayout=SMART_LAYOUT`, `welcome` (B OQ-15), `meta_bbb-origin=Meet`, `meta_bbb-origin-site=y`, `meta_bbb-origin-room-name=<name>` | B-29, X-6, B OQ-7 |
| `CreateMeeting_EmptyDisabledFeatures_OmitsParameter` | — | X-6 |
| `CreateMeeting_CallbackUrlWithToken_IsEncodedAsOneValue` | decoded `meetingEndedURL` equals the input URI; raw query contains `%3Ftoken%3D` | B-8, B-24 |
| `CreateMeeting_PresentationUrlWithoutName_Throws` | — | B-5 |
| `CreateMeeting_Unavailable_RetriesOnceWithSameQuery` | FakeBbbServer `ThrowNext(create)` → 2 create calls, identical raw queries, result Success | B-12 |
| `CreateMeeting_UnavailableTwice_ReturnsUnavailable` | exactly 2 calls, no third | B-12 |
| `CreateMeeting_ApiError_DoesNotRetry` | 1 call; `ApiError` with the messageKey | B-12 |
| `CreateMeeting_DuplicateWarning_ReturnsSuccess` | fixture `create-duplicate.xml` | G6 |
| `BuildJoinUrl_Owner_ModeratorWithoutGuest` | `role=MODERATOR`, no `guest` even with waiting room | B-16, B-20 |
| `BuildJoinUrl_NonOwnerWaitingRoomOn_ViewerWithGuest` | `role=VIEWER`, `guest=true` | B-16 |
| `BuildJoinUrl_NonOwnerWaitingRoomOff_ViewerWithoutGuest` | — | B-16 |
| `BuildJoinUrl_ModeratorAsGuest_Throws` | — | B-16 |
| `BuildJoinUrl_Always_UsesPublicBaseUrlAndExactParameters` | scheme+host = `PublicBaseUrl`, path `/bigbluebutton/api/join`, names in order: `meetingID, fullName, userID, role, [guest], redirect, userdata-bbb_client_title, userdata-bbb_auto_join_audio, userdata-bbb_skip_echotest_if_previous_device, checksum`; `userID` = lowercase GUID; title `Meet – <room>`; never `127.0.0.1` or `48087` | B-19, B-22, W-65 |
| `BuildJoinUrl_Always_ChecksumVerifiesWithJoinCallName` | FakeBbbServer's independent verifier accepts it | B-7 |
| `Parse_SuccessGetMeetings_MapsCountsFlagsAndMetadata` (fixture `getMeetings-two.xml`) | counts, `Running`, `HasEnded`, `CreateTimeUtc` Kind Utc, metadata keys lowercase | B-34, G8, G9 |
| `Parse_EmptyGetMeetings_ReturnsEmptyList` (`getMeetings-empty.xml`, `noMeetings`) | `Success([])` | G5 |
| `Parse_NonGuidMeetingId_IdNullRawKept` | — | G10 |
| `Parse_UppercaseGuidMeetingId_IdNull` | — | G10, C-7 |
| `Parse_GetMeetingInfoWithAttendees_MapsNameUserIdRole` (`getMeetingInfo-attendees.xml`) | 2 attendees, roles | B §6 |
| `Parse_NotFound_ReturnsApiErrorNotFound` (`getMeetingInfo-notFound.xml`) | — | B-5 |
| `Parse_ChecksumError_ReturnsApiError` (`checksumError.xml`) | — | B-5 |
| `EndMeeting_NotFound_ReturnsSuccessWasRunningFalse` | — | G7 |
| `EndMeeting_Running_ReturnsSuccessWasRunningTrue` | — | B-28 |
| `Send_HtmlErrorPage_ReturnsUnavailableUnparsable` | `RespondWithStatus(502)` and a 200 HTML body | B-5, G11 |
| `Send_DtdInReply_ReturnsUnavailableAndResolvesNothing` | XML with `<!DOCTYPE` → Unavailable | G11 |
| `Send_Timeout_ReturnsUnavailableTimeout` | `DelayNext` > `RequestTimeout` (use a 200 ms timeout in the test options) | B-5, G4 |
| `Send_CallerCancelled_ThrowsOperationCanceled` | caller token cancelled → exception, not a result | G4 |
| `Send_TransportError_ReturnsUnavailableTransport` | `ThrowNext(new HttpRequestException(...))` | B-5 |
| `BbbCallName_AllowedSet_IsExactlyTheFiveCalls` | `BbbCallName.All` = the 5; every `public const string` in the class is in `All` | B-2 |
| `BbbApiClient_AllOperations_EmitOnlyAllowedCallNames` | after one of each operation, `FakeBbbServer.Calls` call names ⊆ `All` | B-2 |
| `BbbSource_HasNoRecordingCallNames` (`SourceScanner` over `src/**`) | no `getRecordings`, `publishRecordings`, `deleteRecordings`, `updateRecordings`, `getRecordingTextTracks`, `putRecordingTextTrack` | B-2, W-85 |
| `BbbSource_HasNoFormUrlEncoding` (`SourceScanner` over `src/Meet.Bbb/**`) | no `UrlEncode`, `FormUrlEncodedContent`, `ServerCertificateCustomValidationCallback`, `DangerousAcceptAnyServerCertificateValidator` | G1, B-4 |
| `BbbApiClient_AnyCall_LogsNeitherSecretNorChecksumNorQuery` | capture every log record (all levels, all categories incl. `System.Net.Http.*`) during create (with a token in the callback URL), join URL build, end, getMeetings, getMeetingInfo, a FAILED and a timeout: no record contains the secret, any 40/64/96/128-hex checksum, `token=`, `checksum=`, `meetingEndedURL`, `?`, or the join URL | B-3, B-6, G3 |
| `BbbApiClient_EachCall_LogsCallNameIdOutcomeDuration` | structured state has `Call`, `MeetingId`, `Outcome`, `DurationMs` | B-6 |
| `BbbOptions_EmptySecretFile_FailsValidationNamingPathOnly` (`TempFolder`) | message contains the path, not the content | B-3, G14 |
| `BbbOptions_UnknownAlgorithm_FailsValidation` / `_HttpApiBase_Fails` / `_ApiBaseWithoutTrailingSlash_Fails` | — | B §5, G13 |
| `BbbOptions_Defaults_MatchContracts` | every default equals contracts §7 / B §5 | X-11 |
| `AddMeetBbb_Resolves_ClientAndValidatesOnStart` (`[Trait("Category","Integration")]`, a host with `ValidateOnStart`) | bad config → `OptionsValidationException` at `StartAsync` | B §5 |
| `FakeBbbServer_WrongSecret_AnswersChecksumError` (in `tests/Meet.Testing.Tests` if PRP 01 created it, else `Meet.Bbb.Tests`) | — | §3.14 |

Fixture files (`tests/Meet.Bbb.Tests/Fixtures/`): `getMeetings-two.xml` (one Meet meeting with all three `meta`
keys and counts, one non-GUID meeting), `getMeetings-empty.xml`, `getMeetingInfo-attendees.xml`,
`getMeetingInfo-notFound.xml`, `checksumError.xml`, `create-success.xml`, `create-duplicate.xml`,
`end-success.xml`, `end-notFound.xml`. Shapes follow the BBB 3.0 API reference; values are made up (lab-only data).

```bash
dotnet test tests/Meet.Bbb.Tests -c Release
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (no real BBB needed):
- [ ] `dotnet run --project src/Meet.Web` with `appsettings.Development.json` (fake BBB, PRP 06) starts; with
      `Meet:Bbb:SharedSecretFile` pointing at an empty file it refuses to start and the message names the path only.
- [ ] Console log at Debug shows one `BBB getMeetings … Success` line per monitor cycle (after PRP 08) and no URL.

Lab (PRP 22 runs it; recorded here as a *Deviation* until then): on lab VM Y, a `create` signed by this client
returns `SUCCESS` (L-11), `end` with `meetingID` only returns `SUCCESS` (L-12), the join URL opens the meeting with
the title, logos, layout, audio and welcome expected (L-4, L-5, L-13, L-15, L-16), and `getMeetings` right after
create lists the meeting with lowercase `meta_` keys (L-14).

## 7. Anti-patterns

- Don't add a recording call, a recording parameter or a switch for `record` (B-2, B-14, W-85).
- Don't encode with `UrlEncode`, `FormUrlEncodedContent` or string concatenation of unencoded values (G1).
- Don't sign one string and send another; don't use `Uri.ToString()` for anything you send or compare (G2).
- Don't log a URL, query string, checksum, join URL, `fullName`, callback or presentation token, or the secret (B-6).
  Don't leave `IHttpClientFactory`'s default loggers on the `"bbb"` client (G3).
- Don't throw for `FAILED`; don't swallow a programming error (bad argument) as `Unavailable` (B-5).
- Don't treat caller cancellation as a timeout (G4).
- Don't call another site's BBB or `127.0.0.1:48087`; don't put the public host in `ApiBaseUrl` logic (B-1, B-19).
- Don't retry anything except `create`, and that once with the same id (B-12).
- Don't let XML types, BBB parameter names or `HttpClient` leak into `Meet.Core` (C-4, C-5).
- Don't set `ServerCertificateCustomValidationCallback` or ignore certificate errors (B-4).
- Don't verify checksums in `FakeBbbServer` with `BbbChecksumSigner` (tautology).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Checksum algorithm (B OQ-8, L-11) | no | `sha256`; `sha1/384/512` selectable by config | lab proof (PRP 22) |
| 2 | `welcome` text: BBB's default may link to bigbluebutton.org, unreachable in the air gap (B OQ-15, L-16, D OQ-D29) | no | `Welcome to <b>%%CONFNAME%%</b>.` from `Meet:Bbb:Welcome` | you; lab proof (PRP 22) |
| 3 | `userID` on join (B OQ-9) | no | AD object GUID, lowercase `D`, so who's in can be matched to owners | you |
| 4 | `guestPolicy` when the waiting room is off (B OQ-10) | no | `ALWAYS_ACCEPT`, sent explicitly | lab proof L-7 |
| 5 | Learning Dashboard (B OQ-1, X-6) | no | kept: `DisabledFeatures = externalVideos,liveTranscription`; adding `learningDashboard` is a config change | you |
| 6 | `duration` / `maxParticipants` (B OQ-14) | no | neither sent | you |
| 7 | `endWhenNoModerator` (B OQ-2, W Q-10) | no | not sent | you |
| 8 | Metadata key names (B OQ-7) | no | `meta_bbb-origin`, `meta_bbb-origin-site`, `meta_bbb-origin-room-name` | — |
| 9 | Retry of `create` after a transport failure (B OQ-18) | no | once, same `meetingID` | — |
| 10 | Request timeout (B-4) | no | 10 s (`Meet:Bbb:RequestTimeout`); the monitor uses its own 5 s (PRP 08) | — |
| 11 | Logo format (B OQ-19) | no | PNG ~200 × 50, light and dark, served by PRP 06 at X-18 paths | you |
| 12 | Are BBB 3.0.39's `disabledFeatures` names exactly `externalVideos`, `liveTranscription` (L-8)? | no | yes, per the BBB 3.0 API docs | lab proof (PRP 22) |

## Contract gaps raised by this PRP

1. **`BbbOptions.LogoutUrl`** (`Meet:Bbb:LogoutUrl`, default `https://meet.bbb.internal/`) is not in contracts §7 or
   B §5; B §4.1 fixes the value. Add the key to contracts §7's `Meet:Bbb:*` list and to B §5.
2. **`BbbOptions.ChecksumAlgorithm` is a string**, parsed in `Meet.Bbb` (G12), because `BbbChecksumAlgorithm` lives in
   `Meet.Bbb` and `BbbOptions` in `Meet.Core.Options`. Contracts §3.11/§3.12 should say so.
3. **Presentation keys.** B §5 lists `PresentationMaxBytes` and `PresentationLinkLifetime` under `Bbb`; contracts §7
   moves them to `Meet:Presentations` (PRP 11). B §5 needs a "Superseded by contracts §7" note (PRP 00's job per §1).
4. **Cancellation semantics** of `IBbbApiClient` (G4: caller cancellation throws, HTTP timeout is `Unavailable`) and the
   `BbbResult.Unavailable.Reason` values (`timeout`, `transport`, `http-<code>`, `unparsable`) should be written into
   contracts §4.4, because PRP 08's monitor depends on them.
5. **`BbbMeetingSummary.HasEnded`** is a computed member added to the §3.5 record (one definition of "ended" for B-21
   and B-31). Add it to the §3.5 row.
6. **Packages.** `Microsoft.Extensions.Http` (Meet.Bbb) and `Microsoft.Extensions.Diagnostics.Testing` (tests) are not
   in contracts §2.1's locked list; both are Microsoft 10.0.x packages at the pinned patch.
7. **`MeetDefaults` additions** (five BBB constants) — §3.1 already lists 05 under *Extended by*; no change needed
   beyond noting them.
8. **B §6 code shape** uses `Guid meetingId` and namespace `Meet.Bbb` for the port; contracts §4.4 (`MeetingId`,
   `Meet.Core.Bbb`) wins. B §6 needs the "Superseded" note.

## Deviations

(empty — filled while building)
