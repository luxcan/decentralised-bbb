---
id: 18-bbb-docker-pin-env-overrides
title: bbb-docker pin, .env template, generate-compose, image pins, overrides
status: ready
depends_on: [00-foundation-scaffold]
group: 5
milestone: v1
confidence: 6/10
---

# PRP 18 — bbb-docker pin, .env template, generate-compose, image pins, overrides

> `depends_on`: **00** — the `deploy/` skeleton, `deploy/scripts/lib/common.sh` (`log`, `die`, `require_root`,
> `require_cmd`, `load_site_env`, `render_template`, `confirm_sha`), `tools/check-shell.sh`, `.gitattributes` (LF for
> `*.sh`, `*.template`, `*.conf`, `*.yml`) and the bats layout in `deploy/tests/` that PRP 01 fills. Nothing else.

## 1. Goal

Everything BBB itself needs to run offline at one site is pinned and in the repo: the exact `bigbluebutton/docker`
commit with its submodules, a hand-written `.env` template, the committed `generate-compose` output, an
`images.lock` that names every image by exact tag with its image ID and digest, the per-site values files, and the
seven overrides O-1 … O-7 with a register that says how each is applied and re-checked. Pure shell functions catch
upstream sample secrets, public STUN servers and placeholder secrets in any rendered file. At the end of this PRP a
reader can tell from the repo alone which BBB is deployed and how it differs from upstream, and from lab VM Y that
the pin, the generated compose file and the image list reproduce.

**Definition of done**
- [ ] `deploy/upstream/fetch-bbb-docker.sh` clones, checks out the locked SHA, initialises submodules, verifies every
      SHA and fails on any mismatch or on a `develop` / branch-only pin.
- [ ] `deploy/upstream/bbb-docker.lock` holds URL, branch `v3.0.39`, the commit SHA and every submodule path + SHA,
      recorded in the lab (not invented).
- [ ] `deploy/bbb/env.template` covers every variable of D-11's table; every variable name in it exists in the pinned
      `sample.env` or in the explicit "ours" list (`EnvTemplate_UnknownVariable_IsReported` and the Level 3 check).
- [ ] `deploy/sites/site.env.template`, `lab-x.env`, `lab-y.env` hold the D-12 keys; lab files use only D-4 sample
      values.
- [ ] `deploy/upstream/compose/docker-compose.yml` (+ `GENERATED_FROM` stamp) is generate-compose output from the
      lab; lab X and lab Y outputs were diffed and the result recorded (OQ-D33).
- [ ] `deploy/upstream/images.lock` lists every image (bbb-docker, our override pins, the generate-compose helper by
      digest); `pin-images.sh` fails on `latest`, untagged or major/minor-only tags.
- [ ] `deploy/bbb/overrides/README.md` registers O-1 … O-7; each override file exists and is mounted by
      `docker-compose.override.yml` or applied by its named script.
- [ ] `deploy/scripts/lib/hygiene.sh`, `deploy/scripts/lib/images-lock.sh` and `deploy/bbb/lib/render-bbb.sh` exist
      with the functions of §5 and their bats tests pass.
- [ ] `tools/check-shell.sh` passes (shellcheck clean, all bats green).
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs the lab" with the reason.

## 2. Why

- Operators get a BBB that is reproducible byte for byte from the repo and the bundle, never fetches anything at
  runtime, never runs `./scripts/setup`, and carries every local change as a reviewed file (*Doc › Architecture ›
  Risks* "Local changes to bbb-docker").
- Unblocks **20** (HAProxy forwards to BBB nginx `127.0.0.1:48087` that this `.env` enables; HAProxy row in
  `images.lock`), **21** (`render-site.sh` renders `.env` and overrides with the functions here; `install-site.sh`
  loads images and compares IDs with `images.lock`; `verify-site.sh` runs the hygiene greps), **22** (L-3 confirms the
  `bbb-html5.yml` mount; T-7/L-2 prove O-7) and **23** (the bundle ships exactly `images.lock` and the pinned checkout).
- Design: *Doc › Architecture › Inside each VM*; *› Requirements to provision › Offline software bundle*; *› How an
  X user joins a meeting hosted at Y › Settings this relies on*; *Doc › Web App › Meeting screen (BBB client)*
  (Limits, To decide); *Doc › Checklist › Scripts and offline bundle* items 1–6. Rules D-10 – D-16, D-20 – D-25,
  D-40 – D-45, D-11.1, D-11.2, O-1 – O-7, B-14, B-42, X-6, X-19.

## 3. Scope

**In scope**
- Pin and fetch: `deploy/upstream/fetch-bbb-docker.sh`, `deploy/upstream/bbb-docker.lock`.
- `.env` template: `deploy/bbb/env.template` (D-11) and the explicit variable list used to render it.
- Per-site values: `deploy/sites/site.env.template`, `deploy/sites/lab-x.env`, `deploy/sites/lab-y.env` (D-12 keys
  only; 19, 20, 21 add their keys).
- generate-compose output: `deploy/upstream/compose/docker-compose.yml` and `deploy/upstream/compose/GENERATED_FROM`.
- Image pins: `deploy/upstream/images.lock`, `deploy/upstream/pin-images.sh`.
- Overrides: `deploy/bbb/overrides/README.md` (register), `docker-compose.override.yml`, `coturn/turnserver.conf`,
  `html5/bbb-html5.yml`, `freeswitch/*` and any other STUN file found, `patches/*.diff` (only if a mount cannot do
  it), `bbb-web/ca-trust.sh`.
- Pure helper libraries: `deploy/scripts/lib/hygiene.sh` (D-11.2, D-23), `deploy/scripts/lib/images-lock.sh`
  (D-15), `deploy/bbb/lib/render-bbb.sh` (override rendering, env-template variable list). See *Contract gaps*.
- Bats tests and fixtures under `deploy/tests/bbb/`, `deploy/tests/upstream/`, `deploy/tests/lib/`.
- `docs/test-plan.md` lab cases for this PRP (PRP 01 owns the file and the id scheme).

**Explicitly out of scope** (and the PRP that owns it instead)
- Rendering the real `.env` with secrets, placing files on a VM, running the checks at install — **PRP 21**
  (`render-site.sh`, `install-site.sh`, `verify-site.sh`); this PRP gives it the template and the pure functions.
