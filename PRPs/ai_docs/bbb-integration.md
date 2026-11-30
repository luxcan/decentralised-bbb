# BBB integration — normative

Everything Meet does when it talks to BigBlueButton 3.0 (bigbluebutton/docker, branch `v3.0.39`): the API
client, the exact `create` and `join` parameters, the end-of-meeting callback, the `getMeetings` backstop,
presentation hand-over, BBB's limits and the lab tests still open.

Sources (design doc `docs/architecture.html`, Web App tab unless noted): "BBB API client"; "Meeting screen
(BBB client)" with its "Limits" and "To decide"; "User flows" 2 (Start a new meeting), 3 (Join at your own
site), 4 (Join at the other site), 5 (Leave or end a meeting); "Data model (sketch)"; "Routing and status
sharing" ("Local monitor, every ~10 s"); "Peer API (sketch)"; "Trust between the web apps"; "Managing a
live meeting"; "Web app questions". Architecture tab: "Inside each VM", "Offline software bundle".
Also `docs/greenlight-comparison.md` (rows "Meeting" and "Rooms – Presentation pre-upload").

Words: "MUST", "MUST NOT", "SHOULD" are normative. Rule ids `B-n` are cited by PRPs and tests. A detail the
design doc does not settle is marked **(proposed)**; it is the default until the matching Open question
(section 12) is closed. Type and namespace names here are **(proposed)**; `PRPs/ai_docs/contracts.md` is the
authority for names and owners, and wins where it differs.

## 1. Scope and boundaries

| In scope (this document) | Out of scope (owned elsewhere) |
| --- | --- |
| Signing and sending BBB API calls; parsing replies | Router and load levels ("Choosing a site for a new meeting") |
| The parameter set for `create` and `join` | Peer API transport and mTLS ("Trust between the web apps") |
| End-of-meeting callback endpoint and its token | Room password hashing and rate limiting |
| `getMeetings` reconciliation of ended meetings (the backstop) | Status sharing, CPU/RAM reading (uses `getMeetings` counts from here) |
| Presentation validation, temporary storage, signed fetch URL | New meeting, Live now, Manage meeting and Admin pages |
| BBB-side lab tests | bbb-docker `.env`, HAProxy, coturn configuration (only the settings this client depends on are listed, section 10) |

## 2. Product rules this document must honour

These come from the agreed product rules and the design doc; nothing below may contradict them.

1. Rooms are one-off. A room exists only while its meeting runs and is deleted when it ends (callback,
   with `getMeetings` as backstop). There are no room links. ("Rooms")
2. Owners (one or more, all equal) join as `MODERATOR` without the room password. Everyone else enters the
   room password and joins as `VIEWER`. ("Meeting screen (BBB client)", row Roles)
3. Recording is never on: every `create` sends `record=false` and `allowStartStopRecording=false`.
   ("Features for the first version", row Never)
4. Mute on join and the waiting room are set at create and then changed only inside BBB. Manage meeting shows
   the values the meeting started with. ("Managing a live meeting")
5. Join opens BBB in the same tab; leaving returns to `https://meet.bbb.internal/` (Live now).
6. Each web app holds only its own site's BBB secret and talks only to its own BBB server. A meeting at the
   other site is created, joined, inspected and ended by that site's web app through the peer API.
   ("Trust between the web apps")

## 3. Rules

### Client and transport

- **B-1 Local BBB only.** The client calls only its own site's BBB, at `Bbb:ApiBaseUrl`, e.g.
  `https://x.bbb.internal/bigbluebutton/api/` at site X ("BBB API client"). It never calls the other site's
  BBB; cross-site work goes through the peer API.
- **B-2 Allowed calls.** The client implements exactly `create`, `join` (URL building only), `end`,
  `getMeetings` and `getMeetingInfo`. It MUST NOT implement or send any recording call (`getRecordings`,
  `publishRecordings`, `deleteRecordings`, `updateRecordings`, `getRecordingTextTracks`,
  `putRecordingTextTrack`) or any other API call. A unit test asserts the set of call names the client can
  emit equals this list.
- **B-3 Secret handling.** The shared secret is read from a Docker secret file (the same value as bbb-docker's
  `SHARED_SECRET` in `.env`) into `BbbOptions.SharedSecret`. It MUST NOT be logged, sent over the peer API,
  returned by `/internal/setup`, or written to the database. Startup fails if it is empty.
