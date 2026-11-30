# Deployment — normative

How one site is built and run: the VM, the host hardening, bbb-docker, the overrides, HAProxy, coturn, DNS,
certificates, the Meet container, database encryption and backups, the offline bundle, the lab, and the runbooks.
Rule ids `D-n` are cited by PRPs, scripts and tests. "MUST", "MUST NOT", "SHOULD" are normative.

**Sources** (cite by tab › heading; do not copy long passages):

- Architecture tab: "Decisions so far", "Topology" › "Sample addressing", "How an X user joins a meeting hosted at
  Y" › "Settings this relies on", "Security architecture" (incl. "Establishing server certificates"), "Inside each
  VM", "Requirements to provision" (all subsections), "Security baseline: CIS Benchmarks", "Risks", "Open
  questions".
- Web App tab: "Database: SQLite", "Encryption at rest" (all subsections), "BBB API client", "Meeting screen
  (BBB client)", "Trust between the web apps", "Routing and status sharing", "Admin page" (Setup), "Technology
  choices".
- Dev & Test Lab tab: "Rules that make it work", "Lab design", "Lab networks", "What the engineers receive".
- Implementation Plan tab: "How the plan is organised", "Requests to other teams", "Certificate procedures".
- Checklist tab: stages "Scripts and offline bundle", "Build lab VM Y", "Site X and cross-site meetings", "Web app",
  "Air-gap rehearsal", "Production network, DNS and certificates", "Production build", "Operations and go-live".
- UI prototype `design/meet-canvas/AdminSetup.dc.html` (values the Setup tab shows).
- Upstream `bigbluebutton/docker` branch `v3.0.39`: `sample.env`, `mod/coturn/turnserver.conf`, `README.md`
  (checked 30 Nov 2026).

**Authority.** `CLAUDE.md` → `PRPs/ai_docs/contracts.md` → this file and the other `ai_docs` → the PRPs. Where
`contracts.md` names a path, type or config key differently from this file, `contracts.md` wins and this file is
fixed in the same piece of work. Everything labelled **proposed** is a technical detail the design doc does not
settle; implement it, and record a Deviation if the lab proves it wrong.

**Related.** `bbb-integration.md` owns the BBB API client, `create`/`join` parameters, the end-of-meeting callback
and the `bbb-html5.yml` settings' *meaning*; this file owns *where and how* those settings are deployed.

---

## 0. Owners and what "us" means

Every item below carries an owner tag. Only **[us]** items are PRP work (scripts, config, code, docs in this
repo). All other owners are **external dependencies**: the PRPs name them as prerequisites, never as tasks.

| Tag | Who | Examples from the Checklist |
| --- | --- | --- |
| **[us]** | This project (Claude Code in the lab, PRP work) | .env template, overrides, HAProxy config, VM preparation script, bundle, runbooks, Meet container |
| [you] | Project owner / client-side decision maker | RHEL version and mirror, sizing, availability target, AD groups, `bbb.internal` zone confirmation |
| [security] | System O security | BBB Web CA, server and peer certificates, FIPS answer, OpenSCAP acceptance, audit retention, escrow, bundle scan and transfer |
| [infra] | Infrastructure team | Hyper-V hosts, VM creation, RHEL install with CIS disk layout, lab networks, lab DNS/AD/CA, Tang, monitoring, off-VM backup storage and schedule |
| [network] | Network team | Static IPs, Docker address pool, DNS views, firewall rules, TLS-inspection exemptions |
| [client] | The client | CIS exception approval, device-restriction decision |
| [XA, YA, ZA] | Laptop system owners | CA trust, DNS records, proxy bypass, browser policy on laptops |
| [engineer] | Production engineers | Run the installation guide without Claude Code |
| [test] | Whoever runs the test plan | Pilot, cross-site, rehearsal tests (the test plan itself is [us]) |

---

## 1. Site anatomy

### D-1 One VM per site, two sites

Sites X and Y each have exactly one RHEL VM. Site Z has no VM; Z laptops use VM Y. Every component of a site runs
as a Docker container on that VM (Arch › "Decisions so far"). One Meet container per site, never two (Web App ›
"Database: SQLite").

### D-2 Names (all under `bbb.internal`)

| Name | Terminated at | Purpose |
| --- | --- | --- |
| `meet.bbb.internal` | Each VM, for its own users | The only address users open; the site's own Meet |
| `x.bbb.internal` | VM X | BBB X (meeting client, BBB API, TURN name) |
| `y.bbb.internal` | VM Y | BBB Y |
| `webapp-x.bbb.internal` | VM X | Peer API of Meet X; used only by Meet Y |
| `webapp-y.bbb.internal` | VM Y | Peer API of Meet Y; used only by Meet X |

Source: Arch › "Requirements to provision" › "DNS" and "Certificates". `meet.bbb.internal` is marked "proposed" in
the doc; the product rules adopt it, so it is normative here.

### D-3 Ports on the VM

Arch › "Inside each VM". All on the VM's single routable IP (`EXTERNAL_IPv4`) unless stated.

| Owner container | Host port(s) | Network mode | Notes |
| --- | --- | --- | --- |
| HAProxy [us] | TCP 80, 443 | host | SNI routing (section 6) |
| BBB media server (mediasoup) | UDP 24577–32768 | host | Bound to the VM IP. UDP only |
| BBB nginx | `127.0.0.1:48087` | bbb-docker | Plain HTTP, for HAProxy only |
| coturn (bbb-docker) | UDP+TCP 3478, UDP relay 40000–49999 | host | Relay range narrowed (D-42) |
| FreeSWITCH | none | `10.7.7.0/24` | Internal only |
| Meet [us] | `127.0.0.1:5000` | own bridge network | Never on BBB's network (D-100) |
| SSH | TCP 22 | host | From the admin/management network only (proposed) |

### D-4 Sample addressing

Use the doc's samples (Arch › "Topology" › "Sample addressing") in the lab and in every example. Production values
come from [network] and are entered at install time (D-80).

| Item | Sample |
| --- | --- |
| VM X | `10.10.1.10` |
| VM Y | `10.20.1.10` |
| Laptops X / Y / Z | `10.10.2.0/24` / `10.20.2.0/24` / `10.30.2.0/24` |
| BBB internal network | `10.7.7.0/24` (fixed by bbb-docker; MUST NOT be used on any site network) |
| Docker address pool | `172.31.0.0/16` (sample; [network] reserves the real range) |

---

## 2. Repository layout for deployment (proposed)

