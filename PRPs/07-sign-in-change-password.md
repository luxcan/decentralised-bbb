---
id: 07-sign-in-change-password
title: Sign in, sign out, change password, roles
status: ready
depends_on: [03-data-encrypted-sqlite, 04-directory-ldaps, 06-web-shell-design-system]
group: 4
milestone: v1
confidence: 7/10
---

# PRP 07 — Sign in, sign out, change password, roles

> **03** — `IUserStore.UpsertSignInAsync` (W-25), `IAuditLog.WriteAsync`, the `DataProtectionKeys` table (auth and
> `meet_pwchange` cookies survive restarts), `TempDatabase`.
> **04** — `IDirectoryService.SignInAsync` / `ChangePasswordAsync`, `SignInResult`, `SignInFailure`,
> `PasswordChangeResult`, `UsernameNormaliser`, `FakeDirectory`.
> **06** — host, pipeline slot for authentication, `_Layout` / `_BareLayout`, account menu, change-password dialog
> host (`data-dialog-src`), `site.js` (`Meet.postForm`, dialogs), `FetchRequest` (`X-Meet-Fetch`), `StatusMessage`,
> `PageTitle`, `NoticeModel`, `MeetWebApplicationFactory`.

## 1. Goal

A user opens `https://meet.bbb.internal/`, is sent to **Sign in** (canvas `Main.dc.html`), signs in with a System O
username and password checked over LDAPS by PRP 04, and lands on Rooms with an encrypted, `HttpOnly`, `Secure`,
`SameSite=Strict` cookie that holds their object GUID, username, display name, roles, home site and sign-in time
and expires 8 hours later whatever they do. Failures show one plain message, are rate-limited per username and per
address, and are audit-logged without the password. An expired password opens **Change password** on a bare page;
the account menu opens the same form as a dialog over the current page. A successful change signs the user out
and shows "Password changed. Sign in with your new password." Sign out is a POST. Admin-only pages answer 404 to
others and every page redirects to Sign in when signed out. `MeetWebApplicationFactory.SignInAsAsync` lets every
later page test sign in through the real form.

**Definition of done**
- [ ] `MeetClaims`, `MeetPolicies` (`Meet.Web.Security`) and `AuthOptions` (`Meet.Core.Options`) exist as in
      `contracts.md` § 3.11/§ 3.13, one public type per file.
- [ ] Routes `/account/signin`, `/account/signout` (POST only), `/account/changepassword` (+ `?expired=1`, handler
      `Form`) work as § 5 describes (contracts § 9).
- [ ] Every canvas state is rendered from real behaviour: `Main` `showError`, `passwordChanged`; `ChangePassword`
      `expired`, `error` = Wrong current password / Passwords don't match / Policy (one test each).
- [ ] Every `SignInFailure` and `PasswordChangeResult` value maps to the text and audit detail of § 5.
- [ ] Rate limits of W-26 and W-35 hold (`SignIn_EleventhFailureForUser_ShowsTooManyTries` and the per-address and
      change-password cases).
- [ ] The expired-password flow passes end to end (`ExpiredFlow_SignInChangeSignIn_Succeeds`).
- [ ] No audit row, log line or rendered page contains a password (`Audit_AllRows_NeverContainPassword`).
- [ ] `MeetWebApplicationFactory.SignInAsAsync(user, roles)` exists and is used by this PRP's tests.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 lab sign-ins ticked, or listed under *Deviations* as "needs the lab".

## 2. Why

- Every flow starts with a System O sign-in (W-16); roles from AD groups decide what the shell shows (W-10–W-15).
  The expired-password path is the only way a user with an expired System O password can use Meet at all
  (*Doc › User flows › 1. Sign in*, step 3; *› 7. Change password*).
- Unblocks **13–17** (signed-in user, policies, `SignInAsAsync` in tests), **09/12/15/16** (the acting user's GUID
  comes from `MeetClaims`), **22** (lab proof of the expired-password change, W-32).
- First demoable milestone (README "After 07").
- Design: *Doc › Web App › Signing in with System O's AD*; *› User flows › 1* and *› 7*; *› Security architecture ›
  Application (web app)*; canvas `Main.dc.html`, `ChangePassword.dc.html`; rules W-10–W-16, W-20–W-28, W-30–W-36,
  W-A01–W-A04, W-T01–W-T05, W-T20–W-T27, X-15, U-3.5, U-4, U-9.6, U-11.

## 3. Scope

**In scope**
- Cookie authentication, `MeetClaims`, `MeetPolicies`, the fallback "signed in" policy, 401-for-fetch and
  404-for-forbidden behaviour.
- `Pages/Account/SignIn`, `SignOut`, `ChangePassword` (+ handler `Form`), `Shared/_ChangePasswordForm.cshtml`,
  `wwwroot/js/change-password.js`.
- `AuthOptions` (`Meet:Auth:*`), the three attempt limiters, audit events W-A01–W-A04, `IUserStore` upsert.
- The `meet_pwchange` cookie (X-15).
- `_Layout` changes: account menu and Admin nav from `MeetClaims` (06 left them unrendered until now).
- `MeetWebApplicationFactory.SignInAsAsync`.

**Explicitly out of scope** (owner)
- LDAPS bind, group reads, AD sub-code parsing, `UsernameNormaliser`, `ChangePasswordAsync` over the service account
  (W-32) — **PRP 04**. This PRP only maps their results.
- The Rooms page that sign-in redirects to — **PRP 13** (until then `/` is whatever 00/06 left; tests assert the
  redirect target, not its content).
