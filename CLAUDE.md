# Decentralised BBB — Meet and the two-site deployment

An air-gapped BigBlueButton 3.0 deployment (`bigbluebutton/docker` branch `v3.0.39`) on two RHEL Hyper-V VMs,
**X** and **Y**; laptops at site **Z** use VM Y. Each VM runs HAProxy (SNI routing and pass-through), coturn
(forced relay), bbb-docker and **Meet**: an ASP.NET Core Razor Pages web app on .NET 10 with an encrypted SQLite
database (SQLite3 Multiple Ciphers, key from a Docker secret), LDAPS sign-in against System O's AD and roles from
AD groups. The two Meets talk over a **peer API with mutual TLS**; each pulls the other's status about every 15 s
(stale after about 45 s), and a router picks the site for each new meeting. Rooms are one-off: they exist only
while their meeting runs. Recording is never on.

This repo holds the web app **and** every script and config file that builds a site. Development and testing
happen in an internet-connected lab with Claude Code; production engineers install from the installation guide
and an offline bundle, without Claude Code (*Doc › Dev & Test Lab › The approach*).

## Sources of truth (highest first)

`CLAUDE.md` → `PRPs/ai_docs/contracts.md` → `PRPs/ai_docs/web-app-spec.md` → `peer-and-routing.md` ·
`bbb-integration.md` · `deployment.md` → `ui-conventions.md` → `docs/architecture.html` →
`design/meet-canvas/*.dc.html` → `docs/greenlight-comparison.md` (advisory) → the individual PRPs.

Where a PRP disagrees with `contracts.md`, the PRP is wrong. Where two ai_docs disagree, `contracts.md` § 1
(X-1 … X-19) decides. Cite rule ids (`W-62`, `P-9.2`, `B-27`, `D-44`, `U-9.4`, `X-1`) and the design doc as
*Doc › Tab › Section heading* instead of copying text into a second place where it will drift.

## Air-gap rules (never break these)

- **Nothing reaches the internet at runtime.** No CDN, web font, telemetry, NuGet restore, `docker pull`, `dnf`
  repository, public STUN, or link to bigbluebutton.org in anything that runs on a site VM. Every asset the browser
  loads comes from Meet or BBB on the user's own VM.
- **Pinned versions only.** bbb-docker by commit SHA (`deploy/upstream/bbb-docker.lock`); every image by exact tag
  with its image ID in `deploy/upstream/images.lock` (never `:latest`); every NuGet package in
  `Directory.Packages.props`; the SDK in `global.json`. Start containers with
  `docker compose up -d --no-build --pull never`.
- **Never run bbb-docker's `./scripts/setup`** (it fetches the public IP). The `.env` is rendered from
  `deploy/bbb/env.template`.
- **The offline bundle is the only way software crosses the gap** (PRP 23). If a site needs it, the bundle carries it
  and `MANIFEST.tsv` / `SHA256SUMS` list it.
- **Everything goes through the repo.** A VM is changed only by running a script from `deploy/`; never hand-edit a
  VM or the upstream bbb-docker checkout. Re-running a script must be safe (idempotent).
- **Lab-only data.** Use lab AD users, lab certificates, made-up secrets and the sample addresses
  (`10.10.1.10`, `10.20.1.10`, `*.bbb.internal`). Never put production values, real names or secrets in the repo.

## Build, test and format

Run from the repository root. A PRP is not done until these pass.

```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
dotnet test Meet.sln -c Release
tools/check-shell.sh                 # shellcheck every deploy/**/*.sh, then the bats tests in deploy/tests
tools/check-all.sh                   # all of the above
```

- Migrations: only `dotnet tool run dotnet-ef migrations add <Name> -p src/Meet.Data -s src/Meet.Web -o Migrations`
  (local tool from `.config/dotnet-tools.json`). Never hand-write a migration or its designer file.
- Run locally: `dotnet run --project src/Meet.Web` uses `appsettings.Development.json` with the fake directory,
  fake BBB and a temp database (PRP 06/07); nothing local needs a real AD or BBB.
- Image: `docker build -f deploy/meet/Dockerfile -t meet:<version> .` (in the lab).
- Lab: scripts run on the lab VMs over SSH from a clean checkout, Y first, then X. Tests that need the lab carry
  `[Trait("Category", "Lab")]` and are excluded from the default run; integration tests carry
  `[Trait("Category", "Integration")]` and are included.

## Solution layout (details and owners in `contracts.md` § 2, § 10)

