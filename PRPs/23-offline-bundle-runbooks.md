---
id: 23-offline-bundle-runbooks
title: Offline bundle, installation guide and runbooks
status: ready
depends_on: [14-new-meeting, 15-manage-meeting, 17-admin-audit-setup, 22-spike-lab-proofs]
group: 5
milestone: v1
confidence: 6/10
---

# PRP 23 — Offline bundle, installation guide and runbooks

> `depends_on`: **14**, **15**, **17** — the first-version feature list is complete, so the `meet:<version>` image in
> the bundle is the one to hand over, and the runbooks can point at real screens (Admin › Overview *Stop new
> meetings* / *Resume*, Admin › Setup certificate dates, Manage meeting, New meeting). **22** — `docs/lab-proofs.md`
> is filled and its small fixes are merged (the `bbb-html5.yml` mount, the callback method, the bbb-web CA trust,
> the container and backup/rekey proofs), so the bundle carries proven configuration. Transitively: **18** (`images.lock`,
> `bbb-docker.lock`, `hygiene.sh`, `images-lock.sh`), **19** (`packages.txt`, `prepare-vm.sh`), **20**
> (`new-csr.sh`, `install-cert.sh`), **21** (`new-secrets.sh`, `render-site.sh`, `install-site.sh`, `verify-site.sh`,
> `backup-config.sh`, image tars named `images/<service>.tar`).

## 1. Goal

Software crosses the air gap in exactly one way: a versioned offline bundle built in the lab by
`deploy/bundle/build-bundle.sh` and checked on the far side by `deploy/bundle/verify-bundle.sh`, with every file in
`MANIFEST.tsv` and `SHA256SUMS`. Next to it, an engineer without Claude Code has an installation guide (site Y, then
site X) and six runbooks (install, upgrade, backup and restore, certificate renewal, key rotation, add a site) with
prerequisites, exact commands, a check after every step and a rollback. `install-site.sh` refuses a bundle that
fails verification. The air-gap rehearsal's "fix every gap and repeat" loop has a place to record gaps and a rule
for when it ends. Done means: in the lab the bundle builds, verifies on a fresh copy, and a dry run of the
installation guide on a fresh lab VM with internet blocked reaches a green `verify-site.sh`.

**Definition of done**
- [ ] `deploy/bundle/build-bundle.sh` builds `meet-bundle-<bundleVersion>/` with the D-81 layout and fails on every D-83 condition (§5).
- [ ] `deploy/bundle/verify-bundle.sh` checks `SHA256SUMS`, `MANIFEST.tsv` and D-82; `install-site.sh` refuses to run when it fails (D-84).
- [ ] `deploy/bundle/lib/bundle.sh` holds the pure manifest, sums, scan and repoclosure functions, with bats tests on fixture trees.
- [ ] `docs/install-guide.md` and `docs/runbooks/{install,upgrade,backup-restore,certificate-renewal,key-rotation,add-a-site}.md` exist with the sections of §5; `Runbooks_EverySection_IsPresent` passes.
- [ ] `docs/test-plan.md` has the rehearsal cases and the rehearsal gap log (§5).
- [ ] `tools/check-shell.sh` passes.
- [ ] Level 3: bundle built and verified on a fresh copy; guide dry run on a fresh lab VM with internet blocked; or listed under *Deviations* with the reason. The engineer's rehearsal itself is external.

## 2. Why

- Production has no internet and no Claude Code (*Doc › Dev & Test Lab › The approach*, *› Rules that make it work ›
  The lab is outside the air gap*); the bundle and the documents are all the engineers get (*› What the engineers
  receive*). Checksums let [security] scan, verify and transfer it (*Doc › Checklist › Production build*).
- The rehearsal proves the guide works with no internet and no Claude Code before production (*Doc › Implementation
  Plan › How the plan is organised*, phase 4 gate "A clean install from the guide alone").
- This is the last PRP of the v1 critical path (*PRPs/README.md*).
- Design: *Doc › Architecture › Requirements to provision › Offline software bundle*; *Doc › Dev & Test Lab › What
  the engineers receive*; *Doc › Checklist › Scripts and offline bundle* "Download Docker CE RPMs and dependencies",
  "Create checksums for every file in the bundle"; *› Air-gap rehearsal* "Freeze the offline bundle; write the
  installation guide and runbooks", "Fix every gap found …, then repeat until it runs cleanly"; *› Operations and
  go-live*. Rules D-80 – D-86, D-113 – D-115, R-1 – R-6, T-5.

## 3. Scope

**In scope**
- `deploy/bundle/build-bundle.sh`, `deploy/bundle/verify-bundle.sh`, `deploy/bundle/lib/bundle.sh`,
  `deploy/bundle/tools.lock` (Docker Bench commit, Docker RPM key fingerprint).
- Exact Docker CE package versions in `deploy/host/files/packages.txt` (PRP 19 owns the file; this PRP pins the
  versions, OQ-D10).
- **MODIFY** `deploy/scripts/install-site.sh` (PRP 21) to run `verify-bundle.sh` first.
- `docs/install-guide.md`, `docs/runbooks/*.md` (six files).
- The certificate trust pack (*Doc › Architecture › Establishing server certificates*, step 7, owner "Us"):
  `docs/certificates/trust-pack.md` and `deploy/scripts/trust-pack.sh`.
