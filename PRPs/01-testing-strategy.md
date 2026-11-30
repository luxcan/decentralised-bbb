---
id: 01-testing-strategy
title: Testing strategy (living)
status: ready
depends_on: [00-foundation-scaffold]
group: 1
milestone: v1
confidence: 8/10
---

# PRP 01 — Testing strategy (living)

> `depends_on`: **00** — the solution, `tests/Meet.Testing` (empty, with `AssemblyMarker`), the six test projects,
> the central pins (xunit 2.9.3, FluentAssertions 7.2.2, AngleSharp, `Microsoft.Extensions.TimeProvider.Testing`),
> `tools/check-shell.sh` (already runs `deploy/tests/*.bats` when they exist).

**This PRP is living.** It is written once, built once (the shared helpers, the runsettings, the bats harness and
`docs/test-plan.md`), and then every other PRP's § 6 conforms to § 5.1 here and adds cases. A PRP that needs a
convention this PRP lacks adds it **here** in the same piece of work and records a *Deviation* in its own PRP. It
is set `done` when its own helpers and their self-tests pass; later additions keep it accurate, not open.

## 1. Goal

At the end of this PRP the repository has one written test strategy (§ 5.1) that every PRP follows, and the shared
support it needs: `tests/Meet.Testing` holds `TestCertificateAuthority`, `TempFolder`, `SourceScanner`,
`HtmlAssert` and `FixedOptionsMonitor<T>`, each with self-tests; the default and lab runsettings make
`dotnet test Meet.sln -c Release` exclude `Category=Lab` tests while `--filter Category=Lab` runs them in the lab;
`deploy/tests/` has a working bats-core 1.11.x harness with a test helper, a fixtures folder and tests for
`deploy/scripts/lib/common.sh`; and `docs/test-plan.md` exists with numbered lab cases (TP-nn) seeded from the
Checklist and from deployment T-1 … T-10 and BBB L-1 … L-17, each naming its owner ([test] or [engineer] runs it;
we write it). The fakes that other PRPs own are specified here precisely enough that their owners build them the
same way.

