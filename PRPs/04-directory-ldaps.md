---
id: 04-directory-ldaps
title: Directory — LDAPS sign-in, roles, lookups, search, change password
status: ready
depends_on: [01-testing-strategy, 02-core-domain]
group: 1
milestone: v1
confidence: 6/10
---

# PRP 04 — Directory — LDAPS sign-in, roles, lookups, search, change password

> `depends_on`: **02** — `UserRef`, `UserRoles`, `SecretFile`, `MeetDefaults`; PRP 00's pins
> (`System.DirectoryServices.Protocols` 10.0.15) and `BannedSymbols.txt` (no `Environment.SetEnvironmentVariable`,
> G19 there). **01** — `FixedOptionsMonitor<T>` and § 5.1 conventions (PRP 01 Contract gap 2).

## 1. Goal

Meet can talk to System O's Active Directory over LDAPS (port 636) and nothing else touches LDAP. At the end of this
PRP the Core port `Meet.Core.Directory.IDirectoryService` and its records exist; `Meet.Directory` implements it with
`System.DirectoryServices.Protocols`: sign-in by binding as the user (server certificate always validated), roles
from AD groups including nested groups, the AD bind sub-codes mapped to plain results (wrong credentials, locked,
expired, must change), change password by the user's own LDAP modify of `unicodePwd` (and through the service
account for an expired password), user lookup by object GUID with a 60-second cache, and owner search over enabled
accounts. LDAP types never leave `Meet.Directory` (C-5); every LDAP call goes through an internal seam so the logic
is unit-tested without a domain controller, and Lab-trait tests prove it against the lab DC. `FakeDirectory` in
`Meet.Testing` lets every later PRP work without AD.

**Definition of done**
- [ ] `src/Meet.Core/Directory/IDirectoryService.cs`, `SignInResult.cs`, `SignInFailure.cs`, `PasswordChangeResult.cs`, `DirectoryUser.cs`, `DirectoryUnavailableException.cs` exist exactly as `contracts.md` § 3.6 and § 4.3.
- [ ] `src/Meet.Core/Options/DirectoryOptions.cs` binds every `Meet:Directory:*` key of contracts § 7.
- [ ] `src/Meet.Directory/` holds `LdapDirectoryService`, `CachingDirectoryService`, `LdapFilter`, `AdBindError`, `UsernameNormaliser`, `DirectoryServiceCollectionExtensions`, and the internal seam (`ILdapSession`, `LdapSessionFactory`, `LdapSession`, `LdapEntry`, `LdapFailure`) plus the internal options validator.
- [ ] `tests/Meet.Testing/Fakes/FakeDirectory.cs` exists with the PRP 01 § 5.3 surface.
- [ ] Unit tests of § 6 pass (filters, GUID bytes, sub-codes, normalisation, cache with `FakeTimeProvider`, error mapping through the seam, server fail-over, no passwords in logs).
- [ ] Lab-trait tests exist and are excluded from the default run; run in the lab or listed under *Deviations*.
- [ ] `tools/check-all.sh` passes.

## 2. Why

- Every flow starts with a System O sign-in (W-16); roles come only from AD groups (W-10); the receiving site
  re-checks the acting user in AD for every peer call (W-17, P-3.2). This is the one component that does all of it.
- Change password, including the expired case at sign-in, is a first-version feature (*Doc › Web App › User flows ›
  7. Change password*; *Features for the first version*, Account).
