---
id: 06-web-shell-design-system
title: Web host, shell layout and design system
status: ready
depends_on: [02-core-domain, 03-data-encrypted-sqlite, 04-directory-ldaps, 05-bbb-api-client]
group: 4
milestone: v1
confidence: 8/10
---

# PRP 06 — Web host, shell layout and design system

> **02** — `WebOptions` lives in `Meet.Core.Options` (this PRP fills it), `UserRef.Initials` (U-4.4), `SiteInfo`,
> `ISiteDirectory`, `SiteState`/`UiText`/`DisplayFormat` for the shared partials, `SecretFile`.
> **03** — `AddMeetData`, `DatabaseInitializer` (run at start, fail fast), `MeetDbContext` as the Data Protection
> key store (`IDataProtectionKeyContext`), `DatabaseOptions`, `DatabaseEncryptionException`, and `TempDatabase` for
> `MeetWebApplicationFactory`.
> **04** — `IDirectoryService` and `FakeDirectory` (the factory's `Directory` member; `/healthz` tests).
> **05** — `IBbbApiClient`, the named `"bbb"` client and `FakeBbbServer` (the factory's `Bbb` member).

## 1. Goal

`src/Meet.Web` becomes a running ASP.NET Core host that every later web PRP plugs into: configuration with
`ValidateOnStart`, one composition root, the encrypted database opened at start (or the process exits), Data
Protection keys in that database, a Kestrel user listener on `http://0.0.0.0:{Meet:Web:UserPort}` (default 8080), forwarded headers trusted only
from `Meet:Web:KnownProxies`, the strict security headers on every response, `/healthz` and the `--healthcheck`
mode, plain error and 404 pages, and the visual shell: `_Layout` (header, brand, Main nav, account menu, Banner
slot, `<noscript>` banner, change-password dialog host), `_BareLayout`, the shared partials, every U-5 token and
component in `wwwroot/css/site.css`, and `wwwroot/js/site.js` (dialogs, account menu, poller, fetch POST helper).
`dotnet run --project src/Meet.Web` starts locally against dev fakes. `MeetWebApplicationFactory` exists in
`Meet.Testing`, so every later page PRP can render pages in tests.

**Definition of done**
- [ ] `ServiceRegistration`, `KestrelSetup`, `ForwardedHeadersSetup`, `HealthEndpoints`, `HealthCheckCommand`,
      `SecurityHeadersMiddleware` exist as in `contracts.md` § 3.13, one public type per file.
- [ ] `WebOptions` (`Meet:Web`) is bound and validated at start; `appsettings.json` holds every non-secret default of
      `contracts.md` § 7 that has a default.
- [ ] Start-up with a wrong database key or a plaintext database file exits non-zero before Kestrel listens
      (`Program_WrongDatabaseKey_FailsToStart`).
- [ ] `GET /healthz` answers 200 with a good database and 503 after the file is replaced by one with another key;
      `dotnet Meet.Web.dll --healthcheck` exits 0 or 1 accordingly.
- [ ] Every response (pages, static files, 404, 500, `/healthz`) carries the CSP and the other headers of
      `SecurityHeadersMiddleware` (`SecurityHeaders_EveryResponseKind_HasAllHeaders`).
- [ ] `_Layout`, `_BareLayout`, `_Notice`, `_StatusPill`, `_StatusMessage` and the `Icons/_*.cshtml` partials exist;
      `ShellSample_Render_PassesHtmlAssert` passes.
- [ ] `site.css` holds every U-5 token on `:root` and the components of § 5; `SiteCss_HexOutsideRoot_None`,
      `Views_StyleAttribute_None`, `Views_InlineScript_None` pass.
- [ ] `site.js` implements the dialog, menu, poller and fetch POST helpers of § 5 (Level 3 keyboard check ticked).
- [ ] `wwwroot/branding/meet-logo.png` and `meet-logo-dark.png` exist (placeholders, § 8 Q-3).
- [ ] `appsettings.Development.json` + `Meet:Dev:UseFakes` runs the app locally with no AD, BBB or peer; the switch
      is refused outside Development (`Program_UseFakesInProduction_FailsToStart`).
- [ ] `MeetWebApplicationFactory` exists in `tests/Meet.Testing/Web/`.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs a human / needs the lab".

## 2. Why

- Every page PRP (07, 13–17) renders inside this shell and uses these tokens, partials and scripts; the peer API
  (09) adds its listener to `KestrelSetup`; the BBB endpoints (10, 11) sit behind these headers. Doing this once
  keeps the CSP, the air-gap rule (no external asset) and the look consistent.
- The container healthcheck (D-100, X-16) and the "fail fast on a wrong key" rule (*Doc › Web App › Database
  encryption: how to wire it*) are what make a broken site visible to the engineer at install time.
- Unblocks **07** (layout, account menu, dialog host, fetch helper, factory), **09** (`KestrelSetup`, composition),
  **10/11** (pipeline, anonymous endpoints, log filters), **13–17** (shell, partials, poller), **21** (healthcheck
  command, config files the image ships).
- Design: *Doc › Web App › Technology choices*; *Doc › Architecture › Security architecture › Application (web
  app)*; *Doc › Web App › Database encryption: how to wire it*; canvas `Home.dc.html` (header, menu) and
  `Main.dc.html` (bare layout); rules X-16, X-17, X-18, U-2.2, U-3, U-4, U-5, U-6, U-7.3, U-7.5, U-9.1–U-9.3, U-10,
  U-11.2, U-13.1–U-13.4, U-14, A-1–A-17.

## 3. Scope

**In scope**
- `Program.cs` (extend PRP 00's file): config sources, `--healthcheck` mode, composition, database start-up, Data
  Protection, Kestrel, pipeline order, Razor Pages options, antiforgery, error and 404 handling.
- `Meet.Web.Composition.ServiceRegistration`, `Meet.Web.Hosting.KestrelSetup`, `ForwardedHeadersSetup`,
  `HealthEndpoints`, `HealthCheckCommand`, `Meet.Web.Security.SecurityHeadersMiddleware`.
- `WebOptions` (`Meet:Web:KnownProxies`, `Meet:Web:Version`, `Meet:Web:UserPort`) and its validator.
- `appsettings.json` (defaults and log filters), `appsettings.Development.json`, `Properties/launchSettings.json`.
- Dev fakes behind `Meet:Dev:UseFakes` (`Meet.Web.Development`), refused outside Development.
- Razor shell: `_ViewImports`, `_ViewStart`, `_Layout`, `_BareLayout`, `_Notice`, `_StatusPill`, `_StatusMessage`,
  `Icons/_*.cshtml`, `Error.cshtml` (500 and every status code, incl. 404).
- `wwwroot/css/site.css`, `wwwroot/js/site.js`, `wwwroot/branding/*.png`.
- `tests/Meet.Testing/Web/MeetWebApplicationFactory.cs` and this PRP's tests.

**Explicitly out of scope** (owner)
- Cookie authentication, claims, policies, sign-in, sign-out, the change-password form and its handler, the
  `X-Meet-Fetch` 401 behaviour of the cookie handler, `SignInAsAsync` — **PRP 07**. This PRP renders the account
  menu from `MeetClaims` once 07 exists (§ 5 task 14 says how the layout behaves before that).
- The peer listener `https://0.0.0.0:8443`, `UserListenerOnlyFilter`/`PeerListenerOnlyFilter`, `FakePeerClient` in
  the factory — **PRP 09** (extends `KestrelSetup` and `MeetWebApplicationFactory`).
- `/bbb/*` endpoints — **PRP 10, 11**. Live now, New meeting, Manage, Admin pages and their scripts — **13–17**.
- `DatabaseInitializer`, `MeetDbContext`, the `DataProtectionKeys` table and its migration — **PRP 03**.
- The Dockerfile, compose healthcheck line, `appsettings.Site.json.template` and the real `KnownProxies` value —
  **PRP 21**. Real logo artwork — external (§ 8 Q-3).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Final Meet logo artwork (light and dark, ~200×50 PNG, B OQ-19) | you | Ships labelled placeholder PNGs |
| Agree the requests with the XA, YA and ZA owners (CA trust, browser policy) | you | Nothing; the browser floor (Chrome/Edge 109, Firefox 115 ESR) is assumed |
| Inventory every BBB laptop (browser versions) / decide on Windows 7 laptops / pilot on the Windows 7 browser | XA, YA, ZA / client / test | ES2020 + `<dialog>` floor assumed (U-17) |
| Lab VMs and the lab container run (for the Level 3 container healthcheck) | infra | Level 3 lab check waits; recorded under *Deviations* |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Owned types, routes, config keys | `PRPs/ai_docs/contracts.md` § 3.11 (`WebOptions`), § 3.13 (rows owned by 06), § 3.14 (`MeetWebApplicationFactory`), § 7 (`Meet:Web:*`), § 9 (`/branding/*`, `/healthz`), X-4, X-16, X-17, X-18 |
| Layout, tokens, components, dialogs, poller | `PRPs/ai_docs/ui-conventions.md` U-2.2, U-3, U-4, U-5, U-6, U-7.3, U-7.5, U-9.1–U-9.3, U-10, U-11.2, U-13.1–U-13.4, U-14, U-15 (A-1…A-17), Q-17, Q-19, Q-20 |
| Header and account menu text | `web-app-spec.md` W-2, W-3 (with U-2.2), W-4, W-5 |
| Container, ports, secrets | `deployment.md` D-100, D-102, D-103, D-104; X-1 (ports 5000→8080, 5001→8443) |
| Logo paths and format | `bbb-integration.md` § 4.1 (`logo`, `darklogo`), B OQ-19 |
| Design doc | `docs/architecture.html` › Web App › "Technology choices"; › "Database encryption: how to wire it"; › "The database key"; › "Meeting screen (BBB client)" (Branding row); › Architecture › "Security architecture" › "Application (web app)" |
| Canvas | `design/meet-canvas/Home.dc.html` (header, nav, account menu `<details>`), `Main.dc.html` (bare layout), `ChangePassword.dc.html` (`expired`: brand alone above the dialog) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Air-gap, security, UI and logging rules |
| `PRPs/ai_docs/contracts.md` (all of § 1, § 3.11, § 3.13, § 3.14, § 7, § 9) | Every name here comes from there |
| `src/Meet.Web/Program.cs`, `Meet.Web.csproj` (PRP 00, extended by 03) | You extend them; keep 00's `maintenance` / 03's `MaintenanceCommand` branch intact |
| `src/Meet.Data/DataServiceCollectionExtensions.cs`, `DatabaseInitializer.cs` (03) | Exact `AddMeetData` and initializer signatures |
| `src/Meet.Core/Options/*`, `Text/UiText.cs`, `Text/DisplayFormat.cs`, `Users/UserRef.cs` (02) | Options pattern used by 02/03, text producers, initials |
| `tests/Meet.Testing/**` (01, 03, 04, 05) | `TempDatabase`, `FakeDirectory`, `FakeBbbServer`, `HtmlAssert`, `SourceScanner`, `FixedOptionsMonitor<T>` |
| `design/meet-canvas/Home.dc.html` lines 17–33 | Header and menu markup (inline styles become classes) |

### Library / API notes (versions from `Directory.Packages.props`, PRP 00)
- **ASP.NET Core 10.0.x** (shared framework, patch pinned by PRP 00): `WebApplication.CreateBuilder(args)`,
  `builder.WebHost.ConfigureKestrel(o => o.ListenAnyIP(8080))`, `ForwardedHeadersOptions`
  (`ForwardedHeaders`, `KnownProxies`, `KnownIPNetworks`, `ForwardLimit`), `app.UseForwardedHeaders`,
  `app.UseExceptionHandler("/error")`, `app.UseStatusCodePagesWithReExecute("/error/{0}")`, `app.UseStaticFiles()`,
  `services.AddRazorPages(o => …)`, `services.Configure<RouteOptions>(o => o.LowercaseUrls = true)`,
  `services.AddAntiforgery(o => { o.HeaderName = "RequestVerificationToken"; o.Cookie… })`,
  `services.AddDataProtection().SetApplicationName("Meet").PersistKeysToDbContext<MeetDbContext>()`.
- **Microsoft.AspNetCore.DataProtection.EntityFrameworkCore 10.0.x** — referenced by `Meet.Data` (03);
  `PersistKeysToDbContext<T>` resolves `T` from a scope.
- **Microsoft.Extensions.Options 10.0.x** — `AddOptions<T>().Bind(section).ValidateOnStart()` with an
  `IValidateOptions<T>` implementation (no DataAnnotations package in Core, C-4).
- **Microsoft.AspNetCore.Mvc.Testing 10.0.x** — `WebApplicationFactory<Program>`, `ConfigureWebHost`,
  `ConfigureTestServices`, `UseEnvironment`, `ClientOptions.BaseAddress`, `ClientOptions.AllowAutoRedirect`.
- **Microsoft.Extensions.TimeProvider.Testing 10.0.x** — `FakeTimeProvider`. **AngleSharp 1.x** via `HtmlAssert` (01).
- Browser floor: Chrome/Edge 109 and Firefox 115 ESR (U-9.1): `<dialog>.showModal()`, `cancel` event, `inert`,
  `fetch`, `FormData`, `AbortController`, `document.visibilityState`; plain ES2020, no modules needed.
- Air gap: no CDN, web font, analytics or external URL in any view, CSS or JS (U-14.3(1)); nothing restored at runtime.

### Known gotchas
```
# CRITICAL G1 — form-action and the BBB redirect. Chrome (and current Firefox) enforce CSP `form-action` on the
#   redirects that follow a form POST. Join is a POST answered with 302 to https://<site>.bbb.internal/... (W-66,
#   U-12.6). With `form-action 'self'` alone the browser blocks every Join. This PRP builds the CSP with
#   `form-action 'self'` plus `https://<BbbHost>` of every site in ISiteDirectory.All (contracts X-20, § 3.13).
#   Level 3 proves a Join redirect in Chrome and Firefox.
# CRITICAL G2 — framework logs leak secrets. At Information level:
#   Microsoft.AspNetCore.Hosting.Diagnostics logs "Request starting … <path>?<query>" (the BBB callback and
#   presentation tokens are in the query, X-3); Microsoft.AspNetCore.Mvc.Infrastructure.RedirectResultExecutor logs
#   "redirecting to <url>" (the BBB join URL); System.Net.Http.HttpClient.* logs request URIs (BBB checksums).
#   appsettings.json sets these categories to Warning (task 3). Never lower them in Production.
# G3 — Wrong key is not an open failure. SQLite3MC opens a file with a wrong key without error; the first read of
#   sqlite_master fails ("file is not a database"). EF Core's Database.CanConnectAsync() therefore says "true" with a
#   wrong key, and with Mode=ReadWriteCreate it would even CREATE a missing file. /healthz checks File.Exists, then
#   runs SELECT count(*) FROM sqlite_master. Never use CanConnectAsync for the health check.
# G4 — Pooled connections keep the key. A test that swaps the key file after start proves nothing: pooled
#   connections were opened with the old key. The 503 test replaces the DATABASE FILE with one encrypted under
#   another key, after SqliteConnection.ClearPool(…) and deleting -wal/-shm.
# G5 — Secure cookies and TestServer. Antiforgery (and 07's auth) cookies are Secure (CookieSecurePolicy.Always).
#   HttpClient's CookieContainer never sends a Secure cookie to http://localhost, so every POST test fails with 400.
#   MeetWebApplicationFactory sets ClientOptions.BaseAddress = https://localhost (TestServer needs no TLS).
# G6 — Forwarded headers defaults. ForwardedHeadersOptions trusts loopback by default (KnownProxies/KnownIPNetworks
#   contain 127.0.0.1/8 and ::1). Clear BOTH, then add Meet:Web:KnownProxies only. .NET 10 marks the old
#   KnownNetworks list obsolete in favour of KnownIPNetworks (System.Net.IPNetwork); under -warnaserror use the one
#   the pinned SDK does not mark obsolete, and clear it.
#   ForwardLimit = 1 (HAProxy is the only hop). Apply UseForwardedHeaders only to requests NOT on the peer
#   listener (!KestrelSetup.IsPeerRequest): the peer's TCP pass-through also arrives from the bridge gateway,
#   and a peer must not be able to set the client address by header.
# G6a — Telling the listeners apart. Do NOT compare Connection.LocalPort with a port number: ports are configurable
#   and PRP 09's PeerPairFixture binds dynamic ports. The user listener is plain HTTP (HAProxy terminates TLS) and
#   ForwardedHeaders rewrites Request.Scheme, so Request.IsHttps proves nothing either. The peer listener (added by
#   09) is the ONLY TLS listener, and Kestrel sets ITlsConnectionFeature only on connections its HTTPS middleware
#   accepted, so IsPeerRequest = `context.Features.Get<ITlsConnectionFeature>() is not null`. Under TestServer no
#   such feature is set, so every factory request counts as a user request.
# G7 — HAProxy + Docker: D-65 sets "userland-proxy": false, so HAProxy's connections to the loopback publishes
#   127.0.0.1:5000/5001 go through Docker's iptables hairpin NAT (route_localnet), not docker-proxy. The expected
#   RemoteIpAddress is the bridge gateway (X-17, Meet:Web:KnownProxies), but this is unproven until the lab proof in
#   contracts § 11 ("Forwarded headers with userland-proxy false"). If the address is not a KnownProxies entry,
#   X-Forwarded-For is ignored: every user shares one address, 07's per-address limits (W-26, W-35) lock everyone out
#   together, and audit addresses are wrong. Default if the proof fails: userland-proxy back on + CIS exception.
# G8 — The aspnet image sets ASPNETCORE_HTTP_PORTS=8080. Kestrel endpoints set in code win and log one warning
#   "Overriding address(es)…": expected, not an error. Do not also set ASPNETCORE_URLS.
# G9 — The developer exception page and dotnet-watch's browser-refresh script use inline script/style; the CSP blocks
#   them. Use the plain /error page in every environment. Hot reload's WebSocket to another port is blocked by
#   default-src 'self' in Development: harmless, do not relax the CSP for it.
# G10 — Status code pages re-execute for EVERY empty 4xx/5xx. Scope UseStatusCodePagesWithReExecute to paths that
#   are not /internal (peer API answers RFC 7807 bodies, P-4.4) and not /bbb (always 200 anyway). Error pages are
#   [AllowAnonymous] so a 404 for a signed-out user does not redirect to sign-in after 07 adds a fallback policy.
# G11 — No `style=` and no inline script anywhere (CSP style-src/script-src 'self'). Inline <svg> elements are fine
#   (they are not img-src), but only presentation ATTRIBUTES (stroke, fill, width, height), never a style attribute.
#   Bar widths use .bar-fill--w0 … --w100 classes (U-14.1). JS may toggle classes and the `hidden` attribute; never
#   setAttribute('style', …).
# G12 — setting showModal() on a <dialog> that already has the `open` attribute throws InvalidStateError. Server
#   renders dialogs closed and marks "open me" with data-open-on-load (U-9.2(6)); site.js opens them.
# G13 — <details> has no Escape handling and does not close on outside click (U-4.3); site.js adds both.
# G14 — The .NET 10 Web SDK generates `public partial class Program` for top-level statements, and analyzer ASP0027
#   flags a hand-written one as unnecessary (a build break under -warnaserror). Do not add it; if the pinned SDK does
#   not generate it (Meet.Testing cannot see Program), add it and record a Deviation.
# G15 — PersistKeysToDbContext needs the DataProtectionKeys table BEFORE the first Protect/Unprotect. Run
#   DatabaseInitializer after builder.Build() and before app.RunAsync(); nothing may protect data during build.
#   It also resolves MeetDbContext from a scope: AddMeetData (03) must register the context as a scoped service
#   (AddDbContext, or AddDbContextFactory, which also registers it scoped). The "No XML encryptor configured"
#   warning is expected: the keys sit in the encrypted database (record it, do not add a certificate).
# G16 — Kestrel's default MaxRequestBodySize is 30,000,000 bytes, smaller than a 30 MiB presentation (31,457,280).
#   Do not raise it globally here; PRP 14 sets a per-page limit for /meetings/new. Keep the global default.
# G17 — --healthcheck runs as a SECOND process inside the container. It must not build the host (port 8080 is taken,
#   the database is open). Handle it as the first statement of Program, before WebApplication.CreateBuilder, with
#   HttpClient(new SocketsHttpHandler { UseProxy = false }) and a 5 s timeout.
```

```
# NOT problems — do not defend against them:
#   - HSTS: HAProxy terminates TLS and sets it (D-34). Meet never calls UseHsts or UseHttpsRedirection.
#   - Antiforgery adds X-Frame-Options: SAMEORIGIN; frame-ancestors 'none' is stricter and both may coexist.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// CREATED here (contracts § 3.11, § 7) — src/Meet.Core/Options/WebOptions.cs
namespace Meet.Core.Options;
public sealed class WebOptions
{
    public const string SectionName = "Meet:Web";
    public string[] KnownProxies { get; set; } = [];   // IP addresses; X-17. Required (≥ 1) in Production.
    public string? Version { get; set; }               // null → assembly informational version (W-127)
    public int UserPort { get; set; } = 8080;          // Meet:Web:UserPort; http, behind HAProxy (D-100, X-1)
}

// CREATED here (contracts § 3.13)
namespace Meet.Web.Composition;
public static class ServiceRegistration
{
    // The ONLY place that names concrete implementations. Later web PRPs add one line each.
    public static IServiceCollection AddMeetServices(this IServiceCollection services,
        IConfiguration configuration, IHostEnvironment environment);
}

namespace Meet.Web.Hosting;
public static class KestrelSetup
{
    public const int PeerPort = 8443;                  // default of Meet:PeerTls:ListenPort; the listener is added by PRP 09
    public static void Configure(KestrelServerOptions options, IHostEnvironment environment); // user listener only, on WebOptions.UserPort
    public static bool IsPeerRequest(HttpContext context)                                    // G6a: the peer listener is the only TLS one
        => context.Features.Get<ITlsConnectionFeature>() is not null;
}
public static class ForwardedHeadersSetup
{
    public static void Configure(ForwardedHeadersOptions options, WebOptions web);   // pure: testable without a host
    public static IApplicationBuilder UseMeetForwardedHeaders(this IApplicationBuilder app);  // skips peer requests
}
public static class HealthEndpoints
{
    public const string Path = "/healthz";
    public static IEndpointConventionBuilder MapMeetHealth(this IEndpointRouteBuilder endpoints);  // AllowAnonymous
}
public static class HealthCheckCommand
{
    public const string Argument = "--healthcheck";
    public static Task<int> RunAsync(Uri healthUrl, TimeSpan timeout, HttpMessageHandler? handler = null);
}

namespace Meet.Web.Security;
public sealed class SecurityHeadersMiddleware(RequestDelegate next, ISiteDirectory sites)
{
    public Task InvokeAsync(HttpContext context);       // headers set in Response.OnStarting
    internal static string BuildContentSecurityPolicy(IEnumerable<SiteInfo> sites);   // pure (G1)
}

// CREATED here (contracts § 3.14) — tests/Meet.Testing/Web/MeetWebApplicationFactory.cs
namespace Meet.Testing.Web;
public class MeetWebApplicationFactory : WebApplicationFactory<Program>
{
    public FakeTimeProvider Time { get; }             // registered as TimeProvider
    public FakeDirectory Directory { get; }           // 04
    public FakeBbbServer Bbb { get; }                 // 05, primary handler of the named HttpClient "bbb"
    public TempDatabase Database { get; }             // 03, Meet:Database:Path / KeyFile point at it
    public MeetWebApplicationFactory WithSetting(string key, string? value);   // before first CreateClient
    public HttpClient CreateBrowserClient();          // https://localhost, cookies on, AllowAutoRedirect = false (G5)
    // 07 adds SignInAsAsync(user, roles); 09 adds the FakePeerClient wiring.
}
```

Internal (Meet.Web only; listed in Contract gaps so later PRPs reuse instead of re-creating):
`Meet.Web.Infrastructure.PageTitle` (`string For(string page)` → `Meet – {page}`, U-2.2),
`Meet.Web.Infrastructure.FetchRequest` (`const string HeaderName = "X-Meet-Fetch"`, `bool IsFetch(HttpRequest)`),
`Meet.Web.Infrastructure.StatusMessage` (TempData flash: `Set(ITempDataDictionary, NoticeKind, string text)`,
`Read(...)`), `Meet.Web.Pages.Shared.NoticeModel` / `NoticeKind` / `StatusPillModel` view models,
`Meet.Web.Development.*` dev fakes.

### Task list — in order
1. **CREATE** `src/Meet.Core/Options/WebOptions.cs` (above) and **CREATE**
   `src/Meet.Web/Composition/WebOptionsValidator.cs` (`internal sealed class : IValidateOptions<WebOptions>`):
   every `KnownProxies` entry parses with `IPAddress.TryParse`; in Production at least one entry; `Version`, when set,
   is 1–50 printable characters; `UserPort` 0–65535 (0 = dynamic, tests only). Messages name the key, never a value from a secret.
2. **CREATE** `src/Meet.Web/Hosting/HealthCheckCommand.cs` — GET the URL with `SocketsHttpHandler { UseProxy =
   false }` (or the given handler), timeout; 200 → 0; anything else, timeout or exception → 1 and one line on
   stderr naming the status (no body). **MODIFY** `Program.cs`: first statement
   `if (args.Contains(HealthCheckCommand.Argument)) return await HealthCheckCommand.RunAsync(new Uri("http://127.0.0.1:8080/healthz"), TimeSpan.FromSeconds(5));`
   (G17). Keep 03's `maintenance` branch right after it.
3. **CREATE or MODIFY** `src/Meet.Web/appsettings.json` (keep every key 03–05 already added) — every § 7 key that
   has a default (all owners, including the ones later PRPs read), so the file is the one list of defaults; secrets
   only as `*File` paths. `Logging:LogLevel`: `Default` Information,
   `Microsoft.AspNetCore` Warning, `Microsoft.AspNetCore.Hosting.Diagnostics` Warning,
   `Microsoft.AspNetCore.Mvc.Infrastructure` Warning, `Microsoft.AspNetCore.Routing` Warning,
   `Microsoft.EntityFrameworkCore` Warning, `System.Net.Http.HttpClient` Warning (G2). `AllowedHosts` `*` (HAProxy
   routes by SNI; host filtering adds nothing). Console logger in JSON format (`"Console": {"FormatterName": "json"}`)
   for Docker's `local` driver (D-100).
4. **MODIFY** `Program.cs` configuration: after `CreateBuilder`, add
   `builder.Configuration.AddJsonFile("/run/config/appsettings.Site.json", optional: true, reloadOnChange: false)`
   **after** the default sources, then `AddEnvironmentVariables()` again is NOT added (secrets never in env, X-12).
   Order: `appsettings.json` → `appsettings.{Environment}.json` → `/run/config/appsettings.Site.json` → command line.
   No option is re-read at runtime (contracts § 4.1).
5. **CREATE** `src/Meet.Web/Composition/ServiceRegistration.cs` — `AddMeetServices`: calls `AddMeetData` (03),
   `AddMeetDirectory` (04), `AddMeetBbb` (05) exactly as their owners define them; `TimeProvider.System` as singleton;
   `AddOptions<WebOptions>().Bind(…).ValidateOnStart()` + validator; Razor Pages, routing, antiforgery, Data
   Protection (below); `Meet:Dev:UseFakes` branch (task 6). Move any composition 00/03 put in `Program.cs` here;
   `Program.cs` keeps only `builder.Services.AddMeetServices(builder.Configuration, builder.Environment)`.
   ```csharp
   services.AddRazorPages(o => o.Conventions.AddPageRoute("/Error", "/error/{code:int?}"));   // or @page route
   services.Configure<RouteOptions>(o => o.LowercaseUrls = true);                             // X-4
   services.AddAntiforgery(o =>
   {
       o.HeaderName = "RequestVerificationToken";                                             // U-14.3(4)
       o.Cookie.Name = "meet_af"; o.Cookie.HttpOnly = true;
       o.Cookie.SecurePolicy = CookieSecurePolicy.Always; o.Cookie.SameSite = SameSiteMode.Strict;
   });
   services.AddDataProtection().SetApplicationName("Meet").PersistKeysToDbContext<MeetDbContext>();  // G15
   services.Configure<CookieTempDataProviderOptions>(o =>
   {
       o.Cookie.Name = "meet_tmp"; o.Cookie.SecurePolicy = CookieSecurePolicy.Always;
       o.Cookie.SameSite = SameSiteMode.Strict; o.Cookie.IsEssential = true;
   });
   ```
6. **CREATE** dev fakes in `src/Meet.Web/Development/` (namespace `Meet.Web.Development`), all `internal sealed`:
   - `DevelopmentServices.AddMeetDevFakes(IServiceCollection, IConfiguration, IHostEnvironment)` — throws
     `InvalidOperationException("Meet:Dev:UseFakes is only allowed in the Development environment.")` unless
     `environment.IsDevelopment()`; replaces `IDirectoryService` with `DevDirectoryService` and `IBbbApiClient` with
     `DevBbbApiClient`; when `Meet:Database:Path` is empty, points it at `<temp>/meet-dev/meet.db` and the key file
     at `<temp>/meet-dev/meet_db_key`, creating a random 64-hex key once (never in the repo).
   - `DevDirectoryService : IDirectoryService` — users from `Meet:Dev:Users:n` (`Username`, `DisplayName`,
     `Password`, `Roles` = `Admin,Organiser`, `Expired` bool; made-up lab values only); deterministic object GUIDs
     from the username (`new Guid(MD5(username))` is fine: dev only); search by substring; change password updates
     the in-memory password.
   - `DevBbbApiClient : IBbbApiClient` — in-memory meetings: create adds, end removes, `GetMeetingsAsync` lists them
     with participant 0; `BuildJoinUrl` → `/dev/bbb/join?meeting={id}&role={role}` (relative to `Meet:Bbb:PublicBaseUrl`
     set to `http://localhost:8080` in Development).
   - `DevBbbEndpoints.MapMeetDevBbb(IEndpointRouteBuilder)` — `GET /dev/bbb/join` returns a tiny HTML page
     ("In meeting {name} as {role}" + a link back to `/` + a POST form "End meeting" with antiforgery that calls
     `DevBbbApiClient.End` and then the end handler of PRP 10 when it exists). Mapped only when the fakes are on.
   - The peer side has no dev fake in v1: `appsettings.Development.json` configures **no peers** (§ 8 Q-5).
   `ServiceRegistration` calls `AddMeetDevFakes` last when `configuration.GetValue<bool>("Meet:Dev:UseFakes")`.
7. **CREATE** `src/Meet.Web/appsettings.Development.json` — `Meet:Site` = `y`/`Site Y`/`localhost:8080`,
   `Meet:Peers` empty, `Meet:Dev:UseFakes` true, three dev users (`slee` admin + organiser, `jpark` organiser,
   `mchen` participant, `dsilva` expired), `Meet:Web:KnownProxies` empty, `Logging:LogLevel:Default` Information.
   **CREATE** `Properties/launchSettings.json` with one profile `Meet.Web` (`ASPNETCORE_ENVIRONMENT=Development`,
   `launchBrowser` false, no `applicationUrl`: Kestrel setup decides).
8. **CREATE** `src/Meet.Web/Hosting/KestrelSetup.cs` — read `WebOptions` from
   `options.ApplicationServices` (`IOptions<WebOptions>`); `options.ListenAnyIP(web.UserPort)` in Production;
   `options.ListenLocalhost(web.UserPort)` in Development; `IsPeerRequest` as above (G6a); `AddServerHeader = false`; leave body-size limits at defaults
   (G16). **MODIFY** `Program.cs`: `builder.WebHost.ConfigureKestrel((ctx, o) => KestrelSetup.Configure(o, ctx.HostingEnvironment));`
9. **CREATE** `src/Meet.Web/Hosting/ForwardedHeadersSetup.cs` — `Configure`: `ForwardedHeaders = XForwardedFor |
   XForwardedProto`, `ForwardLimit = 1`, `KnownProxies.Clear()`, `KnownIPNetworks.Clear()`, add each parsed
   `WebOptions.KnownProxies` address (G6). `UseMeetForwardedHeaders`: `app.UseWhen(c => !KestrelSetup.IsPeerRequest(c),
   b => b.UseForwardedHeaders(options))`.
10. **CREATE** `src/Meet.Web/Security/SecurityHeadersMiddleware.cs` — computes the CSP once in the constructor:
    `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self'; frame-ancestors 'none'; form-action 'self'`
    followed by ` https://{BbbHost}` for every site in `ISiteDirectory.All`, de-duplicated, sorted (G1). In
    `OnStarting` sets `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`
    (overwrite, never append). No `unsafe-inline`, no `unsafe-eval`, no nonce.
11. **CREATE** `src/Meet.Web/Hosting/HealthEndpoints.cs` — `MapGet("/healthz")` `.AllowAnonymous()`
    `.DisableAntiforgery()`; handler: `File.Exists(DatabaseOptions.Path)` → else 503; then a scoped `MeetDbContext`
    runs `SELECT count(*) AS "Value" FROM sqlite_master` with a 3 s timeout (G3); 200 `text/plain` `ok`, else 503
    `unavailable`. Never touches BBB, AD or the peer (X-16). Logs the failure once per state change
    (`[LoggerMessage]`, a static `int` state with `Interlocked.Exchange`), never the exception message if it could
    contain the connection string (log the `SqliteErrorCode` only).
12. **MODIFY** `Program.cs` — build, database, pipeline:
    ```csharp
    var app = builder.Build();
    await app.Services.GetRequiredService<DatabaseInitializer>().InitializeAsync(CancellationToken.None); // 03's
        // signature; throws DatabaseEncryptionException → unhandled → exit code != 0 before Kestrel listens (G15)
    app.UseMeetForwardedHeaders();                                       // first (X-17)
    app.UseMiddleware<SecurityHeadersMiddleware>();                       // before anything that can respond
    app.UseExceptionHandler("/error");                                    // all environments (G9)
    app.UseWhen(c => !c.Request.Path.StartsWithSegments("/internal") && !c.Request.Path.StartsWithSegments("/bbb"),
        b => b.UseStatusCodePagesWithReExecute("/error/{0}"));            // G10
    app.UseStaticFiles();                                                 // /css, /js, /branding — anonymous (X-18)
    app.UseRouting();
    // PRP 07 inserts UseAuthentication()/UseAuthorization() here.
    app.MapMeetHealth();
    if (app.Configuration.GetValue<bool>("Meet:Dev:UseFakes")) app.MapMeetDevBbb();
    app.MapRazorPages();
    await app.RunAsync();
    return 0;
    ```
13. **CREATE** `src/Meet.Web/Infrastructure/PageTitle.cs`, `FetchRequest.cs`, `StatusMessage.cs` (internal, see
    above). `StatusMessage` stores `{kind, text}` under TempData key `Meet.Status`; `_StatusMessage` renders it once
    as a `_Notice` (Success → `role="status"`, Error → `role="alert"`, U-11.2).
14. **CREATE** Razor shell under `src/Meet.Web/Pages/`:
    - `_ViewImports.cshtml` (`@using Meet.Web`, `Meet.Web.Pages.Shared`, `Meet.Core.Text`; `@addTagHelper *,
      Microsoft.AspNetCore.Mvc.TagHelpers`), `_ViewStart.cshtml` (`Layout = "_Layout"`).
    - `Shared/_Layout.cshtml` — `<html lang="en">`; `<title>@PageTitle.For((string)ViewData["Title"]!)</title>`;
      `<link rel="stylesheet" href="~/css/site.css" asp-append-version="true">`; `<script src="~/js/site.js" defer
      asp-append-version="true"></script>` then `@await RenderSectionAsync("Scripts", required: false)` (page scripts,
      also `defer`); `<header class="shell-header">` → brand link to `/` (`_Camera` icon 22 px + "Meet"), `<nav
      aria-label="Main">` with **Rooms** and, when `User.IsInRole(Admin)` (07's claim; absent before 07), **Admin**;
      `aria-current="page"` on the item named by `ViewData["Nav"]` (`"Rooms"` default, `"Admin"` on admin pages,
      U-3.3); the account menu (below) only when `User.Identity?.IsAuthenticated == true`. Then `<noscript>` attention
      banner "Meet needs JavaScript turned on." (U Q-19), `<main class="shell-main @ViewData["MainClass"]">` with, in
      order, `@await RenderSectionAsync("Banner", required: false)` (U Q-17), `<partial name="_StatusMessage" />`,
      `@RenderBody()`. After `</main>`: the change-password dialog host
      `<dialog id="change-password-dialog" class="dialog" aria-labelledby="cp-h" aria-describedby="cp-sub"
      data-dialog-src="/account/changepassword?handler=Form"></dialog>` (07 serves the content). No footer (U Q-17).
    - Account menu markup (U-4): `<details class="menu" data-menu>`; `<summary class="menu__summary"
      aria-label="Account menu for {DisplayName}">` with `<span class="avatar" aria-hidden="true">{Initials}</span>`,
      the name, `_Chevron`; panel header name + `{username} · signed in at site {home}` (home = `ISiteDirectory.Home`
      short name, `DisplayFormat.Join`); `<a class="menu__item" href="/account/changepassword"
      data-dialog-open="change-password-dialog">` with `_Key`; `<form method="post" action="/account/signout">`
      + antiforgery + `<button type="submit" class="menu__item">` with `_SignOut` (U-4.2). The signed-in user comes
      from `MeetClaims.FromPrincipal(User)` once 07 exists; until then the menu block is not rendered.
    - `Shared/_BareLayout.cshtml` — same `<head>`; body `<div class="bare">` with the brand (28 px, not a link,
      U-3.5) and `@RenderBody()`; `_StatusMessage`; `<noscript>` banner; `RenderSection("Scripts")`.
    - `Shared/_Notice.cshtml` (`NoticeModel(NoticeKind Kind, string? Title, string Body, string? Id)`;
      kinds `Error, Banner, BannerAction, Success, Info, Caution`; role per U-11.2 table: Error/Info/BannerAction →
      `alert`, Banner/Success → `status`, Caution → none). Banner kinds render the warning icon and a bold title.
    - `Shared/_StatusPill.cshtml` (`StatusPillModel(SiteState State, string Text)`; marker shape per U-7.3: round dot,
      square, cross icon, warning triangle for `Caution`), `Shared/_StatusMessage.cshtml`.
    - `Shared/Icons/_Camera, _Chevron, _Key, _SignOut, _Search, _Plus, _Lock, _Cross, _Warning, _Tick, _Alert,
      _Spinner.cshtml` — model `int` size; `<svg aria-hidden="true" focusable="false" width height viewBox="0 0 24 24"
      fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">` with the
      canvas paths (`_Spinner`: `viewBox="0 0 48 48"`, class `spinner`, track `--meet-border` via class).
    - `Pages/Error.cshtml(.cs)` — `@page "/error/{code:int?}"`, `[AllowAnonymous]`, `[IgnoreAntiforgeryToken]`,
      `Layout = "_BareLayout"`; 404 → `<h1>Page not found</h1>` + "The page you asked for isn't here. Meetings that
      have ended are removed." + link "Go to Rooms"; other codes and exceptions → `<h1>Something went wrong</h1>` +
      "Meet couldn't finish that. Try again in a moment." + link. Titles `Page not found` / `Something went wrong`.
      Never renders exception text, ids or stack (U-11.2.1).
15. **CREATE** `src/Meet.Web/wwwroot/css/site.css` — sections in this order, comments as headings:
    1. `:root` tokens — every U-5.1 colour (`--meet-*` names exactly as U-5.1), U-5.2 font tokens (`--meet-font`,
       `--meet-font-mono`, `--meet-fs-*` sizes and line heights), U-5.3 radii, U-5.4 `--meet-space-2` …
       `--meet-space-48`, U-5.5 `--meet-control-lg|md|sm|xs|icon|icon-sm` (48/44/40/36/32/28 px), layout widths
       `--meet-width-page` 1120 px, `--meet-width-form` 1040 px. **The only place a hex or rgba literal appears.**
    2. Base: `*, ::before, ::after { box-sizing: border-box }`, `body` (font, `--meet-page` background, `margin: 0`),
       links, headings reset, `.visually-hidden`, `:focus-visible` ring (U-5.6.1), `[tabindex="-1"]:focus { outline:
       none }` for programmatic heading focus (U-5.6.3), `.search:focus-within` ring (U-5.6.2).
    3. Shell (U-3.1): `.shell-header`, `.shell-header__inner`, `.brand`, `.nav`, `.nav a[aria-current="page"]`,
       `.shell-main` (+ `--form` 1040 px, `--admin` gap 32 px), `.page-head` (back link + h1 + lead, U-3.2),
       `.admin-tabs` (U-3.4), `.bare` (U-3.5).
    4. Account menu (U-4) incl. `summary { list-style: none }` and `::-webkit-details-marker { display: none }`.
    5. Buttons (U-6): `.btn`, `--primary`, `--secondary`, `--danger-outline`, `--danger`, `--link`, sizes
       `--lg|--sm|--xs`, disabled styles (`:disabled`, `[aria-disabled="true"]`), `.btn--icon`.
    6. Cards and grids (U-3.6, U-7.1): `.card`, `.card--owner`, `.grid-cards` (320 px), `.grid-sites` (420 px),
       `.ribbon` (U-7.2), `.dot`, `.dot--lg`, `.empty-state`.
    7. Pills (U-7.3) `.pill--ok|--caution|--unavailable|--expiring`, markers; chips (U-7.4); key-value `<dl>` (U-7.7).
    8. Load strip (U-8.2) `.load-strip`, `.load-row`, `.bar`, `.bar-fill`, colour modifiers `--light|--busy|--full|--off`,
       and **`.bar-fill--w0` … `.bar-fill--w100` in 5 % steps** (21 classes).
    9. Dialogs (U-9.1): `.dialog`, `.dialog--narrow` (440 px), `::backdrop`, `.dialog__head`, `.dialog__actions`
       (right-aligned, gap 12), `.dialog-icon--ok|--attention`, `.steps` (start dialog list), `.spinner` +
       `@keyframes meet-spin`; inline confirm panel `.confirm-panel` (U-9.3).
    10. Tables (U-10): `.table-wrap`, `.table`, `th`, `td`, `.table__actions`, `.table-foot`, `.event--failure`.
    11. Forms (U-11.1): `.field`, `.field__label`, `.field__optional`, `.field__hint`, `.field__error`, inputs,
        `[aria-invalid="true"]`, checkboxes, `fieldset.plain`, `.file-drop`, `.search`.
    12. Notices (U-11.2): `.notice--error|--success|--info|--caution`, `.banner` (+ `--action`).
    13. Reduced motion (U-5.7): `@media (prefers-reduced-motion: reduce) { .spinner { animation: none } }`.
    No other media queries; reflow via `flex-wrap` and `repeat(auto-fit, minmax(min(<n>px, 100%), 1fr))` (U-3.6, A-13).
16. **CREATE** `src/Meet.Web/wwwroot/js/site.js` — one IIFE, `"use strict"`, ES2020, exposes `window.Meet` with the
    helpers below (pages' own scripts use them). Pseudocode in the next section.
17. **CREATE** `src/Meet.Web/wwwroot/branding/meet-logo.png` and `meet-logo-dark.png` — ~200×50 px PNG, transparent,
    camera glyph + "Meet" in `#1F5FBF` (light) / white (dark), with the visible word "PLACEHOLDER". Make them once on
    the workstation (for example a short PowerShell `System.Drawing` script run by hand, not committed) and commit the
    two binaries. `.gitattributes` already marks `*.png` binary (00).
18. **CREATE** `tests/Meet.Testing/Web/MeetWebApplicationFactory.cs` — `UseEnvironment("Testing")`; in-memory
    configuration (`ConfigureAppConfiguration` → `AddInMemoryCollection`) with a complete valid § 7 set: site `y`,
    one peer `x` with `https://webapp-x.bbb.internal`, `Meet:Database:Path`/`KeyFile` from `TempDatabase`, directory
    and BBB keys with dummy values and secret files written into the `TempDatabase` folder (so every
    `ValidateOnStart` passes); `ConfigureTestServices`: replace `TimeProvider` with `Time`, `IDirectoryService` with
    `Directory`, the `"bbb"` client's primary handler with `Bbb`; `ClientOptions.BaseAddress = https://localhost`,
    `AllowAutoRedirect = false` (G5). Later PRPs add the keys and fakes they need (state it in a class comment).
19. **CREATE** tests (§ 6) and a minimal test-only page: `tests/Meet.Web.Tests/Shell/` uses the real `Error` page and,
    after 07, `/account/signin`; for the signed-in shell, `ShellSample_Render_PassesHtmlAssert` renders `_Layout` via
    `/error/404` while a fake authenticated principal is set by a test `IStartupFilter` (07 replaces this with
    `SignInAsAsync`).
20. **UPDATE** `docs/test-plan.md` — web-app case `TP-W06-1`: container healthcheck turns `healthy`; `TP-W06-2`: a
    Join POST redirect to `https://y.bbb.internal/…` is allowed by the CSP in Chrome, Edge and Firefox (G1).

### Pseudocode for the non-obvious parts
```js
// site.js — window.Meet = { dialogs, poller, postForm, postJson, focusKey }
// 1. Dialogs (U-9.1, U-9.2). Openers: [data-dialog-open="<dialog id>"] (link or button). Intercept click:
//    e.preventDefault(); opener = e.currentTarget; open(dialog, opener).
async function open(dialog, opener) {
  if (dialog.dataset.dialogSrc && !dialog.dataset.loaded) {          // lazy content (change password, U-4.1)
    const r = await fetch(dialog.dataset.dialogSrc, { headers: { "X-Meet-Fetch": "1" }, credentials: "same-origin" });
    if (r.status === 401 || r.redirected) { location.reload(); return; }   // U-13.4
    if (!r.ok) { location.href = opener.href; return; }                    // fall back to the standalone page
    dialog.innerHTML = await r.text(); dialog.dataset.loaded = "1";        // server-rendered partial only
  }
  dialog._opener = opener; dialog.showModal();
  focusInitial(dialog);   // [autofocus] if present → first input → h2[tabindex="-1"] (U-9.2(1))
}
// cancel event (Escape): if dialog.dataset.noEscape === "1" → preventDefault() (Starting state, U-9.2(3));
//   if dialog.dataset.escapeHref → location.href = it (expired password → sign in).
// close event: restore focus to dialog._opener if still in the document, else to the element with the same
//   data-focus-key, else to the page <h1> (give it tabindex="-1" first) (U-9.2(4)).
// No backdrop-click close (U-9.2(5)): do not listen for clicks on the dialog element itself.
// [data-dialog-close] buttons inside call dialog.close().
// On DOMContentLoaded: every dialog[data-open-on-load] → open(dialog, opener) (U-9.2(6)), where opener is the
//   element whose data-focus-key equals dialog.dataset.returnFocusKey (null when absent or gone).
// Expose Meet.dialogs = { open, close } so page scripts can fill a dialog before opening it (13's room password).

// 2. Account menu (U-4.3): keydown Escape while a details[data-menu][open] contains focus → open = false,
//    summary.focus(). document click outside an open menu → open = false.

// 3. Poller (U-13). Meet.poller.start({ url, intervalMs = 15000, regions: ["id", …], onSwap })
//    tick(): if (document.hidden) return;
//      r = await fetch(url, { headers: { "X-Meet-Fetch": "1" }, credentials: "same-origin", cache: "no-store" })
//      if (r.status === 401 || r.redirected) { location.reload(); return; }
//      if (!r.ok) throw …
//      doc = new DOMParser().parseFromString(await r.text(), "text/html")
//      for id of regions: src = doc.getElementById(id); dst = document.getElementById(id)
//        if (!src || !dst) continue
//        key = document.activeElement?.closest("[data-focus-key]")?.dataset.focusKey   (only if inside dst)
//        dst.replaceChildren(...src.childNodes)          // never innerHTML of anything but our own response
//        if (key) dst.querySelector(`[data-focus-key="${CSS.escape(key)}"]`)?.focus()
//      failures = 0; hideStatusNotice(); onSwap?.()
//    catch: if (++failures >= 3) showStatusNotice("Can't reach Meet. Retrying.")   // role="status", attention (U-13.3)
//    setInterval(tick, intervalMs); document.addEventListener("visibilitychange", () => { if (!document.hidden) tick(); })
//    start() returns a handle; Meet.poller.refreshNow() runs one tick at once and returns its Promise (14 awaits it
//    after a cap result).
//    Regions are NOT live regions (U-11.2.2): no aria-live on the swapped containers.

// 4. postForm(form, formData = new FormData(form)) — posts to form.action / postJson(url, body):
//    token = document.querySelector('input[name="__RequestVerificationToken"]').value
//    fetch(url, { method: "POST", body: formData|JSON, credentials: "same-origin",
//                 headers: { "RequestVerificationToken": token, "X-Meet-Fetch": "1", [json? "Content-Type"] } })
//    401/redirected → location.reload(). Returns the Response for the caller to read (JSON or HTML partial).
```

```csharp
// HealthEndpoints handler
static async Task<IResult> Check(IOptions<DatabaseOptions> db, IServiceScopeFactory scopes, ILogger<HealthLog> log, CancellationToken ct)
{
    if (!File.Exists(db.Value.Path)) return Unhealthy("missing");                      // never create it (G3)
    using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct); cts.CancelAfter(TimeSpan.FromSeconds(3));
    await using var scope = scopes.CreateAsyncScope();
    var ctx = scope.ServiceProvider.GetRequiredService<MeetDbContext>();
    try { _ = await ctx.Database.SqlQueryRaw<int>("SELECT count(*) AS \"Value\" FROM sqlite_master").SingleAsync(cts.Token); }
    catch (SqliteException e) { return Unhealthy($"sqlite {e.SqliteErrorCode}"); }   // wrong key: SQLITE_NOTADB (26)
    catch (OperationCanceledException) when (!ct.IsCancellationRequested) { return Unhealthy("timeout"); }
    return Healthy();   // Results.Text("ok"); Unhealthy → Results.Text("unavailable", statusCode: 503)
}
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `ServiceRegistration.AddMeetServices` — every later web PRP adds its registrations here, nowhere else |
| Options | `Meet:Web` → `WebOptions`, `ValidateOnStart`; `Meet:Dev:UseFakes` read directly (Contract gap 3) |
| Pipeline | 07 inserts `UseAuthentication`/`UseAuthorization` after `UseRouting`; 09 adds the peer listener in `KestrelSetup` and its filters; 10/11 map `/bbb/*` with `AllowAnonymous()` |
| Razor | `_Layout` sections: `Banner`, `Scripts`; `ViewData["Title"]`, `ViewData["Nav"]`, `ViewData["MainClass"]` (`shell-main--form`, `shell-main--admin`) |
| JS | Pages load their own `wwwroot/js/<page>.js` in `@section Scripts`, using `window.Meet.*` |
| Static files | `/branding/meet-logo.png`, `/branding/meet-logo-dark.png` (X-18) referenced by `Meet:Bbb:LogoUrl` / `DarkLogoUrl` (05) |
| Container | 21's compose healthcheck: `["CMD", "dotnet", "/app/Meet.Web.dll", "--healthcheck"]`, interval 30 s |

## 6. Validation loop

Conforms to PRP 01 (naming `Method_Condition_Expectation`, hand-written fakes, `[Trait("Category","Integration")]`
for anything that starts the host or opens a real SQLite file, encrypted `TempDatabase`, `HtmlAssert`, `SourceScanner`).

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `WebOptionsValidator_BadProxyAddress_Fails` | Meet.Web.Tests | message names `Meet:Web:KnownProxies` | X-17 |
| `WebOptionsValidator_ProductionWithoutProxies_Fails` | Meet.Web.Tests | Production + empty list → failure; Development → ok | X-17 |
| `Program_WrongDatabaseKey_FailsToStart` (Integration) | Meet.Web.Tests | factory over a `TempDatabase` with a wrong key file → `CreateClient` throws (`DatabaseEncryptionException` inner) | *Doc › Database encryption* |
| `Program_PlaintextDatabase_FailsToStart` (Integration) | Meet.Web.Tests | plain SQLite file → start throws | D-110 |
| `Program_UseFakesInProduction_FailsToStart` (Integration) | Meet.Web.Tests | `Production` + `Meet:Dev:UseFakes=true` → `InvalidOperationException` naming the key | § 8 Q-5 |
| `Program_UseFakesInDevelopment_StartsHealthy` (Integration) | Meet.Web.Tests | Development + fakes + temp dev database → `/healthz` 200 | — |
| `DevDirectoryService_ExpiredUser_ReturnsPasswordExpired` | Meet.Web.Tests | dev user with `Expired` → `SignInFailure.PasswordExpired` | — |
| `Healthz_GoodDatabase_Returns200` (Integration) | Meet.Web.Tests | 200, body `ok`, anonymous | X-16 |
| `Healthz_DatabaseReplacedByFileWithOtherKey_Returns503` (Integration) | Meet.Web.Tests | after `ClearPool` + file swap (G4) → 503 | X-16, G3 |
| `Healthz_DatabaseFileMissing_Returns503AndDoesNotCreateIt` (Integration) | Meet.Web.Tests | 503; `File.Exists` still false | G3 |
| `Healthz_BbbAndDirectoryDown_StillReturns200` (Integration) | Meet.Web.Tests | `FakeBbbServer` and `FakeDirectory` unavailable → 200; no call recorded on either fake | X-16 |
| `HealthCheckCommand_200_ReturnsZero` | Meet.Web.Tests | stub handler | X-16 |
| `HealthCheckCommand_503_ReturnsOne` | Meet.Web.Tests | stub handler | X-16 |
| `HealthCheckCommand_Timeout_ReturnsOne` | Meet.Web.Tests | handler that never answers, 100 ms timeout | G17 |
| `SecurityHeaders_EveryResponseKind_HasAllHeaders` (Integration, theory) | Meet.Web.Tests | `/healthz`, `/css/site.css`, `/branding/meet-logo.png`, `/error/404`, an unknown path (404), a page that throws (500 via a test endpoint) → CSP, `nosniff`, `same-origin` present exactly once | contracts § 3.13 |
| `Csp_Directives_NoUnsafeInlineOrEval` | Meet.Web.Tests | `BuildContentSecurityPolicy` has no `unsafe-`, no `data:`, no `*` | U-14.3 |
| `Csp_FormAction_ListsSelfAndEveryBbbHost` | Meet.Web.Tests | sites x, y → `form-action 'self' https://x.bbb.internal https://y.bbb.internal` | G1 |
| `ForwardedHeaders_UnknownProxy_KeepsRemoteAddress` | Meet.Web.Tests | `ForwardedHeadersMiddleware` built from `ForwardedHeadersSetup.Configure`; remote 10.9.9.9 + `X-Forwarded-For: 1.2.3.4` → remote stays 10.9.9.9 | X-17 |
| `ForwardedHeaders_KnownProxy_UsesForwardedForAndProto` | Meet.Web.Tests | remote = configured gateway → 1.2.3.4, `IsHttps` true | X-17 |
| `ForwardedHeaders_Loopback_IsNotTrustedByDefault` | Meet.Web.Tests | remote 127.0.0.1, empty list → header ignored | G6 |
| `ForwardedHeaders_PeerListenerRequest_IsIgnored` | Meet.Web.Tests | request carries an `ITlsConnectionFeature` (as on the peer listener), from the gateway → header ignored; the same request without the feature → header applied | G6, G6a |
| `KestrelSetup_IsPeerRequest_UsesTlsFeatureNotPort` | Meet.Web.Tests | `LocalPort = 8443` without the feature → false; any port with the feature → true | G6a |
| `NotFound_UnknownPath_RendersPlainPageWith404` (Integration) | Meet.Web.Tests | 404, `<h1>Page not found</h1>`, title `Meet – Page not found`, `HtmlAssert` | U-2.2 |
| `Error_UnhandledException_HidesExceptionText` (Integration) | Meet.Web.Tests | 500; body has no exception type, message or stack | U-11.2.1 |
| `NotFound_InternalPath_NotReExecuted` (Integration) | Meet.Web.Tests | `/internal/x` on the user listener → empty-body 404, no HTML (G10) | P-4.4 |
| `ShellSample_Render_PassesHtmlAssert` (Integration) | Meet.Web.Tests | one `<h1>`, `<html lang="en">`, header/nav/main landmarks, exactly one `aria-current="page"` in Main nav, labels, unique ids, button types, no `style=`, no inline script, no external URL | A-1, A-7, U-15.1 |
| `Shell_NonAdmin_HasNoAdminNavItem` (Integration) | Meet.Web.Tests | principal without Admin role → no Admin link | W-2, U-14.4 |
| `Shell_AccountMenu_HasNameInitialsAndHomeSite` (Integration) | Meet.Web.Tests | summary `aria-label="Account menu for Sam Lee"`, avatar `SL`, `slee · signed in at site Y`, Sign out is a POST form with antiforgery input | U-4, U-4.2 |
| `Shell_ChangePasswordLink_OpensDialogHost` (Integration) | Meet.Web.Tests | link `href="/account/changepassword"` with `data-dialog-open="change-password-dialog"`; the `<dialog>` exists with `data-dialog-src` | U-4.1 |
| `Shell_Noscript_ShowsBanner` (Integration) | Meet.Web.Tests | `<noscript>` contains "Meet needs JavaScript turned on." | U Q-19 |
| `Routes_GeneratedLinks_AreLowercase` (Integration) | Meet.Web.Tests | `LinkGenerator` for `/Error` → `/error/404` | X-4 |
| `Antiforgery_PostWithoutToken_Returns400` (Integration) | Meet.Web.Tests | POST to a page handler without token → 400 | W-5 |
| `Antiforgery_HeaderToken_IsAccepted` (Integration) | Meet.Web.Tests | token in `RequestVerificationToken` header → handler runs | U-14.3(4) |
| `SiteCss_HexOutsideRoot_None` | Meet.Web.Tests | `SourceScanner`: `#[0-9a-fA-F]{3,8}\b` and `rgba?\(` only inside the first `:root { … }` block | U-5, U-15.1 |
| `SiteCss_EveryU5Token_IsDefined` | Meet.Web.Tests | all 41 tokens of the U-5.1 table (colours, overlay, three shadows) and the 14-step `--meet-space-*` scale exist on `:root` | U-5 |
| `SiteCss_BarFillClasses_Cover0To100In5Steps` | Meet.Web.Tests | 21 classes | U-14.1 |
| `Views_StyleAttribute_None` | Meet.Web.Tests | no `style=` in `src/Meet.Web/Pages/**/*.cshtml` | G11 |
| `Views_InlineScript_None` | Meet.Web.Tests | every `<script` has `src=`; no `on[a-z]+=` attribute | U-14.3(2) |
| `Assets_ExternalUrl_None` | Meet.Web.Tests | no `http://` / `https://` in `wwwroot/**/*.{css,js}` or `Pages/**/*.cshtml` | air gap |
| `Scripts_NoEvalOrStyleAttribute` | Meet.Web.Tests | `wwwroot/js/*.js` contain no `eval(`, `new Function`, `setAttribute("style"`, `.style.` | G11 |
| `Icons_EveryPartial_IsAriaHiddenAndCurrentColor` | Meet.Web.Tests | each `Icons/_*.cshtml` has `aria-hidden="true"` and no hex | A-6 |
| `Branding_LogoFiles_ServedAsPng` (Integration) | Meet.Web.Tests | both paths 200 `image/png`, anonymous | X-18 |
| `Logging_HostingDiagnostics_IsWarningOrAbove` | Meet.Web.Tests | `appsettings.json` levels for the four categories of G2 ≥ Warning | G2 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation: `dotnet run --project src/Meet.Web` (Development, fakes):
- [ ] `http://localhost:8080/healthz` → `ok`; `/error/404` renders the 404 page with the shell's look.
- [ ] Browser devtools: no CSP violation in the console on every page that exists; no request leaves `localhost`.
- [ ] Keyboard only: Tab reaches brand, nav, account menu; Enter opens the menu; Escape closes it and focus returns
      to the summary; a click outside closes it (U-4.3); focus ring visible on every control (U-5.6).
- [ ] 320 CSS px wide and 200 % zoom: no sideways page scroll (A-13); reduced motion stops the spinner (U-5.7).
- [ ] Stop the app, corrupt the dev key file, start: the process exits non-zero with a message naming the database
      path (not the key).

Lab (after PRP 21 builds the image; Y first, then X):
```bash
ssh <lab-vm-y> 'docker inspect --format "{{.State.Health.Status}}" meet'          # healthy
ssh <lab-vm-y> 'docker exec meet dotnet /app/Meet.Web.dll --healthcheck; echo $?'   # 0
```
- [ ] `TP-W06-1` passes; `TP-W06-2` (CSP allows the Join redirect in Chrome, Edge and Firefox) passes once PRP 13 exists.

## 7. Anti-patterns

- Don't add `unsafe-inline`, `unsafe-eval`, a nonce or a hash to the CSP to make something work; move it to a file.
- Don't use `UseDeveloperExceptionPage`, `UseHsts` or `UseHttpsRedirection`.
- Don't trust forwarded headers from anything but `Meet:Web:KnownProxies`, and never on the peer listener.
- Don't use `Database.CanConnectAsync()` for health, and never let `/healthz` call BBB, AD or the peer.
- Don't put a hex colour outside `:root`, a `style=` attribute, an inline `<script>`, an `on*=` attribute or an
  external URL anywhere in `Pages/` or `wwwroot/`.
- Don't let the poller swap anything but server-rendered partials of Meet's own response, and never make a refreshed
  region `aria-live`.
- Don't register a concrete implementation outside `Composition/` (and `Development/` for the dev fakes).
- Don't put a real name, real password or production value in `appsettings.Development.json`.
- Don't create a type another PRP owns (`MeetClaims`, `MeetPolicies` are 07's; the peer listener is 09's).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Dark mode (U Q-20) | no | None. Light theme only; no `prefers-color-scheme` rules | you |
| 2 | Footer with helpdesk/accessibility links; admin maintenance banner (U Q-17, W Q-19) | no | No footer; keep the empty `Banner` section slot above `<main>` content | you |
| 3 | Logo artwork (B OQ-19) | no | Placeholder PNGs labelled "PLACEHOLDER", ~200×50, light and dark; replaced by a file swap, no code change | you |
| 4 | Behaviour without JavaScript (U Q-19) | no | `<noscript>` banner; forms that post still work; dialogs and live updates need script | you |
| 5 | Dev peer: how does a developer see a second site locally? | no | No peers in `appsettings.Development.json`; a two-site run uses PRP 09's `PeerPairFixture` or the lab | PRP 09 |
| 6 | `Cache-Control` for signed-in pages (not in the doc) | no | Framework default (no explicit header); revisit if security asks for `no-store` | security |
| 7 | Console log format | no | JSON console formatter (Docker `local` driver, D-65); no file logs in the container | you |

## Contract gaps raised by this PRP

1. **CSP `form-action` (G1).** Resolved by contracts X-20: § 3.13 now lists `form-action 'self'` plus
   `https://<BbbHost>` of every site in `ISiteDirectory.All`, because browsers enforce `form-action` on the redirect
   that follows a form POST (Join: POST → 302 to `https://<site>.bbb.internal/…`, W-66, U-12.6).
2. **Header `X-Meet-Fetch`.** The poller, the dialog loader and the fetch POST helper mark script requests with
   `X-Meet-Fetch: 1` so the cookie handler (07) answers 401 instead of 302 (U-13.4) and handlers can return
   partials or JSON. It is a cross-PRP convention (06, 07, 13–17): add to § 3.13 as
   `FetchRequest` (`Meet.Web.Infrastructure`, internal, owner 06).
3. **Config key `Meet:Dev:UseFakes`** and **`Meet:Dev:Users:n:*`** (owner 06, Development only) are not in § 7.
   Add them with the note "refused outside Development". Also **`Meet:Web:UserPort`** (default 8080, owner 06), so
   PRP 09's `PeerPairFixture` can run two hosts in one process. (Applied to contracts § 7.)
4. **Dev fakes** `Meet.Web.Development.DevelopmentServices`, `DevDirectoryService`, `DevBbbApiClient`,
   `DevBbbEndpoints` (internal, owner 06) are not in § 3.13. CLAUDE.md promises a local run "with the fake
   directory, fake BBB", but `Meet.Testing` cannot be referenced from `src` (it references `Meet.Web` for
   `WebApplicationFactory<Program>`), so the dev fakes must live in `src`. Add the rows.
5. **Shared internal web helpers** `PageTitle`, `StatusMessage`, `NoticeModel`/`NoticeKind`, `StatusPillModel`
   (internal, owner 06; used by 07, 13–17) — add to § 3.13 so later PRPs extend instead of re-creating.
6. **`/error/{code}` route** (owner 06, anonymous) is not in § 9.
7. **Zero peers.** `appsettings.Development.json` configures no peers. `MeetOptions` validation (02) and PRP 09
   (peer listener, `PeerTlsOptions` "files readable") must accept an empty `Meet:Peers` in Development, or 09 must
   provide a dev peer. Resolved: 02 accepts no peers (`MeetOptionsValidator_NoPeers_Succeeds`); 09 skips the peer
   listener and the certificate-file checks when `Meet:Peers` is empty, and writes test PEMs into this factory
   (09 tasks 1, 9, 12).

## Deviations

Filled while building.
