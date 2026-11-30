---
id: 09-peer-api-mtls
title: Peer API — mutual TLS, client, status and Live now feed, peer pull
status: ready
depends_on: [04-directory-ldaps, 06-web-shell-design-system, 08-site-status-router]
group: 2
milestone: v1
confidence: 6/10
---

# PRP 09 — Peer API — mutual TLS, client, status and Live now feed, peer pull

> `depends_on`: **04** — `IDirectoryService.GetUserAsync` (+ `CachingDirectoryService`, ≤ 60 s, P-3.2),
> `DirectoryUser`, `DirectoryUnavailableException`, `FakeDirectory` (to resolve `Meet-Acting-User`). **06** — the
> host: `Program.cs`, `KestrelSetup` (user listener 8080), `ServiceRegistration`, `ForwardedHeadersSetup`,
> `MeetWebApplicationFactory`, the global authorization set-up that `/internal/*` must opt out of. **08** —
> `ILocalSiteMonitor` (`Current`, `RunningMeetings`), `IAcceptingMeetingsState`, `SiteStatusBoard` with its
> `ViewOf` helper and `PeerView` seam, `Staleness`, `StatusOptions`. Also PRP 02's `SiteId`, `ISiteDirectory`,
> `PeerSiteOptions`, `LiveMeeting`, `UserRef`, `AuditEntry`, `UiText`; PRP 03's `IRoomStore.ListAsync`,
> `IAuditLog`; PRP 01's `TestCertificateAuthority`, `TempFolder`.

## 1. Goal

The two Meets can talk to each other, and nothing else can talk to them on the peer port. At the end of this PRP:
Kestrel has a second listener (container port 8443, published `127.0.0.1:5001`, X-1) that completes a TLS
handshake only for a client certificate that chains to the configured System O CA, carries clientAuth, is in date
and names a configured peer (never this site); `/internal/*` answers only there and pages answer only on the user
listener; `GET /internal/site-status` and `GET /internal/meetings?live=true` serve the in-memory snapshot and the
confirmed-running rooms; `PeerClient` calls a peer with its client certificate and validates the peer's server
certificate against the same trust anchor; `PeerPullService` pulls both reads from every peer every 15 s, keeps the
last good answer until it is stale (45 s), audits each availability change once (W-A30), and feeds peer
`SiteView`s into PRP 08's board and peer meetings into `ILiveMeetingsProvider.GetAllAsync`. `PeerPairFixture`
proves it with two real in-process hosts and a throwaway CA.

**Definition of done**
- [ ] Every type contracts §3.4, §3.12 (Meet.Peer rows) and §3.13 (rows owned by 09) gives to PRP 09 exists, one public
      type per file; `IPeerClient` declares **only** `GetSiteStatusAsync` and `GetLiveMeetingsAsync` (C-1; 12, 15–17
      add theirs).