- Owner search on New meeting and Manage meeting needs enabled-account search (W-71, X-8).
- Unblocks **07** (sign-in, change password), **09** (`PeerCallerFilter` resolves the acting user), **10**/**12**/**15**
  (owner GUIDs → `UserRef`, host-side role checks), **14**/**15** (owner search), **21** (image needs `libldap`).
- Design: *Doc › Web App › Signing in with System O's AD*, *User accounts live in System O's AD, not the laptops'
  ADs*, *User flows › 1. Sign in*, *7. Change password*; `web-app-spec.md` W-10 … W-36, W-71.

## 3. Scope

**In scope**
- Core: `Meet.Core.Directory` port and records (§ 3.6, § 4.3); `Meet.Core.Options.DirectoryOptions`.
- `Meet.Directory`: the public types of contracts § 3.12 rows owned by 04, the internal LDAP seam, options
  validation, `AddMeetDirectory`.
- `FakeDirectory` (`Meet.Testing.Fakes`).
- Unit tests in `tests/Meet.Directory.Tests`; Lab-trait tests against the lab DC.
- `docs/test-plan.md` TP-21 and TP-22 steps (PRP 01 seeded them) filled in with the directory details.

**Explicitly out of scope** (and the PRP that owns it instead)
- Sign-in page, change-password dialog and page, session cookie, `meet_pwchange` cookie (X-15), rate limits (W-26,
  W-35), audit of sign-ins (W-A01 … W-A04), upserting `Users` — **PRP 07** (uses `IDirectoryService`,
  `IAttemptLimiter`, `IUserStore`).
- Registering `AddMeetDirectory` in `ServiceRegistration` — **PRP 06/07** (this PRP provides the extension).
- Peer acting-user resolution and the 503 `directory-unavailable` mapping — **PRP 09** (`PeerCallerFilter`).
- Owner search UI, excluding existing owners, debounce (X-8) — **PRP 14**, **15**.
- Installing `libldap` in the image and setting `LDAPTLS_CACERT` in compose — **PRP 21** (Contract gap 2).
- Lab proof of LDAPS from the container and of the expired-password change (contracts § 11) — **PRP 22** records it.

**External dependencies** (owned by you, security, infra, network, XA/YA/ZA, client, test or engineer — never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Sign-in method LDAPS vs AD FS (W Q-1) | you | Builds the recommended LDAPS form |
| Names of the admin and organiser groups (W Q-2) | you | Configuration keys with sample defaults |
| Lab AD domain controller on LDAPS 636 with test users (one expired, one must-change, one locked, one disabled), nested groups, the two groups, a read-only service account; lab CA trusted | infra | Unit tests run; Lab-trait tests wait |
| Production: admin and organiser groups, read-only service account, a DC reachable on 636 at each site, account lifecycle and password policy | you, AD team | Not needed for v1 build; needed at install (PRP 23 guide names it) |
| `ldap_service_password` secret value | AD team / security | Read from the secret file; lab value made up |
| Firewall VM → DC on 636 | network | — |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Port and records | `PRPs/ai_docs/contracts.md` **§ 3.6**, **§ 4.3**; Directory types § 3.12 (04 rows); C-5 |
| Config keys | `contracts.md` § 7 `Meet:Directory:*`; secret `ldap_service_password` |
| Sign-in rules | `web-app-spec.md` **W-20 … W-28** (W-21 LDAPS + normalisation, W-23 one message, W-24 sub-codes 532/773) |
| Roles | W-10, W-11, **W-12** (nested groups, `1.2.840.113556.1.4.1941`), W-13, W-130 |
| Change password | **W-30 … W-36**; *Doc › Web App › User flows › 7. Change password* (incl. "Test in the lab") |
| Owner search | **W-71**, **X-8** |
| Acting-user lookups and cache | `peer-and-routing.md` **P-3.2** (≤ 60 s cache, `directory-unavailable`) |
| Why LDAPS, DC per site | *Doc › Web App › Signing in with System O's AD*; *User accounts live in System O's AD, not the laptops' ADs* (rows Sign-in method, Roles, Domain controllers) |
| CA trust in the container | `deployment.md` **D-104**; D-101 (servers, base DN, groups) |
| Lab | `deployment.md` D-92 (lab AD, CA); *Doc › Dev & Test Lab › Lab design* |
| Lab proofs consumed | `contracts.md` § 11 row "LDAPS from the container; expired-password change …; AD sub-codes" |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Security rules (never log passwords), lab-only data |
| `PRPs/ai_docs/contracts.md` §§ 3.6, 3.12, 4.3, 7 | Signatures and keys |
| `PRPs/ai_docs/web-app-spec.md` §§ 3–5, W-71 | Behaviour |
| `src/Meet.Core/Users/*`, `Options/SecretFile.cs` (PRP 02) | Types used |
| `PRPs/01-testing-strategy.md` § 5.1, § 5.3 (`FakeDirectory`) | Test conventions and the fake's surface |

### Library / API notes — pinned versions
| Package | Version | API used |
| --- | --- | --- |
| `System.DirectoryServices.Protocols` | 10.0.15 | `LdapConnection(LdapDirectoryIdentifier)`, `LdapDirectoryIdentifier(string server, int port, bool fullyQualifiedDnsHostName, bool connectionless)`, `AuthType.Basic`, `NetworkCredential`, `SessionOptions.ProtocolVersion = 3`, `.SecureSocketLayer = true`, `.ReferralChasing = ReferralChasingOptions.None`, `.VerifyServerCertificate` (Windows only), `LdapConnection.Timeout`, `Bind(NetworkCredential)`, `SendRequest(SearchRequest/ModifyRequest)`, `SearchRequest.SizeLimit`, `DirectoryAttributeModification` (`Operation = Delete/Add`, `Name = "unicodePwd"`, `Add(byte[])`), `SearchResultEntry.DistinguishedName`, `DirectoryAttribute.GetValues(typeof(byte[]))`, `LdapException.ErrorCode`/`.ServerErrorMessage`, `DirectoryOperationException.Response.ResultCode`/`.ErrorMessage` |
| `Microsoft.Extensions.Options.ConfigurationExtensions` | 10.0.15 | `AddOptions<T>().Bind(...)` |
| `Microsoft.Extensions.TimeProvider.Testing` | 10.11.1 (tests) | `FakeTimeProvider` |
| Native (Linux container) | OpenLDAP client library `libldap` from the image's distribution | loaded by S.DS.Protocols at the first call (PRP 21 installs it) |

### Known gotchas
Items marked **V** were checked against Microsoft or AD documentation while writing; the others must be confirmed in
the lab (the Lab-trait tests are designed to show each one) and recorded under *Deviations* if wrong.

| # | What bites | Fix |
| --- | --- | --- |
| G1 V | **Empty password = anonymous bind.** An LDAP simple bind with a DN and an empty password succeeds as an "unauthenticated bind" on AD. A sign-in with an empty password would "succeed". | `SignInAsync` and `ChangePasswordAsync` return `InvalidCredentials` / `WrongCurrentPassword` for null, empty or whitespace-only passwords **before** any LDAP call. Test `SignInAsync_EmptyPassword_FailsWithoutLdapCall`. |
| G2 V | **Bind error detail is in the text.** A failed bind is `LdapException` with `ErrorCode` 49 (invalid credentials) for every cause; the cause is the `data NNN` part of the server message (`80090308: LdapErr: DSID-0C09044E, comment: AcceptSecurityContext error, data 52e, v4563`): 525 user not found, 52e invalid credentials, 530 logon hours, 531 workstation, 532 password expired, 533 disabled, 701 account expired, 773 must reset, 775 locked. | `AdBindError.Parse(string? serverMessage)` with a regex `data ([0-9a-f]{3,4})` (case-insensitive); mapping in § 5. Unknown or missing code → `InvalidCredentials`. |
| G3 | **Linux certificate validation.** On Linux, S.DS.Protocols uses OpenLDAP's `libldap`; `SessionOptions.VerifyServerCertificate` is not supported there, and libldap does **not** read `SSL_CERT_FILE` (D-104 covers OpenSSL/.NET, not libldap; Debian/Ubuntu libldap is built with GnuTLS). libldap reads its CA from `LDAPTLS_CACERT` (environment) or `ldap.conf`, and requires a valid certificate by default (`TLS_REQCERT demand`). | The container sets `LDAPTLS_CACERT=/run/config/ca-bundle.pem` in compose (PRP 21, Contract gap 2). Code never disables validation, never sets `LDAPTLS_REQCERT`, never calls `Environment.SetEnvironmentVariable` (banned, PRP 00 G19: on Unix it would not reach libldap anyway). On Windows (workstation Lab runs), validation uses the Windows trust store, which has the lab CA (infra). Lab test `SignInAsync_LabDc_ServerCertificateNotTrusted_IsUnavailable` proves "untrusted = refused". |
| G4 | **libldap file name.** S.DS.Protocols on Linux loads `libldap` by a versioned soname; if the image's package has a different soname the first call throws `DllNotFoundException`/`TypeInitializationException`. | PRP 21 installs the distribution's libldap and its Level 3 runs a sign-in; here a `DllNotFoundException` from the session factory is mapped to `DirectoryUnavailable` with a clear log line ("LDAP client library not found"), never a crash loop. |
| G5 V | **`objectGUID` arrives as a string.** `DirectoryAttribute[0]` returns a `string` when the bytes happen to decode as UTF-8. | Always `attr.GetValues(typeof(byte[]))`; `new Guid(bytes)` (AD stores `objectGUID` in the same byte order as `Guid.ToByteArray()`). |
| G6 V | **Binary GUID filter.** A filter on `objectGUID` must escape every byte: `(objectGUID=\a1\b2…)` from `Guid.ToByteArray()` (little-endian first three groups), not the string form. | `LdapFilter.ObjectGuid(Guid)`; test against a known GUID/byte vector. |
| G7 V | **RFC 4515 escaping.** `*`, `(`, `)`, `\`, NUL must be escaped as `\2a`, `\28`, `\29`, `\5c`, `\00`; user input reaches filters through the username and the search text. | `LdapFilter.Escape(string)` everywhere a value enters a filter; a group DN in the in-chain filter is escaped the same way. |
| G8 V | **Size limit throws.** When a search hits `SizeLimit`, `SendRequest` throws `DirectoryOperationException` with `ResultCode.SizeLimitExceeded`; the partial results are in `((SearchResponse)ex.Response).Entries`. | The `LdapSession.Search` adapter catches exactly that case and returns the partial entries. |
| G9 | **Referral chasing hangs.** With referrals on, a search on a domain DN can return referrals to DCs/partitions that are unreachable from the VM; libldap then tries to follow them until the timeout. | `ReferralChasing = None` on every connection; search base is `Meet:Directory:BaseDn`. |
| G10 | **Fail-over must not multiply lockout counts.** Trying the next DC after an *invalid credentials* answer sends the same wrong password again and counts twice towards AD lockout. | Move to the next server **only** when the server did not answer: `LdapException.ErrorCode` 81 (server down), 85 (timeout), 91 (connect error), `DllNotFoundException`, socket errors. Any answer (49, 19, 50, 53 …) is final. |
| G11 V | **Password change needs the old value.** A user changes their own password with one LDAP modify: delete `unicodePwd` = old, add `unicodePwd` = new, each value the password in double quotes encoded UTF-16LE (`Encoding.Unicode.GetBytes("\"" + p + "\"")`), over an encrypted connection. This is the "change password" right (AD applies policy, history and minimum age); a *replace* would be a reset and needs admin rights. | `ModifyRequest` with two `DirectoryAttributeModification`s in that order; never `Replace`. |
| G12 V | **Change-password errors** come back as `DirectoryOperationException` with `ResultCode.ConstraintViolation` (19) and an error text holding a Win32 code: `00000056` (ERROR_INVALID_PASSWORD) = wrong current password; `0000052D` (ERROR_PASSWORD_RESTRICTION) = policy, history or minimum age. `UnwillingToPerform` (53) appears when the connection is not encrypted. `InsufficientAccessRights` (50) when the change right is missing. | `AdModifyError` mapping (internal, § 5): 56 → `WrongCurrentPassword`, 52D → `PolicyRejected`, 775 → `Locked`, server not answering → `DirectoryUnavailable`, anything else → `OtherError` (logged with the result code and Win32 code, never the values). |
| G13 | **Expired password.** The user cannot bind (data 532/773). Per the doc, the change is made over the **service account's** connection, with the user's old and new values (delete/add on the user's DN), relying on AD's default "Change Password" right. Whether that right is granted to the service account in System O is not certain. | Implemented as the doc says (W-32); it is a lab proof (contracts § 11). If the lab shows `InsufficientAccessRights`, the result is `OtherError` (W-T27) and PRP 22 records the finding for [you/AD team]. |
| G14 | **Disabled accounts.** AD returns data 533 for a disabled account's bind; `userAccountControl` bit `0x2` also marks it. Unknown users (525 or no entry) and disabled users must look the same to the user (W-23). | Bind result 533 → `InvalidCredentials`; lookups read `userAccountControl` and report `Enabled = false`; search excludes disabled accounts with the bit filter `(!(userAccountControl:1.2.840.113556.1.4.803:=2))`. |
| G15 | **`DOMAIN\name` and UPN.** Simple bind accepts `DOMAIN\name` and UPN on AD, but Meet needs the user's DN and attributes anyway. | Normalise to `sAMAccountName` (W-21), look the user up with the service account, bind as the user's **DN**. A UPN whose suffix is not the domain's is still searched by `userPrincipalName` (§ 5) before giving up. |
| G16 | **In-chain group filters are expensive** on large directories when run against the whole domain. | Evaluate membership with a base-scope search on the **user's DN**: `(memberOf:1.2.840.113556.1.4.1941:=<escaped group DN>)`, one search per group (two). |
| G17 | **Blocking API.** S.DS.Protocols' `SendRequest`/`Bind` are synchronous; the async APM methods are not true async on Linux. | The adapter runs each LDAP operation with `Task.Run` and honours `TimeoutSeconds` through `LdapConnection.Timeout`; callers get `Task`s. Concurrency is low (sign-ins, lookups cached). |
| G18 | **Passwords in memory and logs.** W-22: never stored, logged or kept longer than the request. | Passwords are parameters only, never fields; `NetworkCredential` objects are created per bind and not kept; log messages take the normalised username and result code only (`[LoggerMessage]`); a log-capture test searches for the password. |

## 5. Implementation blueprint

### Contracts used and created

```csharp
// src/Meet.Core/Directory/ — CREATED here (contracts § 3.6, § 4.3)
namespace Meet.Core.Directory;
public interface IDirectoryService
{
    Task<SignInResult> SignInAsync(string username, string password, CancellationToken cancellationToken);
    Task<PasswordChangeResult> ChangePasswordAsync(string username, string currentPassword, string newPassword, bool expired,
        CancellationToken cancellationToken);
    Task<DirectoryUser?> GetUserAsync(Guid objectGuid, CancellationToken cancellationToken);          // null = no such user; throws DirectoryUnavailableException
    Task<IReadOnlyList<UserRef>> SearchUsersAsync(string text, int maxResults, CancellationToken cancellationToken); // enabled users only (W-71)
}
public abstract record SignInResult
{
    public sealed record Succeeded(UserRef User, UserRoles Roles) : SignInResult;
    public sealed record Failed(SignInFailure Failure) : SignInResult;
}
public enum SignInFailure { InvalidCredentials, Locked, PasswordExpired, MustChangePassword, DirectoryUnavailable }
public enum PasswordChangeResult { Changed, WrongCurrentPassword, PolicyRejected, Locked, DirectoryUnavailable, OtherError }
public sealed record DirectoryUser(UserRef User, bool Enabled, UserRoles Roles);
public sealed class DirectoryUnavailableException : Exception { /* standard ctors; message names servers, never credentials */ }
```
`SignInResult.Succeeded`/`Failed` are nested records of the abstract `SignInResult` (C-3 exception for a closed
result hierarchy; the same shape the contracts use for `HostJoinResult`).

```csharp
// src/Meet.Core/Options/DirectoryOptions.cs — bound from "Meet:Directory" (contracts § 7)
public sealed class DirectoryOptions
{
    public const string SectionName = "Meet:Directory";
    public List<string> Servers { get; } = [];                     // DC host names, own site first (D-101)
    public int Port { get; set; } = 636;
    public bool UseLdaps { get; set; } = true;                     // must be true in v1 (validator)
    public string BaseDn { get; set; } = "";
    public string ServiceAccountDn { get; set; } = "";
    public string ServiceAccountPasswordFile { get; set; } = "/run/secrets/ldap_service_password";
    public string AdminGroupDn { get; set; } = "";
    public string OrganiserGroupDn { get; set; } = "";
    public string AdminGroupName { get; set; } = "Meet-Admins";          // display only (W-130)
    public string OrganiserGroupName { get; set; } = "Meet-Organisers";  // display only
    public string NetBiosDomain { get; set; } = "";                // (added, Contract gap 1) accepted prefix in DOMAIN\name; empty = any
    public int LookupCacheSeconds { get; set; } = 60;              // P-3.2 (≤ 60)
    public int SearchMinChars { get; set; } = 3;                   // X-8
    public int SearchMaxResults { get; set; } = 20;                // X-8
    public int TimeoutSeconds { get; set; } = 5;
}
```

```csharp
// src/Meet.Directory/ — public (contracts § 3.12)
namespace Meet.Directory;
public sealed class LdapDirectoryService : IDirectoryService                // internal ctor (ILdapSessionFactory, IOptions<DirectoryOptions>, ILogger)
public sealed class CachingDirectoryService(IDirectoryService inner, IOptions<DirectoryOptions> options, TimeProvider time) : IDirectoryService
public static class LdapFilter
{
    public static string Escape(string value);                              // RFC 4515 (G7)
    public static string ObjectGuid(Guid id);                               // (objectGUID=\xx…) (G6)
    public static string UserBySamAccountName(string samAccountName);       // (&(objectCategory=person)(objectClass=user)(sAMAccountName=…))
    public static string UserByUserPrincipalName(string upn);
    public static string InChainMemberOf(string groupDn);                   // (memberOf:1.2.840.113556.1.4.1941:=<escaped>) (W-12, G16)
    public static string EnabledUsersMatching(string text);                 // search (W-71, X-8, G14)
}
public static class AdBindError
{
    public static SignInFailure Parse(string? serverErrorMessage);          // G2 table below
    public static string? SubCode(string? serverErrorMessage);              // (added) "52e" etc., for logs/audit cause
}
public static class UsernameNormaliser
{
    public static string? Normalise(string? input, string netBiosDomain);   // → sAMAccountName or null when unusable
    public static bool IsUserPrincipalName(string input);                   // (added) contains one '@'
}
public static class DirectoryServiceCollectionExtensions
{
    // Binds Meet:Directory + internal validator + ValidateOnStart; registers LdapSessionFactory, LdapDirectoryService,
    // and IDirectoryService = CachingDirectoryService(LdapDirectoryService). Requires TimeProvider from the caller.
    public static IServiceCollection AddMeetDirectory(this IServiceCollection services, IConfiguration configuration);
}
```

```csharp
// src/Meet.Directory/Ldap/ — INTERNAL seam (C-2: internal to this PRP; InternalsVisibleTo Meet.Directory.Tests)
internal interface ILdapSessionFactory
{
    // Tries Options.Servers in order; returns a session bound with the given DN and password, or throws
    // LdapFailure.ServerUnavailable when no server answered (G10). One session = one LdapConnection.
    ILdapSession Bind(string bindDn, string password);
    ILdapSession BindServiceAccount();                                     // password via SecretFile.Read, read per call (not cached)
}
internal interface ILdapSession : IDisposable
{
    string Server { get; }
    IReadOnlyList<LdapEntry> Search(string baseDn, SearchScope scope, string filter, IReadOnlyList<string> attributes, int sizeLimit);
    void ChangePassword(string userDn, string oldPassword, string newPassword);   // delete+add unicodePwd (G11); throws LdapFailure
}
internal sealed record LdapEntry(string DistinguishedName, IReadOnlyDictionary<string, IReadOnlyList<byte[]>> Attributes)
{
    public string? GetString(string name);       // UTF-8 decode of the first value
    public byte[]? GetBytes(string name);        // first value as bytes (G5)
}
internal sealed class LdapFailure : Exception
{
    public LdapFailureKind Kind { get; }         // ServerUnavailable, InvalidCredentials, ConstraintViolation, InsufficientAccess, Unwilling, Other
    public int ResultCode { get; }               // LDAP result code
    public string? ServerMessage { get; }        // contains "data 52e" / "0000052D"; never contains passwords
}
internal sealed class LdapSession : ILdapSession        // the only class that touches System.DirectoryServices.Protocols
internal sealed class LdapSessionFactory : ILdapSessionFactory
internal static class AdModifyError { public static PasswordChangeResult Map(LdapFailure failure); }   // G12
internal sealed class DirectoryOptionsValidator : IValidateOptions<DirectoryOptions>
```

Bind sub-code mapping (`AdBindError.Parse`, W-23, W-24):

| `data` | Meaning (AD) | `SignInFailure` | Audit cause for PRP 07 (W-A02) |
| --- | --- | --- | --- |
| `525` | user not found | `InvalidCredentials` | Unknown user |
| `52e` | invalid credentials | `InvalidCredentials` | Wrong password |
| `530` | not permitted at this time | `InvalidCredentials` | Wrong password (§ 8 Q4) |
| `531` | not permitted at this workstation | `InvalidCredentials` | Wrong password (§ 8 Q4) |
| `532` | password expired | `PasswordExpired` | Password expired |
| `533` | account disabled | `InvalidCredentials` | Wrong password (§ 8 Q4) |
| `701` | account expired | `InvalidCredentials` | Wrong password (§ 8 Q4) |
| `773` | user must reset password | `MustChangePassword` | Password expired |
| `775` | account locked | `Locked` | Account locked |
| other / none | — | `InvalidCredentials` | Wrong password |

### Task list — in order
1. **CREATE** `src/Meet.Core/Directory/IDirectoryService.cs`, `SignInResult.cs`, `SignInFailure.cs`,
   `PasswordChangeResult.cs`, `DirectoryUser.cs`, `DirectoryUnavailableException.cs`;
   `src/Meet.Core/Options/DirectoryOptions.cs`.
2. **MODIFY** `src/Meet.Directory/Meet.Directory.csproj` — `PackageReference`s `System.DirectoryServices.Protocols`,
   `Microsoft.Extensions.Options.ConfigurationExtensions`, `Microsoft.Extensions.Logging.Abstractions` (no versions);
   `<InternalsVisibleTo Include="Meet.Directory.Tests" />` (PRP 00 added it; check).
3. **CREATE** `src/Meet.Directory/LdapFilter.cs`, `AdBindError.cs`, `UsernameNormaliser.cs` (pure, test first).
4. **CREATE** `src/Meet.Directory/Ldap/LdapEntry.cs`, `LdapFailure.cs` (+ `LdapFailureKind`), `ILdapSession.cs`,
   `ILdapSessionFactory.cs`, `AdModifyError.cs`.
5. **CREATE** `src/Meet.Directory/Ldap/LdapSession.cs` and `LdapSessionFactory.cs` — the only files with
   `using System.DirectoryServices.Protocols` (a `SourceScanner` test enforces it).
6. **CREATE** `src/Meet.Directory/LdapDirectoryService.cs` (pseudocode), `CachingDirectoryService.cs`,
   `DirectoryOptionsValidator.cs` (internal), `DirectoryServiceCollectionExtensions.cs`.
7. **CREATE** `tests/Meet.Testing/Fakes/FakeDirectory.cs` (PRP 01 § 5.3) using `UsernameNormaliser`.
8. **CREATE** unit tests and an internal `FakeLdapSessionFactory` in `tests/Meet.Directory.Tests/Support/`
   (scripted entries and failures, records every call without passwords).
9. **CREATE** Lab-trait tests `tests/Meet.Directory.Tests/Lab/LabDirectoryTests.cs` reading
   `tests/lab.settings.json` (git-ignored; PRP 01 § 8 Q4): servers, base DN, group DNs, service account DN,
   service password file path, test users. The file template `tests/lab.settings.example.json` is committed with
   sample values only.
10. **UPDATE** `docs/test-plan.md` TP-21, TP-22 with directory steps (`DOMAIN\name`, UPN, locked, disabled,
    expired, must-change users; nested group member).
11. **UPDATE** `contracts.md` for Contract gaps 1, 3, 4 (C-2); PRP 21 owns gap 2's file but the note goes in
    contracts § 7 now.
12. **RUN** the validation loop.

### Pseudocode for the non-obvious parts

```csharp
// UsernameNormaliser.Normalise(input, netBiosDomain) — W-21
var s = input?.Trim();
if (string.IsNullOrEmpty(s)) return null;
if (s.Contains('\\'))                                       // DOMAIN\name
{   var parts = s.Split('\\');
    if (parts.Length != 2 || parts[1].Length == 0) return null;
    if (netBiosDomain.Length > 0 && !parts[0].Equals(netBiosDomain, OrdinalIgnoreCase)) return null;   // another domain: not ours
    s = parts[1]; }
