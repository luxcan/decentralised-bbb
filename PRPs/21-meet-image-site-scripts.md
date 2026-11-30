---
id: 21-meet-image-site-scripts
title: Meet container image, site rendering, install and verify scripts
status: ready
depends_on: [09-peer-api-mtls, 18-bbb-docker-pin-env-overrides, 19-vm-preparation-lab-network, 20-haproxy-front-door]
group: 5
milestone: v1
confidence: 6/10
---

# PRP 21 — Meet container image, site rendering, install and verify scripts

> `depends_on`: **09** — Meet has both listeners (user `8080`, peer `8443` with `RequireCertificate`), `--healthcheck`
> and `/healthz` (X-16, PRP 06), reads every secret through `*File` options, and answers `GET /internal/site-status`
> over mutual TLS, so the image can be built and the peer check run. **18** — `images.lock` format and
> `images-lock.sh`, `hygiene.sh`, `render-bbb.sh` (`bbb_env_template_vars`, `bbb_env_secret_vars`,
> `bbb_render_overrides`), `env.template`, the generated compose file, the overrides and `ca-trust.sh`,
> `fetch-bbb-docker.sh --verify-only`, `site.env.template`. **19** — a prepared VM: `/srv/secure` on LUKS2, the D-62
> tree, SELinux labels, Docker with its data-root there, firewalld, and `ensure_file_content` in
> `deploy/host/lib/report.sh`. **20** — `render-haproxy.sh` (`haproxy_render`), `compose.yml`, `certs.sh`, the
> certificate layout under `/srv/secure/certs`.

## 1. Goal

A site is built from the repo (in the lab) or the bundle (in production) by four commands after VM preparation —
`new-secrets.sh`, `render-site.sh`, `install-site.sh`, `verify-site.sh` — and Meet runs as a pinned, scanned,
non-root container image with resource limits, its own bridge network, read-only root, Docker secrets owned by its
UID, and a health check. `install-site.sh` loads every image and checks its ID against `images.lock`, places the
files, starts bbb-docker, then Meet, then HAProxy, waiting for each. `verify-site.sh` runs every D-95 check and
exits non-zero on any failure. `backup-config.sh` saves the configuration without secrets. Done means: lab Y and
then lab X are installed from a clean checkout with these scripts only, `verify-site.sh` is green on both, and each
Meet fetches the other's `site-status` over mutual TLS.

**Definition of done**
- [ ] `deploy/meet/Dockerfile` builds `meet:<version>` from exact `sdk`/`aspnet` 10.0 patch tags; non-root UID 1654; labels with version and git SHA; no CA inside.
- [ ] `deploy/meet/compose.yml` matches D-100 / X-1 / X-16 (§5) and `deploy/meet/appsettings.Site.json.template` holds every per-site key of `contracts.md` §7.
- [ ] `deploy/scripts/new-secrets.sh`, `render-site.sh`, `install-site.sh`, `verify-site.sh`, `backup-config.sh` exist, are idempotent and never print a secret.
- [ ] `images.lock` has `dotnet-sdk`, `dotnet-aspnet` and `meet` rows written from the lab build.
- [ ] Bats: render golden files for lab X and lab Y, secret hygiene, image-ID comparison, redaction; shellcheck clean.
- [ ] Docker-tagged image tests pass in the lab: fresh start → healthy and `meet.db` not plaintext; wrong key → container exits.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3: lab Y then lab X installed from a clean checkout; `verify-site.sh` green on both; results in `docs/test-plan.md`; or listed under *Deviations* with the reason.

## 2. Why

- Operators install a site with a short, checked sequence that fails loudly instead of half-working; the same
  scripts and the same checks run in the lab, in the rehearsal and in production (*Doc › Dev & Test Lab › What the
  engineers receive*).
- The image keeps Meet from starving BBB (*Doc › Architecture › Inside each VM* "Give BBB priority") and keeps the
  database key out of environment variables, images and logs (*Doc › Web App › The database key*).
- Unblocks **22** (lab proofs run on a site built by these scripts: callback, uploads, settings mount, container,
  SQLite3MC in the image), **23** (the bundle carries the image and these scripts; runbooks quote them) and the
  demoable milestone after 21 (*PRPs/README.md*).
- Design: *Doc › Architecture › Inside each VM*; *Doc › Web App › Database: SQLite*, *Encryption at rest* (*The
  database key*, *Database encryption: how to wire it*, *Backups*), *Technology choices*, *Admin page* (Setup);
  *Doc › Checklist › Build lab VM Y from the scripts* (load, place, start, check the API), *› Site X and cross-site*
  "Build VM X from the same scripts", *› Web app* "Container image with resource limits; deploy to lab Y, then lab X",
  "Start-up and CI checks that the database file is really encrypted". Rules D-1, D-13, D-16, D-95, D-100 – D-104,
  D-110 – D-112, D-115, R-1 steps 4–8, §4 start order; X-1, X-12, X-16, X-17; canvas `AdminSetup.dc.html`.

## 3. Scope

**In scope**
- `deploy/meet/Dockerfile`, `deploy/meet/compose.yml`, `deploy/meet/appsettings.Site.json.template`.
- `deploy/scripts/new-secrets.sh`, `render-site.sh`, `install-site.sh`, `verify-site.sh`, `backup-config.sh`.
- Pure helpers in `deploy/scripts/lib/site.sh` (see *Contract gaps*), and an extension of PRP 18's
  `images-lock.sh` (`images_lock_upsert`).
- `images.lock` rows `dotnet-sdk`, `dotnet-aspnet`, `meet`; `site.env.template` PRP 21 section and lab values.
- Bats tests, fixtures, golden files; docker-tagged image tests; lab cases in `docs/test-plan.md`.

**Explicitly out of scope** (and the PRP that owns it instead)
- Application code: listeners, `--healthcheck`, start-up encryption check, `maintenance backup|verify|rekey` — **PRPs
  03, 06, 09** (this PRP only runs them).