- Admin pages (they only apply `MeetPolicies.Admin`) — **PRP 16, 17**. New meeting's `Organiser` policy use — **14**.
- The peer side's own role decision (W-17, P-3.2) — **PRP 09/12**. Audit storage and retention — **PRP 03**.
- Forgotten-password reset — never in the app (W-36).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Confirm the sign-in method (LDAPS form vs AD FS) (W Q-1) | you | Builds the LDAPS form (the recommended default) |
| Name the AD groups for admin and organiser (W Q-2) | you | Uses `Meet:Directory:AdminGroupDn`/`OrganiserGroupDn` from config (04) |
| Lab AD DC with test users (normal, admin, organiser, expired) and both groups | infra | Unit and integration tests run on `FakeDirectory`; Level 3 lab sign-ins wait |
| System O accounts, password policy, lockout threshold, helpdesk resets | System O AD team (via you) | Texts name the helpdesk without contact details |
| Proxy bypass for `meet.bbb.internal` on laptops | XA, YA, ZA | If browsers go through a shared web proxy, every user shares one client address and the per-address limit (30) applies to all of them; recorded as a risk |
| Session lifetime decision (W Q-5) | you / security | 8 h absolute (default) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Sign-in, sessions, roles | `web-app-spec.md` W-10–W-17, W-20–W-28 |
| Change password | W-30–W-36; texts W-T01–W-T05, W-T20–W-T27; audit W-A01–W-A04 |
| Cookie for expired passwords | `contracts.md` X-15 |
| Types, keys, routes | `contracts.md` § 3.6 (directory port), § 3.11 (`AuthOptions`), § 3.13 (`MeetClaims`, `MeetPolicies`), § 3.14 (`SignInAsAsync`), § 4.3, § 7 (`Meet:Auth:*`), § 9 (routes, "404 for Manage and Admin, redirect when signed out") |
| Layout and dialogs | `ui-conventions.md` U-2.2, U-3.5, U-4, U-9.1, U-9.2, U-9.6, U-11.1, U-11.2, U-12.6, U-13.4, U-15; C-4 (Sign out and submit are buttons), C-6 |
| Design doc | `docs/architecture.html` › Web App › "Signing in with System O's AD"; › "User accounts live in System O's AD, not the laptops' ADs"; › "User flows" › "1. Sign in", "7. Change password"; › Architecture › "Security architecture" › "Application (web app)" |
| Canvas | `design/meet-canvas/Main.dc.html` (tweaks `showError`, `passwordChanged`); `ChangePassword.dc.html` (tweaks `expired`, `error`: None / Wrong current password / Passwords don't match / Policy); `Home.dc.html` (account menu) |
| Advisory | `docs/greenlight-comparison.md` § 1 rows "Sign-in" (fixed lifetime, no remember-me) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` | Names, signatures, keys |
| `PRPs/06-web-shell-design-system.md` § 5 | Pipeline order, `site.js` API, `FetchRequest`, `StatusMessage`, layouts, factory |
| `src/Meet.Core/Directory/*`, `src/Meet.Directory/UsernameNormaliser.cs` (02/04) | Exact result types and normaliser API |
| `src/Meet.Core/Security/SlidingWindowAttemptLimiter.cs`, `IAttemptLimiter.cs`, `AttemptCheck.cs` (02) | Constructor and semantics (count, window, block) |
| `src/Meet.Core/Text/UiText.cs`, `Audit/*` (02) | Text producers for W-T01…W-T27 and W-A details; `AuditEntry` |
| `tests/Meet.Testing/Fakes/FakeDirectory.cs` (04) | Users, expired/locked flags, call recording |
| `src/Meet.Web/Pages/Shared/_Layout.cshtml`, `_BareLayout.cshtml`, `wwwroot/js/site.js` (06) | What you extend |

### Library / API notes (pinned in `Directory.Packages.props`)
- **ASP.NET Core 10.0.x**: `AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme).AddCookie(…)`;
  `CookieAuthenticationOptions` (`Cookie`, `ExpireTimeSpan`, `SlidingExpiration`, `LoginPath`, `Events.OnRedirectToLogin`,
  `Events.OnRedirectToAccessDenied`), `AuthenticationSchemeOptions.TimeProvider`; `HttpContext.SignInAsync(principal,
  new AuthenticationProperties { IsPersistent = false, IssuedUtc, ExpiresUtc, AllowRefresh = false })`;
  `AddAuthorizationBuilder().SetFallbackPolicy(...).AddPolicy(...)`; `[AllowAnonymous]`, `[Authorize(Policy=…)]`.
- **Data Protection 10.0.x**: `IDataProtectionProvider.CreateProtector("Meet.PasswordChange.v1")` — `Protect`/`Unprotect`
  of a small payload; expiry checked with the injected `TimeProvider` (not `ToTimeLimitedDataProtector`, gotcha G4).
- **Keyed services** (Microsoft.Extensions.DependencyInjection 10.0.x): `AddKeyedSingleton<IAttemptLimiter>(key, …)`,
  `[FromKeyedServices(key)]`.
- **TempData** (`CookieTempDataProvider`, configured by 06) for the W-T05 status after redirect.
- Tests: `Microsoft.AspNetCore.Mvc.Testing 10.0.x`, `FakeTimeProvider`, `AngleSharp 1.x` via `HtmlAssert`.

### Known gotchas
```
# CRITICAL G1 — 302 to the sign-in page breaks fetch. fetch() follows redirects and the poller would swap the
#   sign-in page into Live now. OnRedirectToLogin returns 401 when FetchRequest.IsFetch(request) (header
#   X-Meet-Fetch: 1, set by site.js), else 302 to /account/signin. .NET 10's "no redirect for API endpoints"
#   applies only to endpoints with IApiEndpointMetadata (controllers/minimal APIs), never to Razor Pages handlers,
#   so do not rely on it.
# CRITICAL G2 — Absolute 8 h needs SlidingExpiration = false AND a fixed ExpiresUtc AND AllowRefresh = false at
#   sign-in. With sliding on (the default) every request inside the second half of the window renews the ticket.
# G3 — FakeTimeProvider and cookies. The cookie handler reads its clock from AuthenticationSchemeOptions.TimeProvider.
#   Set it explicitly from DI (AddOptions<CookieAuthenticationOptions>(scheme).Configure<TimeProvider>((o, t) =>
#   o.TimeProvider = t)) so the 8 h test can advance FakeTimeProvider.
# G4 — ITimeLimitedDataProtector reads the system clock, so a 10-minute expiry cannot be tested with FakeTimeProvider.
#   Put the expiry inside the protected payload ("username\nexpiresUtcTicks") and compare with TimeProvider; the
#   cookie's Max-Age (600 s) is only a browser hint.
# G5 — Fallback policy. SetFallbackPolicy(RequireAuthenticatedUser) protects every endpoint without metadata —
#   including /healthz (06, already AllowAnonymous), the /error pages (06, AllowAnonymous), /bbb/* (10/11 must call
#   AllowAnonymous()) and /internal/* (09 authenticates by certificate and must mark its endpoints AllowAnonymous or
#   use its own scheme). Static files are served before UseAuthorization and are unaffected. State this in the
#   pipeline comment so 09–11 see it.
# G6 — Forbidden → 404. OnRedirectToAccessDenied sets 404 with an empty body; 06's status-code pages then render
#   the plain 404 page (contracts § 9, W-90, W §12). Never 403 (U-2.1 is read as 404).
# G7 — The per-address key is HttpContext.Connection.RemoteIpAddress AFTER 06's forwarded headers. Without
#   Meet:Web:KnownProxies every request has the Docker gateway address and 30 failures lock out the whole site.
#   A missing RemoteIpAddress (TestServer) uses the key "unknown".
# G8 — Cookie names. "meet_auth" (auth), "meet_pwchange" (X-15), "meet_af" (antiforgery, 06), "meet_tmp" (TempData,
#   06). All HttpOnly, Secure (CookieSecurePolicy.Always), SameSite=Strict. x.bbb.internal and meet.bbb.internal are
#   the same site (registrable domain bbb.internal), so a Strict cookie is still sent when BBB's logoutURL brings the
#   user back (W-66). On the workstation, browsers accept Secure cookies on http://localhost.
# G9 — Passwords and model binding. Never put a password property in a type that is logged, serialised to TempData,
#   or echoed: Razor's <input type="password" asp-for> never renders a value — keep it that way (U-12.6). Clear the
#   bound password properties (assign null) before returning Page() is not needed for rendering but avoid holding
#   them in any field that outlives the request (W-22).
# G10 — The status after a password change shows INSIDE the sign-in card (canvas Main). The page body renders before
#   the layout, so the SignIn page reads StatusMessage itself; 06's layout-level _StatusMessage then finds nothing
#   and renders nothing. Do not render it twice.
# G11 — Razor Pages GET with no OnGet still renders the page. SignOut.cshtml.cs defines OnGet() returning 405 with
#   "Allow: POST" so sign-out is never a GET (U-4.2, C-4).
# G12 — AD's expired/must-change sub-codes (532, 773) are returned only with the right password, so they are not
#   "failures" for the rate limiter. Count InvalidCredentials and Locked only. DirectoryUnavailable counts for
#   nothing (an AD outage must not lock users out of Meet afterwards).
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// USED (contracts § 4.3, PRP 04)
Task<SignInResult> SignInAsync(string username, string password, CancellationToken cancellationToken);
Task<PasswordChangeResult> ChangePasswordAsync(string username, string currentPassword, string newPassword,
    bool expired, CancellationToken cancellationToken);
// SignInResult = Succeeded(UserRef User, UserRoles Roles) | Failed(SignInFailure Failure)
// SignInFailure = InvalidCredentials | Locked | PasswordExpired | MustChangePassword | DirectoryUnavailable
// PasswordChangeResult = Changed | WrongCurrentPassword | PolicyRejected | Locked | DirectoryUnavailable | OtherError
Task UpsertSignInAsync(UserRef user, DateTime utc, CancellationToken cancellationToken);          // IUserStore (03)
Task WriteAsync(AuditEntry entry, CancellationToken cancellationToken);                          // IAuditLog (03)
// IAttemptLimiter: AttemptCheck Check(string key); void RecordFailure(string key); void Reset(string key)  (02)

// CREATED (contracts § 3.11) — src/Meet.Core/Options/AuthOptions.cs
namespace Meet.Core.Options;
public sealed class AuthOptions
{
    public const string SectionName = "Meet:Auth";
    public int SessionHours { get; set; } = 8;                      // W-27, W Q-5
    public int SignInFailuresPerUser { get; set; } = 10;            // W-26
    public int SignInFailuresPerAddress { get; set; } = 30;         // W-26
    public int WindowMinutes { get; set; } = 15;                    // W-26, W-35
    public int ChangePasswordAttemptsPerUser { get; set; } = 5;     // W-35
}

// CREATED (contracts § 3.13) — src/Meet.Web/Security/MeetClaims.cs
namespace Meet.Web.Security;
public static class MeetClaims
{
    public const string ObjectGuid = "meet:oid";
    public const string Username = "meet:username";
    public const string HomeSite = "meet:home";
    public const string SignedInUtc = "meet:signedin";            // ISO-8601 "O"
    // display name = ClaimTypes.Name; roles = ClaimTypes.Role with values "Admin" / "Organiser"
    public const string AdminRole = "Admin";
    public const string OrganiserRole = "Organiser";
    public static ClaimsPrincipal ToPrincipal(SignedInUser user, string authenticationType);
    public static SignedInUser FromPrincipal(ClaimsPrincipal principal);   // throws InvalidOperationException if not signed in or a claim is missing
}

// CREATED (contracts § 3.13) — src/Meet.Web/Security/MeetPolicies.cs
public static class MeetPolicies
{
    public const string Admin = "Admin";           // role claim Admin (W-13)
    public const string Organiser = "Organiser";   // role claim Organiser; Admin does NOT imply it (W-11, W Q-3)
    public static AuthorizationBuilder AddMeetPolicies(this AuthorizationBuilder builder);
        // fallback = RequireAuthenticatedUser; Admin; Organiser
}

// EXTENDED (contracts § 3.14) — tests/Meet.Testing/Web/MeetWebApplicationFactory.cs
public Task<HttpClient> SignInAsAsync(UserRef user, UserRoles roles);   // adds the user to FakeDirectory with a
    // generated password, GETs /account/signin, POSTs the real form with the antiforgery token, asserts 302 to "/",
    // returns the browser client holding the auth cookie
public Task<string> ReadAntiforgeryTokenAsync(HttpClient client, string path);   // used by every later page test
```

Internal to `Meet.Web` (listed in Contract gaps): `Meet.Web.Security.PasswordChangeTicket` (protect/unprotect the
`meet_pwchange` payload), `Meet.Web.Security.AttemptLimiterKeys` (the three keyed-service keys),
`Meet.Web.Pages.Account.ChangePasswordFormModel` (view model of `_ChangePasswordForm`).

### Text and audit mapping (the single table every test checks)

| Situation | User sees (role) | Audit | Limiter |
| --- | --- | --- | --- |
| Sign-in succeeded | redirect `/` | W-A01 `Signed in` | reset user key |
| `InvalidCredentials` (unknown, wrong, disabled) | W-T01 (`alert`) | W-A02 `UiText.AuditSignInCause(SignInAuditCause.WrongPassword)` (`Wrong password`, PRP 04 § 5) | record user + address |
| `Locked` | W-T04 (`alert`) | W-A02 `UiText.AuditSignInCause(SignInAuditCause.AccountLocked)` | record user + address |
| `PasswordExpired` / `MustChangePassword` | 302 `/account/changepassword?expired=1` + `meet_pwchange` | W-A02 `UiText.AuditSignInCause(SignInAuditCause.PasswordExpired)` for both | none (G12) |
| `DirectoryUnavailable` | proposed W-T06 (`alert`, § 8 Q-4) | W-A02 `Directory unavailable` | none |
| Blocked before calling AD (user or address) | W-T03 (`alert`) | W-A02 `UiText.AuditSignInCause(SignInAuditCause.TooManyAttempts)` | — (AD not called) |
| Blank or over-long username/password (> 256 chars) | W-T01 | none | none (AD not called) |
| Change: new ≠ confirm | W-T25 (`alert`) | none (§ 8 Q-6) | none (AD not called) |
| Change: `Changed` | sign out, redirect sign-in, W-T05 (`status`) | W-A03 `Own System O password` | reset |
| Change: `WrongCurrentPassword` | W-T24 | W-A04 `Wrong current password` | record |
| Change: `PolicyRejected` | W-T26 | W-A04 `Policy` | record |
| Change: `Locked` | W-T04 | W-A04 `Account locked` | record |
| Change: `DirectoryUnavailable` / `OtherError` | W-T27 | W-A04 `Directory unavailable` / `Other error` | none |
| Change: blocked before calling AD | W-T03 | W-A04 `Too many attempts` | — |

Every text comes from `UiText` (X-9); every detail text from `UiText`'s W-A detail members (add the missing ones
with their W-A id in a comment, contracts § 3.10). The audit `Site` is `ISiteDirectory.Home.Id`; the actor is the
signed-in `UserRef`, or for a failed sign-in / an expired change the normalised username (§ Contract gap 2).

### Task list — in order
1. **CREATE** `src/Meet.Core/Options/AuthOptions.cs` (above) and `src/Meet.Web/Composition/AuthOptionsValidator.cs`
   (internal `IValidateOptions<AuthOptions>`): `SessionHours` 1–24, counts 1–1000, `WindowMinutes` 1–1440.
   Defaults also in `appsettings.json` (06 task 3 list).
2. **CREATE** `src/Meet.Web/Security/MeetClaims.cs`, `MeetPolicies.cs` (above). `ToPrincipal` writes object GUID
   as lowercase `D` (C-7), roles one claim each, home site id, signed-in time `ToString("O")` UTC.
3. **CREATE** `src/Meet.Web/Security/AttemptLimiterKeys.cs` (internal consts `SignInUser`, `SignInAddress`,
   `ChangePasswordUser`) and `PasswordChangeTicket.cs` (internal sealed; `string Issue(string username)` →
   protected `username + "\n" + (now + 10 min).Ticks`; `string? Read(string? cookieValue)` → username or null when
   missing, tampered (`CryptographicException`) or expired by `TimeProvider`).
4. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` — authentication and authorization:
   ```csharp
   services.AddOptions<AuthOptions>().Bind(configuration.GetSection(AuthOptions.SectionName)).ValidateOnStart();
   services.AddSingleton<IValidateOptions<AuthOptions>, AuthOptionsValidator>();
   services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme).AddCookie(o =>
   {
       o.Cookie.Name = "meet_auth"; o.Cookie.HttpOnly = true;
       o.Cookie.SecurePolicy = CookieSecurePolicy.Always; o.Cookie.SameSite = SameSiteMode.Strict;
       o.SlidingExpiration = false;                                                    // G2
       o.LoginPath = "/account/signin"; o.LogoutPath = "/account/signout";
       o.ReturnUrlParameter = "unused";                                                // § 8 Q-2: always land on Rooms
       o.Events.OnRedirectToLogin = c =>
       {
           if (FetchRequest.IsFetch(c.Request)) { c.Response.StatusCode = 401; return Task.CompletedTask; }  // G1
           c.Response.Redirect("/account/signin"); return Task.CompletedTask;
       };
       o.Events.OnRedirectToAccessDenied = c => { c.Response.StatusCode = 404; return Task.CompletedTask; };  // G6
   });
   services.AddOptions<CookieAuthenticationOptions>(CookieAuthenticationDefaults.AuthenticationScheme)
       .Configure<TimeProvider, IOptions<AuthOptions>>((o, time, auth) =>
       { o.TimeProvider = time; o.ExpireTimeSpan = TimeSpan.FromHours(auth.Value.SessionHours); });       // G3
   services.AddAuthorizationBuilder().AddMeetPolicies();
   services.AddKeyedSingleton<IAttemptLimiter>(AttemptLimiterKeys.SignInUser, (sp, _) => /* 02's ctor */
       new SlidingWindowAttemptLimiter(auth.SignInFailuresPerUser, window, window, sp.GetRequiredService<TimeProvider>()));
   // same for SignInAddress (SignInFailuresPerAddress) and ChangePasswordUser (ChangePasswordAttemptsPerUser)
   services.AddSingleton<PasswordChangeTicket>();
   ```
   (Use 02's real constructor; if its parameter order differs, follow 02. Block duration = window, § 8 Q-3.)
5. **MODIFY** `src/Meet.Web/Program.cs` — after `app.UseRouting();` add `app.UseAuthentication();
   app.UseAuthorization();` with the comment of G5.
6. **CREATE** `src/Meet.Web/Pages/Account/SignIn.cshtml(.cs)` — `[AllowAnonymous]`, `Layout = "_BareLayout"`,
   title `Sign in` (U-2.2). Bound properties `Username` (string?), `Password` (string?, `[BindProperty]`, never
   rendered). `OnGet`: if signed in → redirect `/`; delete `meet_pwchange`; read `StatusMessage` (G10).
   `OnPostAsync` (pseudocode below). Markup from `Main.dc.html`, classes from 06: `<main class="signin-card">`,
   `<h1>Sign in</h1>`, success notice (W-T05, `role="status"`) or error notice (`role="alert"`), form `method="post"`
   with `<label>` wrapping inputs: Username (`autocomplete="username"`, placeholder `for example slee`, `required`,
   `aria-required="true"`, `maxlength="256"`, value kept after an error), Password (`type="password"`,
   `autocomplete="current-password"`, `required`, `aria-required="true"`, `maxlength="256"`), `<button type="submit"
   class="btn btn--primary btn--block">Sign in</button>`. Below the card `<p class="muted">` W-T02 with the home site
   (`ISiteDirectory.Home.Id.Label`, PRP 02, gives the "site Y" form; § Contract gap 3).
7. **CREATE** `src/Meet.Web/Pages/Account/SignOut.cshtml(.cs)` — `OnGet()` → 405 + `Allow: POST` (G11);
   `OnPostAsync()` → `SignOutAsync`, delete `meet_pwchange`, redirect `/account/signin`. No audit (not in W §13).
8. **CREATE** `src/Meet.Web/Pages/Shared/_ChangePasswordForm.cshtml` — model `ChangePasswordFormModel(bool Expired,
   bool InDialog, string? ErrorText, bool ErrorIsInfo)`: heading `<h2 id="cp-h">` in the dialog, `<h1 id="cp-h">` on
   the page (one `<h1>` per page, A-2); lead `<p id="cp-sub">` W-T20; when `Expired` the info notice W-T21
   (`role="alert"`, U-11.2 Info); the error notice; `<form method="post" action="/account/changepassword"
   data-change-password>` with antiforgery, hidden `Expired`, fields per U-9.6 / W-30: Current password
   (`autocomplete="current-password"`, `autofocus` only when `InDialog`, A-16), New password (`<label for="new-pw">`,
   `aria-describedby="pw-policy"`, hint W-T22, `autocomplete="new-password"`), Confirm new password; all `required`
   + `aria-required="true"` + `maxlength="256"`; actions right-aligned: **Cancel** (in the dialog `<button
   type="button" data-dialog-close>`; on the page an `<a>` to `/` or, when expired, to `/account/signin`) then
   **Change password** (`<button type="submit" class="btn btn--primary">`, C-4).
9. **CREATE** `src/Meet.Web/Pages/Account/ChangePassword.cshtml(.cs)` — `[AllowAnonymous]` (manual checks),
   title `Change password`.
   - `OnGet(bool expired)`: expired → `PasswordChangeTicket.Read(cookie)` must give a username, else redirect
     sign-in; layout `_BareLayout`, render the form panel (`.dialog-panel`, styled like a dialog, works without
     script, U-14.3(3)). Not expired → must be signed in, else redirect sign-in; shell layout, `Nav = "Rooms"`.
   - `OnGetForm()`: signed in only (`FetchRequest` → 401 otherwise); returns `Partial("_ChangePasswordForm",
     new(Expired: false, InDialog: true, …))` for 06's dialog host.
   - `OnPostAsync()` (pseudocode below). For a fetch request, an error answers `Partial(...)` with status 422 and
     success answers JSON `{ "redirect": "/account/signin" }`; for a full post, an error re-renders the page and
     success redirects.
10. **CREATE** `src/Meet.Web/wwwroot/js/change-password.js` — on `submit` of `form[data-change-password]` inside a
    `<dialog>`: `preventDefault`; `r = await Meet.postForm(form)`; JSON with `redirect` → `location.href =
    redirect`; HTML (422) → replace the dialog's children with the response and focus the first input (U-9.2(6));
    other status → submit the form normally (falls back to the page). Outside a dialog the form posts normally.
    **MODIFY** `_Layout.cshtml` to load it with `defer` after `site.js`.
11. **MODIFY** `src/Meet.Web/Pages/Shared/_Layout.cshtml` (06) — render the account menu from
    `MeetClaims.FromPrincipal(User)` (display name, `UserRef.Initials`, username, home site) and the Admin nav item
    when the user is in role `Admin` (W-2, U-14.4). Signed-out requests never reach a shell page (fallback policy).
12. **MODIFY** `_ViewImports.cshtml` — `@using Meet.Web.Security`.
13. **EXTEND** `tests/Meet.Testing/Web/MeetWebApplicationFactory.cs` — `SignInAsAsync`, `ReadAntiforgeryTokenAsync`.
14. **EXTEND** `src/Meet.Core/Text/UiText.cs` only for texts or W-A details it lacks (comment with the W id); add the
    proposed W-T06 text (§ 8 Q-4) with a `// proposed, PRP 07` comment and raise it as Contract gap 1.
