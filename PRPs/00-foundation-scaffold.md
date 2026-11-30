---
id: 00-foundation-scaffold
title: Foundation — solution scaffold, repo rules, deploy skeleton
status: ready
depends_on: []
group: 1
milestone: v1
confidence: 9/10
---

# PRP 00 — Foundation — solution scaffold, repo rules, deploy skeleton

> `depends_on`: none. This is the first PRP. Every other PRP builds on the solution, the central package pins,
> the analyzer policy, the architecture tests, `deploy/scripts/lib/common.sh` and the `tools/` checks made here.

## 1. Goal

At the end of this PRP the repository builds, formats and tests clean with the exact commands in `CLAUDE.md`,
although it holds no product behaviour yet. There is a classic `Meet.sln` with the six `src/` projects and seven
`tests/` projects of `contracts.md` § 2.2, one `AssemblyMarker` per project, every package pin of `contracts.md`
§ 2.1 in `Directory.Packages.props`, the analyzer and banned-API policy in `Directory.Build.props` and
`BannedSymbols.txt`, and architecture tests that fail the build the day a project points the wrong way or a
plaintext SQLite bundle sneaks in. `Meet.Web` starts and serves nothing. Under `deploy/` the folder skeleton of
`contracts.md` § 10 exists with README stubs, `deploy/scripts/lib/common.sh` gives every later script the same
logging, guard, environment and template helpers, and `tools/check-shell.sh` and `tools/check-all.sh` run the
whole quality gate. The ai_docs carry a one-line "Superseded by contracts X-n" note at every passage that
`contracts.md` § 1 overrides.

**Definition of done**
- [ ] Every ai_doc passage in the § 5 task 1 table carries a "Superseded by contracts X-n" note; no other text in the ai_docs changed.
- [ ] `global.json`, `Directory.Build.props`, `Directory.Packages.props`, `NuGet.config`, `.editorconfig`, `.gitignore`, `.gitattributes`, `BannedSymbols.txt` exist at the root with the content of § 5.
- [ ] `Meet.sln` (classic format, not `.slnx`) contains `src/Meet.Core`, `Meet.Bbb`, `Meet.Directory`, `Meet.Data`, `Meet.Peer`, `Meet.Web`, `tests/Meet.Testing` and `tests/Meet.Core.Tests`, `Meet.Bbb.Tests`, `Meet.Directory.Tests`, `Meet.Data.Tests`, `Meet.Peer.Tests`, `Meet.Web.Tests`.
- [ ] Every project has `AssemblyMarker.cs` in its root namespace; no project has a `Version=` on a `PackageReference`.
- [ ] Project references follow `contracts.md` § 2.3 exactly; `ArchitectureTests` (in `Meet.Web.Tests`) pass and fail when a forbidden reference is added (checked once by hand, then reverted).
- [ ] `PackageAssets_NoProject_UsesPlaintextSqliteBundle` passes.
- [ ] `dotnet run --project src/Meet.Web` starts, listens and answers 404 to `/`.
- [ ] `deploy/` holds the folders of § 5 task 15, each with a `README.md` stub naming its owner PRP.
- [ ] `deploy/scripts/lib/common.sh` defines `log`, `die`, `require_root`, `require_cmd`, `load_site_env`, `render_template`, `confirm_sha`, and is shellcheck clean.
- [ ] `tools/check-shell.sh`, `tools/check-all.sh` and `tools/README.md` exist; both scripts pass on the workstation.
- [ ] `dotnet build Meet.sln -warnaserror`, `dotnet format Meet.sln --verify-no-changes` and `dotnet test Meet.sln -c Release` pass.
- [ ] The SDK and shellcheck versions actually used are recorded (§ 8 Q1, Q2) in `tools/README.md`.

## 2. Why

- Every later PRP assumes the commands in `CLAUDE.md` › *Build, test and format* work and that the dependency
  direction of `contracts.md` § 2.3 is enforced, not hoped for. Getting the analyzer policy and central pins right
  once avoids 23 PRPs fighting the same build warnings.
- The air-gap rules (`CLAUDE.md` › *Air-gap rules*) depend on pinned versions: the SDK in `global.json`, every
  package in `Directory.Packages.props`, nothing floating.
- *Doc › Web App › Database encryption: how to wire it* requires "a CI check fails the build if
  SQLitePCLRaw.bundle_e_sqlite3 appears". This PRP builds that check before any SQLite package is referenced.
- The deployment scripts of PRPs 18–23 all source `deploy/scripts/lib/common.sh` (`contracts.md` § 10), and
  `tools/check-shell.sh` is the one shellcheck gate (D-0, *Doc › Dev & Test Lab › Rules that make it work ›
  Everything goes through the repo*).
- Unblocks **01** (test support in `Meet.Testing`, bats harness), **02** (Core types), **18** and **19** (deploy
  scripts), and through them every other PRP.

## 3. Scope

**In scope**
- Applying the `contracts.md` § 1 decisions X-1 … X-19 to the ai_docs as one-line notes (task 1).
- Root files: `global.json`, `Directory.Build.props`, `Directory.Packages.props`, `NuGet.config`, `.editorconfig`,
  `.gitignore`, `.gitattributes`, `BannedSymbols.txt`.
- `Meet.sln` with 13 projects, their `.csproj` files, `AssemblyMarker` per project, a minimal `Program.cs`.
- `ArchitectureTests` and the package-assets test in `Meet.Web.Tests`.
- `deploy/` folder skeleton with README stubs; `deploy/scripts/lib/common.sh`.
- `tools/check-shell.sh`, `tools/check-all.sh`, `tools/README.md`.

**Explicitly out of scope** (and the PRP that owns it instead)
- Shared test helpers (`TestCertificateAuthority`, `TempFolder`, `SourceScanner`, `HtmlAssert`,
  `FixedOptionsMonitor<T>`), the runsettings files, the bats harness in `deploy/tests/` and `docs/test-plan.md` —
  **PRP 01**. This PRP creates `tests/Meet.Testing` as an empty project with its `AssemblyMarker` only.
- Any Core type other than `AssemblyMarker` — **PRP 02**.
- `.config/dotnet-tools.json` (dotnet-ef) — **PRP 03**.
- Host behaviour of `Meet.Web` (Kestrel listeners, configuration sources, CSP, `/healthz`, `--healthcheck`) —
  **PRP 06**; `maintenance` mode — **PRP 03**.
