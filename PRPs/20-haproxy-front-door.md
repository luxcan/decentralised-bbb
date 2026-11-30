---
id: 20-haproxy-front-door
title: HAProxy front door and certificate requests
status: ready
depends_on: [18-bbb-docker-pin-env-overrides]
group: 5
milestone: v1
confidence: 7/10
---

# PRP 20 — HAProxy front door and certificate requests

> `depends_on`: **18** — `deploy/upstream/images.lock` format and `images-lock.sh` (`is_floating_ref`,
> `images_lock_id_for`), `deploy/scripts/lib/hygiene.sh`, the D-12 keys in `deploy/sites/site.env.template` and the
> lab files (`SITE_ID`, `SITE_IP`, `PEER_SITE_ID`, `PEER_SITE_IP`, `ALL_SITE_IPS`), and the decision that BBB nginx
> listens on `127.0.0.1:48087` with bbb-docker's own HTTPS proxy off. From **00** (through 18): `common.sh`
> (`render_template` with an explicit variable list), `tools/check-shell.sh`, the bats layout.

## 1. Goal

Each site VM has one front door on TCP 80/443 of its own IP: HAProxy routes every TLS connection by SNI — the other
site's BBB name passes through unopened to the other VM **by IP**, `webapp-<self>.bbb.internal` passes through
unopened to Meet's peer listener and only from the other site VMs, `<self>.bbb.internal` and `meet.bbb.internal` are
terminated here with their own certificates and sent to BBB nginx or Meet, and anything else is refused. Port 80 only
redirects. The configuration is a template rendered from `site.env`, the container runs the official HAProxy 3.2 LTS
image by exact tag with almost no privileges, and `new-csr.sh` / `install-cert.sh` create keys and CSRs on the VM and
place the signed certificates after checking them. Done means: bats render tests pass for lab X and lab Y, `haproxy
-c` accepts the rendered configuration, and in the lab the D-58 checks pass on Y then X.

**Definition of done**
- [ ] `deploy/haproxy/haproxy.cfg.template`, `deploy/haproxy/crt-list.template`, `deploy/haproxy/compose.yml` exist as §5 describes (X-1, D-30 – D-38).
- [ ] `deploy/haproxy/lib/render-haproxy.sh` renders both templates from a `site.env` into an output folder; golden files for lab X and lab Y match.
- [ ] `deploy/scripts/new-csr.sh` and `deploy/scripts/install-cert.sh` exist; keys are ECDSA P-256, created on the VM, mode 0400; the CSR SAN equals the name (D-57).
- [ ] `deploy/scripts/lib/certs.sh` holds the certificate checks reused by `verify-site.sh` (PRP 21).
- [ ] `images.lock` has a `haproxy` row (`source added-by:20`) and `compose.yml` names the same exact tag.
- [ ] `tools/check-shell.sh` passes; the docker-tagged `haproxy -c` test passes where Docker exists.
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs the lab / needs a human" with the reason.

## 2. Why

- Users reach everything through one name per site and never see a certificate warning; a meeting at the other
  site works through split DNS plus SNI pass-through (*Doc › Architecture › How an X user joins a meeting hosted at
  Y*). The peer API is reachable only from the other VM and only with mutual TLS, which Meet checks itself (X-1).
- Unblocks **21** (`render-site.sh` renders HAProxy; `install-site.sh` starts it last; `verify-site.sh` runs D-58
  checks with `certs.sh`), **22** (non-root binding proof, D-37), **23** (runbook R-4 certificate renewal uses
  `new-csr.sh --renew` and `install-cert.sh`).
- Design: *Doc › Architecture › Inside each VM*; *› Requirements to provision › Certificates (BBB internal CA)*,
  *DNS (internal, one view per site)*, *Firewall rules*, *What the firewalls must not do*; *› Security architecture ›
  Front door (HAProxy)*, *Establishing server certificates*, *Option: only approved laptops* (seam only); Checklist ›
  *Scripts and offline bundle* "Write the HAProxy configuration with hostname routing and timeouts". Rules D-30 –
  D-38 as amended by X-1 and X-2, D-55 – D-59, P-1.3 – P-1.5, P-2.1, B-35, X-17.

## 3. Scope