```
src/Meet.Core        domain, pure rules, application services, ports, options, UiText (no I/O)
src/Meet.Bbb         BBB API client          src/Meet.Directory   LDAPS
src/Meet.Data        EF Core + SQLite3MC     src/Meet.Peer        peer DTOs + mTLS client
src/Meet.Web         Razor Pages, peer API endpoints, BBB endpoints, background services, composition root
tests/Meet.Testing   shared fakes and helpers; tests/Meet.*.Tests mirror src
deploy/              upstream pins, .env template, overrides, host prep, HAProxy, Meet compose, site scripts, bundle, lab
docs/                design doc, test plan, lab proofs, install guide, runbooks
```

Dependency direction: Bbb, Directory, Data and Peer reference only Core; Web references all; Core references
none of them. Only `src/Meet.Web/Composition/` names concrete implementations.

## Coding conventions

The user's global `~/.claude/CLAUDE.md` rules apply in full: smallest clean change; search before adding any
reusable type (`contracts.md` lists every planned one); no dead code, commented-out blocks, unused usings or debug
output; handle errors explicitly; validate at boundaries; tests for changed behaviour; state what was tested.

- Microsoft C# conventions and `.editorconfig`: PascalCase types and members, camelCase locals and parameters,
  `_camelCase` private fields, `s_camelCase` private statics, `I` prefix, `Async` suffix, C# aliases (`int`,
  `string`), `var` when the type is obvious, no Hungarian notation, no underscores in public names.
- One public type per file, file name = type name, namespace = folder.
- Nullable enabled, warnings as errors, `BannedSymbols.txt` enforced on `src/**`.
- Logging: `[LoggerMessage]` source-generated methods; structured, no secrets; log a failing check once per state
  change, not every cycle.
- Time: inject `TimeProvider`; store UTC `DateTime`; never `DateTime.Now`. Ids are lowercase GUID strings.
- UI: hand-written CSS with tokens from `site.css` `:root` only; plain ES2020 in `wwwroot/js`; no `style=`
  attribute, no inline script, no Node.js toolchain; texts from the W-T catalogue via `Meet.Core.Text.UiText`.
- Shell: Bash with `set -euo pipefail`, source `deploy/scripts/lib/common.sh`, shellcheck clean, LF line endings,
  every step re-runnable and printing what it checked.
- Never bump `<Version>`; commit only when the user asks.

## Security rules

- **No secrets in config or the repo.** Secrets are Docker secret files under `/run/secrets/` (`meet_db_key`,
  `bbb_shared_secret`, `ldap_service_password`, `peer_server_cert/key`, `peer_client_cert/key`), mode 0400, owned by
  the container UID, read through `*File` options. Never environment variables, `appsettings`, images, the bundle or
  logs. Secrets are generated on the VM (`new-secrets.sh`).
- **Never log or display** a user password, room password or attempt, password hash, BBB shared secret, checksum,
  join URL, callback or presentation token, or database key. Passwords live only for the request.
- **Mutual TLS** on every peer call: Kestrel's peer listener requires a client certificate that chains to the
  configured System O CA and names a configured peer (X-1, P-2). The calling side presents its client certificate
  and validates the server against the same trust anchor. Never disable certificate validation, never use the
  container's system store for peers, never trust a forwarded certificate header.
- The receiving site decides roles itself from AD and its own rows (W-17, P-3.2); never trust the caller's claim.
- Every state change is a POST/PUT with anti-forgery (pages) or mTLS (peer); strict CSP; cookies `HttpOnly`,
  `Secure`, `SameSite=Strict`.
- The database is always encrypted (SQLCipher 4 scheme). `SQLitePCLRaw.bundle_e_sqlite3` must never appear;
  start-up refuses a plaintext file or a wrong key.
- Recording is never on: every BBB create sends `record=false` and `allowStartStopRecording=false`.
- Never weaken SELinux (no permissive mode), firewalld or CIS settings to make something work; label, add a minimal
  policy, or record a CIS exception for the client to approve.

## Working with PRPs

Read `PRPs/README.md` first. Execute PRPs in its Index order; never start one whose `depends_on` are not `done`.
Read the PRP top to bottom, then every file its §4 lists (always `contracts.md` first). Follow §5 in order, run §6
until every level passes, tick §1, set `status: done`. A product decision the doc leaves open is in §8 with a
default: proceed on the default and flag it. Items owned by you, security, infra, network, XA/YA/ZA, client, test
or engineer are external dependencies: never do them, never plan them as tasks; record what waits on them under
*Deviations*. When implementation forces a change to a contract or an ai_doc, update that file in the same piece
of work and record it in the PRP's *Deviations*.