- Any real script under `deploy/` (`fetch-bbb-docker.sh`, `prepare-vm.sh`, `render-site.sh` …) — **PRPs 18–23**.
- The Dockerfile and image pins — **PRP 21**, **PRP 18**.

**External dependencies** (owned by you, security, infra, network, XA/YA/ZA, client, test or engineer — never tasks here)

None. Everything here runs on the development workstation.

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Conflict decisions to apply to the ai_docs | `PRPs/ai_docs/contracts.md` § 1 (X-1 … X-19) |
| Locked technology and pins | `contracts.md` § 2.1 |
| Repository tree, projects, namespaces, dependency direction | `contracts.md` § 2.2, § 2.3 |
| Program.cs ownership (00 creates; 03, 06, 07, 08, 09 extend) | `contracts.md` § 3.13 |
| `deploy/` artefacts and owners, host paths | `contracts.md` § 10; `PRPs/ai_docs/deployment.md` § 2 |
| Repo rules this PRP encodes | `CLAUDE.md` › *Air-gap rules*, *Build, test and format*, *Coding conventions*, *Security rules* |
| Plaintext-bundle CI check | *Doc › Web App › Database encryption: how to wire it* |
| Lab rule: everything through the repo, idempotent scripts | *Doc › Dev & Test Lab › Rules that make it work*; `deployment.md` § 0 |
| Shell conventions | `CLAUDE.md` › *Coding conventions* (Shell bullet); `contracts.md` § 10 preamble |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Commands that must work at the end of this PRP; coding and shell conventions |
| `PRPs/README.md` | Index, conventions, how PRPs are run |
| `PRPs/ai_docs/contracts.md` §§ 0–3, 10 | Every name in this PRP comes from there |
| `PRPs/ai_docs/*.md` passages listed in task 1 | The notes you add |
| `C:\Users\taton\Documents\GitHub\NetworkTester\Directory.Build.props`, `.editorconfig`, `BannedSymbols.txt`, `tests/NetworkTester.App.Tests/Architecture/ArchitectureTests.cs` | The user's earlier project, same workstation and SDK: a working analyzer policy and architecture test to copy the *approach* from (not the content) |

### Library / API notes — pinned versions
The workstation has SDK **10.0.404** and runtime **10.0.15** installed (`dotnet --list-sdks`, `dotnet
--list-runtimes`, checked 30 Nov 2026). Every `Microsoft.*` / `System.*` 10.0.x package uses the runtime patch
**10.0.15** (contracts § 2.1: one patch for all). Do not go below 10.0.13 (EF Core 10 fix dotnet/efcore#39008,
noted by the NetworkTester pins).

| Package | Version | First used by | API / note |
| --- | --- | --- | --- |
| `Microsoft.Extensions.Options` | 10.0.15 | 02 | `IOptions<T>`, `IValidateOptions<T>` (Core may reference only this and `*.Abstractions`, C-4) |
| `Microsoft.Extensions.DependencyInjection.Abstractions` | 10.0.15 | 02 | |
| `Microsoft.Extensions.Logging.Abstractions` | 10.0.15 | 02 | `[LoggerMessage]` |
| `Microsoft.Extensions.Options.ConfigurationExtensions` | 10.0.15 | 03, 04, 05 | `services.AddOptions<T>().Bind(...)` in edge projects |
| `Microsoft.Extensions.Http` | 10.0.15 | 05, 09 | named `HttpClient`s |
| `Microsoft.EntityFrameworkCore.Sqlite.Core` | 10.0.15 | 03 | the **.Core** package only |
| `Microsoft.EntityFrameworkCore.Design` | 10.0.15 | 03 (Meet.Web, `PrivateAssets="all"`) | dotnet-ef design time |
| `Microsoft.AspNetCore.DataProtection.EntityFrameworkCore` | 10.0.15 | 03 | `IDataProtectionKeyContext` |
| `SQLite3MC.PCLRaw.bundle` | **2.7.1** (or a later 2.7.x/2.x ≥ 2.7.1 if the lab proves it; never 2.6.x) | 03 | `SQLitePCL.Batteries_V2.Init()` |
| `SQLitePCLRaw.core` | **3.0.5** | 03 | pinned transitively for Microsoft.Data.Sqlite |
| `System.DirectoryServices.Protocols` | 10.0.15 | 04 | `LdapConnection` |
| `Microsoft.AspNetCore.Mvc.Testing` | 10.0.15 | 06 | `WebApplicationFactory<Program>` |
| `Microsoft.Extensions.TimeProvider.Testing` | **10.x of dotnet/extensions** (NetworkTester verified **10.11.1**) | 01 | `FakeTimeProvider`. This package does **not** follow the runtime patch number (Contract gap 1) |
| `Microsoft.NET.Test.Sdk` | 17.14.1 | 00 | |
| `xunit` | **2.9.3** | 00 | v2 only; never `xunit.v3` |
| `xunit.runner.visualstudio` | 3.1.4 | 00 | the pairing the xunit 2.9.3 template uses |
| `FluentAssertions` | **7.2.2** | 01 | last Apache-2.0 line; **never 8.x** |
| `AngleSharp` | latest 1.x at implementation (record it) | 01 | `HtmlParser` |
| `Microsoft.CodeAnalysis.BannedApiAnalyzers` | 5.6.0 (verified in NetworkTester on this workstation; confirm with `dotnet package search Microsoft.CodeAnalysis.BannedApiAnalyzers --exact-match`) | 00 | `RS0030` |

Shell tools (workstation only, never on a site VM): `shellcheck` (version recorded, § 8 Q2), `bats-core` 1.11.x
(PRP 01). Air gap: nothing in this PRP runs on a site VM except `common.sh`, which calls no network tool.

### Known gotchas
Rows marked **R** were reproduced on **this workstation with SDK 10.0.404** in the user's NetworkTester project
(its PRP 00 § 4); the others are from Microsoft documentation and must be confirmed while building — if one is
wrong, record it under *Deviations*.

