---
id: 19-vm-preparation-lab-network
title: VM preparation script, Hyper-V reference, CIS exceptions, lab definitions
status: ready
depends_on: [00-foundation-scaffold]
group: 5
milestone: v1
confidence: 5/10
---

# PRP 19 — VM preparation script, Hyper-V reference, CIS exceptions, lab definitions

> `depends_on`: **00** — the `deploy/` skeleton, `deploy/scripts/lib/common.sh` (`log`, `die`, `require_root`,
> `require_cmd`, `load_site_env`, `render_template`), `tools/check-shell.sh`, LF line endings, and PRP 01's bats
> layout in `deploy/tests/`. It reads the D-12 keys of `deploy/sites/site.env.template`; if PRP 18 has not created
> that file yet, this PRP creates it with the D-12 keys and PRP 18 extends it (both own sections, see §5 step 1).

## 1. Goal

A freshly installed RHEL VM (Hyper-V Gen 2, CIS Level 2 disk layout, set up by [infra]) becomes a hardened Docker
host for one site by running one idempotent script, `deploy/host/prepare-vm.sh`, from the repo or the offline
bundle, with no internet: CIS Level 2 applied through a tailoring file that skips only the listed exceptions, the
kernel modules and sysctls BBB needs, a LUKS2 data disk at `/srv/secure` unlocked at boot by Clevis, Docker CE from
the bundle's RPMs with its data on that disk, systemd ordering, firewalld zones, SELinux labels and the D-62
directory tree, ending with a summary and a non-zero exit on any failed step. Next to it: the CIS exception list for
[client] approval, a reference Hyper-V script for [infra], and reproducible lab definitions (router rules, DNS views,
AD seed) for [infra] to apply. Done means: on lab VM Y the script runs twice (the second run changes nothing), the
VM reboots and `/srv/secure` unlocks by itself, and the OpenSCAP and Docker Bench results are reflected in
`deploy/cis/exceptions.md`.

**Definition of done**
- [ ] `deploy/host/prepare-vm.sh` and one library per concern in `deploy/host/lib/` (§5) exist; every step prints what it checked and whether it changed anything.
- [ ] Preconditions of D-60 fail fast before anything is changed, and the FIPS check runs before the data disk is touched.
- [ ] `deploy/host/files/` holds the daemon.json and containerd templates, modules-load and sysctl files, the firewalld zone template, systemd drop-ins, the bundle repo template and `packages.txt`.
- [ ] `deploy/cis/tailoring.xml` deselects exactly the SSG rules listed in `deploy/cis/exceptions.md` (`TailoringXml_EveryOsException_IsDeselected`).
- [ ] `deploy/cis/exceptions.md` is pre-filled with every known clash (*Doc › Architecture › Expected clashes with BBB in Docker*) with rule id, reason, compensating control and an approval column.
- [ ] `deploy/hyperv/New-SiteVm.ps1` encodes D-70/D-71 and every section 11 setting, supports `-WhatIf`.
- [ ] `deploy/lab/` holds `router/nftables.conf` (+ `router/internet-on.nft`), `dns/New-LabDnsViews.ps1`, `ad/lab-users.csv`, `ad/New-LabAdSeed.ps1`, `README.md`.
- [ ] `tools/check-shell.sh` passes (shellcheck clean, bats green).
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs the lab / needs a human" with the reason.

## 2. Why

- Every site VM is built the same way by a script, never by hand (*Doc › Dev & Test Lab › Rules that make it work
  › Everything goes through the repo*), and the engineer in the air gap can run it without Claude Code.
- It puts every secret, database and image layer on an encrypted disk that unlocks without a person (*Doc › Web App
  › VM data disk (LUKS2)*), and hardens the host to CIS Level 2 with the exceptions written down for approval
  (*Doc › Architecture › Security baseline: CIS Benchmarks*).