**In scope**
- `deploy/haproxy/haproxy.cfg.template`, `crt-list.template`, `compose.yml`, `lib/render-haproxy.sh`.
- `deploy/scripts/new-csr.sh`, `deploy/scripts/install-cert.sh`, `deploy/scripts/lib/certs.sh`.
- The `haproxy` row in `deploy/upstream/images.lock` (pulled and recorded with PRP 18's `pin-images.sh --extra`).
- Creation of `/srv/secure/certs/haproxy` and `/srv/secure/certs/peer` (0700 root) by `new-csr.sh`.
- Bats tests, fixtures and golden files under `deploy/tests/haproxy/` and `deploy/tests/certs/`; lab cases in
  `docs/test-plan.md`.

**Explicitly out of scope** (and the PRP that owns it instead)
- Rendering onto the VM, starting HAProxy last, `verify-site.sh` — **PRP 21** (it calls this PRP's render function
  and `certs.sh`).
- Copying the peer server/client certificate and key into Meet's Docker secrets (UID 1654, 0400) — **PRP 21**.
- Kestrel's peer listener and client-certificate validation — **PRP 09** (X-1: HAProxy never opens that TLS).
- Meet's forwarded-header trust (`Meet:Web:KnownProxies`, X-17) — **PRP 06**; Kestrel's request body limit for 30 MB
  uploads — **PRP 11**.
- firewalld ports 80/443 — **PRP 19**. DNS views, firewall rules, TLS-inspection exemptions — [network].
- Device certificates (D-38) — not in v1; only the seam is kept.
- Runbook text for renewal (R-4) — **PRP 23**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| BBB Web CA (name-constrained to `bbb.internal`) issuing `x`, `y`, `meet` server certificates | security | Level 2 uses throwaway certificates made in the test; Level 3 waits |
| System O internal CA issuing `webapp-<site>` server and client certificates (X-2) | security | `new-csr.sh` makes the CSRs; placement waits |
| Lab CA with the same name constraint | infra | Level 3 waits |
| DNS views (D-50) | network (lab: infra) | Level 3 uses `openssl s_client -servername` against the IP |
| Firewall rules VM↔VM TCP 443 without TLS inspection | network | Level 3 cross-site checks wait |
| Revocation list decision for the BBB Web CA (D OQ-D23) | security | No CRL served (default) |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| SNI table, structure, TLS, timeouts, container, device-cert seam | `PRPs/ai_docs/deployment.md` D-30 – D-38 |
| Peer path decision (pass-through to `127.0.0.1:5001`, source allow-list) | `contracts.md` X-1; `peer-and-routing.md` P-1.4, P-1.5, P-2.1 |
| Who issues which certificate | `contracts.md` X-2; `deployment.md` D-55 – D-59 |
| Upload size through the front door | `bbb-integration.md` B-35 |
| Forwarded headers trusted only from the bridge gateway | `contracts.md` X-17 |
| Never log join URLs, checksums, tokens | `CLAUDE.md` Security rules; `bbb-integration.md` B-6; P-9.4 |
| Design doc | `docs/architecture.html` › Architecture › "Inside each VM"; › "Security architecture" › "Front door (HAProxy)", "Establishing server certificates"; › "Requirements to provision" › "DNS (internal, one view per site)", "Certificates (BBB internal CA)", "Option: only approved laptops can reach BBB (device certificates)", "Firewall rules", "What the firewalls must not do" |
| Canvas | `design/meet-canvas/AdminSetup.dc.html` — "HTTPS certificate expires" column (Meet reads the public `meet` certificate PRP 21 copies for it, D-59) |

D-33's sketch and D-36 (HAProxy terminating peer mutual TLS and forwarding `X-Client-Cert-*` headers) are
**superseded by X-1**: no client-certificate header exists anywhere, and HAProxy deletes none because it never adds
one. Follow this PRP, not D-33's `use_backend be_local_tls … webapp-<SITE_ID>` line.

### Existing code and files to read first
| File | Why |
| --- | --- |
| `CLAUDE.md` | Security rules (no secrets in logs, never disable certificate validation) |
| `PRPs/ai_docs/contracts.md` §1 (X-1, X-2, X-17), §7 (`/run/config/certs/meet.crt`), §10 | Decisions and paths |
| `PRPs/ai_docs/deployment.md` §6, §9 | Rules implemented here |
| `deploy/scripts/lib/common.sh`, `deploy/scripts/lib/images-lock.sh` (18) | Rendering and lock lookups |
| `deploy/sites/lab-x.env`, `lab-y.env` (18) | Input of the golden render tests |

### Library / image notes (pinned)
- **HAProxy** official image `haproxy:3.2.<patch>` (current 3.2 LTS patch at pin time, D OQ-D11), exact tag in
  `compose.yml` and `images.lock`. The image runs as user `haproxy` by default and its entrypoint runs
  `haproxy -W -db` (master-worker, foreground).
  APIs used: `bind … ssl crt-list`, `bind abns@<name> accept-proxy`, `server … send-proxy-v2`,
  `tcp-request inspect-delay`, `tcp-request content accept|reject`, `req.ssl_hello_type`, `req.ssl_sni`, `src`,
  `ssl_fc_sni`, `http-request redirect scheme https code 301`, `http-request del-header|set-header|deny|return`,
  `http-response set-header`, `option forwardfor`, `ssl-default-bind-options ssl-min-ver TLSv1.2`,
  `ssl-default-bind-ciphers`, `ssl-default-bind-ciphersuites`, `ssl-load-extra-del-ext` (loads `<name>.key` next to
  `<name>.crt`), `log stdout format raw local0`, `log-format` with `%HP` (path without query string),
  `timeout tunnel|client-fin|connect|client|server|http-request`. Validate with `haproxy -c -f <cfg>`.
- **OpenSSL 3** (RHEL 9): `openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256`, `openssl req -new -subj
  -addext subjectAltName=DNS:<n> -addext extendedKeyUsage=<usage>`, `openssl x509 -noout -ext subjectAltName,extendedKeyUsage
  -enddate -checkend <seconds>`, `openssl verify -CAfile -untrusted`, `openssl pkey -pubout`, `openssl s_client
  -connect <ip>:443 -servername <name> -showcerts`.
- **Docker Compose v2** (PRP 19's version): `network_mode: host`, `user`, `cap_drop`/`cap_add`, `read_only`,
  `security_opt`, `cpus`, `mem_limit`, `pids_limit`, `logging.driver: local`.
- Air gap: HAProxy resolves nothing (every server line is an IP, D-31); no OCSP stapling, no CRL fetch.

### Known gotchas
```
# CRITICAL G1: the official haproxy image runs as the non-root `haproxy` user, so it cannot bind 80/443, and with
#   network_mode: host the per-container sysctl net.ipv4.ip_unprivileged_port_start is not allowed. D-37: run the
#   container as root (`user: "0:0"`) with cap_drop ALL + NET_BIND_SERVICE, SETUID, SETGID, and `user haproxy` /
#   `group haproxy` in `global` so workers drop privileges. No `chroot` (would need SYS_CHROOT). Lab-verify (PRP 22).
# CRITICAL G2: with ALL capabilities dropped, root has no CAP_DAC_OVERRIDE: it can read a 0400 key only if the key is
#   OWNED by root. Keys in /srv/secure/certs/haproxy are root:root 0400. A key owned by anyone else = "unable to load".
# CRITICAL G3: `tcp-request content accept` STOPS rule evaluation. Put every reject rule before the accept, and
#   reject unknown SNI through `default_backend be_reject` (a backend whose only rule is `tcp-request content
#   reject`), so nothing unknown reaches a server.
# CRITICAL G4: the default HTTP log line (%r) contains the query string: BBB join URLs (checksum), the callback and
#   presentation tokens would land in Docker logs. Use a custom log-format with %HM %HP (path only) and never %r, %HU,
#   %HQ or a captured Referer. A bats test greps the template.
# CRITICAL G5: SELinux `:Z` gives a path a private label for ONE container. HAProxy mounts only
#   /srv/secure/config/haproxy and /srv/secure/certs/haproxy with :Z. Meet's public copy of meet.crt lives under
#   /srv/secure/config/meet/certs (PRP 21), and peer keys under /srv/secure/certs/peer, so no path is mounted by two
#   containers with :Z.
# CRITICAL G6: X-1 — `webapp-<self>` is TCP pass-through to 127.0.0.1:5001 and the allow-list is the only HAProxy
#   control; mutual TLS happens in Kestrel. Never terminate it here, never add a client-certificate header, never put
#   webapp-* in the crt-list. The source seen by HAProxy for a cross-site connection is the other VM's IP (no NAT, Doc
#   › What the firewalls must not do), so `src` works.
# CRITICAL G7: kestrel sees connections from 127.0.0.1-published ports as coming from the Meet bridge gateway (X-17).
#   That is why Meet's per-address limits use X-Forwarded-For from HAProxy; HAProxy must DELETE any incoming
#   X-Forwarded-For / X-Forwarded-Proto / X-Forwarded-Host / Forwarded before setting its own, or a laptop could forge
#   its address.
# CRITICAL G8: Kestrel routes are case-insensitive and HAProxy's path_beg is not; `/Internal/…` or `//internal/…`
#   would slip past a naive deny. Deny with `path,url_dec,lower -m reg ^/+internal(/|$)`. Meet's own filter (P-1.5,
#   PRP 09) remains the real control; this is defence in depth.
# CRITICAL G9: a client can send SNI `meet.bbb.internal` and Host `y.bbb.internal`. Both are local, but routing must
#   follow one rule: route by Host, and answer 421 when Host (without port) differs from the SNI.
# CRITICAL G10: HAProxy does not cap request bodies by default, so 30 MB uploads pass (B-35). If a cap is added
#   (open question 4) it must be ≥ 32 MiB on meet and absent on the BBB name (BBB's own nginx limits its uploads).
# CRITICAL G11: crt-list + `ssl-load-extra-del-ext`: for `/certs/meet.bbb.internal.crt` HAProxy loads
#   `/certs/meet.bbb.internal.key`. The .crt holds leaf + intermediates (no root). Without the global option it would
#   look for `meet.bbb.internal.crt.key`.
# CRITICAL G12: reload: `docker kill -s HUP haproxy` reloads the master-worker (official image docs); always run
#   `haproxy -c` against the new file first (inside the running container: `docker exec haproxy haproxy -c -f …`).
#   A failed reload keeps the old workers serving.
# NOT problems — do not defend against them:
#   - HAProxy Y sees VM X's IP as the source of X users joining a Y meeting (expected, D-33 note).
#   - TLS 1.3 cipher suites are not set by `ssl-default-bind-ciphers`; set `ssl-default-bind-ciphersuites` separately.
```

## 5. Implementation blueprint

### Contracts used and created
No C#. Files per `contracts.md` §10 (owner 20). Shell contracts:

```bash
# deploy/haproxy/lib/render-haproxy.sh   (sourced by PRP 21 render-site.sh)
haproxy_template_vars                 # SITE_ID SITE_IP PEER_SITE_ID PEER_SITE_IP PEER_SITE_IPS
haproxy_peer_site_ips ALL_SITE_IPS SITE_IP   # space-separated list of the other sites' IPs (validated IPv4, unique)
haproxy_render SITE_ENV OUT_DIR       # writes OUT_DIR/haproxy.cfg and OUT_DIR/crt-list.txt (0644, no secrets)
# deploy/scripts/lib/certs.sh            (sourced by new-csr.sh, install-cert.sh, PRP 21 verify-site.sh)
cert_name_valid NAME                  # ^[a-z0-9]([a-z0-9-]*[a-z0-9])?\.bbb\.internal$
cert_paths NAME USAGE                 # prints dir and base: haproxy/<name> for serverAuth non-webapp names;
                                      # peer/<name>-server or peer/<name>-client for webapp-* names
cert_san_dns CERT_PEM                 # DNS SANs, one per line
cert_has_eku CERT_PEM USAGE           # serverAuth|clientAuth
cert_days_left CERT_PEM NOW_EPOCH     # integer days until notAfter
cert_matches_key CERT_PEM KEY_PEM     # public keys equal
cert_chain_valid LEAF_AND_CHAIN_PEM CA_BUNDLE   # openssl verify with -untrusted intermediates
```

```text
# deploy/upstream/images.lock — row added (format from PRP 18)
haproxy	haproxy:3.2.<patch>	sha256:<id>	sha256:<digest>	added-by:20
```

### `haproxy.cfg.template` — shape (render with `haproxy_template_vars` only)
```haproxy
global
    log stdout format raw local0
    user haproxy
    group haproxy
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
    ssl-default-bind-ciphersuites TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
    ssl-load-extra-del-ext

defaults
    log global
    timeout connect 5s
    timeout client 60s
    timeout server 60s
    timeout tunnel 1h
    timeout client-fin 30s
    timeout http-request 10s

frontend fe_http                                   # D-32
    mode http
    bind ${SITE_IP}:80
    http-request redirect scheme https code 301

frontend fe_tls                                    # SNI router (X-1, D-30)
    mode tcp
    option tcplog
    bind ${SITE_IP}:443
    tcp-request inspect-delay 5s
    tcp-request content accept if { req.ssl_hello_type 1 }
    use_backend be_peer_site if { req.ssl_sni -i ${PEER_SITE_ID}.bbb.internal }
    use_backend be_meet_peer if { req.ssl_sni -i webapp-${SITE_ID}.bbb.internal }
    use_backend be_local_tls if { req.ssl_sni -i ${SITE_ID}.bbb.internal meet.bbb.internal }
    default_backend be_reject

backend be_peer_site                               # pass-through, by IP (D-31)
    mode tcp
    server peer ${PEER_SITE_IP}:443
backend be_meet_peer                               # pass-through to Meet's peer listener, other VMs only (X-1)
    mode tcp
    tcp-request content reject unless { src ${PEER_SITE_IPS} }
    server meet_peer 127.0.0.1:5001
backend be_local_tls
    mode tcp
    server local abns@meet-https send-proxy-v2
backend be_reject
    mode tcp
    tcp-request content reject

frontend fe_https                                  # terminated names (crt-list, D-34, D-38 seam)
    mode http
    bind abns@meet-https accept-proxy ssl crt-list /usr/local/etc/haproxy/crt-list.txt alpn h2,http/1.1
    log-format "%ci:%cp [%tr] %ft %b/%s %TR/%Tw/%Tc/%Tr/%Ta %ST %B %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %HM %[var(txn.host)]%HP %HV"
    http-request set-var(txn.sni) ssl_fc_sni,lower
    http-request set-var(txn.host) req.hdr(host),field(1,:),lower
    http-request return status 421 unless { var(txn.host),strcmp(txn.sni) eq 0 }
    http-request deny deny_status 403 if { path,url_dec,lower -m reg ^/+internal(/|$) }
    http-request del-header X-Forwarded-For
    http-request del-header X-Forwarded-Proto
    http-request del-header X-Forwarded-Host
    http-request del-header Forwarded
    http-request set-header X-Forwarded-Proto https
    option forwardfor
    http-response set-header Strict-Transport-Security "max-age=31536000"
    use_backend be_meet if { var(txn.host) -m str meet.bbb.internal }
    use_backend be_bbb  if { var(txn.host) -m str ${SITE_ID}.bbb.internal }
    default_backend be_misdirected

backend be_bbb
    mode http
    server bbb 127.0.0.1:48087
backend be_meet
    mode http
    server meet 127.0.0.1:5000
backend be_misdirected
    mode http
    http-request return status 421
```
The template above is the target shape; `haproxy -c` (Level 2, docker tag) is the arbiter of syntax on the pinned
3.2 patch. Keep comments in the template citing the rule ids.

### `crt-list.template`
```text
# One line per name THIS site terminates (D-34: one certificate per name, no wildcard).
# D-38 seam (not in v1): device certificates add per-line options, e.g.
#   [verify optional ca-file /certs/device-ca.pem crl-file /certs/device-ca.crl]
/certs/${SITE_ID}.bbb.internal.crt ${SITE_ID}.bbb.internal
/certs/meet.bbb.internal.crt meet.bbb.internal
```

### `compose.yml`
```yaml
name: meet-haproxy
services:
  haproxy:
    image: haproxy:3.2.<patch>                # exact; equals the images.lock row (test)
    container_name: haproxy
    network_mode: host
    user: "0:0"                               # G1
    cap_drop: [ALL]
    cap_add: [NET_BIND_SERVICE, SETUID, SETGID]
    security_opt: ["no-new-privileges:true"]
    read_only: true
    tmpfs: [/tmp]
    volumes:
      - /srv/secure/config/haproxy:/usr/local/etc/haproxy:ro,Z
      - /srv/secure/certs/haproxy:/certs:ro,Z
    cpus: 1.0
    mem_limit: 512m
    pids_limit: 256
    restart: unless-stopped
    logging:
      driver: local
```

### Task list — in order
1. **CREATE** `deploy/scripts/lib/certs.sh` (functions above; `cert_paths` honours a `CERTS_ROOT` variable,
   default `/srv/secure/certs`, so tests use a temp folder).
2. **CREATE** `deploy/scripts/new-csr.sh` — usage `new-csr.sh <name> <serverAuth|clientAuth> [--renew]`.
   `require_root` (unless `CERTS_ROOT` is set by a test); `cert_name_valid`; `webapp-<site>` is valid with both
   usages (X-2), `<site>` and `meet` only with `serverAuth`. Create the folder 0700; `umask 077`; generate the key only when absent (or `<base>.new.key` with
   `--renew`), `chmod 0400`; always (re)write the CSR from the key with `-subj "/CN=<name>"`,
   `subjectAltName=DNS:<name>`, `extendedKeyUsage=<usage>`, `keyUsage=critical,digitalSignature`; print the CSR path,
   its SHA-256 and "send to security (BBB Web CA for x/y/meet, System O CA for webapp-*)". Never print the key.
3. **CREATE** `deploy/scripts/install-cert.sh` — usage `install-cert.sh <name> <usage> <signed.pem> [--ca-bundle
   <file>]` (default `/srv/secure/certs/ca-bundle.pem`). Checks, in order, with a clear message each: key present
   (`<base>.new.key` when it exists, else `<base>.key`); `cert_matches_key`; `cert_san_dns` is exactly the name;
   `cert_has_eku`; `cert_chain_valid`; `cert_days_left` > 30 (warn) and > 0 (fail). On success writes `<base>.crt`
   (leaf + intermediates, 0444 root), promotes `<base>.new.key` over `<base>.key` (renewal) after keeping the
   replaced pair as `<base>.crt.previous` / `<base>.key.previous` (same modes; the rollback of runbook R-4), and
   prints what to restart
   (HAProxy reload for haproxy names; Meet restart for peer names — PRP 21 copies them into secrets). Idempotent: same
   certificate again → "ok, unchanged".
4. **CREATE** `deploy/haproxy/haproxy.cfg.template`, `deploy/haproxy/crt-list.template` (shapes above).
5. **CREATE** `deploy/haproxy/lib/render-haproxy.sh` — `load_site_env`, compute `PEER_SITE_IPS` with
   `haproxy_peer_site_ips` (dies when empty), `render_template` each file with `haproxy_template_vars`, then
   `hygiene_scan` (no sample domains) on the output.
6. **RUN (lab)** `deploy/upstream/pin-images.sh <bbb-docker-dir> --extra deploy/haproxy/compose.yml` with the chosen
   `haproxy:3.2.<patch>`; **MODIFY** `deploy/upstream/images.lock` (row above) — never hand-type the id.
7. **CREATE** `deploy/haproxy/compose.yml` (above) with the same tag.
8. **CREATE** tests (§6): fixtures `deploy/tests/haproxy/golden/lab-{x,y}/{haproxy.cfg,crt-list.txt}`; the cert tests
   create a throwaway CA with `openssl` in `setup()` (no committed keys).
9. **UPDATE** `docs/test-plan.md` — lab cases: "D-58 per terminated name", "peer BBB name passes through (peer's
   certificate seen)", "unknown SNI rejected", "/internal/ denied on meet (incl. /Internal/ and //internal/)",
   "webapp-<self> only from the other VM", "port 80 → 301", "join URL query string absent from HAProxy logs",
   "HAProxy runs with dropped capabilities, workers as haproxy".

### Integration points
| Concern | Change |
| --- | --- |
| Render (PRP 21) | `render-site.sh` sources `render-haproxy.sh`; `haproxy_render "$SITE_ENV" /srv/secure/config/haproxy` |
| Install (PRP 21) | starts `docker compose -f deploy/haproxy/compose.yml up -d --no-build --pull never` LAST, after BBB nginx and Meet health |
| Verify (PRP 21) | `verify-site.sh` uses `certs.sh` + `openssl s_client` for D-58 and the pass-through/reject/deny checks |
| Meet (PRP 06/09/21) | user traffic to `127.0.0.1:5000` with `X-Forwarded-For`/`-Proto`; peer TLS bytes to `127.0.0.1:5001` untouched |
| Certificates for Meet | PRP 21 copies `peer/webapp-<site>-{server,client}.{crt,key}` to `/srv/secure/secrets/peer_*` and `haproxy/meet.bbb.internal.crt` (public part) to `/srv/secure/config/meet/certs/meet.crt` |
| Runbooks (PRP 23) | R-4: `new-csr.sh --renew` → [security] signs → `install-cert.sh` → `docker exec haproxy haproxy -c -f …` → `docker kill -s HUP haproxy` |

## 6. Validation loop

Conforms to PRP 01 (shellcheck + bats; lab cases in `docs/test-plan.md`).

### Level 1 — lint
```bash
tools/check-shell.sh
```

### Level 2 — automated tests (bats)
| Test | File | Asserts | Rule |
| --- | --- | --- | --- |
| `HaproxyRender_LabY_MatchesGolden` / `HaproxyRender_LabX_MatchesGolden` | `deploy/tests/haproxy/render.bats` | rendered files equal golden | D-30 |
| `HaproxyRender_LabY_PeerBbbNamePassesThroughToPeerIp` | same | `be_peer_site` server is `10.10.1.10:443`; no `server` line names a host | D-31 |
| `HaproxyRender_LabX_PeerBbbNamePassesThroughToPeerIp` | same | `10.20.1.10:443` | D-31 |
| `HaproxyRender_WebappSelf_PassesThroughToPeerListener` | same | SNI `webapp-y.bbb.internal` → `be_meet_peer` → `127.0.0.1:5001`, mode tcp | X-1 |
| `HaproxyRender_WebappSelf_AllowedOnlyFromOtherSiteIps` | same | `src 10.10.1.10` in Y's `be_meet_peer`, own IP absent | X-1, P-1.4 |
| `HaproxyRender_WebappNames_NeverTerminatedOrInCrtList` | same | no `webapp-` in `crt-list.txt`; no `X-Client-Cert` anywhere | X-1, G6 |
| `HaproxyRender_UnknownSni_GoesToRejectBackend` | same | `default_backend be_reject`; `be_reject` has only `tcp-request content reject` | D-30 |
| `HaproxyRender_RejectRulesPrecedeAccept` | same | in `fe_tls` no `reject` after `accept` | G3 |
| `HaproxyRender_InternalPath_DeniedBeforeHostRouting` | same | deny rule with `url_dec,lower` regex precedes every `use_backend` in `fe_https` and has no host condition | D-36 (as X-1), G8 |
| `HaproxyRender_ForwardedHeaders_DeletedThenSet` | same | four `del-header` before `set-header X-Forwarded-Proto https` and `option forwardfor` | X-17, G7 |
| `HaproxyRender_Hsts_OneYearNoPreload` | same | exact header value | D-34 |
| `HaproxyRender_Timeouts_MatchD35` | same | tunnel 1h, client-fin 30s, connect 5s, client/server 60s, http-request 10s | D-35 |
| `HaproxyRender_TlsFloorAndCiphers_MatchD34` | same | `ssl-min-ver TLSv1.2`; cipher list only ECDHE + AES-GCM/CHACHA20 | D-34 |
| `HaproxyRender_Port80_Redirects301Only` | same | `fe_http` has only the redirect | D-32 |
| `HaproxyRender_LogFormat_NeverLogsQueryString` | same | no `%r`, `%HU`, `%HQ`, `capture request header Referer` | G4, B-6 |
| `HaproxyRender_HostSniMismatch_Answers421` | same | 421 rule present | G9 |
| `HaproxyPeerSiteIps_OwnIpRemovedAndDeduplicated` | same | `10.10.1.10,10.20.1.10` minus `10.20.1.10` → `10.10.1.10` | X-1 |
| `HaproxyPeerSiteIps_NoOtherSite_Fails` | same | exit 1 | X-1 |
| `HaproxyCompose_Image_EqualsImagesLockRow` | `deploy/tests/haproxy/compose.bats` | tag equal; `! is_floating_ref` | D-15, D OQ-D11 |
| `HaproxyCompose_Privileges_AsD37` | same | `user: "0:0"`, `cap_drop: [ALL]`, exactly the three `cap_add`, `no-new-privileges`, `read_only`, host network, `:ro,Z` mounts, limits | D-37, G1, G5 |
| `CertNameValid_OutsideBbbInternal_Fails` | `deploy/tests/certs/certs.bats` | `meet.example.com`, `x.bbb.internal.evil` rejected | D-57, name constraint |
| `CertPaths_WebappClient_IsPeerClientBase` | same | `peer/webapp-y.bbb.internal-client` | X-2 |
| `NewCsr_ServerAuth_WritesP256Key0400AndCsrWithSan` | `deploy/tests/certs/new-csr.bats` | key curve `prime256v1`, mode 0400; CSR SAN `DNS:meet.bbb.internal`, EKU serverAuth | D-57, D OQ-D31 |
| `NewCsr_SecondRun_KeepsExistingKey` | same | key file unchanged (checksum) | idempotence |
| `NewCsr_Renew_WritesNewKeyBesideOld` | same | `<base>.new.key` exists, `<base>.key` unchanged | R-4 |
| `NewCsr_MeetWithClientAuth_Fails` | same | exit 1 | X-2 |
| `NewCsr_Output_NeverContainsPrivateKey` | same | no `PRIVATE KEY` in stdout/stderr | security |
| `InstallCert_KeyMismatch_Fails` | `deploy/tests/certs/install-cert.bats` | exit 1, message names the check | D-58 |
| `InstallCert_SanMismatch_Fails` | same | cert for `x.bbb.internal` installed as `meet` → exit 1 | D-58 |
| `InstallCert_WrongEku_Fails` | same | clientAuth-only cert as serverAuth → exit 1 | X-2 |
| `InstallCert_UntrustedChain_Fails` | same | cert from a second throwaway CA → exit 1 | D-58 |
| `InstallCert_Valid_PlacesLeafAndChain0444` | same | `.crt` contains 2 certificates, mode 0444 | D-34 |
| `InstallCert_Renewal_PromotesNewKeyAndKeepsPrevious` | same | `.new.key` gone, `.key` = previous `.new.key`; `.crt.previous`/`.key.previous` hold the replaced pair | R-4 |
| `CertDaysLeft_ExpiresInTwentyDays_ReportsTwenty` | same | fixed `NOW_EPOCH` | D-58 |

Docker-tagged (`# bats test_tags=docker`, run where Docker and the pinned image exist, e.g. a lab VM or the lab
workstation): `HaproxyCheck_RenderedLabYWithDummyCerts_IsValid` and `HaproxyCheck_RenderedLabXWithDummyCerts_IsValid`
— render, create throwaway certs for the two names, then
`docker run --rm --network none -v <out>:/usr/local/etc/haproxy:ro -v <certs>:/certs:ro haproxy:3.2.<patch> haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg`
→ exit 0.

```bash
tools/check-shell.sh
bats --filter-tags docker deploy/tests/haproxy     # where Docker exists
```

### Level 3 — run it (lab Y, then X; lab certificates issued by the lab CA [infra/security])
```bash
ssh lab-y 'cd ~/meet-repo && for n in y.bbb.internal meet.bbb.internal; do sudo deploy/scripts/new-csr.sh $n serverAuth; done'
ssh lab-y 'cd ~/meet-repo && sudo deploy/scripts/new-csr.sh webapp-y.bbb.internal serverAuth && sudo deploy/scripts/new-csr.sh webapp-y.bbb.internal clientAuth'
# lab CA signs → copy signed PEMs to the VM → install-cert.sh for each
# render + start (until PRP 21 exists, by hand from the repo functions):
ssh lab-y 'cd ~/meet-repo && sudo bash -c ". deploy/scripts/lib/common.sh; . deploy/haproxy/lib/render-haproxy.sh; haproxy_render deploy/sites/lab-y.env /srv/secure/config/haproxy" && sudo docker compose -f deploy/haproxy/compose.yml up -d --no-build --pull never'
```
- [ ] D-58 for `y.bbb.internal` and `meet.bbb.internal` (`openssl s_client -connect 10.20.1.10:443 -servername <n>
      -CAfile <lab root>`): chain verifies, SAN = SNI, `notAfter` > 30 days; `curl -sI https://meet.bbb.internal/`
      from a Y client shows `Strict-Transport-Security: max-age=31536000`.
- [ ] From VM Y: `openssl s_client -connect 10.20.1.10:443 -servername x.bbb.internal` shows **VM X's** certificate
      (pass-through), once lab X is up.
- [ ] Unknown SNI (`-servername foo.bbb.internal`) and no SNI → connection closed, no certificate served.
- [ ] `curl -s -o /dev/null -w '%{http_code}' https://meet.bbb.internal/internal/site-status` → 403; same for
      `/Internal/` and `//internal/`.
- [ ] `webapp-y.bbb.internal` from VM X reaches Meet's peer listener (TLS handshake with Meet's server certificate
      once PRP 21 runs Meet); from a Y client or VM Y itself → closed.