- `docs/test-plan.md` rehearsal cases and gap log (PRP 01 owns the file).
- Bats tests and fixture trees under `deploy/tests/bundle/`, `deploy/tests/docs/` and `deploy/tests/certificates/`.

**Explicitly out of scope** (and the PRP that owns it instead)
- Scripts the guide quotes (`prepare-vm.sh`, `new-csr.sh`, `install-cert.sh`, `new-secrets.sh`, `render-site.sh`,
  `install-site.sh`, `verify-site.sh`, `backup-config.sh`) — **PRPs 19, 20, 21**; this PRP changes them only to fix
  rehearsal gaps, recorded as Deviations in their PRP.
- `maintenance backup|verify|rekey` behaviour — **PRP 03**. Stop/Resume new meetings — **PRP 16**.
- Lab proofs — **PRP 22**. Image and site pins — **PRP 18**, **PRP 21**.
- Product change for more than two sites (router behaviour) — a future PRP for the routing area (**PRP 08**'s
  successor); R-6 only documents the deployment steps.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Fresh VM X and VM Y with internet blocked for the rehearsal | infra | Level 3 dry run uses one fresh lab VM with the router's internet include removed |
| The rehearsal install by an engineer without Claude Code (T-5) | engineer | Documents and bundle are ready; the gap log waits for their findings |
| Repeat of the pilot, cross-site and web app tests | test | Test plan lists the cases with pass/fail columns |
| Bundle scan, checksum verification and transfer across the air gap (D-85) | security | `SHA256SUMS`, `MANIFEST.tsv` and lab scan reports are provided |
| Off-VM encrypted backup storage and schedule; restore tests after go-live | infra | Runbook R-3 names the files and the restore test |
| Monitoring, log collection, patch process through the bundle | infra | Upgrade runbook covers the bundle side only |
| Escrow of LUKS recovery material, database key copies, TURN secret transfer, Hyper-V key protectors | security | Guide marks each hand-off point |
| Certificates for production names | security | Guide's step 5 waits for them |
| Root and BBB Web CA certificates (steps 1–2), and a test certificate from the BBB Web CA for a name outside `bbb.internal` (step 9) | security | `trust-pack.sh` runs on lab fixtures; the trust pack and the constraint proof (TP-16) wait for the real files |
| Acknowledging the trust pack, the laptop pilot and witnessing the constraint proof (steps 7–9) | XA, YA, ZA | The trust pack is ready to send; TP-16 stays open |
| Production `site.env` values (IPs, DCs, groups) | network / AD team / you | Engineer fills `site.env` on the air-gapped side (D-80) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Lab vs production values, bundle contents, determinism, verification, scan/transfer | `PRPs/ai_docs/deployment.md` D-80 – D-86 |
| Database key, backups, configuration backup | `deployment.md` D-113 – D-115 |
| Runbooks | `deployment.md` R-1 – R-6 |
| Owners and external dependencies | `deployment.md` §0, §18 |
| Lab tests the rehearsal repeats | `deployment.md` T-1 – T-10; `bbb-integration.md` L-1 – L-17 |
| Paths and owners | `contracts.md` §10 (bundle, docs rows) |
| Admin actions the runbooks use | `web-app-spec.md` W-110 – W-130 (Stop/Resume new meetings, End, Setup dates) |
| Design doc | `docs/architecture.html` › Architecture › "Requirements to provision" › "Offline software bundle"; Dev & Test Lab › "The approach", "Rules that make it work", "What the engineers receive"; Implementation Plan › "How the plan is organised", "Requests to other teams"; Checklist › "Scripts and offline bundle (in the lab)", "Air-gap rehearsal (in the lab)", "Production build", "Operations and go-live" |
| Canvas | `design/meet-canvas/Admin.dc.html` (Stop new meetings / Resume, End), `AdminSetup.dc.html` (versions, certificate expiry "Renew it at least 30 days ahead") — the screens the runbooks refer to by label |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | "The offline bundle is the only way software crosses the gap"; lab-only data |
| `PRPs/ai_docs/deployment.md` §14, §16 | Rules implemented here |
| `deploy/upstream/images.lock`, `bbb-docker.lock` (18), `deploy/host/files/packages.txt` (19) | What goes in the bundle |
| `deploy/scripts/lib/{common,hygiene,images-lock,site}.sh`, `deploy/bbb/lib/render-bbb.sh` | Reused functions (never re-implement) |
| `deploy/scripts/*.sh`, `deploy/host/prepare-vm.sh` usage blocks | Exact commands the guide quotes |
| `docs/lab-proofs.md` (22) | What is proven; anything "not proven" becomes a known limitation in the guide |
| `docs/test-plan.md` (01) | Case id scheme and existing cases |

### Library / tool notes (lab build host: RHEL 9, same minor as the target, Docker CE as pinned)
- **git**: `git archive --format=tar --prefix=meet/ <tag>` (deterministic for a tag), `git bundle create
  <file> <tag>`, `git log -1 --format=%ct <tag>` (SOURCE_DATE_EPOCH).