- Unblocks **18**'s Level 3 (Docker on the lab VM for generate-compose and pinning), **20** (firewalld lets 80/443
  in; `/srv/secure/certs` exists), **21** (install onto a prepared VM; Meet UID applied to the folders created
  here), **22** (SELinux and HAProxy binding proofs on a real prepared VM), **23** (`packages.txt` decides which RPMs the
  bundle carries; the install guide's step 3).
- Design: *Doc › Architecture › Requirements to provision › Virtual machine (sites X and Y each)*; *› Security
  baseline: CIS Benchmarks* (all subsections); *Doc › Web App › Encryption at rest › VM data disk (LUKS2)*; *Doc ›
  Dev & Test Lab › Lab design*, *Lab networks*; *Doc › Architecture › Firewall rules*; *Doc › Checklist › Scripts and
  offline bundle* item "Write the VM preparation script", *› Build lab VM Y from the scripts*, *› Set up the dev and
  test lab*. Rules D-44, D-60 – D-71, D-90 – D-92, T-3, T-4.

## 3. Scope

**In scope**
- `deploy/host/prepare-vm.sh`, `deploy/host/lib/*.sh`, `deploy/host/files/**`.
- `deploy/cis/tailoring.xml`, `deploy/cis/exceptions.md`.
- `deploy/hyperv/New-SiteVm.ps1` (reference for [infra]).
- `deploy/lab/**` (definitions for [infra] to apply).
- New `site.env` keys for VM preparation (`ADMIN_SOURCE_RANGE`, `FIPS_MODE`, `TANG_THUMBPRINT`, `CLEVIS_PCR_IDS`) in
  the PRP 19 section of `site.env.template` and the lab files.
- Bats tests for the pure helpers; shellcheck; lab cases in `docs/test-plan.md`.

**Explicitly out of scope** (and the PRP that owns it instead)
- The bbb-docker checkout, `.env`, overrides, image pins — **PRP 18**.
- Generating secrets, chowning Meet folders to the image UID, placing certificates, loading images, starting
  containers — **PRP 21** (`new-secrets.sh`, `install-site.sh`).
- Key and CSR generation, `/srv/secure/certs/{haproxy,peer}` — **PRP 20** (`new-csr.sh`).
- Downloading the RPMs and building the offline bundle — **PRP 23** (this PRP only lists the packages it needs).
- The installation guide and runbooks text (install, LUKS key rotation R-5) — **PRP 23**; this PRP gives the
  commands they quote.
- Proving SELinux labels and HAProxy non-root binding under the full stack (contracts §11 row) — **PRP 22** records
  the result; this PRP sets the labels.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Hyper-V host, lab and production VMs with section 11 settings | infra | Writes `New-SiteVm.ps1` as a reference; Level 3 waits |
| RHEL ≥ 9.2 installed with the CIS Level 2 partition layout; DNS and NTP set | infra | Preflight refuses the VM and says which check failed |
| Lab networks, router VM, lab DNS, AD DC, lab CA, Tang, client machines | infra | Writes `deploy/lab/` files; they are applied by [infra] |
| FIPS 140-3 answer, **before any LUKS disk is created** | security | Default "no FIPS" recorded as `FIPS_MODE=disabled`; the LUKS step refuses when the kernel state differs |
| Approval of the CIS exception list | client | List is pre-filled with an "Approved" column left empty |
| OpenSCAP accepted as evidence; audit log retention; scans on production and after go-live | security | Lab scans run (us + security); production scans are not planned here |
| Escrow of the LUKS recovery passphrase and header backup; Hyper-V key-protector certificates | security | Script prints where the header backup is and reminds the engineer |
| Static IPs, Docker address pool, admin source range, `10.7.7.0/24` unused | network | Lab values from D-4; production values entered into `site.env` by the [engineer] (D-80) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Preconditions, steps, layout, LUKS, Clevis, daemon, RPMs, firewalld, SELinux, scans | `PRPs/ai_docs/deployment.md` D-60 – D-69 |
| Reserved local ports gotcha | `deployment.md` D-44 |
| Hyper-V settings | `deployment.md` §11, D-70, D-71 |
| Lab components, networks, DNS/AD/CA | `deployment.md` D-90 – D-92 |
| Lab tests | `deployment.md` T-2, T-3, T-4 |
| Paths and owners | `contracts.md` §10 rows owned by 19 |
| Design doc | `docs/architecture.html` › Architecture › "Requirements to provision" › "Virtual machine (sites X and Y each)", "Firewall rules", "What the firewalls must not do"; › "Security baseline: CIS Benchmarks" › "Which benchmarks apply", "What Level 2 means for the build", "Expected clashes with BBB in Docker", "Checking compliance in an air gap (free tools)"; Web App › "Encryption at rest" › "VM data disk (LUKS2)"; Dev & Test Lab › "Lab design", "Lab networks", "Rules that make it work" |
| Canvas | none (no UI) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Air-gap rules, "never weaken SELinux/firewalld/CIS", shell conventions |
| `PRPs/ai_docs/deployment.md` §10, §11, §15 | Every rule implemented here |
| `deploy/scripts/lib/common.sh` (PRP 00) | Reuse `log`, `die`, `require_root`, `load_site_env`, `render_template`; add nothing parallel |
| `deploy/sites/site.env.template`, `lab-y.env`, `lab-x.env` (PRP 18) | D-12 keys this script reads |
| `deploy/tests/` helpers (PRP 01) | bats layout, fixtures, `test_tags=lab` |
| On the lab VM: `/usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml`, `oscap info` of it | Exact profile id and rule ids to put in the tailoring file |

### Library / tool notes (versions recorded at run time)
- **RHEL 9.x ≥ 9.2** (OQ-D9). `/etc/os-release` `ID=rhel`, `VERSION_ID`.
- **OpenSCAP + SCAP Security Guide** (RHEL packages `openscap-scanner`, `scap-security-guide`). Profile
  `xccdf_org.ssgproject.content_profile_cis` = "CIS RHEL 9 Benchmark Level 2 – Server". Command:
  `oscap xccdf eval --remediate --tailoring-file deploy/cis/tailoring.xml --profile <tailored id> --results-arf <f>
  --report <f.html> /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml`. Exit codes: 0 all pass, **2 some rules
  failed (not an error)**, 1 error. Record `rpm -q scap-security-guide` and the benchmark version from `oscap info`.
- **cryptsetup** (LUKS2): `luksFormat --type luks2 --batch-mode --label meet-secure --key-file`, `luksAddKey`,
  `luksRemoveKey`, `open`, `luksHeaderBackup --header-backup-file`, `luksDump`, `isLuks --type luks2`.
- **Clevis** (`clevis`, `clevis-luks`, `clevis-systemd`; `tpm2-tools`, `jose`): `clevis luks bind -d <dev> -k <keyfile>
  sss|tpm2 '<json>'`, `clevis luks list -d <dev>`, `clevis luks pass -d <dev> -s <slot>` (pipe only), and
  `systemctl enable clevis-luks-askpass.path`. `clevis-dracut` is not needed: the data disk is not the root volume.
- **Docker CE** (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-compose-plugin`, version OQ-D10) and
  `container-selinux`, installed only with `dnf --disablerepo='*' --enablerepo=bbb-bundle`.
- **firewalld** (`firewall-cmd --permanent`, zone XML in `/etc/firewalld/zones/`), **NetworkManager** (`nmcli
  connection modify <con> connection.zone <zone>`), **SELinux** (`semanage fcontext -a -e`, `-a -t
  container_file_t`, `restorecon -R`, `ausearch -m AVC`), **systemd** drop-ins, **chrony** (`timedatectl show -p
  NTPSynchronized --value`).
- **PowerShell** (Hyper-V module on the host; `DnsServer`, `ActiveDirectory` modules on the lab DC), **nftables**
  on the lab router.
- Air gap: on a site VM the script uses only the bundle's local repository and the internal Tang URL; it never calls
  a public host.

### Known gotchas
```
# CRITICAL G1: FIPS mode changes LUKS key derivation (PBKDF2 instead of Argon2id). Check
#   /proc/sys/crypto/fips_enabled against site.env FIPS_MODE BEFORE luks.sh can format anything; a mismatch dies
#   with "decide FIPS first (OQ-D8)". Never format and then switch FIPS.
# CRITICAL G2: Hyper-V may present disks in a different order on a later boot (/dev/sdb today, /dev/sdc tomorrow).
#   Formatting the wrong disk destroys data. data_disk_state refuses: a disk that holds / or any mounted
#   partition, a disk with partitions or any signature (blkid -p / wipefs -n), and a LUKS device whose label is not
#   `meet-secure`. Accept /dev/disk/by-id/* or by-path/* in DATA_DISK. After formatting, crypttab uses the LUKS UUID.
# CRITICAL G3: the LUKS header holds the keyslots. A header backup taken BEFORE luksAddKey/clevis bind/
#   luksRemoveKey is useless for recovery. Take it once, after the final keyslot layout (end of clevis.sh), and
#   again after any keyslot change (runbook R-5).
# CRITICAL G4: clevis bind needs an existing key. Sequence: random 64-byte temp key in /run (tmpfs, 0600) →
#   luksFormat with it → luksAddKey prompts the engineer for the recovery passphrase (never stored, never echoed,
#   never an argument) → clevis bind -k tempkey → verify Clevis can open (clevis luks pass | cryptsetup open
#   --test-passphrase --key-file -) → luksRemoveKey tempkey → shred the temp file → header backup. A re-run after a
#   failure in between uses the temp key if it still exists (same boot), otherwise clevis prompts for the recovery
#   passphrase.
# CRITICAL G5: `oscap --remediate` with a tailoring file needs --profile set to the TAILORED profile id (the one
#   declared in tailoring.xml), not the base CIS id; with the base id the exceptions are silently ignored. Exit code 2
#   means "some rules still fail", not "remediation crashed".
# CRITICAL G6: CIS remediation installs packages (e.g. aide) with dnf from the DEFAULT repos, which do not exist in the
#   air gap: those fixes fail. Pre-install every package the remediation would install from the bundle first
#   (deploy/host/files/packages.txt, found in the lab with `oscap xccdf generate fix --fix-type bash` + grep for
#   package installs), so PRP 23's bundle carries them.
# CRITICAL G7: sysctl files are applied in lexical order and /etc/sysctl.conf (99-sysctl.conf) is read too. The
#   tailoring deselects the ip_forward rule, AND our file is named 99-zz-meet.conf so it sorts after 99-sysctl.conf;
#   sysctl.sh re-reads the live value after `sysctl --system` and fails if net.ipv4.ip_forward != 1 or the reserved
#   ports differ.
# CRITICAL G8: Docker's data-root on a non-default path is unlabelled for SELinux and containers fail with AVC
#   denials. Add equivalence rules BEFORE Docker's first start: semanage fcontext -a -e /var/lib/docker
#   /srv/secure/docker and -e /var/lib/containerd /srv/secure/containerd; then restorecon -R. Bind-mount sources that
#   are not mounted with :Z (compose file secrets, the bbb-docker checkout, rendered config) need container_file_t.
#   restorecon without -F keeps the MCS categories :Z gave a path, so a re-run does not cut a running container off.
# CRITICAL G9: the data-root cannot move after Docker has run. docker.sh refuses when `docker info` reports a
#   DockerRootDir other than /srv/secure/docker (it never rewrites daemon.json under a live daemon). When the config
#   on disk already matches, it does not restart Docker (a restart of a running site would interrupt BBB even with
#   live-restore).
# CRITICAL G10: with NetworkManager, `firewall-cmd --change-interface` is overwritten by the NM profile's zone at the
#   next activation. Set the zone in the NM connection (nmcli connection.zone) AND in firewalld.
# CRITICAL G11: firewalld rules can lock the engineer out of SSH. firewalld.sh dies before applying when the current
#   SSH client address ($SSH_CONNECTION) is not inside ADMIN_SOURCE_RANGE.
# CRITICAL G12: Tang `clevis luks bind -y` trusts whatever key the URL serves. Instead download the advertisement from
#   TANG_URL, compute its signing-key thumbprints and require one to equal TANG_THUMBPRINT from site.env, then pass the
#   advertisement file to the pin ("adv"). No TANG_THUMBPRINT with a TANG_URL → die.
# CRITICAL G13: PCR 7 (Secure Boot state) changes when the Secure Boot template, firmware or key databases change; a
#   TPM-only binding then fails at boot and the engineer must type the recovery passphrase. That is the expected
#   fallback, documented in R-1; it is why the recovery passphrase exists. T-3 proves reboot and host move.
# CRITICAL G14: AD sub-codes. Setting pwdLastSet=0 makes "must change password" (773), not "password expired" (532).
#   The lab needs both users: lab.mustchange (pwdLastSet=0) and lab.expired (a fine-grained password policy with the
#   shortest MaxPasswordAge the DC accepts, applied to a lab-only group; it expires after that age).
# NOT problems — do not defend against them:
#   - Docker writes its own iptables/nft rules and a `docker` firewalld zone (ACCEPT) for its bridges; that is how
#     bridge traffic works with firewalld. Configure firewalld first, start Docker after, reload firewalld after.
#   - `net.ipv6.conf.all.forwarding` stays 0 (no IPv6 in v1); only the IPv4 forwarding rule is an exception.
```

## 5. Implementation blueprint

### Contracts used and created

No C#. Files per `contracts.md` §10 (owner 19). Shell function contract (all sourced by `prepare-vm.sh`; pure
functions take inputs as arguments or stdin so bats can test them with fixtures):

```bash
# deploy/host/lib/preflight.sh
rhel_version_ok OS_RELEASE_FILE            # exit 0 when ID=rhel and VERSION_ID >= 9.2
fips_state_matches EXPECTED FIPS_FILE      # EXPECTED enabled|disabled vs /proc/sys/crypto/fips_enabled
cis_layout_missing FINDMNT_TARGETS_FILE    # prints each of /tmp /var /var/tmp /var/log /var/log/audit /home not a separate mount
data_disk_state DEV LSBLK_JSON BLKID_OUT ROOT_DISK  # prints empty|ours|foreign|in-use; exit 0 only for empty|ours
validate_prepare_env                       # required keys present and well-formed (IPs, CIDRs, DATA_DISK, FIPS_MODE)
# deploy/host/lib/report.sh
run_step NAME FUNCTION                     # records ok|changed|failed|skipped; after a failure later steps are skipped
print_report                               # table to stdout and /var/lib/meet-prepare/report-<utc>.txt; returns 1 if any failed
ensure_file_content PATH MODE OWNER < content   # writes only when different; prints changed|ok
# deploy/host/lib/luks.sh, clevis.sh
crypttab_line UUID WITH_TANG               # "secure UUID=<uuid> none luks[,_netdev]"
fstab_line WITH_TANG                       # "/dev/mapper/secure /srv/secure xfs defaults[,_netdev] 0 0"
clevis_pin_config PCR_IDS [ADV_FILE]       # tpm2-only or sss t=2 tpm2+tang JSON (exact strings in §6)
clevis_has_binding CLEVIS_LIST_OUTPUT      # exit 0 when a tpm2 or sss binding is listed
# deploy/host/lib/sysctl.sh, docker.sh, firewalld.sh
render_sysctl / render_daemon_json / render_containerd_config / render_bundle_repo BUNDLE_DIR
render_firewalld_zone                      # zone XML from SITE_IP, MEET_NETWORK_SUBNET, ADMIN_SOURCE_RANGE, TURN_RELAY_MIN/MAX
ip_in_cidrs IP CIDR_CSV                    # exit 0 when inside any
interface_for_ip IP IP_ADDR_OUTPUT         # interface name holding IP from `ip -o -4 addr show`
```

### Files

| Path | Content |
| --- | --- |
| `deploy/host/prepare-vm.sh` | Entry: `prepare-vm.sh --site-env <file> --bundle <dir> [--force-cis] [--skip-cis]` (`--skip-cis` only with `MEET_LAB=1` for fast lab iteration, printed in the report) |
| `deploy/host/lib/preflight.sh` | D-60 checks |
| `deploy/host/lib/packages.sh` | bundle repo file + `dnf --disablerepo='*' --enablerepo=bbb-bundle install` of `packages.txt` |
| `deploy/host/lib/cis.sh` | tailored remediation, state stamp, version record |
| `deploy/host/lib/modules.sh` | `/etc/modules-load.d/meet-bbb.conf`, `modprobe` |
| `deploy/host/lib/sysctl.sh` | `/etc/sysctl.d/99-zz-meet.conf`, verify live values |
| `deploy/host/lib/luks.sh` | format, recovery passphrase slot, XFS, crypttab/fstab, mount |
| `deploy/host/lib/clevis.sh` | bind, verify, remove temp slot, header backup, `clevis-luks-askpass.path` |
| `deploy/host/lib/dirs.sh` | D-62 tree |
| `deploy/host/lib/selinux.sh` | fcontext rules, restorecon, AVC count |
| `deploy/host/lib/systemd.sh` | `RequiresMountsFor=/srv/secure` drop-ins |
| `deploy/host/lib/docker.sh` | daemon.json, containerd config, enable/start, verify |
| `deploy/host/lib/firewalld.sh` | zone XML, interface + NM zone, trusted `10.7.7.0/24`, reload |
| `deploy/host/lib/report.sh` | step runner and report |
| `deploy/host/files/packages.txt` | one RPM name per line: docker-ce, docker-ce-cli, containerd.io, docker-compose-plugin, container-selinux, clevis, clevis-luks, clevis-systemd, tpm2-tools, jose, cryptsetup, xfsprogs, policycoreutils-python-utils, openscap-scanner, scap-security-guide, chrony, firewalld, plus the CIS-remediation packages found in the lab (G6) |
| `deploy/host/files/yum.repos.d/bbb-bundle.repo.template` | `[bbb-bundle]`, `baseurl=file://${BUNDLE_DIR}/rpms`, `enabled=0`, `gpgcheck=1`, `gpgkey=` Docker key from the bundle + Red Hat release key |
| `deploy/host/files/docker/daemon.json.template` | D-65 exactly, `${DOCKER_POOL}` |
| `deploy/host/files/containerd/config.toml` | `disabled_plugins = ["cri"]`, `root = "/srv/secure/containerd"` (config `version` matching the installed containerd major; checked by docker.sh) |
| `deploy/host/files/modules-load.d/meet-bbb.conf` | `iptable_raw`, `iptable_filter` |
| `deploy/host/files/sysctl.d/99-zz-meet.conf.template` | `net.ipv4.ip_forward = 1`, `net.ipv4.ip_local_reserved_ports = 32768,${TURN_RELAY_MIN}-${TURN_RELAY_MAX}` |
| `deploy/host/files/firewalld/meet-site.xml.template` | zone `meet-site` (ports and rich rules of D-67) |
| `deploy/host/files/systemd/docker.service.d/10-meet-secure.conf`, `containerd.service.d/10-meet-secure.conf` | `[Unit]` `RequiresMountsFor=/srv/secure` |
| `deploy/cis/tailoring.xml` | XCCDF 1.2 tailoring, profile `xccdf_org.ssgproject.content_profile_cis_meet` extending the CIS profile; one `<select selected="false">` per OS exception |
| `deploy/cis/exceptions.md` | exception table (below) |
| `deploy/hyperv/New-SiteVm.ps1` | reference VM creation |
| `deploy/lab/router/nftables.conf`, `router/internet-on.nft` | lab firewall without NAT between lab networks; internet egress (with masquerade on the uplink only) as a separate, removable include |
| `deploy/lab/dns/New-LabDnsViews.ps1` | two DNS views (D-50, D-92) with client-subnet policies |
| `deploy/lab/ad/lab-users.csv`, `ad/New-LabAdSeed.ps1` | made-up users, groups, service account |
| `deploy/lab/README.md` | lab address plan, order of application, how to switch internet off for the rehearsal |

### `deploy/cis/exceptions.md` — rows to pre-fill
Columns: `#`, Benchmark (RHEL / Docker), Rule id (SSG rule id for RHEL; Docker Bench check id recorded from the lab run),
Recommendation, Why BBB needs it, Compensating control, Scope (host / container list), Approved by [client] (empty), Date.

| # | Benchmark | Recommendation | Why | Compensating control |
| --- | --- | --- | --- | --- |
| E-1 | RHEL (`xccdf_org.ssgproject.content_rule_sysctl_net_ipv4_ip_forward`) | IP forwarding disabled | Docker bridge networks need it | Host firewall zones (D-67); perimeter firewalls; no routing role |
| E-2 | Docker | Do not share the host's network namespace | mediasoup, coturn, HAProxy use host networking by design | Only those three; firewalld zone limits ports; resource limits |
| E-3 | Docker | Default seccomp profile not disabled | bbb-docker runs mediasoup with `seccomp:unconfined` | Only that container; SELinux enforcing confines it |
| E-4 | Docker | Restrict Linux capabilities | FreeSWITCH needs NET_ADMIN, NET_RAW, SYS_NICE | Only FreeSWITCH; on BBB's internal network only, no host ports |
| E-5 | Docker | Run as non-root; read-only root filesystem | Several upstream BBB images run as root and write to their filesystem | Our own containers (Meet, HAProxy workers) comply; SELinux; images pinned and scanned |
| E-6 | Docker | User-namespace remapping enabled (L2) | Host-networked containers cannot use it (OQ-D30) | SELinux, seccomp default for all others, no-new-privileges on our containers |
| E-7 | Docker | Inter-container communication restricted (`icc=false`) | bbb-docker containers talk on `10.7.7.0/24` | Isolated bridge; Meet on its own network (D-100) |
| E-8 | Docker | Authorisation plug-in | Extra component; not available offline in v1 | Docker socket root-only; SSH restricted to admin range; auditd rules on docker |
| E-9 | RHEL/Docker | Firewall default deny with one tool | Docker writes its own rules beside firewalld | firewalld and Docker configured together and tested (T-4) |
| E-10+ | — | Rows added from the lab OpenSCAP and Docker Bench runs | — | — |

### Task list — in order
1. **MODIFY** `deploy/sites/site.env.template` (PRP 18 owns; create with the D-12 keys first if 18 has not run) —
   under `# --- PRP 19 adds below ---`: `ADMIN_SOURCE_RANGE` (CIDR list, [network]), `FIPS_MODE` (`disabled` default,
   [security], OQ-D8), `TANG_THUMBPRINT` (required when `TANG_URL` is set, [infra]), `CLEVIS_PCR_IDS` (`7`).
   **MODIFY** `lab-x.env`, `lab-y.env` with lab values (`ADMIN_SOURCE_RANGE` = lab management network,
   `deploy/lab/README.md`).
2. **CREATE** `deploy/host/lib/report.sh` (`run_step`, `print_report`, `ensure_file_content`).
3. **CREATE** `deploy/host/lib/preflight.sh` — `require_root`; `validate_prepare_env`; RHEL ≥ 9.2; SELinux
   `Enforcing`; `mokutil --sb-state` = enabled; `/dev/tpmrm0` exists; CIS mounts; FIPS match (G1); chrony synced;
   bundle dir has `rpms/repodata/repomd.xml`; data disk state (G2). Any failure → print the report and exit 1 before
   changing anything. Warn (not fail) if chrony uses a Hyper-V PTP refclock (OQ-D26 is [infra]'s integration setting).
4. **CREATE** `deploy/host/lib/packages.sh` + `files/packages.txt` + repo template — install only what is missing.
5. **CREATE** `deploy/cis/tailoring.xml`, `deploy/cis/exceptions.md` (rows above), `deploy/host/lib/cis.sh` — skip
   when `/var/lib/meet-prepare/cis.stamp` equals `<ssg version> <sha256 of tailoring.xml>` unless `--force-cis`;
   run remediation (G5), keep ARF and HTML under `/var/lib/meet-prepare/cis/`, write the stamp, record SSG and
   benchmark versions in the report, flag "reboot required".
6. **CREATE** `deploy/host/lib/modules.sh`, `deploy/host/lib/sysctl.sh` and their files (G7).
7. **CREATE** `deploy/host/lib/luks.sh` (pseudocode below): state `ours` → ensure open + crypttab/fstab + mounted,
   no format; state `empty` → requires a TTY (`[[ -t 0 ]]`) for the recovery passphrase, else die "run
   interactively"; format, add passphrase slot, open, `mkfs.xfs -L meet-data`, crypttab/fstab via
   `ensure_line_in_file`-style helper, mount, `systemctl daemon-reload`.
8. **CREATE** `deploy/host/lib/clevis.sh` — binding present (`clevis luks list`) → only verify; else bind with
   `clevis_pin_config` (G4, G12), verify, remove temp slot, header backup (G3) to
   `/root/luks-header-${SITE_ID}-<utc>.img` (0400) and print: path, "hand to [security] for offline escrow with the
   recovery passphrase, then `shred -u <path>`". `systemctl enable clevis-luks-askpass.path`; with Tang also
   `systemctl enable remote-cryptsetup.target`.
9. **CREATE** `deploy/host/lib/dirs.sh` — D-62 tree: `/srv/secure` 0755 root; `docker` 0711, `containerd` 0711,
   `bbb-docker` 0700, `meet/data` 0700, `meet/backups` 0700, `secrets` 0700, `secrets/bbb` 0700, `certs` 0700,
   `config` 0755 — all root (PRP 21 chowns `meet/*` to the image UID; PRP 20 creates `certs/haproxy`, `certs/peer`).
10. **CREATE** `deploy/host/lib/selinux.sh` (G8) — idempotent `semanage fcontext` (query `-l -C` first), then
    `restorecon -R /srv/secure` (no `-F`); report the AVC count since boot (`ausearch -m AVC -ts boot`, 0 expected).
11. **CREATE** `deploy/host/lib/systemd.sh` — drop-ins, `daemon-reload` only when changed.
12. **CREATE** `deploy/host/lib/docker.sh` — render and place daemon.json, containerd config; G9 guard;
    `systemctl enable --now containerd docker`; verify `docker info`: `DockerRootDir=/srv/secure/docker`, `selinux` in
    `SecurityOptions`, logging driver `local`; record `docker version` and the storage driver in the report (PRP 18 G6
    needs them identical to the lab).
13. **CREATE** `deploy/host/lib/firewalld.sh` — G11 guard; render zone XML to `/etc/firewalld/zones/meet-site.xml`;
    `firewall-cmd --reload`; bind the interface holding `SITE_IP` to `meet-site` in firewalld and NM (G10); add
    `10.7.7.0/24` to `trusted`; reload again after Docker is running; verify with `firewall-cmd --zone=meet-site
    --list-all`.
14. **CREATE** `deploy/host/prepare-vm.sh` — parse args, source `common.sh` and libs, `load_site_env`, then
    `run_step` in this order: preflight → packages → cis → modules → sysctl → luks → clevis → dirs → selinux →
    systemd → docker → firewalld → `print_report`. (Order note: dirs, SELinux labels and systemd drop-ins come before
    Docker's first start; see *Contract gaps* 2.)
15. **CREATE** `deploy/hyperv/New-SiteVm.ps1` — `[CmdletBinding(SupportsShouldProcess)]`, parameters `-VmName`,
    `-SwitchName`, `-VmPath`, `-ProcessorCount` (16), `-MemoryGB` (32), `-SystemDiskGB` (100), `-DataDiskGB` (200,
    OQ-D13); refuses the `Default Switch` and any internal/private switch; checks host logical processors against the
    sum of 100 %-reserved VMs (D-70); `New-VM -Generation 2`, `Set-VMProcessor -Reserve 100`, `Set-VMMemory
    -DynamicMemoryEnabled $false`, `Set-VMKeyProtector -NewLocalKeyProtector`, `Enable-VMTPM`, `Set-VMFirmware
    -EnableSecureBoot On -SecureBootTemplate MicrosoftUEFICertificateAuthority`, `Set-VMSecurity
    -EncryptStateAndVmMigrationTraffic $true`, `Set-VM -CheckpointType Disabled -AutomaticCheckpointsEnabled $false`,
    second VHDX attached as data disk, `Disable-VMIntegrationService -Name 'Time Synchronization'` (OQ-D26); ends by
    printing the D-71 reminder (back up the key-protector certificates). Idempotent: an existing VM is checked and
    reported, never changed without `-Force`.
16. **CREATE** `deploy/lab/README.md` — the lab plan with made-up lab-only ranges: servers X `10.10.1.0/24`, clients
    X `10.10.2.0/24`, servers Y `10.20.1.0/24`, clients Y `10.20.2.0/24`, clients Z `10.30.2.0/24` (D-4), lab services
    `10.99.0.0/24`, lab management (workstation) `10.99.1.0/24`; what [infra] applies in which order; how to switch the
    internet include off for the rehearsal; the lab CA layout of D-92 (root, name-constrained BBB Web CA subordinate,
    issuing CA for peer certificates) as instructions for [infra].
17. **CREATE** `deploy/lab/router/nftables.conf` — `table inet meet_lab`; `forward` policy drop; established/related
    accept; one rule per row of *Doc › Architecture › Firewall rules* with lab addresses (VM↔VM TCP 443; coturn relay
    UDP 40000–49999 → other VM UDP 24577–32768 both ways; clients X → VM X, clients Y/Z → VM Y on TCP 80/443 and
    UDP/TCP 3478; VMs → lab services DNS 53, NTP 123, LDAPS 636, CA HTTP for AIA/CRL; management → VMs TCP 22); log and
    drop the rest (so T-2 "X client cannot reach VM Y" holds); `input` allows Tang from the server networks. No
    `masquerade`/`snat`/`dnat` in this file. `router/internet-on.nft` adds egress to the uplink with masquerade on the
    uplink interface only.
18. **CREATE** `deploy/lab/dns/New-LabDnsViews.ps1` — idempotent (`Get-*` before `Add-*`): zone `bbb.internal`,
    client subnets `LabSiteX` (`10.10.0.0/16`) and `LabSiteYZ` (`10.20.0.0/16`, `10.30.0.0/16`), zone scopes per
    view, A records of D-50 in each scope, `Add-DnsServerQueryResolutionPolicy` per subnet; the default scope answers
    as the Y/Z view (OQ-D32).
19. **CREATE** `deploy/lab/ad/lab-users.csv` (made-up names only: `lab.admin1`, `lab.org1`, `lab.org2`,
    `lab.nested` (via a nested group, W-12), `lab.user1`, `lab.user2`, `lab.expired`, `lab.mustchange`,
    `lab.disabled`, `svc-meet-ldap`) and `New-LabAdSeed.ps1` — OU `Lab-Meet`, groups `Meet-Admins`,
    `Meet-Organisers`, `Meet-Organisers-Nested`, `Lab-ShortExpiry`; fine-grained password policy for `lab.expired`
    (G14); `pwdLastSet=0` for `lab.mustchange`; random passwords written only to `-PasswordOutFile` (refuses a path
    inside a git work tree), never printed.
20. **CREATE** tests (§6) and fixtures under `deploy/tests/host/` and `deploy/tests/lab/`.
21. **UPDATE** `docs/test-plan.md` — lab cases: "prepare-vm second run reports no change", "T-3 reboot unlock",
    "T-3 host move unlock" [test], "OpenSCAP report with exceptions only", "Docker Bench report with exceptions only",
    "T-2 X client cannot reach VM Y", "T-4 full stack under CIS L2 + SELinux enforcing" (run after PRP 21).

### Pseudocode for the non-obvious parts

```bash
# luks.sh — empty disk path (state "ours" skips straight to ensure_open/ensure_tab_lines/mount)
fips_state_matches "$FIPS_MODE" /proc/sys/crypto/fips_enabled || die "FIPS state differs from FIPS_MODE (OQ-D8)"
[[ -t 0 ]] || die "data disk is empty: run prepare-vm.sh in an interactive terminal to set the recovery passphrase"
umask 077; TEMP_KEY=/run/meet-luks-temp.key; head -c 64 /dev/urandom > "$TEMP_KEY"
cryptsetup luksFormat --type luks2 --batch-mode --label meet-secure --key-file "$TEMP_KEY" "$DATA_DISK"
log "Enter the LUKS RECOVERY passphrase twice. It is not stored. Hand it to security for escrow."
cryptsetup luksAddKey --key-file "$TEMP_KEY" "$DATA_DISK"              # prompts on the TTY
cryptsetup open --key-file "$TEMP_KEY" "$DATA_DISK" secure
mkfs.xfs -L meet-data /dev/mapper/secure
uuid=$(cryptsetup luksUUID "$DATA_DISK"); with_tang=$([[ -n $TANG_URL ]] && echo 1 || echo 0)
ensure_line /etc/crypttab "$(crypttab_line "$uuid" "$with_tang")"; ensure_line /etc/fstab "$(fstab_line "$with_tang")"
mkdir -p /srv/secure && mount /srv/secure

# clevis.sh
if clevis_has_binding "$(clevis luks list -d "$DATA_DISK")"; then verify_clevis_opens; return; fi
adv=""; if [[ -n $TANG_URL ]]; then
  curl -sfg "$TANG_URL/adv" -o /run/meet-tang.adv
  # thumbprints of the advertisement's verify keys, computed as clevis-encrypt-tang does (jose fmt/jwk use/jwk thp)
  tang_adv_thumbprints /run/meet-tang.adv | grep -qx "$TANG_THUMBPRINT" || die "Tang key thumbprint mismatch"
  adv=/run/meet-tang.adv
fi
key_opt=(); [[ -f $TEMP_KEY ]] && key_opt=(-k "$TEMP_KEY")              # else clevis prompts for the recovery passphrase
clevis luks bind -d "$DATA_DISK" "${key_opt[@]}" "$( [[ -n $adv ]] && echo sss || echo tpm2 )" \
     "$(clevis_pin_config "$CLEVIS_PCR_IDS" "$adv")"
verify_clevis_opens        # clevis luks pass -d DEV -s SLOT | cryptsetup open --test-passphrase --key-file - DEV
[[ -f $TEMP_KEY ]] && { cryptsetup luksRemoveKey --batch-mode "$DATA_DISK" "$TEMP_KEY"; shred -u "$TEMP_KEY"; }
header_backup              # G3: after the final keyslot layout

# clevis_pin_config 7 ""            → {"pcr_bank":"sha256","pcr_ids":"7"}
# clevis_pin_config 7 /run/x.adv    → {"t":2,"pins":{"tpm2":{"pcr_bank":"sha256","pcr_ids":"7"},"tang":[{"url":"<TANG_URL>","adv":"/run/x.adv"}]}}
```

### Integration points
| Concern | Change |
| --- | --- |
| Site values | `site.env.template` PRP 19 section; `lab-*.env` |
| PRP 18 | `images.lock` header must match `docker version`/storage driver recorded here (PRP 18 G6) |
| PRP 20 | firewalld opens 80/443; `/srv/secure/certs` exists (0700 root); HAProxy mounts with `:Z` |
| PRP 21 | `install-site.sh` expects `/srv/secure` mounted and labelled, Docker running with data-root on it; chowns `meet/data`, `meet/backups` and Meet secret files to the image UID; `verify-site.sh` re-checks LUKS2 + Clevis + Enforcing |
| PRP 22 | records SELinux denials found under the full stack and any fix (a labelling change here or a policy module in `deploy/host/files/selinux/`) |
| PRP 23 | `build-bundle.sh` downloads exactly `packages.txt` (+ deps) and ships Docker Bench; the install guide quotes `prepare-vm.sh` usage and the escrow reminder |

## 6. Validation loop

Conforms to PRP 01 (shellcheck + bats; lab cases in `docs/test-plan.md`).

### Level 1 — lint
```bash
tools/check-shell.sh                                  # shellcheck deploy/host/**, deploy/lab/** *.sh; bats
pwsh -NoProfile -Command "foreach (\$f in Get-ChildItem deploy -Recurse -Filter *.ps1) { \$null = [System.Management.Automation.Language.Parser]::ParseFile(\$f.FullName, [ref]\$null, [ref]\$e); if (\$e) { \$e; exit 1 } }"
```
(The PowerShell parse check runs where `pwsh` exists; PRP 01 decides whether `tools/check-all.sh` includes it.)

### Level 2 — automated tests (bats, workstation; fixtures only, no root, no devices)
| Test | File | Asserts | Rule |
| --- | --- | --- | --- |
| `RhelVersionOk_Rhel91_Fails` / `_Rhel92_Passes` / `_Rhel100_Passes` | `deploy/tests/host/preflight.bats` | os-release fixtures | D-60 |
| `RhelVersionOk_NotRhel_Fails` | same | `ID=fedora` | D-60 |
| `FipsStateMatches_DisabledExpectedButKernelEnabled_Fails` | same | fixture `1` vs `disabled` | G1, OQ-D8 |
| `CisLayoutMissing_NoVarLogAudit_PrintsThatMount` | same | only `/var/log/audit` printed | D-60 |
| `DataDiskState_NoPartitionsNoSignature_IsEmpty` | same | `empty`, exit 0 | G2 |
| `DataDiskState_LuksWithOurLabel_IsOurs` | same | `ours`, exit 0 | D-60 |
| `DataDiskState_LuksOtherLabel_IsForeignAndFails` | same | `foreign`, exit 1 | G2 |
| `DataDiskState_HoldsRootOrMounted_IsInUseAndFails` | same | `in-use`, exit 1 | G2 |
| `ValidatePrepareEnv_MissingAdminSourceRange_FailsNamingKey` | same | message names the key | D-67 |
| `ValidatePrepareEnv_TangUrlWithoutThumbprint_Fails` | same | — | G12 |
| `ClevisPinConfig_WithoutTang_IsTpm2Pcr7` | `deploy/tests/host/clevis.bats` | exact JSON | D-64 |
| `ClevisPinConfig_WithTang_IsSssThresholdTwoWithAdv` | same | exact JSON, `t` = 2 | D-64, G12 |
| `ClevisHasBinding_ListWithTpm2_ReturnsTrue` / `_EmptyList_ReturnsFalse` | same | `clevis luks list` fixtures | G4 |
| `CrypttabLine_WithTang_HasNetdev` / `_WithoutTang_HasNoNetdev` | `deploy/tests/host/luks.bats` | exact lines | D-63 |
| `FstabLine_WithTang_HasNetdev` | same | exact line | D-63 |
| `EnsureFileContent_SameContentTwice_ReportsOkSecondTime` | `deploy/tests/host/report.bats` | `changed` then `ok`; mode applied | idempotence |
| `RunStep_FailureInMiddle_LaterStepsSkippedAndReportFails` | same | report rows ok/failed/skipped; `print_report` exit 1 | D-61 step 11 |
| `RenderSysctl_LabY_ReservesMediasoupTopAndRelayRange` | `deploy/tests/host/render.bats` | `32768,40000-49999`, `ip_forward = 1`; golden | D-44 |
| `RenderDaemonJson_LabY_MatchesGolden` | same | D-65 keys, pool `172.31.0.0/16` | D-65 |
| `RenderFirewalldZone_LabY_MatchesGolden` | same | ports 80, 443, 3478 udp+tcp, 24577–32768 udp, 40000–49999 udp; Meet subnet → SITE_IP 443 rule | D-67 |
| `RenderFirewalldZone_TwoAdminRanges_TwoSshRules` | same | two `<rule>` with ssh | D-67 |
| `RenderBundleRepo_Disabled_GpgCheckOn` | same | `enabled=0`, `gpgcheck=1` | D-66 |
| `IpInCidrs_ClientOutsideAdminRange_ReturnsFalse` / `_Inside_ReturnsTrue` | same | /24 and /32 cases | G11 |
| `InterfaceForIp_IpAddrFixture_ReturnsEth0` | same | — | G10 |
| `TailoringXml_EveryOsException_IsDeselected` | `deploy/tests/host/cis.bats` | every SSG rule id in `exceptions.md` appears as `selected="false"` in `tailoring.xml` and vice versa | D-69 |
| `TailoringXml_Profile_ExtendsCisProfile` | same | `extends="xccdf_org.ssgproject.content_profile_cis"` | G5 |
| `ExceptionsMd_EveryRow_HasReasonAndCompensatingControl` | same | no empty cell except approval | D-69 |
| `PackagesTxt_ContainsDockerAndClevisAndScap` | same | required names present | D-66 |
| `HostScripts_NeverUseDefaultRepos` | same | every `dnf install` in `deploy/host/**` carries `--disablerepo='*' --enablerepo=bbb-bundle` | air gap |
| `LabNftables_NoNatBetweenLabNetworks` | `deploy/tests/lab/lab.bats` | no `masquerade`/`snat`/`dnat` in `nftables.conf`; present only in `internet-on.nft` | D-91 |
| `LabNftables_ClientsXToVmY_NotAllowed` | same | no accept rule from `10.10.2.0/24` to `10.20.1.10` | T-2 |
| `LabUsersCsv_HasExpiredMustChangeDisabledAndServiceAccount` | same | rows present; no `@` real-looking domains, no password column | D-92, G14 |

Lab-only bats (`# bats test_tags=lab`, run on the lab VM as root): `PrepareVm_SecondRun_ReportsNoChange`,
`Sysctl_Live_IpForwardOneAndReservedPorts`, `Docker_Info_DataRootOnSecureDisk`.

```bash
tools/check-shell.sh
```

### Level 3 — run it (lab VM Y, then X; [infra] has created the VMs with `New-SiteVm.ps1` settings)
```bash
# RPMs for the lab run before PRP 23 exists: on the lab VM with internet, into a scratch bundle dir
ssh lab-y 'sudo dnf download --resolve --alldeps --destdir /var/tmp/lab-bundle/rpms $(cat ~/meet-repo/deploy/host/files/packages.txt) && sudo createrepo_c /var/tmp/lab-bundle/rpms'
ssh -t lab-y 'cd ~/meet-repo && sudo deploy/host/prepare-vm.sh --site-env deploy/sites/lab-y.env --bundle /var/tmp/lab-bundle'
ssh lab-y 'cd ~/meet-repo && sudo deploy/host/prepare-vm.sh --site-env deploy/sites/lab-y.env --bundle /var/tmp/lab-bundle'   # second run
```
- [ ] First run: all steps `ok`/`changed`, exit 0; header backup path printed; SSG and benchmark versions recorded.
- [ ] Second run: every step `ok`, nothing `changed`, no prompt (idempotent).
- [ ] `sudo reboot`; `/srv/secure` mounted without typing anything; Docker up with data-root there (T-3 reboot part;
      host move is [test]).
- [ ] `getenforce` = Enforcing; `ausearch -m AVC -ts boot` empty after Docker start.
- [ ] `sysctl net.ipv4.ip_forward net.ipv4.ip_local_reserved_ports` correct after reboot.
- [ ] OpenSCAP scan (same tailored profile, ARF + HTML) and Docker Bench (pinned commit) run; each failure fixed or a
      row added to `exceptions.md` (us + security).
- [ ] `nft -c -f deploy/lab/router/nftables.conf` on the lab router; T-2 spot check from an X client to VM Y fails.
- [ ] `New-SiteVm.ps1 -WhatIf` on the lab Hyper-V host prints the expected operations ([infra] runs it for real).
- [ ] `docs/test-plan.md` cases recorded; then repeat on lab X.

## 7. Anti-patterns

- Don't set SELinux permissive, disable firewalld, or deselect a CIS rule without an `exceptions.md` row (CLAUDE.md).
- Don't store, echo, log or pass as an argument the recovery passphrase, the temp key or `clevis luks pass` output.
- Don't format anything that is not provably the empty data disk (G2); never `wipefs` automatically.
- Don't enable a network repository or call `dnf` without `--disablerepo='*' --enablerepo=bbb-bundle`.
- Don't restart Docker on a re-run when nothing changed (G9); never move the data-root under a running daemon.
- Don't use `clevis luks bind -y` (G12).
- Don't put real names, real domains, production IPs or any password in `deploy/lab/` files.
- Don't apply internet egress in the lab router's base rules or NAT between lab networks (D-91).
- Don't hand-tune a lab VM; change a file here and re-run.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Tang available, Clevis policy (D OQ-D7) | no | `sss t=2` tpm2 (PCR 7) + Tang when `TANG_URL` is set; `tpm2` alone otherwise | you / infra |
| 2 | FIPS 140-3 (D OQ-D8) | **must be answered before the first production LUKS disk** | `FIPS_MODE=disabled`; the lab uses the same | security |
| 3 | RHEL minor and internal mirror (D OQ-D9) | no | Latest RHEL 9 minor ≥ 9.2 at bundle time; no mirror; RPMs in the bundle | you |
| 4 | Docker CE version (D OQ-D10) | no | Latest stable for RHEL 9 at bundle time; identical in lab and sites | us (recorded by PRP 23) |
| 5 | Data disk size (D OQ-D13) | no | 200 GB | you / infra |
| 6 | Time source (D OQ-D26) | no | chrony to internal NTP only; Hyper-V time sync integration off ([infra]) | infra |
| 7 | User-namespace remapping (D OQ-D30) | no | Off; exception E-6 | client |
| 8 | Docker `selinux-enabled` (D OQ-D34) | no | `true`; per-container label or exception if one fails | lab (PRP 22) |
| 9 | Mount options for `/srv/secure` | no | `defaults` (+ `_netdev` with Tang); `nodev,nosuid` only after the lab proves BBB images still work | lab |
| 10 | Where the bundle sits on the VM during preparation | no | Read-only media or a temporary disk mounted at the path given by `--bundle` (e.g. `/mnt/meet-bundle`); never `/tmp` or `/var/tmp` (CIS-sized) | us (PRP 23 install guide) |
| 11 | Lab services and management ranges | no | `10.99.0.0/24` and `10.99.1.0/24` (made-up) | infra |
| 12 | Lab DNS product (D OQ-D32) | no | Windows DNS client-subnet policies on the lab DC | infra |
| 13 | Shortest fine-grained MaxPasswordAge for `lab.expired` | no | Try 5 minutes, else 1 day; document the wait in `deploy/lab/README.md` | lab |

## Contract gaps raised by this PRP

1. **`deploy/host/files/packages.txt`** is a new file that PRP 23's bundle build reads (G6). Proposed `contracts.md`
   §10 row: owner 19, read by 23.
2. **Step order differs from `deployment.md` D-61.** D-61 lists Docker (6) before systemd (7), SELinux (9) and
   directories (10), but SELinux equivalence labels and the systemd mount ordering must exist before Docker's first
   start (G8), and D-61 itself says daemon.json is written "before first start". This PRP runs dirs → SELinux →
   systemd → Docker → firewalld. Update D-61's table order in the same piece of work.
3. **`site.env` keys** `ADMIN_SOURCE_RANGE`, `FIPS_MODE`, `TANG_THUMBPRINT`, `CLEVIS_PCR_IDS` are not in D-12. They are
   added in PRP 19's section of `site.env.template`; add them to D-12.
4. **Clevis packages**: D-64 proposes `clevis-dracut`; it is only needed for a root volume. Not installed; update D-64.
5. **`/srv/secure/secrets/bbb/`** (BBB-only secrets owned by root, PRP 21) and the subfolders of `/srv/secure/certs`
   (PRP 20) are not in D-62; this PRP creates `secrets/bbb`. Add them to D-62.

## Deviations

(empty — filled while building)