15. **MODIFY** `src/Meet.Data/Stores/AuditLog.cs` (03) — a username-only actor (`UserRef.ObjectGuid == Guid.Empty`, § Contract
    gap 2) is written with `UserGuid` NULL while `Username` and `UserDisplayName` are kept, so the Audit tab and CSV
    (17) never show an all-zero GUID. Test in `Meet.Data.Tests`: `WriteAsync_UsernameOnlyActor_StoresNullGuid`.
16. **CREATE** tests (§ 6). **UPDATE** `docs/test-plan.md` with lab cases `TP-W07-1` … `TP-W07-5` (Level 3 list).

### Pseudocode for the non-obvious parts
```csharp
// SignIn.OnPostAsync
var username = UsernameNormaliser.Normalise(Username ?? "");            // 04; trims, strips DOMAIN\ and @domain
if (username.Length is 0 or > 256 || string.IsNullOrEmpty(Password) || Password.Length > 256)
    return ShowError(UiText.WrongCredentials);                          // W-T01, AD not called, no audit
var address = HttpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown";   // G7
var userKey = username.ToLowerInvariant();
if (!_userLimiter.Check(userKey).Allowed || !_addressLimiter.Check(address).Allowed)
{ await AuditFailed(username, UiText.AuditSignInTooManyAttempts); return ShowError(UiText.TooManyTries); }   // W-T03
var result = await _directory.SignInAsync(username, Password, ct);
Password = null;                                                         // W-22: nothing keeps it after this point
switch (result)
{
    case SignInResult.Succeeded s:
        var now = _time.GetUtcNow().UtcDateTime;
        var user = new SignedInUser(s.User, s.Roles, _sites.Home.Id, now);
        await _users.UpsertSignInAsync(s.User, now, ct);                 // W-25
        await HttpContext.SignInAsync(MeetClaims.ToPrincipal(user, CookieAuthenticationDefaults.AuthenticationScheme),
            new AuthenticationProperties { IsPersistent = false, AllowRefresh = false,
                IssuedUtc = now, ExpiresUtc = now.AddHours(_auth.SessionHours) });   // G2
        _userLimiter.Reset(userKey);
        Response.Cookies.Delete("meet_pwchange");
        await Audit(AuditEventType.SignedIn, s.User, "");                // W-A01
        return Redirect("/");                                            // W-25, § 8 Q-2
    case SignInResult.Failed { Failure: SignInFailure.PasswordExpired or SignInFailure.MustChangePassword } f:
        Response.Cookies.Append("meet_pwchange", _ticket.Issue(username), new CookieOptions { HttpOnly = true,
            Secure = true, SameSite = SameSiteMode.Strict, Path = "/account", MaxAge = TimeSpan.FromMinutes(10),
            IsEssential = true });                                       // X-15
        await AuditFailed(username, f.Failure == PasswordExpired ? UiText.AuditPasswordExpired : UiText.AuditMustChange);
        return Redirect("/account/changepassword?expired=1");           // W-24
    case SignInResult.Failed { Failure: SignInFailure.InvalidCredentials or SignInFailure.Locked } f:
        _userLimiter.RecordFailure(userKey); _addressLimiter.RecordFailure(address);
        ...audit W-A02 + ShowError(W-T01 | W-T04)
    case SignInResult.Failed { Failure: SignInFailure.DirectoryUnavailable }:
        ...audit W-A02 "Directory unavailable" + ShowError(proposed W-T06)
}

// ChangePassword.OnPostAsync
string? username;
bool expired = Expired;
if (expired)
{
    username = _ticket.Read(Request.Cookies["meet_pwchange"]);
    if (username is null) return Redirect("/account/signin");          // ticket missing, tampered or > 10 min
}
else
{
    if (User.Identity?.IsAuthenticated != true) return Redirect("/account/signin");
    username = MeetClaims.FromPrincipal(User).User.Username;
}
if (NewPassword != ConfirmPassword) return Fail(UiText.NewPasswordsDontMatch);          // W-31, W-T25 — AD not called
if (!_changeLimiter.Check(key).Allowed || !_addressLimiter.Check(address).Allowed) { audit W-A04; return Fail(W-T03); }
var r = await _directory.ChangePasswordAsync(username, CurrentPassword, NewPassword, expired, ct);   // W-31, W-32
CurrentPassword = NewPassword = ConfirmPassword = null;
if (r == PasswordChangeResult.Changed)
{
    await audit W-A03; _changeLimiter.Reset(key);
    await HttpContext.SignOutAsync(); Response.Cookies.Delete("meet_pwchange", new CookieOptions { Path = "/account" });
    StatusMessage.Set(TempData, NoticeKind.Success, UiText.PasswordChanged);             // W-T05, shown by SignIn (G10)
    return IsFetch ? new JsonResult(new { redirect = "/account/signin" }) : Redirect("/account/signin");   // W-33
}
...map per the table, audit W-A04, record failures, Fail(text) → 422 partial (fetch) or Page()
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `ServiceRegistration`: authentication, authorization builder, `AuthOptions`, three keyed limiters, `PasswordChangeTicket` |
| Options | `Meet:Auth:*` bound and validated at start |
| Pipeline | `UseAuthentication()` / `UseAuthorization()` after `UseRouting()` (06's slot); fallback policy = signed in |
| Razor | `Account/SignIn`, `Account/SignOut`, `Account/ChangePassword`, `Shared/_ChangePasswordForm`; `_Layout` account menu + Admin nav |
| JS | `wwwroot/js/change-password.js` (dialog submit) using `Meet.postForm` (06) |
| Pages of later PRPs | `[Authorize(Policy = MeetPolicies.Admin)]` (16, 17), `[Authorize(Policy = MeetPolicies.Organiser)]` (14); `MeetClaims.FromPrincipal(User)` for the `SignedInUser` passed to gateways (12–17) |
| Endpoints of later PRPs | `/bbb/*` (10, 11) and `/internal/*` (09) must opt out of the fallback policy (G5) |
| Tests | every later page test signs in with `factory.SignInAsAsync(user, roles)` |

## 6. Validation loop

Conforms to PRP 01. Page tests are `[Trait("Category","Integration")]` in `Meet.Web.Tests/Account/` on
`MeetWebApplicationFactory`; pure tests in `Meet.Web.Tests/Security/`.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `SignIn_Get_RendersCanvasForm` | Meet.Web.Tests | `HtmlAssert`; title `Meet – Sign in`; one `<h1>Sign in`; username placeholder `for example slee`; autocomplete values; W-T02 `You're connected to site Y`; no nav, no account menu | W-20, U-3.5 |
| `SignIn_WrongPassword_ShowsErrorState` (canvas `showError`) | Meet.Web.Tests | 200; W-T01 in `role="alert"`; username kept; password field empty | W-23 |
| `SignIn_UnknownUser_ShowsSameTextAsWrongPassword` | Meet.Web.Tests | identical notice text for unknown and disabled users | W-23 |
| `SignIn_LockedAccount_ShowsLockedText` | Meet.Web.Tests | W-T04 | W-23, W Q-6 |
| `SignIn_DirectoryUnavailable_ShowsProposedText` | Meet.Web.Tests | W-T06 (proposed) | § 8 Q-4 |
| `SignIn_Success_RedirectsToRoomsAndSetsCookie` | Meet.Web.Tests | 302 `/`; `meet_auth` cookie `HttpOnly`, `Secure`, `SameSite=Strict`, no `Expires`/`Max-Age` (session cookie) | W-25, W-27 |
| `SignIn_Success_UpsertsUserRowAndAuditsSignedIn` | Meet.Web.Tests | `Users` row with GUID, display name, last sign-in = fake now; one W-A01 | W-25, W-A01 |
| `SignIn_Success_ClaimsCarryUserRolesHomeAndTime` | Meet.Web.Tests | `MeetClaims.FromPrincipal` on the issued ticket equals the expected `SignedInUser` | W-10 |
| `SignIn_DomainPrefixedUsername_IsNormalised` | Meet.Web.Tests | `SYSTEMO\slee` and `slee@systemo.local` sign in as `slee` | W-21 |
| `SignIn_EleventhFailureForUser_ShowsTooManyTries` | Meet.Web.Tests | 10 wrong → 11th W-T03 even with the right password; `FakeDirectory` saw 10 calls | W-26 |
| `SignIn_ThirtyFirstFailureFromAddress_ShowsTooManyTries` | Meet.Web.Tests | 30 failures across 30 usernames from one forwarded address → W-T03 | W-26 |
| `SignIn_FailuresFromOtherAddress_AreNotBlocked` | Meet.Web.Tests | after the address block, another forwarded address can sign in | G7 |
| `SignIn_BlockExpires_AfterWindow` | Meet.Web.Tests | advance `FakeTimeProvider` 15 min → allowed again | W-26 |
| `SignIn_ExpiredPasswordFailures_DoNotCountTowardsLimit` | Meet.Web.Tests | 12 expired-password sign-ins → never W-T03 | G12 |
| `SignIn_EveryFailure_AuditsCauseWithoutPassword` (theory over the § 5 table) | Meet.Web.Tests | one W-A02 per failure with the mapped detail and the attempted username | W-23, W-A02 |
| `SignIn_PostWithoutAntiforgery_Returns400` | Meet.Web.Tests | — | W-5 |
| `SignIn_WhenSignedIn_GetRedirectsToRooms` | Meet.Web.Tests | — | — |
| `SignIn_AfterPasswordChange_ShowsSuccessStateOnce` (canvas `passwordChanged`) | Meet.Web.Tests | W-T05 `role="status"` inside the card; a second GET shows nothing | W-33, G10 |
| `Session_After8Hours_RedirectsToSignIn` | Meet.Web.Tests | advance 8 h + 1 s → GET `/` → 302 `/account/signin` | W-27 |
| `Session_ActiveFor7Hours59_IsNotExtended` | Meet.Web.Tests | requests every hour do not move expiry; at 8 h + 1 s still signed out | G2 |
| `Session_FetchRequestSignedOut_Returns401` | Meet.Web.Tests | `X-Meet-Fetch: 1` → 401, no `Location` | G1, U-13.4 |
| `Session_SignedOutPage_RedirectsWithoutReturnUrl` | Meet.Web.Tests | 302 exactly `/account/signin` | § 8 Q-2 |
| `Policies_NonAdminOnAdminPolicy_Returns404` | Meet.Web.Tests | a test page with `[Authorize(Policy = Admin)]` registered by the test → 404 page | contracts § 9 |
| `Policies_AdminWithoutOrganiser_IsNotOrganiser` | Meet.Web.Tests | Admin-only user fails the Organiser policy (404) | W-11, W Q-3 |
| `Shell_NonAdmin_HasNoAdminNavItem` / `Shell_Admin_HasAdminNavItem` | Meet.Web.Tests | Main nav content per role | W-2, U-14.4 |
| `Shell_AccountMenu_ShowsSignedInUser` | Meet.Web.Tests | `Account menu for Sam Lee`, `SL`, `slee · signed in at site Y` | U-4 |
| `SignOut_Post_ClearsCookieAndRedirects` | Meet.Web.Tests | `meet_auth` deleted; next GET `/` → 302 sign-in | W-27 |
| `SignOut_Get_Returns405` | Meet.Web.Tests | 405, `Allow: POST`; still signed in | U-4.2, G11 |
| `ChangePassword_FormHandler_ReturnsDialogPartial` | Meet.Web.Tests | `?handler=Form` → `<h2 id="cp-h">Change password`, W-T20, W-T22, autofocus on current password, no `<h1>` | W-30, U-9.6 |
| `ChangePassword_FormHandlerSignedOut_Returns401ForFetch` | Meet.Web.Tests | — | G1 |
| `ChangePassword_Mismatch_ShowsMismatchWithoutCallingDirectory` (canvas `error` = Passwords don't match) | Meet.Web.Tests | W-T25; `FakeDirectory` saw no change call | W-31 |
| `ChangePassword_WrongCurrent_ShowsWrongCurrentAndAudits` (canvas Wrong current password) | Meet.Web.Tests | W-T24; W-A04 `Wrong current password` | W-34 |
| `ChangePassword_PolicyRejected_ShowsPolicyText` (canvas Policy) | Meet.Web.Tests | W-T26 | W-34 |
| `ChangePassword_OtherErrors_ShowGenericText` (theory: DirectoryUnavailable, OtherError) | Meet.Web.Tests | W-T27 | W-34 |
| `ChangePassword_SixthAttemptInWindow_ShowsTooManyTries` | Meet.Web.Tests | 5 wrong → 6th W-T03, AD not called | W-35 |
| `ChangePassword_Success_SignsOutAndShowsPasswordChanged` | Meet.Web.Tests | fetch POST → JSON redirect; full POST → 302; auth cookie gone; sign-in shows W-T05; one W-A03 | W-33, W-A03 |
| `ChangePassword_FetchError_Returns422Partial` | Meet.Web.Tests | 422 with the form partial and the error | U-9.2(6) |
| `ChangePassword_StandalonePage_RendersShellWithH1` | Meet.Web.Tests | signed in, no script path: shell, one `<h1>`, Cancel link to `/` | U-14.3(3) |
| `ExpiredFlow_SignInChangeSignIn_Succeeds` (canvas `expired`) | Meet.Web.Tests | expired user → 302 `?expired=1` + `meet_pwchange` (HttpOnly, Secure, Strict, Path `/account`); page: bare layout, brand, W-T21 info notice, no nav/menu, Cancel → `/account/signin`; POST → `ChangePasswordAsync(expired: true)`; sign-in with the new password succeeds | W-24, W-32, X-15 |
| `ExpiredFlow_TicketOlderThan10Minutes_RedirectsToSignIn` | Meet.Web.Tests | advance 10 min + 1 s → GET `?expired=1` → 302 sign-in | X-15, G4 |
| `ExpiredFlow_TamperedTicket_RedirectsToSignIn` | Meet.Web.Tests | modified cookie value → 302 | X-15 |
| `ExpiredFlow_TicketHoldsOnlyUsername` | Meet.Web.Tests | unprotected payload has the username and expiry only | X-15 |
| `PasswordChangeTicket_RoundTrip_ReturnsUsername` / `_Expired_ReturnsNull` | Meet.Web.Tests | pure, with `FakeTimeProvider` and an ephemeral Data Protection provider | X-15 |
| `MeetClaims_RoundTrip_ReturnsSameSignedInUser` | Meet.Web.Tests | `FromPrincipal(ToPrincipal(u))` equals `u`; GUID lowercase | C-7 |
| `MeetClaims_MissingClaim_Throws` | Meet.Web.Tests | — | — |
| `Audit_AllRows_NeverContainPassword` | Meet.Web.Tests | after every flow above with distinctive passwords (`Pw-Canary-…`), no `AuditLog` row, captured log message or rendered page contains any of them | W-22, W-140 |
| `AuthOptionsValidator_OutOfRange_Fails` | Meet.Web.Tests | — | — |
| `AccountPages_AllStates_PassHtmlAssert` (theory over every page/state above) | Meet.Web.Tests | U-15.1 checks | U-15.1 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, dev users from `appsettings.Development.json`):
- [ ] Sign in as `slee` (admin + organiser): Rooms with Admin nav; account menu shows `slee · signed in at site Y`.
- [ ] Wrong password → W-T01; `dsilva` (expired) → bare Change password page; change → Sign in shows W-T05.
- [ ] Account menu → Change password opens as a dialog over the page; Escape closes it and focus returns to the
      menu item (U-9.2); a mismatch keeps the dialog open with W-T25.
- [ ] Keyboard only through sign-in, change password and sign out; Sign out is a button.

Lab (after PRP 21; Y first, then X) [lab, infra provides the AD users]:
- [ ] `TP-W07-1` normal user signs in at `https://meet.bbb.internal/` from a Y client: Rooms, no Admin, no New meeting.
- [ ] `TP-W07-2` admin user: Admin nav visible. `TP-W07-3` organiser user: New meeting visible (after 13).
- [ ] `TP-W07-4` expired user: bare change-password page; the change succeeds through the service account (W-32,
      proof shared with PRP 22) and the new password signs in.
- [ ] `TP-W07-5` 11 wrong passwords for one user → W-T03; AD lockout behaviour noted; Audit rows show the causes and
      no password.

## 7. Anti-patterns

- Don't log, audit, store, echo or put in a URL any password, current or new (W-22). Don't pass passwords into
  exception messages or validation messages.
- Don't reveal whether an account exists: unknown, wrong and disabled all show W-T01 (W-23).
- Don't use sliding expiration, "remember me" or persistent cookies (W-27).
- Don't make Sign out or Change password a GET (U-4.2, C-4).
- Don't trust `ReturnUrl` (§ 8 Q-2) or any role the browser could send; roles come only from AD at sign-in (W-10).
- Don't reimplement AD password policy, history or complexity (W-31); don't call AD when the new passwords differ.
- Don't answer 403 for a forbidden page; 404 (contracts § 9).
- Don't create `FakeDirectory` behaviour here; extend 04's fake if a case is missing and say so.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Session lifetime and idle timeout (W Q-5) | no | 8 h absolute, no idle timeout, no remember-me (`Meet:Auth:SessionHours`) | you / security |
| 2 | Return to the page the user asked for after sign-in? | no | No: always Rooms (W-25); avoids open redirects. Revisit if users bookmark Admin | you |
| 3 | How long a rate-limit block lasts (W-26, W-35 give only counts) | no | Block = the window (15 min) via `SlidingWindowAttemptLimiter` | you / security |
| 4 | Sign-in when no System O DC answers (no W-T text) | no | Proposed W-T06 `Meet can't reach System O's directory right now. Try again in a few minutes.`; audit W-A02 `Directory unavailable` | you |
| 5 | Locked account gets its own message (W Q-6) | no | Yes, W-T04 | security |
| 6 | Audit a new-password mismatch (W-A04 lists AD failures only) | no | Not audited: it never reaches AD | security |
| 7 | Does admin imply organiser (W Q-3)? | no | No; roles are separate and additive (W-11) | you |
| 8 | Change-password per-address limit (W-35 gives only a per-user number) | no | Shares the sign-in per-address limiter (30 / 15 min) | security |

## Contract gaps raised by this PRP

1. **Text for "directory unavailable" at sign-in.** The W-T catalogue has none. Proposed `W-T06`
   (§ 8 Q-4) to be added to `web-app-spec.md` § 15; `UiText` gets it with a "proposed, PRP 07" comment.
2. **Audit actor without an object GUID.** A failed sign-in and an expired-password change know only the
   attempted username, but `ActorRef.User` is a `UserRef` that needs a GUID (contracts § 3.1), and U-12.5 wants the
   username shown ("dsilva"). Resolved: `new UserRef(Guid.Empty, username, username)`; task 15 makes PRP 03's
   `AuditLog` write `UserGuid` NULL for `Guid.Empty` and keep the username. The rule is recorded on the `ActorRef`
   row in contracts § 3.1.
3. **Short site names in running text.** Resolved: W-T02 "site Y", W-75 "your site, Y" and "on site X" use
   `SiteInfo.Id.Label` (PRP 02, `x` → `X`). No second helper.
4. **W-A02 detail "Unknown user"** cannot be produced: `SignInFailure.InvalidCredentials` deliberately merges unknown,
   wrong and disabled (contracts § 3.6). Resolved: `InvalidCredentials` audits
   `UiText.AuditSignInCause(SignInAuditCause.WrongPassword)` (`Wrong password`), as PRP 04 Contract gap 3 says; `Locked`,
   `PasswordExpired`/`MustChangePassword` and a rate-limit block use `AccountLocked`, `PasswordExpired` and
   `TooManyAttempts`. `UnknownUser` stays unused.
5. **Internal helpers** `PasswordChangeTicket`, `AttemptLimiterKeys`, `ChangePasswordFormModel` (owner 07, internal)
   and the factory helper `ReadAntiforgeryTokenAsync` — add to § 3.13 / § 3.14.
6. **Cookie names** `meet_auth`, `meet_af`, `meet_tmp` beside X-15's `meet_pwchange`. **Resolved:** contracts § 7
   now lists the three cookies.
7. **Log capture in tests.** `Audit_AllRows_NeverContainPassword` (and 13's "no join URL in logs") needs a
   capturing `ILoggerProvider`; § 3.14 has none. This PRP builds `Meet.Testing.Web.LogCapture` (registered by
   `MeetWebApplicationFactory`, exposes the formatted messages) unless PRP 01 already did; add it to § 3.14.
8. **Fallback policy obligation (G5)** for 09, 10 and 11 endpoints should be written into contracts § 9 ("every
   non-page endpoint states its authorization explicitly").

## Deviations

Filled while building.