- [ ] `curl -sI http://meet.bbb.internal/` → 301 to `https://meet.bbb.internal/`.
- [ ] `docker logs haproxy` after a BBB join shows `/bigbluebutton/api/join` without `?`.
- [ ] `docker top haproxy` shows workers as `haproxy`; `getpcaps` of the master lists only the three capabilities.
- [ ] Then the same on lab X.

## 7. Anti-patterns

- Don't route to the other site by DNS name or terminate the other site's BBB name (D-31; *Doc › DNS*).
- Don't terminate `webapp-*`, verify client certificates in HAProxy or add `X-Client-Cert-*` headers (X-1).
- Don't use a wildcard or multi-name certificate (D-34, D-56).
- Don't log `%r`/query strings (G4) or turn on `option httplog` without the custom `log-format`.
- Don't generate keys off the VM or copy private keys anywhere except the documented secret copy for Meet (D-57, D-59).
- Don't `chmod` keys wider than 0400 or chown them away from root (G2).
- Don't reload HAProxy without `haproxy -c` first (G12).
- Don't add `option http-buffer-request` or a body cap below 32 MiB on `meet` (B-35, G10).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | HAProxy version (D OQ-D11) | no | Latest `haproxy:3.2.<patch>` official image at pin time, exact tag | us |
| 2 | Revocation list for the BBB Web CA (D OQ-D23) | no | None served or checked by HAProxy | security |
| 3 | Source-IP allow-list for `webapp-<self>` (P-1.4 "SHOULD") | no | Yes: other site VMs only (`ALL_SITE_IPS` minus own) | — |
| 4 | Explicit body cap on `meet` | no | None in HAProxy (Kestrel's limit is the control); if security asks, deny `Content-Length` > 33 554 432 on `meet` only | security |
| 5 | Reload method (R-4) | no | `docker kill -s HUP haproxy` after `haproxy -c`; fall back to `docker restart haproxy` in the maintenance window | lab |
| 6 | ALPN | no | `h2,http/1.1`; drop `h2` if BBB WebSockets misbehave over HTTP/2 in the lab (record a Deviation) | lab |
| 7 | Key type and validity (D OQ-D31) | no | ECDSA P-256; one year; renew ≥ 30 days ahead | security |
| 8 | More than two sites (R-6) | no | v1 template has one `PEER_SITE_ID`/`PEER_SITE_IP` pass-through rule; adding a site adds a rule per peer (runbook R-6 edits the template); the `webapp-<self>` allow-list already uses every other IP | you |

## Contract gaps raised by this PRP

1. **New files not in `contracts.md` §10:** `deploy/haproxy/lib/render-haproxy.sh` (render function PRP 21 calls),
   `deploy/scripts/install-cert.sh` (checks and places a signed certificate; R-1 step 5 and R-4 need it) and
   `deploy/scripts/lib/certs.sh` (shared certificate checks, reused by PRP 21 `verify-site.sh`). Proposed rows: owner
   20; `certs.sh` extended by 21.
2. **Certificate folder layout** under `/srv/secure/certs` (`haproxy/<name>.{key,csr,crt}`,
   `peer/webapp-<site>.bbb.internal-{server,client}.{key,csr,crt}`, `ca-bundle.pem`) is not in D-62. Add it.
3. **D-33 and D-36 still describe HAProxy terminating `webapp-<self>`** with forwarded client-certificate headers;
   X-1 supersedes them and PRP 00 is to annotate them. This PRP follows X-1; if D-33/D-36 are not yet annotated, add
   the "Superseded by contracts X-1" note.
4. **D-37 does not say the container must run as root** (`user: "0:0"`) because the official image defaults to the
   non-root `haproxy` user; add that to D-37 (G1).

## Deviations

(empty — filled while building)
