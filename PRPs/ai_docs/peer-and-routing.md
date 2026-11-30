# Peer API and multi-site behaviour (normative)

This file defines how the two Meet web apps (site X on VM X, site Y on VM Y) trust each other, every call
they make to each other, how each site measures and shares its status, how a new meeting is placed, and
what happens when a site is down.

**Authority.** `CLAUDE.md` → `PRPs/ai_docs/contracts.md` (type names, namespaces, tables) → **this file**
→ the PRPs. Where a PRP disagrees with this file, the PRP is wrong. Where implementation proves this file
wrong, fix this file in the same piece of work and record a *Deviation* in the PRP. Type and option names
used here are descriptive; `contracts.md` owns the real C# names.

**Sources** (all in `docs/architecture.html` unless stated; cite by heading):

| Tab | Section heading | Used for |
| --- | --- | --- |
| Architecture | "The constraint everything follows from", "How an X user joins a meeting hosted at Y" | Why cross-site calls exist |
| Architecture | "DNS (internal, one view per site)", "Inside each VM", "Certificates (BBB internal CA)" | Names, HAProxy routing, certificates |
| Architecture | "Establishing server certificates" (step 1), "Firewall rules", "What the firewalls must not do" | Which CA, VM-to-VM 443, no TLS inspection |
| Web App | "Trust between the web apps" | Mutual TLS, user identity, secrets stay local |
| Web App | "Routing and status sharing", "Choosing a site for a new meeting" | Monitor, peer pull, stale, routing, load levels |
| Web App | "Peer API (sketch)" | The call list and `site-status` JSON |
| Web App | "Users and roles", "Where room data lives", "Live now", "Live meetings per organiser", "Managing a live meeting", "Admin page" | Who may do what, Live now feed, cap, admin actions |
| Web App | "User flows" 2 (Start a new meeting), 4 (Join a meeting hosted at the other site), 6 (When a site is down) | Cross-site create, join and site-down behaviour |
| Web App | "BBB API client" | create / join / end / getMeetings / getMeetingInfo |
| Canvas | `design/meet-canvas/NewRoom`, `SiteChoiceA/B/C`, `RoomsSiteDown`, `Admin`, `AdminSiteDown`, `AdminSetup`, `AdminAudit` (`*.dc.html`) | User-visible states and default load values |