else if (IsUserPrincipalName(s)) return s;                  // UPN kept whole; resolved by userPrincipalName search (G15)
if (s.Length > 20 || s.IndexOfAny(['"', '/', '[', ']', ':', ';', '|', '=', ',', '+', '*', '?', '<', '>', '@']) >= 0) return null;
return s;                                                   // sAMAccountName rules: ≤ 20 chars, no reserved characters

// LdapDirectoryService.SignInAsync(username, password, ct)
if (string.IsNullOrWhiteSpace(password)) return Failed(InvalidCredentials);           // G1
var name = UsernameNormaliser.Normalise(username, o.NetBiosDomain);
if (name is null) return Failed(InvalidCredentials);
return await Task.Run(() =>
{
    try
    {
        using var svc = _sessions.BindServiceAccount();
        var user = FindUser(svc, name);                                                // sAMAccountName or UPN filter; attrs below
        if (user is null) { LogSignIn(name, "525"); return Failed(InvalidCredentials); } // unknown user (cause for audit: Contract gap 3)
        try { using var _ = _sessions.Bind(user.DistinguishedName, password); }        // user's own bind over LDAPS
        catch (LdapFailure f) when (f.Kind == LdapFailureKind.InvalidCredentials)
        {   var code = AdBindError.SubCode(f.ServerMessage); LogSignIn(name, code ?? "49");
            return Failed(AdBindError.Parse(f.ServerMessage)); }                        // 532/773/775/52e… (G2)
        if (IsDisabled(user)) { LogSignIn(name, "533"); return Failed(InvalidCredentials); }   // belt and braces (G14)
        var roles = ReadRoles(svc, user.DistinguishedName);                              // two in-chain base searches (G16)
        LogSignIn(name, "ok");
        return Succeeded(ToUserRef(user), roles);
    }
    catch (LdapFailure f) when (f.Kind == LdapFailureKind.ServerUnavailable) { LogUnavailable(f.Server); return Failed(DirectoryUnavailable); }
}, ct);
// Attributes read: distinguishedName, objectGUID (bytes, G5), sAMAccountName, displayName, userAccountControl.
// displayName empty → use sAMAccountName (U-12.5).