- VM preparation, LUKS, firewalld, SELinux labels — **PRP 19**. CSRs and certificate placement — **PRP 20**.
- bbb-docker pin, overrides, `env.template` content — **PRP 18**.
- Lab proofs (callback L-1/L-2, `bbb-html5.yml` mount L-3, SQLite3MC/Zetetic D-112, backup/rekey with WAL T-8) —
  **PRP 22** records them; this PRP provides the site they run on.
- `verify-bundle.sh` and making `install-site.sh` refuse a bad bundle — **PRP 23** (it extends `install-site.sh`).
- Install guide and runbooks text — **PRP 23**. Off-VM backup copies — [infra].

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Lab VMs X and Y created and prepared (PRP 19 on [infra]'s VMs) | infra | Bats and image tests run; Level 3 waits |
| Lab certificates: `x`/`y`/`meet` from the BBB Web CA, `webapp-*` server + client from the System O CA, CA bundle | security (lab: infra) | `install-site.sh` stops at "certificates not placed (R-1 step 5)" |
| AD read-only service account and its password; admin and organiser groups; DCs reachable on 636 | AD team / you | `new-secrets.sh --ldap-password` waits; Meet starts but sign-in fails (health stays OK, X-16) |
| DNS views (D-50), firewall rules VM↔VM 443 without TLS inspection | network (lab: infra) | `verify-site.sh` reports the DNS and peer checks as failed |
| Escrow channel for the shared `TURN_SECRET` to the second site | security | Lab copies the lab secret by SSH between lab VMs |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Meet compose values, configuration, secrets, trust | `PRPs/ai_docs/deployment.md` D-100 – D-104 |
| Secrets generation and the shared TURN secret | `deployment.md` D-13 |
| Start order and start command | `deployment.md` §4, D-16 |
| Install steps | `deployment.md` R-1 steps 4–8; upgrade mode R-2 |
| Checks | `deployment.md` D-95, D-58, D-111, D-23, D-11.2 |
| Database file, key, backups, config backup | `deployment.md` D-110 – D-115 |
| Peer path, secrets, health, forwarded headers | `contracts.md` X-1, X-12, X-16, X-17 |
| Every configuration key and secret | `contracts.md` §7 |
| Paths and container mounts | `contracts.md` §10 (last paragraph) |
| BBB settings Meet needs (`ApiBaseUrl`, `CallbackBaseUrl`, logos) | `bbb-integration.md` §5, §4.1 |
| Peer configuration shape | `peer-and-routing.md` P-18, P-2.2 – P-2.4 |
| Design doc | `docs/architecture.html` › Architecture › "Inside each VM"; Web App › "Database: SQLite", "Encryption at rest" › "The database key", "Database encryption: how to wire it", "Backups"; › "Technology choices"; › "Admin page"; Checklist › "Build lab VM Y from the scripts", "Site X and cross-site meetings (lab)", "Web app (in the lab)" |
| Canvas | `design/meet-canvas/AdminSetup.dc.html` — Versions `Meet 1.4.0 · BBB 3.0.39`, certificate expiry columns, limits, groups (values this PRP renders) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Security rules (secrets only as files, never logged), air-gap rules, start command |
| `PRPs/ai_docs/contracts.md` §7, §10 | Keys, secrets, mounts, owners |
| `src/Meet.Web/Program.cs`, `Hosting/KestrelSetup.cs`, `Hosting/HealthCheckCommand.cs`, `Maintenance/MaintenanceCommand.cs` | How the app reads `/run/config/appsettings.Site.json`, which ports it binds, what `--healthcheck` calls |
| `src/Meet.Web/appsettings.json` (PRP 06) | Defaults; the site file only overrides per-site keys |
| `Directory.Build.props` (`<Version>`), `global.json`, `Directory.Packages.props`, `NuGet.config` | Image version, SDK band, restore |
| `deploy/scripts/lib/common.sh`, `deploy/host/lib/report.sh`, `deploy/scripts/lib/{hygiene,images-lock,certs}.sh`, `deploy/bbb/lib/render-bbb.sh`, `deploy/haproxy/lib/render-haproxy.sh` | Every function this PRP reuses — do not re-implement any of them |
| `deploy/sites/lab-x.env`, `lab-y.env` | Inputs of the golden tests |

### Library / image notes (pinned)
- **.NET 10 images**: `mcr.microsoft.com/dotnet/sdk:10.0.<patch>` (build stage) and
  `mcr.microsoft.com/dotnet/aspnet:10.0.<patch>` (runtime), the patch matching `global.json`/`Directory.Packages.props`
  (PRP 00). Exact tags in the Dockerfile `ARG`s and `images.lock`. The images define `APP_UID=1654` and user `app`;
  `USER $APP_UID` is expanded at build time (image `Config.User` = `1654`). The aspnet image sets
  `ASPNETCORE_HTTP_PORTS=8080`; Kestrel endpoints configured in code take precedence.
- **OpenLDAP client library** for `System.DirectoryServices.Protocols` on Linux: package name depends on the base
  image's distribution release (read `/etc/os-release` of the pinned aspnet image; e.g. `libldap-2.5-0` on Debian 12,
  `libldap2` on Debian 13 / Ubuntu 24.04). Installed in the runtime stage during the lab build only.