- **B-4 HTTP.** Calls use a named `HttpClient` from `IHttpClientFactory` with a request timeout of
  `Bbb:RequestTimeout` (default 10 s, **proposed**). TLS is validated against the internal CA; certificate
  errors are never ignored. The web app container resolves `x.bbb.internal` / `y.bbb.internal` through the
  site DNS view, which points at its own VM, where HAProxy terminates TLS for its own BBB name ("Inside each
  VM").
- **B-5 Replies.** Every reply is XML with `<returncode>SUCCESS|FAILED</returncode>` and, on failure,
  `<messageKey>` and `<message>`. The client maps them to typed results (section 6). A transport error,
  timeout, non-2xx status or unparsable body is `BbbUnavailable`; `FAILED` is `BbbApiError(messageKey)`.
  The client never throws for `FAILED`; it throws only for programming errors (invalid arguments).
- **B-6 Logging.** Log the call name, meeting ID, outcome, `messageKey` and duration. MUST NOT log full URLs,
  query strings, checksums, join links, callback tokens or presentation tokens.

### Checksum signing

- **B-7 Algorithm.** `checksum = hex(H(callName + queryString + sharedSecret))`, lower-case hex, where
  `queryString` is the exact encoded query string sent, without the leading `?` and without the `checksum`
  parameter; `checksum` is appended last. `H` is SHA-256 by default (**proposed**; `Bbb:ChecksumAlgorithm`,
  allowed `sha1|sha256|sha384|sha512`, all of which BBB 3.0 accepts by default; lab test L-11).
- **B-8 Encoding.** Values are UTF-8 and percent-encoded per RFC 3986 (unreserved characters
  `A–Z a–z 0–9 - . _ ~` left as is; space as `%20`, never `+`). Parameters keep the order the builder adds
  them. The string that was hashed is byte-for-byte the string sent. A URL-valued parameter
  (`meetingEndedURL`, `logoutURL`, `logo`, `preUploadedPresentation`) is encoded as a value, so its own
  `?`, `&` and `=` become `%3F`, `%26`, `%3D`.
- **B-9 Calls with no parameters** (`getMeetings`) hash `callName + "" + secret` and send `?checksum=…`.
- **B-10 Golden vectors** (made-up secret `lab-secret-not-real`, SHA-256). Unit tests MUST include these:

| Call | Query string hashed | Checksum |
| --- | --- | --- |
| `getMeetings` | *(empty)* | `da9b55c86e24d4ec74f4ac590127a8b359e5879a40ad85bee6d2e34948581211` |
| `getMeetingInfo` | `meetingID=7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f` | `f37f4ae136f6c6042e6b30f500b44f971c7285d6665a6bcb56e55fd1729548cc` |
| `create` | `name=Weekly%20sync&meetingID=7f3c2a9e-1b4d-4c8a-9e2f-5a6b7c8d9e0f&record=false` | `fbb72a692f06527e9686fbff3e6d22e92af36b4705822bca720f472ad0ec7474` |

### Meeting identity

- **B-11 meetingID.** Every meeting session gets a new random GUID, lower-case `D` format, used as both
  `Meetings.Id` and BBB's `meetingID`, and stored on the room. A meetingID is never reused across sessions
  ("Data model (sketch)"). `name` is the room name, a display label only.
- **B-12 Create retry (proposed).** On `BbbUnavailable` during `create`, the client MAY retry once with the
  same meetingID and parameters. That is safe because BBB returns the existing meeting for a repeated create of
  the same ID in the same session. It never retries with a new ID silently.

### Create

- **B-13 Create parameters.** Every `create` sends exactly the parameters in section 4.1, no more. Values
  marked "always" are sent even when they equal BBB's default.
- **B-14 Recording off.** `record=false` and `allowStartStopRecording=false` on every create, with no switch to
  change them. `autoStartRecording=false` is also sent **(proposed)**. A unit test fails if any create lacks
  them.
- **B-15 Mute on join is explicit.** `muteOnStart` is always sent as `true` or `false` from the room setting,
  because BBB 3.0 mutes on join by default ("Meeting screen (BBB client)", row Join muted).
- **B-16 Waiting room.** With the room's waiting room on: `guestPolicy=ASK_MODERATOR` on create, and `guest=true`
  on join for every non-owner. With it off: `guestPolicy=ALWAYS_ACCEPT` **(proposed, sent explicitly)** and
  `guest` is not sent. Owners never get `guest=true`.
- **B-17 Create order.** The hosting web app: (1) validates input and the presentation, (2) saves the room
  (with the callback token hash, B-23) and its owners, (3) calls `create`, (4) on `SUCCESS` sets `Started`,
  writes the `Meetings` history row and audits "meeting started", (5) returns. On any failure it deletes
  the room, its owners and the presentation file, audits the failure, and reports "failed" to the start
  dialog. The router, not this client, decides whether to try the other site ("Choosing a site for a new
  meeting").

### Join

- **B-18 Join is a signed URL, not a call.** The hosting web app builds the join URL; the browser follows it
  with a 302 in the same tab. The server never calls `join` itself.
- **B-19 Public host.** Join links MUST use `Bbb:PublicBaseUrl` (`https://x.bbb.internal` or
  `https://y.bbb.internal`), never the internal nginx address `127.0.0.1:48087` ("BBB API client").
- **B-20 Role is decided by the hosting site.** The hosting web app sets `role=MODERATOR` for a current owner
  (by AD object GUID in `RoomOwners`) and `role=VIEWER` for anyone else whose room password check passed. A
  requesting site's view of the owners list never decides the role ("Trust between the web apps"; flow 4).
- **B-21 Meeting must exist.** Before signing a join link, the hosting web app calls `getMeetingInfo`. It
  signs only if the reply is `SUCCESS` and the meeting has not ended (`hasBeenForciblyEnded=false` and
  `endTime=0`). A created meeting nobody has joined yet (`running=false`) still counts as joinable. If the
  meeting is gone, it runs the end handling (B-27) and reports "meeting has ended".
- **B-22 Join parameters.** Exactly those in section 4.2.

### End-of-meeting callback

- **B-23 Token.** On room creation the web app generates a 32-byte random token (base64url), stores only its
  SHA-256 hash in `Rooms.EndCallbackTokenHash`, and sends it once in `meetingEndedURL`. The token is
  single-use and bound to that room ("BBB API client"; "Data model (sketch)").
- **B-24 URL shape (proposed).**
  `{Bbb:CallbackBaseUrl}/bbb/meeting-ended/{meetingId}?token={token}`, default base
  `https://meet.bbb.internal` (Open question OQ-4). BBB calls it with an HTTPS GET when the meeting ends.
- **B-25 Endpoint behaviour.**
  1. Anonymous: no cookie auth, no anti-forgery, not behind the peer API's mTLS.
  2. Accepts `GET` (and `POST`, **proposed**, in case 3.0.39 posts); tolerates extra query parameters BBB
     may append. If BBB appends `meetingID`, it MUST equal the path's `{meetingId}`.
  3. Looks up the room by `{meetingId}`, hashes the token, compares in constant time.
  4. Match: run end handling (B-27) and clear the stored hash, so a replay finds nothing. No match, no room,
     or token already used: do nothing, log a warning without the token.
  5. Always answers `200 OK` with an empty body **(proposed)**, so the response reveals nothing and BBB
     does not retry.
  6. Rate-limited per source address **(proposed)**, 30 requests a minute.
- **B-26 Signature.** BBB 3.0 documents no signature on this callback. Meet relies on its own token. If the lab
  shows 3.0.39 adds one (L-1), Meet MAY verify it in addition, never instead.

### Ending and room deletion

- **B-27 End handling (one routine, idempotent).** Whatever detects the end (callback, backstop, owner's
  "End meeting for everyone", admin End), the hosting web app in one database transaction: sets
  `Meetings.Ended` (UTC), writes an audit event with how it ended (`callback`, `backstop`, `owner`, `admin`),
  deletes `RoomOwners` and the `Rooms` row. After commit it deletes the presentation file; a failure there is
  logged and the file is removed by the startup sweep (B-37). Running it for a room that no longer exists is a
  no-op.
- **B-28 Ending from Meet.** Owner and admin ends call `end?meetingID=…` (no password parameter; lab test
  L-12). On `SUCCESS` or `notFound` the web app runs B-27 at once without waiting for the callback; the late
  callback then finds no room and is ignored. On `BbbUnavailable` the room stays and the caller is told the end
  failed.
- **B-29 Automatic ends.** Every create sends `meetingExpireWhenLastUserLeftInMinutes=1` and
  `meetingExpireIfNoUserJoinedInMinutes=5` (values from `Bbb:ExpireWhenLastUserLeftMinutes` and
  `Bbb:ExpireIfNoUserJoinedMinutes`, shown read-only on Admin › Setup as "end timers"). BBB ends the meeting
  and the callback (or backstop) deletes the room.

### getMeetings backstop

- **B-30 Cadence.** The local monitor calls `getMeetings` every ~10 s ("Local monitor, every ~10 s"). This
  document owns the parsing and reconciliation; the monitor owns the schedule and the health and load figures.
- **B-31 Reconcile.** After a `SUCCESS` reply, for each room at this site that has `Started` set and was started
  more than 30 s ago **(proposed grace)**: if its meetingID is missing from the reply, or present with
  `hasBeenForciblyEnded=true` or a non-zero `endTime`, run B-27 with `backstop`. To avoid acting on one bad
  reply, a room must be missing in two consecutive successful replies **(proposed)**.
- **B-32 BBB unreachable.** If `getMeetings` fails, delete nothing; the site's health goes to the status
  monitor. Reconcile resumes with the next successful reply (OQ-12).
- **B-33 Orphans (proposed).** A BBB meeting with `meta_bbb-origin=Meet` and this site's `meta_bbb-origin-site`
  but no room row, seen in two consecutive replies, is ended with `end` and audited as `orphan-ended`.
  Meetings without Meet's origin metadata are never ended; they still count towards load.
- **B-34 Counts.** From the same reply the client returns, per meeting, `participantCount`, `videoCount`,
  `moderatorCount`, `listenerCount`, `voiceParticipantCount`, `running`, `createTime` and metadata, for
  the status monitor and for `/internal/meetings?live=true`.

### Presentation

- **B-35 Accepted file.** One optional file, at most 30 MB (`Bbb:PresentationMaxBytes`, 31 457 280 bytes):
  PDF, `docx`, `pptx`, `xlsx`, `odt`, `odp`, `ods`, `png`, `jpg`/`jpeg` (flow 2, "Presentation"; canvas
  `NewRoom.dc.html`). The hosting web app validates extension, size and content signature
  (`%PDF`, ZIP for Office and OpenDocument, PNG and JPEG magic bytes) **(proposed)**, and does so again
  when the file arrives over the peer API: it never trusts the calling site's checks. Request body limits in
  Kestrel and HAProxy MUST allow 30 MB plus multipart overhead.
- **B-36 Storage.** The file is stored under the web app's data volume at
  `presentations/{meetingId}/{random}.{ext}` **(proposed)** and its path saved in
  `Rooms.PresentationFilePath`. The original name is kept only as `preUploadedPresentationName`, reduced to
  safe characters and keeping its extension **(proposed)**.
- **B-37 Lifetime.** The file is deleted by B-27 when the meeting ends. At startup the web app deletes any
  `presentations/` folder whose meetingID has no room row **(proposed)**.
- **B-38 Signed fetch URL.** `preUploadedPresentation` is a short-lived URL on the hosting web app,
  `{Bbb:CallbackBaseUrl}/bbb/presentations/{meetingId}?token={token}` **(proposed)**, where the token is an
  ASP.NET Core Data Protection time-limited payload of the meetingID, valid 15 minutes **(proposed)** and
  reusable within that window, since BBB may fetch more than once. The endpoint is anonymous, serves the file
  with its content type, and answers 404 for a bad, expired or mismatched token.
- **B-39 Conversion failures.** BBB converts the file after create. A failed conversion shows in the meeting,
  not on New meeting; Meet does not poll for it (flow 2, "Presentation").
- **B-40 Virus scanning.** Not scanned unless the Web app question "Presentation uploads" decides otherwise
  (OQ-6). Type and size limits are the control.

### Meeting screen

- **B-41 No client fork, no custom CSS.** The BBB client is shaped only through documented create and join
  parameters and server-wide client settings ("Limits").
- **B-42 Server-wide client settings.** `public.app.showHelpButton=false` and `public.media.forceRelay=true`
  live in bbb-docker's `bbb-html5.yml` override (forceRelay from Architecture tab, "Settings this relies on").
  If the lab shows bbb-docker v3.0.39 does not mount that file (L-3), use the per-meeting fallback
  `clientSettingsOverrideJsonUrl` (BBB 3.0.25 or later), served by the web app (OQ-5).

## 4. Parameter reference

### 4.1 `create` (per meeting, sent by the hosting web app)

| Parameter | Value | When | Source |
| --- | --- | --- | --- |
| `meetingID` | new GUID (B-11) | always | Data model |
| `name` | room name | always | Data model |
| `record` | `false` | always | BBB API client |
| `allowStartStopRecording` | `false` | always | BBB API client |
| `autoStartRecording` | `false` | always | **proposed** |
| `muteOnStart` | `true` / `false` from "Mute on join" | always | Meeting screen, Join muted |
| `guestPolicy` | `ASK_MODERATOR` if waiting room on, else `ALWAYS_ACCEPT` | always | Meeting screen, Waiting room; `ALWAYS_ACCEPT` **proposed** |
| `meetingExpireWhenLastUserLeftInMinutes` | `1` | always | Meeting screen, Ending |
| `meetingExpireIfNoUserJoinedInMinutes` | `5` | always | Meeting screen, Ending |
| `meetingEndedURL` | B-24 URL with token | always | BBB API client |
| `logoutURL` | `https://meet.bbb.internal/` | always | Meeting screen, Leaving |
| `logo` | `https://meet.bbb.internal/branding/meet-logo.png` **(proposed path)** | always | Meeting screen, Branding |
| `darklogo` | `https://meet.bbb.internal/branding/meet-logo-dark.png` **(proposed path)** | always | Meeting screen, Branding |
| `disabledFeatures` | `externalVideos,liveTranscription` (+ `learningDashboard` if OQ-1 decides) | always | Meeting screen, Features off |
| `meetingLayout` | `SMART_LAYOUT` | always | Meeting screen, Layout |
| `welcome` | `Welcome to <b>%%CONFNAME%%</b>.` | always | **proposed** (OQ-15) |
| `preUploadedPresentation` | B-38 URL | only with a file | Meeting screen, Presentation |
| `preUploadedPresentationName` | safe original file name | only with a file | Meeting screen, Presentation |
| `meta_bbb-origin` | `Meet` | always | BBB API client |
| `meta_bbb-origin-site` | site id, e.g. `x` | always | key **proposed** (OQ-7) |
| `meta_bbb-origin-room-name` | room name | always | key **proposed** (OQ-7) |

Not sent: `attendeePW` / `moderatorPW` (roles come from `role` on join; **proposed**), `moderatorOnlyMessage`
(would expose links or the password in BBB; greenlight-comparison "Meeting"), `endWhenNoModerator` (OQ-2),
`duration` and `maxParticipants` (OQ-14), any recording or recording-callback parameter. Metadata MUST NOT
contain passwords, password hashes, tokens or owner lists. BBB returns metadata keys in lower case.

The `logo` and `darklogo` URLs are loaded by the user's browser, which resolves `meet.bbb.internal` to its own
site. Both sites therefore serve identical branding files at the same path.

### 4.2 `join` (per person, signed by the hosting web app)

| Parameter | Value | When | Source |
| --- | --- | --- | --- |
| `meetingID` | room's meetingID | always | flows 3, 4 |
| `fullName` | AD display name | always | flow 4 (hosting site looks the user up in AD) |
| `userID` | AD object GUID | always | **proposed** (OQ-9) |
| `role` | `MODERATOR` for owners, `VIEWER` otherwise | always | Meeting screen, Roles |
| `guest` | `true` | non-owners, waiting room on | Meeting screen, Waiting room |
| `redirect` | `true` | always | **proposed** (BBB default, sent for clarity) |
| `userdata-bbb_client_title` | `Meet – {room name}` | always | Meeting screen, Branding |
| `userdata-bbb_auto_join_audio` | `true` | always | Meeting screen, Audio |
| `userdata-bbb_skip_echotest_if_previous_device` | `true` | always | Meeting screen, Audio |

Not sent: `password` (deprecated in favour of `role`), `avatarURL`, `createTime`. Join links are reusable
until the meeting ends (a BBB property, section 9); they travel only in a 302 `Location` header over HTTPS
and are never logged, shown or stored.

## 5. Configuration (`Bbb` section, proposed)

| Key | Default | Notes |
| --- | --- | --- |
| `ApiBaseUrl` | `https://{site}.bbb.internal/bigbluebutton/api/` | B-1 |
| `PublicBaseUrl` | `https://{site}.bbb.internal` | B-19 |
| `SharedSecretFile` | `/run/secrets/bbb_shared_secret` | B-3 |
| `ChecksumAlgorithm` | `sha256` | B-7 |
| `RequestTimeout` | `00:00:10` | B-4 |
| `CallbackBaseUrl` | `https://meet.bbb.internal` | B-24, B-38, OQ-4 |
| `LogoUrl`, `DarkLogoUrl` | section 4.1 | |
| `ExpireWhenLastUserLeftMinutes` | `1` | B-29 |
| `ExpireIfNoUserJoinedMinutes` | `5` | B-29 |
| `DisabledFeatures` | `externalVideos,liveTranscription` | OQ-1 |
| `PresentationMaxBytes` | `31457280` | B-35, shown on Admin › Setup as the upload limit |
| `PresentationLinkLifetime` | `00:15:00` | B-38 |

Options are validated at startup (`ValidateOnStart`): absolute HTTPS URLs, positive numbers, a known checksum
algorithm, a non-empty secret.

## 6. Code shape (proposed; contracts.md is authoritative)

```csharp
namespace Meet.Bbb;

public interface IBbbApiClient
{
    Task<BbbResult<BbbCreated>> CreateMeetingAsync(BbbCreateMeetingRequest request, CancellationToken cancellationToken);
    Uri BuildJoinUrl(BbbJoinRequest request);                      // pure, no I/O (B-18)
    Task<BbbResult<BbbEnded>> EndMeetingAsync(Guid meetingId, CancellationToken cancellationToken);
    Task<BbbResult<IReadOnlyList<BbbMeetingSummary>>> GetMeetingsAsync(CancellationToken cancellationToken);
    Task<BbbResult<BbbMeetingInfo>> GetMeetingInfoAsync(Guid meetingId, CancellationToken cancellationToken);
}
```

| Type | Purpose |
| --- | --- |
| `BbbChecksumSigner` | Pure: builds the encoded query string and checksum (B-7 to B-10) |
| `BbbCreateMeetingRequest` | meetingID, name, muteOnStart, waitingRoom, presentation URL and name, callback URL, site id |
| `BbbJoinRequest` | meetingID, fullName, userID, role, isGuest, room name |
| `BbbResult<T>` | `Success(T)`, `ApiError(messageKey, message)`, `Unavailable(reason)` (B-5) |
| `BbbMeetingSummary` | meetingID, name, running, ended flags, counts, createTime, metadata (B-34) |
| `BbbMeetingInfo` | summary plus `Attendees` (`fullName`, `userID`, `role`) for Manage meeting's who's-in list |
| `BbbOptions` | section 5 |
| `MeetingEndHandler` | B-27, the single end routine used by every path |
| `BbbReconciler` | B-31 to B-33, called by the local monitor with each `getMeetings` reply |
| `EndCallbackEndpoint`, `PresentationEndpoint` | B-25, B-38 |

Who's in (Manage meeting, peer call `GET /internal/meetings/{id}/participants`) is `GetMeetingInfoAsync`'s
attendees mapped to name and role; the site someone joined from is not available ("Managing a live
meeting"). Domain code never sees XML or BBB parameter names.

## 7. How the flows use the client

| Flow (design doc) | Client use |
| --- | --- |
| 2 Start a new meeting | B-17: save room → `create` → moderator join URL for the organiser. Other site: same, run by the hosting web app on `POST /internal/meetings`, file sent with the request |
| 3 Join at your own site | password check (non-owners) → `getMeetingInfo` (B-21) → join URL with role |
| 4 Join at the other site | hosting web app does flow 3 for `POST /internal/meetings/{id}/join-links` and returns the URL; requesting site only redirects |
| 5 Leave or end | `logoutURL` returns people to Live now; ends via `end` (B-28), BBB timers (B-29), callback (B-25) or backstop (B-31) |
| Managing a live meeting | who's in from `getMeetingInfo`; owner and password changes do not call BBB; a removed owner keeps the BBB role until they rejoin |

## 8. Testing requirements

Unit tests (no BBB needed; the client "is fully unit-tested", "BBB API client"):

1. Golden checksum vectors (B-10) for each algorithm setting; encoding of spaces, `&`, `=`, `+`, non-ASCII
   names and URL-valued parameters (B-8).
2. Create parameter set: every "always" row of 4.1 present with the right value for each combination of
   mute and waiting room, with and without a presentation; no recording parameter other than the three
   `false` ones; no `attendeePW`, `moderatorPW`, `moderatorOnlyMessage` (B-13, B-14).
3. Join URL: owner gets `MODERATOR` and no `guest`; non-owner gets `VIEWER`, plus `guest=true` only with the
   waiting room on; host is `PublicBaseUrl` (B-16, B-19, B-20).
4. Reply parsing against recorded XML fixtures for `SUCCESS`, `FAILED/notFound`, `FAILED/checksumError`,
   empty `getMeetings`, and a `getMeetingInfo` with attendees; transport failure and timeout map to
   `Unavailable` (B-5).
5. Allowed call names (B-2) and no secret or token in log output (B-3, B-6).
6. Callback: valid token ends once; replay, wrong room, wrong token and missing room do nothing and still
   answer 200 (B-25). End routine idempotent (B-27).
7. Reconciler: grace period, two-miss rule, failure deletes nothing, orphan handling (B-31 to B-33).
8. Presentation: size limit at 30 MB exactly and one byte over, each allowed type, renamed executable rejected,
   expired and mismatched fetch tokens (B-35, B-38).

Integration tests use a fake BBB HTTP server (WireMock-style handler) that verifies checksums with the same
secret. Lab tests against real BBB are section 11.

## 9. BBB limits to design around

From "Limits" unless marked:

| Limit | Consequence for Meet |
| --- | --- |
| Two roles only, moderator and viewer; any moderator can promote someone inside the meeting | The web app cannot prevent in-meeting promotion |
| BBB cannot demote someone from outside the meeting ("Managing a live meeting") | A removed owner keeps moderator until they leave and rejoin |
| No custom CSS (class names change between releases) | Logo, dark logo and theme only |
| Layout is fixed; built-in dialogs can only be hidden or skipped by documented flags | Anything more needs a client fork, which is out of scope |
| Client settings such as `showHelpButton` are server-wide | Same for every meeting at a site (B-42) |
| Mute on join and waiting room change only inside BBB | Manage meeting shows start values only |
| Join URLs are reusable until the meeting ends (BBB property) | Never log or display them (section 4.2) |
| BBB does not know which site a participant came from | Who's in shows name and role only |
| `meetingEndedURL` has no BBB signature in 3.0 docs | Own single-use token (B-23 to B-26) |

## 10. bbb-docker settings this client depends on

Not configured by this document; listed so the deployment PRP keeps them. Architecture tab, "Inside each
VM" and "Offline software bundle".

- Recording left off (`ENABLE_RECORDING` unset), so the recording containers do not run.
- bbb-docker's bundled HTTPS proxy off; HAProxy terminates the site's own BBB name and forwards to nginx
  `127.0.0.1:48087`.
- `SHARED_SECRET` in `.env` equals the web app's secret file (B-3).
- `bbb-html5.yml` override with `showHelpButton=false` and `forceRelay=true` (B-42).
- Collabora off or pinned; default English voice prompts only.
- BBB containers can resolve `meet.bbb.internal` and trust the internal CA, so the callback and presentation
  fetch work (OQ-4, L-2).

## 11. Lab tests still open

Run in the lab at site Y first, then cross-site. The checklist owner is "test" or "us".

| Id | Test | Pass condition | Rules |
| --- | --- | --- | --- |
| L-1 | `meetingEndedURL` on 3.0.39 for each end path: `end` API, moderator End in BBB, last user left (1 min), nobody joined (5 min) | Called once per meeting by GET (note the method), extra parameters recorded, any signature recorded | B-24 to B-26 |
| L-2 | BBB containers reach `https://meet.bbb.internal` and trust the internal CA | Callback and presentation fetch succeed | OQ-4 |
| L-3 | Where bbb-docker v3.0.39 mounts `bbb-html5.yml` | Help button gone and relay forced; else `clientSettingsOverrideJsonUrl` works | B-42 |
| L-4 | `logo` and `darklogo` show in light and dark themes with no blocked-content errors | Meet logo top left | 4.1 |
| L-5 | `userdata-bbb_client_title` | Browser tab reads "Meet – room name" | 4.2 |
| L-6 | `muteOnStart=false` | Users join unmuted | B-15 |
| L-7 | Waiting room: non-owners wait in the lobby, owners go straight in and can admit | As described | B-16 |
| L-8 | `disabledFeatures` names accepted by 3.0.39 | External video and live transcription absent | 4.1 |
| L-9 | No record button, indicator or consent pop-up (checklist "Confirm no recording option appears") | None visible | B-14 |
| L-10 | `preUploadedPresentation` for each allowed type, offline, with Collabora off | Each opens as first slides, or fails visibly in the meeting | B-35 to B-39 |
| L-11 | SHA-256 checksums accepted | `SUCCESS` | B-7 |
| L-12 | `end` with meetingID only | `SUCCESS` | B-28 |
| L-13 | `meetingLayout=SMART_LAYOUT` | Smart layout on join | 4.1 |
| L-14 | `getMeetings` right after create and after end; metadata keys returned | New meeting listed with `running=false`; ended meeting gone or flagged; `meta_` keys lower-case | B-31 |
| L-15 | Audio userdata | Audio joins automatically; echo test only for a new device | 4.2 |
| L-16 | Default welcome text with and without `welcome` | No link to bigbluebutton.org with the proposed value | OQ-15 |
| L-17 | Learning Dashboard works offline (if kept) | Opens for moderators without internet | OQ-1 |

## 12. Open questions (each has a default; implement the default)

| Id | Question | Default |
| --- | --- | --- |
| OQ-1 | Keep BBB's Learning Dashboard or disable it ("To decide")? | Keep it: `DisabledFeatures` is `externalVideos,liveTranscription`; adding `learningDashboard` is a config change |
| OQ-2 | End the meeting when no owner is left, `endWhenNoModerator` ("To decide")? | Off: parameter not sent |
| OQ-3 | Does BBB 3.0.39 sign `meetingEndedURL` (L-1)? | Rely on Meet's own token (B-26) |
| OQ-4 | Which address do BBB containers use to reach the web app for callback and presentation? The doc says "an address BBB can reach on the same VM" | `https://meet.bbb.internal` via the local HAProxy, with the internal CA trusted by bbb-web; set by `CallbackBaseUrl` |
| OQ-5 | Where does bbb-docker mount `bbb-html5.yml` (L-3)? | Compose override mount; fallback `clientSettingsOverrideJsonUrl` |
| OQ-6 | Virus-scan presentations ("Web app questions", Presentation uploads)? | No scanning; type, size and content signature checks only |
| OQ-7 | Metadata key names for site and room name | `meta_bbb-origin-site`, `meta_bbb-origin-room-name` |
| OQ-8 | Checksum algorithm | SHA-256 |
| OQ-9 | Value of `userID` on join | AD object GUID, so who's in can be matched to owners |
| OQ-10 | `guestPolicy` when the waiting room is off | `ALWAYS_ACCEPT`, sent explicitly |
| OQ-11 | What to do with Meet-origin BBB meetings that have no room row | End after two consecutive sightings and audit (B-33) |
| OQ-12 | Rooms while `getMeetings` fails | Delete nothing until BBB answers again (B-32); how Live now shows them belongs to the Live now PRP |
| OQ-13 | Callback reply and rate limit | Always `200`, empty body; 30 requests a minute per address |
| OQ-14 | Send `duration` or `maxParticipants`? | Neither (no limits beyond BBB's defaults) |
| OQ-15 | BBB's default welcome message may link to bigbluebutton.org, which cannot load in the air gap | Send `welcome=Welcome to <b>%%CONFNAME%%</b>.` |
| OQ-16 | Presentation fetch link lifetime | 15 minutes, reusable inside the window |
| OQ-17 | If L-10 shows Office files do not convert offline | Escalate to the user. Until decided, keep accepting them: a failed conversion shows in the meeting (B-39) |
| OQ-18 | Retry `create` after a transport failure | Once, same meetingID (B-12) |
| OQ-19 | Logo file format and size | PNG, about 200 × 50 px, light and dark variants in the web app's static files |

## 13. External dependencies (not tasks in any PRP)

| Owner | Needed for |
| --- | --- |
| infra | Lab Hyper-V host, lab VMs, lab AD with test users and groups, lab DNS views, lab CA (all lab tests) |
| security | Server certificates for `x`, `y` and `meet.bbb.internal` from the internal CA (B-4, OQ-4) |
| you | Confirm the `bbb.internal` zone (every URL in this document); sizing estimates (load figures from B-34) |
| client (Web app questions) | Presentation virus-scanning policy (OQ-6) |