// ReadRoles(svc, userDn)
roles = None;
if (svc.Search(userDn, SearchScope.Base, LdapFilter.InChainMemberOf(o.AdminGroupDn), ["distinguishedName"], 1).Count > 0) roles |= Admin;
if (svc.Search(userDn, SearchScope.Base, LdapFilter.InChainMemberOf(o.OrganiserGroupDn), ["distinguishedName"], 1).Count > 0) roles |= Organiser;

// LdapDirectoryService.ChangePasswordAsync(username, current, next, expired, ct) — W-31, W-32
if (string.IsNullOrWhiteSpace(current)) return WrongCurrentPassword;                  // G1
if (string.IsNullOrEmpty(next)) return PolicyRejected;                                // AD would reject; never send empty
// (W-31: the "two new passwords match" check is the page's job, PRP 07, before calling this)
name = Normalise(...) ?? return WrongCurrentPassword;
Task.Run:
    using var svc = BindServiceAccount(); user = FindUser(svc, name) ?? return WrongCurrentPassword;
    if (!expired)
    {   try { using var self = _sessions.Bind(user.DistinguishedName, current); self.ChangePassword(user.DistinguishedName, current, next); return Changed; }
        catch (LdapFailure f) when (f.Kind == InvalidCredentials)
        {   var r = AdBindError.Parse(f.ServerMessage);
            if (r is PasswordExpired or MustChangePassword) expired = true;           // expired since sign-in: fall through to W-32
            else return r == Locked ? PasswordChangeResult.Locked : WrongCurrentPassword; } }
    if (expired) svc.ChangePassword(user.DistinguishedName, current, next);           // service account connection, W-32, G13
    return Changed;