| # | What bites | Fix |
| --- | --- | --- |
| G1 R | `dotnet new sln` on SDK 10 creates **`.slnx`**; every command in `CLAUDE.md` names `Meet.sln` → `MSB1009`. | `dotnet new sln -n Meet -f sln`. |
| G2 R | Templates write `Version=` on every `PackageReference`; under central package management that is **NU1008**. | Rewrite every `.csproj` wholesale from § 5; never patch attribute by attribute. |
| G3 R | `dotnet new` writes UTF-8 **with BOM** (and CRLF on Windows). `.editorconfig` here says `charset = utf-8` and `end_of_line = lf`, so `dotnet format --verify-no-changes` reports `CHARSET`/`ENDOFLINE` on every templated file. | Run `dotnet format Meet.sln` in **fix mode once** before the first `--verify-no-changes`. Write every new file LF, no BOM. |
| G4 R | `AnalysisLevel=latest-recommended` + warnings as errors: **CA1707** rejects `Method_Condition_Expectation` test names. | `NoWarn CA1707` for `*.Tests` projects only. |
| G5 R | **CA1848/CA1873** fire on every plain `logger.LogInformation("…", x)`. | House style is `[LoggerMessage]` source-generated methods (`CLAUDE.md`). Never `NoWarn` them. |
| G6 R | `IDE0005` (unused usings) as an error needs `GenerateDocumentationFile=true` (roslyn#41640), which makes **CS1591** an error on every public type. | Set both `GenerateDocumentationFile=true` and `NoWarn CS1591`. |
| G7 R | Naming rules: Roslyn takes the **first** matching rule. Order const → private static (`s_`) → private (`_`) or `static readonly` fields demand `_` and `dotnet format` reports an unfixable IDE1006. | Keep the rule order of § 5 exactly. |
| G8 R | `Assembly.GetReferencedAssemblies()` **elides** a project reference the compiler never used. In this empty scaffold `Meet.Web`'s metadata does not list `Meet.Data`. A positive metadata assertion fails today. | Assert only **negative** directions on assembly metadata; assert the positive graph on the `.csproj` text. |
| G9 R | `BannedApiAnalyzers` matches **exact documentation ids**: `M:System.Environment.GetFolderPath` without a parameter list banned nothing in NetworkTester. | Ban whole types (`T:`) or list every overload with its full parameter list. |
| G10 R | `dotnet test` on a test project with zero tests prints "No test is available" and exits 0. | No placeholder tests. Later PRPs add real ones. |
| G11 R | **CA1861** (constant array argument) fires in test projects: `new[] { "src", "tests" }.Select(...)` fails the build. | Hoist arrays into `private static readonly string[] s_…` fields, or use collection expressions as arguments. |
| G12 | .NET 10 makes the top-level `Program` class **public** through a source generator so `WebApplicationFactory<Program>` works without `public partial class Program;`; adding the declaration anyway raises analyzer **ASP0027** ("unnecessary"). | Do not add `public partial class Program`. `Program_IsPublicForWebApplicationFactory` (§ 6) proves it. If the build says otherwise, add it and record a Deviation. |
| G13 | `project.assets.json` exists only after restore, under each project's `obj/`. A test run from `bin/Release/net10.0` must find the repository root first. | Walk up from `AppContext.BaseDirectory` to the folder that contains `Meet.sln`. |
| G14 | Central transitive pinning (`CentralPackageTransitivePinningEnabled`) is what makes the `SQLitePCLRaw.core` 3.0.5 pin win over Microsoft.Data.Sqlite's own lower dependency. Without it the graph floats. | Enable it (§ 5). A pin that creates a real conflict shows as NU1605/NU1608 (errors here): fix the pin, never `NoWarn`. |
| G15 | Git for Windows defaults to `core.autocrlf=true`: shell scripts checked out with CRLF fail on RHEL with `$'\r': command not found`. | `.gitattributes` forces `eol=lf` for everything (§ 5); `tools/check-shell.sh` also fails on any `\r` in a `*.sh` file. |
| G16 | A `.sh` file created on Windows has no executable bit in git; on the lab VM `./script.sh` then fails with "Permission denied". | `git update-index --chmod=+x <file>` for every script added (here: `tools/*.sh`). `common.sh` is sourced, so it needs no exec bit. |
| G17 | `shellcheck` cannot follow `source "$(dirname "$0")/lib/common.sh"` without help (SC1091). | Each script carries `# shellcheck source=deploy/scripts/lib/common.sh` above the `source` line and `check-shell.sh` runs `shellcheck -x` from the repo root. |
| G18 | `envsubst` with no argument replaces **every** `$NAME` in a template, including ones that belong to the target file (HAProxy `%[...]` is safe, but `$` in bbb `.env` values or shell snippets is not). | `render_template` always passes an explicit SHELL-FORMAT list (`'${A} ${B}'`) (contracts § 10). |
| G19 | On Unix, .NET's `Environment.SetEnvironmentVariable` changes only the managed copy of the environment; native libraries (libldap, OpenSSL) never see it. | Banned in `src/**` (§ 5) with that reason; PRP 04/21 set such variables in compose. |

```
# NOT problems — do not defend against them:
#   - Meet.Web serving 404 for "/" in this PRP is correct; pages arrive with PRP 06 onwards.
#   - The test run prints "No test is available" for five empty test projects (G10).
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// One per project, in its root namespace. Example: src/Meet.Core/AssemblyMarker.cs
namespace Meet.Core;

/// <summary>Reflection anchor for architecture tests. Carries no behaviour.</summary>
public static class AssemblyMarker
{
}
// Same for Meet.Bbb, Meet.Directory, Meet.Data, Meet.Peer, Meet.Web, Meet.Testing
// (contracts § 3.1 lists Meet.Core's; the others are the same reflection anchor, Contract gap 2).
// Test projects do not need one.
```

```csharp
// src/Meet.Web/Program.cs — created here, extended by 03, 06, 07, 08, 09 (contracts § 3.13)
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.Run();
```

### Task list — in order
Run every command from the repository root. Write files with LF line endings and no BOM.

1. **UPDATE** the ai_docs — add one line directly after each passage below, in the form
   `> **Superseded by contracts X-n:** <what now applies, one sentence>.` Change nothing else. (A note inside a
   table goes on its own line directly under the table.)

   | File | Passage | Note cites |
   | --- | --- | --- |
   | `deployment.md` | D-30 table, rows `webapp-x` / `webapp-y` ("Terminate with mutual TLS") | X-1 (pass through to Meet's peer listener `127.0.0.1:5001`) |
   | `deployment.md` | D-33 sketch: `webapp-<SITE_ID>` in `be_local_tls` | X-1 (`webapp-<self>` gets its own TCP pass-through backend) |
   | `deployment.md` | D-36 (whole subsection, incl. `X-Client-Cert-*` headers) | X-1 (no forwarded certificate headers exist) |
   | `deployment.md` | D-55 rows for `webapp-*` (BBB Web CA) and the peer client row | X-2 (System O internal CA issues peer server and client certificates) |
   | `deployment.md` | D-59 last sentence ("never mounted except its own peer client key") | X-1, X-2 (Meet also holds its peer server key) |
   | `deployment.md` | D-100 Healthcheck row ("path owned by the Meet hosting PRP") | X-16 (`/healthz`, `dotnet Meet.Web.dll --healthcheck`) |
   | `deployment.md` | D-102 secrets table (no `peer_server_*` rows) | X-2, X-12 (contracts § 7 lists all secrets) |
   | `deployment.md` | OQ-D1 row | X-1 |
   | `web-app-spec.md` | § 2 table, route column and rows "End-of-meeting callback", "Presentation download" | X-3, X-4 (contracts § 9 routes) |
   | `web-app-spec.md` | W-6 | X-9 (UiText, no `.resx` in v1) |
   | `web-app-spec.md` | § 17 Q-11 default | X-6 (Learning Dashboard kept) |
   | `web-app-spec.md` | § 17 Q-15 default ("strings in `.resx`") | X-9 |
   | `peer-and-routing.md` | P-9.6 | X-5 (15 minutes, as W-64) |
   | `peer-and-routing.md` | Open questions Q-10 | X-5 |
   | `ui-conventions.md` | U-2 route table (casing) | X-4 (lowercase routes, contracts § 9) |
   | `ui-conventions.md` | U-2.1 "MUST return 403" | contracts § 9 (404 for Manage and Admin) |
   | `ui-conventions.md` | § 16 Q-8 | X-7 (20, not 50) |
   | `ui-conventions.md` | § 16 Q-13 | X-8 (at most 20 results) |
   | `ui-conventions.md` | § 16 Q-18 | X-9 (catalogue texts in `UiText`; other labels in views) |
   | `bbb-integration.md` | § 5 heading "Configuration (`Bbb` section, proposed)" | X-11 (`Meet:Bbb`) |

   X-10, X-12 … X-15, X-17 … X-19 add decisions without contradicting an ai_doc passage; they need no note.
   Check with `grep -nF "**Superseded by contracts" PRPs/ai_docs/*.md` (20 lines; `contracts.md` itself only mentions the phrase without the bold marker).

2. **CREATE** `global.json`:
   ```json
   { "sdk": { "version": "10.0.400", "rollForward": "latestFeature" } }
   ```
   `10.0.400` is the installed feature band (SDK 10.0.404, § 8 Q1). `latestFeature` accepts 10.0.4xx and later
   10.0 bands, never 11. Check: `dotnet --version` prints `10.0.404`.

3. **CREATE** `NuGet.config` — `<clear />` then `nuget.org` only. Package restore happens in the lab (internet);
   site VMs never restore (`CLAUDE.md` air-gap rules; the image is built in the lab, PRP 21).

4. **CREATE** `Directory.Packages.props`:
   ```xml
   <Project>
     <PropertyGroup>
       <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
       <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
     </PropertyGroup>
     <ItemGroup>
       <!-- One patch for every Microsoft 10.0.x package: the installed runtime (contracts § 2.1). Never below 10.0.13. -->
       <PackageVersion Include="Microsoft.Extensions.Options" Version="10.0.15" />
       <PackageVersion Include="Microsoft.Extensions.Options.ConfigurationExtensions" Version="10.0.15" />
       <PackageVersion Include="Microsoft.Extensions.DependencyInjection.Abstractions" Version="10.0.15" />
       <PackageVersion Include="Microsoft.Extensions.Logging.Abstractions" Version="10.0.15" />
       <PackageVersion Include="Microsoft.Extensions.Http" Version="10.0.15" />
       <PackageVersion Include="System.DirectoryServices.Protocols" Version="10.0.15" />
       <!-- Database (D-110, Doc › Database encryption: how to wire it). NEVER SQLitePCLRaw.bundle_e_sqlite3, NEVER
            Microsoft.EntityFrameworkCore.Sqlite (non-Core): PackageAssets_NoProject_UsesPlaintextSqliteBundle fails. -->
       <PackageVersion Include="Microsoft.EntityFrameworkCore.Sqlite.Core" Version="10.0.15" />
       <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.15" />
       <PackageVersion Include="Microsoft.AspNetCore.DataProtection.EntityFrameworkCore" Version="10.0.15" />
       <PackageVersion Include="SQLite3MC.PCLRaw.bundle" Version="2.7.1" />   <!-- never 2.6.x -->
       <PackageVersion Include="SQLitePCLRaw.core" Version="3.0.5" />
       <!-- Analyzers -->
       <PackageVersion Include="Microsoft.CodeAnalysis.BannedApiAnalyzers" Version="5.6.0" />
       <!-- Tests. xunit v2 only; FluentAssertions 7.x only (Apache-2.0); no mocking library (PRP 01). -->
       <PackageVersion Include="Microsoft.NET.Test.Sdk" Version="17.14.1" />
       <PackageVersion Include="xunit" Version="2.9.3" />
       <PackageVersion Include="xunit.runner.visualstudio" Version="3.1.4" />
       <PackageVersion Include="FluentAssertions" Version="7.2.2" />
       <PackageVersion Include="Microsoft.Extensions.TimeProvider.Testing" Version="10.11.1" />
       <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.15" />
       <PackageVersion Include="AngleSharp" Version="1.x.y" />  <!-- the latest 1.x on nuget.org; record it -->
     </ItemGroup>
   </Project>
   ```
   Before writing, confirm each version exists: `dotnet package search <id> --exact-match` (SDK 10 command). If
   10.0.15 is not the installed runtime any more, use the installed one for **every** Microsoft 10.0.x row.

5. **CREATE** `Directory.Build.props`:
   ```xml
   <Project>
     <PropertyGroup>
       <Version>0.1.0</Version>              <!-- the user's knob; agents never change it (CLAUDE.md) -->
       <Product>Meet</Product>
       <TargetFramework>net10.0</TargetFramework>
       <LangVersion>latest</LangVersion>
       <Nullable>enable</Nullable>
       <ImplicitUsings>enable</ImplicitUsings>
       <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
       <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
       <AnalysisLevel>latest-recommended</AnalysisLevel>
       <GenerateDocumentationFile>true</GenerateDocumentationFile>   <!-- G6 -->
       <NoWarn>$(NoWarn);CS1591</NoWarn>
       <Deterministic>true</Deterministic>
       <SatelliteResourceLanguages>en</SatelliteResourceLanguages>
       <InvariantGlobalization>false</InvariantGlobalization>       <!-- time zones by IANA id (PRP 02) -->
     </PropertyGroup>
     <PropertyGroup Condition="$(MSBuildProjectName.EndsWith('.Tests'))">
       <IsPackable>false</IsPackable>
       <IsTestProject>true</IsTestProject>
       <NoWarn>$(NoWarn);CA1707</NoWarn>                              <!-- G4 -->
     </PropertyGroup>
     <!-- Banned APIs for shipping code only: projects under <repo>/src/ (anchored to this file's folder). -->
     <PropertyGroup>
       <IsShippingProject Condition="$([MSBuild]::EnsureTrailingSlash('$(MSBuildProjectDirectory)').Replace('\','/').StartsWith('$(MSBuildThisFileDirectory.Replace('\','/'))src/', StringComparison.OrdinalIgnoreCase))">true</IsShippingProject>
     </PropertyGroup>
     <ItemGroup Condition="'$(IsShippingProject)' == 'true'">
       <PackageReference Include="Microsoft.CodeAnalysis.BannedApiAnalyzers" PrivateAssets="all" />
       <AdditionalFiles Include="$(MSBuildThisFileDirectory)BannedSymbols.txt" />
     </ItemGroup>
   </Project>
   ```
   PRP 01 adds the `RunSettingsFilePath` property for test projects; leave it out here.

6. **CREATE** `BannedSymbols.txt` (G9: whole types, or every overload with its parameter list):
   ```
   P:System.DateTime.Now;Inject TimeProvider (CLAUDE.md, contracts C-6)
   P:System.DateTime.UtcNow;Inject TimeProvider (CLAUDE.md, contracts C-6)
   P:System.DateTime.Today;Inject TimeProvider (CLAUDE.md, contracts C-6)
   P:System.DateTimeOffset.Now;Inject TimeProvider (CLAUDE.md, contracts C-6)
   P:System.DateTimeOffset.UtcNow;Inject TimeProvider (CLAUDE.md, contracts C-6)
   M:System.Threading.Thread.Sleep(System.Int32);Use await Task.Delay(TimeSpan, TimeProvider, CancellationToken)
   M:System.Threading.Thread.Sleep(System.TimeSpan);Use await Task.Delay(TimeSpan, TimeProvider, CancellationToken)
   T:System.Diagnostics.Process;Host metrics come from /proc (P-12.1); Meet never starts processes
   T:System.Diagnostics.PerformanceCounter;Host metrics come from /proc (P-12.1)
   T:System.Console;No console output in src: log through ILogger; command modes write to a TextWriter given by Program.cs
   M:System.Environment.SetEnvironmentVariable(System.String,System.String);On Unix native libraries never see it; set variables in compose (PRP 00 G19)
   M:System.Environment.SetEnvironmentVariable(System.String,System.String,System.EnvironmentVariableTarget);On Unix native libraries never see it (PRP 00 G19)
   ```
   `T:System.Console` is stricter than "no `Console.WriteLine`" (one line instead of 35 overloads, G9). The single
   place that needs `Console.Out` — `Program.cs` handing a writer to a command mode (PRP 03, 06) — wraps that one
   line in `#pragma warning disable RS0030 // command-mode output, see BannedSymbols.txt` / `restore`.

7. **CREATE** `.editorconfig` — Microsoft C# conventions plus the house rules:
   - `[*]`: `root = true`, `charset = utf-8`, `end_of_line = lf`, `indent_style = space`, `indent_size = 4`,
     `insert_final_newline = true`, `trim_trailing_whitespace = true`.
   - `[*.{xml,csproj,props,targets,config,json,yml,yaml,runsettings}]` and `[*.md]`: `indent_size = 2`
     (`*.md`: `trim_trailing_whitespace = false`).
   - `[*.{sh,bats}]`: `indent_size = 2` (house shell style; shellcheck does not care).
   - `[*.cs]`: file-scoped namespaces (error), usings outside namespace (error), `dotnet_sort_system_directives_first
     = true`, braces on new lines, `var` when the type is apparent (suggestion), C# keyword types
     (`dotnet_style_predefined_type_for_locals_parameters_members = true:error`, `…_for_member_access =
     true:error`), no `this.` (error), `IDE0005`, `IDE0055`, `IDE0161` as errors.
   - Naming rules in **this order** (G7): interfaces `I` + PascalCase (error); `const` fields PascalCase (error);
     private static fields `s_` + camelCase (error); private fields `_` + camelCase (error). No PascalCase rule for
     methods (it would reject `Method_Condition_Expectation`; CA1707 is off only in tests).
   - `[**/Migrations/*.cs]`: `generated_code = true`, `dotnet_analyzer_diagnostic.severity = none`,
     `dotnet_diagnostic.IDE0055.severity = none` (PRP 03's dotnet-ef output).

8. **CREATE** `.gitignore` (`dotnet new gitignore`, then append):
   ```gitignore
   # Meet
   /artifacts/
   *.db
   *.db-wal
   *.db-shm
   /deploy/**/*.rendered
   /deploy/sites/*.local.env
   *.pem
   *.key
   ```
   No secret, key or production `site.env` ever enters git (`CLAUDE.md` › *Lab-only data*). PRP 18's committed lab
   `lab-x.env`/`lab-y.env` hold sample values only and are not ignored.

9. **CREATE** `.gitattributes`:
   ```gitattributes
   * text=auto eol=lf
   *.sh text eol=lf
   *.bats text eol=lf
   *.cfg text eol=lf
   *.template text eol=lf
   Dockerfile text eol=lf
   *.png binary
   *.db binary
   ```
   Then `git add --renormalize .` once (G15). Contracts § 2.2: "CRLF not used".

10. **CREATE** the solution and projects (G1, G2): `dotnet new sln -n Meet -f sln`; `dotnet new classlib` for
    `src/Meet.Core`, `Meet.Bbb`, `Meet.Directory`, `Meet.Data`, `Meet.Peer` and `tests/Meet.Testing`; `dotnet new web`
    for `src/Meet.Web`; `dotnet new xunit` for the six `tests/Meet.*.Tests`. Delete `Class1.cs` and `UnitTest1.cs`.
    `dotnet sln Meet.sln add` all 13. Then **rewrite every `.csproj` wholesale**:

    | Project | SDK | References (ProjectReference / PackageReference, no versions) |
    | --- | --- | --- |
    | `src/Meet.Core` | `Microsoft.NET.Sdk` | packages: `Microsoft.Extensions.Options`, `Microsoft.Extensions.DependencyInjection.Abstractions`, `Microsoft.Extensions.Logging.Abstractions` — nothing else, ever (C-4) |
    | `src/Meet.Bbb` | `Microsoft.NET.Sdk` | `Meet.Core` |
    | `src/Meet.Directory` | `Microsoft.NET.Sdk` | `Meet.Core` |
    | `src/Meet.Data` | `Microsoft.NET.Sdk` | `Meet.Core` |
    | `src/Meet.Peer` | `Microsoft.NET.Sdk` | `Meet.Core` |
    | `src/Meet.Web` | `Microsoft.NET.Sdk.Web` | `Meet.Core`, `Meet.Bbb`, `Meet.Directory`, `Meet.Data`, `Meet.Peer` |
    | `tests/Meet.Testing` | `Microsoft.NET.Sdk` | `Meet.Web` (and through it all of `src`); packages `xunit`, `FluentAssertions`; `<FrameworkReference Include="Microsoft.AspNetCore.App" />` |
    | `tests/Meet.<X>.Tests` (6) | `Microsoft.NET.Sdk` | `src/Meet.<X>`, `tests/Meet.Testing`; packages `Microsoft.NET.Test.Sdk`, `xunit`, `xunit.runner.visualstudio`, `FluentAssertions` |

    Edge projects get their own packages from the PRP that fills them (03, 04, 05, 09). Each `src` project except
    `Meet.Web` gets `<InternalsVisibleTo Include="Meet.<X>.Tests" />`. `tests/Meet.Testing` is not a test project
    (its name does not end in `.Tests`).

11. **CREATE** `AssemblyMarker.cs` in the root folder of each of the 7 non-test projects (namespace = project name).

12. **CREATE** `src/Meet.Web/Program.cs` (above). Delete the template's `app.MapGet("/", …)`, `appsettings*.json`
    stay as the template wrote them but with no settings beyond `Logging` (PRP 06 owns their content). Keep
    `Properties/launchSettings.json` but remove the `https` profile (the user listener is plain HTTP behind HAProxy,
    contracts § 3.13).

13. **CREATE** `tests/Meet.Web.Tests/Architecture/ArchitectureTests.cs` and
    `tests/Meet.Web.Tests/Architecture/PackageAssetsTests.cs` (pseudocode below; test list in § 6), plus an internal
    `tests/Meet.Web.Tests/Architecture/RepositoryRoot.cs` helper (walk up to `Meet.sln`, G13). PRP 01's
    `SourceScanner` will offer the same root lookup; when it lands, PRP 01 replaces this helper with it.

14. **RUN** `dotnet format Meet.sln` once in fix mode (G3), then `dotnet build Meet.sln -warnaserror`.

15. **CREATE** the `deploy/` skeleton (contracts § 10). One `README.md` per folder, three to six lines: purpose,
    owner PRP, the rule ids it implements, "nothing here runs until PRP NN fills it".

    | Folder | Owner | README says |
    | --- | --- | --- |
    | `deploy/upstream/` | 18 | bbb-docker lock, committed compose, image lock (D-10, D-14, D-15) |
    | `deploy/sites/` | 18 | per-site non-secret values, lab samples only (D-12, D-80) |
    | `deploy/bbb/` and `deploy/bbb/overrides/` | 18 | `.env` template, override register O-1 … O-7 (D-11, D-20) |
    | `deploy/host/` | 19 | VM preparation (D-60 … D-68) |
    | `deploy/cis/` | 19 | CIS exceptions and tailoring (D-69) |
    | `deploy/hyperv/` | 19 | reference VM settings for [infra] (deployment § 11) |
    | `deploy/lab/` | 19 (proofs: 22) | lab router, DNS, AD seed (D-90 … D-92) |
    | `deploy/haproxy/` | 20 | front door (D-30 … D-38, X-1) |
    | `deploy/meet/` | 21 | Dockerfile, compose, site settings template (D-100 … D-104) |
    | `deploy/scripts/` | 21 (lib: 00) | site scripts (R-1, D-95); `lib/common.sh` shared by all |
    | `deploy/bundle/` | 23 | offline bundle (D-81 … D-86) |
    | `deploy/tests/` | 01 | bats tests for pure shell functions |

16. **CREATE** `deploy/scripts/lib/common.sh` (pseudocode below). `# shellcheck shell=bash` first line, no exec bit
    (sourced only), guarded against double sourcing.

17. **CREATE** `tools/check-shell.sh`, `tools/check-all.sh` (pseudocode below) and `tools/README.md` (how to install
    shellcheck and bats on the workstation, the versions used, how to run on Windows: `bash tools/check-all.sh` from
    Git Bash). `git update-index --chmod=+x tools/check-shell.sh tools/check-all.sh` (G16).

18. **RUN** the validation loop (§ 6). Then add, build and remove a forbidden `ProjectReference` (`Meet.Data` →
    `Meet.Bbb`) to see `ArchitectureTests` fail once; record that you did it in *Deviations* (one line).

### Pseudocode for the non-obvious parts

```csharp
// tests/Meet.Web.Tests/Architecture/ArchitectureTests.cs
// Locked graph (contracts § 2.3). Metadata proves the NEGATIVE directions (G8); csproj text proves the graph.
private static readonly Dictionary<string, string[]> s_lockedProjectReferences = new()
{
    ["Meet.Core"] = [],
    ["Meet.Bbb"] = ["Meet.Core"],
    ["Meet.Directory"] = ["Meet.Core"],
    ["Meet.Data"] = ["Meet.Core"],
    ["Meet.Peer"] = ["Meet.Core"],
    ["Meet.Web"] = ["Meet.Bbb", "Meet.Core", "Meet.Data", "Meet.Directory", "Meet.Peer"],
};
private static readonly string[] s_edgeProjects = ["Meet.Bbb", "Meet.Directory", "Meet.Data", "Meet.Peer", "Meet.Web"];
private static readonly string[] s_coreAllowedPackages =
    ["Microsoft.Extensions.Options", "Microsoft.Extensions.DependencyInjection.Abstractions", "Microsoft.Extensions.Logging.Abstractions"];

[Fact] ProjectReferences_MatchLockedDirection():
    foreach (name, expected) in s_lockedProjectReferences:
        XDocument.Load(root/src/name/name.csproj).Descendants("ProjectReference")
            .Select(Include → Path.GetFileNameWithoutExtension) ordered  == expected ordered

[Fact] CoreAssembly_ReferencesNoEdgeProject():
    typeof(Meet.Core.AssemblyMarker).Assembly.GetReferencedAssemblies() names ∩ s_edgeProjects == ∅
    and none starts with "Microsoft.AspNetCore", "Microsoft.EntityFrameworkCore", "System.DirectoryServices", "System.Net.Http"

[Fact] CoreProject_ReferencesOnlyAllowedPackages():
    csproj PackageReference Includes ⊆ s_coreAllowedPackages   // C-4

[Theory] EdgeAssembly_DoesNotReferenceOtherEdgeProjects(edge in Bbb, Directory, Data, Peer):
    referenced names ∩ (s_edgeProjects − edge) == ∅

[Fact] TestingProject_IsNotReferencedBySrc():
    no src csproj has a ProjectReference to Meet.Testing or any *.Tests

// PackageAssetsTests.cs  — "Doc › Database encryption: how to wire it": the CI check.
private static readonly string[] s_forbiddenPackages = ["SQLitePCLRaw.bundle_e_sqlite3", "Microsoft.EntityFrameworkCore.Sqlite"];
[Fact] PackageAssets_NoProject_UsesPlaintextSqliteBundle():
    files = Directory.EnumerateFiles(root/src and root/tests, "project.assets.json", AllDirectories)
    files.Should().NotBeEmpty()                                      // proves restore ran (G13)
    foreach file: JsonDocument → "libraries" object property names, each "Id/Version"
        id = name[..name.IndexOf('/')]
        id must not equal (OrdinalIgnoreCase) any s_forbiddenPackages
        // exact id match: "Microsoft.EntityFrameworkCore.Sqlite.Core" is allowed, ".Sqlite" is not
    failure message names the project folder and the package
```

```bash
# deploy/scripts/lib/common.sh  (sourced; never executed)
# shellcheck shell=bash
[[ -n "${MEET_COMMON_SH:-}" ]] && return 0
MEET_COMMON_SH=1
set -euo pipefail

log()  { printf '%s %s: %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "${MEET_SCRIPT_NAME:-${0##*/}}" "$*" >&2; }
die()  { local code=1; [[ "${1:-}" =~ ^[0-9]+$ ]] && { code=$1; shift; }; log "ERROR: $*"; exit "$code"; }
require_root() { [[ ${EUID} -eq 0 ]] || die "run as root (sudo)"; }
require_cmd()  { local c; for c in "$@"; do command -v "$c" >/dev/null 2>&1 || die "missing command: $c"; done; }

# load_site_env <file> [REQUIRED_VAR...]
#   Parses KEY=VALUE lines without executing them (no `source`): blank lines and '#' comments skipped; a key must
#   match ^[A-Z][A-Z0-9_]*$; a value may be bare or wrapped in single or double quotes, and must not contain
#   '$(', '`' or an unquoted '$'. Anything else → die with the file and line number. Each pair is exported.
#   Then every REQUIRED_VAR must be set and non-empty, else die naming the missing ones (all at once).
#   Never logs values (some files sit next to secrets).

# render_template <template> <output> VAR [VAR...]
#   require_cmd envsubst; each VAR must be set and non-empty (die listing all missing);
#   fmt = '${VAR1} ${VAR2} ...'   (explicit SHELL-FORMAT, G18)
#   tmp = "$(mktemp "$(dirname "$output")/.render.XXXXXX")"; envsubst "$fmt" <"$template" >"$tmp"
#   if any '${VARn}' of the list is still in $tmp → die (a typo in the template)
#   if [[ -f $output ]] && cmp -s "$tmp" "$output" → rm "$tmp"; log "unchanged: $output"; return 0
#   chmod --reference="$output" "$tmp" 2>/dev/null || chmod 0644 "$tmp"; mv -f "$tmp" "$output"; log "written: $output"
#   (re-running changes nothing: idempotent and it says so — CLAUDE.md shell bullet)
#   Values are never logged (a value may be a secret-derived string).

# confirm_sha <file> <expected-sha256-hex>
#   require_cmd sha256sum; actual=$(sha256sum "$file" | cut -d' ' -f1)
#   [[ ${actual,,} == "${2,,}" ]] || die "checksum mismatch: $file"; log "checksum ok: $file"
```

```bash
# tools/check-shell.sh  (run from anywhere; cds to the repo root)
#!/usr/bin/env bash
set -euo pipefail
cd "$(git rev-parse --show-toplevel)"
command -v shellcheck >/dev/null || { echo "shellcheck not installed; see tools/README.md" >&2; exit 2; }
mapfile -t files < <(git ls-files -co --exclude-standard -- 'deploy/**/*.sh' 'deploy/*.sh' 'tools/*.sh')
# CRLF guard (G15)
if grep -l $'\r' "${files[@]}"; then echo "CRLF line endings in the files above" >&2; exit 1; fi
shellcheck -x --severity=style "${files[@]}"
if [[ -d deploy/tests ]] && compgen -G 'deploy/tests/*.bats' >/dev/null; then
  command -v bats >/dev/null || { echo "bats not installed; see tools/README.md" >&2; exit 2; }
  bats --recursive deploy/tests
fi

# tools/check-all.sh
#!/usr/bin/env bash
set -euo pipefail
cd "$(git rev-parse --show-toplevel)"
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
dotnet test Meet.sln -c Release --no-restore
tools/check-shell.sh
```

### Integration points
| Concern | Change |
| --- | --- |
| Packages | Every later PRP adds `PackageReference`s without versions; a new package means a new `PackageVersion` row with a justification comment (user's global rule: justify every dependency) |
| Banned APIs | Applies to `src/**` only; a necessary exception is one `#pragma warning disable RS0030 // reason` line pair |
| `Program.cs` | 03 adds `maintenance` mode and the database initialiser; 06 builds the real host; 07–09 extend (contracts § 3.13) |
| Shell | Every script in 18–23 starts `#!/usr/bin/env bash`, `set -euo pipefail`, `# shellcheck source=deploy/scripts/lib/common.sh`, `source "$(dirname "${BASH_SOURCE[0]}")/…/lib/common.sh"` |
| Tests | PRP 01 adds `RunSettingsFilePath`, `Meet.Testing` helpers, the bats harness; `check-shell.sh` already runs `deploy/tests/*.bats` when they exist |

## 6. Validation loop

Conforms to PRP 01 (testing strategy) for naming; PRP 01 itself runs after this PRP.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
tools/check-shell.sh            # shellchecks deploy/scripts/lib/common.sh and tools/*.sh
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `ProjectReferences_MatchLockedDirection` | `Meet.Web.Tests` | each `src` csproj's `ProjectReference`s equal the locked list | contracts § 2.3 |
| `CoreAssembly_ReferencesNoEdgeProject` | `Meet.Web.Tests` | Core metadata names none of Bbb/Directory/Data/Peer/Web, no ASP.NET Core, EF Core, LDAP or `System.Net.Http` | C-4 |
| `CoreProject_ReferencesOnlyAllowedPackages` | `Meet.Web.Tests` | Core csproj packages ⊆ Options + two Abstractions | C-4 |
| `EdgeAssembly_DoesNotReferenceOtherEdgeProjects` (theory, 4 cases) | `Meet.Web.Tests` | Bbb/Directory/Data/Peer never reference each other or Web | § 2.3 |
| `TestingProject_IsNotReferencedBySrc` | `Meet.Web.Tests` | no `src` csproj references `Meet.Testing` or a test project | § 2.2 |
| `PackageAssets_NoProject_UsesPlaintextSqliteBundle` | `Meet.Web.Tests` | no `project.assets.json` lists `SQLitePCLRaw.bundle_e_sqlite3` or `Microsoft.EntityFrameworkCore.Sqlite` | D-110; *Doc › Database encryption: how to wire it* |
| `Program_IsPublicForWebApplicationFactory` | `Meet.Web.Tests` | `typeof(Program).IsPublic` is true (G12) | contracts § 3.14 (06 needs it) |

Each test names its rule in a `// contracts § 2.3` style comment (PRP 01 convention).

```bash
dotnet test Meet.sln -c Release
```

Shell: `common.sh` gets its bats tests in PRP 01 (`deploy/tests/common.bats`), when the harness exists. Until
then, Level 3 below exercises it by hand.

### Level 3 — run it
Workstation:
- [ ] `dotnet run --project src/Meet.Web` starts; `curl -i http://localhost:<port>/` answers `404`.
- [ ] `bash tools/check-all.sh` passes end to end from Git Bash (Windows) and from the Linux lab workstation if
      one is used.
- [ ] Manual `common.sh` smoke test in a scratch folder (Git Bash or WSL):
      ```bash
      source deploy/scripts/lib/common.sh
      printf 'SITE_ID=y\nSITE_NAME="Site Y"\n' > t.env && load_site_env t.env SITE_ID SITE_NAME && echo "$SITE_NAME"
      printf 'a=${SITE_ID} b=$KEEP\n' > t.tmpl && render_template t.tmpl t.out SITE_ID && cat t.out   # a=y b=$KEEP
      render_template t.tmpl t.out SITE_ID                                                           # "unchanged"
      printf 'X=$(id)\n' > bad.env && (load_site_env bad.env) ; echo "exit $?"                         # dies, exit 1
      ```
- [ ] `grep -cF "**Superseded by contracts" PRPs/ai_docs/*.md` sums to 20.

No lab step: nothing here touches a VM.

## 7. Anti-patterns

- Don't create `Meet.slnx` or rename the solution; every command names `Meet.sln`.
- Don't put a `Version=` on a `PackageReference`, or a second version of any Microsoft 10.0.x package.
- Don't add FluentAssertions 8, `xunit.v3`, a mocking library, `SQLitePCLRaw.bundle_e_sqlite3` or
  `Microsoft.EntityFrameworkCore.Sqlite` (non-Core) — ever.
- Don't `NoWarn` an analyzer to get green (except the documented CS1591 and test-only CA1707).
- Don't add placeholder tests or placeholder product code; `Program.cs` stays three lines.
- Don't `source` a site env file in `load_site_env`; parse it. Don't call `envsubst` without a variable list.
- Don't log values in `common.sh` helpers; they may be secret-derived.
- Don't edit ai_doc text beyond the one-line notes; a real conflict not in X-1 … X-19 is a contract gap.
- Don't change `CLAUDE.md` except to fix a command proven wrong; record that in *Deviations*.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Exact SDK patch to pin | no | `global.json` `10.0.400` + `latestFeature` (installed 10.0.404); record `dotnet --version` output in `tools/README.md`. The lab image build (PRP 21) uses the SDK image whose band matches | us (record) |
| 2 | shellcheck version and install method on the workstation (the workstation is Windows 11 with Git Bash; there is no distro package) | no | The current shellcheck release from the package manager of the machine running the checks: `winget install --id koalaman.shellcheck` on Windows, the distro package on a Linux lab workstation; record `shellcheck --version` in `tools/README.md`. Never installed on a site VM | us (record) |
| 3 | AngleSharp version | no | Latest 1.x on nuget.org on the day; record it | us |
| 4 | Should `check-all.sh` also run Lab-trait tests? | no | No; Lab tests run only in the lab with PRP 01's lab runsettings | — |

## Contract gaps raised by this PRP

1. **`Microsoft.Extensions.TimeProvider.Testing` version line.** `contracts.md` § 2.1 lists it as "10.0.x" and
   § 2.1's closing note says every `Microsoft.*` 10.0.x package uses one patch. This package ships from
   dotnet/extensions with its own numbering (NetworkTester uses 10.11.1 on the same SDK); there is no 10.0.15.
   Proposed edit: § 2.1 Tests row "`Microsoft.Extensions.TimeProvider.Testing` 10.x (dotnet/extensions line)",
   and the note "every `Microsoft.*` **runtime-band** package (`Microsoft.Extensions.*` from dotnet/runtime,
   `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`, `System.*`) uses that patch".
2. **`AssemblyMarker` in every project.** § 3.1 lists only `Meet.Core.AssemblyMarker`; PRP 00 creates one per
   non-test project (`Meet.Bbb`, `Meet.Directory`, `Meet.Data`, `Meet.Peer`, `Meet.Web`, `Meet.Testing`).
   Proposed edit: § 3.12/§ 3.13 rows "`AssemblyMarker` (sc, 00) — reflection anchor" per project.
3. **`BannedSymbols.txt` content.** § 2.2 names the file but not the list; this PRP bans `T:System.Console`
   (stricter than "no `Console.WriteLine`") and `Environment.SetEnvironmentVariable` (G19). Proposed: add one line
   to § 2.1 Analyzers row pointing at PRP 00 § 5 task 6 as the list.

## Deviations

(empty — filled while building)