Every change to a VM is a script or config file in this repo; VMs are changed only by running them (Lab › "Rules
that make it work" › "Everything goes through the repo"). Paths are proposed; `contracts.md` wins if it differs.

```
deploy/
  upstream/bbb-docker.lock          # repo URL, branch v3.0.39, commit SHA, submodule SHAs (D-10)
  upstream/compose/docker-compose.yml   # output of generate-compose, committed (D-14)
  upstream/images.lock              # every image: name:tag, image ID, digest, source (D-15)
  sites/site.env.template           # non-secret per-site values with placeholders (D-12)
  sites/lab-x.env, sites/lab-y.env  # lab values only (D-80)
  bbb/env.template                  # bbb-docker .env template (D-11)
  bbb/overrides/                    # override register + files (section 5)
    README.md                       # override register table (D-20)
    docker-compose.override.yml
    coturn/turnserver.conf
    html5/bbb-html5.yml
    ...                             # one file per upstream file replaced or patched
  haproxy/compose.yml
  haproxy/haproxy.cfg.template
  haproxy/crt-list.template
  meet/compose.yml
  meet/appsettings.Site.json.template
  host/prepare-vm.sh                # VM preparation script (section 10)
  host/lib/*.sh                     # one file per concern: cis, docker, modules, firewalld, selinux, luks, clevis
  host/files/                       # daemon.json, containerd config.toml, modules-load.d, sysctl.d, firewalld zones, systemd drop-ins
  hyperv/New-SiteVm.ps1             # reference VM settings for [infra] (section 11)
  scripts/render-site.sh            # renders .env, HAProxy, coturn, Meet config from site.env + secrets
  scripts/new-secrets.sh            # generates per-site secrets on the VM (D-13)
  scripts/install-site.sh           # load images, place files, start in order (runbook R-1)
  scripts/verify-site.sh            # post-install checks (D-95)
  scripts/backup-config.sh          # configuration backup (D-115)
  bundle/build-bundle.sh            # builds the offline bundle in the lab (section 14)
  bundle/verify-bundle.sh           # checksum + manifest check on the far side
  cis/exceptions.md                 # CIS exception list with reasons, for [client] approval (D-69)
  lab/                              # lab router/firewall rules, DNS view setup, AD seed (section 15)
docs/install-guide.md
docs/runbooks/{install,upgrade,backup-restore,certificate-renewal,key-rotation,add-a-site}.md
docs/test-plan.md
```

---

## 3. bbb-docker: pin, `.env`, generate-compose, images

### D-10 Pin [us]

- Clone `https://github.com/bigbluebutton/docker`, check out branch `v3.0.39`, record the **commit SHA**, and fetch
  submodules (`git submodule update --init --recursive`). Record every submodule SHA. Store all in
  `deploy/upstream/bbb-docker.lock` (Arch › "Offline software bundle"; Checklist › "Scripts and offline bundle").
- The repo has no tags and its default branch `develop` is BBB 4.0. Never use `develop` or a branch name alone in
  any script; scripts check out the recorded SHA and fail if `git rev-parse HEAD` differs.

### D-11 `.env` template [us]

Hand-written. **Never run `./scripts/setup` offline**: it fetches the public IP from the internet (Arch › "Offline
software bundle"). Template values (variable names as in upstream `sample.env` at v3.0.39):

| Variable | Value | Reason / source |
| --- | --- | --- |
| `ENABLE_HTTPS_PROXY` | unset (line removed) | Our HAProxy owns 80/443; upstream proxy needs Let's Encrypt (Arch › "Inside each VM") |
| `LETSENCRYPT_EMAIL` | unset | Not used |
| `ENABLE_GREENLIGHT` | unset | Meet replaces Greenlight |
| `ENABLE_COLLABORA` | unset / `false` | Off (Checklist; Arch › "Offline software bundle": "turn off or pin") |
| `ENABLE_COTURN` | `true` | Bundled coturn is the site's TURN server |
| `ENABLE_RECORDING` | unset | Recording is never on (Arch › "Decisions so far") |
| `ENABLE_WEBHOOKS` | unset | Not used (proposed) |
| `ENABLE_PROMETHEUS_EXPORTER` | unset | Not used in v1 (proposed; OQ-D17) |
| `SHARED_SECRET` | per site, random (D-13) | BBB API secret; never leaves its VM; same value as Meet's `bbb_shared_secret` |
| `ETHERPAD_API_KEY`, `RAILS_SECRET`, `POSTGRESQL_SECRET`, `FSESL_PASSWORD` | per site, random | Replace every sample secret, including unused ones |
| `TURN_SECRET` | **one value shared by all sites** | coturn X must accept credentials issued by BBB Y (Arch › "Settings this relies on") |
| `DOMAIN` | `x.bbb.internal` / `y.bbb.internal` | The site's own BBB name |
| `EXTERNAL_IPv4` | the VM's real private IP | No NAT anywhere (Arch › "What the firewalls must not do") |
| `EXTERNAL_IPv6` | empty | Not used |
| `STUN_IP` | the VM's own IP | No public STUN (Arch › "Settings this relies on") |
| `STUN_PORT` | `3478` | coturn answers STUN |
| `TURN_EXT_SERVER`, `TURN_EXT_SECRET` | unset | No external TURN |
| `SIP_IP_ALLOWLIST` | empty | No SIP dial-in |
| `SOUNDS_LANGUAGE` | `en-us-callie` | Other languages download at start-up (Arch › "Offline software bundle") |
| `WELCOME_MESSAGE`, `WELCOME_FOOTER` | plain text, no external links (proposed) | Upstream footer links to docs.bigbluebutton.org, unreachable offline |
| `DEFAULT_PRESENTATION` | upstream default | Unchanged |
| `ENABLE_LEARNING_DASHBOARD` | `true` (proposed default) | Open in the doc (Web App › "Meeting screen" › "To decide"); OQ-D16 |
| Greenlight SMTP/OIDC/S3/hCaptcha | unset | Greenlight off |

- **D-11.1** The rendered `.env` contains secrets: mode `0600`, owner root, on the encrypted disk (D-62). Never
  committed, never in the bundle.
- **D-11.2** `render-site.sh` fails if the rendered `.env` still contains any upstream sample secret (`SuperSecret`,
  `SuperTurnSecret`, ...), `bbb.example.com`, `144.76.97.10`, or `216.93.246.18`.

### D-12 Per-site values file [us]

`deploy/sites/site.env.template` holds the non-secret values one site needs, and is the single input to
`render-site.sh` (proposed names):

| Key | Example (site Y, lab) |
| --- | --- |
| `SITE_ID` | `y` |
| `SITE_IP` | `10.20.1.10` |
| `PEER_SITE_ID`, `PEER_SITE_IP` | `x`, `10.10.1.10` |
| `ALL_SITE_IPS` | `10.10.1.10,10.20.1.10` (coturn `allowed-peer-ip`, D-41) |
| `TURN_RELAY_MIN`, `TURN_RELAY_MAX` | `40000`, `49999` |
| `DOCKER_POOL` | `172.31.0.0/16` |
| `MEET_NETWORK_SUBNET` | `172.31.250.0/24` (proposed; inside `DOCKER_POOL`) |
| `DNS_SERVERS`, `NTP_SERVERS` | from [network] |
| `LDAP_SERVERS` | System O DCs reachable on 636, own site first |
| `DATA_DISK` | `/dev/sdb` |
| `TANG_URL` | empty if Tang is not used (OQ-D7) |

### D-13 Secrets generation [us]

- Generated **on the VM** at install by `new-secrets.sh` from `/dev/urandom` (`openssl rand -hex 32`), written to
  `/srv/secure/secrets/` (D-62), mode `0400`. Never in the repo, the bundle, logs or shell history.
- `TURN_SECRET` is generated once, on the first site installed (Y), and carried to the second site through the
  escrow channel [security] (proposed). `new-secrets.sh --turn-secret-file <path>` imports it.
- The Meet database key is a random 256-bit value (Web App › "The database key"), stored as 64 hex characters
  (proposed) and used as the SQLite3MC passphrase.
- Lab secrets are made-up lab values; nothing from production enters the lab (Lab › "Lab-only data").

### D-14 generate-compose [us]

- Run `./scripts/generate-compose` in the lab after rendering the `.env`, and **commit its output** as
  `deploy/upstream/compose/docker-compose.yml` (Checklist › "Run generate-compose and keep the output").
- The generator pulls an unpinned helper image: pin it by digest in `images.lock` and mirror it in the bundle
  (Arch › "Offline software bundle"), so an upgrade can regenerate offline if ever needed.
- Whether the output differs between sites is not documented. `build-bundle.sh` generates it for lab X and lab Y
  and diffs the two: if they are identical (site values are read from `.env` at run time), ship one file;
  otherwise ship one per site (proposed; OQ-D33).
- Regenerate after any `.env` flag change (upstream README). A CI check fails if the committed compose file is
  older than the last change to `bbb/env.template` flags (proposed).

### D-15 Image pinning [us]

- List every image with `docker compose config --images` (bbb-docker compose plus our override, HAProxy and Meet
  compose files). Replace every `:latest` or floating tag with an exact version tag (Checklist).
- Record name, tag, image ID and registry digest in `deploy/upstream/images.lock`.
- Services in the compose file with a `build:` section are built in the lab, tagged
  `local/<service>:<bbb-docker SHA short>`, and saved like any other image (proposed).
- Add HAProxy and the .NET runtime/Meet images (Checklist › "Add HAProxy and .NET runtime images").
- **Gotcha (proposed rule):** compose files reference images **by exact tag**, not `@sha256:` digest, because
  `docker load` does not reliably restore registry digests. Integrity is checked instead by comparing
  `docker image inspect --format '{{.Id}}'` after load with the image ID in `images.lock` (`verify-site.sh`).
- `build-bundle.sh` fails if any compose file resolves to an image with tag `latest` or no tag.

### D-16 Start-up command

`docker compose up -d --no-build --pull never` (Arch › "Offline software bundle" says `--no-build`; `--pull never`
is proposed so a missing image fails loudly instead of trying the network).

---

## 4. Container start order (proposed)

1. Encrypted disk mounted (D-63), Docker and containerd started after it.
2. bbb-docker stack (`docker compose up -d --no-build --pull never` in the bbb-docker directory).
3. Meet (`deploy/meet/compose.yml`).
4. HAProxy (`deploy/haproxy/compose.yml`) last, so users never reach a half-started site.

All containers use `restart: unless-stopped`. `install-site.sh` waits for BBB nginx on `127.0.0.1:48087` and Meet's
health endpoint before starting HAProxy.

---

## 5. Overrides to bbb-docker

Local changes are kept as override files in this repo and re-applied on each upgrade (Arch › "Risks" › "Local
changes to bbb-docker").

### D-20 Override register [us]

`deploy/bbb/overrides/README.md` lists every override: upstream file path at the pinned SHA, what changes, why
(doc section), how it is applied, and how to re-check it on upgrade. Mechanism, in order of preference (proposed):

1. A `docker-compose.override.yml` next to the generated `docker-compose.yml` (Compose merges it automatically)
   that bind-mounts our file over the upstream file inside the container, or sets environment variables.
2. A unified diff applied to an upstream template with `git apply --check` first; the script fails if the patch
   does not apply cleanly to the pinned SHA.

Never edit the upstream checkout by hand.

### D-21 Required overrides

| # | Override | Value | Source |
| --- | --- | --- | --- |
| O-1 | coturn `allowed-peer-ip` | One line per site VM IP (`ALL_SITE_IPS`), after upstream's `denied-peer-ip` lines | Arch › "Settings this relies on" |
| O-2 | coturn relay range | `min-port=40000`, `max-port=49999` (upstream `32769`–`65535`) | Arch › "Inside each VM" |
| O-3 | Force relay | `public.media.forceRelay: true` in `bbb-html5.yml` | Arch › "Settings this relies on"; `bbb-integration.md` B-42 |
| O-4 | Help button off | `public.app.showHelpButton: false` in `bbb-html5.yml` | Web App › "Meeting screen"; B-42 |
| O-5 | STUN fixes | Remove Google (and any other public) STUN entries from the FreeSWITCH and TURN/STUN templates; `STUN_IP` = VM IP | Arch › "Settings this relies on" |
| O-6 | GraphQL admin secret | Replace the placeholder `TODO_CHANGE_ME` with a per-site random secret, in every service that carries it | Arch › "Inside each VM" |
| O-7 | Internal CA trust in BBB | bbb-web (and any BBB container that fetches from Meet) trusts System O's CA, so the end-of-meeting callback and presentation fetch to `https://meet.bbb.internal` succeed | `bbb-integration.md` OQ-4, §10 |

- **D-22** O-3/O-4: where bbb-docker v3.0.39 mounts `bbb-html5.yml` is not confirmed (Web App › "Meeting screen" ›
  "Limits"). Default: a compose override mount found in the lab; fallback: `clientSettingsOverrideJsonUrl` served by
  Meet (BBB ≥ 3.0.25). Same decision as `bbb-integration.md` OQ-5.
- **D-23** O-5/O-6 verification: `verify-site.sh` greps the running containers' rendered config and the generated
  compose for `TODO_CHANGE_ME`, `stun.l.google.com`, `stun.freeswitch.org` and `216.93.246.18`; any hit fails.
- **D-24** O-7 (proposed): add the System O CA certificate to the bbb-web JVM trust store via a mounted file and the
  container's trust-store import at start, or a mounted `cacerts` built in the lab. The lab proves it (callback
  arrives). If it cannot be done, the `getMeetings` backstop (~10 s) still deletes rooms; record a Deviation.
- **D-25** Recording off at every level: `ENABLE_RECORDING` unset; no recording containers running
  (`verify-site.sh` checks the container list); Meet sends `record=false` (bbb-integration.md).

---

## 6. HAProxy (front door)

### D-30 Role

HAProxy is ours (not bbb-docker's), host networking, binds TCP 80 and 443 on the VM IP (Arch › "Inside each VM").
It routes by the TLS SNI hostname:

| SNI at site X | Action | At site Y |
| --- | --- | --- |
| `x.bbb.internal` | Terminate TLS (cert for `x`), HTTP to BBB nginx `127.0.0.1:48087` | Pass through to `10.10.1.10:443` |
| `y.bbb.internal` | **Pass through unopened** (TCP) to `10.20.1.10:443` | Terminate, to `127.0.0.1:48087` |
| `meet.bbb.internal` | Terminate (this VM's `meet` cert), HTTP to Meet `127.0.0.1:5000` | Same, own VM |
| `webapp-x.bbb.internal` | Terminate with mutual TLS (D-36), HTTP to Meet `127.0.0.1:5000` | Never received (resolves to VM X) |
| `webapp-y.bbb.internal` | Never received (resolves to VM Y); reject | Terminate with mutual TLS |
| none / anything else | Reject (close the connection) (proposed) | Same |

- **D-31** Pass-through targets are configured by **IP address**, never by DNS name (Arch › "DNS": "HAProxy's routes
  to the other site use its IP address").
- **D-32** Port 80 redirects every host to `https://<same host>` (301). No content on port 80.

### D-33 Structure (proposed)

```
frontend fe_tls          mode tcp, bind <SITE_IP>:443
  tcp-request inspect-delay 5s
  tcp-request content accept if { req.ssl_hello_type 1 }
  use_backend be_peer_site  if { req.ssl_sni -i <PEER_SITE_ID>.bbb.internal }
  use_backend be_local_tls  if { req.ssl_sni -i <SITE_ID>.bbb.internal meet.bbb.internal webapp-<SITE_ID>.bbb.internal }
  default: tcp-request content reject
backend be_peer_site     mode tcp, server peer <PEER_SITE_IP>:443
backend be_local_tls     mode tcp, server local abns@https send-proxy-v2
frontend fe_https        mode http, bind abns@https accept-proxy ssl crt-list /certs/crt-list.txt
  host-based use_backend: be_bbb (127.0.0.1:48087), be_meet (127.0.0.1:5000)
```

- The internal hop with `send-proxy-v2` keeps the laptop's real source address for logs and for Meet's per-address
  rate limiting. HAProxy sets `X-Forwarded-For` and `X-Forwarded-Proto: https`; Meet trusts forwarded headers only
  from the HAProxy hop (Meet PRP).
- Cross-site pass-through means HAProxy Y sees VM X's IP as the source for X users. Expected.
- PROXY protocol between sites is only needed for the Windows 7 device-certificate IP binding (Arch › "Option: only
  approved laptops"), which is not in v1 (OQ-D24).

### D-34 TLS settings

- TLS 1.2 or later (`ssl-min-ver TLSv1.2`); TLS 1.2 ciphers ECDHE with AES-GCM or ChaCha20-Poly1305 only (proposed).
- One certificate per name, each with its chain, selected by SNI through a `crt-list`; no wildcard (Arch ›
  "Certificates").
- **HSTS** on every terminated `bbb.internal` name: `Strict-Transport-Security: max-age=31536000` (max-age proposed;
  no `preload`).
- Private keys live on the encrypted disk (D-62), mode `0400`, readable only by the HAProxy process.

### D-35 Timeouts

`timeout tunnel` ≥ `1h`; `timeout client-fin` ≈ `30s` (Arch › "Inside each VM"). Proposed others: `timeout connect
5s`, `timeout client 60s`, `timeout server 60s`, `timeout http-request 10s`.

### D-36 Peer API endpoint (proposed; OQ-D1)

- On `webapp-<own>.bbb.internal` HAProxy **requires** a client certificate (`verify required`) chained to System O's
  CA (the internal CA that issues peer certificates, not the BBB Web CA).
- Only paths under `/internal/` are allowed on that host; anything else is denied (403).
- `/internal/` is denied on every other host (`meet`, `x`, `y`), so browsers can never reach the peer API.
- HAProxy deletes any incoming `X-Client-Cert-*` header on every frontend, then on the peer host sets
  `X-Client-Cert-Sha256` (hex SHA-256 of the client certificate DER) and `X-Client-Cert-Subject`.
- Meet accepts a peer call only if that header comes from the HAProxy hop and the fingerprint (or subject, per the
  peer API PRP) matches the configured peer site. The peer API PRP owns the application side; this file owns the
  HAProxy side, and both MUST use the same header names.
- Meet's outgoing peer calls present the site's peer client certificate (D-102) to `https://webapp-<peer>.bbb.internal`.

### D-37 Container (proposed)

- Image: an official `haproxy` LTS tag, pinned exactly (OQ-D11). Host network. Config and certs mounted read-only
  with SELinux labels (`:Z`).
- Binding 80/443 as non-root: run the master as root with `cap_drop: [ALL]`, `cap_add: [NET_BIND_SERVICE, SETUID,
  SETGID]`, and `user`/`group haproxy` in `global` so workers drop privileges. Lab-verify; record a Deviation if a
  different approach is needed.
- Logs to stdout (`log stdout format raw local0`), collected by Docker's log driver (D-65).
- Resource limits: `cpus: 1`, `mem_limit: 512m` (proposed).

### D-38 Device certificates (seam only)

If the client chooses device restriction (Arch › "Option: only approved laptops"), HAProxy adds `verify
optional`/`required` with the BBB Device CA and its CRL to the user-facing names, monitor mode first. Not built in
v1; the `crt-list` and frontend layout above MUST leave room for it (per-name `verify` options in the `crt-list`).

---

## 7. coturn

- **D-40** Bundled coturn from bbb-docker, host networking, listening on UDP and TCP 3478 (TCP is the fallback for
  laptops that cannot send UDP; Arch › "Settings this relies on").
- **D-41** Upstream config denies every peer address (`denied-peer-ip=0.0.0.0-255.255.255.255`); add
  `allowed-peer-ip=<IP>` for **every site VM IP** (O-1). Without it cross-site media fails.
- **D-42** Relay range `40000–49999` (O-2). Firewall rules use the same range (Arch › "Firewall rules").
- **D-43** One `TURN_SECRET` on every site (D-11). Credentials are short-lived and issued by BBB.
- **D-44 Gotcha (proposed fix).** The doc says the narrowed range is "clear of Linux's temporary ports", but RHEL 9's
  default `net.ipv4.ip_local_port_range` is `32768 60999`, which contains 40000–49999 (and 32768, the top of the
  mediasoup range). `prepare-vm.sh` sets `net.ipv4.ip_local_reserved_ports = 32768,40000-49999` so the kernel never
  hands those ports to outgoing connections.
- **D-45** No TLS on coturn (`turns:`) in v1; browsers reach coturn only on 3478 from their own site's networks.

---

## 8. DNS

### D-50 Split DNS

Every BBB server name and `meet` resolve to the **local** site's VM; each `webapp-*` name resolves to its **real**
VM (Arch › "DNS (internal, one view per site)").

| Name | View for site X (laptops X, VM X) | View for sites Y and Z (laptops Y, Z, VM Y) |
| --- | --- | --- |
| `meet.bbb.internal` | VM X `10.10.1.10` | VM Y `10.20.1.10` |
| `x.bbb.internal` | VM X | VM Y |
| `y.bbb.internal` | VM X | VM Y |
| `webapp-x.bbb.internal` | VM X | VM X (used by Meet Y only) |
| `webapp-y.bbb.internal` | VM Y (used by Meet X only) | VM Y |

- The VMs themselves use their own site's view [network]: this is how Meet X reaches its own BBB through
  `https://x.bbb.internal` and Meet Y through `https://webapp-x.bbb.internal`.
- Containers resolve through Docker's embedded DNS, which forwards to the VM's resolvers; no per-container DNS
  settings are needed (proposed; lab-verify that bbb-web resolves `meet.bbb.internal`).
- Laptop-side records live in XA's, YA's and ZA's DNS [XA, YA, ZA]. Server-side views are [network]. Neither is a
  task here.

---

## 9. Certificates

Arch › "Establishing server certificates", "Certificates (BBB internal CA)"; Checklist › "Production network, DNS and
certificates".

### D-55 Certificate inventory

| Certificate | Where | Issuer | Usage | Owner |
| --- | --- | --- | --- | --- |
| `x.bbb.internal`, `meet.bbb.internal`, `webapp-x.bbb.internal` | HAProxy X | BBB Web CA (name-constrained to `bbb.internal`) | serverAuth | Issued by [security]; key + CSR by [us]/[engineer] |
| `y.bbb.internal`, `meet.bbb.internal`, `webapp-y.bbb.internal` | HAProxy Y | BBB Web CA | serverAuth | as above |
| Peer client cert, Meet X / Meet Y | Meet container | System O internal CA | clientAuth | [security] issues; key + CSR on the VM |
| System O CA chain (trust) | VMs, Meet, HAProxy (peer verify), bbb-web (D-24) | — | trust anchor | [security] provides |

- **D-56** One certificate per name (no wildcard, no multi-name shared certificate). Validity one year (doc); renew
  ≥ 30 days before expiry (Setup screen flags from 30 days, Web App › "Admin page").
- **D-57** Keys are generated **on the VM**; only CSRs leave it (Arch › "Establishing server certificates" step 4).
  `[us]` provides `scripts/new-csr.sh <name> <usage>` (proposed): ECDSA P-256 key (proposed), SAN = the name,
  key written to `/srv/secure/certs/`, mode `0400`.
- **D-58** `verify-site.sh` checks each served certificate: chain complete, SAN matches SNI, HSTS header present,
  `notAfter` > 30 days.
- **D-59** Meet reads the **public** parts of its own HTTPS and peer certificates (mounted read-only) to show expiry
  dates on Admin › Setup (Web App › "Admin page"; `AdminSetup.dc.html`). Private keys are never mounted into Meet
  except its own peer client key.
- External: BBB Web CA design, name constraint, revocation decision, issuing, trust pack, laptop pilot and
  deployment are [security] and [XA, YA, ZA] steps (Arch › "Establishing server certificates" steps 1–3, 5, 7–10).
  Step 7 (send the trust pack) and step 9 (prove the constraint) list "Us"; they are documentation and test work in
  the test plan, not code.

---

## 10. VM preparation script (`deploy/host/prepare-vm.sh`) [us]

Idempotent bash, run as root on a freshly installed RHEL VM; every step re-runnable; each concern in its own
`host/lib/*.sh` (proposed). It reads `site.env`. It MUST NOT need internet access when run from the bundle.
Checklist › "Write the VM preparation script"; Arch › "Requirements to provision" › "Virtual machine".

### D-60 Preconditions it checks (fails fast)

- RHEL 9.2 or later (Arch). FIPS mode matches the recorded decision (OQ-D8) **before** touching the data disk.
- SELinux enforcing. Secure Boot on (`mokutil --sb-state`). A TPM 2.0 device present (`/dev/tpmrm0`).
- The CIS Level 2 partition layout exists: separate `/tmp`, `/var`, `/var/tmp`, `/var/log`, `/var/log/audit`, `/home`
  (installed by [infra]; Arch › "What Level 2 means for the build").
- The data disk (`DATA_DISK`) exists and is empty, or is already the expected LUKS2 device (idempotent re-run).
- Time is synchronised (chrony to the internal NTP, set by [infra]).

### D-61 Steps, in order

| # | Step | Detail |
| --- | --- | --- |
| 1 | CIS Level 2 | Apply the SCAP Security Guide profile `xccdf_org.ssgproject.content_profile_cis` (CIS RHEL 9, Level 2 Server) with `oscap xccdf eval --remediate` or a generated fix script, **skipping** rules listed in `cis/exceptions.md` via a tailoring file (proposed). Record the SSG and benchmark versions. |
| 2 | Kernel modules | `/etc/modules-load.d/bbb.conf`: `iptable_raw`, `iptable_filter`; load now (FreeSWITCH crash-loops on RHEL 9 without them) |
| 3 | sysctls | `net.ipv4.ip_forward=1` (CIS exception), `net.ipv4.ip_local_reserved_ports` (D-44) |
| 4 | Data disk | LUKS2 + XFS, mount `/srv/secure` (D-63) |
| 5 | Clevis | Bind TPM2 (+ Tang if `TANG_URL`) (D-64) |
| 6 | Docker CE | Install the bundled RPMs from a local repo (D-66); write `daemon.json` and containerd config **before** first start |
| 7 | systemd ordering | Drop-ins: `docker.service` and `containerd.service` `RequiresMountsFor=/srv/secure` |
| 8 | firewalld | Zones and ports (D-67) |
| 9 | SELinux | `container-selinux` present; labels for `/srv/secure/*` bind-mount sources (D-68) |
| 10 | Directories | `/srv/secure/{docker,containerd,bbb-docker,meet/data,meet/backups,secrets,certs,config}` with owners and modes (D-62) |
| 11 | Report | Print a summary; exit non-zero on any failed step |

### D-62 Encrypted-disk layout (proposed paths)

| Path | Contents | Owner / mode |
| --- | --- | --- |
| `/srv/secure/docker` | Docker `data-root` | root |
| `/srv/secure/containerd` | containerd `root` (image layers in newer Docker) | root |
| `/srv/secure/bbb-docker` | The pinned bbb-docker checkout, its `.env`, `data/`, overrides | root, `.env` 0600 |
| `/srv/secure/meet/data` | `meet.db` (+ `-wal`, `-shm`), presentations | Meet container UID, 0700 |
| `/srv/secure/meet/backups` | Encrypted database backups (D-114) | Meet container UID, 0700 |
| `/srv/secure/secrets` | Docker secret files (D-102) | Meet container UID or root, 0400 each |
| `/srv/secure/certs` | HAProxy keys + certs, peer client key + cert, CA chain | 0400 keys, 0444 certs |
| `/srv/secure/config` | Rendered HAProxy, Meet and override config | root, 0644 (no secrets) |

Everything that holds data or keys lives on the LUKS disk (Web App › "VM data disk (LUKS2)").

### D-63 LUKS2 data disk

- Second virtual disk; `cryptsetup luksFormat --type luks2`; XFS; mount at `/srv/secure`. Encrypting an existing XFS
  disk in place is not supported here (Web App › "VM data disk").
- `/etc/crypttab` and `/etc/fstab` entries; with Tang, the crypttab entry carries `_netdev` so it unlocks after the
  network is up (proposed).
- A strong **recovery passphrase** in a separate key slot, and a header backup (`cryptsetup luksHeaderBackup`). Both
  are handed to [security] for **offline escrow** with the database key copy (Checklist › "Production build" ›
  "Escrow ..."). The script prints where the header backup was written and reminds the engineer to remove it from
  the VM after escrow (proposed).
- FIPS mode, if chosen, changes the key-derivation function: decide before formatting (OQ-D8).

### D-64 Clevis unlock

- Default: `clevis luks bind -d <dev> sss '{"t":2,"pins":{"tpm2":{"pcr_ids":"7"},"tang":[{"url":"<TANG_URL>"}]}}'`
  when Tang exists (both required: the strongest air-gap option, Web App › "VM data disk"); `tpm2` alone if Tang is
  not practical (OQ-D7). PCR choice proposed (PCR 7 = Secure Boot state).
- Packages: `clevis`, `clevis-luks`, `clevis-systemd`, `clevis-dracut` (proposed).
- **Not yet confirmed** that Clevis works with a Hyper-V vTPM in a RHEL guest, including reboots and moving the VM to
  another host (Web App › "VM data disk"). Lab test T-3 (section 17).

### D-65 Docker daemon configuration (proposed)

`/etc/docker/daemon.json`:

```json
{
  "data-root": "/srv/secure/docker",
  "default-address-pools": [{ "base": "<DOCKER_POOL>", "size": 24 }],
  "log-driver": "local",
  "log-opts": { "max-size": "20m", "max-file": "5" },
  "live-restore": true,
  "userland-proxy": false,
  "selinux-enabled": true
}
```

containerd: `root = "/srv/secure/containerd"` in `/etc/containerd/config.toml`. Each CIS Docker Level 2 control
(user-namespace remapping, authorisation plug-in, ...) is either implemented here or recorded in
`cis/exceptions.md` (Arch › "Expected clashes with BBB in Docker"). User-namespace remapping is **off** (host-networked
containers cannot use it) and recorded as an exception.

### D-66 Docker CE from RPMs

Docker CE 23 or later (Arch › "Virtual machine"); exact version pinned at bundle time (OQ-D10). Podman is not used.
The bundle carries the RPMs and their dependencies as a local repository (`createrepo_c` metadata, proposed);
`prepare-vm.sh` installs with `dnf --disablerepo='*' --enablerepo=bbb-bundle install docker-ce docker-ce-cli
containerd.io docker-compose-plugin` (proposed) unless a RHEL mirror exists inside (OQ-D9).

### D-67 firewalld

- Trust BBB's internal network: add `10.7.7.0/24` to the `trusted` zone, so BBB containers reach the host-networked
  media server and coturn (Arch › "Virtual machine").
- Allow from Meet's bridge subnet (`MEET_NETWORK_SUBNET`) to the VM IP on TCP 443 (Meet calls its own BBB through
  HAProxy) (proposed).
- Public zone open ports: TCP 80, 443; UDP and TCP 3478; UDP 24577–32768 (media); UDP 40000–49999 (coturn relay);
  TCP 22 only from the management/admin source range (proposed).
- Docker writes its own rules; firewalld and Docker are configured together and tested (Arch › "Expected clashes").
  `prepare-vm.sh` runs before Docker's first start and reloads firewalld after it.

### D-68 SELinux

Enforcing always. Bind mounts use `:z` (shared) or `:Z` (private) labels; test them with enforcing (Arch › "Virtual
machine"; Web App › "Database: SQLite": "Label the mount for SELinux"). Any denial found in the lab
(`ausearch -m AVC`) is fixed by labelling or a minimal local policy module kept in the repo, never by permissive mode.

### D-69 CIS scans [us + security]

The lab scans every VM with OpenSCAP (same profile, report as HTML/ARF) and Docker Bench for Security (pinned
commit, shipped in the bundle). Every failure is fixed or added to `cis/exceptions.md` with the rule id, reason and
compensating control. [client] approves the list; [security] runs the scans on production and on a schedule after
go-live (Arch › "Checking compliance in an air gap").

Known exceptions to pre-fill (Arch › "Expected clashes with BBB in Docker"): IP forwarding; host networking;
`seccomp:unconfined` for mediasoup; extra capabilities for FreeSWITCH; root / writable root filesystem in upstream
images; user-namespace remapping; other Level 2 daemon controls (decide per item).

---

## 11. Hyper-V VM settings (created by [infra])

Arch › "Virtual machine"; Web App › "VM data disk"; Checklist › "Build lab VM Y". `deploy/hyperv/New-SiteVm.ps1`
(proposed, [us]) encodes these settings as a reference script; [infra] runs it or applies them by hand.

| Setting | Value | PowerShell (reference) |
| --- | --- | --- |
| Generation | 2 | `New-VM -Generation 2` |
| vCPU | 16 (production start), 4–8 (lab) | `Set-VMProcessor -Count 16` |
| CPU reserve | **100%** | `Set-VMProcessor -VMName <vm> -Reserve 100` |
| Memory | 32 GB (lab 8–16 GB), **dynamic memory off** | `Set-VMMemory -DynamicMemoryEnabled $false -StartupBytes 32GB` |
| vTPM | On, with a key protector | `Set-VMKeyProtector -NewLocalKeyProtector; Enable-VMTPM` |
| Secure Boot | On, template Microsoft UEFI Certificate Authority | `Set-VMFirmware -EnableSecureBoot On -SecureBootTemplate MicrosoftUEFICertificateAuthority` |
| State encryption | "Encrypt state and VM migration traffic" on | `Set-VMSecurity -EncryptStateAndVmMigrationTraffic $true` |
| Checkpoints | Off (they contain keys in memory) | `Set-VM -CheckpointType Disabled` |
| Network | External virtual switch, static IP set inside the VM; never the Default Switch (no NAT) | |
| Disks | 100 GB system disk; data disk (OQ-D13 size) | |
| Optional | Second NIC on a management network, if [network] requires it (OQ-D6) | |

- **D-70** The host must have enough physical cores for every 100%-reserved VM, or Hyper-V will not start the VM.
- **D-71** [security] backs up the host's key-protector certificates; without them the VM cannot start elsewhere.
- Hyper-V host hardening (CIS Windows Server) and BitLocker on the host volume are [infra] (Arch › "Which benchmarks
  apply"; Web App › "Disk encryption").

---

## 12. Meet container

### D-100 Compose (`deploy/meet/compose.yml`, proposed values)

| Item | Value | Source |
| --- | --- | --- |
| Image | `meet:<version>`, exact tag, built in the lab from this repo, scanned before transfer | Web App › "Technology choices" |
| Base | `mcr.microsoft.com/dotnet/aspnet:10.0.x` (exact patch tag), non-root `app` user | Web App › "What the web app is" (.NET 10) |
| Network | Own bridge network `meet` with subnet `MEET_NETWORK_SUBNET`; never `bbb-net`/`10.7.7.0/24` | Arch › "Inside each VM" |
| Ports | `127.0.0.1:5000:8080` (Kestrel HTTP inside on 8080) | Arch › "Inside each VM" |
| Replicas | Exactly 1 | Web App › "Database: SQLite" |
| CPU / memory | `cpus: 2.0`, `mem_limit: 2g`, `pids_limit: 512` (proposed; OQ-D12) | Arch › "Give BBB priority" |
| Filesystem | `read_only: true`; `tmpfs: /tmp` | proposed |
| Privileges | `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]` | proposed (CIS Docker) |
| Volumes | `/srv/secure/meet/data:/data:Z`, `/srv/secure/meet/backups:/backups:Z`, public certs read-only | D-62 |
| Secrets | D-102 | Web App › "The database key" |
| Environment | `ASPNETCORE_ENVIRONMENT=Production`, `TZ=UTC`, `DOTNET_gcServer=0` (proposed), config file path | |
| Healthcheck | HTTP GET of the liveness endpoint every 30 s (path owned by the Meet hosting PRP) | proposed |
| Restart | `unless-stopped` | |
| Logs | Docker `local` driver with rotation (D-65); structured console logs, no secrets | |

### D-101 Configuration

Non-secret settings come from `/srv/secure/config/meet/appsettings.Site.json` mounted read-only, rendered by
`render-site.sh` from `site.env` (proposed). Section and key names are owned by the PRPs and `contracts.md`; the
values deployment must supply are:

- Site id, peer site id, peer base URL `https://webapp-<peer>.bbb.internal`.
- BBB `ApiBaseUrl` `https://<site>.bbb.internal/bigbluebutton/api/` and `CallbackBaseUrl` `https://meet.bbb.internal`
  (`bbb-integration.md` §5).
- LDAP servers (port 636), base DN, admin and organiser group names (Setup screen shows `Meet-Admins`,
  `Meet-Organisers` as examples; [you] names the real groups).
- Limits shown on Admin › Setup (`AdminSetup.dc.html`): 2 live meetings per organiser; meeting ends 1 min after the
  last person leaves, 5 min if nobody joins; one upload up to 30 MB; Full at 120 people or 40 video streams, also at
  CPU 85% or memory 85%; Busy from 60% of Full; local status every 10 s, peer every 15 s, unavailable after 45 s.
  These are defaults pending sizing ([you]).
- Paths of the CA bundle and public certificates (D-59).
- BBB and Meet versions for Admin › Setup: Meet's version is built into the image; the BBB version string
  (`3.0.39` plus the bbb-docker SHA) is rendered from `bbb-docker.lock` (proposed).

### D-102 Docker secrets

Compose `secrets:` with `file:` sources under `/srv/secure/secrets`, mounted at `/run/secrets/<name>`, read by
ASP.NET Core key-per-file configuration or by `*File` path options (Web App › "The database key";
`bbb-integration.md` B-3). Never environment variables, never in `appsettings`, never in the image.

| Secret file | Contents |
| --- | --- |
| `meet_db_key` | Database key (D-13) |
| `bbb_shared_secret` | Same value as `.env` `SHARED_SECRET` |
| `ldap_service_password` | Read-only System O service account password ([security]/AD team provides) |
| `peer_client_key` | Peer client certificate private key (PEM) |
| `peer_client_cert` | Peer client certificate + chain (PEM; not secret but kept together) |

- **D-103 Gotcha.** File-based Compose secrets are bind mounts: the file keeps its **host** owner and mode. Each file
  MUST be owned by the container's UID (the .NET `app` user, UID 1654 in current .NET images; read it from the image
  at install, proposed) with mode `0400`, or Meet cannot read it. SELinux label `container_file_t`.
- **D-104** Trust: the System O CA bundle is mounted read-only and used for LDAPS, peer calls and HTTPS calls to its own
  BBB. Proposed: `SSL_CERT_FILE=/run/config/ca-bundle.pem` (OpenSSL, honoured by .NET on Linux), so no root-only
  `update-ca-certificates` at runtime. The CA is never baked into the image (lab and production CAs differ).

---

## 13. Database encryption and backups

Web App › "Encryption at rest" (all subsections), "Database: SQLite". The application rules (packages, start-up check,
pooling) belong to the storage PRP; this section fixes what deployment must provide and verify.

### D-110 Database file

- One file per site, `/data/meet.db` inside the container (`/srv/secure/meet/data/meet.db` on the host; name
  proposed), WAL mode. Local disk only, never a network share.
- Cipher: SQLite3 Multiple Ciphers with the **SQLCipher 4** scheme (`cipher=sqlcipher&legacy=4`), key from
  `meet_db_key` through `SqliteConnectionStringBuilder.Password`. Every connection and backup uses the same settings.
- Package pins (from the doc): `Microsoft.EntityFrameworkCore.Sqlite.Core` 10.0.x, `SQLite3MC.PCLRaw.bundle` ≥ 2.7.1
  (never 2.6.x), `SQLitePCLRaw.core` 3.0.5; no `SQLitePCLRaw.bundle_e_sqlite3`.
- **D-111** `verify-site.sh` checks on the host that the first 16 bytes of `meet.db` are **not** `SQLite format 3\0`.
- **D-112** Lab-only check [test]: the image contains the linux-x64 native library, and Zetetic SQLCipher opens a file
  written by Meet (Checklist › "Web app").

### D-113 Database key lifecycle

| Step | Rule |
| --- | --- |
| Generate | At install, on the VM (D-13); 256-bit random |
| Store | `/srv/secure/secrets/meet_db_key`, container UID, `0400`, on the LUKS disk |
| Escrow | A copy goes offline with the LUKS recovery material [security]; without it no backup can be restored |
| Rotate | Runbook R-5: verified backup → `PRAGMA rekey` outside a transaction → clear connection pools → update the secret file → restart → verify |

### D-114 Backups

- Through the database engine only: SQLite's backup API or `VACUUM INTO`, into a file **encrypted with the same key
  and cipher settings**. Never copy the live file (Web App › "Backups").
- The exact method (backup API vs `VACUUM INTO`, behaviour with WAL) is proven in the lab [test]; the storage PRP
  implements it. Deployment provides the target folder `/backups` (D-62) and the trigger.
- Trigger (proposed): Meet runs a daily backup at a configured time and keeps the last 14 files
  (`meet-<site>-<yyyyMMddTHHmmssZ>.db`); a host `systemd` timer can also call it through `docker exec` for an on-demand
  backup before upgrades (OQ-D14).
- Each backup is verified after writing: opened with the key, `sqlite_master` read, `PRAGMA integrity_check` = `ok`
  (proposed).
- Copying backups **off the VM** to encrypted storage and scheduling it is [infra] (Checklist › "Operations"). [us]
  documents the files to copy and provides the restore test.

### D-115 Configuration backup [us]

`backup-config.sh` (proposed) writes a tarball of `/srv/secure/config`, the bbb-docker `.env` **without secrets**
(secrets replaced by placeholders), `site.env`, override files and the public certificates. Secrets, private keys
and the database key are covered by escrow, not by this tarball.

---

## 14. Offline bundle

Arch › "Offline software bundle"; Lab › "What the engineers receive"; Checklist › "Scripts and offline bundle",
"Air-gap rehearsal", "Production build".

### D-80 Lab values vs production values

The repo and bundle carry lab values and templates only. Production values (real IPs, DC names) are entered by the
[engineer] into `site.env` on the air-gapped side from the template, and are never brought back into the lab
(Lab › "Lab-only data").

### D-81 Contents (proposed layout)

```
meet-bundle-<bundleVersion>/
  MANIFEST.tsv            # path, sha256, size, component, version, source URL/commit
  SHA256SUMS              # sha256sum format, every file except itself
  repo/                   # this repo at the release tag (git bundle + plain export)
  bbb-docker/             # checkout at the pinned SHA with submodules (tar), bbb-docker.lock
  compose/                # generated docker-compose.yml, override, HAProxy and Meet compose files
  images/                 # one docker save tar per image (--platform linux/amd64), images.lock
  rpms/                   # Docker CE RPMs + dependencies with createrepo_c metadata
  tools/                  # Docker Bench for Security (pinned commit), generate-compose helper image (in images/)
  docs/                   # install guide, runbooks, test plan (rendered)
  scan-reports/           # image scan results from the lab (proposed)
```

- **D-82** Every image in `images.lock` is in `images/`, and nothing else is.
- **D-83** `build-bundle.sh` is deterministic given the repo tag and lock files; it fails on: a floating tag, an image
  ID mismatch, a missing RPM dependency (`dnf repoclosure` against the target RHEL minor, proposed), any upstream
  sample secret or `TODO_CHANGE_ME` in shipped config, or any file absent from `SHA256SUMS`.
- **D-84** `verify-bundle.sh` runs `sha256sum -c SHA256SUMS` and checks `MANIFEST.tsv` against the files; installation
  refuses to start if it fails. Optional detached signature (OQ-D20).
- **D-85** Scanning the bundle, verifying checksums and moving it across the air gap is [security] (Checklist ›
  "Production build").
- **D-86** Collabora is off (not in the bundle). Only English voice prompts (D-11).

---

## 15. Lab design

Lab › "Lab design", "Lab networks", "Rules that make it work". Building the lab is [infra]; [us] provides the
router rules, DNS view definitions and AD seed lists as files in `deploy/lab/` so the lab is reproducible.

### D-90 Components

| Component | Simulates | Size | Owner |
| --- | --- | --- | --- |
| VM X, VM Y (RHEL, Hyper-V Gen 2, vTPM) | Site VMs | 4–8 vCPU, 8–16 GB each | [infra] creates; [us] prepares with the scripts |
| Router/firewall VM (RHEL, firewalld or nftables) | FW X, FW Y, inter-site link | 2 vCPU, 2–4 GB | [infra]; rules from `deploy/lab/` [us] |
| Lab AD DC (Windows Server evaluation) | System O AD; also lab CA (AD CS) and DNS if production uses Windows DNS | 2 vCPU, 4 GB | [infra] |
| Tang (on the router VM) | Production Tang | — | [infra] |
| Client machines on X, Y, Z client networks | Laptops | 2 vCPU, 4 GB each, current Chrome, Edge, Firefox | [infra] |
| Development workstation | — | Existing | Claude Code, repo, .NET SDK, SSH to lab VMs [us] |

Total about 24 vCPU and 48–64 GB RAM on one Hyper-V host.

### D-91 Networks and routing

| Network | Holds | Can reach |
| --- | --- | --- |
| Servers X | VM X | Servers Y (per firewall rules), lab services |
| Clients X | X client | VM X only |
| Servers Y | VM Y | Servers X (per firewall rules), lab services |
| Clients Y | Y client | VM Y only |
| Clients Z | Z client | VM Y only |
| Lab services | AD, DNS, CA, Tang | Reached by all lab machines |

- No NAT between lab networks; the router enforces the production firewall rule table (Arch › "Firewall rules")
  with the doc's sample addresses (D-4) (proposed: lab uses the same samples).
- A flat lab network is forbidden: it would let an X client reach BBB Y and hide a broken relay.
- During development the router gives internet access (packages, Claude Code over SSH from the workstation); for the
  air-gap rehearsal it is switched off.

### D-92 DNS views, AD, CA in the lab

- Two views exactly as D-50, selected by client subnet (Windows DNS policies on the lab DC, or BIND views on the
  router if production uses BIND; same product as production if possible, OQ-D32).
- Lab AD: test users (including one whose password is expired, for the change-password test), the admin and
  organiser groups, a read-only service account. Lab-only data.
- Lab CA: root plus a BBB Web CA subordinate **with the same name constraint** (`bbb.internal`, path length 0,
  serverAuth), so the constraint test is real; an internal issuing CA for peer client certificates. Root trusted on
  every lab machine.

---

## 16. Runbooks [us]

Written as `docs/runbooks/*.md` for engineers without Claude Code, proven in the air-gap rehearsal (Checklist › "Air-gap
rehearsal"). Each runbook lists prerequisites (including external ones), exact commands, a check after every step,
and a rollback.

### R-1 Install a site (Y first, then X)

Prerequisites (external): VM created with section 11 settings [infra]; RHEL with CIS disk layout, DNS, NTP [infra];
static IP and DNS views [network]; certificates issued or CSR path agreed [security]; firewall rules [network];
bundle scanned and transferred [security]; AD groups and service account [you]/AD team.

1. `verify-bundle.sh`.
2. Fill `site.env` from the template.
3. `prepare-vm.sh` → reboot → confirm `/srv/secure` unlocks by itself (Checklist › "Reboot and confirm").
4. `new-secrets.sh` (second site: import `TURN_SECRET`).
5. `new-csr.sh` for each name; [security] signs; place certificates.
6. `render-site.sh`.
7. `install-site.sh`: `docker load` every image, verify image IDs, start bbb-docker
   (`docker compose up -d --no-build --pull never`), then Meet, then HAProxy (section 4).
8. `verify-site.sh` (D-95). Check the BBB API answers through `https://<site>.bbb.internal`.
9. Escrow: LUKS recovery passphrase, header backup, DB key copy [security].
10. Run the test plan's pilot tests [test]; CIS scans [security].

### R-2 Upgrade (bbb-docker, Meet, HAProxy or OS packages)

1. In the lab: move the pin (D-10), regenerate compose (D-14), re-apply and re-check every override (D-20),
   re-pin images (D-15), rebuild the bundle, run the full test plan.
2. Production, one site at a time: Admin › Stop new meetings at the site (acceptingMeetings = false); wait for its
   meetings to end, or end them after notice; on-demand database backup (D-114); `install-site.sh --upgrade` loads new
   images and restarts in order; `verify-site.sh`; Resume new meetings.
3. Meet database migrations run at Meet start-up after the pre-upgrade backup (storage PRP).
4. Rollback: previous bundle's images are kept until the upgrade is verified; restore the pre-upgrade backup if a
   migration ran.

### R-3 Backup and restore

- Backup: D-114 (database), D-115 (configuration). Off-VM copy [infra].
- Restore database: Stop new meetings at the site and end its live meetings (OQ-D27); stop Meet; verify the backup
  opens with the key; replace `meet.db`, delete `meet.db-wal` and `meet.db-shm`; start Meet; check the start-up
  encryption check passed and Admin › Audit log shows events up to the backup time; Resume.
- Restore a whole VM: R-1 on a fresh VM with the escrowed secrets imported instead of generated, then restore the
  database. Rooms are not restored (they exist only while meetings run).
- A restore test runs in the lab and after go-live (Checklist › "Operations": scheduled backups "with a restore test").

### R-4 Certificate renewal

New key and CSR on the VM (D-57) ≥ 30 days before expiry; [security] issues; place; `docker kill -s HUP` HAProxy
(graceful reload, proposed); restart Meet for a new peer client certificate; `verify-site.sh`. Admin › Setup shows
the new dates.

### R-5 Key rotation

Database key: D-113. TURN secret: generate, update both sites' `.env` in one window, restart coturn and bbb-web
on both. BBB shared secret: update `.env` and `bbb_shared_secret` together, restart bbb-docker and Meet. LUKS: add new
key slot, remove old, update escrow.

### R-6 Add a site

Not a product feature (Admin › Setup is read-only; adding a site is a change at deployment, Web App › "Admin page").
Steps: new name `<s>.bbb.internal` and `webapp-<s>.bbb.internal` (inside the name constraint); DNS views for the new
site's laptops [network, laptop owners]; certificates [security]; firewall rule pairs between the new VM and **every**
existing VM [network]; `allowed-peer-ip` for the new IP on **every** site's coturn; an HAProxy pass-through route for
`<s>.bbb.internal` on every existing site and for every existing site on the new one; Meet's site registry on every
site; the shared `TURN_SECRET`. Router behaviour with more than two sites is a product change for the routing PRP.

---

## 17. Verification

### D-95 `verify-site.sh` [us] (proposed checks)

| Check | Pass |
| --- | --- |
| Encrypted disk | `/srv/secure` is a LUKS2 mapping; Clevis binding present |
| SELinux | `getenforce` = Enforcing |
| Images | Every running image's ID equals `images.lock` |
| Containers | Expected set running; no recording, Greenlight, Collabora or bundled HTTPS proxy containers |
| Config hygiene | D-11.2, D-23 greps clean |
| HAProxy | D-58 for each own name; peer name passes through (certificate seen is the peer's); unknown SNI rejected; `/internal/` denied on `meet` |
| BBB | `getMeetings` with a valid checksum via `https://<site>.bbb.internal/bigbluebutton/api/` returns `SUCCESS` |
| coturn | Listening on UDP and TCP 3478; relay range and `allowed-peer-ip` lines present |
| Meet | Health endpoint OK; `meet.db` header not plaintext (D-111); secret files 0400 owned by the container UID |
| Peer | From Meet, `GET https://webapp-<peer>.bbb.internal/internal/site-status` succeeds with the client certificate, and fails without it |

### Lab tests this file depends on [test]

| Id | Test | Rule |
| --- | --- | --- |
| T-1 | X client joins a Y meeting; `webrtc-internals`/`about:webrtc` shows a relay candidate from coturn X; Chrome and Firefox | D-41, O-3 |
| T-2 | X client cannot reach VM Y directly | D-91 |
| T-3 | Data disk unlocks after reboot and after moving the VM to another host (vTPM + Clevis) | D-64 |
| T-4 | Full stack works under CIS Level 2 and SELinux enforcing | D-61, D-68 |
| T-5 | Air-gap rehearsal: an engineer installs both sites from the guide and bundle alone | section 14, R-1 |
| T-6 | Name constraint: a certificate outside `bbb.internal` is rejected on pilot laptops | D-92 |
| T-7 | End-of-meeting callback reaches Meet over `https://meet.bbb.internal` (bbb-web trusts the CA) | O-7 |
| T-8 | Database backup, restore and key rotation in the real container image | D-114, D-113 |
| T-9 | Stop BBB Y: site X unaffected | Checklist › "Site X and cross-site" |
| T-10 | Bandwidth per remote participant across the link | Arch › "Inter-site link capacity" |

---

## 18. External dependencies (prerequisites, not PRP tasks)

| Owner | Dependency | Needed for |
| --- | --- | --- |
| [you] | RHEL version (≥ 9.2) and package mirror answer; sizing; availability target; AD group names; confirm `bbb.internal` | D-60, D-66, section 11, D-101 |
| [security] | FIPS 140-3 answer (before any LUKS disk) | D-63, OQ-D8 |
| [security] | Sign-off for SQLite3 Multiple Ciphers and LUKS2; OpenSCAP accepted; audit log retention | D-69 |
| [security] | BBB Web CA (name-constrained), peer client and server certificates, CA chain | section 9 |
| [security] | Escrow of LUKS passphrases, header backups, DB keys, Hyper-V key-protector certificates; bundle scan and transfer | D-63, D-71, D-85 |
| [security] | Approval to use Claude Code in the lab | section 15 |
| [infra] | CIS Level 2 disk layout plan; RHEL install; Hyper-V VMs (section 11); lab host, networks, router, DNS, AD, CA, Tang, clients | sections 10, 11, 15 |
| [infra] | Monitoring, log collection, off-VM encrypted backup storage and schedule, patch process | D-114, R-2 |
| [network] | Static IPs; Docker pool; `10.7.7.0/24` unused; DNS views; firewall rules; no NAT; TLS-inspection exemptions; no SIP/VoIP ALG; UDP timeout ≥ 60 s; optional management NIC | sections 1, 8 |
| AD team | Admin and organiser groups; read-only service account; DC reachable on 636 at each site | D-101 |
| [XA, YA, ZA] | CA trust, DNS records, proxy bypass, browser and media policy on laptops | Every user path |
| [client] | CIS exception approval; device-restriction decision | D-69, D-38 |

---

## 19. Open questions (each has a default; implement the default and flag it)

| # | Question | Default |
| --- | --- | --- |
| OQ-D1 | Where is peer API mutual TLS terminated? Doc says Meet listens on `127.0.0.1:5000` only | HAProxy terminates and verifies (D-36), forwards the client-certificate fingerprint in a header; Meet checks it against the configured peer |
| OQ-D2 | Which address do BBB containers use to call Meet (callback, presentation)? | `https://meet.bbb.internal` via local HAProxy, CA trusted by bbb-web (O-7; same as `bbb-integration.md` OQ-4) |
| OQ-D3 | Where does bbb-docker v3.0.39 mount `bbb-html5.yml`? | Compose override mount; fallback `clientSettingsOverrideJsonUrl` (D-22) |
| OQ-D4 | Exact coturn relay range | `40000–49999` with reserved local ports (D-44) |
| OQ-D5 | Docker address pool | `172.31.0.0/16` sample until [network] reserves one |
| OQ-D6 | Second NIC on a management network? | No; SSH on the single IP from an admin source range |
| OQ-D7 | Tang available? Clevis policy? | Tang + TPM2 with `sss t=2`; TPM2 alone if no Tang |
| OQ-D8 | FIPS 140-3 required? | No FIPS mode; SQLCipher 4 format keeps the route open. Must be answered before LUKS disks are created |
| OQ-D9 | RHEL version and internal package mirror? | Latest RHEL 9 minor ≥ 9.2 available at bundle time; no mirror; RPMs in the bundle |
| OQ-D10 | Docker CE version | Latest stable Docker CE for RHEL 9 at bundle time, pinned in the bundle |
| OQ-D11 | HAProxy version | Current HAProxy LTS (3.2.x) official image, exact tag |
| OQ-D12 | Meet container limits | 2 CPUs, 2 GB memory, 512 pids |
| OQ-D13 | Data disk size | 200 GB (presentations, notes, logs, images, database; no recordings) |
| OQ-D14 | Backup schedule and local retention | Daily at 02:00 UTC, keep 14 on the VM; off-VM retention set by [infra] |
| OQ-D15 | Audit log (`auditd`) retention and `/var/log/audit` size | 10 GB partition, forward off the VM; [security] sets retention |
| OQ-D16 | Learning Dashboard | Leave enabled (upstream default); switch off via `disabledFeatures` if decided |
| OQ-D17 | Prometheus exporter | Off in v1 |
| OQ-D18 | Collabora | Off (not pinned, not shipped) |
| OQ-D19 | Webhooks | Off |
| OQ-D20 | Bundle signature in addition to checksums | Checksums only (doc); a detached GPG signature is optional if [security] asks |
| OQ-D21 | Images by tag or digest in compose | Exact tag; image ID verified after load (D-15) |
| OQ-D22 | Presentation virus scanning (ClamAV, offline signatures) | Not shipped; accepted risk limited by type and size, pending the client |
| OQ-D23 | Revocation list for the BBB Web CA | [security] decides; HAProxy serves nothing extra by default |
| OQ-D24 | Device certificates | Off in v1; seam kept (D-38) |
| OQ-D25 | Monitoring and log collection | Docker `local` logs with rotation on the VM; forwarding is [infra] |
| OQ-D26 | Time sync source | chrony to internal NTP; Hyper-V time-sync integration service off to avoid two sources |
| OQ-D27 | Restoring a database while meetings run | Stop new meetings and end live meetings at that site first |
| OQ-D28 | Mixed versions during an upgrade window | Upgrade both sites in one window, Y then X; peer API tolerates unknown JSON members |
| OQ-D29 | BBB welcome footer link | Replace with plain text, no external links |
| OQ-D30 | Docker user-namespace remapping | Off; CIS exception |
| OQ-D31 | Certificate key type and validity | ECDSA P-256 server and peer keys; 1 year; renew ≥ 30 days ahead |
| OQ-D32 | Lab DNS product | Windows DNS with client-subnet policies on the lab DC, unless production uses another product |
| OQ-D33 | `generate-compose` output per site or shared | One shared file if lab X and Y outputs are identical; otherwise one per site (D-14) |
| OQ-D34 | Docker `selinux-enabled` | `true`; if a BBB container fails, label or exception per container, not daemon-wide off |

---

## 20. Anti-patterns

- Running `./scripts/setup` or anything that reaches the internet on a site VM.
- Editing files inside the bbb-docker checkout by hand; untracked changes on a VM.
- `:latest` or untagged images; `docker compose up` without `--no-build`.
- Secrets in environment variables, `appsettings`, images, the repo, the bundle, or logs.
- Copying the live `meet.db` as a backup; any plaintext copy of the database.
- Attaching Meet to BBB's `10.7.7.0/24` network.
- HAProxy routing the other site by DNS name; terminating the other site's BBB name.
- A wildcard certificate; clicking through certificate warnings as a "fix".
- NAT anywhere between laptops, VMs and sites; TLS inspection on these flows.
- Setting SELinux to permissive to make something work.
- Hyper-V checkpoints, dynamic memory, or the Default Switch on a site VM.
- Production values or secrets in the lab or the repo.