catch LdapFailure f → ServerUnavailable ? DirectoryUnavailable : AdModifyError.Map(f)  // G12
// log: username + result (+ result code / Win32 code on failure), never a password (G18)

// LdapDirectoryService.GetUserAsync(objectGuid) — P-3.2
using var svc = BindServiceAccount();       // ServerUnavailable → throw DirectoryUnavailableException
var e = svc.Search(o.BaseDn, Subtree, LdapFilter.ObjectGuid(objectGuid), attrs, 2).SingleOrDefault();
return e is null ? null : new DirectoryUser(ToUserRef(e), Enabled: !IsDisabled(e), Roles: ReadRoles(svc, e.DistinguishedName));

// LdapDirectoryService.SearchUsersAsync(text, maxResults) — W-71, X-8
var t = text?.Trim() ?? "";
if (t.Length < o.SearchMinChars) return [];                                           // no LDAP call
var limit = Math.Clamp(maxResults, 1, o.SearchMaxResults);
entries = svc.Search(o.BaseDn, Subtree, LdapFilter.EnabledUsersMatching(t), attrs, limit);   // G8 partial results
return entries.Select(ToUserRef).OrderBy(u => u.DisplayName, StringComparer.OrdinalIgnoreCase).ToList();
// LdapFilter.EnabledUsersMatching(t) =
//   (&(objectCategory=person)(objectClass=user)(!(userAccountControl:1.2.840.113556.1.4.803:=2))
//     (|(displayName=*<esc t>*)(sAMAccountName=<esc t>*)))
// Lookup failures here throw DirectoryUnavailableException (the page shows its own message; PRP 14/15).