**Definition of done**
- [ ] § 5.1 (the strategy) is complete; every later PRP's § 6 can cite it by section.
- [ ] `tests/Meet.Testing/Certificates/TestCertificateAuthority.cs`, `TempFolder.cs`, `Html/HtmlAssert.cs`, `SourceScanner.cs`, `Options/FixedOptionsMonitor.cs` exist with the § 5.2 signatures, one public type per file.
- [ ] `tests/default.runsettings` and `tests/lab.runsettings` exist; `Directory.Build.props` points test projects at the default one.
- [ ] `Lab_DefaultRun_IsExcluded` proves a `[Trait("Category", "Lab")]` test does not run in the default run (see § 6).
- [ ] Every helper has the self-tests of § 6, all green.
- [ ] `deploy/tests/test_helper.bash`, `deploy/tests/fixtures/`, `deploy/tests/common.bats` exist; `tools/check-shell.sh` runs them green.
- [ ] `docs/test-plan.md` exists with the § 5.4 structure and every seed case TP-01 … TP-nn.
- [ ] `PRPs/ai_docs/contracts.md` § 3.14 matches the types built here (helpers' nested records added if any; C-2).
- [ ] `tools/check-all.sh` passes.

## 2. Why

- One testing approach for 24 PRPs written by five writer groups. Without it each PRP invents its own fake BBB,
  own certificate code, own temp folders, and the suite becomes slow, flaky and inconsistent.
- The product's safety rules are only real if tests enforce them: no plaintext database (D-110), no secret in a page
  (U-12.6, W-140), no inline script or style (U-14.3), no `DateTime.Now` (C-6), mutual TLS refusals (P-21). This
  PRP builds the scanners and assertion helpers those tests use.
- `docs/test-plan.md` is **ours** (`deployment.md` § 0: "the test plan itself is [us]"); running the pilot,
  cross-site and rehearsal tests is [test] and [engineer] (*Doc › Checklist › Pilot tests at site Y*, *Site X and
  cross-site meetings*, *Web app*, *Air-gap rehearsal*).
- Unblocks the Level 2 sections of every PRP; **03** (`TempDatabase` on `TempFolder`), **04** (`FakeDirectory`),
  **05** (`FakeBbbServer`), **06** (`MeetWebApplicationFactory`, `HtmlAssert`), **09** (`TestCertificateAuthority`,
  `PeerPairFixture`), **18–23** (bats harness, test-plan cases).

## 3. Scope

**In scope**
- The written strategy (§ 5.1): layers, naming, traits, time, fakes, isolation, rule-id comments, mandatory test
  lists, HTML checks, shell tests, lab cases.
- `tests/Meet.Testing`: `TestCertificateAuthority`, `TempFolder`, `SourceScanner`, `HtmlAssert`,
  `FixedOptionsMonitor<T>`, and their self-tests in `tests/Meet.Web.Tests/TestSupport/`.
- `tests/default.runsettings`, `tests/lab.runsettings`, the `RunSettingsFilePath` property.
- `deploy/tests/` bats harness and `common.bats`.
- `docs/test-plan.md` with its seed cases.
- **Specifications** (§ 5.3) of the fakes other PRPs build.
- Replacing PRP 00's internal `RepositoryRoot` helper in `Meet.Web.Tests` with `SourceScanner.RepositoryRoot`.

**Explicitly out of scope** (and the PRP that owns it instead)
- `TempDatabase` — **PRP 03**. `FakeDirectory` — **PRP 04**. `FakeBbbServer` — **PRP 05**.
  `MeetWebApplicationFactory` — **PRP 06** (`SignInAsAsync` added by **PRP 07**). `FakePeerClient`,
  `PeerPairFixture` — **PRP 09**. This PRP specifies them (§ 5.3); it does not build them.
- The rule tests that *use* `SourceScanner` and `HtmlAssert` on real pages and CSS (`site.css` tokens, every
  page) — **PRP 06** and each page PRP (13–17). Here they are proven only on fixture text.
- Bats tests for each deployment script's own functions — the PRP that writes the script (18–23).
- Running any lab or pilot test — **[test]**, **[engineer]** (external).
- Recording lab proofs — **PRP 22** (`docs/lab-proofs.md`).

**External dependencies** (owned by you, security, infra, network, XA/YA/ZA, client, test or engineer — never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| People who run the pilot, cross-site, web app and rehearsal cases in `docs/test-plan.md` | test, engineer | The plan is written with pass/fail columns left empty |
| Lab AD, lab BBB, lab VMs (the `Category=Lab` tests' targets) | infra | Lab-trait tests exist only from PRPs 04, 05, 21 on; here only the filter mechanism is proven |
| Windows 7 browser pilot | test | Listed as a case (TP) owned by [test] |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Test support types and who builds them | `PRPs/ai_docs/contracts.md` § 3.14 |
| Test stack pins, "no mocking library" | `contracts.md` § 2.1 (Tests row) |
| Dependency direction, test project layout | `contracts.md` § 2.2, § 2.3 |
| HTML and accessibility test rules | `PRPs/ai_docs/ui-conventions.md` U-15, **U-15.1**; U-5 (tokens), U-12.6 (secrets), U-14.3 (scripts and styles) |
| Peer tests every PRP must include | `PRPs/ai_docs/peer-and-routing.md` **P-21** |
| BBB tests every PRP must include | `PRPs/ai_docs/bbb-integration.md` **§ 8**; lab tests **§ 11 L-1 … L-17** |
| Deployment lab tests | `PRPs/ai_docs/deployment.md` § 17 **T-1 … T-10**, D-95 checks |
| Owners [us]/[test]/[engineer] | `deployment.md` § 0 |
| Checklist stages that seed the test plan | *Doc › Checklist* stages "Pilot tests at site Y (lab)", "Site X and cross-site meetings (lab)", "Web app (in the lab)", "Air-gap rehearsal (in the lab)" (grep `id: "pilot"`, `"sitex"`, `"webapp"`, `"rehearsal"` in `docs/architecture.html`) |
| Lab approach | *Doc › Dev & Test Lab › The approach*, *Rules that make it work* |
| Lab-only data | `CLAUDE.md` › *Air-gap rules* (last bullet) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Test commands, traits, lab rules |
| `PRPs/00-foundation-scaffold.md` § 5 | What the projects reference; `RepositoryRoot` helper to replace |
| `Directory.Build.props`, `Directory.Packages.props` | Where `RunSettingsFilePath` goes; pinned versions |
| `tests/Meet.Testing/Meet.Testing.csproj` | Add `AngleSharp` and `Microsoft.Extensions.TimeProvider.Testing` package references |
| `deploy/scripts/lib/common.sh` (PRP 00) | The first bats subject |

### Library / API notes — pinned versions (`Directory.Packages.props`, PRP 00)
| Package | Version | API used |
| --- | --- | --- |
| `xunit` / `xunit.runner.visualstudio` | 2.9.3 / 3.1.4 | `[Fact]`, `[Theory]`, `[InlineData]`, `[MemberData]`, `[Trait]`, `IClassFixture<T>`, `IAsyncLifetime`, `[Collection]` |
| `FluentAssertions` | 7.2.2 | `Should()`, `BeEquivalentTo`, `ThrowAsync`, `AssertionScope` |
| `Microsoft.Extensions.TimeProvider.Testing` | 10.11.1 (PRP 00 Contract gap 1) | `FakeTimeProvider(DateTimeOffset)`, `Advance(TimeSpan)`, `SetUtcNow`, `SetLocalTimeZone` |
| `AngleSharp` | 1.x (recorded by PRP 00) | `new HtmlParser().ParseDocument(string)`, `QuerySelectorAll`, `GetAttribute` |
| BCL `System.Security.Cryptography.X509Certificates` | .NET 10 | `CertificateRequest`, `SubjectAlternativeNameBuilder`, `X509BasicConstraintsExtension`, `X509KeyUsageExtension`, `X509EnhancedKeyUsageExtension`, `X509SubjectKeyIdentifierExtension`, `X509AuthorityKeyIdentifierExtension.CreateFromCertificate`, `X509CertificateLoader.LoadPkcs12`, `ExportCertificatePem`, `ECDsa.ExportPkcs8PrivateKeyPem` |
| bats-core | 1.11.x (workstation only) | `@test`, `run`, `$status`, `$output`, `setup`, `teardown`, `BATS_TEST_TMPDIR`, `load` |
| axe-core | optional, lab browser only (§ 8 Q2) | — |

Air gap: nothing here runs on a site VM. bats and shellcheck are never installed on site VMs.

### Known gotchas
```
# CRITICAL G1: `new X509Certificate2(byte[])`/`(string)` constructors are obsolete since .NET 9 (SYSLIB0057);
#   with warnings as errors the build fails. Use X509CertificateLoader.LoadCertificate / LoadPkcs12 /
#   LoadCertificateFromFile. X509Certificate2.CreateFromPem(cert, key) is fine.
# CRITICAL G2: A certificate from CertificateRequest.Create(...) + CopyWithPrivateKey has an EPHEMERAL key. On
#   Windows SslStream (SChannel) cannot use an ephemeral key as a server or client certificate ("No credentials are
#   available in the security package"). Round-trip it: X509CertificateLoader.LoadPkcs12(cert.Export(Pkcs12), null,
#   X509KeyStorageFlags.Exportable). On Linux this is also what PeerCertificateLoader does (contracts § 3.12).
#   TestCertificateAuthority returns certificates already round-tripped.
# CRITICAL G3: CertificateRequest.Create(issuer, notBefore, notAfter, serial) THROWS when notAfter is later than
#   the issuer's NotAfter or notBefore earlier than its NotBefore. Expired / not-yet-valid leaf certificates are
#   only possible if the CA's own validity spans them: root and issuing CA are valid from now − 10 years to
#   now + 10 years.
# CRITICAL G4: X509Chain validates against the WALL CLOCK (or ChainPolicy.VerificationTime), never against a
#   FakeTimeProvider. Certificate validity is therefore relative to the real "now"; certificate tests use
#   real-time offsets (expired = now − 2 days … now − 1 day), never FakeTimeProvider.
# CRITICAL G5: SQLite pools keep the database file open; on Windows Directory.Delete then throws IOException.
#   TempFolder.Dispose retries the delete (3 × 100 ms), and TempDatabase (PRP 03) calls
#   SqliteConnection.ClearPool(<its own connection>) first. NEVER SqliteConnection.ClearAllPools() in a test:
#   xUnit runs test classes in parallel and it would close other tests' pooled connections.
# G6: A [Trait("Category","Lab")] test is excluded only if the filter reaches VSTest. RunSettingsFilePath in
#   Directory.Build.props applies the default runsettings to every `dotnet test` (including Test Explorer);
#   `--settings tests/lab.runsettings` replaces it. Whether a command-line `--filter` REPLACES or is AND-ed with
#   the runsettings <TestCaseFilter> must be checked once while building (test Lab_DefaultRun_IsExcluded and the
#   manual check in § 6 Level 3); the lab command below uses lab.runsettings (no filter) + --filter, which works
#   either way.
# G7: AngleSharp's HtmlParser is lenient: it never fails on bad HTML, it repairs it. A missing </div> does not show.
#   HtmlAssert checks semantics (labels, ids, h1, button types, attributes), not well-formedness.
# G8: Razor HTML-encodes attribute values, so a join URL in a page shows as "...&amp;checksum=...". HtmlAssert
#   searches both the DOM text/attribute values (decoded) and the raw HTML for secrets and join URLs.
# G9: bats `run` captures output but `set -e` inside a sourced library makes `die` exit the bats subshell: that is
#   what we want (status 1); never `source` common.sh at bats file level outside a test or `setup`, or a die ends
#   the whole file.
# G10: On Windows Git Bash, bats needs `bash` ≥ 4 (Git Bash ships 5.x) and LF test files (.gitattributes from
#   PRP 00 forces it). `mktemp` and `cmp` exist in Git Bash; `envsubst` comes with Git for Windows (gettext).
#   If it is missing, the render_template tests skip with a message, never fail silently.
# G11: xUnit 2 shares one AppDomain: a static mutable field in a fake leaks between parallel tests. Fakes are
#   instances; no static state except immutable data.
```

## 5. Implementation blueprint

### 5.1 The strategy (normative; every PRP's § 6 cites these section numbers)

**5.1.1 Layers**

| Layer | What | Where | Trait | Runs |
| --- | --- | --- | --- | --- |
| Unit | Pure functions and classes with fakes: Core rules, signer, parsers, filters, formatters | `tests/Meet.<X>.Tests` | none | every run |
| Integration | Real SQLite file (`TempDatabase`), `WebApplicationFactory` (`MeetWebApplicationFactory`), real Kestrel listeners and TLS (`PeerPairFixture`), real files | same projects | `[Trait("Category", "Integration")]` | every run (included by default) |
| Lab | Needs lab AD, lab BBB or lab VMs; never runs on the workstation's default run | same projects | `[Trait("Category", "Lab")]` | `dotnet test Meet.sln -c Release --settings tests/lab.runsettings --filter Category=Lab` on a lab machine |
| Shell | bats tests of pure shell functions | `deploy/tests/*.bats` | — | `tools/check-shell.sh` |
| Lab case | A manual or scripted check on lab VMs and clients, with pass/fail | `docs/test-plan.md` TP-nn | — | by [test] or [engineer] |

**5.1.2 Naming.** `Method_Condition_Expectation` (`SignInAsync_ExpiredPassword_ReturnsPasswordExpired`).
Test classes `<TypeUnderTest>Tests` in a folder mirroring the `src` namespace (`tests/Meet.Data.Tests/Stores/
RoomStoreTests.cs`). One concern per test; `[Theory]` for tables (boundaries, mappings, P-21 matrices).

**5.1.3 Rule ids.** Every test that enforces a cited rule names it in a comment on the line above the attribute:
`// W-64, X-5`. A PRP's § 6 table has a *Rule* column; the comment and the table agree.

**5.1.4 Mandatory lists.** `peer-and-routing.md` **P-21** and `bbb-integration.md` **§ 8** are mandatory for the
PRPs that implement those areas (05, 08, 09, 10, 11, 12, 15, 16, 17). Each such PRP's § 6 maps every P-21 / B § 8
bullet it owns to named tests; a bullet with no test is a *Deviation*.

**5.1.5 Time.** All time comes from `TimeProvider`. Tests use `FakeTimeProvider` (start
`2026-11-30T09:00:00Z` unless the test needs another) and `Advance`. Never `Task.Delay` with real time in a unit
test; integration tests may wait for real I/O with a timeout ≤ 10 s. Certificates are the exception (G4).

**5.1.6 Fakes, not mocks.** No mocking library (contracts § 2.1). Fakes are hand-written, live in
`tests/Meet.Testing/Fakes/` (shared) or in the test project (single use), are instances (G11), record the calls
they receive, and can be scripted to fail. A fake implements the Core port exactly; when the port grows, the fake
grows in the same piece of work.

**5.1.7 Isolation.** No network except loopback (`127.0.0.1`, `localhost`), no internet, no real AD or BBB outside
the Lab trait. Each test gets its own `TempFolder` / `TempDatabase`; no shared database file; no
`ClearAllPools` (G5). Kestrel listeners bind port 0 and read the chosen port. Tests may run in any order and in
parallel; a test class that cannot (a process-wide setting) uses `[Collection("Serial")]` with a
`CollectionDefinition(DisableParallelization = true)` in that test project and says why.

**5.1.8 Secrets in tests.** Only made-up values: random keys from `RandomNumberGenerator`, passwords like
`Correct-Horse-1`, sample names from the canvas (`Sam Lee`, `Priya Nair`, `J. Park`, `R. Okafor`), sample addresses
(`10.10.1.10`, `10.20.1.10`, `*.bbb.internal`). A test asserting "never logged" captures logs with a test
`ILoggerProvider` and searches them for the secret.

**5.1.9 Pages.** Every Razor page test runs through `MeetWebApplicationFactory` and passes its HTML to
`HtmlAssert.Conforms(html, secrets)` (U-15.1). Each canvas state tweak of the page's board (U-1.1) gets one test
named `<Page>_<State>_Renders<Expectation>`. Repository-wide rule tests use `SourceScanner` (§ 5.2).

**5.1.10 Assertions.** FluentAssertions 7.x; `AssertionScope` when one test checks many fields. Exceptions:
`await act.Should().ThrowAsync<T>()`. No `Assert.True(x)` without a message.

**5.1.11 Shell.** Every deployment script keeps its logic in functions and ends with a MAIN guard:
```bash
main() { ...; }
if [[ "${BASH_SOURCE[0]}" == "$0" ]]; then main "$@"; fi
```
so a bats test can `source` it and call one pure function (parse, render, check) with fixture input. Functions that
change a system (dnf, systemctl, docker) are not bats-tested; they are covered by the lab case of the owning PRP
and must print what they checked (`CLAUDE.md` shell bullet). Fixtures live in `deploy/tests/fixtures/<area>/`.

**5.1.12 Lab cases.** A PRP with a Level 3 lab check adds or updates its TP case in `docs/test-plan.md` (§ 5.4) in
the same piece of work: steps, expected result, rule ids, owner. Results are filled by whoever runs it.

**5.1.13 Done means green.** `tools/check-all.sh` passes. A flaky test is a bug: fix it or delete it with a
*Deviation*; never retry-loop it.

### 5.2 Contracts used and created (`tests/Meet.Testing`)

```csharp
namespace Meet.Testing;

public sealed class TempFolder : IDisposable
{
    public TempFolder();                                   // <temp>/meet-tests/<guid N>, created
    public string Path { get; }
    public string Combine(params string[] parts);          // Path.Combine(Path, parts...), no file created
    public string WriteFile(string relativePath, string content);   // creates folders; UTF-8 no BOM; returns full path
    public void Dispose();                                 // recursive delete, retry 3 × 100 ms on IOException (G5)
}
```

```csharp
namespace Meet.Testing.Certificates;

public sealed class TestCertificateAuthority : IDisposable
{
    public static TestCertificateAuthority Create(string name = "Meet Test");   // ECDSA P-256 root + issuing CA (G3 validity)
    public X509Certificate2 Root { get; }                  // self-signed, CA:true, KeyCertSign|CrlSign
    public X509Certificate2 Issuing { get; }               // CA:true pathLen 0, signed by Root
    public X509Certificate2 IssueServer(string dnsName, DateTimeOffset? notBefore = null, DateTimeOffset? notAfter = null);
    public X509Certificate2 IssueClient(string dnsName, DateTimeOffset? notBefore = null, DateTimeOffset? notAfter = null);
    public X509Certificate2 Issue(LeafSpec spec);          // full control (EKU none/both, no SAN, self-signed leaf)
    public X509Certificate2Collection Chain { get; }       // Issuing + Root, for trust stores
    public string ChainPem();                              // Issuing then Root, PEM (the "ca-bundle.pem" shape)
    public static string CertificatePem(X509Certificate2 cert);                // "-----BEGIN CERTIFICATE-----"
    public static string PrivateKeyPem(X509Certificate2 cert);                 // PKCS#8 PEM of the ECDSA key
    public (string CertPath, string KeyPath) WritePemFiles(X509Certificate2 leaf, TempFolder folder, string baseName, bool includeChain = true);
    public void Dispose();                                 // disposes every certificate it issued

    public sealed record LeafSpec(string? DnsName, LeafUsage Usage, DateTimeOffset NotBefore, DateTimeOffset NotAfter,
        bool SelfSigned = false);
    public enum LeafUsage { ServerAuth, ClientAuth, Both, None }
}
```
Defaults: leaf validity `now − 1 day … now + 30 days` (real clock, G4). Every returned leaf is PKCS#12
round-tripped (G2), has SAN DNS = `dnsName`, subject `CN=<dnsName>`, a random 16-byte serial, KeyUsage
`DigitalSignature`, AuthorityKeyIdentifier from the issuer. `LeafSpec` and `LeafUsage` are nested because they are
only meaningful with this class (C-3 exception for tightly coupled helpers).

```csharp
namespace Meet.Testing;

public static class SourceScanner
{
    public static string RepositoryRoot { get; }           // walk up from AppContext.BaseDirectory to the folder with Meet.sln
    public static IReadOnlyList<Match> Find(string relativeFolder, string searchPattern, Regex pattern);
    public static IReadOnlyList<Match> HexColoursOutsideRootTokens(string relativeCssFile);    // U-5
    public static IReadOnlyList<Match> InlineStyleAttributes(string relativeFolder);           // *.cshtml: style=  (U-14.3)
    public static IReadOnlyList<Match> InlineScripts(string relativeFolder);                   // <script> without src, on*= handlers
    public static IReadOnlyList<Match> ExternalAssetUrls(string relativeFolder);               // http(s):// in src/href of cshtml, url() in css, fetch/import in js
    public static IReadOnlyList<Match> DateTimeNowUses(string relativeFolder);                 // DateTime(Offset).(Utc)Now in *.cs (C-6, belt and braces with BannedSymbols)
    public sealed record Match(string RelativeFile, int Line, string Text);
}
```
Rules: files are read as UTF-8; folders `bin/`, `obj/`, `node_modules/` are skipped; `HexColoursOutsideRootTokens`
finds `#[0-9a-fA-F]{3,8}\b` in the CSS file outside the first `:root { … }` block (brace-counted, comments
stripped); `ExternalAssetUrls` allows nothing absolute except in comments; `relativeFolder` may also be an
absolute path (self-tests use a `TempFolder`). A missing folder or file **throws** `DirectoryNotFoundException` /
`FileNotFoundException`, so a renamed folder never makes a rule test pass vacuously.

```csharp
namespace Meet.Testing.Html;

public static class HtmlAssert
{
    // Runs every check below; throws one assertion failure listing ALL violations.
    public static void Conforms(string html, IEnumerable<string>? secrets = null);
    public static IReadOnlyList<string> Violations(string html, IEnumerable<string>? secrets = null);  // same, returned
}
```
Checks (U-15.1, A-2, A-3, A-4, U-12.6, U-14.3):
1. exactly one `<h1>`;
2. every `input` (except `type=hidden|submit|button`), `select`, `textarea` has a label: wrapping `<label>`,
   `<label for=id>`, `aria-label` or `aria-labelledby`;
3. every id referenced by `for`, `aria-describedby`, `aria-labelledby`, `aria-controls` exists; ids are unique;
4. every `<button>` has a `type` attribute;
5. no element has a `style` attribute;
6. no `<script>` without `src`, no attribute starting `on` (inline handlers);
7. no `src`/`href`/`action`/`srcset` value starting `http://`, `https://` or `//` (assets and forms stay on the app;
   links to `https://meet.bbb.internal/` are not expected in pages either);
8. neither the raw HTML nor any decoded attribute or text contains: any string in `secrets`;
   `/bigbluebutton/api/join`; `checksum=` (G8).

The accessible-name and `aria-current` checks of U-15.1 that depend on the page (one `aria-current` in main nav,
Admin link hidden for non-admins) stay in the page PRPs' tests.

```csharp
namespace Meet.Testing.Options;

public sealed class FixedOptionsMonitor<T>(T value) : IOptionsMonitor<T> where T : class
{
    public T CurrentValue { get; }                          // value
    public T Get(string? name);                             // value for any name
    public IDisposable? OnChange(Action<T, string?> listener);   // returns null: options never change at runtime (§ 4.1 of contracts)
}
```
For `IOptions<T>` tests use the BCL `Microsoft.Extensions.Options.Options.Create(value)`; no wrapper.

### 5.3 Fakes built by their owners (specification)

Each owner builds its fake in `tests/Meet.Testing/Fakes/` (or `.Data`, `.Web` as listed in contracts § 2.3) with at
least this surface. Names and members beyond these are the owner's choice, recorded in its PRP.

| Fake (owner) | Must provide |
| --- | --- |
| `TempDatabase` (03) `Meet.Testing.Data` | `static Task<TempDatabase> CreateAsync(TimeProvider? time = null)`: a `TempFolder`, a random 64-hex key written to a key file, `DatabaseOptions` pointing at both, the real `EncryptedConnectionFactory` and `DatabaseInitializer` (migrated, WAL). Exposes `Options`, `KeyHex`, `Path`, `CreateContext()`, and the services needed to build stores. `DisposeAsync`: `SqliteConnection.ClearPool` for its own connection (G5), then the folder |
| `FakeDirectory` (04) `Meet.Testing.Fakes` | Implements `IDirectoryService`. `AddUser(username, displayName, password, UserRoles roles = None, Guid? id = null, bool enabled = true)` returning the `UserRef`; flags `SetLocked`, `SetPasswordExpired`, `SetMustChangePassword`; `SetPolicy(Func<string,bool> accepts)` for change-password policy; `Unavailable` switch (lookups throw `DirectoryUnavailableException`, sign-in returns `DirectoryUnavailable`); `Calls` (method + username, **never** passwords); username normalisation the same as `UsernameNormaliser` |
| `FakeBbbServer` (05) `Meet.Testing.Fakes` | An `HttpMessageHandler` that verifies every request's checksum with the test secret and algorithm (B-7 … B-10), answers BBB XML for `create`, `end`, `getMeetings`, `getMeetingInfo`; holds meetings (`AddMeeting`, attendees, `Running`, `EndMeeting`); scripted failures per call (`FailNext(call, FakeBbbFailure)`: transport error, timeout, `FAILED/checksumError`, `FAILED/notFound`, HTTP 500); optional latency through the test's `TimeProvider`; `Requests` (call name + parsed query; the checksum and secret are never stored in a way a test could print by accident) |
| `MeetWebApplicationFactory` (06) `Meet.Testing.Web` | `WebApplicationFactory<Program>`: environment `Testing`; replaces `IDirectoryService` with a `FakeDirectory`, the `"bbb"` `HttpClient` handler with a `FakeBbbServer`, `TimeProvider` with a `FakeTimeProvider`, the database with a `TempDatabase`, `IPeerClient` with a `FakePeerClient` (09; until 09, peer calls absent); no hosted services unless a test opts in; exposes the fakes as properties. **07 adds** `Task<HttpClient> SignInAsAsync(UserRef user, UserRoles roles)` returning a client with the auth cookie and anti-forgery handling |
| `FakePeerClient` (09) `Meet.Testing.Fakes` | Implements `IPeerClient`. Per method a scripted result queue or a `Func<…, PeerResult<T>>`; default result `Failure(Unreachable)`; `Calls` with method, peer, acting user, and arguments (room password attempts redacted) |
| `PeerPairFixture` (09) `Meet.Testing.Web` | Two in-process Meet hosts (`x`, `y`) on real Kestrel loopback ports, each with a user and a peer listener, certificates from one `TestCertificateAuthority` written as PEM secret files in a `TempFolder`, peer base URLs pointing at each other's loopback port with the right SNI/host name; exposes both hosts' services and fakes; `[Trait("Category","Integration")]` users |

### 5.4 `docs/test-plan.md` (living; owner 01, extended by every PRP with a lab check)

Structure:
```markdown
# Meet — test plan

How to use: who runs what ([test], [engineer]), how to record a result (date, tester, build/bundle version,
pass/fail, notes or evidence link), what "lab" means (Doc › Dev & Test Lab › Lab design).
Sample users and addresses: lab only (CLAUDE.md).

## Pilot (site Y)          ← TP-01 …
## Cross-site              ← TP-1x …
## Web app                 ← TP-2x …
## Site down               ← TP-4x …
## Air-gap rehearsal       ← TP-5x …

Each case:
### TP-nn <title>
Owner: [test] | [engineer]     Rules: T-n, L-n, D-n, W-n …     Written by: PRP NN
Preconditions: …
Steps: 1. … 2. …
Expected: …
| Date | Tester | Version | Result | Notes |
| --- | --- | --- | --- | --- |
```

Seed cases (write each with concrete steps from the cited source; PRPs add more later):

| Id | Section | Title | Source | Owner |
| --- | --- | --- | --- | --- |
| TP-01 | Pilot | Y client: audio, video and screen share in Chrome and Firefox | Checklist "Pilot tests at site Y" | test |
| TP-02 | Pilot | Z client: the same, through VM Y | Checklist "Pilot" | test |
| TP-03 | Pilot | Relay candidate from coturn Y in `chrome://webrtc-internals` / `about:webrtc` | Checklist "Pilot"; D-41, O-3 | test |
| TP-04 | Pilot | No recording option, indicator or consent pop-up in a meeting | Checklist "Pilot"; L-9, B-14, D-25 | test |
| TP-05 | Pilot | Windows 7 browser (Chrome/Edge 109, Firefox 115 ESR) joins and uses Meet | Checklist "Close the open decisions"; U-14.3 | test |
| TP-06 | Pilot | BBB client parameters: logo light/dark, tab title, audio join, echo test, smart layout, mute on/off, waiting room | L-4, L-5, L-6, L-7, L-13, L-15 | test |
| TP-07 | Pilot | `disabledFeatures` and welcome text on 3.0.39 | L-8, L-16, L-17 | test |
| TP-08 | Pilot | Encrypted data disk unlocks after reboot and after moving the VM to another host | T-3 | test |
| TP-09 | Pilot | Full stack under CIS Level 2 and SELinux enforcing | T-4 | test |
| TP-11 | Cross-site | X client joins a Y-hosted meeting: page through HAProxy X, media through coturn X (Chrome, Firefox) | Checklist "Site X and cross-site"; T-1 | test |
| TP-12 | Cross-site | Y and Z clients join an X-hosted meeting | Checklist "Site X and cross-site" | test |
| TP-13 | Cross-site | One meeting with users from X, Y and Z | Checklist "Site X and cross-site" | test |
| TP-14 | Cross-site | An X client cannot reach VM Y directly | T-2 | test |
| TP-15 | Cross-site | Bandwidth per remote participant across the link | T-10 | test |
| TP-16 | Cross-site | Name constraint: a certificate outside `bbb.internal` (test certificate from the BBB Web CA, [security]) is rejected on pilot laptops; procedure in `docs/certificates/trust-pack.md` (23) | T-6 | us, witnessed by XA, YA, ZA |
| TP-21 | Web app | Sign in with a lab AD account (sAMAccountName, `DOMAIN\name`, UPN); wrong password message; locked account | W-20 … W-26 | test |
| TP-22 | Web app | Change password from the account menu; expired password at sign-in | W-30 … W-35; lab proof "expired-password change" | test |
| TP-23 | Web app | New meeting: Automatic and picked site, owners, room password, presentation, cap of 2 | W-40 … W-89 | test |
| TP-24 | Web app | Live now at both sites; owner joins as moderator, others with the room password as viewer; wrong-password block | W-50 … W-68, X-5 | test |
| TP-25 | Web app | Manage meeting: who's in, add/remove owner, change room password, end for everyone | W-90 … W-99 | test |
| TP-26 | Web app | Room deleted at meeting end: callback for each end path, backstop when the callback is blocked | W-100 … W-106; L-1, L-2, T-7 | test |
| TP-27 | Web app | Presentation pre-upload for each allowed type, offline, Collabora off | L-10; B-35 … B-39 | test |
| TP-28 | Web app | Admin Overview, Stop/Resume new meetings, End; Audit log both sites with CSV; Setup | W-110 … W-130 | test |
| TP-29 | Web app | SQLite3MC native library in the image; Zetetic SQLCipher opens a file written by Meet | D-112; Checklist "Web app" | test |
| TP-30 | Web app | Database backup, restore and key rotation in the real container image | T-8; D-113, D-114 | test |
| TP-31 | Web app | Meet peer calls succeed with the client certificate and fail without it; `/internal/` denied on `meet` | D-95; P-21 | test |
| TP-41 | Site down | Stop BBB Y: site X unaffected | T-9; Checklist "Site X and cross-site" | test |
| TP-42 | Site down | Whole VM X down: Live now banner at Y, router uses Y only, Admin card Unavailable; recovery without a manual step | P-19; W-58, W-112 | test |
| TP-43 | Site down | Peer certificate or link broken while both sites run: each site shows only its own meetings | P-19.1 row 3; W-T102 | test |
| TP-44 | Site down | End-to-end across both sites including one site down | Checklist "Web app" last item | test |
| TP-51 | Air-gap rehearsal | Fresh VMs with internet blocked; an engineer installs both sites from the guide and bundle alone | T-5; Checklist "Air-gap rehearsal" | engineer |
| TP-52 | Air-gap rehearsal | Repeat TP-01 … TP-44 on the rehearsal build | Checklist "Air-gap rehearsal" | test |
| TP-53 | Air-gap rehearsal | No browser request leaves `meet.bbb.internal`, `x`/`y.bbb.internal` (devtools network log) | U-14.3(1); CLAUDE.md air gap | test |

Ids leave gaps per section so later PRPs can add cases near related ones. The plan never contains production
values (D-80).

### Task list — in order
1. **MODIFY** `tests/Meet.Testing/Meet.Testing.csproj` — add `PackageReference`s `AngleSharp`,
   `Microsoft.Extensions.TimeProvider.Testing` (no versions).
2. **CREATE** `tests/Meet.Testing/TempFolder.cs`.
3. **CREATE** `tests/Meet.Testing/Certificates/TestCertificateAuthority.cs` (pseudocode below).
4. **CREATE** `tests/Meet.Testing/SourceScanner.cs`; **MODIFY** `tests/Meet.Web.Tests/Architecture/*` to use
   `SourceScanner.RepositoryRoot`; **DELETE** PRP 00's `RepositoryRoot.cs`.
5. **CREATE** `tests/Meet.Testing/Html/HtmlAssert.cs`.
6. **CREATE** `tests/Meet.Testing/Options/FixedOptionsMonitor.cs`.
7. **CREATE** `tests/default.runsettings`:
   ```xml
   <RunSettings>
     <RunConfiguration>
       <TestCaseFilter>Category!=Lab</TestCaseFilter>
     </RunConfiguration>
   </RunSettings>
   ```
   and `tests/lab.runsettings` (same shape, no `TestCaseFilter`). **MODIFY** `Directory.Build.props` test-project
   group: `<RunSettingsFilePath>$(MSBuildThisFileDirectory)tests/default.runsettings</RunSettingsFilePath>`.
8. **CREATE** self-tests in `tests/Meet.Web.Tests/TestSupport/` (§ 6), including the trait probe (pseudocode).
9. **CREATE** `deploy/tests/test_helper.bash`, `deploy/tests/fixtures/common/` (a valid env, an env with `$(…)`,
   an env with a lowercase key, a template), `deploy/tests/common.bats`.
10. **CREATE** `docs/test-plan.md` (§ 5.4) with every seed case written out.
11. **UPDATE** `PRPs/ai_docs/contracts.md` § 3.14 rows to name the nested `LeafSpec`, `LeafUsage`,
    `SourceScanner.Match` (C-2), and `tools/README.md` with the bats install line (§ 8 Q1).
12. **RUN** the validation loop.

### Pseudocode for the non-obvious parts

```csharp
// TestCertificateAuthority.Create
var now = DateTimeOffset.UtcNow;                       // tests may use the wall clock (banned only in src); G4
using var rootKey = ECDsa.Create(ECCurve.NamedCurves.nistP256);
var rootReq = new CertificateRequest($"CN={name} Root CA", rootKey, HashAlgorithmName.SHA256);
rootReq.CertificateExtensions.Add(new X509BasicConstraintsExtension(true, false, 0, true));
rootReq.CertificateExtensions.Add(new X509KeyUsageExtension(X509KeyUsageFlags.KeyCertSign | X509KeyUsageFlags.CrlSign, true));
rootReq.CertificateExtensions.Add(new X509SubjectKeyIdentifierExtension(rootReq.PublicKey, false));
root = RoundTrip(rootReq.CreateSelfSigned(now.AddYears(-10), now.AddYears(10)));          // G3
// issuing: same shape, pathLen 0, AuthorityKeyIdentifier from root, rootReq signs:
issuing = RoundTrip(issReq.Create(root, now.AddYears(-10).AddDays(1), now.AddYears(10).AddDays(-1), Serial()).CopyWithPrivateKey(issKey));

// Issue(spec)
var req = new CertificateRequest(spec.DnsName is null ? "CN=no-san" : $"CN={spec.DnsName}", key, SHA256);
if (spec.DnsName is not null) { var san = new SubjectAlternativeNameBuilder(); san.AddDnsName(spec.DnsName); req.CertificateExtensions.Add(san.Build()); }
req.CertificateExtensions.Add(new X509BasicConstraintsExtension(false, false, 0, true));
req.CertificateExtensions.Add(new X509KeyUsageExtension(X509KeyUsageFlags.DigitalSignature, true));
eku = spec.Usage switch { ServerAuth => ["1.3.6.1.5.5.7.3.1"], ClientAuth => ["1.3.6.1.5.5.7.3.2"], Both => both, None => none };
if (eku.Count > 0) req.CertificateExtensions.Add(new X509EnhancedKeyUsageExtension(eku, false));
cert = spec.SelfSigned ? req.CreateSelfSigned(nb, na)
     : req.Create(Issuing, nb, na, Serial()).CopyWithPrivateKey(key);      // nb/na inside the CA window (G3)
return Track(RoundTrip(cert));    // RoundTrip = X509CertificateLoader.LoadPkcs12(c.Export(X509ContentType.Pkcs12), null, Exportable) (G1, G2)
```

```csharp
// Trait probe (tests/Meet.Web.Tests/TestSupport/LabTraitProbeTests.cs)
// A Lab test that, if it ever runs in the default run, fails with a clear message.
[Fact, Trait("Category", "Lab")]
public void Lab_DefaultRun_IsExcluded()
{
    // PRP 01 § 5.1.1. Runs ONLY with --settings tests/lab.runsettings --filter Category=Lab; there it passes when
    // MEET_LAB=1 is set by the lab runner, and fails otherwise to show the filter leaked.
    Environment.GetEnvironmentVariable("MEET_LAB").Should().Be("1", "Lab tests must not run in the default run (tests/default.runsettings)");
}
```

```bash
# deploy/tests/test_helper.bash
REPO_ROOT="$(cd "$(dirname "${BATS_TEST_FILENAME}")/../.." && pwd)"
FIXTURES="${REPO_ROOT}/deploy/tests/fixtures"
load_common() { MEET_SCRIPT_NAME=bats source "${REPO_ROOT}/deploy/scripts/lib/common.sh"; }   # G9: call inside a test or setup
require_envsubst_or_skip() { command -v envsubst >/dev/null || skip "envsubst not installed (G10)"; }

# deploy/tests/common.bats — one @test per behaviour, e.g.
@test "load_site_env exports quoted and bare values" {
  load_common; load_site_env "${FIXTURES}/common/valid.env" SITE_ID SITE_NAME
  [ "$SITE_ID" = "y" ]; [ "$SITE_NAME" = "Site Y" ]
}
@test "load_site_env refuses command substitution" {
  run bash -c "source '${REPO_ROOT}/deploy/scripts/lib/common.sh'; load_site_env '${FIXTURES}/common/subst.env'"
  [ "$status" -eq 1 ]; [[ "$output" == *"subst.env"* ]]; [[ "$output" != *"id"*"uid="* ]]
}
```

### Integration points
| Concern | Change |
| --- | --- |
| `Directory.Build.props` | `RunSettingsFilePath` for `*.Tests` |
| Test projects | Reference `Meet.Testing` (already, PRP 00) |
| `tools/check-shell.sh` | Already runs `deploy/tests/*.bats` (PRP 00); no change |
| `contracts.md` § 3.14 | Nested helper records named (task 11) |
| Every later PRP | § 6 cites § 5.1.x; lab checks add TP cases |

## 6. Validation loop

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
tools/check-shell.sh
```

### Level 2 — automated tests
All in `tests/Meet.Web.Tests/TestSupport/` (they test `Meet.Testing`; § 3).

| Test | Asserts | Rule |
| --- | --- | --- |
| `TempFolder_Dispose_DeletesFolderAndFiles` | folder gone after dispose | § 5.1.7 |
| `TempFolder_WriteFile_CreatesSubfoldersUtf8WithoutBom` | first bytes are not `EF BB BF` | — |
| `TempFolder_DisposeWithOpenSqliteLikeHandle_RetriesThenDeletes` | a `FileStream` closed after 150 ms on another task → delete still succeeds | G5 |
| `TestCertificateAuthority_IssueServer_ChainsToRootWithCustomTrust` | `X509Chain` with `TrustMode = CustomRootTrust`, `CustomTrustStore = Root`, `ExtraStore = Issuing` builds; EKU serverAuth; SAN = name | P-2.3 |
| `TestCertificateAuthority_IssueClient_HasClientAuthOnly` | EKU contains 1.3.6.1.5.5.7.3.2, not .1 | P-2.4 |
| `TestCertificateAuthority_ExpiredLeaf_FailsChainValidation` | chain status `NotTimeValid` | P-21 |
| `TestCertificateAuthority_NotYetValidLeaf_FailsChainValidation` | `NotTimeValid` | P-21 |
| `TestCertificateAuthority_OtherAuthority_FailsCustomTrust` | leaf of CA B does not chain to CA A's root | P-21 ("wrong CA") |
| `TestCertificateAuthority_Leaf_HasUsablePrivateKey` | `GetECDsaPrivateKey()` signs and verifies; an `SslStream` loopback handshake with it as server succeeds | G2 |
| `TestCertificateAuthority_WritePemFiles_LoadWithCreateFromPemFile` | `X509Certificate2.CreateFromPemFile(cert, key)` round-trips; chain PEM has 3 certs when `includeChain` | X-12 shape |
| `SourceScanner_RepositoryRoot_ContainsMeetSln` | `File.Exists(root/Meet.sln)` | — |
| `SourceScanner_HexColourInsideRootBlock_IsAllowed` / `_OutsideRootBlock_IsReported` | on fixture CSS in a `TempFolder` (scanner accepts absolute folders too) | U-5 |
| `SourceScanner_StyleAttribute_IsReportedWithLine` | fixture `.cshtml` line 3 | U-14.3 |
| `SourceScanner_InlineScriptAndOnClick_AreReported` / `_ScriptWithSrc_IsAllowed` | — | U-14.3 |
| `SourceScanner_HttpsAssetUrl_IsReported` | `<img src="https://cdn…">`, `url(https://…)` | U-14.3(1) |
| `SourceScanner_DateTimeUtcNow_IsReported` | fixture `.cs` | C-6 |
| `SourceScanner_MissingFolder_Throws` | `DirectoryNotFoundException` | § 5.2 |
| `HtmlAssert_ConformingPage_HasNoViolations` | fixture page with h1, labelled inputs, typed buttons | U-15.1 |
| `HtmlAssert_TwoH1_IsViolation`, `_UnlabelledInput_IsViolation`, `_DanglingAriaDescribedBy_IsViolation`, `_DuplicateId_IsViolation`, `_ButtonWithoutType_IsViolation`, `_StyleAttribute_IsViolation`, `_InlineScript_IsViolation`, `_ExternalImage_IsViolation` | one violation each, message names the element | U-15.1, A-2…A-4 |
| `HtmlAssert_SecretInAttribute_IsViolation` | secret `Correct-Horse-1` in `value=` | U-12.6, W-140 |
| `HtmlAssert_JoinUrlEncodedInHref_IsViolation` | `href=".../bigbluebutton/api/join?...&amp;checksum=..."` | U-12.6 (G8) |
| `HtmlAssert_Conforms_ListsAllViolationsInOneFailure` | message contains every violation | — |
| `FixedOptionsMonitor_GetAnyName_ReturnsValue` | — | — |
| `Lab_DefaultRun_IsExcluded` (`Category=Lab`) | never runs by default; passes in the lab | § 5.1.1 |

`deploy/tests/common.bats` (bats):
| Test | Asserts |
| --- | --- |
| `log writes UTC timestamp and script name to stderr` | stdout empty, stderr matches `^[0-9-]+T[0-9:]+Z bats: ` |
| `die exits 1 by default and with a given code` | status 1 / 3 |
| `require_cmd fails naming the missing command` | status 1, output names it |
| `require_root fails for a non-root user` | skipped when running as root |
| `load_site_env exports quoted and bare values` | — |
| `load_site_env refuses command substitution` / `backticks` / `lowercase key` / `line without =` | status 1, message names file and line, never the value |
| `load_site_env reports all missing required variables at once` | output lists both |
| `render_template substitutes only listed variables` | `$KEEP` untouched (G18) |
| `render_template is idempotent and says unchanged` | second run prints `unchanged`, file mtime unchanged |
| `render_template fails when a listed variable is empty` | status 1 |
| `confirm_sha accepts upper- and lower-case hex and rejects a mismatch` | — |

```bash
dotnet test Meet.sln -c Release
tools/check-shell.sh
```

### Level 3 — run it
Workstation:
- [ ] Run `dotnet test tests/Meet.Web.Tests -c Release --logger "console;verbosity=normal"` and confirm
      `Lab_DefaultRun_IsExcluded` is **not** in the executed list (the default runsettings filtered it).
- [ ] Run `MEET_LAB=1 dotnet test tests/Meet.Web.Tests -c Release --settings tests/lab.runsettings --filter Category=Lab`
      and confirm exactly one test ran and passed. Then run with `--filter Category=Lab` **without** `--settings`
      and record whether VSTest AND-ed the filters (zero tests) or replaced them (one test) — write the finding
      into § 5.1.1 (G6).
- [ ] Open `docs/test-plan.md` in a Markdown viewer: every TP has owner, rules, steps, expected and an empty
      result table.

No lab VM step: this PRP builds no deployment artefact.

## 7. Anti-patterns

- Don't add a mocking library or a second assertion library.
- Don't use `DateTime.UtcNow` or real delays for logic time in tests; use `FakeTimeProvider` (certificates excepted, G4).
- Don't share a database file, a port or a static mutable fake between tests.
- Don't call `SqliteConnection.ClearAllPools()` in tests.
- Don't reach any host but loopback; don't let a Lab test into the default run.
- Don't put a production value, real name, or real secret in a test, fixture or the test plan.
- Don't make a scanner pass vacuously: a missing folder throws.
- Don't schedule [test]/[engineer] work as PRP tasks; write the case, leave the result empty.
- Don't build another PRP's fake here; specify it (§ 5.3).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | bats install method | no | Pinned bats-core release on the workstation only: `git clone --depth 1 --branch v1.11.1 https://github.com/bats-core/bats-core && ./bats-core/install.sh ~/.local` (or the 1.11.x the package manager offers); recorded in `tools/README.md`; never on site VMs; no bats-support/bats-assert libraries (plain `[ ]` tests) | us |
| 2 | axe-core automated accessibility checks | no | Not in the automated suite (no Node.js, U-14.3). Optional manual run in the lab browser (outside the air gap) before sign-off, listed in U-15.1's manual check; `HtmlAssert` covers the static rules | us |
| 3 | Where do the helper self-tests live? (contracts § 2.2 has no `Meet.Testing.Tests`) | no | `tests/Meet.Web.Tests/TestSupport/` | us |
| 4 | Lab test runner environment marker | no | The lab runner sets `MEET_LAB=1` (read only by the probe test); Lab-trait tests read their targets from `tests/lab.settings.json` (git-ignored, lab values only) written by the owning PRP | us |
| 5 | Code coverage target | no | None enforced; `coverlet` not added (no unneeded dependency) | you |

## Contract gaps raised by this PRP

1. **Nested helper records.** `contracts.md` § 3.14 lists `TestCertificateAuthority` and `SourceScanner` without
   their parameter/return records. This PRP nests `TestCertificateAuthority.LeafSpec`,
   `TestCertificateAuthority.LeafUsage` and `SourceScanner.Match` (C-3 tightly coupled exception) and updates
   § 3.14 in task 11.
2. **PRPs 03 and 04 use 01's helpers but do not list 01 in `depends_on`.** 03's `TempDatabase` is built on
   `TempFolder`; 04's tests use `FixedOptionsMonitor<T>`; both § 6 sections conform to § 5.1 here. The Index runs
   01 before 03 and 04, so nothing breaks in practice. Resolved: `01-testing-strategy` is added to the
   `depends_on` of 02 … 05 (README Index and each PRP's front matter updated) so "never start a PRP
   whose depends_on are not done" also protects this edge. Every later PRP inherits it; there is no cycle,
   because 01 depends only on 00.
3. **Helper self-test location.** No test project for `Meet.Testing`; § 8 Q3 default
   (`Meet.Web.Tests/TestSupport/`). Proposed: one line in § 2.2 "`Meet.Testing` self-tests live in
   `Meet.Web.Tests/TestSupport`".

## Deviations

(empty — filled while building)