- **Docker Engine / Compose v2** (PRP 19's version): `docker build --build-arg`, `docker image inspect --format
  '{{.Id}}' '{{.Config.User}}' '{{json .Config.Labels}}'`, `docker load -i`, `docker compose -p <project> -f <file>
  --env-file <file> up -d --no-build --pull never`, compose `secrets:` with `file:`, `healthcheck`, `read_only`,
  `tmpfs`, `cap_drop`, `security_opt`, `cpus`, `mem_limit`, `pids_limit`, `networks.ipam.config.subnet/gateway`.
- **OpenSSL / curl** on RHEL 9: `openssl rand -hex 32`, `curl --cert --key --cacert --resolve -K -`,
  `openssl s_client`, `sha256sum`.
- Air gap: on a site VM nothing here pulls, builds or restores. `docker build` and NuGet/apt access happen only in
  the lab.

### Known gotchas
```
# CRITICAL G1: D-103 — Compose file-based secrets are BIND MOUNTS: the file keeps its host owner and mode, and the
#   compose `uid`/`gid`/`mode` keys are ignored outside Swarm. Each Meet secret file must be owned by the image UID
#   (read it from the image: `docker image inspect -f '{{.Config.User}}' meet:<v>`; must be numeric) with mode 0400,
#   labelled container_file_t (PRP 19). Otherwise Meet fails at start with "cannot read /run/secrets/…".
# CRITICAL G2: never add a `# syntax=docker/dockerfile:…` line: BuildKit would pull a frontend image from Docker Hub.
#   The built-in frontend supports multi-stage, ARG before FROM and RUN --mount=type=cache.
# CRITICAL G3: no CA in the image (D-104): the lab and production CAs differ. Trust comes from
#   SSL_CERT_FILE=/run/config/ca-bundle.pem (OpenSSL, honoured by .NET on Linux) AND
#   LDAPTLS_CACERT=/run/config/ca-bundle.pem (libldap, used by LDAPS sign-in, ignores SSL_CERT_FILE — PRP 04 G3).
#   Without LDAPTLS_CACERT every sign-in fails closed as "directory unavailable". Never run update-ca-certificates
#   at runtime (read-only root, non-root user).
# CRITICAL G4: X-17 — Meet sees HAProxy's connections (from 127.0.0.1-published ports) as coming from the bridge
#   GATEWAY. Pin it: compose sets ipam `gateway` explicitly, and render writes the same address to
#   Meet:Web:KnownProxies. A drifting gateway = Meet ignores X-Forwarded-For and rate-limits every user as one address.
# CRITICAL G5: verifying BBB with a signed getMeetings must not expose the shared secret or the checksum: no
#   `echo $secret`, no checksum on a command line (visible in `ps`). Compute with printf (builtin) | sha256sum, and
#   give curl the URL through `-K -` (config on stdin). Never print the URL.
# CRITICAL G6: rendering a JSON template with envsubst breaks on a value containing `"` or `\` (a DN can). Render
#   JSON-escaped values (`json_string`) and arrays (`json_array_from_csv`), then validate the output with
#   `python3 -m json.tool` (platform-python is on RHEL 9) before replacing the live file.
# CRITICAL G7: image ids depend on Docker's image store (PRP 18 G6). install-site.sh refuses when `docker version`
#   / storage driver differ from the images.lock header, so a mismatch is reported as "Docker differs from the lab",
#   not as 30 confusing id mismatches.
# CRITICAL G8: `docker compose up` for bbb-docker must run in /srv/secure/bbb-docker (project dir = .env +
#   docker-compose.yml + docker-compose.override.yml). Meet and HAProxy use their own projects (`-p meet`,
#   `-p meet-haproxy`) so `down` on one never touches the others.
# CRITICAL G9: Meet starts before HAProxy (D §4), so its first local-monitor checks of https://<site>.bbb.internal
#   fail until HAProxy is up. That is expected; Meet's health (X-16) does not depend on BBB, AD or the peer. Wait for
#   Docker's health status, not for BBB status.
# CRITICAL G10: the read-only root needs a tmpfs /tmp (the .NET diagnostics IPC socket and temp files). Presentations
#   live under /data (B-36), backups under /backups; nothing else is written.
# CRITICAL G11: Meet:DisplayTimeZone other than UTC needs tzdata in the image; the test
#   MeetImage_Zoneinfo_IsPresent checks /usr/share/zoneinfo exists.
# CRITICAL G12: re-running install must not regenerate or overwrite secrets, and must not restart a healthy container
#   whose config did not change. new-secrets.sh never overwrites (rotation writes NAME.new, R-5); render writes only
#   changed files (ensure_file_content); `up -d` recreates only changed services.
# CRITICAL G13: secrets of BBB (.env) and of Meet are different files with different owners: bbb_shared_secret is read
#   by BOTH render (root, into .env) and Meet (UID 1654). Root can read a 0400 file owned by 1654 (DAC override), so
#   chown it to 1654 and keep 0400.
# NOT problems — do not defend against them:
#   - Docker's embedded DNS forwards Meet's lookups to the VM's resolvers, so Meet resolves *.bbb.internal through the
#     site's DNS view without per-container DNS settings (D-50 note).
#   - The healthcheck starts a short-lived `dotnet` process every 30 s; it fits inside mem_limit 2g.
```

## 5. Implementation blueprint

### Contracts used and created
No new C# types. Meet's command-line contract (PRPs 03, 06; `contracts.md` §3.13) used here:
```text
dotnet /app/Meet.Web.dll                         # normal start (Program.cs, PRP 00/06)
dotnet /app/Meet.Web.dll --healthcheck           # exit 0 when GET http://127.0.0.1:8080/healthz is 200 (X-16)
dotnet /app/Meet.Web.dll maintenance backup      # D-113/D-114, used before an upgrade (R-2)
```

Shell contracts:
```bash
# deploy/scripts/lib/site.sh  (created here; pure)
site_required_keys                      # all keys render needs (D-12 + 19/20/21 sections)
subnet_gateway CIDR                     # 172.31.250.0/24 → 172.31.250.1 (validated, /16../29)
json_string VALUE                       # JSON string literal with " \ and control chars escaped
json_array_from_csv CSV                 # ["a","b"]
secret_file_for VAR                     # SHARED_SECRET → /srv/secure/secrets/bbb_shared_secret;
                                        # other BBB secrets → /srv/secure/secrets/bbb/<lowercase name>
meet_secret_names                       # meet_db_key bbb_shared_secret ldap_service_password peer_server_cert
                                        # peer_server_key peer_client_cert peer_client_key (contracts §7)
redact_env FILE SECRET_VARS…            # prints FILE with each secret value replaced by <secret:NAME>
sqlite_header_is_plaintext FILE         # exit 0 when the first 16 bytes are "SQLite format 3\0" (D-111)
bbb_get_meetings_checksum SECRET_FILE   # prints sha256("getMeetings" + "" + secret) without the secret touching argv
check_line STATUS NAME DETAIL           # "PASS|FAIL  name  detail" (verify-site output format)
# deploy/scripts/lib/images-lock.sh  (PRP 18's file, extended here)
images_lock_upsert LOCK SERVICE REF ID DIGEST SOURCE   # replace or append one row, keep header and sort order
```

### `deploy/meet/Dockerfile` — shape
```dockerfile
ARG SDK_IMAGE=mcr.microsoft.com/dotnet/sdk:10.0.<patch>
ARG ASPNET_IMAGE=mcr.microsoft.com/dotnet/aspnet:10.0.<patch>

FROM ${SDK_IMAGE} AS build
WORKDIR /src
COPY global.json Directory.Build.props Directory.Packages.props NuGet.config BannedSymbols.txt .editorconfig Meet.sln ./
COPY src/ src/
RUN --mount=type=cache,target=/root/.nuget/packages dotnet restore src/Meet.Web/Meet.Web.csproj
ARG VERSION
ARG GIT_SHA
RUN --mount=type=cache,target=/root/.nuget/packages \
    dotnet publish src/Meet.Web/Meet.Web.csproj -c Release -o /app --no-restore -p:UseAppHost=false \
      -p:SourceRevisionId=${GIT_SHA}

FROM ${ASPNET_IMAGE} AS final
ARG LIBLDAP_PACKAGE
RUN apt-get update && apt-get install -y --no-install-recommends ${LIBLDAP_PACKAGE} && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /app ./
ARG VERSION
ARG GIT_SHA
LABEL org.opencontainers.image.title="meet" org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}"
USER $APP_UID
EXPOSE 8080 8443
ENTRYPOINT ["dotnet", "/app/Meet.Web.dll"]
```
A `.dockerignore` at the repo root (build context = repo root) excludes `tests/`, `deploy/`, `docs/`, `design/`,
`PRPs/`, `**/bin`, `**/obj`, `.git`.

### `deploy/meet/compose.yml` — shape
```yaml
name: meet
services:
  meet:
    image: ${MEET_IMAGE:?}                       # meet:<version>, from images.lock via compose.env
    container_name: meet
    networks: [meet]
    ports: ["127.0.0.1:5000:8080", "127.0.0.1:5001:8443"]      # user, peer (X-1)
    cpus: 2.0
    mem_limit: 2g
    pids_limit: 512
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      TZ: UTC
      SSL_CERT_FILE: /run/config/ca-bundle.pem
      LDAPTLS_CACERT: /run/config/ca-bundle.pem                 # libldap ignores SSL_CERT_FILE (PRP 04 G3)
      DOTNET_gcServer: "0"
    volumes:
      - /srv/secure/meet/data:/data:Z
      - /srv/secure/meet/backups:/backups:Z
      - /srv/secure/config/meet:/run/config:ro,Z
    secrets: [meet_db_key, bbb_shared_secret, ldap_service_password,
              peer_server_cert, peer_server_key, peer_client_cert, peer_client_key]
    healthcheck:
      test: ["CMD", "dotnet", "/app/Meet.Web.dll", "--healthcheck"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    restart: unless-stopped
    logging: { driver: local }
networks:
  meet:
    name: meet
    driver: bridge
    ipam:
      config: [{ subnet: "${MEET_NETWORK_SUBNET:?}", gateway: "${MEET_NETWORK_GATEWAY:?}" }]
secrets:
  meet_db_key:           { file: /srv/secure/secrets/meet_db_key }
  bbb_shared_secret:     { file: /srv/secure/secrets/bbb_shared_secret }
  ldap_service_password: { file: /srv/secure/secrets/ldap_service_password }
  peer_server_cert:      { file: /srv/secure/secrets/peer_server_cert }
  peer_server_key:       { file: /srv/secure/secrets/peer_server_key }
  peer_client_cert:      { file: /srv/secure/secrets/peer_client_cert }
  peer_client_key:       { file: /srv/secure/secrets/peer_client_key }
```
`/srv/secure/config/meet/compose.env` (rendered, no secrets): `MEET_IMAGE`, `MEET_NETWORK_SUBNET`,
`MEET_NETWORK_GATEWAY`.

### `deploy/meet/appsettings.Site.json.template` — keys (values from `site.env`; defaults stay in `appsettings.json`)
`Meet:Site:{Id, DisplayName, BbbHost}`; `Meet:Peers:0:{Id, DisplayName, BaseUrl=https://webapp-<peer>.bbb.internal,
ClientCertificateName=webapp-<peer>.bbb.internal, BbbHost}`; `Meet:DisplayTimeZone`; `Meet:Directory:{Servers (array),
BaseDn, ServiceAccountDn, AdminGroupDn, OrganiserGroupDn, AdminGroupName, OrganiserGroupName}`; `Meet:Bbb:{ApiBaseUrl=
https://<site>.bbb.internal/bigbluebutton/api/, PublicBaseUrl=https://<site>.bbb.internal, CallbackBaseUrl=
https://meet.bbb.internal, LogoUrl, DarkLogoUrl}` (X-18 paths); `Meet:Web:KnownProxies` (array with the gateway, G4);
`Meet:Setup:BbbVersion` (`3.0.39 · <sha7>` from `bbb-docker.lock`). Every secret path key keeps its contracts §7
default (`/run/secrets/…`), every public file its `/run/config/…` default. No secret, no password, no key value.

### Site values added (`site.env.template`, PRP 21 section)
`SITE_DISPLAY_NAME`, `PEER_SITE_DISPLAY_NAME`, `DISPLAY_TIME_ZONE` (`UTC`), `LDAP_BASE_DN`, `LDAP_SERVICE_ACCOUNT_DN`,
`LDAP_ADMIN_GROUP_DN`, `LDAP_ORGANISER_GROUP_DN`, `LDAP_ADMIN_GROUP_NAME` (`Meet-Admins`),
`LDAP_ORGANISER_GROUP_NAME` (`Meet-Organisers`). Lab files use the lab AD names from `deploy/lab/ad/` (PRP 19).

### Task list — in order
1. **CREATE** `deploy/scripts/lib/site.sh` (functions above) and **MODIFY** `deploy/scripts/lib/images-lock.sh` (add
   `images_lock_upsert`; PRP 18 owns the file).
2. **MODIFY** `deploy/sites/site.env.template`, `lab-x.env`, `lab-y.env` — PRP 21 section.
3. **CREATE** `deploy/meet/Dockerfile`, root `.dockerignore`, `deploy/meet/compose.yml`,
   `deploy/meet/appsettings.Site.json.template`.
4. **RUN (lab)** check the base distribution (`docker run --rm --entrypoint cat mcr.microsoft.com/dotnet/aspnet:10.0.<patch>
   /etc/os-release`), choose `LIBLDAP_PACKAGE`, then build:
   `docker build -f deploy/meet/Dockerfile --build-arg VERSION=<Version> --build-arg GIT_SHA=$(git rev-parse HEAD)
   --build-arg LIBLDAP_PACKAGE=<pkg> -t meet:<Version> .`; record rows with `images_lock_upsert` for `dotnet-sdk`,
   `dotnet-aspnet` (`source pull`) and `meet` (`source build:deploy/meet/Dockerfile@<sha7>`). Record the base distribution
   and the libldap package in the lock row comment.
5. **CREATE** `deploy/scripts/new-secrets.sh` — usage `new-secrets.sh --site-env <f> [--turn-secret-file <path>]
   [--ldap-password] [--rotate <name>]`. `require_root`; `umask 077`; for each of `bbb_env_secret_vars` and
   `meet_db_key`: create `secret_file_for` with `openssl rand -hex 32 > tmp && mv tmp file` only when absent (G12);
   `TURN_SECRET`: with `--turn-secret-file` validate 64 hex chars and copy (second site); without it and absent,
   generate (first site). Print, for TURN only, the first 12 hex of `sha256sum` of the secret so both sites can confirm
   they match. `--ldap-password`: `read -rs` twice from `/dev/tty`, must match and be non-empty, write
   `ldap_service_password`. `--rotate NAME` writes `NAME.new` (0400) for runbook R-5 and never touches `NAME`. Every
   file 0400 root at this point (install-site chowns Meet's). Never prints a value.
6. **CREATE** `deploy/scripts/render-site.sh` — usage `render-site.sh --site-env <f>`. Steps (each prints what it
   wrote or "unchanged"):
   a. `load_site_env`; every `site_required_keys` present; `MEET_NETWORK_SUBNET` inside `DOCKER_POOL` and not
      `10.7.7.0/24` (D-4).
   b. BBB `.env`: in a subshell, export each secret from its file, `render_template deploy/bbb/env.template
      "$(bbb_env_template_vars)"` to a temp file in `/srv/secure/bbb-docker` (0600), `hygiene_scan` with
      `hygiene_fixed_patterns` + `hygiene_sample_secret_values /srv/secure/bbb-docker/sample.env` (D-11.2), fail on any
      empty secret line; then `ensure_file_content /srv/secure/bbb-docker/.env 0600 root`.
   c. Compose: copy `deploy/upstream/compose/docker-compose.yml` and `deploy/bbb/overrides/docker-compose.override.yml`
      into `/srv/secure/bbb-docker/` (0644).
   d. Overrides: `bbb_render_overrides "$SITE_ENV" /srv/secure/config/bbb`; apply any `patches/*.diff` with `git apply
      --check` first (D-20).
   e. HAProxy: `haproxy_render "$SITE_ENV" /srv/secure/config/haproxy`.
   f. Meet: `appsettings.Site.json` (G6) to `/srv/secure/config/meet/`; `compose.env` (`MEET_IMAGE` from the `meet`
      row of `images.lock`, subnet, `subnet_gateway`); copy `/srv/secure/certs/ca-bundle.pem` to
      `/srv/secure/config/meet/ca-bundle.pem` and the public `haproxy/meet.bbb.internal.crt` to
      `/srv/secure/config/meet/certs/meet.crt` (0644) when present.
   g. `hygiene_scan` over everything written under `/srv/secure/config` and the compose files (D-23).
7. **CREATE** `deploy/scripts/install-site.sh` — usage `install-site.sh --site-env <f> --bundle <dir> [--upgrade]
   [--yes]`. Order (pseudocode below): preconditions (G7) → checkout from the bundle tar if absent +
   `fetch-bbb-docker.sh --verify-only` → load images and compare ids → certificates present and copied into Meet
   secrets → ownership of Meet folders and secrets (G1, G13) → rendered files present → `ca-trust.sh` (O-7) → start
   bbb-docker → wait `127.0.0.1:48087` → start Meet → wait healthy → start HAProxy → wait `SITE_IP:443` → summary
   pointing at `verify-site.sh`. `--upgrade`: asks "Have you stopped new meetings at this site (Admin › Stop new
   meetings) and waited for meetings to end? (R-2)" unless `--yes`; runs `docker exec meet dotnet /app/Meet.Web.dll
   maintenance backup` before recreating Meet; never prunes old images (rollback).
8. **CREATE** `deploy/scripts/verify-site.sh` — usage `verify-site.sh --site-env <f> [--client-ip <ip>]`; runs every check of the table
   below with `check_line`, continues after a failure, prints a summary, exits 1 if any FAIL. Read-only: changes
   nothing on the VM.
9. **CREATE** `deploy/scripts/backup-config.sh` — usage `backup-config.sh --site-env <f> [--out <dir>]` (default
   `/srv/secure/config-backups`, created 0700): tar.gz (0600) of `/srv/secure/config`, `redact_env` of the live `.env`
   with `bbb_env_secret_vars`, the `site.env` used, `docker-compose.override.yml`, both lock files, every `*.crt` and
   `ca-bundle.pem` under `/srv/secure/certs`; then lists the archive and fails if any entry matches `\.key$`,
   `/secrets/`, `\.new$` (D-115).
10. **CREATE** tests (§6) and fixtures; golden rendered trees for lab X and Y with fixed fake secrets created in the
    test's temp root (`SECURE_ROOT` override, default `/srv/secure`).
11. **UPDATE** `docs/test-plan.md` — lab cases: "install lab Y from a clean checkout", "install lab X", "verify-site
    green (each D-95 row)", "peer site-status with and without client certificate", "re-run install changes nothing",
    "upgrade mode keeps old images and takes a backup", "meet.db header not plaintext", "config backup contains no
    key or secret".

### `verify-site.sh` checks (D-95)
| Check | How | Rule |
| --- | --- | --- |
| Encrypted disk | `findmnt -no SOURCE /srv/secure` = `/dev/mapper/secure`; `cryptsetup status secure` type LUKS2; `clevis luks list` non-empty | D-63, D-64 |
| SELinux | `getenforce` = `Enforcing` | D-68 |
| DNS view | `getent hosts` of `meet`, `<site>`, `<peer>` → `SITE_IP`; `webapp-<peer>` → `PEER_SITE_IP` | D-50 |
| bbb-docker pin | `fetch-bbb-docker.sh /srv/secure/bbb-docker --verify-only` | D-10 |
| Images | every running container's image id ∈ `images.lock` (`images_lock_compare`) | D-15 |
| Containers | every service of the three projects running; none matching `record|greenlight|collabora|https.?proxy|letsencrypt` | D-25, D-95 |
| Config hygiene | `.env` mode 0600 root; `hygiene_scan` over `.env`, compose files, `/srv/secure/config/**`, and the overridden files read from inside the running containers (`docker exec … cat`) | D-11.2, D-23 |
| HAProxy | for `<site>` and `meet`: chain verifies with `ca-bundle.pem`, SAN = SNI, `cert_days_left` > 30, HSTS header; `<peer>.bbb.internal` shows the peer's certificate; unknown SNI gets no certificate; `/internal/` on `meet` → 403 | D-58, X-1 |
| BBB | signed `getMeetings` via `https://<site>.bbb.internal/bigbluebutton/api/` → `<returncode>SUCCESS` (G5) | D-95, B-7 |
| coturn | `ss` shows UDP and TCP 3478; running config has `min-port`, `max-port` and one `allowed-peer-ip` per `ALL_SITE_IPS` | D-40 – D-42 |
| Meet | health `healthy`; `sqlite_header_is_plaintext /srv/secure/meet/data/meet.db` is false; each Meet secret 0400 owned by the image UID; `docker exec meet printenv LDAPTLS_CACERT` and `SSL_CERT_FILE` both = `/run/config/ca-bundle.pem` | D-111, D-103, D-104, PRP 04 G3 |
| Client address | with `--client-ip <laptop ip>` (a lab laptop has just opened `https://meet.bbb.internal/`): Meet's log of the last 10 minutes has that laptop's request logged with the laptop's address, and no user-listener request logged with `MEET_NETWORK_GATEWAY` (= `Meet:Web:KnownProxies`) as the client; without `--client-ip` it curls `https://meet.bbb.internal/healthz` from the VM through HAProxy and expects that request logged with `SITE_IP`, not the gateway. Read-only (`docker logs --since 10m meet`) | D-65, X-17, contracts §11 |
| Peer | `curl` with `peer/webapp-<site>…-client.{crt,key}` to `https://webapp-<peer>.bbb.internal/internal/site-status` → 200 JSON with `"site":"<peer>"`; without the client certificate → TLS failure (curl exit 35/56), no HTTP status | P-2.1, X-1 |

### Pseudocode for the non-obvious parts
```bash
# install-site.sh — image load and id check (G7)
header=$(head -1 deploy/upstream/images.lock)
[[ $header == *"docker $(docker version -f '{{.Server.Version}}')"* && $header == *"storage $(docker_storage_driver)"* ]] \
  || die "Docker differs from the lab that wrote images.lock (version or image store); install the bundled Docker CE"
while IFS=$'\t' read -r service ref id _digest source; do
  [[ $source == helper:* ]] && continue                 # helper is loaded but never run here
  actual=$(docker image inspect -f '{{.Id}}' "$ref" 2>/dev/null || true)
  [[ $actual == "$id" ]] && { log "image $service ok"; continue; }
  docker load -i "$BUNDLE/images/$service.tar" >/dev/null
  actual=$(docker image inspect -f '{{.Id}}' "$ref") ; [[ $actual == "$id" ]] || die "image $service id mismatch"
done < <(images_lock_rows deploy/upstream/images.lock)

# Meet secrets and ownership (G1, G13)
uid=$(docker image inspect -f '{{.Config.User}}' "$MEET_IMAGE"); [[ $uid =~ ^[0-9]+$ ]] || die "Meet image user not numeric"
copy_secret "$CERTS/peer/webapp-$SITE_ID.bbb.internal-server.crt" "$SECRETS/peer_server_cert"   # cp, chown $uid, chmod 0400
...                                                                                               # key, client cert, client key
for s in $(meet_secret_names); do chown "$uid:$uid" "$SECRETS/$s"; chmod 0400 "$SECRETS/$s"; done
chown "$uid:$uid" /srv/secure/meet/data /srv/secure/meet/backups; chmod 0700 /srv/secure/meet/data /srv/secure/meet/backups

# verify-site.sh — BBB check without exposing secret or checksum (G5)
sum=$(bbb_get_meetings_checksum "$SECRETS/bbb_shared_secret")
body=$(printf 'url = "https://%s.bbb.internal/bigbluebutton/api/getMeetings?checksum=%s"\n' "$SITE_ID" "$sum" |
       curl -sS --cacert /srv/secure/certs/ca-bundle.pem --max-time 10 -K -)
grep -q '<returncode>SUCCESS</returncode>' <<<"$body" && check_line PASS bbb-api "getMeetings SUCCESS" \
                                                    || check_line FAIL bbb-api "getMeetings did not return SUCCESS"
```

### Integration points
| Concern | Change |
| --- | --- |
| Meet app (00, 03, 06, 09) | loads `/run/config/appsettings.Site.json`; secrets at `/run/secrets/*`; listeners 8080/8443; `--healthcheck`; `maintenance backup` |
| PRP 18 | uses `env.template`, compose files, overrides, `ca-trust.sh`, `fetch-bbb-docker.sh --verify-only`, hygiene and lock functions; adds three `images.lock` rows |
| PRP 19 | expects the prepared VM; reuses `ensure_file_content` |
| PRP 20 | `haproxy_render`, `compose.yml`, `certs.sh`, certificate layout; HAProxy started last |
| PRP 22 | runs its proofs on sites built here; may extend `render-site.sh`/`install-site.sh` (e.g. L-3 mount fix) |
| PRP 23 | `install-site.sh` gains a `verify-bundle.sh` call first; bundle image tars are named `images/<service>.tar` after the lock's `service` column; runbooks quote every command here |
| Admin › Setup (17) | `Meet:Setup:BbbVersion` and `meet.crt` rendered here |

## 6. Validation loop

Conforms to PRP 01.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
tools/check-shell.sh
```

### Level 2 — automated tests
Bats (workstation, no Docker, temp `SECURE_ROOT`):
| Test | File | Asserts | Rule |
| --- | --- | --- | --- |
| `RenderSite_LabY_MatchesGoldenTree` / `RenderSite_LabX_MatchesGoldenTree` | `deploy/tests/site/render-site.bats` | `.env` (fake secrets), overrides, HAProxy, Meet files equal golden | R-1 step 6 |
| `RenderSite_EnvWithUpstreamSampleSecret_Fails` | same | a secret file containing an upstream sample value → exit 1, value not in output | D-11.2 |
| `RenderSite_EnvWithEmptySecret_Fails` | same | empty secret file → exit 1 | D-13 |
| `RenderSite_RenderedEnv_IsMode0600` | same | mode 0600 | D-11.1 |
| `RenderSite_SecondRun_ReportsUnchanged` | same | every file "unchanged" | G12 |
| `RenderSite_MeetSubnetIsBbbNetwork_Fails` | same | `10.7.7.0/24` → exit 1 | D-4, D-100 |
| `RenderSite_AppSettings_IsValidJsonWithEveryPerSiteKey` | same | keys of §5 present; no `Password`, `Secret` value | contracts §7 |
| `RenderSite_AppSettings_DnWithQuote_IsEscaped` | same | G6 | G6 |
| `MeetCompose_Environment_SetsBothCaBundleVariables` | `deploy/tests/site/render-site.bats` | the `meet` service's `environment:` has `SSL_CERT_FILE` and `LDAPTLS_CACERT`, both `/run/config/ca-bundle.pem` | D-104, PRP 04 G3 |
| `RenderSite_KnownProxies_EqualsComposeGateway` | same | `Meet:Web:KnownProxies[0]` = `MEET_NETWORK_GATEWAY` in `compose.env` | X-17, G4 |
| `SubnetGateway_Slash24_IsDotOne` / `SubnetGateway_InvalidCidr_Fails` | `deploy/tests/site/site-lib.bats` | — | X-17 |
| `JsonString_QuoteBackslashControl_AreEscaped` | same | — | G6 |
| `SecretFileFor_SharedSecret_IsMeetSecretPath` | same | `/srv/secure/secrets/bbb_shared_secret` | G13 |
| `RedactEnv_EverySecretValue_Replaced` | same | no fake secret left; `<secret:TURN_SECRET>` present; non-secret lines unchanged | D-115 |
| `SqliteHeaderIsPlaintext_PlainFixture_True` / `_RandomBytes_False` | same | — | D-111 |
| `BbbGetMeetingsChecksum_GoldenSecret_MatchesExpected` | same | secret `lab-secret-not-real` → known SHA-256 (B-10 vector for `getMeetings`) | B-7, B-10 |
| `NewSecrets_FirstRun_CreatesEveryBbbAndMeetSecret0400` | `deploy/tests/site/new-secrets.bats` | files from `bbb_env_secret_vars` + `meet_db_key`, 64 hex, 0400 | D-13 |
| `NewSecrets_SecondRun_ChangesNothing` | same | checksums equal | G12 |
| `NewSecrets_TurnSecretFile_IsImportedNotGenerated` | same | equal to the given file; invalid file → exit 1 | D-13, D-43 |
| `NewSecrets_Rotate_WritesNewFileOnly` | same | `meet_db_key.new` created, `meet_db_key` unchanged | R-5 |
| `NewSecrets_Output_NeverContainsASecretValue` | same | none of the generated values in stdout/stderr | security |
| `ImagesLockUpsert_ExistingService_ReplacesRowKeepsHeader` | `deploy/tests/lib/images-lock.bats` | — | D-15 |
| `InstallSite_ImageIdComparison_MismatchDies` | `deploy/tests/site/install-site.bats` | with a stub `docker` on PATH returning another id → exit 1 naming the service | D-15 |
| `InstallSite_DockerVersionDiffersFromLock_DiesWithClearMessage` | same | stub `docker version` | G7 |
| `InstallSite_CertificatesMissing_StopsAtR1Step5` | same | message names the missing file | R-1 |
| `InstallSite_StartOrder_BbbThenMeetThenHaproxy` | same | stub `docker` records calls; order asserted | D §4 |
| `VerifySite_AnyCheckFails_ExitsNonZeroAndRunsTheRest` | `deploy/tests/site/verify-site.bats` | stubs; all checks printed | D-95 |
| `VerifySite_Output_NeverContainsChecksumOrSecret` | same | stubbed curl; output grep | G5 |
| `BackupConfig_Archive_HasNoKeyNoSecretsFolder` | `deploy/tests/site/backup-config.bats` | listing checks | D-115 |
| `MeetCompose_MatchesD100` | `deploy/tests/site/meet-compose.bats` | ports, limits, read_only, tmpfs, cap_drop, no-new-privileges, volumes `:Z`, seven secrets, healthcheck command, network name, never `bbb-net`/`10.7.7.` | D-100, X-1, X-16 |
| `Dockerfile_BaseImages_AreExactTagsInImagesLock` | same | both ARGs exact and listed; no `# syntax=` line; no `update-ca-certificates`, no `COPY *.crt` | D-100, G2, G3 |

Docker-tagged bats (`# bats test_tags=docker`, lab VM or lab workstation with the built image):
| Test | Asserts | Rule |
| --- | --- | --- |
| `MeetImage_User_Is1654AndLabelsSet` | `Config.User` = `1654`; version and revision labels | D-103 |
| `MeetImage_FreshStart_HealthyAndDatabaseHeaderNotPlaintext` | run with temp `/data`, a random key, minimal site config and throwaway certs; health `healthy` within 60 s; `meet.db` first 16 bytes ≠ `SQLite format 3\0` | D-111, X-16 |
| `MeetImage_WrongKey_ContainerExitsNonZero` | restart the same data with another key → container stops, logs name the encryption check, never the key | D-110, PRP 03 |
| `MeetImage_SecretFileNotReadable_FailsNamingPath` | secret owned by root 0400 → start fails naming `/run/secrets/meet_db_key` | G1 |
| `MeetImage_Sqlite3McNativeLibrary_IsPresent` | the SQLite3MC linux-x64 native library is in `/app` (name as shipped by `SQLite3MC.PCLRaw.bundle`); `libe_sqlite3.so` is absent | D-110, D-112 |
| `MeetImage_LibLdap_IsLoadable` | `ldconfig -p` lists the OpenLDAP client library | contracts §2.1 |
| `MeetImage_Zoneinfo_IsPresent` | `/usr/share/zoneinfo/Europe/London` exists | G11 |

```bash
dotnet test Meet.sln -c Release
tools/check-shell.sh
bats --filter-tags docker deploy/tests/site      # lab
```

### Level 3 — run it (lab Y, then lab X, from a clean checkout; VMs prepared by PRP 19)
```bash
ssh -t lab-y 'cd ~/meet-repo && sudo deploy/scripts/new-secrets.sh --site-env deploy/sites/lab-y.env --ldap-password'
# certificates: PRP 20 new-csr.sh → lab CA → install-cert.sh (4 names)
ssh lab-y 'cd ~/meet-repo && sudo deploy/scripts/render-site.sh --site-env deploy/sites/lab-y.env'
ssh lab-y 'cd ~/meet-repo && sudo deploy/scripts/install-site.sh --site-env deploy/sites/lab-y.env --bundle /var/tmp/lab-bundle'
ssh lab-y 'cd ~/meet-repo && sudo deploy/scripts/verify-site.sh --site-env deploy/sites/lab-y.env'
# lab X: same, with new-secrets.sh --turn-secret-file <copied lab TURN secret>
```
- [ ] Lab Y: `verify-site.sh` green except the peer row (X not built yet); BBB API answers through
      `https://y.bbb.internal` (Checklist › Build lab VM Y "Check the BBB API answers").
- [ ] Lab X built from the same scripts with `lab-x.env`; TURN fingerprint lines match on both.
- [ ] Both: `verify-site.sh` fully green, including the peer row both ways (mutual TLS with and without client cert).
- [ ] Re-running `render-site.sh` and `install-site.sh` reports "unchanged" and restarts nothing.
- [ ] `docker stats meet` shows the limits; `docker inspect meet` shows read-only root, no capabilities, network `meet`
      only.
- [ ] Reboot lab Y: disk unlocks (PRP 19), all containers come back by restart policy in order-independent fashion and
      `verify-site.sh` is green again.
- [ ] `backup-config.sh` archive checked by hand: no key, no secret value.
- [ ] `docs/test-plan.md` cases recorded with pass/fail.

## 7. Anti-patterns

- Don't put a secret in an environment variable, `appsettings`, the image, compose interpolation, a log, a script
  argument or the bundle (X-12); the only exception is BBB's own `.env` (0600, D-11.1) and the GraphQL secret it
  interpolates (PRP 18).
- Don't attach Meet to `bbb-net` or `10.7.7.0/24`; don't publish Meet ports on anything but `127.0.0.1`.
- Don't run `docker compose up` without `--no-build --pull never`, or `docker pull`/`docker build` on a site VM.
- Don't bake a CA, a site value or a secret into the image (G3).
- Don't regenerate or overwrite an existing secret on re-run (G12); rotation is R-5.
- Don't let `verify-site.sh` change anything or print a URL with a checksum (G5).
- Don't prune images during `--upgrade` (rollback, R-2).
- Don't copy the live `meet.db` as a backup (D-114); backups go through `maintenance backup`.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Meet container limits (D OQ-D12) | no | `cpus: 2.0`, `mem_limit: 2g`, `pids_limit: 512` | you (sizing) |
| 2 | Backup schedule and local retention (D OQ-D14) | no | Meet's `BackupService` daily at 02:00 UTC, keep 14 (`Meet:Database` defaults); on-demand via `maintenance backup` before upgrades; off-VM copy [infra] | infra |
| 3 | Mixed versions during an upgrade window (D OQ-D28) | no | Upgrade both sites in one window, Y then X; peer API tolerates unknown members (P-4.1) | you |
| 4 | Base distribution of the pinned aspnet image (contracts §2.1 says Debian) | no | Use the plain `10.0.<patch>` tag; record its distribution; install the matching libldap package; Deviation if not Debian | lab |
| 5 | Where the repo lives on a site VM | no | The bundle's `repo/` export copied to `/srv/secure/repo`; scripts run from there | us (PRP 23) |
| 6 | Where config backups go | no | `/srv/secure/config-backups/` (0700), copied off the VM by [infra] | infra |
| 7 | Health check interval | no | 30 s, timeout 10 s, 3 retries, start period 60 s | — |

## Contract gaps raised by this PRP

1. **`deploy/scripts/lib/site.sh`** (pure helpers for render/install/verify/backup) is not in `contracts.md` §10.
   Proposed row: owner 21, extended by 22, 23.
2. **`ensure_file_content`** is created by PRP 19 in `deploy/host/lib/report.sh` but is needed by this PRP's scripts
   too; it belongs in `deploy/scripts/lib/common.sh` (PRP 00 owns, extended by 19). Proposed: move it there.
3. **D-102 lists five Meet secrets**; `contracts.md` §7 lists seven (adds `peer_server_cert`, `peer_server_key`, X-1,
   X-2). This PRP follows §7; D-102 should be updated.
4. **`contracts.md` §2.1 states the aspnet image is Debian based.** That must be checked against the pinned tag
   (open question 4); if the default distribution differs, §2.1 is updated.
5. **Bundle image file naming** `images/<service>.tar` (lock column 1) is fixed here because `install-site.sh` loads
   from it; PRP 23 must build the bundle that way. Add it to D-81.
6. **`/srv/secure/config/meet/compose.env`** and **`/srv/secure/config-backups/`** are new host paths not in D-62.
7. **Root `.dockerignore`** is a new repository file (build context = repo root); add it to `contracts.md` §2.2.

## Deviations

(empty — filled while building)