- [ ] `PeerTlsOptions` binds `Meet:PeerTls` with `ValidateOnStart()` (files readable, certificate and key match)
      when `Meet:Peers` is non-empty; with no peers the host starts with no peer listener and no file checks
      (`dotnet run` with 06's development settings still works).
- [ ] The P-21 mutual-TLS cases pass on real Kestrel (`PeerPairFixture`): no client cert, wrong CA, wrong SAN,
      own-site cert, expired cert → no HTTP response; correct → 200; `/internal/*` on the user listener → 404;
      a page on the peer listener → 404.
- [ ] `PeerPuller_*` pass: site-id mismatch rejected, stale after 45 s, transition audited once each way, failure keeps
      the cache, feed hidden when the peer is unavailable.
- [ ] `PeerCallerFilter_*` pass: unknown or disabled acting user → 403 `user-not-allowed`; AD down → 503
      `directory-unavailable`.
- [ ] `PeerJson_UnknownMember_Ignored` passes.
- [ ] `tests/Meet.Testing/Fakes/FakePeerClient.cs` and `tests/Meet.Testing/Web/PeerPairFixture.cs` exist.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 lab check (`verify-site.sh` peer row, D-95) ticked, or listed under *Deviations* as "needs PRP 21 / the lab".

## 2. Why

- Without it the two sites cannot see each other: no cross-site Live now, no routing to the other site, no Admin view
  of the peer (*Doc › Web App › Trust between the web apps*, *Routing and status sharing › Peer sharing, every ~15 s*,
  *Peer API (sketch)*). Mutual TLS is the only control between the sites (W-141, P-2.1).
- Unblocks **12** (create, join-links, end over the peer API on top of this transport), **13** (Live now from
  `GetAllAsync`, the site-down banner from `UnavailableSites`), **14** (peer levels in Host on), **15**, **16**,
  **17** (their peer calls and endpoints), **21** (the container's peer listener and `verify-site.sh` peer check).
- Design: *Doc › Architecture › Inside each VM* (SNI pass-through), *DNS (internal, one view per site)*,
  *Firewall rules*, *What the firewalls must not do*, *Establishing server certificates* step 1; *Doc › Web App ›
  Trust between the web apps*, *Routing and status sharing*, *Peer API (sketch)* (call table and `site-status` JSON),
  *Live now*, *When a site is down* (flow 6); canvas `RoomsSiteDown.dc.html`, `AdminSiteDown.dc.html`,
  `AdminSetup.dc.html` (certificate note W-T102). Rules X-1, X-2, P-1.4, P-1.5, P-2, P-3, P-4, P-6, P-7, P-13,
  P-19, P-20.3, P-21, W-17, W-50, W-55, W-58, W-59, W-141.

## 3. Scope

**In scope**
- `Meet.Core.Peers`: `IPeerClient` (09 members), `PeerResult<T>`, `PeerFailure`, `PeerFailureKind`, `PeerFeed`,
  `IPeerStatusCache` + `PeerStatusCache`, `PeerPuller`, `ILiveMeetingsProvider` + `LiveMeetingsProvider`,
  `LiveMeetingsView`.
- `PeerTlsOptions` (`Meet.Core.Options`, POCO only) and its internal `PeerTlsOptionsValidator` (`Meet.Peer`, beside
  `AddMeetPeerClient`: it reads files and loads keys, which Core must not do, C-4).
- `src/Meet.Peer`: `PeerClient`, `PeerCertificateValidator`, `PeerCertificateLoader`, `PeerRoutes`, `PeerHeaders`,
  `PeerErrorCodes`, `SiteStatusDto`, `PersonDto`, `LiveMeetingDto`, `LiveMeetingsDto`, `PeerJsonContext`,
  `PeerServiceCollectionExtensions`.
- `src/Meet.Web`: the peer listener in `KestrelSetup`, `UserListenerOnlyFilter` / `PeerListenerOnlyFilter`,
  `PeerCallerFilter`, `PeerRequestContext`, `PeerProblem`, `StatusEndpoints`, `MeetingsFeedEndpoints`,
  `PeerPullService`; extending `SiteStatusBoard` (08) with peer views.
- Test support: `FakePeerClient`, `PeerPairFixture`.

**Explicitly out of scope** (and the PRP that owns it instead)
- `POST /internal/meetings`, `join-links`, `end` and their client methods; `IMeetingGateway`; W-A30 for
  user-initiated calls — **PRP 12**.
- `owners`, `password`, `participants` — **PRP 15**; `accepting-meetings` — **PRP 16**; `setup`, `audit` — **PRP 17**.
- Live now page, ordering (`LiveNowOrdering`), the site-down banner — **PRP 13**; Admin site cards — **PRP 16**;
  certificate expiry on Setup — **PRP 17**.
- HAProxy SNI pass-through of `webapp-<self>` to `127.0.0.1:5001` and the optional source-IP allow-list (P-1.4) —
  **PRP 20**. Publishing port 5001, mounting the four peer secrets and the CA bundle — **PRP 21**.
- Generating CSRs (`new-csr.sh`) — **PRP 20**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Peer **server** certificates `webapp-x/y.bbb.internal` (serverAuth) and peer **client** certificates (same SAN, clientAuth) from System O's CA (X-2, P-2.2) | security | Tests use `TestCertificateAuthority`; lab check waits |
| Lab CA with its root on lab machines | infra | Same |
| DNS views: `webapp-x` → VM X, `webapp-y` → VM Y at every site | network (lab: infra) | Tests connect to `127.0.0.1` (G7) |
| FW X / FW Y: VM X ↔ VM Y TCP 443 both ways, **no TLS inspection** (P-1.3) | network (lab router: infra) | Lab check waits |
| Internal NTP on both VMs (P-13.2) | network / infra | Tests use `FakeTimeProvider` |
| Certificate renewal procedure (expiry stops the sites seeing each other, W-T102) | security | Restart picks up a renewed file (P Q-16) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Types, owners, seams | `PRPs/ai_docs/contracts.md` §1 X-1, X-2; §3.4; §3.12 (Meet.Peer rows); §3.13 (09 rows); §4.8; §5; §7 (`Meet:PeerTls:*`, peer secrets); §8 (routes, DTOs) |
| Names and paths | `PRPs/ai_docs/peer-and-routing.md` P-1 (P-1.2 names, P-1.4 HAProxy, P-1.5 listener split) |
| Trust | P-2.1 – P-2.7; P Q-2 (decided by X-1), P Q-3, P Q-4, P Q-16 |
| Acting user | P-3.1 – P-3.4; `web-app-spec.md` W-17 |
| Wire | P-4.1 – P-4.8 (JSON, times, ids, errors table, timeouts, retries, request id) |
| Endpoints | P-6 (site-status JSON), P-7 (feed JSON, P-7.1 – P-7.3) |
| Pull and staleness | P-13.1 – P-13.5; P-19 (site-down cases); P-20.3 (W-A30 transitions) |
| Live now product rules | W-50, W-55, W-57, W-58, W-59 |
| Deployment view (superseded parts) | `deployment.md` D-36 and OQ-D1 describe HAProxy termination — **superseded by X-1**; D-95 row "Peer"; D-102 secrets; D-104 trust bundle |
| Design doc | `docs/architecture.html` › Web App › "Trust between the web apps"; "Routing and status sharing" › "Peer sharing, every ~15 s"; "Peer API (sketch)"; "Live now"; "User flows" › "6. When a site is down". Architecture › "Inside each VM"; "Firewall rules"; "What the firewalls must not do"; "Establishing server certificates" |
| Canvas | `design/meet-canvas/RoomsSiteDown.dc.html` (banner W-T33/W-T34 when the peer is stale), `AdminSiteDown.dc.html` ("No status from web app X for 2 minutes. Last seen at 09:14:02."), `AdminSetup.dc.html` (W-T102) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` (§1, §3.4, §3.12, §3.13, §4.8, §7, §8, §9 last row) | Every name here |
| `src/Meet.Web/Hosting/KestrelSetup.cs`, `Program.cs`, `Composition/ServiceRegistration.cs`, `Hosting/ForwardedHeadersSetup.cs` (06) | Where the listener, the middleware and DI go; how 06 configured ports and the fallback authorization policy |
| `src/Meet.Core/Status/SiteStatusBoard.cs`, `LocalSiteMonitor.cs`, `Staleness.cs` (08) | The seam to fill; freshness rule |
| `src/Meet.Core/Options/MeetOptions.cs`, `PeerSiteOptions.cs` (02) | `Peers[n].Id/DisplayName/BaseUrl/ClientCertificateName/BbbHost` |
| `src/Meet.Core/Directory/IDirectoryService.cs` (04) | Acting-user lookup |
| `src/Meet.Core/Persistence/IRoomStore.cs` (03), `src/Meet.Core/Audit/IAuditLog.cs` (03) | Rooms for the feed; W-A30 |
| `tests/Meet.Testing/Certificates/TestCertificateAuthority.cs` (01), `tests/Meet.Testing/Web/MeetWebApplicationFactory.cs` (06) | Certificates and the host the fixture wraps |
| `PRPs/01-testing-strategy.md` | Integration trait, fixture rules |

### Library / API notes (BCL and ASP.NET Core 10.0.x, pinned by `global.json` / `Directory.Packages.props`)
| API | Used for |
| --- | --- |
| `KestrelServerOptions.Listen(IPAddress.Any, port, lo => lo.UseHttps(HttpsConnectionAdapterOptions))` with `ServerCertificate`, `ServerCertificateChain`, `ClientCertificateMode.RequireCertificate`, `ClientCertificateValidation`, `CheckCertificateRevocation = false`, `SslProtocols = Tls12 \| Tls13` | Peer listener (P-2.4) |
| `X509Chain` with `ChainPolicy.TrustMode = X509ChainTrustMode.CustomRootTrust`, `CustomTrustStore`, `ExtraStore`, `RevocationMode = NoCheck`, `DisableCertificateDownloads = true`, `ApplicationPolicy` (EKU OIDs `1.3.6.1.5.5.7.3.2` clientAuth, `1.3.6.1.5.5.7.3.1` serverAuth), `VerificationTime` | `PeerCertificateValidator` |
| `X509SubjectAlternativeNameExtension.EnumerateDnsNames()` (.NET 7+) | SAN DNS name check |
| `X509Certificate2.CreateFromPemFile(certPath, keyPath)`, `X509Certificate2Collection.ImportFromPemFile(path)`, `X509CertificateLoader.LoadPkcs12(byte[], string?)` (.NET 9+; `new X509Certificate2(byte[])` is obsolete SYSLIB0057 → a build error under `-warnaserror`) | `PeerCertificateLoader` |
| `SocketsHttpHandler` with `ConnectTimeout`, `SslOptions = new SslClientAuthenticationOptions { ClientCertificateContext = SslStreamCertificateContext.Create(cert, chain, offline: true), EnabledSslProtocols, CertificateRevocationCheckMode = NoCheck, RemoteCertificateValidationCallback }` | Calling side (P-2.3) |
| `IHttpClientFactory` named clients, `ConfigurePrimaryHttpMessageHandler`, `RemoveAllLoggers()` | One named client per peer (G8) |
| `System.Text.Json` source generation: `[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]`, `[JsonSerializable(typeof(...))]`, `Results.Json(value, PeerJsonContext.Default.X)` | `PeerJsonContext` (P-4.1) |
| `IEndpointFilter`, `RouteGroupBuilder.AddEndpointFilter<T>()`, `.AllowAnonymous()`, `Results.Problem(...)` with `extensions` | Peer endpoints |
| `ITlsConnectionFeature` (`Microsoft.AspNetCore.Http.Features`) — set only on connections Kestrel's HTTPS middleware accepted; `HttpContext.Connection.ClientCertificate` reads it | Listener identity (G6) |
| `WebApplicationFactory<TEntryPoint>.UseKestrel(...)` + `StartServer()` (new in ASP.NET Core 10) | `PeerPairFixture` real sockets |

### Known gotchas
```
# CRITICAL G1 — never trust the container's system store for peers (P-2.3, P-2.4, CLAUDE.md).
#   Kestrel and SslStream pre-validate against the OS store and pass SslPolicyErrors; IGNORE that value and build
#   your own X509Chain with CustomRootTrust over the trust anchors. Split the PEM bundle: self-signed certificates
#   (Subject == Issuer and the signature verifies) go to CustomTrustStore, the rest to ExtraStore. Putting an
#   intermediate in CustomTrustStore makes it an anchor, which widens trust.

# CRITICAL G2 — air gap: chain building may try to download intermediates (AIA) and CRLs and hang for seconds.
#   DisableCertificateDownloads = true and RevocationMode = NoCheck in the chain policy (P Q-3), and
#   CheckCertificateRevocation = false on Kestrel's HTTPS options (its default is TRUE for client certificates),
#   CertificateRevocationCheckMode = NoCheck on the client, SslStreamCertificateContext.Create(..., offline: true).

# CRITICAL G3 — PEM keys and SslStream. A certificate made with CreateFromPemFile holds an EPHEMERAL key; on Windows
#   (the workstation, where PeerPairFixture runs) SslStream then fails with "No credentials are available in the
#   security package". Re-export to PKCS#12 and reload with X509CertificateLoader.LoadPkcs12 (G3 also applies on the
#   client side). It is harmless on Linux. Contracts §3.12 says "Linux SslStream needs it" — see Contract gaps 4.

# CRITICAL G4 — TLS 1.3 reports a refused CLIENT certificate late. The server sends its alert after the client has
#   finished its side, so HttpClient's ConnectAsync succeeds and the failure surfaces on the first read as an
#   HttpRequestException (inner IOException / AuthenticationException). Tests assert "no HTTP response and an
#   HttpRequestException", never a specific inner type. PeerClient maps: AuthenticationException anywhere in the
#   chain, or HttpRequestError.SecureConnectionError → TlsRefused; ConnectionError/NameResolutionError →
#   Unreachable; everything else without a response → Unreachable.

# CRITICAL G5 — the client must send its certificate even when the server's "acceptable CAs" list does not name its
#   issuer (on Linux Kestrel sends the system store's CA names). Use SslClientAuthenticationOptions
#   .ClientCertificateContext (bypasses issuer matching), not ClientCertificates + automatic selection.

# CRITICAL G6 — telling the two listeners apart. The user listener is plain HTTP (HAProxy terminates meet.bbb.internal)
#   and ForwardedHeaders (X-17) rewrites Request.Scheme to https there, so Request.IsHttps proves nothing. The
#   connection feature ITlsConnectionFeature exists ONLY on the TLS peer listener. Use
#   `context.Features.Get<ITlsConnectionFeature>() is not null` (Kestrel exposes connection features through
#   HttpContext.Features — the same lookup HttpContext.Connection.ClientCertificate uses). PRP 06 already defines
#   KestrelSetup.IsPeerRequest this way (06 G6a), not by port, so it holds in PeerPairFixture's dynamic ports.
#   Both listener filters call it; do not add a second check.

# G7 — expected server name. Connect to BaseUrl (in tests https://127.0.0.1:<port>) but check the server certificate's
#   SAN against the peer's configured ClientCertificateName: System O issues the peer server and client certificates
#   with the same DNS name webapp-<site>.bbb.internal (X-2, P-2.2), and in production BaseUrl's host is that name too.
#   This makes the name check independent of how the tests reach the host. Ignore SslPolicyErrors.RemoteCertificateNameMismatch
#   (it compares with the URL host) — your own SAN check replaces it, never removes it.

# G8 — one named HttpClient per peer ("peer:<siteId>"): each handler carries the validation callback for exactly one
#   expected name, so no callback has to guess which peer it is talking to (SocketsHttpHandler's callback has no
#   request). Contracts §3.12 says one client "peer" — see Contract gaps 3. Remove the factory's default loggers (URLs).

# G9 — /internal/* must opt out of the app's cookie authentication. If PRP 06/07 set a fallback authorization policy,
#   peer requests (no cookie) would get 401/302. Put .AllowAnonymous() on the /internal group; the certificate
#   (handshake) and PeerCallerFilter are the authorisation. Minimal-API JSON endpoints need no anti-forgery.

# G10 — DateTime on the wire. System.Text.Json writes "…Z" only for DateTimeKind.Utc; a Kind.Unspecified value is
#   written without Z and read back as Unspecified. Every DTO time is created from a Utc DateTime (C-6) and every
#   read value is checked: Kind != Utc → InvalidResponse.

# G11 — the "just started" gap. A room created by PRP 10 is marked started after BBB create SUCCESS but appears in
#   RunningMeetings only at the next successful getMeetings (≤ 10 s). W-T73 promises it is "now in Live now".
#   GetLocalAsync lists a started room when its id is in RunningMeetings OR (the monitor is healthy and
#   room.StartedUtc > monitor.Current.CheckedAtUtc): the create SUCCESS is newer evidence than the last reply.

# G12 — logging failing pulls. CLAUDE.md (highest authority): "log a failing check once per state change, not every
#   cycle". P-13.4 says "a failed pull is logged". Resolution: PeerClient logs every failure at Debug with the
#   request id (traceable on demand); PeerPuller logs Warning once per availability transition and when the failure
#   kind changes while unavailable, Information on recovery. Audit W-A30 only on transitions (P-13.4, P-20.3).

# G13 — never call the peer from a page request. GetAllAsync reads the cache only (P-7.3, P-13.5). The Admin
#   "fetch fresh when the page opens" (W-116, W-T94) is PRP 16's decision and goes through the same client.

# NOT problems — do not defend against them:
#   - HTTP/2 vs HTTP/1.1 on the peer listener: both work; leave Kestrel's default Http1AndHttp2.
#   - A peer's checkedAtUtc slightly in the future (clock skew): Staleness only bounds received − checkedAt from above.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ===== CREATED: src/Meet.Core/Peers/ (namespace Meet.Core.Peers) — contracts §3.4, §4.8 =====
public interface IPeerClient                                    // 09 members ONLY; 12, 15, 16, 17 add theirs (C-1)
{
    Task<PeerResult<SiteStatusSnapshot>> GetSiteStatusAsync(SiteId peer, CancellationToken cancellationToken);      // P-6
    Task<PeerResult<IReadOnlyList<LiveMeeting>>> GetLiveMeetingsAsync(SiteId peer, CancellationToken cancellationToken); // P-7
}
public abstract record PeerResult<T>
{
    private PeerResult() { }
    public sealed record Success(T Value) : PeerResult<T>;
    public sealed record Failure(PeerFailure Error) : PeerResult<T>;
    public bool IsSuccess => this is Success;
}
public enum PeerFailureKind { Timeout, Unreachable, TlsRefused, Problem, InvalidResponse }
public sealed record PeerFailure(PeerFailureKind Kind, int? Status, string? Code, TimeSpan? RetryAfter)
{
    public string AuditText => Kind switch                       // W-A30: "timed out" | "refused" | "error"
    { PeerFailureKind.Timeout => "timed out", PeerFailureKind.TlsRefused or PeerFailureKind.Unreachable => "refused", _ => "error" };
}
public sealed record PeerFeed(SiteStatusSnapshot? Status, IReadOnlyList<LiveMeeting> Meetings,
    DateTime? StatusReceivedUtc, DateTime? FeedReceivedUtc, DateTime? LastSeenUtc, bool Fresh);
public interface IPeerStatusCache { PeerFeed Get(SiteId peer); }
public sealed class PeerStatusCache : IPeerStatusCache         // ADDED (Contract gaps 1): the writable implementation
{
    public PeerStatusCache(ISiteDirectory sites, TimeProvider time, IOptions<StatusOptions> status);
    public PeerFeed Get(SiteId peer);                            // Fresh computed at call time (Staleness.IsFresh)
    internal void SetStatus(SiteId peer, SiteStatusSnapshot status, DateTime receivedUtc);
    internal void SetFeed(SiteId peer, IReadOnlyList<LiveMeeting> meetings, DateTime receivedUtc);
}
public sealed class PeerPuller                                  // one cycle, every peer (P-13.1, P-13.4, P-20.3)
{
    public PeerPuller(ISiteDirectory sites, IPeerClient client, PeerStatusCache cache, IAuditLog audit,
        TimeProvider time, IOptions<StatusOptions> status, ILogger<PeerPuller> logger);
    public Task PullAsync(CancellationToken cancellationToken);
}
public interface ILiveMeetingsProvider
{
    Task<IReadOnlyList<LiveMeeting>> GetLocalAsync(CancellationToken cancellationToken);   // P-7.1, G11
    Task<LiveMeetingsView> GetAllAsync(CancellationToken cancellationToken);               // local + fresh peers
}
public sealed record LiveMeetingsView(IReadOnlyList<LiveMeeting> Meetings, IReadOnlyList<SiteInfo> UnavailableSites);
public sealed class LiveMeetingsProvider : ILiveMeetingsProvider { }   // ADDED (Contract gaps 1)

// ===== CREATED: src/Meet.Core/Options/PeerTlsOptions.cs — contracts §7 =====
public sealed class PeerTlsOptions                               // "Meet:PeerTls"; POCO only (C-4)
{
    public string TrustAnchorFile { get; set; } = "/run/config/ca-bundle.pem";
    public string ServerCertificateFile { get; set; } = "/run/secrets/peer_server_cert";
    public string ServerKeyFile { get; set; } = "/run/secrets/peer_server_key";
    public string ClientCertificateFile { get; set; } = "/run/secrets/peer_client_cert";
    public string ClientKeyFile { get; set; } = "/run/secrets/peer_client_key";
    public int ListenPort { get; set; } = 8443;                  // ADDED (Contract gaps 2); 0 in PeerPairFixture
    public int ConnectTimeoutSeconds { get; set; } = 3;
    public int ReadTimeoutSeconds { get; set; } = 5;             // status and feed (P-4.5)
    public int CreateTimeoutSeconds { get; set; } = 45;          // used by 12
    public int OtherTimeoutSeconds { get; set; } = 10;           // used by 12, 15–17
}

// ===== CREATED: src/Meet.Peer/ (namespace Meet.Peer, .Contracts, .Security) — contracts §3.12, §8 =====
namespace Meet.Peer.Contracts;
public static class PeerRoutes   { public const string SiteStatus = "/internal/site-status"; public const string LiveMeetings = "/internal/meetings"; public const string Prefix = "/internal"; }
public static class PeerHeaders  { public const string ActingUser = "Meet-Acting-User"; public const string RequestId = "Meet-Request-Id"; }
public static class PeerErrorCodes                               // P-4.4, all of them now (12–17 use them)
{
    public const string InvalidRequest = "invalid-request", UserNotAllowed = "user-not-allowed", NotOwner = "not-owner",
        NotAdmin = "not-admin", NotOrganiser = "not-organiser", PasswordRequired = "password-required",
        WrongPassword = "wrong-password", MeetingNotFound = "meeting-not-found", NotAccepting = "not-accepting",
        SiteFull = "site-full", LastOwner = "last-owner", MeetingExists = "meeting-exists", TooLarge = "too-large",
        TooManyAttempts = "too-many-attempts", BbbFailed = "bbb-failed", BbbUnavailable = "bbb-unavailable",
        DirectoryUnavailable = "directory-unavailable",
        PeerNotAllowed = "peer-not-allowed";                     // ADDED (Contract gaps 5): defence-in-depth 403
}
public sealed record SiteStatusDto(string Site, bool BbbHealthy, bool AcceptingMeetings, int Meetings, int Participants,
    int VideoStreams, int CpuPercent, int MemoryPercent, DateTime CheckedAtUtc);                       // P-6
public sealed record PersonDto(Guid Id, string DisplayName, string? Username);                         // + username (additive, W-53)
public sealed record LiveMeetingDto(Guid MeetingId, string Name, string HostSite, PersonDto Creator,
    IReadOnlyList<PersonDto> Owners, DateTime StartedAtUtc, int Participants, string? PlacementReason);
public sealed record LiveMeetingsDto(string Site, IReadOnlyList<LiveMeetingDto> Meetings);
[JsonSourceGenerationOptions(PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase)]
[JsonSerializable(typeof(SiteStatusDto))] [JsonSerializable(typeof(LiveMeetingsDto))]
public sealed partial class PeerJsonContext : JsonSerializerContext { }   // 12, 15–17 add [JsonSerializable] lines

namespace Meet.Peer.Security;
public sealed class PeerCertificateValidator                     // BOTH directions (P-2.3, P-2.4)
{
    public PeerCertificateValidator(PeerTrust trust, ISiteDirectory sites, IReadOnlyCollection<string> ownNames,
        TimeProvider time, ILogger<PeerCertificateValidator> logger);   // ownNames = DNS SANs of this site's own peer certs
    public SiteId? IdentifyPeer(X509Certificate2 clientCertificate, X509Chain? presentedChain = null);  // null = refuse; logs the reason
    public bool ValidateServer(X509Certificate2 serverCertificate, X509Chain? presentedChain, string expectedDnsName);
}
public static class PeerCertificateLoader
{
    public static X509Certificate2 LoadWithKey(string certificateFile, string keyFile);      // G3: PKCS#12 re-export
    public static X509Certificate2Collection LoadChain(string certificateFile);               // certs after the leaf
    public static PeerTrust LoadTrust(string trustAnchorFile);                                // G1 split
}
public sealed record PeerTrust(X509Certificate2Collection Anchors, X509Certificate2Collection Intermediates);  // helper record (C-3)

namespace Meet.Peer;
public sealed class PeerClient : IPeerClient                     // DTO → Core at the edge (C-5)
{
    public PeerClient(IHttpClientFactory factory, ISiteDirectory sites, IOptions<PeerTlsOptions> options,
        TimeProvider time, ILogger<PeerClient> logger);
    public static string ClientName(SiteId peer) => "peer:" + peer.Value;   // G8
}
public static class PeerServiceCollectionExtensions
{
    public static IServiceCollection AddMeetPeerClient(this IServiceCollection services, IConfiguration configuration);
}
// src/Meet.Peer/PeerTlsOptionsValidator.cs — internal sealed class : IValidateOptions<PeerTlsOptions>
//   (ctor: IOptions<MeetOptions>); registered by AddMeetPeerClient with ValidateOnStart (PRP 02's validator rule)

// ===== CREATED / EXTENDED: src/Meet.Web — contracts §3.13 =====
// Hosting/KestrelSetup.cs (06)            EXTEND: peer listener on PeerTlsOptions.ListenPort
// Security/UserListenerOnlyFilter.cs     middleware: on the PEER listener, any path outside /internal → 404
// Security/PeerListenerOnlyFilter.cs     middleware: on the USER listener, /internal and /internal/* → 404
// PeerApi/PeerCallerFilter.cs            IEndpointFilter: certificate → SiteId, request id, optional acting user
// PeerApi/PeerRequestContext.cs          sealed record (SiteId CallingSite, DirectoryUser? ActingUser, Guid RequestId)
//                                        + static PeerRequestContext Get(HttpContext)
// PeerApi/PeerProblem.cs                 static: IResult For(int status, string code, string? detail = null, TimeSpan? retryAfter = null)
// PeerApi/StatusEndpoints.cs             static Map(RouteGroupBuilder)
// PeerApi/MeetingsFeedEndpoints.cs       static Map(RouteGroupBuilder)
// Background/PeerPullService.cs          BackgroundService over PeerPuller
// ===== EXTENDED: src/Meet.Core/Status/SiteStatusBoard.cs (08): ctor + IPeerStatusCache; PeerView body =====
```

### Task list — in order
1. **CREATE** `src/Meet.Core/Options/PeerTlsOptions.cs` (POCO only; Core is I/O-free, C-4) and **CREATE**
   `src/Meet.Peer/PeerTlsOptionsValidator.cs` (`internal sealed`, beside `AddMeetPeerClient`, PRP 02's rule that
   I/O validators stay beside their `AddMeet…` extension). Always: timeouts ≥ 1; `ListenPort` 0–65535. **When
   `Meet:Peers` is empty, stop there** — no file checks (06's `appsettings.Development.json` has no peers, § 8 Q-5 of
   06). Otherwise: every file exists and is readable; the server certificate and key load together and the
   certificate has a DNS SAN; the same for the client pair; the trust file holds ≥ 1 self-signed certificate; every
   `Meet:Peers[n].ClientCertificateName` is non-empty (02 may already). Messages name the **path**, never contents.
2. **CREATE** `src/Meet.Core/Peers/` files: `IPeerClient`, `PeerResult`, `PeerFailureKind`, `PeerFailure`,
   `PeerFeed`, `IPeerStatusCache`, `PeerStatusCache`, `ILiveMeetingsProvider`, `LiveMeetingsView`,
   `LiveMeetingsProvider`, `PeerPuller` (+ internal `PeerLog`, event ids 9000–9099). `src/Meet.Core` needs
   `InternalsVisibleTo` for `Meet.Core.Tests` (PRP 00 may have set it).
3. **EXTEND** `src/Meet.Core/Status/SiteStatusBoard.cs` (08): add `IPeerStatusCache` to the constructor; `PeerView(site)`
   → `ViewOf(site, feed.Status, feed.StatusReceivedUtc, feed.LastSeenUtc, feed.Status is null ? null : new
   AcceptingMeetingsSetting(feed.Status.AcceptingMeetings, null, null), now, …)`. Update 08's board tests that
   constructed it (pass an empty `PeerStatusCache`).
4. **USE** PRP 02's `UiText.AuditPeerCallFailed(string call, SiteId peer, string outcome)` (W-A30) for both
   transitions: outcome = `PeerFailure.AuditText` when the peer becomes unavailable, `answered again` when it
   recovers (§8 Q5). No new text.
5. **CREATE** `src/Meet.Peer/Contracts/` (routes, headers, codes, the four DTOs, `PeerJsonContext`).
6. **CREATE** `src/Meet.Peer/Security/PeerTrust.cs`, `PeerCertificateLoader.cs`, `PeerCertificateValidator.cs`
   (pseudocode below).
7. **CREATE** `src/Meet.Peer/PeerClient.cs` and `PeerServiceCollectionExtensions.cs` (pseudocode below).
8. **CREATE** `src/Meet.Web/Security/UserListenerOnlyFilter.cs`, `PeerListenerOnlyFilter.cs` (G6) and **MODIFY**
   `Program.cs` (06): both run first in the pipeline, before static files, routing and authentication.
9. **EXTEND** `src/Meet.Web/Hosting/KestrelSetup.cs` (06): add the peer listener (pseudocode below) on
   `PeerTlsOptions.ListenPort` (default `KestrelSetup.PeerPort`). Add it only when `Meet:Peers` is non-empty.
   `IsPeerRequest` and `WebOptions.UserPort` already come from 06 (G6).
10. **CREATE** `src/Meet.Web/PeerApi/PeerProblem.cs`, `PeerRequestContext.cs`, `PeerCallerFilter.cs`,
    `StatusEndpoints.cs`, `MeetingsFeedEndpoints.cs`; **MODIFY** `Program.cs`: `var peer = app.MapGroup(PeerRoutes.Prefix)
    .AllowAnonymous().AddEndpointFilter<PeerCallerFilter>(); StatusEndpoints.Map(peer); MeetingsFeedEndpoints.Map(peer);`
    (G9). PRPs 12, 15–17 map their endpoints on the same group.
11. **CREATE** `src/Meet.Web/Background/PeerPullService.cs` (first pull at start, then every `PeerPullSeconds`;
    `PeriodicTimer` over `TimeProvider`; catch and log per cycle, contracts §5).
12. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` (Integration points). **MODIFY**
    `tests/Meet.Testing/Web/MeetWebApplicationFactory.cs` (06): its config has one peer `x`, so it must pass the
    peer file checks — write `TestCertificateAuthority` PEMs (trust bundle, server and client pairs for `webapp-y`)
    into the `TempDatabase` folder and set the `Meet:PeerTls:*File` keys to them. TestServer never runs Kestrel's
    callbacks, so no peer listener starts in factory tests.
13. **CREATE** `tests/Meet.Testing/Fakes/FakePeerClient.cs` and `tests/Meet.Testing/Web/PeerPairFixture.cs`
    (pseudocode below).
14. **CREATE** tests (§6) in `Meet.Core.Tests/Peers`, `Meet.Peer.Tests`, `Meet.Web.Tests/PeerApi`.
15. **UPDATE** `docs/test-plan.md` — lab cases `TP-PEER-01` (VM Y → `webapp-x` site-status with and without the
    client certificate), `TP-PEER-02` (block VM X ↔ VM Y 443 at the lab router: within 45 s Live now at Y shows the
    W-T33 banner and Admin shows W-T95; unblock: recovers within one pull; exactly two W-A30 rows).
16. **RUN** §6; tick §1; set `status: done`.

### Pseudocode for the non-obvious parts
```csharp
// PeerCertificateValidator.IdentifyPeer — P-2.4
public SiteId? IdentifyPeer(X509Certificate2 cert, X509Chain? presented = null)
{
    if (!HasEku(cert, ClientAuthOid)) return Refuse("client", cert, "no clientAuth EKU");
    if (!BuildChain(cert, presented, ClientAuthOid)) return Refuse("client", cert, _lastChainStatus);   // G1, G2
    var names = SanDnsNames(cert);                                            // EnumerateDnsNames(), lower-cased
    if (names.Count == 0) return Refuse("client", cert, "no DNS SAN");
    if (names.Overlaps(_ownNames)) return Refuse("client", cert, "names this site");                    // P-2.4 own site
    var matches = _sites.Peers.Where(p => names.Contains(p.ClientCertificateName.ToLowerInvariant())).ToList();
    return matches.Count == 1 ? matches[0].Id : Refuse("client", cert, matches.Count == 0 ? "unknown peer name" : "ambiguous");
}
private bool BuildChain(X509Certificate2 cert, X509Chain? presented, string ekuOid)
{
    using var chain = new X509Chain();
    var p = chain.ChainPolicy;
    p.TrustMode = X509ChainTrustMode.CustomRootTrust;
    p.CustomTrustStore.AddRange(_trust.Anchors);
    p.ExtraStore.AddRange(_trust.Intermediates);
    if (presented is not null) foreach (var e in presented.ChainElements.Skip(1)) p.ExtraStore.Add(e.Certificate);
    p.RevocationMode = X509RevocationMode.NoCheck;                           // P Q-3
    p.DisableCertificateDownloads = true;                                    // G2
    p.ApplicationPolicy.Add(new Oid(ekuOid));
    p.VerificationTime = _time.GetUtcNow().LocalDateTime;                    // expired → NotTimeValid
    var ok = chain.Build(cert);
    _lastChainStatus = string.Join(",", chain.ChainStatus.Select(s => s.Status));
    return ok;
}
// ValidateServer(cert, presented, expectedDnsName): HasEku(serverAuth) && BuildChain(..., ServerAuthOid)
//   && SanDnsNames(cert).Contains(expectedDnsName.ToLowerInvariant())  (G7); refusals logged with direction "server".
// Refuse(...) logs [LoggerMessage] PeerCertificateRefused(direction, subject, thumbprint, reason) — public data only.
```

```csharp
// KestrelSetup — peer listener (X-1, P-2.4). Certificates load once at start (P-2.6, P Q-16).
var tls = options.ApplicationServices.GetRequiredService<IOptions<PeerTlsOptions>>().Value;
var validator = options.ApplicationServices.GetRequiredService<PeerCertificateValidator>();
var serverCert = PeerCertificateLoader.LoadWithKey(tls.ServerCertificateFile, tls.ServerKeyFile);
var serverChain = PeerCertificateLoader.LoadChain(tls.ServerCertificateFile);
options.Listen(IPAddress.Any, tls.ListenPort, listen => listen.UseHttps(new HttpsConnectionAdapterOptions
{
    ServerCertificate = serverCert,
    ServerCertificateChain = serverChain,                                   // send the intermediates
    ClientCertificateMode = ClientCertificateMode.RequireCertificate,       // no cert → handshake fails (P-2.1)
    CheckCertificateRevocation = false,                                     // G2
    SslProtocols = SslProtocols.Tls12 | SslProtocols.Tls13,
    ClientCertificateValidation = (cert, chain, _) => validator.IdentifyPeer(cert, chain) is not null,   // G1
}));
// false → Kestrel aborts the handshake: no HTTP response (P-2.1). Never AllowAnyClientCertificate().
```

```csharp
// AddMeetPeerClient — one named client per configured peer (G8)
foreach (var peer in meetOptions.Peers)
{
    services.AddHttpClient(PeerClient.ClientName(SiteId.Parse(peer.Id)))
        .ConfigurePrimaryHttpMessageHandler(sp =>
        {
            var tls = sp.GetRequiredService<IOptions<PeerTlsOptions>>().Value;
            var validator = sp.GetRequiredService<PeerCertificateValidator>();
            var cert = PeerCertificateLoader.LoadWithKey(tls.ClientCertificateFile, tls.ClientKeyFile);
            var chain = PeerCertificateLoader.LoadChain(tls.ClientCertificateFile);
            return new SocketsHttpHandler
            {
                ConnectTimeout = TimeSpan.FromSeconds(tls.ConnectTimeoutSeconds),
                PooledConnectionLifetime = TimeSpan.FromMinutes(5),
                SslOptions = new SslClientAuthenticationOptions
                {
                    ClientCertificateContext = SslStreamCertificateContext.Create(cert, chain, offline: true),  // G5
                    EnabledSslProtocols = SslProtocols.Tls12 | SslProtocols.Tls13,
                    CertificateRevocationCheckMode = X509RevocationMode.NoCheck,
                    RemoteCertificateValidationCallback = (_, c, presented, _) =>
                        c is X509Certificate2 server && validator.ValidateServer(server, presented, peer.ClientCertificateName), // G1, G7
                },
            };
        })
        .ConfigureHttpClient(c => c.Timeout = Timeout.InfiniteTimeSpan)      // per-call CTS instead (P-4.5)
        .RemoveAllLoggers();
}
services.AddSingleton<IPeerClient, PeerClient>();
```

```csharp
// PeerClient.GetSiteStatusAsync — P-6 caller side
using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(_tls.ReadTimeoutSeconds), _time);
using var linked = CancellationTokenSource.CreateLinkedTokenSource(ct, timeout.Token);
var requestId = Guid.NewGuid();
using var request = new HttpRequestMessage(HttpMethod.Get, new Uri(peer.BaseUrl, PeerRoutes.SiteStatus));
request.Headers.Add(PeerHeaders.RequestId, requestId.ToString("D"));      // no acting user on P-6/P-7 (P-3.1)
try
{
    using var response = await _factory.CreateClient(PeerClient.ClientName(peerId)).SendAsync(request, linked.Token);
    if (!response.IsSuccessStatusCode) return Fail(await ReadProblemAsync(response, linked.Token)); // Kind Problem, Status, Code, RetryAfter
    var dto = await response.Content.ReadFromJsonAsync(PeerJsonContext.Default.SiteStatusDto, linked.Token);
    return dto is null || !TryMap(dto, out var snapshot) ? Fail(InvalidResponse) : new Success(snapshot);  // G10, SiteId.Parse
}
catch (OperationCanceledException) when (!ct.IsCancellationRequested) { return Fail(Timeout); }
catch (HttpRequestException ex) { return Fail(Classify(ex)); }                // G4
catch (JsonException) { return Fail(InvalidResponse); }
// every Fail(...) → PeerLog.CallFailed at Debug: call, peer, kind, status, code, requestId (G12). Never the body.
// The site-id check (dto.site == peer) is done by PeerPuller, which knows which peer it asked (P-6 "The caller MUST check").
```

```csharp
// PeerPuller.PullAsync — P-13.1, P-13.4, P-20.3; peers in parallel
await Task.WhenAll(_sites.Peers.Select(p => PullOneAsync(p, ct)));
async Task PullOneAsync(SiteInfo peer, CancellationToken ct)
{
    var status = await _client.GetSiteStatusAsync(peer.Id, ct);
    PeerFailure? failure = null;
    if (status is PeerResult<SiteStatusSnapshot>.Success s && s.Value.Site == peer.Id)
    {
        _cache.SetStatus(peer.Id, s.Value, Now);
        var feed = await _client.GetLiveMeetingsAsync(peer.Id, ct);
        if (feed is PeerResult<IReadOnlyList<LiveMeeting>>.Success f && f.Value.All(m => m.HostSite == peer.Id))
            _cache.SetFeed(peer.Id, f.Value, Now);
        else failure = FailureOf(feed) ?? new PeerFailure(PeerFailureKind.InvalidResponse, null, "wrong-site", null);
    }
    else failure = FailureOf(status) ?? new PeerFailure(PeerFailureKind.InvalidResponse, null, "wrong-site", null);
    var available = _cache.Get(peer.Id).Fresh;        // P-13.2 only; bbbHealthy is not a call failure (see below)
    UpdateAvailability(peer, available, failure);      // transitions only; first state after start not audited
}
// UpdateAvailability: state Unknown → Available (fresh) without audit; Unknown → Unavailable only once
//   now − serviceStart > StaleAfter (no data yet), audited. Available ↔ Unavailable: one W-A30 row each way:
//   new AuditEntry(now, home, new ActorRef(null, null) /* System */, AuditEventType.PeerCallFailed, null, null,
//     UiText.AuditPeerCallFailed("site-status", peer.Id, down ? lastFailure.AuditText : "answered again"))
//   + PeerLog transition line (Warning down / Information up). "Available" here = status fresh (P-13.2);
//   bbbHealthy=false is NOT a peer-call failure (the call worked) — it shows as Unavailable through LoadLevels only.
// A failed pull never clears the cache (P-13.4); IPeerStatusCache.Get computes Fresh with the current time.
```

```csharp
// LiveMeetingsProvider — P-7.1, P-7.3, G11, W-58, P Q-6
public async Task<IReadOnlyList<LiveMeeting>> GetLocalAsync(CancellationToken ct)
{
    var running = _monitor.RunningMeetings; var current = _monitor.Current;
    var rooms = await _rooms.ListAsync(ct);
    return rooms.Where(r => r.StartedUtc is not null
                         && (running.ContainsKey(r.Id) || (current.BbbHealthy && r.StartedUtc > current.CheckedAtUtc)))
        .Select(r => new LiveMeeting(r.Id, r.Name, r.HostSite, r.Creator, r.Owners, r.StartedUtc!.Value,
                     running.TryGetValue(r.Id, out var m) ? m.ParticipantCount : 0, r.PlacementReason))
        .ToList();                                                     // never hashes, settings, files or links
}
public async Task<LiveMeetingsView> GetAllAsync(CancellationToken ct)
{
    var all = new List<LiveMeeting>(); var unavailable = new List<SiteInfo>();
    foreach (var view in _board.All)                                    // home first (08)
    {
        if (view.State == SiteState.Unavailable) { unavailable.Add(view.Site); continue; }   // W-58, P Q-6
        all.AddRange(view.Site.IsHome ? await GetLocalAsync(ct) : _cache.Get(view.Site.Id).Meetings);
    }
    return new LiveMeetingsView(all, unavailable);                     // ordering is PRP 13's (LiveNowOrdering)
}
// Peer meetings are listed only while the peer's feed was received within StaleAfter as well (Q4); otherwise the
// peer counts as unavailable for Live now even if its status is fresh.
```

```csharp
// PeerCallerFilter — P-3, P-4.7 (endpoint filter on the /internal group)
var http = context.HttpContext;
var cert = http.Connection.ClientCertificate;                          // set by the handshake (G6)
var site = cert is null ? null : _validator.IdentifyPeer(cert);       // defence in depth; handshake already checked
if (site is null) return PeerProblem.For(403, PeerErrorCodes.PeerNotAllowed);
var requestId = Guid.TryParse(http.Request.Headers[PeerHeaders.RequestId], out var g) ? g : Guid.NewGuid();
DirectoryUser? actor = null;
if (http.Request.Headers.TryGetValue(PeerHeaders.ActingUser, out var raw))
{
    if (!Guid.TryParseExact(raw, "D", out var guid)) return PeerProblem.For(400, PeerErrorCodes.InvalidRequest);
    try { actor = await _directory.GetUserAsync(guid, http.RequestAborted); }
    catch (DirectoryUnavailableException) { return PeerProblem.For(503, PeerErrorCodes.DirectoryUnavailable); }
    if (actor is null || !actor.Enabled) return PeerProblem.For(403, PeerErrorCodes.UserNotAllowed);   // P-3.2
}
http.Items[typeof(PeerRequestContext)] = new PeerRequestContext(site.Value, actor, requestId);
using (_logger.BeginScope(new Dictionary<string, object> { ["PeerSite"] = site.Value.Value, ["RequestId"] = requestId }))
    return await next(context);
// P-6/P-7 ignore ActingUser. PRPs 12–17's endpoints that need one return 400 invalid-request when it is null
// (P-3.1). The filter never reads a role claim from the caller (W-17).
```

```csharp
// StatusEndpoints — P-6: from memory, never BBB
peer.MapGet("/site-status", (ILocalSiteMonitor monitor, IAcceptingMeetingsState accepting) =>
{
    var s = monitor.Current;
    return Results.Json(new SiteStatusDto(s.Site.Value, s.BbbHealthy, accepting.Current.Accepting,   // P-11.1 at once
        s.Meetings, s.Participants, s.VideoStreams, s.CpuPercent, s.MemoryPercent, s.CheckedAtUtc),
        PeerJsonContext.Default.SiteStatusDto);
});
// MeetingsFeedEndpoints — P-7: GET /internal/meetings?live=true; live missing or not "true" → 400 invalid-request.
//   Body LiveMeetingsDto(home id, GetLocalAsync() mapped: PersonDto(ObjectGuid, DisplayName, Username)).
```

```csharp
// FakePeerClient (tests/Meet.Testing/Fakes) — contracts §3.14
public sealed class FakePeerClient : IPeerClient
{
    public void SetStatus(SiteId peer, PeerResult<SiteStatusSnapshot> result);
    public void SetLiveMeetings(SiteId peer, PeerResult<IReadOnlyList<LiveMeeting>> result);
    public IReadOnlyList<(string Call, SiteId Peer)> Calls { get; }
    // default for an unscripted call: Failure(Unreachable). PRPs 12, 15–17 add a Set…/member per IPeerClient method they add.
}
// PeerPairFixture (tests/Meet.Testing/Web) — two hosts X and Y on real Kestrel
//  - TestCertificateAuthority: root + issuing CA; server+client certs webapp-x / webapp-y (same SAN per site), PEM into a TempFolder
//  - free TCP ports reserved up-front (bind 127.0.0.1:0, read, release) so each host's config can name the other's port
//  - each host = MeetWebApplicationFactory with UseKestrel(); config Meet:Site, Meet:Peers[0] (BaseUrl https://127.0.0.1:<port>,
//    ClientCertificateName webapp-<peer>.bbb.internal), Meet:PeerTls:* file paths and ListenPort, a FakeTimeProvider only where a
//    test needs it (real sockets + FakeTimeProvider: advance time only between calls)
//  - helpers: HttpClient CreateRawClient(X509Certificate2? clientCert, …) for the refusal cases; Uri UserBase(site), PeerBase(site)
//  - [Trait("Category","Integration")] on every test that uses it; IAsyncLifetime starts and disposes both hosts
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `AddMeetPeerClient` binds `AddOptions<PeerTlsOptions>().Bind("Meet:PeerTls").ValidateOnStart()` and registers the internal `PeerTlsOptionsValidator` (file checks skipped with no peers); `AddSingleton(sp => PeerCertificateLoader.LoadTrust(...))` → `PeerTrust`; `AddSingleton<PeerCertificateValidator>()` (own names from the two own certificates' SANs); `AddMeetPeerClient(configuration)`; `AddSingleton<PeerStatusCache>()` + `AddSingleton<IPeerStatusCache>(sp => sp.GetRequiredService<PeerStatusCache>())`; `AddSingleton<PeerPuller>()`; `AddSingleton<ILiveMeetingsProvider, LiveMeetingsProvider>()`; `AddHostedService<PeerPullService>()`; `PeerCallerFilter` transient |
| Kestrel (06's `KestrelSetup`) | Peer listener as above, only when `Meet:Peers` is non-empty; user listener unchanged |
| Pipeline (06's `Program.cs`) | `UserListenerOnlyFilter` and `PeerListenerOnlyFilter` first; `/internal` group with `.AllowAnonymous()` and `PeerCallerFilter` |
| Board (08) | `SiteStatusBoard` takes `IPeerStatusCache` |
| Peer API owners | 12, 15, 16, 17 map on the same group, add DTOs to `PeerJsonContext`, add `IPeerClient` members, extend `FakePeerClient` |
| Deploy (21) | `compose.yml` publishes `127.0.0.1:5001:8443`; secrets `peer_server_cert/key`, `peer_client_cert/key`; `/run/config/ca-bundle.pem` |
| HAProxy (20) | SNI `webapp-<self>.bbb.internal` → TCP pass-through to `127.0.0.1:5001`; optional source allow-list (P-1.4) |

## 6. Validation loop

Conforms to PRP 01: integration tests carry `[Trait("Category","Integration")]`; certificates only from
`TestCertificateAuthority`; no real CA, no real host names on the network.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `Handshake_NoClientCertificate_NoHttpResponse` (PeerPairFixture) | Web.Tests | `HttpRequestException`, no status code | P-2.1, P-21, G4 |
| `Handshake_CertificateFromOtherCa_NoHttpResponse` | Web.Tests | second throwaway CA | P-2.4 |
| `Handshake_WrongSan_NoHttpResponse` | Web.Tests | `webapp-z.bbb.internal` | P-2.4 |
| `Handshake_OwnSiteCertificate_NoHttpResponse` | Web.Tests | X presents `webapp-x` to X | P-2.4 |
| `Handshake_ExpiredCertificate_NoHttpResponse` | Web.Tests | NotAfter yesterday | P-2.4 |
| `Handshake_ServerAuthOnlyCertificateAsClient_NoHttpResponse` | Web.Tests | EKU check | P-2.4 |
| `Handshake_ValidPeerCertificate_SiteStatus200` | Web.Tests | Y's client → X's peer listener → 200, JSON camelCase, `site` = `x` | P-6, P-21 |
| `Client_ServerCertificateWrongName_TlsRefused` | Web.Tests | X configured to expect `webapp-y` but Y serves `webapp-z` → `Failure(TlsRefused)` | P-2.3, G7 |
| `Client_ServerCertificateFromOtherCa_TlsRefused` | Web.Tests | — | P-2.3 |
| `UserListener_InternalPath_404` | Web.Tests | `GET http://127.0.0.1:<user>/internal/site-status` → 404 | P-1.5, P-21 |
| `PeerListener_PagePath_404` | Web.Tests | valid client cert, `GET /` and `/healthz` → 404 | P-1.5 |
| `PeerListener_SiteStatus_NeverCallsBbb` | Web.Tests | `FakeBbbServer.CallCount(getMeetings)` unchanged by 5 status calls | P-6 |
| `SiteStatus_AfterStop_ReportsNotAcceptingImmediately` | Web.Tests | — | P-11.1 |
| `Feed_ListsOnlyConfirmedRunningRooms` | Web.Tests | room in `RunningMeetings` listed; started room missing from the reply (and older than the last check) not listed; unstarted room not listed | P-7.1 |
| `Feed_JustStartedRoom_ListedBeforeNextCheck` | Core.Tests | G11 rule | G11, W-T73 |
| `Feed_NeverContainsHashSettingsOrLinks` | Web.Tests | raw JSON has no `roomPasswordHash`, `settings`, `joinUrl`, `presentation`, `token` | P-7.1, W-140 |
| `Feed_LiveNotTrue_400InvalidRequest` | Web.Tests | `?live=false` and missing | P-4.4 |
| `CallerFilter_UnknownActingUser_403UserNotAllowed` | Web.Tests | `FakeDirectory` without that GUID; body is problem+json with `code` | P-3.2, P-21 |
| `CallerFilter_DisabledActingUser_403UserNotAllowed` | Web.Tests | — | P-3.2 |
| `CallerFilter_DirectoryDown_503DirectoryUnavailable` | Web.Tests | `FakeDirectory` unavailable switch | P-3.2 |
| `CallerFilter_MalformedActingUser_400` | Web.Tests | — | P-4.4 |
| `CallerFilter_MissingRequestId_GeneratesOne` | Web.Tests | scope contains a GUID | P-4.7 |
| `CallerFilter_IgnoresAnyRoleHeader` | Web.Tests | a `X-Role: admin` header changes nothing | W-17 |
| `Validator_IdentifyPeer_Matrix` (`[Theory]`: good, other CA, wrong SAN, own name, expired, not yet valid, no EKU, serverAuth only, two peers same name) | Peer.Tests | `SiteId` or null | P-2.4 |
| `Validator_IntermediateInBundle_NotTreatedAsAnchor` | Peer.Tests | cert issued by a sibling intermediate that chains to a different root but whose intermediate sits in the bundle without its root → refused | G1 |
| `Loader_PemCertAndKey_UsableBySslStreamServer` (in-memory `SslStream` pair over a `NetworkStream` loopback) | Peer.Tests | handshake completes on Windows and Linux | G3 |
| `Loader_TrustBundle_SplitsAnchorsAndIntermediates` | Peer.Tests | — | G1 |
| `PeerTlsOptionsValidator_MissingFile_FailsNamingPathOnly` / `_KeyDoesNotMatchCertificate_Fails` | Peer.Tests | — | P-18 |
| `PeerTlsOptionsValidator_NoPeers_SkipsFileChecks` | Peer.Tests | no `Meet:Peers`, no files on disk → success | 06 § 8 Q-5 |
| `PeerJson_UnknownMember_Ignored` | Peer.Tests | extra `"futureField": 1` deserialises | P-4.1, P-21 |
| `PeerJson_Times_WrittenWithZ` / `_NonUtcKind_InvalidResponse` | Peer.Tests | — | P-4.2, G10 |
| `PeerJson_GuidsLowercase` | Peer.Tests | — | P-4.3 |
| `Puller_SiteIdMismatch_TreatedAsFailureCacheUnchanged` (FakePeerClient returns `site = z` for peer `x`) | Core.Tests | cache keeps previous status | P-6, P-21 |
| `Puller_FeedHostSiteMismatch_FeedRejected` | Core.Tests | — | P-7 |
| `Puller_FailedPull_KeepsCacheUntilStale` (FakeTimeProvider 44 s fresh, 46 s stale) | Core.Tests | — | P-13.2, P-13.4, P-21 |
| `Puller_AvailabilityTransitions_AuditedOnceEachWay` (`TempDatabase` or a recording `IAuditLog` fake from 03) | Core.Tests | 10 failing cycles → 1 W-A30 (`… timed out`), recovery → 1 row (`… answered again`), user System | P-20.3, P-21 |
| `Puller_PeerDownAtStart_AuditedOnceAfterStaleAfter` | Core.Tests | no row before 45 s, one after | §5 pseudocode |
| `Puller_FailingCycles_OneWarningPerTransition` | Core.Tests | log capture | G12 |
| `Board_PeerFreshLight_PeerViewLight` / `_PeerStale_UnavailableWithLastSeen` / `_PeerBbbUnhealthy_Unavailable` | Core.Tests | `LastSeenUtc` kept | P-13.3, P-19 |
| `GetAll_PeerStale_ListsLocalOnlyAndNamesUnavailableSite` | Core.Tests | `UnavailableSites` = [peer] | W-58 |
| `GetAll_PeerBbbDown_HidesItsMeetings` | Core.Tests | — | P Q-6 |
| `GetAll_NeverCallsPeer` (FakePeerClient call count unchanged) | Core.Tests | — | P-7.3, G13 |
| `PeerPair_EachSitePullsTheOther_LiveNowShowsBoth` (PeerPairFixture, a started room at each site via `IRoomStore` + FakeBbbServer meeting) | Web.Tests | after one pull cycle each, `GetAllAsync` at X lists both meetings | P-13.1, W-50 |
| `PeerSource_NoSystemStoreOrBypass` (`SourceScanner` over `src/Meet.Peer/**`, `src/Meet.Web/Hosting/**`) | Web.Tests | no `DangerousAcceptAnyServerCertificateValidator`, `AllowAnyClientCertificate`, `X509Store(StoreName.Root`, `X-Client-Cert` | CLAUDE.md, X-1 |

```bash
dotnet test Meet.sln -c Release
dotnet test Meet.sln -c Release --filter "Category=Integration&FullyQualifiedName~Peer"
```

### Level 3 — run it
Workstation: `PeerPair_EachSitePullsTheOther_LiveNowShowsBoth` is the end-to-end run (two real Kestrel hosts).

Lab (after PRPs 20 and 21 have built both sites; record under *Deviations* until then). From lab VM Y, with the peer
client key readable only by root:
```bash
ssh lab-y 'sudo curl -sS --cacert /srv/secure/config/meet/ca-bundle.pem \
  --cert /srv/secure/secrets/peer_client_cert --key /srv/secure/secrets/peer_client_key \
  https://webapp-x.bbb.internal/internal/site-status'                       # JSON with "site":"x"
ssh lab-y 'curl -sS --cacert /srv/secure/config/meet/ca-bundle.pem https://webapp-x.bbb.internal/internal/site-status; echo "exit=$?"'
                                                                             # handshake failure, no HTTP body
ssh lab-y 'curl -s -o /dev/null -w "%{http_code}\n" https://meet.bbb.internal/internal/site-status'   # 404 (or 403 at HAProxy)
```
- [ ] `TP-PEER-01` passes (matches `verify-site.sh`'s peer row, D-95).
- [ ] `TP-PEER-02` passes: blocking 443 between the VMs makes each site Unavailable to the other within 45 s, one
      W-A30 row each way at each site, recovery without a restart (P-19.3).

## 7. Anti-patterns

- Don't use the system trust store, `AllowAnyClientCertificate()`, `DangerousAcceptAnyServerCertificateValidator`
  or a forwarded client-certificate header (X-1, CLAUDE.md).
- Don't let a certificate naming this site, or no configured peer, through (P-2.4).
- Don't add `IPeerClient` members for 12, 15–17, and never add members that throw `NotImplementedException` (C-1).
- Don't put a DTO in Core or a page model (C-5); map at `PeerClient` and in `Meet.Web.PeerApi`.
- Don't call the peer or BBB from a page request; read the cache (P-7.3, P-13.5).
- Don't list a room the last successful `getMeetings` has not confirmed, apart from G11's just-started case (P-7.1).
- Don't put hashes, settings, presentation details or links in the feed (P-7.1, W-140).
- Don't audit every failed poll or log a warning every 15 s (P-13.4, G12).
- Don't trust the caller's claim of a role or identity beyond the AD lookup (W-17, P-3.2).
- Don't retry a pull inside a cycle; the next cycle is the retry (P-4.6).
- Don't hard-code two sites or the names `x`/`y` (P-1.1).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Where mutual TLS ends (P Q-2, D OQ-D1) | no | **Decided by X-1**: in Meet's peer listener; HAProxy passes `webapp-<self>` through. D-36's header scheme is not built | — |
| 2 | Revocation checking (P Q-3) | no | None; trust only the configured CA and peer names; a compromised certificate is handled by changing the CA bundle or the name in config | security |
| 3 | Certificate reload without restart (P Q-16, P-2.6) | no | Reload on restart only | — |
| 4 | When a peer's meetings disappear from Live now if its feed call fails but status succeeds | no | Listed while the last successful feed is within `StaleAfterSeconds`; then hidden as for a stale status | you |
| 5 | Audit of a peer's recovery (P-13.4 says both transitions; `AuditEventType` has only `PeerCallFailed`) | no | Both transitions use `PeerCallFailed`; recovery details `site-status to web app {site} answered again` | you |
| 6 | HAProxy source-IP allow-list for `webapp-<self>` (P-1.4, defence in depth) | no | Built by PRP 20; this PRP relies on mutual TLS only | — |
| 7 | Trust bundle contents: the shared `ca-bundle.pem` (also `SSL_CERT_FILE`) or a peer-only file | no | Shared bundle (contracts §7 default); SAN + EKU + chain are the control | security |
| 8 | Meetings of a site whose BBB is down (P Q-6) | no | Hidden; site in `UnavailableSites` | you |
| 9 | Owner identity in the feed (P Q-8, W-59) | no | AD object GUID + display name + username (additive `PersonDto.username`) | — |

## Contract gaps raised by this PRP

1. **Implementation classes missing from contracts §3.4:** `PeerStatusCache` (cls, writable `IPeerStatusCache`,
   written only by `PeerPuller`), `LiveMeetingsProvider` (cls, `ILiveMeetingsProvider`), `PeerFailureKind` (enum, own
   file; named inside the `PeerFailure` row only). `PeerTrust` (rec, `Meet.Peer.Security`) is a helper of the loader.
2. **Listen port keys missing:** `Meet:PeerTls:ListenPort` (default `8443` = `KestrelSetup.PeerPort`, owner 09).
   `Meet:Web:UserPort` (default 8080) is now 06's (`WebOptions.UserPort`). Both are in contracts §7.
3. **One named client per peer** (`peer:<siteId>`, G8) instead of contracts §3.12's single `"peer"` client, so each
   handler validates exactly one expected name. **Resolved:** contracts § 3.12's `PeerClient` row now says this.
4. **PKCS#12 re-export reason:** contracts §3.12 says "Linux `SslStream` needs it"; the known failure is on Windows
   (ephemeral PEM keys), which matters for workstation tests (G3). Harmless on Linux. Fix the wording.
5. **`PeerErrorCodes.PeerNotAllowed` (`peer-not-allowed`, 403)** added for the defence-in-depth case where a request
   reaches the filter without a recognised peer certificate; P-4.4 has no code for it. Additive.
6. **Listener separation types are middleware**, not endpoint filters: static files and every endpoint must be
   covered, which an endpoint filter cannot do. Names kept as contracts §3.13 has them; the "Filter" suffix should be
   read as "pipeline filter". **`KestrelSetup.IsPeerRequest`** (06) is the `ITlsConnectionFeature` check (06 G6a);
   contracts §3.13's `KestrelSetup` row should record the rule. **Resolved:** the `KestrelSetup` row now records it.
7. **Expected server name = `Peers[n].ClientCertificateName`** (G7, X-2: same SAN on both peer certificates). Contracts
   §7 should state that this key is the peer's TLS name in both directions.
8. **Superseded passages:** `deployment.md` D-36 (HAProxy terminates and forwards `X-Client-Cert-*`), OQ-D1 and D-102's
   secret table (no `peer_server_*` rows) contradict X-1/X-2; PRP 00 was to add "Superseded by contracts X-1" notes —
   check they are there.
9. **Logging rule conflict** (G12): P-13.4 "a failed pull is logged" vs CLAUDE.md "once per state change". CLAUDE.md
   wins; P-13.4 should say "logged at Debug per call, Warning per transition".
10. **W-A30 for recovery** reuses `UiText.AuditPeerCallFailed(call, peer, "answered again")` under event
    `PeerCallFailed`, because `AuditEventType` has no "peer recovered" value (§8 Q5). If the user wants a distinct
    event, add `PeerCallRecovered` to `AuditEventType` (02) and W §13.
11. **HAProxy logging:** PRP 20 already logs `%HP` (path without query) on HTTP frontends; the `webapp-*` TCP
    pass-through logs no URLs. Nothing to change; PRP 22 verifies it in the lab.

## Deviations

(empty — filled while building)