- **GNU tar** deterministic flags: `--sort=name --mtime=@$SOURCE_DATE_EPOCH --owner=0 --group=0 --numeric-owner
  --pax-option=exthdr.name=%d/PaxHeaders/%f,delete=atime,delete=ctime`; `gzip -n`.
- **Docker**: `docker save --platform linux/amd64 -o images/<service>.tar <ref>` (the `--platform` flag needs a
  recent Docker Engine; check `docker save --help` on the build host), `docker image inspect`, `docker compose config`.
- **dnf**: `dnf download --resolve --alldeps --installroot <empty dir> --releasever <minor> --destdir <dir>
  <packages>`; `createrepo_c <dir>`; `dnf repoclosure --repofrompath=bundle,<dir> --repo=bundle --check=bundle`
  (`dnf-plugins-core`).
- **coreutils**: `sha256sum` / `sha256sum -c --strict`, `stat -c %s`, `find -type f -printf`.
- **Docker Bench for Security**: git repository at the commit in `deploy/bundle/tools.lock`, shipped as a tar.
- **Image scanner for `scan-reports/`**: lab-only tool (open question 4); never shipped, never run on a site.
- Air gap: `verify-bundle.sh` uses only coreutils and runs on the site VM; `build-bundle.sh` runs only in the lab.

### Known gotchas
```
# CRITICAL G1: `docker save` output is NOT byte-reproducible (layer tar timestamps, store type), and git internals
#   in the bbb-docker checkout (.git/index) are not either. D-83 "deterministic" is enforced at the MANIFEST level:
#   the same tag + lock files give the same set of paths, components, versions (image ids, SHAs, RPM NEVRAs) and
#   sources. `build-bundle.sh --compare <other MANIFEST.tsv>` diffs everything except the sha256/size of image tars
#   and the bbb-docker tar. Our own text files (repo export, compose, docs) must be byte-identical.
# CRITICAL G2: with Docker's containerd image store, `docker save` of an image whose other platforms were never
#   pulled fails ("content digest not found") unless --platform linux/amd64 is given (D-81). After saving, the
#   build loads each tar into a scratch Docker (or checks with `docker load` on the fresh lab VM in Level 3) and
#   compares the id with images.lock — the same check install-site.sh does (PRP 18 G6).
# CRITICAL G3: `dnf download --resolve` without --alldeps/--installroot skips dependencies already installed on the
#   BUILD host, so the bundle misses packages a minimal production VM lacks. Download into an empty installroot for
#   the target release, then prove it with `dnf repoclosure` against the bundle repo only.
# CRITICAL G4: the bundle must contain no secret: no `-----BEGIN … PRIVATE KEY-----`, no file under a `secrets/`
#   path, no rendered .env, no lab-*.env containing a key from `bbb_env_secret_vars`. bats fixtures intentionally
#   contain sample patterns (bbb.example.com …): the scan of shipped config excludes `deploy/tests/` and `tests/`,
#   which are source, not config.
# CRITICAL G5: the raw generated compose may contain upstream's TODO_CHANGE_ME, replaced at run time by the override
#   (PRP 18 O-6). D-83's "TODO_CHANGE_ME in shipped config" is checked on the MERGED config: `docker compose -f
#   docker-compose.yml -f docker-compose.override.yml config` with a dummy-secret .env, scanned with hygiene_scan.
# CRITICAL G6: verifying 20+ GB of image tars takes minutes. verify-bundle.sh writes a stamp
#   /var/lib/meet-install/bundle-<bundleVersion>.verified containing the sha256 of SHA256SUMS; install-site.sh
#   re-runs verification when the stamp is missing or does not match, never skips it otherwise.
# CRITICAL G7: a database key rotation leaves older backups encrypted with the OLD key. The key-rotation runbook
#   keeps the old key in escrow until the last backup made with it has aged out (14 days locally, [infra]'s off-VM
#   retention), and labels escrowed keys with the date range they cover.
# CRITICAL G8: restoring a database: move meet.db, meet.db-wal and meet.db-shm together into a dated folder (never
#   delete the WAL of the live database before the copy is safe), then place the backup as meet.db owned by the
#   Meet UID, 0600. Deleting only the WAL of a live file loses committed transactions.
# CRITICAL G9: secrets never go on a command line in a runbook: new keys travel by file (0400) or stdin, and the
#   guide never shows `cat` of a secret. TURN secret transfer between sites is a file on escrow media [security].
# CRITICAL G10: runbooks are run by engineers who cannot ask Claude Code. Every command is copy-paste complete (no
#   "<your value>" without saying where the value comes from), every step has an expected output, and every
#   failure has a "if this fails" line pointing at a check or a rollback.
# NOT problems — do not defend against them:
#   - Docker CE RPMs are signed by Docker's key, not Red Hat's: the bundle repo carries Docker's public key file
#     and the fingerprint is checked in the lab against Docker's published value (tools.lock).
#   - The bundle is large; splitting it for transfer media is [security]'s choice. SHA256SUMS covers the files,
#     not the transport.
```

## 5. Implementation blueprint

### Contracts used and created
No C#. Files per `contracts.md` §10 (owner 23). Shell contracts:
```bash
# deploy/bundle/lib/bundle.sh  (pure; bats-tested on fixture trees)
bundle_version VERSION TAG_EPOCH          # "<Meet Version>-<yyyymmdd of tag commit, UTC>", e.g. 1.4.0-20261130
bundle_write_sums ROOT                    # SHA256SUMS for every regular file except SHA256SUMS, sorted by path, sha256sum format
bundle_write_manifest ROOT META_TSV       # MANIFEST.tsv: path sha256 size component version source (META_TSV maps path prefixes
                                          # → component/version/source); every file in SHA256SUMS has exactly one row