**Conventions.** "MUST", "MUST NOT", "SHOULD", "MAY" are normative. Rule ids `P-n` are cited by PRPs and
tests. Anything this file adds that the design doc does not settle is marked **(proposed)**; each such
choice is also listed in [Open questions](#open-questions) with its default, so an implementer is never
blocked. "Caller" is the web app that makes a peer call; "host" is the web app that receives it (usually
the site hosting the meeting).

---

## P-1 Sites, names and the path between web apps

Source: Architecture tab, "DNS (internal, one view per site)", "Inside each VM", "Firewall rules".

P-1.1 There are two sites with a VM each: `x` and `y`. Site Z has no VM; Z users are site Y users. Site ids
on the wire are lowercase (`"x"`, `"y"`). Code MUST NOT hard-code two sites: the peer list is configuration
(P-18), so a third site is a configuration change. v1 is tested with exactly two.

P-1.2 Names (sample addresses; real ones come from the network team):

| Name | From site X | From sites Y and Z | Used by |
| --- | --- | --- | --- |
| `meet.bbb.internal` | VM X | VM Y | Users. Always their own site's web app |
| `x.bbb.internal`, `y.bbb.internal` | VM X | VM Y | Browsers, for the BBB meeting client. Split DNS sends both names to the user's own VM |
| `webapp-x.bbb.internal` | VM X | VM X | Web app Y calling web app X. Only the web apps use it |
| `webapp-y.bbb.internal` | VM Y | VM Y | Web app X calling web app Y. Only the web apps use it |

P-1.3 Peer calls go to `https://webapp-<peer>.bbb.internal/internal/...` on TCP 443. The only network path
is VM to VM through both site firewalls ("Firewall rules": VM X ↔ VM Y on TCP 443). The firewalls MUST NOT
inspect or re-sign this TLS ("What the firewalls must not do"); that is an external dependency (see
[External dependencies](#external-dependencies)).

P-1.4 HAProxy on each VM routes TCP 443 by SNI ("Inside each VM"):

| SNI at VM X | Action |
| --- | --- |
| `meet.bbb.internal` | Terminate TLS with the `meet` certificate, add HSTS, forward to the web app's user listener `127.0.0.1:5000` |
| `x.bbb.internal` | Terminate TLS, forward to BBB nginx `127.0.0.1:48087` |
| `y.bbb.internal` | Pass through, unopened, to VM Y's IP on 443 (by IP, not DNS) |
| `webapp-x.bbb.internal` | Pass through, unopened, to the web app's **peer listener** `127.0.0.1:5001` **(proposed)**, which does the mutual TLS itself (P-2.4) |

(VM Y mirrors this.) HAProxy SHOULD also accept `webapp-<self>` only from the other VM's IP **(proposed;
defence in depth; mutual TLS is the actual control)**.

P-1.5 The peer endpoints (`/internal/*`) MUST be served only on the peer listener. The user listener
(`:5000`, reached through `meet.bbb.internal`) MUST return 404 for `/internal/*` **(proposed)**. The
end-of-meeting callback and the presentation download URL are called by the local BBB, not the peer, and
are not part of the peer API.

---

## P-2 Trust: mutual TLS

Source: "Trust between the web apps", "Certificates (BBB internal CA)", "Establishing server certificates"
step 1, "Threats and controls" (rows "Eavesdropping", "A site's secrets leak").

P-2.1 **Only the other web app may call the peer API.** Every peer call uses mutual TLS with certificates
from System O's internal CA. A connection without a valid peer client certificate MUST fail in the TLS
handshake; no HTTP response is sent.

P-2.2 Certificates per web app (issued by System O security; see External dependencies):

| Certificate | Subject / SAN | EKU | Held as |
| --- | --- | --- | --- |
| Peer server certificate | `webapp-<site>.bbb.internal` | serverAuth | Docker secret (cert + key) |
| Peer client certificate | `webapp-<site>.bbb.internal` **(proposed: same DNS name as SAN)** | clientAuth | Docker secret (cert + key) |
| Trust anchor | System O internal CA certificate(s) that issue the two above | n/a | File (public) |

P-2.3 **Calling side** (`HttpClient` with `SocketsHttpHandler`):
- MUST present its peer client certificate.
- MUST validate the host's server certificate against the configured trust anchor only (custom trust store,
  not the container's system store) and against the host name `webapp-<peer>.bbb.internal`.
- TLS 1.2 or 1.3 only.

P-2.4 **Receiving side** (Kestrel peer listener, `ClientCertificateMode.RequireCertificate`):
- MUST build the client chain to the configured trust anchor only (custom trust store).
- MUST require EKU clientAuth and a currently valid certificate.
- MUST accept the certificate only if its SAN DNS name equals the configured client identity of a known
  peer (P-18 `Peers[].ClientCertificateName`), and MUST map it to that peer's site id. A certificate naming
  this site itself MUST be refused **(proposed)**.
- Revocation: see Open question Q-3 (default: no online revocation check; certificates are replaced and
  the old one's name/thumbprint is removed from configuration).

P-2.5 **Secrets stay local.** Each web app holds only its own site's BBB API secret. No peer call carries a
BBB secret, a room password hash leaves its site only in the create call (P-8), and the host signs join
links with its own secret.

P-2.6 Keys and certificates load from Docker secrets at start. A renewed certificate is picked up on
restart **(proposed)**. The Setup tab shows both certificates' expiry, flagged from 30 days before expiry
("Admin page"; canvas `AdminSetup`: "If a peer certificate expires, the two sites stop seeing each other").

P-2.7 TLS failures (handshake refused, name mismatch, expired certificate) are peer-call failures (P-20.3)
and make the peer unavailable once stale (P-13.2). They MUST be logged with the reason (structured log, no secrets).

---

## P-3 Acting user and authorisation

Source: "Trust between the web apps" (user identity), "Peer API (sketch)", "Users and roles".

P-3.1 Every peer call except `GET /internal/site-status` and `GET /internal/meetings?live=true` acts for a
signed-in user at the caller. The caller MUST send that user's AD object GUID in the header
`Meet-Acting-User` **(proposed header name)**. Status and the Live now feed are site-to-site reads and
carry no acting user.

P-3.2 **The host never takes the caller's word for a role.** The host looks the acting user up in System
O's AD itself (the directory is shared) and decides:
- *owner*: from its own `RoomOwners` rows for that meeting;
- *admin* / *organiser*: from the user's AD groups, read by the host **(proposed for admin and organiser
  checks; the doc states this explicitly only for the join role)**;
- the user MUST exist and be enabled in AD; otherwise 403 `user-not-allowed`.
The host MAY cache an AD lookup for up to 60 s **(proposed)**. If AD cannot be reached, the host answers
503 `directory-unavailable`.

P-3.3 Authorisation per call is in the catalogue (P-5). A call the user is not allowed to make answers 403
with the code from P-4.4 and changes nothing.

P-3.4 The caller MUST still apply its own UI rules (for example, hide Manage for non-owners) but MUST NOT
rely on them: the host's check is the decision.

---

## P-4 Wire conventions

P-4.1 HTTPS, JSON (`application/json; charset=utf-8`), camelCase property names, `System.Text.Json`. The
create call is `multipart/form-data` (P-8). Unknown JSON properties MUST be ignored, so a site can be
upgraded before the other **(proposed)**. Changes to the peer API MUST be additive within a release line.

P-4.2 Times are UTC ISO-8601 with `Z` (for example `2026-11-30T09:15:02Z`). Stored as UTC `DateTime`
("Data model (sketch)"). Ages ("8 seconds ago") are computed by the caller from its own receive time
(P-13.2), never from the peer's clock alone.

P-4.3 Ids: meeting ids are the BBB `meetingID` GUID ("Data model (sketch)"), written as the canonical
36-character lowercase form. User ids are AD object GUIDs in the same form.

P-4.4 Errors use RFC 7807 problem details with an extra `code` **(proposed)**:

| HTTP | `code` | Meaning |
| --- | --- | --- |
| 400 | `invalid-request` | Validation failed; `errors` lists fields |
| 403 | `user-not-allowed` | Acting user unknown or disabled in AD |
| 403 | `not-owner` / `not-admin` / `not-organiser` | Role check failed |
| 403 | `password-required` | Join by a non-owner without a password attempt |
| 403 | `wrong-password` | Room password attempt wrong |
| 404 | `meeting-not-found` | No room with that id at this site (never existed or already ended) |
| 409 | `not-accepting` | This site is not taking new meetings |
| 409 | `site-full` | This site is at or over its load threshold |
| 409 | `last-owner` | The change would leave no owner |
| 409 | `meeting-exists` | Create with a `meetingId` already used at this site |
| 413 | `too-large` | Presentation over the limit |
| 429 | `too-many-attempts` | Room password rate limit; `Retry-After` header set |
| 502 | `bbb-failed` | BBB answered with an error |
| 503 | `bbb-unavailable` | This site's BBB does not answer |
| 503 | `directory-unavailable` | AD cannot be reached |

P-4.5 Timeouts at the caller **(proposed)**: connect 3 s; status and Live now pull 5 s total; create 45 s
(includes the presentation upload and BBB create); every other call 10 s. A timeout is a peer-call failure
(P-20.3).

P-4.6 Retries: reads MAY be retried on the next poll cycle only. Mutating calls MUST NOT be retried
automatically, except create, which is safe to retry with the same `meetingId` (P-8.5).

P-4.7 Every request carries `Meet-Request-Id` (a new GUID) **(proposed)**; both sides log it, so a failed
call can be traced across sites.

P-4.8 Request size: 1 MB for JSON calls; for create, the presentation limit (30 MB) plus 1 MB **(proposed)**.

---

## P-5 Endpoint catalogue

All paths are on `https://webapp-<host>.bbb.internal`. "Audit" names the event the host writes (P-20);
"none" means the call is not audit-logged.

| # | Method and path | Acting user | Host checks | Audit at host |
| --- | --- | --- | --- | --- |
| P-6 | `GET /internal/site-status` | none | peer certificate only | none |
| P-7 | `GET /internal/meetings?live=true` | none | peer certificate only | none |
| P-8 | `POST /internal/meetings` | organiser | in organiser group; site accepting and not full | Meeting started |
| P-9 | `POST /internal/meetings/{id}/join-links` | the joining user | owner, or room password (rate-limited) | none (Q-9) |
| P-10.1 | `PUT /internal/meetings/{id}/owners` | an owner | is owner; at least one owner remains | Owners added / removed |
| P-10.2 | `PUT /internal/meetings/{id}/password` | an owner | is owner | Room password changed |
| P-10.3 | `POST /internal/meetings/{id}/end` | an owner or admin | is owner or admin | Meeting ended (by owner / by admin) |
| P-10.4 | `GET /internal/meetings/{id}/participants` | an owner or admin | is owner or admin | none |
| P-11.1 | `PUT /internal/site-status/accepting-meetings` | an admin | is admin | New meetings stopped / resumed |
| P-11.2 | `GET /internal/setup` | an admin | is admin | none |
| P-11.3 | `GET /internal/audit` | an admin | is admin | none |

---

## P-6 `GET /internal/site-status`

Source: "Peer API (sketch)" (JSON example), "Routing and status sharing".

Response 200, built from the host's in-memory local monitor snapshot (P-12); this call never calls BBB:

```json
{
  "site": "y",
  "bbbHealthy": true,
  "acceptingMeetings": true,
  "meetings": 6,
  "participants": 84,
  "videoStreams": 23,
  "cpuPercent": 55,
  "memoryPercent": 48,
  "checkedAtUtc": "2026-11-30T09:15:02Z"
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `site` | string | Host site id. The caller MUST check it equals the peer it called |
| `bbbHealthy` | bool | The last local monitor check (P-11) got a valid answer from the BBB API |
| `acceptingMeetings` | bool | The admin setting (P-15). Independent of health |
| `meetings` | int | Running BBB meetings at this site (from getMeetings) |
| `participants` | int | People in those meetings |
| `videoStreams` | int | Video streams in those meetings |
| `cpuPercent` | int 0–100 | Whole-VM CPU (P-11.3) |
| `memoryPercent` | int 0–100 | Whole-VM memory in use, `100 × (1 − MemAvailable / MemTotal)` |
| `checkedAtUtc` | time | When the local monitor last completed a check, successful or not |

Site-level numbers only, no meeting details. No load level is sent: the caller derives it (P-14) from
these numbers and the configured thresholds for that site.

---

## P-7 `GET /internal/meetings?live=true`

Source: "Peer API (sketch)", "Live now", "Live meetings per organiser", flow 1 step 4.

Response 200:

```json
{
  "site": "x",
  "meetings": [
    {
      "meetingId": "3f2c1a9e-7d4b-4c55-9a51-0f6f3a3b2c11",
      "name": "Cross-site training",
      "hostSite": "x",
      "creator": { "id": "…guid…", "displayName": "R. Okafor" },
      "owners": [
        { "id": "…guid…", "displayName": "R. Okafor" },
        { "id": "…guid…", "displayName": "Sam Lee" }
      ],
      "startedAtUtc": "2026-11-30T08:45:10Z",
      "participants": 31
    }
  ]
}
```

P-7.1 Lists every room at the host whose meeting the latest successful getMeetings saw running. It MUST NOT
list a room that getMeetings has not confirmed (P-19.4). It MUST NOT include password hashes, settings,
presentation details or join links.

P-7.2 Owners and creator are AD object GUIDs plus display names **(proposed; the doc allows GUIDs or
usernames)**. The caller uses them to: show the OWNER ribbon and Manage button, skip the password dialog
for owners, search by owner name, and count the creator's live meetings for the cap.

P-7.3 The caller pulls this with the status (P-13.1) and caches it. Rendering Live now, search and the cap
check MUST read the cache, never call the peer ("Live now": "searching and updates don't cause extra peer
calls").

---

## P-8 `POST /internal/meetings` (create a room and start its meeting)

Source: flow 2 ("When the meeting goes to the other site"), "Peer API (sketch)", "BBB API client",
"Presentation (optional)" in flow 2.

P-8.1 Request: `multipart/form-data` **(proposed encoding; the doc says the file is "sent with the
request")**:
- part `meeting` (`application/json`):

| Field | Type | Notes |
| --- | --- | --- |
| `meetingId` | GUID | New random GUID made by the caller **(proposed; makes retries safe, P-8.5)** |
| `name` | string | Meeting name, validated as for a local create |
| `ownerIds` | GUID[] | Other owners. The acting user (organiser) is always an owner and need not be listed |
| `roomPasswordHash` | string | Hash made by the caller in the shared hash format (owned by the rooms/storage PRP). The plain room password never crosses sites on create |
| `settings.muteOnJoin` | bool | |
| `settings.waitingRoom` | bool | |
| `presentationName` | string? | Original file name, when a file is attached |

- part `presentation` (optional): one file, at most 30 MB, PDF, Office (docx, pptx, xlsx, odt, odp, ods)
  or image (png, jpg). The host re-validates type and size.

P-8.2 Host checks, in order: acting user in the organiser group (403 `not-organiser`); request valid (400);
`acceptingMeetings` is true (409 `not-accepting`); local BBB healthy (503 `bbb-unavailable`); the site is
under its load threshold by its own latest local monitor numbers (409 `site-full`); `meetingId` unused
(409 `meeting-exists`, unless P-8.5 applies). The host does not enforce the per-organiser cap; the
organiser's home web app does (P-17.5).

P-8.3 Host action: save the room (creator = acting user, owners = acting user + `ownerIds`), store the
presentation, and create the BBB meeting exactly as for a local create (flow 2 step 3; "BBB API client"):
`meetingID = meetingId`, `record=false`, `allowStartStopRecording=false`, the room settings,
`meetingExpireWhenLastUserLeftInMinutes=1`, `meetingExpireIfNoUserJoinedInMinutes=5`,
`logoutURL=https://meet.bbb.internal/`, `meetingEndedURL` pointing at itself with the room's single-use
token, `meta_bbb-origin=Meet` plus site and room name, and `preUploadedPresentation` when a file is present.
If BBB create fails, the host MUST delete the room and file and answer 502 `bbb-failed`.

P-8.4 Response 201:

| Field | Type | Notes |
| --- | --- | --- |
| `meetingId` | GUID | |
| `hostSite` | string | |
| `name` | string | |
| `owners` | `{id, displayName}[]` | For the "Your meeting is ready" dialog |
| `joinUrl` | string | Signed moderator join link for the acting user on `https://<host>.bbb.internal/…` |

P-8.5 **Idempotent retry (proposed).** A second create with the same `meetingId`, by the same acting user,
for a room that is still running returns 201 with the same body (new join link) and creates nothing.

P-8.6 **Abandoned create (proposed).** If the caller gives up on a create (timeout, connection lost) and
then uses another site, it MUST send `POST /internal/meetings/{meetingId}/end` to the first site as the
same organiser, once, best effort. A 404 there is success. Any meeting that still slips through ends by
itself after 5 minutes (`meetingExpireIfNoUserJoinedInMinutes=5`) and its room is deleted by the callback
or by getMeetings.

---

## P-9 `POST /internal/meetings/{id}/join-links`

Source: flow 4 steps C ("Ask the hosting site"), flow 3, "Trust between the web apps".

P-9.1 Request body: `{ "roomPasswordAttempt": "…" }` or `{}`. The caller sends an attempt only when its
cached owners list says the user is not an owner. The attempt is never logged by either side.

P-9.2 Host decision, in order:
1. Room exists here (404 `meeting-not-found`).
2. Acting user exists and is enabled in AD (403 `user-not-allowed`).
3. If the user is an owner by the host's own rows: role moderator; ignore any attempt.
4. Otherwise: rate limit per (user, room) (429 `too-many-attempts` with `Retry-After`); no attempt → 403
   `password-required`; wrong → 403 `wrong-password` (counts towards the limit); right → role viewer.
5. Meeting still running in BBB (getMeetingInfo) (404 `meeting-not-found` if it has ended; the host then
   deletes the room as in the end-of-meeting path).
6. Sign the join URL with the host's BBB secret: `fullName` from the host's AD lookup, `userID` = AD object
   GUID **(proposed)**, `role`, `guest=true` for non-owners when the waiting room is on, plus the join
   parameters owned by the BBB client PRP.

P-9.3 Response 200: `{ "joinUrl": "https://x.bbb.internal/bigbluebutton/api/join?…", "role": "moderator" | "viewer" }`.

P-9.4 The caller MUST redirect the browser to `joinUrl` in the same tab at once, MUST NOT store it and MUST
NOT log it (it is a bearer link).

P-9.5 Owner cache disagreements: if the caller skipped the password (cached owner) but the host answers
`password-required`, the caller MUST show the password dialog over Live now. If the caller asked for a
password but the host sees an owner, the host's moderator answer stands.

P-9.6 Default rate limit **(proposed)**: 5 wrong attempts per user and room within 10 minutes, then
locked for 5 minutes. The canvas text (`RoomsSiteDown`, `Main`) is "After several wrong tries you'll have
to wait a few minutes".

---

## P-10 Managing a live meeting at the other site

Source: "Managing a live meeting", "Peer API (sketch)".

P-10.1 `PUT /internal/meetings/{id}/owners` — body `{ "ownerIds": [GUID, …] }` (the full new list).
Host: acting user is an owner (403 `not-owner`); every id resolves to an AD user (400); list not empty
(409 `last-owner`). Saves, audits one event per added or removed owner, answers 200 `{ "owners":
[{id, displayName}] }`. An owner removed while in the meeting keeps their BBB role until they rejoin.

P-10.2 `PUT /internal/meetings/{id}/password` — body `{ "newPassword": "…" }`. Host: acting user is an
owner; validates as for create; stores the new hash; audits "room password changed" (never the password);
answers 204. People already in the meeting stay in.

P-10.3 `POST /internal/meetings/{id}/end` — body `{}`. Host: acting user is an owner or an admin (403
otherwise); calls BBB `end`; deletes the room and its file; audits "meeting ended" with "by owner" or "by
admin"; answers 204. 404 `meeting-not-found` means it already ended, and callers treat it as success.

P-10.4 `GET /internal/meetings/{id}/participants` — host: acting user is an owner or an admin; calls
getMeetingInfo. Response 200:

```json
{
  "meetingId": "…",
  "participants": [ { "fullName": "Priya Nair", "role": "moderator" }, { "fullName": "J. Park", "role": "viewer" } ],
  "startedSettings": { "muteOnJoin": true, "waitingRoom": false }
}
```

No site of origin is returned (BBB doesn't know it). The Manage meeting page polls this every ~15 s
**(proposed)**, only while it is open.

---

## P-11 Admin calls

Source: "Admin page", "Peer API (sketch)", canvas `Admin`, `AdminSetup`, `AdminAudit`.

P-11.1 `PUT /internal/site-status/accepting-meetings` — body `{ "acceptingMeetings": false }`. Host: acting
user is an admin; saves the setting durably (survives restart); audits "new meetings stopped" or "new
meetings resumed"; answers 200 `{ "acceptingMeetings": false }`. Setting the current value again is a
no-op that answers 200 and does not audit **(proposed)**. Running meetings are not affected. The next
`site-status` reflects it.

P-11.2 `GET /internal/setup` — host: acting user is an admin. Response 200 **(proposed shape)**:

| Field | Notes |
| --- | --- |
| `site`, `address` | `"x"`, `"x.bbb.internal"` |
| `webAppVersion`, `bbbVersion` | For example `1.4.0`, `3.0.39` |
| `certificates[]` | `{ "kind": "peer-client" \| "peer-server" \| "https", "name", "expiresAtUtc" }`. The Setup tab shows the earliest "peer" and earliest "https" expiry and flags any within 30 days |
| `limits` | `liveMeetingsPerOrganiser`, `endAfterLastLeftMinutes`, `endIfNoneJoinedMinutes`, `presentationMaxBytes` |
| `loadLevels` | P-13 values |
| `timers` | `localMonitorSeconds`, `peerPullSeconds`, `staleAfterSeconds` |
| `groups` | `admins`, `organisers` (AD group names) |

No secrets, keys or passwords.

P-11.3 `GET /internal/audit` — host: acting user is an admin. Query: `fromUtc`, `toUtc`, `eventType`
(optional), `user` (optional, id or text), `meeting` (optional, id or text), `limit` (1–500),
`before` (opaque cursor, optional). Response 200: `{ "items": [ { "id", "timeUtc", "site", "user",
"action", "meeting", "details" } ], "nextCursor": "…" | null, "total": n }`, newest first. Keyset paging
**(proposed; the doc says "a page")** lets the caller merge both sites' streams newest first and page the
merged list; CSV export pulls pages until `nextCursor` is null. If the peer fails, the Audit log shows only
the caller's own events and says the other site could not be reached ("Admin page").

---

## P-12 Local monitor (~10 s)

Source: "Routing and status sharing" → "Local monitor, every ~10 s".

P-12.1 Every 10 s (configurable) each web app:
1. Calls its own BBB API (`getMeetings`, signed with its secret, at `https://<site>.bbb.internal/bigbluebutton/api/`).
   A valid answer sets `bbbHealthy = true`; a timeout (5 s, **proposed**), transport error or BBB error
   sets it false.
2. From getMeetings: counts meetings, participants and video streams; reconciles rooms (P-19.4).
3. Reads `/proc/stat` twice about 1 s apart: CPU % = Δbusy / Δtotal. Reads `/proc/meminfo`: memory % from
   `MemAvailable` and `MemTotal`. These show the whole VM. .NET `Process` APIs MUST NOT be used.
4. Sets `checkedAtUtc`.

P-12.2 Results live in memory (a singleton snapshot). Only real changes go to the database. A failing
check MUST be logged once per transition (healthy → unhealthy and back), not every 10 s.

P-12.3 The local site's status for its own UI and router is this snapshot. The local site is unavailable
when `bbbHealthy` is false or the snapshot is older than the stale limit (P-13.2).

---

## P-13 Peer pull (~15 s) and staleness (~45 s)

Source: "Routing and status sharing" → "Peer sharing, every ~15 s"; canvas `Admin`, `AdminSiteDown`.

P-13.1 Every 15 s (configurable) each web app pulls `GET /internal/site-status` and then
`GET /internal/meetings?live=true` from each peer and caches both with the caller's receive time.

P-13.2 A peer's status is **fresh** when the last successful pull is at most 45 s old (configurable) by
the caller's clock **and** that pull's `checkedAtUtc` was at most 45 s older than its receive time
(catches a stuck monitor at the peer; both clocks are on NTP). Otherwise the peer is **stale**, which
means **unavailable**.

P-13.3 While stale, the caller keeps the last status only to show "Last seen at …" (canvas
`AdminSiteDown`: "No status from web app X for 2 minutes. Last seen at 09:14:02."). It MUST NOT route to
the peer or list the peer's meetings.

P-13.4 A failed pull keeps the previous cache until it goes stale. A failed pull is logged; it is
audit-logged only on the available → unavailable and unavailable → available transitions (P-20.3).

P-13.5 Pulls run on a background service, never on a page request. Pages read the cache.

---

## P-14 Site state, load threshold and levels

Source: "Choosing a site for a new meeting" (the two paragraphs under it), canvas `AdminSetup` ("Load
levels"), `NewRoom`, `SiteChoiceA/B/C`.

P-14.1 Default thresholds (the canvas Setup values; sizing is still open, Q-5):

| Setting | Default |
| --- | --- |
| Full at participants | 120 |
| Full at video streams | 40 |
| Full at CPU | 85 % |
| Full at memory | 85 % |
| Busy from | 60 % of full |

P-14.2 Load ratio `L = max(participants / FullAtParticipants, videoStreams / FullAtVideoStreams)`.
A site is **over the threshold** when `L ≥ 1`, or CPU ≥ FullAtCpu, or memory ≥ FullAtMemory (CPU and
memory are a safety cap).

P-14.3 Site state, first match wins:

| State | Condition | Label (Host on / load strip / Admin) |
| --- | --- | --- |
| Unavailable | Stale (P-13.2), or `bbbHealthy` false | "unavailable" |
| Not taking new meetings | `acceptingMeetings` false | "not taking new meetings" |
| Full | Over the threshold | "full" |
| Busy | `L ≥ BusyFrom` | "busy" |
| Light | otherwise | "light" |

P-14.4 New meeting shows the level and the number of people, never raw percentages. A site that is
Unavailable, Not taking new meetings or Full is shown disabled in Host on (for example "Site Y · full")
and can't be picked. The levels can be up to ~15 s old; the create call decides (P-16.4).

P-14.5 Thresholds are configuration, identical on both web apps for v1 **(proposed)**, and each site's
level is computed by whichever web app displays it.

---

## P-15 acceptingMeetings

Source: "Admin page" (Stop new meetings), canvas `Admin`.

P-15.1 Each site stores `acceptingMeetings` (default true) durably. An admin at either site can change it
for either site, after a confirmation; for the other site the change goes through P-11.1.

P-15.2 When false: running meetings carry on and can be joined and managed; Automatic skips the site; Host
on shows it disabled as "not taking new meetings"; the host refuses creates (409 `not-accepting`).

P-15.3 If every other site is already not accepting (or unavailable), the stop confirmation MUST warn
that nobody will be able to start a meeting (canvas: "Site {other} isn't taking new meetings either, so
nobody will be able to start one").

---

## P-16 Routing a new meeting

Source: "Choosing a site for a new meeting", flow 2 step 2, canvas `NewRoom` (start dialog states).

P-16.1 **Eligible** site: state Light or Busy (P-14.3), that is available, accepting meetings and not full.

P-16.2 **Picked site** (Host on = a site): if eligible, ask it to create. If it is not eligible at submit,
or its create answers `site-full`, `not-accepting`, `bbb-unavailable` or fails (timeout, 5xx), do **not**
switch silently: return *AskSwitch(other)* if another site is eligible, else *NoSite*.

P-16.3 **Automatic**:
1. If the organiser's home site (the site whose web app they are signed in to) is eligible and under the
   threshold, try it first.
2. Otherwise, and for every next attempt, try eligible sites in order of lowest load ratio `L`
   (ties: home site first).
3. If a create fails (any 409 above, 5xx, timeout), try the next eligible site. Each site is tried at
   most once per start.
4. If no site is eligible, or all attempts failed: *NoSite* (none eligible) or *Failed* (attempts made,
   none succeeded). Nothing is created; the form keeps what was entered.

Note: the doc's "pick the least-loaded site that is healthy and accepting meetings" does not exclude a
full site; the canvas excludes full sites everywhere. This file follows the canvas (Q-1).

P-16.4 The create call's result decides, not the shared status ("The call's result decides").

P-16.5 Outcomes and the start dialog (canvas `NewRoom`):

| Outcome | Dialog |
| --- | --- |
| *Ready(site, joinUrl)* | "Your meeting is ready": name, site, owners, password set; "Join meeting" (same tab) and "Back to Live now" |
| *AskSwitch(other)* | "Site Y is now full. Start on site X instead?" with "Start on site X" and "Cancel". Accepting re-runs P-16.2 with the other site picked (no further silent switch) |
| *NoSite* | "No site can take it right now", with the reason per site (full / unavailable / not taking new meetings). Nothing created; details kept |
| *Failed* | "Couldn't start the meeting": neither site could start it just now; nothing created; details kept; "Try again" |

The progress steps shown while starting ("Site chosen", "Starting on site …'s server", "Opening the
meeting") are driven by the caller's own stages; a remote create is one call, so its inner steps are not
reported separately.

P-16.6 A local create (home site chosen) uses the same eligibility checks as P-8.2 inside the web app;
only the transport differs. Router logic MUST be a pure function of (choice, home site, site snapshots,
thresholds) plus an attempt loop, so it can be unit-tested without HTTP.

---

## P-17 Cross-site create and join (summary)

Source: flow 2 ("When the meeting goes to the other site"), flow 4, "Where room data lives".

P-17.1 The room lives only at the site hosting its meeting. The caller stores nothing about a remote room
except what is in its Live now cache.

P-17.2 Cross-site create: router picks the peer → caller sends P-8 with the password hash, settings and
file → host saves the room, creates the BBB meeting and returns the moderator join link → caller redirects
the organiser to `https://<host>.bbb.internal/…` in the same tab (on "Join meeting").

P-17.3 Cross-site join: user clicks Join on a card whose `hostSite` is the peer → caller decides from the
cached owners whether to show the password dialog → P-9 → caller redirects. The browser then reaches the
host's BBB through its own HAProxy (SNI pass-through) and its own coturn (forced relay); the web apps play
no part in that.

P-17.4 Manage meeting, End and Change password for a remote room use P-10; Admin Stop/Resume, Setup and
Audit for the other site use P-11.

P-17.5 The per-organiser cap (2, configuration) is checked by the organiser's home web app before routing:
its own rooms by creator plus the cached peer feed by creator ("Live meetings per organiser"). Starts by
one user are serialised in the home web app **(proposed)**, so two quick clicks can't both pass.

---

## P-18 Configuration (proposed shape)

`contracts.md` owns the option class names; these are the values every implementation needs.

```jsonc
"Meet": {
  "Site": { "Id": "y", "DisplayName": "Site Y", "BbbBaseUrl": "https://y.bbb.internal" },
  "Peers": [
    { "Id": "x", "DisplayName": "Site X",
      "BaseUrl": "https://webapp-x.bbb.internal",
      "ClientCertificateName": "webapp-x.bbb.internal" }
  ],
  "PeerTls": {
    "TrustAnchorPath": "/run/secrets/…",            // System O internal CA certificate(s)
    "ServerCertificatePath": "/run/secrets/…",      // webapp-y server cert + key
    "ClientCertificatePath": "/run/secrets/…",      // webapp-y client cert + key
    "PeerListenerUrl": "https://127.0.0.1:5001"
  },
  "Status": { "LocalMonitorSeconds": 10, "PeerPullSeconds": 15, "StaleAfterSeconds": 45 },
  "LoadLevels": { "FullAtParticipants": 120, "FullAtVideoStreams": 40,
                  "FullAtCpuPercent": 85, "FullAtMemoryPercent": 85, "BusyFromPercent": 60 }
}
```

Validate at start (fail fast with a clear message): site id not in `Peers`, unique peer ids, `https` base
URLs, files readable, `StaleAfterSeconds ≥ 2 × PeerPullSeconds`, thresholds positive, `BusyFromPercent`
between 1 and 99.

---

## P-19 When a site is down (flow 6)

Source: flow 6 "When a site is down", "Where room data lives", canvas `RoomsSiteDown`, `AdminSiteDown`.

P-19.1 Cases, seen from the healthy site's web app:

| Case | What the healthy site sees | Behaviour |
| --- | --- | --- |
| Whole VM X down | Peer pulls fail → stale after 45 s | Site X Unavailable. Live now lists only local meetings, with the banner "Site X is unavailable. Meetings that were running there have ended. To carry on, start a new meeting; it will run on site Y. People at site X can't reach Meet until their site is back." Router uses only site Y. Admin card "Unavailable · No status from web app X for N. Last seen at T"; Live meetings table notes "Only site Y's meetings are listed while site X is unavailable" |
| Only BBB X down, VM X up | Pulls succeed with `bbbHealthy: false` | Site X Unavailable for new meetings; its meetings are not listed (Q-6). X users still sign in at web app X, which routes their new meetings to Y |
| Link or peer certificate broken, both sites up | Pulls fail → stale | Each site shows and starts only its own meetings (canvas `AdminSetup` note). Cross-site joins would fail anyway, since pass-through uses the same link |
| Both sites unavailable for new meetings | Every site ineligible | *NoSite* in the start dialog |

P-19.2 At the site whose BBB is down, its own web app shows itself Unavailable, routes new meetings to the
peer and refuses joins to its own rooms with 503 `bbb-unavailable` (and the user-side message "This
meeting's server isn't available right now").

P-19.3 Recovery needs no manual step: the first fresh status makes the site available again, and its
meetings reappear in Live now if they are confirmed running.

P-19.4 **Rooms while BBB is unreachable (proposed).** A room is deleted only when the end-of-meeting
callback arrives, an end call succeeds, or a *successful* getMeetings no longer lists its meeting. A failed
getMeetings deletes nothing. When BBB or the VM comes back, the first successful getMeetings deletes every
room whose meeting is gone, so stale rooms never reappear (P-7.1 hides them until then).

P-19.5 A site does not hand over or recreate meetings from a failed site. Organisers start new meetings.

---

## P-20 Audit of peer activity

Source: "Admin page" (Audit log), "Data model (sketch)" (AuditLog), canvas `AdminAudit` ("Peer call
failed").

P-20.1 Each mutating event is audit-logged **once, at the host** (the site that holds the room or the
setting), with the acting user, the site, and `details` including "via site X" when it arrived over the
peer API **(proposed)**. The caller does not log a second copy.

P-20.2 Events: meeting started; meeting ended (by owner / by admin / by BBB); owner added; owner removed;
room password changed; new meetings stopped; new meetings resumed. Never a password, hash or join link.

P-20.3 "Peer call failed" is logged **at the caller**: once per failed user-initiated call (create, join,
owners, password, end, accepting-meetings, participants, setup, audit) with the call name, the peer and
the error code or reason; and once per availability transition of a peer (P-13.4), not per failed poll.

P-20.4 Read calls (site-status, meetings, participants, setup, audit) are not audited.

---

## P-21 Tests the implementing PRPs MUST include

- Router (pure): every row of P-14.3 × {Automatic, picked home, picked other} × create results
  {success, `site-full`, `not-accepting`, `bbb-unavailable`, timeout}; home-first; least-loaded order and
  tie-break; *AskSwitch*, *NoSite*, *Failed*.
- Levels: boundaries at exactly 60 % and 100 % of each threshold, CPU and memory at 85 %.
- Staleness: 44 s fresh, 46 s stale; stuck `checkedAtUtc`; recovery.
- Mutual TLS (integration, test certificates from a throwaway CA): no client cert, wrong CA, wrong SAN, own
  site's cert, expired cert → handshake refused; correct cert → 200; `/internal/*` on the user listener →
  404.
- Each endpoint: happy path, each 4xx in P-4.4 it can return, and that the host ignores any role the caller
  might claim.
- Join: owner skip, wrong password, rate limit and `Retry-After`, ended meeting, cache disagreement (P-9.5).
- Create: idempotent retry (P-8.5), abandoned create cleanup (P-8.6), BBB create failure removes the room.
- Rooms reconcile: failed getMeetings deletes nothing; successful getMeetings without the meeting deletes it.
- Audit: one event per change at the host; peer-failure transitions logged once.

---

## External dependencies

Outside these PRPs, owned as in the design doc's Checklist tab. Implementers depend on them; they do not
do them.

| Dependency | Owner (checklist) |
| --- | --- |
| Issue peer client certificates for web app X and web app Y | security |
| Issue server certificates for `webapp-x.bbb.internal` and `webapp-y.bbb.internal` (with x, y, meet) | security |
| Certificate renewal procedure (peer certificates expire → sites stop seeing each other) | security |
| Lab CA with its root on every lab machine (for lab peer certificates) | infra |
| DNS views with `webapp-x` → VM X and `webapp-y` → VM Y at every site | network (lab: infra) |
| FW X and FW Y: VM X ↔ VM Y on TCP 443 both ways; exempt from TLS inspection | network (lab router VM: infra) |
| Both VMs on internal NTP (staleness compares clocks, P-13.2) | network / infra |
| AD groups that map to admin and organiser; read-only service account | you |
| Sizing figures that set the load thresholds | you (client) |

---

## Open questions

Each has a default. Implement the default; change it only when the owner decides otherwise, and record
the decision here.

| # | Question | Default |
| --- | --- | --- |
| Q-1 | On Automatic, may a full site take a meeting when no site is under the threshold? The doc says "least-loaded site that is healthy and accepting"; the canvas skips full sites | Skip full sites; *NoSite* if none is eligible (P-16) |
| Q-2 | Where is mutual TLS terminated: in the web app (HAProxy passes `webapp-*` through) or in HAProxy (verifies the client cert and forwards it in a header)? | Pass-through to a Kestrel peer listener on `127.0.0.1:5001`; the web app checks the certificate (P-1.4, P-2.4) |
| Q-3 | Revocation checking for peer certificates (the air gap has no online CRL/OCSP unless System O publishes one locally) | No revocation check; trust only the configured CA and peer certificate name; a compromised certificate is handled by replacing the CA trust or the name in config |
| Q-4 | Which CA issues the peer server and client certificates: System O's existing CA or the name-constrained BBB Web CA? | System O's existing internal CA ("Establishing server certificates" step 1); `TrustAnchorPath` holds whichever is chosen |
| Q-5 | Load threshold values (sizing is an open question in the Architecture tab) | 120 people or 40 video streams; CPU or memory 85 %; Busy from 60 % (canvas `AdminSetup`) |
| Q-6 | Should Live now list meetings of a site whose web app is up but whose BBB is down? | No: they can't be joined; hide them until BBB answers again |
| Q-7 | Should CPU be smoothed (for example averaged over the last 3 checks) before the CPU cap applies? | No smoothing in v1: latest sample |
| Q-8 | Owner identity in the feed: AD object GUID or username? | Object GUID plus display name |
| Q-9 | Are joins and failed room-password tries audit-logged? (Not in the doc's audit list) | Not audited; failed tries are rate-limited and written to the structured log without the attempt |
| Q-10 | Room password rate-limit values | 5 wrong tries per user and room in 10 min, then 5 min locked |
| Q-11 | Cap counting when the peer feed is stale | Count local rooms only; accept that a stale peer may hide one meeting |
| Q-12 | Live now refresh: poll every ~15 s or push from the web app? | Poll the own web app every ~15 s (it reads the cache) |
| Q-13 | Peer call timeouts | Connect 3 s; status/feed 5 s; create 45 s; others 10 s |
| Q-14 | Audit paging across sites ("a page") | Keyset cursor per site, merged newest first by the caller (P-11.3) |
| Q-15 | Different load thresholds per site (if the two VMs are sized differently) | Same values for every site in v1; add per-site values later if sizing differs |
| Q-16 | Peer certificate reload without restart | Reload on restart only |