// CachingDirectoryService — P-3.2 (≤ 60 s)
GetUserAsync: if _cache.TryGetValue(id, out var hit) && time.GetUtcNow() < hit.Expires → return hit.User
              var user = await inner.GetUserAsync(id, ct);        // exceptions propagate, never cached
              if (user is not null) _cache[id] = (user, now + LookupCacheSeconds); // not-found is not cached (§ 8 Q5)
              prune expired entries when Count > 1,000
SignInAsync / ChangePasswordAsync / SearchUsersAsync → inner (never cached).
After a successful ChangePasswordAsync nothing cached changes (the cache holds no credentials).

// LdapSessionFactory.Bind(dn, password) — G3, G9, G10, G17
foreach (var server in o.Servers)
{
    var conn = new LdapConnection(new LdapDirectoryIdentifier(server, o.Port, fullyQualifiedDnsHostName: true, connectionless: false))
    { AuthType = AuthType.Basic, Timeout = TimeSpan.FromSeconds(o.TimeoutSeconds) };
    conn.SessionOptions.ProtocolVersion = 3;
    conn.SessionOptions.SecureSocketLayer = true;                 // LDAPS 636 (W-21)
    conn.SessionOptions.ReferralChasing = ReferralChasingOptions.None;
    try { conn.Bind(new NetworkCredential(dn, password)); return new LdapSession(conn, server); }
    catch (LdapException e) when (e.ErrorCode is 81 or 85 or 91) { conn.Dispose(); LogServerDown(server, e.ErrorCode); continue; }   // G10
    catch (LdapException e) { conn.Dispose(); throw LdapFailure.From(e); }   // 49 → InvalidCredentials, with ServerErrorMessage
    catch (DllNotFoundException e) { conn.Dispose(); LogNoLdapLibrary(e.Message); break; }         // G4
}
throw LdapFailure.ServerUnavailable(o.Servers);
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `services.AddMeetDirectory(configuration)` from `ServiceRegistration` (06/07); `IDirectoryService` resolves to the caching decorator |
| Options | `Meet:Directory` bound; validator: ≥ 1 server, `Port` 1–65535, `UseLdaps` true (v1 never plain LDAP), `BaseDn`/`ServiceAccountDn`/group DNs non-empty, service password file readable (`SecretFile.Read`), `LookupCacheSeconds` 0–60 (P-3.2), `SearchMinChars` ≥ 1, `SearchMaxResults` 1–50, `TimeoutSeconds` 1–30 |
| Config (21) | `appsettings.Site.json.template` renders servers (own site's DC first), base DN, group DNs and names, service account DN |
| Compose (21) | `LDAPTLS_CACERT=/run/config/ca-bundle.pem` (G3, Contract gap 2); image installs `libldap` (G4) |
| PRP 07 | Maps `SignInFailure` to W-T01/W-T04/expired flow; uses `AdBindError` cause for W-A02 details (Contract gap 3) |
| PRP 09 | `PeerCallerFilter` calls `GetUserAsync`; `DirectoryUnavailableException` → 503 `directory-unavailable`; `Enabled = false` or null → 403 `user-not-allowed` |
| PRP 14/15 | `SearchUsersAsync(text, Meet:Directory:SearchMaxResults)`; exclude current owners on the page |

## 6. Validation loop

Conforms to PRP 01 § 5.1 (unit tests through the internal seam; no network; Lab trait for the DC).

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests (`tests/Meet.Directory.Tests`)
| Test | Asserts | Rule |
| --- | --- | --- |
| `LdapFilter_Escape_SpecialCharacters` (theory: `*`→`\2a`, `(`→`\28`, `)`→`\29`, `\`→`\5c`, NUL→`\00`, `é` unchanged) | | RFC 4515, G7 |
| `LdapFilter_ObjectGuid_EscapesLittleEndianBytes` | `Guid("00112233-4455-6677-8899-aabbccddeeff")` → `(objectGUID=\33\22\11\00\55\44\77\66\88\99\aa\bb\cc\dd\ee\ff)` | G6 |
| `LdapFilter_InChainMemberOf_UsesMatchingRuleAndEscapesDn` | DN with `(` escaped; contains `1.2.840.113556.1.4.1941` | W-12 |
| `LdapFilter_EnabledUsersMatching_ExcludesDisabledAndEscapesText` | `a*b` → `a\2ab` | W-71, G14 |
| `AdBindError_Parse_SubCodes` (theory over the § 5 table, upper and lower case, with and without `data`) | | W-23, W-24, G2 |
| `AdBindError_Parse_NullOrGarbage_IsInvalidCredentials` | | W-23 |
| `AdModifyError_Map_Win32Codes` (theory: `00000056` → Wrong, `0000052D` → Policy, 775 → Locked, 50 → Other, 53 → Other, unavailable → DirectoryUnavailable) | | W-34, G12 |
| `UsernameNormaliser_Normalise_Forms` (theory: `slee`, ` slee `, `SYSO\slee` → `slee`; `slee@syso.local` → itself; `OTHER\slee` with domain `SYSO` → null; `a\b\c`, `""`, 21 chars, `s*lee` → null) | | W-21 |
| `SignInAsync_EmptyPassword_FailsWithoutLdapCall` | fake factory saw no call | G1 |
| `SignInAsync_UnknownUser_InvalidCredentials` | no user bind attempted | W-23 |
| `SignInAsync_WrongPassword_InvalidCredentials` (data 52e) | | W-23 |
| `SignInAsync_Expired_PasswordExpired` (532) / `_MustChange_MustChangePassword` (773) / `_Locked_Locked` (775) / `_Disabled_InvalidCredentials` (533) | | W-24, W-23 |
| `SignInAsync_Success_ReturnsUserRefAndRoles` | object GUID from bytes, display name, both roles from in-chain searches on the user DN | W-10, W-11, W-12 |
| `SignInAsync_NoDisplayName_UsesUsername` | | U-12.5 |
| `SignInAsync_BindsAsUserDn_NotTypedName` | fake saw the DN for the user bind | G15 |
| `SignInAsync_FirstServerDown_UsesSecond` | | D-101, G10 |
| `SignInAsync_InvalidCredentialsOnFirstServer_DoesNotTrySecond` | one user bind only | G10 |
| `SignInAsync_AllServersDown_DirectoryUnavailable` | | P-3.2 |
| `SignInAsync_LdapLibraryMissing_DirectoryUnavailable` | fake throws `DllNotFoundException` | G4 |
| `ChangePasswordAsync_Success_UsesUserBindAndDeleteAddModify` | modify on the user's DN, delete-then-add order | W-31, G11 |
| `ChangePasswordAsync_WrongCurrent_WrongCurrentPassword` (bind 52e) / `_ModifyWin32_56_WrongCurrentPassword` | | W-34 |
| `ChangePasswordAsync_Policy_PolicyRejected` | | W-34 |
| `ChangePasswordAsync_Expired_UsesServiceAccountSession` | `expired: true` → no user bind; modify on the service session | W-32 |
| `ChangePasswordAsync_ExpiredSinceSignIn_FallsBackToServiceAccount` | user bind → 532 → service modify | W-32 |
| `ChangePasswordAsync_Locked_Locked` | | W-34 |
| `ChangePasswordAsync_InsufficientAccess_OtherError` | | G13 |
| `ChangePasswordAsync_EmptyCurrent_WrongCurrentWithoutLdapCall` | | G1 |
| `GetUserAsync_Found_ReturnsEnabledAndRoles` / `_Disabled_EnabledFalse` / `_NotFound_Null` | | P-3.2, W-17 |
| `GetUserAsync_AllServersDown_ThrowsDirectoryUnavailableException` | | P-3.2 |
| `SearchUsersAsync_BelowMinChars_ReturnsEmptyWithoutLdapCall` | 2 chars | X-8 |
| `SearchUsersAsync_ClampsToSearchMaxResults` | asks 100 → size limit 20 | X-8 |
| `SearchUsersAsync_SizeLimitExceeded_ReturnsPartialResults` | fake returns partial entries with the size-limit failure | G8 |
| `SearchUsersAsync_SortsByDisplayName` | | W-71 |
| `CachingDirectoryService_GetUser_SecondCallWithin60s_IsCached` | one inner call (`FakeTimeProvider`) | P-3.2 |
| `CachingDirectoryService_GetUser_After60s_CallsAgain` | | P-3.2 |
| `CachingDirectoryService_NotFoundAndExceptions_AreNotCached` | | § 8 Q5 |
| `CachingDirectoryService_SignInAndSearch_AreNeverCached` | | P-3.2 |
| `DirectoryOptionsValidator_Invalid_ReportsEveryProblem` (no servers, `UseLdaps=false`, empty DNs, cache 61 s, missing password file) | | W-21, P-3.2 |
| `LdapDirectoryService_Logs_NeverContainPasswords` | log capture over every scenario above searches for the test passwords | W-22, G18 |
| `DirectorySource_OnlyLdapSessionUsesProtocols` (`SourceScanner`) | `using System.DirectoryServices.Protocols` only in `Ldap/LdapSession.cs`, `Ldap/LdapSessionFactory.cs`, `Ldap/LdapFailure.cs` | C-5 |
| `FakeDirectory_*` (in `Meet.Web.Tests/TestSupport`) | add user, sign in ok/wrong/locked/expired, unavailable switch, search ≥ 3 chars, enabled only | PRP 01 § 5.3 |

Lab-trait tests (`[Trait("Category", "Lab")]`, `tests/Meet.Directory.Tests/Lab/`), run from a lab machine:
| Test | Asserts | Rule |
| --- | --- | --- |
| `SignInAsync_LabDc_ValidUser_ReturnsRolesIncludingNestedGroup` | user who is in the organiser group only through a nested group gets `Organiser` | W-12 |
| `SignInAsync_LabDc_UserFormsAllWork` | `name`, `DOMAIN\name`, UPN | W-21 |
| `SignInAsync_LabDc_ExpiredUser_PasswordExpired` / `_MustChangeUser_MustChangePassword` / `_LockedUser_Locked` / `_DisabledUser_InvalidCredentials` | real sub-codes | W-23, W-24, § 11 lab proof |
| `ChangePasswordAsync_LabDc_ExpiredUser_ChangesThroughServiceAccount` | then sign-in with the new password succeeds; the test resets the user afterwards via the lab seed script (PRP 19 `New-LabAdSeed.ps1`) | W-32, G13 |
| `ChangePasswordAsync_LabDc_PolicyViolation_PolicyRejected` | too-short new password | W-34 |
| `SignInAsync_LabDc_ServerCertificateNotTrusted_IsUnavailable` | run with a trust setting that lacks the lab CA (Linux: `LDAPTLS_CACERT` pointing at an unrelated CA file set by the test runner before the process starts) | G3, CLAUDE.md "never disable validation" |
| `SearchUsersAsync_LabDc_FindsByDisplayNameAndUsername_ExcludesDisabled` | | W-71 |

```bash
dotnet test tests/Meet.Directory.Tests -c Release
dotnet test Meet.sln -c Release
# in the lab (machine on a lab client network, lab.settings.json present):
MEET_LAB=1 dotnet test tests/Meet.Directory.Tests -c Release --settings tests/lab.runsettings --filter Category=Lab
```

### Level 3 — run it
- [ ] Workstation: no UI yet (sign-in page is PRP 07). Run the unit suite and read the log output of
      `LdapDirectoryService_Logs_NeverContainPasswords`: usernames and codes only.
- [ ] Lab (Windows or Linux lab machine with the lab CA trusted): run the Lab-trait tests above; record results.
- [ ] Lab, inside the Meet container (after PRP 21): `docker exec meet dotnet Meet.Web.dll --healthcheck` is not
      enough — sign in through the page (PRP 07) as TP-21 says. Recorded under *Deviations* until PRP 21/22.

## 7. Anti-patterns

- Don't bind with an empty password; don't treat an anonymous bind as a sign-in (G1).
- Don't disable or skip server-certificate validation, set `LDAPTLS_REQCERT=never`, use port 389, or StartTLS on 389
  in v1 (W-21 says LDAPS 636).
- Don't retry a bind on another DC after AD answered (G10); don't retry a password change at all.
- Don't reset (`Replace`) `unicodePwd`; change it with delete + add (G11).
- Don't reveal which part of a sign-in was wrong to the user (W-23); the cause goes to the audit only (PRP 07).
- Don't log, store, cache or put in an exception message any password; don't keep `NetworkCredential` objects.
- Don't let an LDAP type, `SearchResultEntry` or `LdapException` leave `Meet.Directory` (C-5).
- Don't read roles from anything but AD groups at sign-in/lookup time (W-10, W-17).
- Don't cache sign-in results or search results; cache only `GetUserAsync` for ≤ 60 s (P-3.2).
- Don't call `Environment.SetEnvironmentVariable` to configure libldap (banned; G3).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Sign-in method: LDAPS form or AD FS (W Q-1) | no | LDAPS form (W-21), as the doc recommends | you |
| 2 | Admin and organiser group names (W Q-2) | no | Configurable DNs; display names default `Meet-Admins`, `Meet-Organisers` | you |
| 3 | Should a locked account get its own message (W Q-6)? | no | Yes: `Locked` → W-T04 (PRP 07) | security |
| 4 | 530, 531, 533 and 701 (time, workstation, disabled, account expired) — own messages? | no | No: `InvalidCredentials` → W-T01, so the form reveals nothing (W-23); the sub-code is logged | security |
| 5 | Cache "user not found" answers? | no | No; only found users are cached (a new account works at once) | us |
| 6 | Search: substring on `displayName` (unindexed leading wildcard) or prefix only | no | `displayName` contains + `sAMAccountName` prefix, size-limited to 20; revisit if the System O directory is large (lab measure) | you |
| 7 | Service-account rights for the expired-password change (W-32) | no | AD's default "Change Password" right, proven in the lab (G13); if refused, users with expired passwords go to the helpdesk and the page shows W-T27 | lab proof (22), AD team |
| 8 | Accept other domains' `DOMAIN\name` prefixes? | no | Only `Meet:Directory:NetBiosDomain` when set; any prefix when empty (lab) | you |
| 9 | Should the user's own bind for change password also verify the server certificate's name? | no | Yes, the same LDAPS connection setup as sign-in (validation always on) | — |

## Contract gaps raised by this PRP

1. **`Meet:Directory:NetBiosDomain`.** W-21 accepts `DOMAIN\name`; to refuse other domains' prefixes the option is
   needed. Proposed row: `Meet:Directory:NetBiosDomain` | `""` (any) | 04 | W-21. **Resolved:** the row is in
   contracts § 7.
2. **`LDAPTLS_CACERT` in the Meet container.** contracts § 7 and D-104 give only `SSL_CERT_FILE` for the CA bundle;
   libldap (used by S.DS.Protocols on Linux) does not read it (G3). Proposed: § 7 *Public config mounts* adds
   "`LDAPTLS_CACERT=/run/config/ca-bundle.pem` (libldap), set in `deploy/meet/compose.yml` (PRP 21)", and D-104 gets
   the same sentence. Without it LDAPS fails closed (no security loss, but sign-in never works).
3. **Sign-in failure cause for the audit.** W-A02 wants `Wrong password` / `Unknown user` / `Account locked` /
   `Password expired`, but `SignInResult.Failed(SignInFailure)` deliberately lumps unknown, wrong and disabled into
   `InvalidCredentials` (§ 3.6). PRP 07 cannot tell "Unknown user" apart. Proposed: add
   `SignInAuditCause AuditCause` (PRP 02's `UiText.SignInAuditCause`) to `SignInResult.Failed`, filled from the § 5
   table; the user still sees one message. Until decided, `LdapDirectoryService` logs the sub-code and PRP 07 audits
   `InvalidCredentials` as "Wrong password".
4. **Internal seam and added public members.** `LdapFilter` gains `UserBySamAccountName`, `UserByUserPrincipalName`,
   `EnabledUsersMatching`; `AdBindError` gains `SubCode`; `UsernameNormaliser.Normalise` takes the NetBIOS domain and
   gains `IsUserPrincipalName`; `SignInResult.Succeeded/Failed` are nested records. The LDAP seam types are internal.
   Record in § 3.12.

## Deviations

(empty — filled while building)