- Generating secrets (`new-secrets.sh`) — **PRP 21**.
- HAProxy config, the HAProxy image row content beyond the lock format — **PRP 20**.
- VM preparation (kernel modules, sysctl D-44, firewalld, SELinux labels for `/srv/secure/*`) — **PRP 19**.
- Meet image, `aspnet`/`sdk`/`meet` rows in `images.lock` — **PRP 21**.
- Proving the `bbb-html5.yml` mount (L-3), the callback and CA trust (L-2, T-7), the `clientSettingsOverrideJsonUrl`
  fallback endpoint if needed — **PRP 22**.
- `docker save` of the images, RPMs, the bundle and its checksums — **PRP 23**.
- BBB `create`/`join` parameters (`record=false`, `disabledFeatures`, `welcome`) — **PRP 05** (B §4).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Lab VM with internet access, Docker CE installed (PRP 19 run once) | infra | Writes every file and the bats tests; Level 3 (fetch, generate, pin, diff, record SHAs) waits; lock files stay unfilled and the PRP records "needs the lab" |
| Confirmation of the `bbb.internal` zone | you | Uses `x.bbb.internal` / `y.bbb.internal` / `meet.bbb.internal` as the doc does |
| Production IPs, DNS, NTP, DC names | network / AD team | Templates carry placeholders; only lab values are committed (D-80) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Pin, `.env`, generate-compose, image pinning, start command | `PRPs/ai_docs/deployment.md` D-10 – D-16 |
| Override register and O-1 … O-7 | `deployment.md` D-20 – D-25 |
| coturn rules, reserved ports | `deployment.md` D-40 – D-45 (D-44 is PRP 19's sysctl) |
| Per-site keys and sample addresses | `deployment.md` D-12, D-4, D-80 |
| Settings the BBB client relies on | `PRPs/ai_docs/bbb-integration.md` §10, B-42, OQ-4, OQ-5 |
| Learning Dashboard kept | `contracts.md` X-6 |
| Callback over `https://meet.bbb.internal`, bbb-web trusts System O's CA | `contracts.md` X-19; `deployment.md` D-24 |
| Paths and owners | `contracts.md` §10, §11 (L-2, L-3, D-14/OQ-D33 rows) |
| Design doc | `docs/architecture.html` › Architecture › "Inside each VM"; › "Requirements to provision" › "Offline software bundle"; › "How an X user joins a meeting hosted at Y" › "Settings this relies on"; › "Risks"; Web App › "Meeting screen (BBB client)" › "Limits", "To decide"; Checklist › "Scripts and offline bundle (in the lab)" |
| Canvas | `design/meet-canvas/AdminSetup.dc.html` — "Versions: Meet 1.4.0 · BBB 3.0.39" and "Recording: Off, always" (the BBB version string PRP 21 renders from `bbb-docker.lock`) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Air-gap rules: pinned versions, never `./scripts/setup`, `--no-build --pull never`, lab-only data |
| `PRPs/ai_docs/contracts.md` §10, §11 | Every path this PRP creates and its consumers |
| `PRPs/ai_docs/deployment.md` §3, §5, §7 | The rules this PRP implements |
| `deploy/scripts/lib/common.sh` (PRP 00) | `render_template` takes an explicit variable list; `confirm_sha`; `load_site_env`. Use them; never write a second renderer |
| `deploy/tests/` helpers (PRP 01) | bats `setup` helpers, fixture layout, `test_tags` convention for lab-only tests |
| Upstream at the pinned SHA (after fetch): `sample.env`, `scripts/generate-compose`, `docker-compose.tmpl.yml`, `mod/coturn/turnserver.conf`, `mod/freeswitch/**`, `mod/bbb-web/**`, `mod/*/Dockerfile`, `README.md` | Source of every variable name, mount path and STUN entry. Read them in the lab; never guess a path |

### Library / image notes (pinned)
- **Upstream**: `https://github.com/bigbluebutton/docker`, branch `v3.0.39`, at the commit SHA recorded in
  `bbb-docker.lock`. No tags exist; `develop` is BBB 4.0 (D-10).
- **git** (lab workstation / lab VM): `git clone --branch v3.0.39 --single-branch`, `git checkout --detach <sha>`,
  `git submodule update --init --recursive`, `git submodule status --recursive` (prints `<sha> <path> (...)`, with a
  leading `-` uninitialised, `+` mismatch, `U` conflict), `git rev-parse HEAD`, `git status --porcelain`.
- **Docker Compose v2** (plugin from the Docker CE version PRP 19 pins, OQ-D10): `docker compose -f a.yml -f
  b.yml config --images` (one image per line, after merge and interpolation), `docker compose config --format json`
  for service → `image`/`build` mapping, `docker image inspect --format '{{.Id}}'`, `--format '{{json .RepoDigests}}'`.
- **generate-compose**: a script in the upstream checkout that runs a templating helper image over
  `docker-compose.tmpl.yml` and `.env`. The helper image name and tag are read from `scripts/generate-compose` at the
  pinned SHA (at the time of writing it is a gomplate image with a floating tag). Pin it by digest in `images.lock`
  (D-14). Run it only in the lab.
- **coturn** (bundled by bbb-docker): `denied-peer-ip`, `allowed-peer-ip` (explicit allow wins over a denied range),
  `min-port`, `max-port`, `listening-port=3478`, `static-auth-secret` / `use-auth-secret`.
- **bats-core 1.11.x** (`bats --filter-tags`, `# bats test_tags=lab`), **shellcheck** pinned by PRP 00.
- Air gap: every script here runs in the lab only (`fetch-bbb-docker.sh`, `pin-images.sh`, generate-compose). On a
  site VM nothing in this PRP touches the network; the libraries are pure.

### Known gotchas
```
# CRITICAL G1: the repo has NO tags and its default branch `develop` is BBB 4.0. `git clone` without --branch, or a
#   script that checks out "v3.0.39" without the SHA, silently drifts. fetch-bbb-docker.sh always ends with
#   `confirm_sha "$(git rev-parse HEAD)" "$LOCK_COMMIT"` and dies on mismatch; it refuses a lock whose branch is
#   `develop` or whose commit is not 40 hex characters.
# CRITICAL G2: submodules have their own SHAs. `git submodule update --init --recursive` checks out the SHAs the
#   superproject records, so a correct superproject SHA normally implies correct submodules — but a stale clone with
#   a `+` in `git submodule status` does not. Parse `git submodule status --recursive` and compare EVERY line with the
#   lock; any leading `-`, `+` or `U` fails.
# CRITICAL G3: never run ./scripts/setup (it fetches the public IP from the internet, D-11). The .env is rendered
#   from env.template. A bats test greps every deploy/**/*.sh for "scripts/setup" and fails on a hit.
# CRITICAL G4: generate-compose reads .env flags (ENABLE_*) and may inline site values or even secrets into the
#   output. Before committing the output: (a) generate with a "generation .env" whose secrets are unique marker
#   strings (e.g. GEN_MARKER_SHARED_SECRET), and grep the output for every marker — a hit means the template inlines
#   secrets, the committed file would leak them, and compose must instead be generated on the VM (stop and record a
#   Deviation; the helper image is in the bundle for exactly this case, D-14); (b) generate for lab X and lab Y and
#   diff (OQ-D33). Identical → one shared file. Different only in site values → one file per site
#   (docker-compose.x.yml / .y.yml, recorded as a Deviation; PRP 22 extends).
# CRITICAL G5: services with only a `build:` section get an image name derived from the compose PROJECT name
#   (`<project>-<service>`), which changes with the directory name. With `--no-build` at the site the name must be
#   fixed: docker-compose.override.yml sets `image: local/<service>:<sha7>` on every build-only service, and
#   pin-images.sh builds them with that tag.
# CRITICAL G6: compose references images by TAG, never by @sha256 digest: `docker load` does not reliably restore
#   RepoDigests (D-15, OQ-D21). Integrity = `docker image inspect .Id` after load equals the id in images.lock.
#   With Docker's containerd image store (default for fresh Docker Engine 29 installs) `.Id` is the manifest/index
#   digest, with the classic store it is the config digest. The lab and the sites MUST use the same Docker CE version
#   and store; pin-images.sh writes `docker version` and the storage driver into the lock header, and PRP 21 refuses
#   a site whose store differs. Lab-prove that the id survives save → load on a fresh VM (PRP 23 Level 3).
# CRITICAL G7: a "floating" tag is not only `latest`. `redis:7-alpine`, `postgres:16`, `stable`, `edge` and no tag at
#   all move too. is_floating_ref flags: no tag, latest/stable/edge/develop/main, and tags whose leading version has
#   fewer than three numeric parts. Pin each by an `image:` line in docker-compose.override.yml, never by editing the
#   upstream compose.
# CRITICAL G8: compose interpolates ${VAR} in EVERY compose file of the project from the project's .env. The override
#   uses ${GRAPHQL_ADMIN_SECRET:?} so the secret lives only in the 0600 .env. Therefore docker-compose.override.yml is
#   COPIED, never passed through render_template (envsubst would blank the variable or inline the secret).
# CRITICAL G9: envsubst with an explicit variable list leaves every other `$x`/`${x}` alone — required because
#   FreeSWITCH files use `$${var}` and coturn/nginx files may contain `$`. Never call envsubst without the list.
# CRITICAL G10: a bind-mounted file replaces the upstream file whole. If upstream already ships its own override
#   (e.g. a bbb-html5.yml with bbb-docker-specific keys, or a turnserver.conf rendered by an entrypoint from a
#   template), our file must start as a copy of upstream's at the SHA plus our lines — or mount over the TEMPLATE the
#   entrypoint reads, not the rendered file. Every override file starts with a header comment naming the upstream
#   path and SHA it was copied from.
# CRITICAL G11: keytool imports ONE certificate per -importcert call; a PEM bundle with several certificates imports
#   only the first. ca-trust.sh splits the bundle first (split_pem_bundle) and imports each with its own alias.
# CRITICAL G12: hygiene hits must never print the matching line: a rendered .env line holds a real secret. Print
#   file, line number and the pattern name only.
# CRITICAL G13: TODO_CHANGE_ME (GraphQL admin secret) may appear both in compose environment AND inside config files
#   shipped in mod/. Grep the whole pinned checkout plus the generated compose; each hit needs an override row.
# NOT problems — do not defend against them:
#   - bbb-docker hard-codes 10.7.7.0/24 (PRP 19/[network] keep it out of the site plan; nothing to override).
#   - coturn's denied-peer-ip ranges stay as upstream ships them; allowed-peer-ip wins regardless of order.
```

## 5. Implementation blueprint

### Contracts used and created

No C# here. Files and shell functions; owners from `contracts.md` §10 (C-1).

```text
# deploy/upstream/bbb-docker.lock  (key=value, sourced by bash; created here, written from lab output)
BBB_DOCKER_URL=https://github.com/bigbluebutton/docker
BBB_DOCKER_BRANCH=v3.0.39
BBB_DOCKER_COMMIT=<40 hex, recorded in the lab>
BBB_DOCKER_RECORDED_UTC=<yyyy-mm-ddThh:mm:ssZ>
# one line per submodule, in `git submodule status --recursive` order
BBB_DOCKER_SUBMODULE=<path> <40 hex>
```

```text
# deploy/upstream/images.lock  (TSV; created here; 20 adds haproxy, 21 adds dotnet-sdk, dotnet-aspnet, meet)
# images.lock v1 · docker <server version> · storage <driver> · bbb-docker <sha7> · written <utc>
service	ref	id	digest	source
<service>	<repo>:<exact tag>	sha256:<64 hex>	sha256:<64 hex>|-	pull|build:<context>@<sha7>|helper:generate-compose|added-by:<NN>
```
`digest` is `-` for locally built images. The generate-compose helper row's `ref` is `<repo>@sha256:<digest>`
(the only digest-form ref; it is run with `docker run`, not by compose).

```bash
# deploy/scripts/lib/hygiene.sh  (pure; sourced by 21 render/verify and 23 build-bundle)
hygiene_fixed_patterns            # prints name<TAB>regex lines: example-domain bbb\.example\.com, sample-ip 144\.76\.97\.10,
                                  # public-stun-ip 216\.93\.246\.18, google-stun stun\.l\.google\.com,
                                  # freeswitch-stun stun\.freeswitch\.org, placeholder-secret TODO_CHANGE_ME
hygiene_sample_secret_values FILE # prints the VALUES of secret-like keys (SECRET|PASSWORD|_KEY|TOKEN) in an upstream sample.env
hygiene_scan PATTERNS_FILE FILE... # prints "file:line:pattern-name" per hit (never the line, G12); exit 1 on any hit
# deploy/scripts/lib/images-lock.sh  (pure; sourced by 18 pin, 21 install/verify, 23 bundle)
images_lock_rows FILE             # data rows only (no comments, no header), validated column count = 5
images_lock_id_for FILE REF       # id for a ref; exit 1 when absent
is_floating_ref REF               # exit 0 when floating (G7)
images_lock_compare LOCK ACTUAL   # ACTUAL = "ref<TAB>id" lines; prints "missing|mismatch|unexpected<TAB>ref"; exit 1 on any
# deploy/bbb/lib/render-bbb.sh  (pure except file writes into OUT_DIR)
bbb_env_template_vars             # the explicit envsubst variable list for env.template (site keys + secret keys)
bbb_env_secret_vars               # the secret subset of that list (SHARED_SECRET, TURN_SECRET, …, GRAPHQL_ADMIN_SECRET);
                                  # PRP 21's new-secrets.sh generates exactly these
bbb_env_own_vars                  # variable names that are ours, not upstream's (GRAPHQL_ADMIN_SECRET)
bbb_env_unknown_vars TEMPLATE SAMPLE  # left-hand names in TEMPLATE absent from SAMPLE and not ours; exit 1 when any
coturn_allowed_peer_lines CSV_IPS # "allowed-peer-ip=<ip>" one per line, validated IPv4, sorted, de-duplicated
bbb_render_overrides SITE_ENV OUT_DIR  # renders deploy/bbb/overrides/** (except docker-compose.override.yml, README.md,
                                  # *.sh, patches/) into OUT_DIR with the override variable list; copies the rest
split_pem_bundle FILE OUT_DIR     # one cert-NN.pem per BEGIN/END CERTIFICATE block; exit 1 when none
compose_stamp ENV_TEMPLATE SHA    # sha256 of the sorted ENABLE_* lines of env.template + the bbb-docker SHA
```

### Override register (`deploy/bbb/overrides/README.md`) — rows to fill in the lab

| # | Upstream path at SHA | Change | Why | Applied by | Re-check on upgrade |
| --- | --- | --- | --- | --- | --- |
| O-1 | coturn config (path found in the lab, e.g. `mod/coturn/turnserver.conf`) | `allowed-peer-ip` per `ALL_SITE_IPS` after upstream's `denied-peer-ip` lines | D-41 | rendered by `bbb_render_overrides` → `/srv/secure/config/bbb/coturn/turnserver.conf`, bind-mounted read-only | diff upstream file at new SHA vs our copy; `verify-site.sh` greps the running coturn config |
| O-2 | same file | `min-port=40000`, `max-port=49999` from `TURN_RELAY_MIN/MAX` | D-42 | same | same |
| O-3 | html5 client settings (path found in the lab) | `public.media.forceRelay: true` | B-42 | `html5/bbb-html5.yml` bind mount (target confirmed by PRP 22, L-3) | L-3 in the test plan |
| O-4 | same | `public.app.showHelpButton: false` | B-42 | same | same |
| O-5 | every file with a public STUN entry (FreeSWITCH `vars.xml`/`sip_profiles`, TURN/STUN template of bbb-web, webrtc-sfu/mediasoup config) | entries removed or pointed at `SITE_IP:3478`; `STUN_IP` = VM IP in `.env` | *Settings this relies on* | per-file bind mount (or patch) | `hygiene_scan` over the checkout + generated compose finds nothing |
| O-6 | every service/config carrying `TODO_CHANGE_ME` | per-site `GRAPHQL_ADMIN_SECRET` | *Inside each VM* | `docker-compose.override.yml` environment `${GRAPHQL_ADMIN_SECRET:?}`; config-file hits by bind mount | `hygiene_scan` (D-23) |
| O-7 | bbb-web JVM trust store | System O CA added | X-19, D-24 | `bbb-web/ca-trust.sh` builds `/srv/secure/config/bbb/bbb-web/cacerts` from the pinned image's own store + the CA bundle; override mounts it over the JVM `cacerts` path read from the image | T-7 / L-2 (PRP 22) |
| P-n | each floating image found by `pin-images.sh` | `image: <repo>:<exact>` | D-15 | `docker-compose.override.yml` | `pin-images.sh` exit 0 |
| B-n | each build-only service | `image: local/<service>:<sha7>` | G5 | `docker-compose.override.yml` | `docker compose config --images` lists no `<project>-<service>` name |

### Task list — in order

1. **CREATE** `deploy/upstream/bbb-docker.lock` with URL and branch filled, `BBB_DOCKER_COMMIT=` empty and a comment
   "filled by the lab run of fetch-bbb-docker.sh --record". An empty commit makes every consumer die (never a
   default).
2. **CREATE** `deploy/upstream/fetch-bbb-docker.sh` — usage `fetch-bbb-docker.sh <target-dir>
   [--record|--verify-only]`. Sources `common.sh` and the lock. Default: clone (or reuse an existing clone whose
   origin URL matches), `git fetch origin "$BBB_DOCKER_BRANCH"`, `git checkout --detach "$BBB_DOCKER_COMMIT"`,
   submodules, then verify (pseudocode below). `--verify-only` runs only the verify step and never touches the
   network: PRP 21's `install-site.sh` and `verify-site.sh` call it on the VM against the checkout extracted from the
   bundle. With `--record` (lab, first time or deliberate pin move): check out the branch
   tip, print the SHA and submodule lines, and rewrite the lock (never in a site run; refuses when not in a git
   work tree of this repo). Fails when `git status --porcelain` in the checkout lists anything other than the
   allowed untracked files (`.env`, `docker-compose.yml`, `docker-compose.override.yml`, `data/`).
3. **CREATE** `deploy/scripts/lib/hygiene.sh` and `deploy/scripts/lib/images-lock.sh` (signatures above).
4. **CREATE** `deploy/bbb/lib/render-bbb.sh` (signatures above). The override variable list is exactly
   `SITE_ID SITE_IP COTURN_ALLOWED_PEER_LINES TURN_RELAY_MIN TURN_RELAY_MAX`; `COTURN_ALLOWED_PEER_LINES` is computed
   by `coturn_allowed_peer_lines "$ALL_SITE_IPS"` before rendering.
5. **CREATE** `deploy/sites/site.env.template` — the D-12 keys with `<placeholder>` values and one comment per key
   (meaning, who supplies it: [network] for IPs/DNS/NTP/pool, AD team for `LDAP_SERVERS`, [infra] for `DATA_DISK`,
   `TANG_URL`). Section markers `# --- PRP 19 adds below ---`, `# --- PRP 20 ---`, `# --- PRP 21 ---` so later PRPs
   append without conflict.
6. **CREATE** `deploy/sites/lab-y.env`, `deploy/sites/lab-x.env` — D-4 sample values: Y `SITE_ID=y`,
   `SITE_IP=10.20.1.10`, `PEER_SITE_ID=x`, `PEER_SITE_IP=10.10.1.10`; X mirrored; `ALL_SITE_IPS=10.10.1.10,10.20.1.10`;
   `TURN_RELAY_MIN=40000`, `TURN_RELAY_MAX=49999`; `DOCKER_POOL=172.31.0.0/16`; `MEET_NETWORK_SUBNET=172.31.250.0/24`;
   lab DNS/NTP/DC values from `deploy/lab/README.md` (PRP 19; placeholder until it exists); `DATA_DISK=/dev/sdb`;
   `TANG_URL=` lab Tang URL. Header comment: "LAB VALUES ONLY — never production (D-80)".
7. **RUN (lab)** `deploy/upstream/fetch-bbb-docker.sh /srv/lab/bbb-docker --record` on lab VM Y (internet on);
   commit the filled lock. Then read the upstream files listed in §4 and write down, for the register: the coturn
   config path and how coturn receives `TURN_SECRET`, the html5 settings path(s), every public-STUN hit
   (`grep -rnE 'stun\.l\.google\.com|stun\.freeswitch\.org|216\.93\.246\.18' .`), every `TODO_CHANGE_ME` hit, the
   bbb-web image name and JVM.
8. **CREATE** `deploy/bbb/env.template` — one line per variable of D-11's table, in `sample.env` order, comments
   citing the D-11 row; lines for unset variables are omitted (not `VAR=`) except where upstream treats empty as
   off; site values as `${SITE_ID}.bbb.internal`, `${SITE_IP}`; every secret as `${SHARED_SECRET}`,
   `${TURN_SECRET}`, `${ETHERPAD_API_KEY}`, `${RAILS_SECRET}`, `${POSTGRESQL_SECRET}`, `${FSESL_PASSWORD}` plus any
   other secret-like key found in `sample.env` at the SHA (`hygiene_sample_secret_values` lists them) — every sample
   secret is replaced, including unused ones (D-11); `GRAPHQL_ADMIN_SECRET=${GRAPHQL_ADMIN_SECRET}` (ours, O-6);
   `SOUNDS_LANGUAGE=en-us-callie`; `ENABLE_COTURN=true`; `ENABLE_LEARNING_DASHBOARD=true` only if the variable exists
   at the SHA (X-6; otherwise the dashboard is on by upstream default and the line is dropped, noted in the register);
   `WELCOME_MESSAGE` / `WELCOME_FOOTER` plain text with no URL (OQ-D29). `bbb_env_template_vars` lists exactly the
   `${…}` names used.
9. **CREATE** `deploy/bbb/overrides/coturn/turnserver.conf` — copy of upstream's file at the SHA (G10), header comment
   with path + SHA, `${COTURN_ALLOWED_PEER_LINES}` after the last `denied-peer-ip` line, `min-port=${TURN_RELAY_MIN}`,
   `max-port=${TURN_RELAY_MAX}`. If upstream renders it from a template at start, this file is that template and the
   mount target is the template path.
10. **CREATE** `deploy/bbb/overrides/html5/bbb-html5.yml` — upstream's own override content at the SHA (if any) plus
    `public.app.showHelpButton: false` and `public.media.forceRelay: true`. Mount target: the path step 7 found;
    register marks it "to be confirmed by PRP 22 (L-3)".
11. **CREATE** `deploy/bbb/overrides/freeswitch/<file>` (and one file per other STUN hit, under a folder named after
    the upstream `mod/` folder) — upstream copy at the SHA with public STUN removed; where FreeSWITCH needs an RTP
    address use `${SITE_IP}` (rendered). Prefer a mount; use `patches/<n>-<topic>.diff` only when the file is
    generated inside an image, and apply it with `git apply --check` then `git apply` in PRP 21's render step (D-20.2).
12. **CREATE** `deploy/bbb/overrides/bbb-web/ca-trust.sh` — usage `ca-trust.sh <bbb-web-image-ref> <ca-bundle.pem>
    <out-dir>`; runs only local images (`docker run --rm --network none --pull never --entrypoint sh <ref> -c …`) to
    print the JVM's `cacerts` path, copies the image's `cacerts` out, splits the bundle (G11) and imports each
    certificate with `keytool -importcert -noprompt -storepass changeit -alias meet-ca-NN` into the copy, writes
    `<out-dir>/cacerts` (0644; public data) and `<out-dir>/cacerts.path` (the in-container path the override must
    mount over). Idempotent: rebuilds from the image's store every run. Called by PRP 21's `install-site.sh` after
    the images are loaded.
13. **CREATE** `deploy/bbb/overrides/docker-compose.override.yml` — bind mounts from `/srv/secure/config/bbb/…`
    (read-only, `:z` only where PRP 19's labels do not already cover it — SELinux note in §7) for O-1 … O-5, O-7;
    `environment: GRAPHQL_ADMIN_SECRET`-style entries for every service step 7 found carrying `TODO_CHANGE_ME` (O-6);
    `image:` pins (G7) and build-only image names (G5). The O-7 mount target is the literal path printed by
    `ca-trust.sh` in the lab, recorded in the register. No `ports:`, no `container_name` changes, no recording
    services.
14. **RUN (lab)** render a lab `.env` for Y with marker secrets (G4a), copy env + override into the checkout, run
    `./scripts/generate-compose`; repeat for X; diff; grep markers. **CREATE**
    `deploy/upstream/compose/docker-compose.yml` from the result and `deploy/upstream/compose/GENERATED_FROM`
    (`bbb-docker <sha>`, `helper <ref@digest>`, `env-flags <compose_stamp value>`, `x-y-identical yes|no`).
15. **CREATE** `deploy/upstream/pin-images.sh` — usage `pin-images.sh <bbb-docker-dir>`; lab only. Runs
    `docker compose -f docker-compose.yml -f docker-compose.override.yml config --images` (plus the compose files of
    20 and 21 when they exist and `--extra <compose.yml>` is given), dies listing every `is_floating_ref` hit; builds
    build-only services with `docker compose build` and tags `local/<service>:<sha7>`; pulls every other ref
    (`docker pull <ref>`); pins the generate-compose helper (`docker pull`, read `RepoDigests`); writes
    `images.lock` sorted by service with the header of §5. Re-running with nothing changed rewrites an identical file
    except the `written` timestamp.
16. **RUN (lab)** `pin-images.sh`; commit `images.lock` and any override `image:` pins it forced.
17. **WRITE** `deploy/bbb/overrides/README.md` — the register table above, filled with the real paths, one row per
    file; a "How to re-check after moving the pin" section (R-2 step 1): fetch new SHA → diff each upstream source
    file against the SHA in our header → re-copy and re-apply → regenerate compose → re-pin → hygiene scan.
18. **CREATE** tests and fixtures (§6) under `deploy/tests/`.
19. **UPDATE** `docs/test-plan.md` — lab cases (next free ids, PRP 01 scheme): "bbb-docker checkout matches the
    lock", "generated compose reproducible for X and Y", "no floating image", "hygiene scan of the checkout and
    generated compose is clean", "coturn relay range and allowed-peer-ip lines present in the running container".

### Pseudocode for the non-obvious parts

```bash
# fetch-bbb-docker.sh — verify step (runs after every checkout)
[[ $BBB_DOCKER_BRANCH != develop && $BBB_DOCKER_COMMIT =~ ^[0-9a-f]{40}$ ]] || die "lock is not a pinned commit"
confirm_sha "$(git -C "$dir" rev-parse HEAD)" "$BBB_DOCKER_COMMIT"
mapfile -t actual < <(git -C "$dir" submodule status --recursive)
for line in "${actual[@]}"; do
  [[ ${line:0:1} == " " ]] || die "submodule not at recorded commit: ${line:1}"   # '-', '+', 'U'
done
diff <(printf '%s\n' "${actual[@]}" | awk '{print $2" "$1}' | sort) \
     <(grep '^BBB_DOCKER_SUBMODULE=' "$LOCK" | cut -d= -f2- | sort) >/dev/null || die "submodule set differs from lock"
log "bbb-docker $BBB_DOCKER_BRANCH at ${BBB_DOCKER_COMMIT:0:7}, ${#actual[@]} submodules verified"

# is_floating_ref
ref=${1##*/}; [[ $ref == *:* ]] || return 0              # no tag → floating
tag=${ref##*:}
[[ $tag =~ ^(latest|stable|edge|develop|main)$ ]] && return 0
[[ $1 == local/*:* && $tag =~ ^[0-9a-f]{7}$ ]] && return 1
[[ $tag =~ ^v?[0-9]+\.[0-9]+\.[0-9]+ ]] && return 1      # x.y.z[-suffix]
return 0

# hygiene_scan — never echo the matching line (G12)
while IFS=$'\t' read -r name regex; do
  grep -nE -- "$regex" "$@" 2>/dev/null | cut -d: -f1,2 | sed "s/\$/:$name/"
done < "$patterns_file" | tee /dev/stderr | grep -q . && return 1 || return 0
```

### Integration points
| Concern | Change |
| --- | --- |
| Render (PRP 21) | `render-site.sh` sources `render-bbb.sh`, `hygiene.sh`; renders `.env` with `render_template deploy/bbb/env.template "$(bbb_env_template_vars)"`, overrides with `bbb_render_overrides`; scans with `hygiene_scan` using `hygiene_fixed_patterns` + `hygiene_sample_secret_values <checkout>/sample.env` |
| Install (PRP 21) | copies `deploy/upstream/compose/docker-compose.yml` and `docker-compose.override.yml` into the checkout; runs `ca-trust.sh`; compares loaded image ids with `images_lock_compare` |
| HAProxy (PRP 20) | adds the `haproxy` row with `source added-by:20`; BBB nginx stays on `127.0.0.1:48087` (bundled HTTPS proxy off) |
| Meet (PRP 21) | adds `dotnet-sdk`, `dotnet-aspnet`, `meet` rows; `Meet:Setup:BbbVersion` rendered from `bbb-docker.lock` (`3.0.39 · <sha7>`) |
| Bundle (PRP 23) | ships `images.lock` rows exactly (D-82), the checkout tar with the lock, the compose files; reuses `hygiene_scan`, `is_floating_ref` |
| Site values | `site.env.template` sections for 19, 20, 21 |

## 6. Validation loop

Conforms to PRP 01 (shell: shellcheck + bats; lab cases in `docs/test-plan.md`).

### Level 1 — lint
```bash
tools/check-shell.sh        # shellcheck every deploy/**/*.sh (incl. fetch, pin, libs, ca-trust.sh), then bats
```

### Level 2 — automated tests (bats, workstation; no network, no Docker)
| Test (`@test` name) | File | Asserts | Rule |
| --- | --- | --- | --- |
| `IsFloatingRef_LatestOrNoTag_IsFloating` | `deploy/tests/lib/images-lock.bats` | `nginx`, `nginx:latest`, `x:stable` floating | D-15 |
| `IsFloatingRef_MajorOrMinorOnly_IsFloating` | same | `redis:7-alpine`, `postgres:16`, `haproxy:3.2` floating | G7 |
| `IsFloatingRef_ExactOrLocalSha_IsPinned` | same | `haproxy:3.2.9`, `bigbluebutton/x:v3.0.39`, `local/bbb-web:abc1234` pinned | D-15 |
| `ImagesLockRows_WrongColumnCount_Fails` | same | fixture with 4 columns → exit 1, names the line | D-15 |
| `ImagesLockCompare_MismatchMissingUnexpected_ReportsEach` | same | three kinds reported, exit 1 | D-15, D-95 |
| `ImagesLockCompare_Identical_Succeeds` | same | exit 0, no output | D-95 |
| `HygieneScan_SampleSecretInRenderedEnv_ReportsFileLineAndNameOnly` | `deploy/tests/lib/hygiene.bats` | output `file:3:sample-secret`; the secret value never appears in output | D-11.2, G12 |
| `HygieneScan_EachFixedPattern_IsDetected` | same | one fixture line per pattern (bbb.example.com, 144.76.97.10, 216.93.246.18, stun.l.google.com, stun.freeswitch.org, TODO_CHANGE_ME) | D-11.2, D-23 |
| `HygieneScan_CleanFiles_Succeeds` | same | exit 0 | D-23 |
| `HygieneSampleSecretValues_SampleEnvFixture_ListsSecretValuesOnly` | same | values of `*SECRET*`, `*PASSWORD*`, `*_KEY` keys; not `DOMAIN` | D-11 |
| `BbbEnvUnknownVars_VariableNotInSample_IsReported` | `deploy/tests/bbb/render-bbb.bats` | template fixture with `FOO=` → `FOO` printed, exit 1 | D-11 |
| `BbbEnvUnknownVars_OwnVariable_IsAllowed` | same | `GRAPHQL_ADMIN_SECRET` not reported | O-6 |
| `EnvTemplate_EverySiteAndSecretVariable_IsInVarList` | same | every `${X}` in `deploy/bbb/env.template` ∈ `bbb_env_template_vars` and vice versa | D-11 |
| `BbbEnvSecretVars_AreTemplateVarsMinusSiteKeys` | same | `bbb_env_secret_vars` = template vars without `SITE_*`/`TURN_RELAY_*`; contains `SHARED_SECRET`, `TURN_SECRET`, `GRAPHQL_ADMIN_SECRET` | D-13, O-6 |
| `EnvTemplate_ForbiddenFlags_AreAbsent` | same | no `ENABLE_HTTPS_PROXY`, `ENABLE_GREENLIGHT`, `ENABLE_RECORDING`, `ENABLE_WEBHOOKS`, `ENABLE_PROMETHEUS_EXPORTER`, `ENABLE_COLLABORA=true`, `LETSENCRYPT_EMAIL`; `ENABLE_COTURN=true`, `SOUNDS_LANGUAGE=en-us-callie` present | D-11, D-25 |
| `EnvTemplate_WelcomeTexts_HaveNoUrl` | same | no `http`/`www.` in `WELCOME_*` | OQ-D29 |
| `CoturnAllowedPeerLines_TwoIps_OneLineEachSortedUnique` | same | `10.20.1.10,10.10.1.10,10.10.1.10` → two sorted lines | O-1 |
| `CoturnAllowedPeerLines_InvalidIp_Fails` | same | `10.10.1.300` → exit 1 | O-1 |
| `BbbRenderOverrides_LabY_MatchesGolden` | same | rendered tree for `lab-y.env` equals `deploy/tests/bbb/golden/lab-y/` | O-1, O-2, O-5 |
| `BbbRenderOverrides_LabX_MatchesGolden` | same | same for X | O-1, O-2 |
| `BbbRenderOverrides_FreeswitchDollarVars_AreUntouched` | same | `$${local_ip_v4}` survives rendering | G9 |
| `BbbRenderOverrides_ComposeOverride_IsCopiedVerbatim` | same | `${GRAPHQL_ADMIN_SECRET:?}` still literal in output | G8 |
| `TurnserverConf_AllowedPeerAfterDeniedPeer_InRenderedFile` | same | line number of first `allowed-peer-ip` > last `denied-peer-ip`; `min-port=40000`, `max-port=49999` | O-1, O-2 |
| `Html5Override_ForceRelayAndHelpButton_AreSet` | same | YAML keys present with the right values (grep on fixed indentation) | O-3, O-4 |
| `SplitPemBundle_ThreeCertificates_WritesThreeFiles` | same | fixture bundle → `cert-01.pem` … `cert-03.pem` | G11 |
| `SplitPemBundle_NoCertificate_Fails` | same | exit 1 | G11 |
| `ComposeStamp_EnvTemplateFlagsChanged_DiffersFromCommittedStamp` | `deploy/tests/upstream/compose.bats` | changing an `ENABLE_*` line in a copy changes the stamp; the committed `GENERATED_FROM` stamp equals `compose_stamp` of the committed template | D-14 |
| `GeneratedCompose_NoMarkerOrSampleSecret_IsInlined` | same | no `GEN_MARKER_` string and no upstream sample-secret value in `deploy/upstream/compose/docker-compose.yml`; `TODO_CHANGE_ME` may appear in the raw file only for a service/key that `docker-compose.override.yml` sets (checked by comparing service + key names) | G4, D-11.2, O-6 |
| `GeneratedCompose_NoRecordingGreenlightCollaboraOrHttpsProxy_Services` | same | service names matching `record|greenlight|collabora|https_proxy|haproxy|nginx-proxy` absent | D-25 |
| `BbbDockerLock_Commit_IsFortyHexAndNotDevelop` | same | lock parses; branch `v3.0.39` | D-10 |
| `DeployScripts_NeverCallUpstreamSetup` | same | no `scripts/setup` in `deploy/**/*.sh` | G3 |
| `ImagesLock_EveryRef_IsPinned` | same | every committed row passes `! is_floating_ref` (except the helper digest row) | D-15 |
| `SiteEnvLabFiles_OnlySampleAddresses` | `deploy/tests/upstream/site-env.bats` | IPs in `lab-*.env` ∈ D-4 samples / lab ranges; keys ⊇ D-12 | D-4, D-80 |

Lab-only bats (`# bats test_tags=lab`, run on the lab VM with `bats --filter-tags lab`):
`FetchBbbDocker_LockedCommit_VerifiesHeadAndSubmodules`, `FetchBbbDocker_TamperedSubmodule_Fails` (moves one
submodule HEAD, expects exit 1), `EnvTemplate_AgainstPinnedSampleEnv_HasNoUnknownVariables`,
`MergedCompose_DummyEnv_HygieneScanClean` (`docker compose -f docker-compose.yml -f docker-compose.override.yml
config` with a dummy-secret `.env` → `hygiene_scan` finds nothing, including `TODO_CHANGE_ME`; PRP 23's bundle build
runs the same check).

```bash
tools/check-shell.sh
```

### Level 3 — run it (lab, internet on; lab VM Y with Docker from PRP 19, then X)
```bash
ssh lab-y 'cd ~/meet-repo && deploy/upstream/fetch-bbb-docker.sh /srv/lab/bbb-docker'
ssh lab-y 'cd ~/meet-repo && bats --filter-tags lab deploy/tests'
ssh lab-y 'cd ~/meet-repo && deploy/upstream/pin-images.sh /srv/lab/bbb-docker'
```
- [ ] `bbb-docker.lock` filled from `--record`; a fresh `fetch-bbb-docker.sh` on lab X reproduces it.
- [ ] generate-compose run for X and Y; marker grep clean (G4); diff result recorded in `GENERATED_FROM` and OQ-D33
      answered (Deviation if per-site).
- [ ] `pin-images.sh` exit 0; `images.lock` committed; re-run produces the same rows.
- [ ] `hygiene_scan` over the checkout (excluding `sample.env`) + generated compose + rendered overrides lists only
      hits that have an override row; after mounts, `docker compose config` + container `cat` of each overridden file
      is clean (the full check is PRP 21's `verify-site.sh`).
- [ ] With PRP 21's install (or a manual lab start in a scratch checkout): coturn listens on 3478 UDP+TCP, its running
      config has `min-port=40000`, `max-port=49999` and both `allowed-peer-ip` lines; no recording, Greenlight,
      Collabora or HTTPS-proxy container runs.
- [ ] `ca-trust.sh` against the pinned bbb-web image prints a `cacerts` path that exists in the image; `keytool -list`
      shows the lab CA aliases. (Callback proof is PRP 22, T-7.)
- [ ] matching `docs/test-plan.md` cases recorded.

## 7. Anti-patterns

- Don't run `./scripts/setup`, `git checkout develop`, or a branch name without the SHA anywhere.
- Don't edit files inside the upstream checkout; every change is an override file, an `image:` line or a checked patch.
- Don't pass `docker-compose.override.yml` through envsubst (G8); don't call envsubst without a variable list (G9).
- Don't reference images by `@sha256:` in compose files (G6), and never leave `latest` or a major-only tag (G7).
- Don't print a matching line from a rendered file (G12) or put a secret value in `GENERATED_FROM`, a lock, a log or a test fixture.
- Don't commit production IPs, DC names or secrets in `lab-*.env` or templates (D-80).
- Don't turn on recording, Greenlight, Collabora, webhooks, Prometheus or the bundled HTTPS proxy "to test something".
- Don't add `:Z` (private) to a bind mount shared by two containers; use PRP 19's `container_file_t` labels or `:z`.
- Don't create a second renderer, logger or SHA checker: use `common.sh` (C-1).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Learning Dashboard (D OQ-D16, X-6) | no | Kept: `ENABLE_LEARNING_DASHBOARD=true` if the variable exists at the SHA, else upstream default; switch-off is Meet's `DisabledFeatures` | you |
| 2 | Prometheus exporter (D OQ-D17) | no | Off (variable unset) | you |
| 3 | Collabora (D OQ-D18) | no | Off, not pinned, not shipped (D-86) | you |
| 4 | Webhooks (D OQ-D19) | no | Off | you |
| 5 | Images by tag or digest in compose (D OQ-D21) | no | Exact tag; image id checked after load (G6) | — |
| 6 | generate-compose per site or shared (D OQ-D33) | no | One shared file if X and Y outputs are identical; else per site + Deviation, PRP 22 extends | lab |
| 7 | Where bbb-docker v3.0.39 mounts `bbb-html5.yml` (D OQ-D3, L-3) | no | Compose override bind mount over the path found in step 7; fallback `clientSettingsOverrideJsonUrl` (PRP 22) | lab proof (PRP 22) |
| 8 | O-7 method (D-24) | no | Mount a `cacerts` built on the VM from the pinned image's own store; fallback `JAVA_TOOL_OPTIONS=-Djavax.net.ssl.trustStore=…` in the override | lab proof (PRP 22, T-7) |
| 9 | Welcome message and footer text (D OQ-D29) | no | `WELCOME_MESSAGE=Welcome to the meeting.`, `WELCOME_FOOTER=` empty; Meet also sends `welcome` (B OQ-15) | you |
| 10 | Where generated compose would inline secrets (G4) | no | Assume not; if the lab shows it does, compose is generated on the VM from the bundled helper image and a Deviation updates D-14 and contracts §10 | lab |

## Contract gaps raised by this PRP

1. **New shared shell libraries not in `contracts.md` §10.** This PRP creates `deploy/scripts/lib/hygiene.sh`,
   `deploy/scripts/lib/images-lock.sh` and `deploy/bbb/lib/render-bbb.sh` (pure functions reused by 21 and 23).
   Proposed rows: owner 18, extended by 21, 23. Add them to §10 in the same piece of work (C-2).
2. **`deploy/upstream/compose/GENERATED_FROM`** (stamp for the D-14 "compose older than template flags" check) is not
   listed. Proposed row: owner 18.
3. **`images.lock` column set** is described in D-15 ("name, tag, image ID, digest, source") but not fixed. This PRP
   fixes it as `service ref id digest source` with a header line recording Docker version and storage driver (G6).
   PRPs 20, 21, 23 must use this format.
4. **Rendered override location.** `contracts.md` §10 lists the override files but not where their rendered copies
   live on the VM. This PRP uses `/srv/secure/config/bbb/<area>/…` (inside D-62's `/srv/secure/config`); PRP 21
   renders there and PRP 19 labels it.
5. **`GRAPHQL_ADMIN_SECRET`** is an `.env` key and a per-site secret that neither `deployment.md` D-13 nor
   `contracts.md` §7 lists; PRP 21's `new-secrets.sh` must generate it (with every other BBB secret) into
   `/srv/secure/secrets/bbb/`.

## Deviations

(empty — filled while building)
