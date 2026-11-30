---
id: 22-spike-lab-proofs
title: Spike — lab proofs (BBB callback, uploads, settings mount, container)
status: ready
depends_on: [07-sign-in-change-password, 10-meetings-local-lifecycle, 11-presentations, 21-meet-image-site-scripts]
group: 2
milestone: v1
confidence: 5/10
---

# PRP 22 — Spike — lab proofs (BBB callback, uploads, settings mount, container)

> `depends_on`: **07** — working sign-in and change password against the lab AD (W-24, W-32 proofs, AD sub-codes in
> the log). **10** — the callback endpoint at `/bbb/meeting-ended/{id}` that logs the method and the **names** of the
> query parameters it received (the L-1 evidence), the end handler, the backstop. **11** — the presentation endpoint
> at `/bbb/presentations/{id}` and `Meet:Presentations:MaxBytes` (the number BBB's limit is compared with). **21** —
> lab sites Y and X built only from the repo (`install-site.sh`, `verify-site.sh`), the Meet image, its secrets and
> mounts. Indirectly: **05** (the create parameter set to confirm), **18** (overrides O-3, O-4, O-7, generate-compose),
> **19** (VM preparation, SELinux, Clevis), **20** (HAProxy), **03** (`maintenance backup|verify|rekey`).

## 1. Goal

Every claim the design leaves to "prove in the lab" has a recorded answer. At the end of this PRP,
`docs/lab-proofs.md` holds one row per proof in contracts §11 and the checks listed in §3 below, each marked
**proven**, **not proven** or **partly**, with its evidence (command, output excerpt, screenshot reference), the
date and the exact versions it ran on; every small fix the results called for is made in the owning file (an
override mount, a config default, a code path) in the same piece of work, and the owning PRP's *Deviations* or the
owning ai_doc rule says so; every larger change is listed as follow-up work with an owner PRP; and
`deploy/lab/proofs/` holds the helper scripts (shellcheck clean, bats-tested where pure) that anyone can rerun. No
product feature is added except, only if L-3 fails, the `clientSettingsOverrideJsonUrl` fallback.

**Definition of done**
- [ ] `docs/lab-proofs.md` exists with the summary table (§5) and one section per proof; no row is empty.
- [ ] Every proof in contracts §11 has a result: L-1, L-2/T-7/O-7, L-3, L-10, L-4 – L-9, L-11 – L-17, D-14/D OQ-D33,
      container (D-112 evidence, D-111, T-8, D-114), LDAPS (W-21, W-32, AD sub-codes), D-37, D-68, forwarded headers
      with `"userland-proxy": false` (D-65, X-17).
- [ ] B OQ-3 / W Q-22 (does BBB 3.0.39 sign the callback?) has an answer recorded in `bbb-integration.md` §12 and
      W §17.
- [ ] For each result, the owning PRP's *Deviations* (05, 10, 11, 18, 19, 20, 21, 03, 04, 07) or the owning ai_doc
      rule (B-L table, D rows) is updated in the same piece of work.
- [ ] `docs/test-plan.md` has a case per proof (id, steps, pass condition, last result).
- [ ] `deploy/lab/proofs/*.sh` and `deploy/lab/proofs/lib/*.sh` pass `tools/check-shell.sh`; `deploy/tests/proofs.bats`
      passes; `CreateParameters_MatchLabProofFixture` passes in `Meet.Bbb.Tests`.
- [ ] Follow-up work for anything larger than a small fix is listed in `docs/lab-proofs.md` § Follow-ups with an owner PRP.
- [ ] `tools/check-all.sh` passes.

## 2. Why

- Code was written on documented defaults (B-26 token only, O-7 mounted CA, override mount for `bbb-html5.yml`,
  online backup API, …). Until the lab confirms them, the offline bundle and the installation guide (PRP 23) would
  ship guesses to an air-gapped site where nobody can debug with Claude Code (*Doc › Dev & Test Lab › The approach*,
  *Rules that make it work*).
- Unblocks **23** (the bundle and guide cite these results), and closes the "needs the lab" *Deviations* of 03, 04,
  05, 07, 10, 11, 18 – 21. PRP 12/14 rely on L-1 and L-10 being settled.
- Design: *Doc › Web App › BBB API client* ("Whether BBB 3.0 adds its own signature is to confirm in the lab"),
  *Meeting screen (BBB client)* › *Limits* ("Where bigbluebutton/docker mounts it for v3.0 still needs checking in the
  lab"), *User flows* › *7. Change password* ("Test in the lab"), *Encryption at rest* › *Backups*, *Database
  encryption: how to wire it*; *Doc › Architecture › Inside each VM*, *Offline software bundle*; *Doc › Checklist* ›
  stages "Build lab VM Y from the scripts", "Web app (in the lab)". Rules L-1 – L-17, T-3, T-7, T-8, O-3, O-4, O-7,
  D-14, D-22, D-24, D-37, D-68, D-104, D-110 – D-114, W-24, W-32, B-24 – B-26, B-35, B-38, B-42.

## 3. Scope

**In scope** (proofs, all on lab VM Y first, then X)
| Proof | What exactly is established | Consumer |
| --- | --- | --- |
| L-1 | `meetingEndedURL` on 3.0.39 for each end path: `end` API; moderator "End meeting" in BBB; last user left (≈ 1 min); nobody joined (5 min). Per path: called or not, how many times, HTTP method, query parameter **names** appended, whether any signature/checksum/JWT is added (B OQ-3, W Q-22) | 10 |
| L-2 / T-7 / O-7 | The BBB component that sends the callback and the one that fetches `preUploadedPresentation` reach `https://meet.bbb.internal` through the local HAProxy and trust System O's CA | 10, 11, 18 |
| L-3 | Where bbb-docker v3.0.39 lets `bbb-html5.yml` be mounted so `showHelpButton=false` and `forceRelay=true` take effect; if impossible, the `clientSettingsOverrideJsonUrl` fallback (§5 Task 9) | 18 (05, 06 if fallback) |
| L-10 | `preUploadedPresentation` for every B-35 type offline with Collabora off; BBB's effective upload size limit and accepted formats versus Meet's 31 457 280 bytes (B-35, B OQ-17) | 11 |
| L-4 – L-9, L-11 – L-17 | Each row of `bbb-integration.md` §11 with its pass condition (L-17 only because X-6 keeps the Learning Dashboard) | 05 |
| D-14 / D OQ-D33 | `generate-compose` output for lab X vs lab Y: identical or not | 18 |
| Container | SQLite3MC linux-x64 native library present in the image; `meet.db` not plaintext (D-111); Zetetic SQLCipher opens a Meet-written file with the same key and cipher settings (D-112 evidence for [test]); backup, restore and rekey with WAL in the real image (T-8, D-113, D-114: confirm the backup API or switch to `VACUUM INTO`) | 03, 21 |
| Directory | LDAPS from the container (libldap, `SSL_CERT_FILE`, D-104); AD sub-codes `532`, `773`, `775` observed and mapped (W-24, W-23); expired-password change through the service account's connection (W-32) | 04, 07 |
| Host | HAProxy binds 80/443 with workers not root (D-37); no SELinux AVC denials under enforcing across install, start, a meeting, a backup (D-68) | 19, 20, 21 |
| Forwarded headers | With D-65's `daemon.json` (`"userland-proxy": false`): curl through HAProxy reaches `127.0.0.1:5000` and `127.0.0.1:5001`; the `RemoteIpAddress` Meet logs for HAProxy's connections equals the rendered `Meet:Web:KnownProxies` (X-17); a lab laptop's request is logged with the laptop's address, not the bridge gateway (contracts §11) | 06, 07, 19, 21 |
| Observed only | T-3 (Clevis vTPM unlock after reboot and VM move) is [test]'s; record what was seen during PRPs 19/21 runs | 19 |

**Explicitly out of scope** (and who owns it instead)
- Pilot audio, video and screen share, cross-site media relay (T-1, T-2, T-9), bandwidth (T-10), load tests and
  sizing — **[test]**; this PRP never runs them as tasks.
- Writing the product features themselves — **PRPs 03 – 21**. 22 only applies small confirmed fixes.
- The full end-to-end "organiser starts a meeting with a file through Meet" — first possible in **PRP 14**'s Level 3
  (no create entry point exists before 12/14); 22 proves the pieces (G5).
- Air-gap rehearsal, bundle, guide, runbooks — **PRP 23**.
- Production values of anything (CLAUDE.md "Lab-only data").

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Lab Hyper-V host, lab VMs X and Y, lab router with the FW X / FW Y rules | infra | Nothing can run; PRP stays `in-progress` with the blocker under *Deviations* |
| Lab AD with test users in the right states (expired password, must-change, locked), the two groups, the service account | infra | Directory rows stay "not proven — waiting for infra" |
| Lab CA (root, name-constrained BBB Web CA, issuing CA for peer certificates), lab DNS views | infra | Same |
| Lab client machines on X, Y, Z client networks with Chrome, Edge, Firefox | infra | Browser-side proofs (L-3, L-4 – L-9, L-13, L-15 – L-17) wait |
| Sign-off of D-112 (Zetetic opens the file) and T-8 as checklist items | test | 22 collects the evidence; [test] ticks the checklist |
| Decision if Office files do not convert offline (B OQ-17) | you | Escalated with the evidence; default stays "accept them" |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| The proof list and defaults | `PRPs/ai_docs/contracts.md` §11; §10 rows `deploy/lab/proofs/*`, `docs/lab-proofs.md`, `docs/test-plan.md`, compose "22 (if per-site)", overrides "22 (L-3 fallback, O-7 method)" |
| BBB lab tests | `PRPs/ai_docs/bbb-integration.md` §11 (L-1 – L-17), §12 (OQ-3, OQ-5, OQ-17), B-24 – B-26, B-35 – B-42, §10 |
| Deployment lab tests and rules | `PRPs/ai_docs/deployment.md` T-1 – T-10, D-14, D-22 – D-25, D-37, D-62, D-68, D-95, D-102 – D-104, D-110 – D-114, OQ-D2, OQ-D3, OQ-D33 |
| Directory | `web-app-spec.md` W-21, W-23, W-24, W-31, W-32, W Q-22 |
| Design doc | `docs/architecture.html` › Web App › "BBB API client"; "Meeting screen (BBB client)" › "Limits", "To decide"; "User flows" › "7. Change password"; "Encryption at rest" › "Database encryption: how to wire it", "The database key", "Backups"; Architecture › "Inside each VM"; "Offline software bundle"; Dev & Test Lab › "Rules that make it work", "Lab design"; Checklist stages "Build lab VM Y from the scripts", "Web app (in the lab)" |
| Canvas | none (no UI in this PRP) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Air-gap, lab-only data, "everything goes through the repo", shell rules |
| `deploy/scripts/lib/common.sh` (00) | `log`, `die`, `require_root`, `require_cmd`, `load_site_env` — source it |
| `deploy/scripts/verify-site.sh`, `install-site.sh`, `render-site.sh`, `lib/site.sh` (21) | How a lab site is (re)built; D-95 checks; `bbb_get_meetings_checksum` and `sqlite_header_is_plaintext` to reuse (G9) |
| `deploy/bbb/overrides/README.md` and override files (18) | Where to change a mount (L-3) or the CA trust method (O-7) |
| `deploy/upstream/bbb-docker.lock`, `images.lock` (18, 20, 21) | Versions to record with every result |
| `deploy/upstream/` generate-compose wrapper (18) | D-14 diff |
| `src/Meet.Bbb/BbbApiClient.cs` (05) | The exact create/join parameter order the helpers mirror (G3) |
| `src/Meet.Web/BbbEndpoints/MeetingEndedEndpoint.cs` (10), `PresentationEndpoint.cs` (11) | Log lines the proofs grep |
| `src/Meet.Data/EncryptedConnectionFactory.cs`, `Maintenance/DatabaseMaintenance.cs`, `src/Meet.Web/Maintenance/MaintenanceCommand.cs` (03) | Key form (passphrase vs raw), backup method, CLI verbs |
| `src/Meet.Directory/AdBindError.cs` (04) | Which sub-codes are logged and how |
| `docs/test-plan.md` (01) | Case format |

### Tools and versions (record the exact ones in every result row)
| Tool | Where it runs | Note |
| --- | --- | --- |
| bigbluebutton/docker `v3.0.39` at the SHA in `bbb-docker.lock` | lab VMs | Never `./scripts/setup` (CLAUDE.md) |
| Meet image `meet:<version>` from `images.lock` | lab VMs | Built by PRP 21 |
| HAProxy 3.2.x exact tag from `images.lock` | lab VMs | |
| RHEL 9.x, `getenforce`, `ausearch` (audit package), `ss`, `curl`, `sha256sum`, `od`, `base64` | lab VMs | Already present after PRP 19; install nothing on a site VM by hand |
| Zetetic `sqlcipher` CLI (community edition, 4.x) | the **workstation** or a lab tool VM, never a site VM | Built or installed outside the site VMs (G7) |
| Chrome / Firefox `chrome://webrtc-internals`, `about:webrtc`, dev tools | lab client machines | Screenshots |
| `shellcheck` (pinned on the workstation), `bats-core` 1.11.x | workstation | Level 1–2 |

### Known gotchas
```
# CRITICAL G1 — evidence is lab data but still never contains a secret. Do not paste into docs/lab-proofs.md:
#   the BBB shared secret, a checksum, a join URL, a callback or presentation token value, the database key,
#   a password, or a full request URL with its query. Record parameter NAMES, HTTP methods, messageKeys, counts,
#   exit codes, file headers in hex. Screenshots: crop the address bar of BBB tabs (it holds the join URL until redirect).

# CRITICAL G2 — never put the secret on a command line. Arguments of external commands are visible in
#   /proc/<pid>/cmdline to every user. Read the secret with `read -r` from the file (sudo), hash with
#   `printf '%s' "$call$query$secret" | sha256sum` (printf is a bash builtin), and pass URLs to curl through
#   `curl -K -` with `url = "…"` on stdin, so the checksum is not in argv either.

# CRITICAL G3 — the helper's create must send what Meet sends. A shell copy of the parameter list drifts from
#   BbbApiClient. Keep the ordered parameter NAMES in ONE fixture, deploy/lab/proofs/fixtures/create-parameters.txt,
#   read by the shell helper AND asserted by a Meet.Bbb.Tests test (CreateParameters_MatchLabProofFixture) against
#   BbbApiClient's real query for the no-presentation case. Change one, the other test fails.

# CRITICAL G4 — L-1 needs no Meet room. Create the BBB meeting directly with the helper, with meetingEndedURL =
#   https://meet.bbb.internal/bbb/meeting-ended/<new guid>?token=lab-proof. Meet answers 200 and logs
#   "callback received" with the method and the parameter names (PRP 10), then "no room or token mismatch". That log
#   line is the evidence that the callback arrived, by which method, with which extra parameters — and, because it
#   went through HAProxy's meet.bbb.internal certificate, that the sender trusts System O's CA (L-2/T-7, first half).

# CRITICAL G5 — no create-with-file path through Meet exists yet (PRP 12 and 14 come later). Split L-10:
#   (a) conversion of every type, offline, Collabora off: BBB create by POST with the document inline
#       (<modules><module name="presentation"><document name="x.pdf">BASE64</document></module></modules>);
#   (b) the fetcher's reachability and CA trust: create with preUploadedPresentation =
#       https://meet.bbb.internal/bbb/presentations/<guid>?token=lab-proof → Meet answers 404 (bad token, PRP 11) and logs
#       the GET; the meeting shows a failed upload. That proves the fetch path's TLS. The combined "Meet-signed URL is
#       fetched and converted" is marked "partly" with follow-up "PRP 14 Level 3".

# G6 — BBB's own upload limit is not Meet's. bbb-web's maxFileSizeUpload (bigbluebutton.properties, overridable in
#   /etc/bigbluebutton/bbb-web.properties) is expected to be 30000000 bytes (decimal 30 MB) at many versions, which is
#   SMALLER than Meet's 31457280 (30 MiB). Read the effective value inside the bbb-web container at the pinned SHA
#   (do not assume) and test files at Meet's limit and at BBB's limit ± 1 byte via (a).

# G7 — Zetetic and the key form. Microsoft.Data.Sqlite's Password keyword issues PRAGMA key='<text>': the 64 hex
#   characters are a PASSPHRASE (run through SQLCipher 4's PBKDF2), not a raw key. In the sqlcipher CLI use
#   PRAGMA key = '<the same 64 characters>'; PRAGMA cipher_compatibility = 4; — not x'…' — unless PRP 03's
#   EncryptedConnectionFactory uses the raw form (read it). Open a BACKUP file copied to the workstation, never the
#   live file (WAL), and never install sqlcipher on a site VM.

# G8 — JVM trust is not OS trust. bbb-web is a Java service: `curl` succeeding inside its container proves the OS
#   bundle, not the JVM truststore it uses for the callback and the download. Only a real callback / fetch reaching
#   Meet proves O-7. Record which mechanism PRP 18 used (mounted cacerts or import at start, D-24).

# G9 — reuse before writing. PRP 21's deploy/scripts/lib/site.sh already has sqlite_header_is_plaintext (D-111) and
#   bbb_get_meetings_checksum SECRET_FILE (getMeetings only). Source site.sh; do not write a second header check.
#   For other calls, EXTEND site.sh with bbb_checksum CALL QUERY SECRET_FILE (same no-argv technique) and make
#   bbb_get_meetings_checksum call it with an empty query — one signer for verify-site.sh and the proofs.

# G10 — an override found in the lab is still a repo change. If L-3 shows the right mount path, change
#   deploy/bbb/overrides/docker-compose.override.yml and the register README (18), re-run install-site.sh, and prove
#   it again. Never edit the bbb-docker checkout or a container by hand (CLAUDE.md).

# G11 — SELinux denials are found with `ausearch -m AVC -ts <start>`; `-ts recent` only covers 10 minutes. Record the
#   start time of the proof run and use it. A denial is fixed by a label (:z/:Z) or a minimal policy module in the
#   repo (D-68), never setenforce 0.

# G12 — HAProxy access logs include the query string by default (%r / %{+Q}r). Callback and presentation tokens then
#   land in HAProxy's log. Check the meet frontend's log line during L-1; if the token appears, that is a PRP 20 fix
#   (log %HP — path without query — instead of the request line) and a Contract gap here.

# NOT problems:
#   - Printing a lab join URL to the operator's own terminal so a lab client can open it is fine; it is never stored.
#   - BBB returning SUCCESS + duplicateWarning for a repeated create in the helper (05 G6).
```

## 5. Implementation blueprint

### Files created and changed
```
deploy/lab/proofs/README.md                       how to run each proof, prerequisites, what to record
deploy/lab/proofs/lib/proof.sh                    proof_start (UTC timestamp, versions block), record helpers
deploy/lab/proofs/lib/bbb-api.sh                  uri_encode, bbb_query_from_fixture, bbb_call, bbb_join_url (G2, G3); signs via site.sh
deploy/scripts/lib/site.sh                        EXTEND (21's): bbb_checksum CALL QUERY SECRET_FILE (G9)
deploy/lab/proofs/fixtures/create-parameters.txt  ordered create parameter names (no presentation), one per line (G3)
deploy/lab/proofs/fixtures/presentations/         tiny made-up sample files: sample.pdf .docx .pptx .xlsx .odt .odp .ods .png .jpg
deploy/lab/proofs/bbb-call.sh                     signed getMeetings / getMeetingInfo / end / create-like-meet / join-url
deploy/lab/proofs/callback-proof.sh               L-1, L-2 first half (G4)
deploy/lab/proofs/presentation-proof.sh           L-10 (a) and (b) (G5, G6)
deploy/lab/proofs/html5-settings-proof.sh         L-3 (mounts, files, effective settings hints)
deploy/lab/proofs/container-proof.sh              native library, D-111 header, image user, SSL_CERT_FILE, secret modes
deploy/lab/proofs/database-proof.sh               T-8 / D-114: backup, verify, restore, rekey with WAL under write load
deploy/lab/proofs/signin-load.sh                  write load: failed sign-ins with a made-up unknown username (audit rows)
deploy/lab/proofs/directory-proof.sh              greps Meet's log for sign-in outcomes and AD sub-codes since a time
deploy/lab/proofs/host-proof.sh                   D-37 (HAProxy users, capabilities, listeners), D-68 (AVC since start),
                                                  forwarded headers with userland-proxy false (D-65, X-17)
deploy/lab/proofs/compose-diff-proof.sh           D-14: generate-compose for lab-x and lab-y into temp dirs, diff
deploy/tests/proofs.bats                          pure functions: uri_encode, bbb_checksum (B-10 vectors), fixture reader
tests/Meet.Bbb.Tests/LabProofFixtureTests.cs      CreateParameters_MatchLabProofFixture (G3)
docs/lab-proofs.md                                the report
docs/lab-proofs/                                  cropped screenshots (PNG), referenced by file name (Contract gaps 1)
docs/test-plan.md                                 one case per proof (UPDATE)
+ the small fixes the results call for, each in its owning file (Task 10)
```

### Task list — in order
1. **CHECK** prerequisites: lab sites Y and X built by PRP 21 from a clean checkout and `verify-site.sh` green on
   both; lab AD users in the required states (ask the user if [infra] has not provided them; do not create AD
   objects). Record the blocker under *Deviations* and stop if any is missing.
2. **CREATE** `deploy/lab/proofs/lib/proof.sh`: `proof_start <id>` prints a header with UTC time, hostname, `getenforce`,
   kernel, bbb-docker SHA (from `bbb-docker.lock`), image tags for meet/haproxy/bbb-web (from `images.lock` and
   `docker inspect --format '{{.Config.Image}}'`), and exports `PROOF_STARTED_AT` for G11.
3. **CREATE** `deploy/lab/proofs/lib/bbb-api.sh` (G2, G3, G9; pseudocode below) and
   `deploy/lab/proofs/fixtures/create-parameters.txt`; **CREATE** `tests/Meet.Bbb.Tests/LabProofFixtureTests.cs`
   (reads the fixture by path relative to the repo root via PRP 01's repo-root helper; asserts the names, in order,
   equal BbbApiClient's create query names for a request without a presentation).
4. **EXTEND** `deploy/scripts/lib/site.sh` (21) with `bbb_checksum` and **CREATE** `deploy/tests/proofs.bats`:
   `uri_encode` against PRP 05's encoding vectors (including `Café & Co = 1+1` →
   `Caf%C3%A9%20%26%20Co%20%3D%201%2B1`), `bbb_checksum` against the three B-10 SHA-256 vectors (21's existing
   `bbb_get_meetings_checksum` bats case must still pass), fixture reader. D-111 uses 21's
   `sqlite_header_is_plaintext`. Run `tools/check-shell.sh`.
5. **CREATE** `bbb-call.sh` and run **L-11, L-12, L-14** on lab Y (pass conditions in B §11). Record.
6. **CREATE** `callback-proof.sh` and run **L-1** for the four end paths (pseudocode below). For the BBB-side paths
   (moderator End, last user left) open the printed join URL from a lab Y client. Record method, call count,
   parameter names, signature presence per path; check G12 in HAProxy's log. Record **L-2/T-7 (callback half)**.
7. **CREATE** `html5-settings-proof.sh`; run **L-3**: list where `bbb-html5.yml` is read in the 3.0.39 containers
   (`docker compose config` volumes, `docker inspect` mounts, `find / -name 'bbb-html5*.yml'` inside the html5/bbb-web
   containers), apply the mount through PRP 18's override if needed (G10), then from a lab client confirm no help button
   (screenshot) and relay-only candidates in `webrtc-internals` (screenshot). If no mount works → Task 9.
8. **CREATE** `presentation-proof.sh`; run **L-10 (a)** for each fixture type and the size edges (G6), and **(b)** the
   fetch-path TLS (G5). Record the effective `maxFileSizeUpload`, accepted formats, Collabora state. If an Office type
   fails to convert offline: **escalate to the user** with the evidence (B OQ-17); keep the default.
9. **ONLY IF L-3 FAILED — fallback** (D-22, B-42, B OQ-5): add a static `src/Meet.Web/wwwroot/bbb/client-settings.json`
   (`{"public":{"app":{"showHelpButton":false},"media":{"forceRelay":true}}}` — verify the 3.0.39 key paths in the
   container's `settings.yml` first), a `Meet:Bbb:ClientSettingsOverrideUrl` option (default null; PRP 05's
   `BbbOptions`), and `clientSettingsOverrideJsonUrl` in `BuildCreateQuery` after `welcome` when the option is set;
   update B §4.1, contracts §7 and §9, the fixture of Task 3 and 05's tests. Prove it again. Record as Deviation in 05
   and 18.
10. **RUN** the remaining BBB rows **L-4 – L-9, L-13, L-15, L-16, L-17** from lab clients with the helper's
    `create-like-meet` + `join-url` (both roles, waiting room on and off, mute on and off). Screenshots (G1).
11. **CREATE** `container-proof.sh`, `database-proof.sh`, `signin-load.sh`; run them (pseudocode below). Copy one
    backup file to the workstation and open it with Zetetic `sqlcipher` (G7). Record T-8, D-111, D-112 evidence,
    D-114 decision. If the backup API produces a file that does not open, or loses WAL content: switch PRP 03's
    `DatabaseMaintenance.BackupAsync` to `VACUUM INTO` (a confirmed small fix), re-run, record.
12. **CREATE** `directory-proof.sh`; with the lab users sign in (wrong password, expired `532`, must-change `773`,
    locked `775`, disabled `533`), change an expired password (W-32), and record the Meet log outcomes and the audit
    rows. Record LDAPS from the container (D-104).
13. **CREATE** `host-proof.sh`; run **D-37** and **D-68** after a full day of proof runs (G11). Record. In the same
    script run the **forwarded-headers proof** (contracts §11, D-65): on lab Y confirm `/etc/docker/daemon.json` has
    `"userland-proxy": false`; curl through HAProxy (`https://meet.bbb.internal/healthz` and the peer name) and check
    both loopback publishes `127.0.0.1:5000` and `127.0.0.1:5001` answer; read Meet's log since `PROOF_STARTED_AT` and
    check that the `RemoteIpAddress` it logs for the loopback connections equals `Meet:Web:KnownProxies` in the
    rendered `appsettings.Site.json` (X-17); open Meet from a lab laptop and check its request is logged with the
    laptop's address, not the gateway (PRP 21's `verify-site.sh --client-ip` row). If any part fails: apply the
    contracts §11 fallback as a small fix (`"userland-proxy": true` in PRP 19's
    `deploy/host/files/docker/daemon.json.template` and a CIS Docker exception row in `deploy/cis/exceptions.md`),
    re-run `deploy/host/prepare-vm.sh` and `install-site.sh`, prove it again, record a Deviation in 19 and 21.
14. **CREATE** `compose-diff-proof.sh`; run **D-14**. If the outputs differ, PRP 18's files change to one compose
    file per site (`deploy/upstream/compose/<site>/docker-compose.yml`, contracts §10 compose row) — record as
    follow-up if larger than a path change.
15. **RECORD** T-3 as "observed" from PRP 19/21 runs (reboot unlock seen or not; VM move not attempted unless [test] did).
16. **WRITE** `docs/lab-proofs.md` (format below) and update `docs/test-plan.md`, `bbb-integration.md` §11/§12
    (results, OQ-3 answer), W Q-22, `deployment.md` (OQ-D2, OQ-D3, OQ-D33, D-24 method, D-37, D-114 method), contracts
    §11 "Default until proven" column → "Proven: …", and each owning PRP's *Deviations*.
17. **RUN** §6; tick §1; set `status: done`.

### Pseudocode for the non-obvious parts
```bash
# lib/bbb-api.sh — sourced; set -euo pipefail in callers; never echo the secret or a checksum (G1, G2)
uri_encode() {                       # RFC 3986, UTF-8 bytes, space → %20 (B-8)
  local LC_ALL=C hex out="" byte
  hex=$(printf '%s' "$1" | od -An -v -tx1 | tr -d ' \n')
  for ((i = 0; i < ${#hex}; i += 2)); do
    byte=${hex:i:2}
    case $byte in
      3[0-9]|4[1-9a-f]|5[0-9a]|6[1-9a-f]|7[0-9a]|2d|2e|5f|7e) out+=$(printf "\\x$byte") ;;   # 0-9 A-Z a-z - . _ ~
      *) out+="%${byte^^}" ;;
    esac
  done
  printf '%s' "$out"
}
# in deploy/scripts/lib/site.sh (21's file, extended):
bbb_checksum() {                     # CALL QUERY SECRET_FILE → sha256 checksum on stdout (B-7); secret never in argv
  local call=$1 query=$2 secret
  IFS= read -r secret < "$3" || die "cannot read $3"
  printf '%s' "${call}${query}${secret}" | sha256sum | cut -d' ' -f1
}
# in deploy/lab/proofs/lib/bbb-api.sh:
bbb_call() {                         # call query → XML on stdout; URL via stdin config (G2)
  local call=$1 query=$2 sum url
  sum=$(bbb_checksum "$call" "$query" "$BBB_SECRET_FILE")
  url="https://${SITE_BBB_HOST}/bigbluebutton/api/${call}?${query:+${query}&}checksum=${sum}"
  printf 'url = "%s"\nsilent\nshow-error\ncacert = "%s"\n' "$url" "$CA_BUNDLE" | curl -K -
}
```

```bash
# callback-proof.sh <end-api|moderator-end|last-left|none-joined> — L-1, L-2 (G4)
proof_start "L-1 $path"
id=$(cat /proc/sys/kernel/random/uuid)                    # lowercase GUID (B-11)
cb="https://meet.bbb.internal/bbb/meeting-ended/${id}?token=lab-proof"
query=$(bbb_query_from_fixture "$id" "L-1 ${path}" "$cb")   # every create parameter from the fixture, Meet's values (G3)
bbb_call create "$query" | grep -o '<returncode>[A-Z]*</returncode>'
case $path in
  end-api)      bbb_call end "meetingID=${id}" | grep -o '<returncode>[A-Z]*</returncode>' ;;
  moderator-end|last-left) bbb_join_url "$id" MODERATOR "Lab Proof"; log "open it on a lab client, then $path" ; read -r -p "done? " ;;
  none-joined)  log "waiting 6 minutes for meetingExpireIfNoUserJoinedInMinutes=5"; sleep 360 ;;
esac
sleep 70
docker logs --since "$PROOF_STARTED_AT" meet 2>&1 | grep -F "$id" | grep -E 'callback (received|rejected)'
#   expected evidence: method (GET/POST), parameter names (e.g. [] or [meetingID]), count per path,
#   and whether any parameter looks like a signature (checksum, signature, jwt). Never print the token (it is the
#   literal "lab-proof" here, still not copied into the report).
docker logs --since "$PROOF_STARTED_AT" haproxy 2>&1 | grep -c 'meeting-ended' # G12: does the line contain '?token='?
```

```bash
# database-proof.sh — T-8, D-113, D-114 (runs on the VM; Meet stays up for backup, stopped for restore)
proof_start "T-8"
deploy/lab/proofs/signin-load.sh 300 &                      # 300 failed sign-ins → audit writes (WAL busy)
docker exec meet dotnet Meet.Web.dll maintenance backup     # 03's verb; prints path, bytes, verified
wait
docker exec meet dotnet Meet.Web.dll maintenance verify /backups/<that file>
head -c 16 /srv/secure/meet/data/meet.db | od -An -c          # D-111: must NOT read "S Q L i t e   f o r m a t   3 \0"
count_before=<audit row count via the Audit page or a maintenance read verb if 03 provides one>
# restore: docker compose stop meet → move meet.db, -wal, -shm aside → copy backup to meet.db (owner 1654, 0600, label)
#          → start → /healthz 200 → row count equals the backup's (rows written after the backup are expected lost)
# rekey:   follow R-5 / D-113 using 03's `maintenance rekey` → restart with the new secret → healthz 200 →
#          the old key no longer opens the file (sqlcipher on the workstation with a copied backup made after rekey)
```

`docs/lab-proofs.md` layout:
```markdown
# Lab proofs
Lab-only data. No secret, checksum, token, join URL or password appears in this file.

| Id | Proof | Result | Date (UTC) | Versions | Evidence | Consumer → change made |
| --- | --- | --- | --- | --- | --- | --- |
| L-1 | meetingEndedURL per end path | proven / not proven / partly | 2026-12-… | bbb-docker <sha7>, meet 1.0.0, haproxy 3.2.x | §L-1 | 10 → Deviation 1 |
| … one row per proof in §3 … |

## L-1 meetingEndedURL on 3.0.39
- Command: `deploy/lab/proofs/callback-proof.sh end-api` (and the three other paths)
- Output (excerpt): `callback received GET <id> [meetingID]` …
- Per path: called (yes/no), times, method, parameter names, signature (none / name)
- Screenshot: `docs/lab-proofs/l-1-moderator-end.png` (address bar cropped)
- Conclusion and what changed

## Follow-ups
| What | Why | Owner PRP |
```

### Integration points
| Concern | Change |
| --- | --- |
| Overrides (18) | L-3 mount path, O-7 trust method, bbb-web upload limit override (only if Q3's default is overridden by the user) |
| BBB client (05) | Fixture test (G3); L-3 fallback parameter only if needed; Deviations with L-4 – L-16 results |
| Meetings (10) | L-1 answer: methods, parameters, signature → Deviation; B-26 verify-in-addition only as follow-up |
| Presentations (11) | L-10 answer: `Meet:Presentations:MaxBytes` default possibly lowered to BBB's effective limit (Q3) |
| Data (03) | D-114 method; T-8 evidence |
| Directory (04, 07) | Sub-code mapping confirmed or corrected; W-32 result |
| HAProxy (20) | D-37 result; G12 log format |
| VM preparation (19), site scripts (21) | D-65 `userland-proxy` result; on failure the daemon.json and CIS exception fallback (Task 13) |
| Docs | `docs/lab-proofs.md`, `docs/test-plan.md`, ai_docs result notes, contracts §11 column |

## 6. Validation loop

Conforms to PRP 01: shell logic is bats-tested; lab cases live in `docs/test-plan.md`; lab-only tests carry
`[Trait("Category","Lab")]` (none needed here — the fixture test is a unit test).

### Level 1 — shellcheck, build, format
```bash
tools/check-shell.sh                                  # shellcheck deploy/lab/proofs/**/*.sh + bats
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Where | Asserts | Rule |
| --- | --- | --- | --- |
| `uri_encode: RFC 3986 vectors` | `deploy/tests/proofs.bats` | the six PRP 05 encoding vectors | B-8 |
| `uri_encode: space is %20 never +` | bats | — | B-8 |
| `bbb_checksum: B-10 golden vectors` | bats | the three SHA-256 vectors with secret `lab-secret-not-real` in a temp file | B-10 |
| `bbb_call: secret not in argv` | bats (stub `curl` and `sha256sum` that dump their argv) | argv never contains the secret or `checksum=` | G2 |
| `create fixture: names unique and ordered` | bats | no duplicates, `meetingID` first, `meta_bbb-origin-room-name` last | G3 |
| `CreateParameters_MatchLabProofFixture` | `tests/Meet.Bbb.Tests` | BbbApiClient's create names (no presentation) equal the fixture, in order | G3 |
| `ClientSettingsFallback_*` (only if Task 9 ran) | `Meet.Bbb.Tests`, `Meet.Web.Tests` | parameter sent only when configured; static file served; strict CSP unaffected | B-42 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it (the proofs themselves)
On lab VM Y first, then X, from a clean checkout at `/srv/secure/repo`:
```bash
ssh lab-y 'cd /srv/secure/repo && sudo deploy/scripts/verify-site.sh'                  # green before anything
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/bbb-call.sh getMeetings'      # L-11
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/callback-proof.sh end-api'    # L-1, L-2
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/presentation-proof.sh'        # L-10
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/container-proof.sh'           # D-111, native library
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/database-proof.sh'            # T-8, D-114
ssh lab-y 'cd /srv/secure/repo && sudo deploy/lab/proofs/host-proof.sh'                # D-37, D-68, D-65 forwarded headers
```
- [ ] Every row of `docs/lab-proofs.md` has a result and evidence.
- [ ] Re-running any proof script changes nothing on the VM except the meetings it creates and ends, the audit rows
      sign-in load writes, and backup files in `/backups` (idempotent apart from its own test data).
- [ ] After Task 9/10/11/14 fixes, `install-site.sh` re-run and `verify-site.sh` still green on both sites.

## 7. Anti-patterns

- Don't hand-edit a VM, a container or the bbb-docker checkout to make a proof pass; change `deploy/` and re-run (G10).
- Don't put a secret, checksum, token, join URL, password or database key in the report, a screenshot, a script's
  output or a command line (G1, G2).
- Don't install tools on a site VM by hand (`dnf install sqlcipher`); use the workstation (G7).
- Don't set SELinux to permissive, disable firewalld or relax a CIS rule to get a result (D-68, CLAUDE.md).
- Don't record "proven" without evidence, or a result from a different version than the pinned one.
- Don't implement large changes here; list them as follow-ups with an owner PRP.
- Don't run pilot, cross-site media, bandwidth or load tests; they are [test]'s.
- Don't keep a shell copy of the create parameter list outside the shared fixture (G3).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | If L-3 shows no mount works, which fallback (B OQ-5, D OQ-D3)? | no | `clientSettingsOverrideJsonUrl` pointing at a static file served by Meet on each site (Task 9) | lab proof |
| 2 | If Office files do not convert offline with Collabora off (B OQ-17) | no | Escalate to the user with evidence; keep accepting them (a failed conversion shows in the meeting, B-39) | you |
| 3 | If BBB's effective upload limit is below Meet's 31 457 280 bytes (G6) | no | Lower `Meet:Presentations:MaxBytes` default to BBB's effective limit (config default change in contracts §7, B-35; W-T59 text "30 MB" stays true); raising BBB's limit by a new override is the alternative if the user prefers | you |
| 4 | Which address BBB uses for the callback (D OQ-D2, B OQ-4) | no | `https://meet.bbb.internal` via the local HAProxy (X-19); confirmed or changed by L-1/L-2 | lab proof |
| 5 | If BBB 3.0.39 adds a signature to the callback (B OQ-3, W Q-22) | no | Keep the token as the control (B-26); verifying the signature in addition is a follow-up for PRP 10 | lab proof, you |
| 6 | If the online backup API misbehaves with WAL or the cipher (D-114) | no | Switch to `VACUUM INTO` in PRP 03's `DatabaseMaintenance` (small fix, Task 11) | lab proof |
| 7 | If generate-compose differs per site (D OQ-D33) | no | One compose file per site under `deploy/upstream/compose/<site>/`; PRP 18 follow-up if more than a path change | lab proof |
| 8 | VM move test for Clevis (T-3) | no | [test] runs it; 22 records only what was observed | test |
| 9 | Where screenshots live | no | `docs/lab-proofs/*.png`, cropped (Contract gaps 1) | — |

## Contract gaps raised by this PRP

1. **`docs/lab-proofs/` (screenshots)** and **`deploy/lab/proofs/fixtures/`** (shared create-parameter fixture and
   sample presentations) are not in contracts §10. Add rows (owner 22; the fixture is also read by `Meet.Bbb.Tests`).
2. **HAProxy access-log format:** PRP 20 already logs `%HP` (path without query, its G4). 22 only verifies in the lab
   that no `token=` reaches HAProxy's log (G12); no contract change unless the lab shows otherwise.
3. **Conditional rows if L-3 fails:** `Meet:Bbb:ClientSettingsOverrideUrl` (contracts §7), `/bbb/client-settings.json`
   static file (§9), `clientSettingsOverrideJsonUrl` in B §4.1 and in the fixture. Contracts §11 already names the
   endpoint as "added by 22 only if needed"; it is a static file, not an endpoint type.
4. **`deploy/scripts/lib/site.sh` is not in contracts §10** (PRP 21 creates it); 22 extends it with `bbb_checksum`
   (G9). Add the row (owner 21, extended by 22, 23).
5. **Upload limit mismatch (G6):** if confirmed, contracts §7 `Meet:Presentations:MaxBytes` default and B-35's
   "31 457 280 bytes" change together.

## Deviations

(empty — filled while running the proofs)