bundle_verify ROOT                        # sums -c --strict; no file missing from or extra to SHA256SUMS; MANIFEST rows match
                                          # sums and sizes; images/*.tar set == images.lock services (D-82); prints PASS/FAIL lines
bundle_scan_secrets ROOT                  # G4: private-key blocks, */secrets/*, *.env with secret keys; exit 1 on any
repoclosure_unresolved OUTPUT_FILE        # parses `dnf repoclosure` output → "package<TAB>missing dependency" lines
deterministic_tar SRC_DIR OUT_TAR EPOCH   # GNU tar with the flags of §4
manifest_compare A B                      # G1 diff rules; exit 1 on a semantic difference
```

```text
# MANIFEST.tsv
path	sha256	size	component	version	source
images/coturn.tar	<sha256>	<bytes>	image	sha256:<image id>	<ref from images.lock>
rpms/docker-ce-<nevra>.rpm	<sha256>	<bytes>	rpm	<nevra>	download.docker.com (lab)
repo/meet-<tag>.tar	<sha256>	<bytes>	repo	<tag> <git sha>	this repo
bbb-docker/bbb-docker-<sha7>.tar	<sha256>	<bytes>	bbb-docker	<commit sha>	https://github.com/bigbluebutton/docker
```

### Bundle layout (D-81, with the naming PRP 21 relies on)
```
meet-bundle-<bundleVersion>/
  BUNDLE_VERSION                 one line
  MANIFEST.tsv  SHA256SUMS
  verify/verify-bundle.sh  verify/lib/bundle.sh   copies, so the bundle can be checked before the repo tar is unpacked
  repo/meet-<tag>.tar            git archive of the release tag (deploy/, docs/, src/, tests/ …)
  repo/meet-<tag>.gitbundle      git bundle of the tag (history, for engineers who want git)
  bbb-docker/bbb-docker-<sha7>.tar   pinned checkout with submodules and .git (fetch-bbb-docker.sh --verify-only needs it)
  bbb-docker/bbb-docker.lock
  compose/docker-compose.yml  compose/docker-compose.override.yml  compose/haproxy-compose.yml  compose/meet-compose.yml
  images/<service>.tar           one per images.lock row, nothing else (D-82), incl. the generate-compose helper and meet
  images/images.lock
  rpms/*.rpm  rpms/repodata/  rpms/RPM-GPG-KEY-docker-ce
  tools/docker-bench-security-<sha7>.tar
  docs/install-guide.md  docs/runbooks/*.md  docs/test-plan.md  docs/lab-proofs.md
  scan-reports/<service>.json    lab image scans (open question 4)
```

### Task list — in order
1. **CREATE** `deploy/bundle/lib/bundle.sh` (functions above).
2. **CREATE** `deploy/bundle/tools.lock` — `DOCKER_BENCH_URL`, `DOCKER_BENCH_COMMIT` (recorded in the lab),
   `DOCKER_RPM_KEY_FINGERPRINT` (checked in the lab against Docker's published RHEL key fingerprint).
3. **MODIFY** `deploy/host/files/packages.txt` (PRP 19 owns) — pin `docker-ce`, `docker-ce-cli`, `containerd.io`,
   `docker-compose-plugin` to the exact versions installed in the lab (OQ-D10), e.g. `docker-ce-<epoch>:<version>`.
4. **CREATE** `deploy/bundle/build-bundle.sh` — usage `build-bundle.sh --tag <git tag> --out <dir> [--compare
   <old MANIFEST.tsv>]`; lab only; refuses a dirty work tree or a tag that is not `HEAD`. Steps, each failing loudly:
   a. **Pins** — `images_lock_rows`; every ref `! is_floating_ref` except the helper digest row; also every image of
      `docker compose config --images` for the three projects is in `images.lock` (D-83 floating tag).
   b. **Repo** — `git archive` + `git bundle` of the tag; `bundle_version` from `<Version>` and the tag epoch.
   c. **bbb-docker** — `fetch-bbb-docker.sh <scratch>` then `fetch-bbb-docker.sh <scratch> --verify-only`; `deterministic_tar` of the checkout;
      copy the lock.
   d. **Compose** — copy the four compose files; run the merged-config hygiene scan (G5) with a dummy-secret `.env`.
   e. **Images** — for each lock row: `docker image inspect` id equals the lock (D-83 image ID mismatch), then
      `docker save --platform linux/amd64 -o images/<service>.tar <ref>`; copy `images.lock`.
   f. **RPMs** — empty installroot, `dnf download --resolve --alldeps --releasever <minor>` of `packages.txt`;
      Docker's key with fingerprint check; `createrepo_c`; `dnf repoclosure` → `repoclosure_unresolved` empty (D-83
      missing RPM dependency, G3).
   g. **Tools** — clone Docker Bench at the locked commit, `deterministic_tar`.
   h. **Docs** — copy `docs/install-guide.md`, `docs/runbooks/`, `docs/test-plan.md`, `docs/lab-proofs.md`.
   i. **Scans** — image scan reports into `scan-reports/` (open question 4).
   j. **Hygiene** — `hygiene_scan` over shipped config (`repo` export's `deploy/` except `deploy/tests/`, `compose/`)
      with the fixed patterns + upstream sample-secret values (D-83); `bundle_scan_secrets` (G4).
   k. **Sums** — `bundle_write_manifest`, `bundle_write_sums`, then `bundle_verify` on the result (no file absent
      from `SHA256SUMS`, D-83); with `--compare`, `manifest_compare` (G1).
   l. Print the bundle version, total size, file count, and the sha256 of `SHA256SUMS` (the value [security] records).
5. **CREATE** `deploy/bundle/verify-bundle.sh` — usage `verify-bundle.sh <bundle-dir>`; sources only
   `$(dirname "$0")/lib/bundle.sh`, which is self-contained (coreutils + awk, sources nothing — it parses the
   `images.lock` service column itself instead of using `images-lock.sh`, because it must run from
   `<bundle>/verify/` before the repo tar is unpacked); runs `bundle_verify`; on success writes the stamp (G6) and prints the sha256 of `SHA256SUMS` for comparison with the
   value [security] recorded; exit 1 on any failure with the failing paths listed.
6. **MODIFY** `deploy/scripts/install-site.sh` (PRP 21 owns) — first step: run `<bundle>/verify/verify-bundle.sh
   <bundle>` (stamp or full run, G6); refuse with "bundle verification failed — do not install (D-84)" otherwise.
7. **WRITE** `docs/install-guide.md` — sections: *Before you start* (what you received; prerequisites table with
   owners: [infra] VMs per `deploy/hyperv/New-SiteVm.ps1` settings, RHEL with CIS layout, DNS/NTP; [network] IPs,
   views, firewall rules, no TLS inspection; [security] certificates, CA bundle, FIPS decision, escrow; AD team
   service account and groups; [security] bundle transfer); *Conventions* (each step: command, expected output,
   "if this fails"); *Site Y* (R-1 steps 1–10 with exact commands: mount the bundle read-only; `verify-bundle.sh`;
   copy `repo` export to `/srv/secure/repo` after preparation; fill `site.env` from `deploy/sites/site.env.template`
   on the air-gapped side, key by key with the owner of each value (D-80); `prepare-vm.sh` interactive run, reboot,
   unlock check; `new-secrets.sh` (+ `--ldap-password`); escrow hand-off 1 (LUKS recovery passphrase, header
   backup, database key copy, TURN secret for site X); `new-csr.sh` ×4 → [security] → `install-cert.sh` ×4;
   `render-site.sh`; `install-site.sh`; `verify-site.sh` all PASS except the peer row; pilot tests [test]; CIS scans
   [security]); *Site X* (same, with `--turn-secret-file`, then the peer row green on both); *After installation*
   (Admin › Setup shows both sites, versions, certificate dates; hand-over records); *Known limitations* (anything
   "not proven" in `docs/lab-proofs.md`); *Troubleshooting* (one entry per `verify-site.sh` check: what it means,
   what to check, who owns the fix).
8. **WRITE** `docs/runbooks/*.md` — every runbook has the sections *Purpose*, *When*, *Prerequisites* (with owners),
   *Steps* (command, expected output, check), *Rollback*, *Records to keep*:
   - `install.md` (R-1) — short form of the guide's site section for rebuilding one site; links to the guide.
   - `upgrade.md` (R-2) — lab part (move pin, regenerate, re-check overrides, re-pin, rebuild bundle, full test plan:
     points at PRP 18's register "How to re-check" section); production part per site: Admin › Overview › *Stop new
     meetings* (acceptingMeetings = false, W-115) → wait or end after notice → `docker exec meet dotnet
     /app/Meet.Web.dll maintenance backup` → `verify-bundle.sh <new bundle>` → `install-site.sh --upgrade` →
     `verify-site.sh` → *Resume*; both sites in one window, Y then X (D OQ-D28). Rollback: previous bundle's images are
     still loaded; `install-site.sh --upgrade` from the previous bundle; if a migration ran, restore the pre-upgrade
     backup (R-3).
   - `backup-restore.md` (R-3) — what is backed up (D-114 database files in `/srv/secure/meet/backups`, D-115
     `backup-config.sh` archives in `/srv/secure/config-backups`), what [infra] copies off the VM; restore database:
     Stop new meetings and end live meetings (D OQ-D27) → `docker compose -p meet stop` → `docker compose -p meet run
     --rm meet maintenance verify /backups/<file>` → move live files aside together (G8) → copy backup as `meet.db`
     (UID 1654, 0600) → start → start-up encryption check passed in `docker logs meet` → Admin › Audit log shows
     events up to the backup time → Resume. Restore a whole VM: R-1 with escrowed secrets imported (new-secrets
     imports files instead of generating — document the copy into `/srv/secure/secrets` with owners and modes), then
     database restore. Rooms are not restored (they exist only while meetings run). Restore test: in the lab, and
     scheduled after go-live [infra].
   - `certificate-renewal.md` (R-4) — ≥ 30 days ahead (Admin › Setup flags it): `new-csr.sh <name> <usage> --renew` →
     [security] → `install-cert.sh` → `docker exec haproxy haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg` →
     `docker kill -s HUP haproxy` (HAProxy names) or `install-site.sh --upgrade --yes` to copy peer secrets and restart
     Meet (peer names) → `verify-site.sh` → Admin › Setup shows the new date. Rollback: `install-cert.sh` keeps the
     replaced pair as `<base>.crt.previous` / `<base>.key.previous` (PRP 20); move them back and reload or restart the
     same way, while the old certificate is still valid.
   - `key-rotation.md` (R-5) — database key: verified backup → Stop new meetings and end live meetings →
     `new-secrets.sh --rotate meet_db_key` (writes `meet_db_key.new`, 0400) → `chown` it to the image UID (as
     install-site does for `meet_db_key`) → `docker compose -p meet stop` (PRP 03 G14/G20, § 8 Q3: rekey refuses while
     Meet runs) → in a one-off container, with the `.new` file mounted read-only:
     `docker compose -p meet run --rm --no-deps -v /srv/secure/secrets/meet_db_key.new:/run/secrets/meet_db_key.new:ro,Z
     meet maintenance rekey --new-key-file /run/secrets/meet_db_key.new` (PRP 03's interface; the key travels by
     file, G9) → move `meet_db_key.new` over `meet_db_key` (UID, 0400) → start Meet → `verify-site.sh` → new backup → escrow the new
     key; old key kept per G7. TURN secret: one window, both sites: rotate on Y, transfer the file by escrow media
     [security], import on X with `--turn-secret-file`, `render-site.sh` and restart coturn and bbb-web on both
     (service names from the generated compose). BBB shared secret: rotate, `render-site.sh`, copy into Meet's secret,
     restart bbb-docker and Meet. LUKS: add a new recovery passphrase, remove the old slot, `clevis luks regen` if PCR
     values changed, new header backup (PRP 19 G3), escrow.
   - `add-a-site.md` (R-6) — the deployment steps of R-6 as a checklist with owners; the files that change
     (`site.env` keys, HAProxy pass-through rule per peer, `ALL_SITE_IPS` on every site's coturn, Meet `Peers`), and
     the note that router behaviour for more than two sites is a product change not covered by v1.
9. **UPDATE** `docs/test-plan.md` — rehearsal cases: "bundle verifies on the receiving side", "install guide on fresh
   VMs with internet blocked, Y then X, without Claude Code" (T-5) [engineer], "repeat pilot, cross-site and web app
   cases on the rehearsal sites" [test], "upgrade runbook from bundle N to N+1", "database restore test (R-3)",
   "key rotation in the real image (T-8)"; and a **Rehearsal gap log** table: date, bundle version, guide step, what
   happened, gap type (doc / script / bundle / external), fix (commit or owner), re-run result. Exit rule: a rehearsal
   with zero open doc/script/bundle gaps (external gaps listed with their owner).
10. **CREATE** `deploy/scripts/trust-pack.sh <root.pem> <webca.pem>` (sources `lib/common.sh`; `openssl` only) —
    for each certificate prints subject, issuer, SHA-256 fingerprint, `notBefore`/`notAfter`, and the
    nameConstraints extension; exits 1 if the BBB Web CA has no critical nameConstraints permitting only
    `bbb.internal`, is not issued by the given root, or expires within 30 days. **WRITE**
    `docs/certificates/trust-pack.md` — a template with every item of step 7: root and BBB Web CA certificates (file
    names), SHA-256 fingerprints, validity dates, the `bbb.internal` constraint, a test address
    (`https://y.bbb.internal`), a contact, and an acknowledgement table for XA, YA and ZA; each value is pasted from
    `trust-pack.sh` output. Add TP-16's procedure (step 9: us, witnessed by XA, YA, ZA) as a section.
11. **CREATE** tests (§6) with fixture trees under `deploy/tests/bundle/fixtures/` (tiny files; fake image tars).
12. **RUN (lab)** §6 Level 3; record every gap in the gap log; fix in the repo (Deviation in the owning PRP), rebuild
    with a new bundle version, repeat until the dry run is clean.

### Pseudocode for the non-obvious parts
```bash
# bundle_verify ROOT
cd "$ROOT"
sha256sum -c --strict --quiet SHA256SUMS || fail "checksum mismatch"
comm -3 <(find . -type f ! -path ./SHA256SUMS -printf '%P\n' | sort) <(awk '{print substr($2,2)}' SHA256SUMS | sort) \
  | grep -q . && fail "files missing from or extra to SHA256SUMS"
# MANIFEST: same path set; sha and size equal to SHA256SUMS and stat
# D-82: services of images/images.lock == basenames of images/*.tar
diff <(images_lock_rows images/images.lock | cut -f1 | sort) <(find images -name '*.tar' -printf '%f\n' | sed 's/\.tar$//' | sort) \
  >/dev/null || fail "images/ does not match images.lock (D-82)"

# repoclosure_unresolved — dnf prints:
#   package: foo-1.0-1.el9.x86_64 from bundle
#     unresolved deps:
#       libbar.so.1()(64bit)
awk '/^package: /{p=$2} /^ {4}[^ ]/ && p {print p "\t" $1}' "$1"
```

### Integration points
| Concern | Change |
| --- | --- |
| PRP 18 | `images.lock`/`bbb-docker.lock` read; `fetch-bbb-docker.sh`; `hygiene.sh`, `images-lock.sh` reused |
| PRP 19 | `packages.txt` versions pinned here; guide quotes `prepare-vm.sh --site-env … --bundle <mount>` |
| PRP 20 | renewal runbook uses `new-csr.sh --renew`, `install-cert.sh`, HAProxy reload |
| PRP 21 | `install-site.sh` verifies the bundle first; loads `images/<service>.tar`; guide quotes every script |
| PRP 03 | `maintenance backup|verify|rekey` in runbooks |
| PRP 16/17 | Stop/Resume new meetings, End, Setup certificate dates named in runbooks with their on-screen labels |
| docs | `install-guide.md`, `runbooks/`, `test-plan.md` (cases + gap log) |

## 6. Validation loop

Conforms to PRP 01.

### Level 1 — lint
```bash
tools/check-shell.sh
```

### Level 2 — automated tests (bats, workstation, fixture trees)
| Test | File | Asserts | Rule |
| --- | --- | --- | --- |
| `BundleWriteSums_FixtureTree_ListsEveryFileExceptItself` | `deploy/tests/bundle/bundle.bats` | count and order | D-83 |
| `BundleWriteManifest_FixtureTree_OneRowPerFileWithComponent` | same | columns, path set = sums path set | D-81 |
| `BundleVerify_IntactTree_Passes` | same | exit 0 | D-84 |
| `BundleVerify_ModifiedFile_Fails` | same | names the file | D-84 |
| `BundleVerify_ExtraFile_Fails` / `BundleVerify_MissingFile_Fails` | same | — | D-83 |
| `BundleVerify_ManifestShaDiffersFromSums_Fails` | same | — | D-84 |
| `BundleVerify_ImageTarWithoutLockRow_Fails` / `_LockRowWithoutTar_Fails` | same | — | D-82 |
| `BundleScanSecrets_PrivateKeyBlock_Fails` | same | file named, block not printed | G4 |
| `BundleScanSecrets_LabEnvWithSecretKey_Fails` | same | `lab-y.env` containing `SHARED_SECRET=` → exit 1 | G4, D-80 |
| `BundleScanSecrets_TestFixturePatterns_AreIgnored` | same | sample pattern under `deploy/tests/` → exit 0 | G4 |
| `RepoclosureUnresolved_FixtureOutput_ListsPackageAndDependency` / `_CleanOutput_IsEmpty` | same | — | D-83, G3 |
| `BundleVersion_VersionAndEpoch_IsVersionDashUtcDate` | same | `1.4.0`, epoch of 2026-11-30T23:30Z → `1.4.0-20261130` | open question 3 |
| `DeterministicTar_SameTreeTwice_SameSha256` | same | two runs, equal hashes (GNU tar required; `skip` with a message if not GNU tar) | G1 |
| `ManifestCompare_OnlyImageTarShaDiffers_Passes` / `_VersionDiffers_Fails` | same | G1 rules | D-83 |
| `InstallSite_BundleVerificationFails_Refuses` | `deploy/tests/site/install-site.bats` (PRP 21's file, extended) | stub `verify-bundle.sh` exit 1 → exit 1 before any docker call | D-84 |
| `VerifyBundle_Stamp_MatchingSkipsMismatchingReruns` | `deploy/tests/bundle/bundle.bats` | G6 | G6 |
| `Runbooks_EverySection_IsPresent` | `deploy/tests/docs/docs.bats` | each runbook has Purpose, When, Prerequisites, Steps, Rollback, Records to keep | R-1 – R-6 |
| `InstallGuide_EveryScriptPath_ExistsInRepo` | same | every `deploy/…\.sh` in a code block exists | G10 |
| `Docs_NoInternetCommands` | same | no `docker pull`, `git clone`, `curl http`, `dnf install` without `--enablerepo=bbb-bundle`, `./scripts/setup` in guide or runbooks | air gap |
| `Docs_NoSecretOnCommandLine` | same | no `cat .*secrets/`, no `--password`, no `echo` of a secret variable | G9 |
| `TrustPack_ConstrainedWebCa_PrintsFingerprintsValidityAndConstraint` / `_NoNameConstraint_Fails` / `_WrongIssuer_Fails` | `deploy/tests/certificates/trust-pack.bats` (fixture CAs generated by `openssl` in `setup`) | SHA-256 matches `openssl x509 -fingerprint -sha256`; `permitted;DNS:bbb.internal` shown | Doc step 7 |
| `Docs_EveryExternalStep_NamesItsOwner` | same | every line mentioning certificates/escrow/DNS/firewall carries an owner tag in brackets | §0 owners |

```bash
tools/check-shell.sh
```

### Level 3 — run it (lab)
```bash
ssh lab-build 'cd ~/meet-repo && git checkout v<Version> && deploy/bundle/build-bundle.sh --tag v<Version> --out /srv/lab/bundles'
ssh lab-build 'cp -a /srv/lab/bundles/meet-bundle-<v> /srv/lab/fresh-copy/ && /srv/lab/fresh-copy/meet-bundle-<v>/verify/verify-bundle.sh /srv/lab/fresh-copy/meet-bundle-<v>'
# fresh lab VM (infra), router internet include removed (deploy/lab/README.md), bundle attached read-only:
# follow docs/install-guide.md literally for site Y, then X, without Claude Code on the VM
```
- [ ] Bundle builds; `bundle_verify` passes; size and file count recorded; a second build from the same tag passes
      `--compare` against the first (G1).
- [ ] Every image tar loads on the fresh VM with the id from `images.lock` (G2).
- [ ] `prepare-vm.sh` installs Docker from `rpms/` with no repository other than `bbb-bundle` (proves G3).
- [ ] Dry run of the guide on fresh lab VMs with internet blocked reaches `verify-site.sh` all PASS on Y and X; every
      deviation from the guide is a row in the gap log and fixed; repeated until clean.
- [ ] Upgrade runbook exercised from bundle N to N+1 on lab Y; restore runbook exercised with a real backup (R-3);
      database key rotation exercised in the real image (T-8, with PRP 22's proof).
- [ ] The engineer rehearsal (T-5) is scheduled with [infra] and [engineer]; its gaps go into the same log (external).

## 7. Anti-patterns

- Don't ship anything not listed in `MANIFEST.tsv` and `SHA256SUMS`, or an image not in `images.lock` (D-82).
- Don't put a secret, a private key, a rendered `.env` or a production value in the bundle or the docs (G4, D-80).
- Don't write a runbook step that needs the internet, Claude Code, or a value the engineer cannot find (G10).
- Don't put secrets on command lines in docs (G9).
- Don't skip bundle verification because "it was verified before" without the matching stamp (G6).
- Don't "fix" a rehearsal gap on the VM by hand; fix the repo, rebuild the bundle, repeat (*Everything goes through the
  repo*).
- Don't delete only the WAL file when restoring (G8).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Bundle signature in addition to checksums (D OQ-D20) | no | Checksums only; a detached GPG signature of `SHA256SUMS` if [security] asks | security |
| 2 | RHEL minor and internal mirror (D OQ-D9) | no | RPMs for the latest RHEL 9 minor ≥ 9.2 at bundle time in `rpms/`; no mirror | you |
| 3 | Bundle version scheme | no | `<Meet Version>-<yyyymmdd of the tag commit, UTC>`; bundle folder `meet-bundle-<bundleVersion>` | you |
| 4 | Image scanner for `scan-reports/` (D-81 "proposed") | no | A free scanner run in the lab only (e.g. Trivy at a pinned version), JSON per image; [security] may rescan | security |
| 5 | Docs format | no | Markdown as written (no build toolchain); [security] may render for print | — |
| 6 | Restoring while meetings run (D OQ-D27) | no | Stop new meetings and end live meetings at that site first | you |
| 7 | Upgrade window with mixed versions (D OQ-D28) | no | Both sites in one window, Y then X | you |
| 8 | Docker CE version (D OQ-D10) | no | The lab's installed version, pinned in `packages.txt` | us |
| 9 | Where the bundle is mounted on a site VM | no | Read-only media at `/mnt/meet-bundle` (PRP 19 open question 10) | infra |

## Contract gaps raised by this PRP

1. **New files not in `contracts.md` §10:** `deploy/bundle/lib/bundle.sh` (pure functions) and
   `deploy/bundle/tools.lock` (Docker Bench commit, Docker RPM key fingerprint). Proposed rows: owner 23.
2. **`maintenance rekey` interface in contracts.** PRP 03 defines `maintenance rekey --new-key-file <path>` (a key
   on the command line is rejected, 03 G15) and requires the service stopped (03 G14, G20, § 8 Q3). R-5 uses exactly
   that: `docker compose -p meet stop`, then `docker compose -p meet run --rm --no-deps -v
   /srv/secure/secrets/meet_db_key.new:/run/secrets/meet_db_key.new:ro,Z meet maintenance rekey --new-key-file
   /run/secrets/meet_db_key.new`. `contracts.md` §3.13's `MaintenanceCommand` row now states this. The
   earlier `--new-key-stdin` proposal is dropped.
3. **Restore after `docker compose -p meet stop`** uses `docker compose -p meet run --rm meet maintenance verify
   <file>`; this relies on the image entrypoint being `dotnet /app/Meet.Web.dll` (PRP 21) so that arguments pass
   through. Record it in §3.13 as the supported way to run maintenance while Meet is stopped.
4. **`packages.txt`** (PRP 19) gains exact Docker versions here; the proposed §10 row should read "owner 19, extended
   by 23".
5. **D-81 layout** gains `BUNDLE_VERSION`, `repo/*.gitbundle`, `images/<service>.tar` naming and `tools.lock`
   contents; update D-81.
6. **Trust pack** (Doc step 7 and step 9 list "Us"; deployment.md D-59 note called it test-plan work with no file
   owner). This PRP owns `docs/certificates/trust-pack.md` and `deploy/scripts/trust-pack.sh` (registered in
   `contracts.md` §10); PRP 01's TP-16 owner reads "us, witnessed by XA, YA, ZA".

## Deviations

(empty — filled while building)
