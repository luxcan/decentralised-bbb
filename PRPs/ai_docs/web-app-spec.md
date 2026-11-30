# Web app spec — Meet (product rules W-n)

The normative product spec of **Meet**, the ASP.NET Core Razor Pages web app that runs once at site X and once
at site Y. Every PRP that builds a page, a peer API call, a BBB call or an audit event cites the rule ids here
(`W-12`, `W-T07`) instead of restating the rule.

**Sources, in order of authority**

1. `docs/architecture.html`, Web App tab. Cited as *Doc › Section* (for example *Doc › Rooms › Live now*). The
   sections used are: "What the web app is", "Users and roles", "Signing in with System O's AD", "Rooms", "Live
   now", "Live meetings per organiser", "Managing a live meeting", "Meetings", "Admin page", "User flows" (1–7),
   "Trust between the web apps", "Routing and status sharing", "Peer API (sketch)", "Data model (sketch)",
   "Features for the first version (to confirm)", "BBB API client", "Meeting screen (BBB client)", "Web app
   questions".
2. The UI prototype `design/meet-canvas/*.dc.html` (cited as *Canvas › File*). It fixes layout and wording. Read
   each file's markup and its `renderVals()` script for state-dependent text.
3. `docs/greenlight-comparison.md` (cited as *GL comparison*). Advisory only: where it disagrees with the doc, the
   doc wins.

Where the doc and the canvas disagree, the doc wins unless the disagreement is listed in §16 *Known
discrepancies* with a different resolution. Where implementation proves a rule here wrong, fix this file in the
same piece of work and record a *Deviation* in the PRP.

**Conventions**

- **MUST / MUST NOT / SHOULD / MAY** are normative. A rule without them is a statement of fact.
- **(proposed)** marks a technical detail the doc does not settle. It is the default to build; it can change
  without a product decision. Product decisions the doc leaves open are in §17 *Open questions*, each with a default.
- **W-n** = behaviour rule. **W-Tnn** = user-visible text (§15). **W-Ann** = audit event (§13).
- "Site X" / "site Y" in texts stand for the configured site name; `{…}` marks a value filled at run time.
- Text in `code` quotes is exact and MUST be used verbatim (straight or typographic apostrophes are both
  acceptable, but be consistent across the app).
- Items owned by "you", "security", "infra", "network" or other teams in the doc's Setup checklist are **external
  dependencies** (§18). PRPs name them; they never schedule them as tasks.

---

## 1. Terms

| Term | Meaning |
| --- | --- |
| Site | X or Y. Each has one VM running HAProxy, coturn, bbb-docker and one Meet container. Laptops at Z use site Y. |
| Home site | The site whose Meet the user signed in to. Decided by DNS for `meet.bbb.internal`; never stored in AD (*Doc › Signing in with System O's AD*). |
| Hosting site | The site whose BBB server runs a meeting. Its Meet holds the room (*Doc › Rooms › Where room data lives*). |
| Peer | The other site's Meet, reached over the mutual-TLS peer API (*Doc › Trust between the web apps*). |
| Room | The record of one running meeting: name, owners, room password hash, settings, optional presentation. Exists only while the meeting runs (*Doc › Rooms*). |
| Meeting | One BBB meeting session, identified by a new GUID used as both `Meetings.Id` and BBB `meetingID` (*Doc › Data model (sketch)*). |
| Creator | The organiser who started the meeting. Used for the live-meeting cap. |
| Owner | A user listed in the room's owners. All owners have equal rights. The creator is the first owner. |
| Live now | The list of running meetings at both sites on the Rooms page. |
| Peer feed | The cached answer of the peer's `GET /internal/meetings?live=true`, refreshed about every 15 s. |
| Site status | The peer's `GET /internal/site-status` answer, pulled about every 15 s; stale after about 45 s (*Doc › Routing and status sharing*). |

## 2. Pages and navigation

| Page / dialog | Route (proposed) | Who | Canvas |
| --- | --- | --- | --- |
| Sign in | `/signin` | anyone | `Main.dc.html` |
| Change password (expired, bare page) | `/signin/change-password` | user with expired / must-change password | `ChangePassword.dc.html` (`expired = true`) |
| Rooms — Live now | `/` | signed-in user | `Home.dc.html`, `RoomsSiteDown.dc.html` |
| Room password dialog | over `/` | non-owner clicking Join | `AccessCode.dc.html` |
| Change password dialog | over the current page | signed-in user, from the account menu | `ChangePassword.dc.html` |
| New meeting (+ start dialog) | `/meetings/new` | organiser | `NewRoom.dc.html` |
| Manage meeting | `/meetings/{meetingId}/manage` | owner of that meeting | `Room.dc.html` |
| Admin — Overview | `/admin` | admin | `Admin.dc.html`, `AdminSiteDown.dc.html` |
| Admin — Audit log | `/admin/audit` | admin | `AdminAudit.dc.html` |
| Admin — Setup | `/admin/setup` | admin | `AdminSetup.dc.html` |
| End-of-meeting callback | `/callbacks/meeting-ended` (proposed) | BBB only, with token | — |
| Presentation download for BBB | `/presentations/{token}` (proposed) | BBB only, with token | — |

- **W-1** The only address users open is `https://meet.bbb.internal/`. Every other step is a redirect
  (*Doc › User flows*). The return address after leaving BBB is `https://meet.bbb.internal/` (the Rooms page).
- **W-2** Every signed-in page has the same header (*Canvas › Home*): the **Meet** logo (links to Rooms), nav links
  **Rooms** and, only for admins, **Admin**; an account menu showing initials, display name and
  `{username} · signed in at site {home site}`, with the items **Change password** and **Sign out**.
- **W-3** Browser tab titles are `Meet – {page}`: `Meet – Sign in`, `Meet – Rooms`, `Meet – New meeting`,
  `Meet – Manage meeting`, `Meet – Room password`, `Meet – Change password`, `Meet – Admin`. (In BBB the tab reads
  `Meet – {room name}`, *Doc › Meeting screen (BBB client)*.)
- **W-4** No page shows any text about refresh timing (*Doc › Live now*). Pages that update by themselves do so with
  a little plain JavaScript; no JavaScript framework, no CDN, every asset served by the app, strict CSP
  (*Doc › Technology choices*).
- **W-5** Every state-changing request is a POST (or the peer API's PUT/POST) with an anti-forgery token, over HTTPS
  only (*Doc › User flows › 7. Change password*, Safeguards; *Doc › Technology choices*).
- **W-6** User-visible strings live in `.resx` resources so translation is possible later; v1 ships English only
  (proposed, *GL comparison › i18n*; see Q-15).
- **W-7** Times are stored as UTC `DateTime` (*Doc › Data model (sketch)*) and shown as `HH:mm` (24-hour) in the
  configured display time zone (proposed; Q-16). Audit times show `HH:mm:ss` plus the date when not today.

## 3. Roles and AD groups

*Doc › Users and roles; Doc › Signing in with System O's AD; Doc › User accounts live in System O's AD.*

| Role | Source | Can |
| --- | --- | --- |
| Admin | member of the configured admin group (Setup shows `Meet-Admins`) | See the Admin page: each site's health, all live meetings at both sites, end any meeting, stop or resume new meetings at either site, read the audit log of both sites, see the read-only setup. |
| Organiser | member of the configured organiser group (Setup shows `Meet-Organisers`) | Start new meetings, up to the cap (W-40), and name other owners. |
| Participant | any System O AD user who can sign in | See Live now; join any meeting with its room password, as viewer; act as owner of meetings where named. |

- **W-10** Roles come only from System O AD groups, read at sign-in with the read-only System O service account.
  They are not stored as editable data in Meet; a group change takes effect at the user's next sign-in
  (*Doc › Data model (sketch)*, Users).
- **W-11** Roles are additive: a user in both groups is admin and organiser. An admin who is not in the organiser
  group cannot start meetings (proposed; Q-3).
- **W-12** Group membership includes nested groups (proposed: LDAP matching rule `1.2.840.113556.1.4.1941`).
- **W-13** Group names are configuration, not code. Both are shown read-only on Admin › Setup.
- **W-14** Owner is a per-meeting status, not a role. Any System O AD user can be named owner, whatever their role.
  Only owners are BBB moderators. Admins are not owners unless named (*Doc › Users and roles*).
- **W-15** Admins MUST NOT be able to see room passwords, join a meeting as moderator unless they are an owner, or
  manage user accounts (*Doc › Admin page*, last paragraph). An admin may join any meeting like any participant:
  with the room password, as viewer.
- **W-16** There is no guest access: every flow starts with a System O sign-in (*Doc › What the web app is*).
- **W-17** When a peer call acts for a user (owners, password, end, accepting-meetings, participants, setup,
  audit, join-links), the receiving site MUST look the user up in AD itself and decide from its own room data and
  the user's AD groups; it never trusts the caller's claim of role (*Doc › Trust between the web apps*).

## 4. Sign in, sign out and sessions

*Doc › User flows › 1. Sign in; Doc › Signing in with System O's AD; Canvas › Main.*

- **W-20** The sign-in form has **Username** (placeholder `for example slee`) and **Password**, and a **Sign in**
  button. Below the card: `You're connected to site {home site}` (W-T02).
- **W-21** The web app checks the username and password by binding to a System O domain controller over LDAPS
  (port 636) with `System.DirectoryServices.Protocols`, then reads the user's object GUID, display name and
  groups. The username is the System O `sAMAccountName`; a UPN or `DOMAIN\name` form is also accepted and
  normalised (proposed).
- **W-22** Passwords MUST NOT be stored, logged, put in a URL or kept in memory longer than the request
  (*Doc › User flows › 7*, Safeguards).
- **W-23** A failed sign-in shows W-T01 for every cause the user could be wrong about (unknown user, wrong
  password, disabled account), so the form does not reveal which accounts exist. A locked account shows W-T04
  (proposed; Q-6). Every failure is audit-logged (W-A02) with the attempted username and the cause, never the
  password.
- **W-24** If the bind fails because the password has expired or must be changed (AD sub-codes `532` and `773`,
  proposed), the Change password dialog opens over a bare Meet page with no navigation, showing W-T21
  (*Doc › User flows › 1*, step 3; *Canvas › ChangePassword* with `expired`). **Cancel** returns to Sign in.
- **W-25** On success the app upserts the Users row (AD object GUID, display name, last sign-in), records W-A01
  and shows the Rooms page.
- **W-26** Sign-in is rate-limited per username and per client address (proposed defaults: 10 failures per
  username per 15 minutes and 30 per address per 15 minutes, then W-T03). This is in addition to AD's own lockout
  (*Doc › Security architecture › Application*).
- **W-27** Session: an encrypted, `HttpOnly`, `Secure`, `SameSite=Strict` authentication cookie; absolute
  lifetime 8 hours with no "remember me" (proposed; Q-5, *GL comparison › Sign-in*). **Sign out** ends the session
  and returns to Sign in.
- **W-28** The Users table holds no role and no password. Display names shown anywhere in Meet come from AD
  (*GL comparison › Registration*).

## 5. Change password

*Doc › User flows › 7. Change password; Canvas › ChangePassword.*

- **W-30** Opened from the account menu, the dialog appears over the page the user is on. Fields: **Current
  password**, **New password** (help W-T22), **Confirm new password**; buttons **Cancel** and **Change password**.
  Intro text W-T20.
- **W-31** The app first checks that the two new passwords match (W-T25 if not) without calling AD. Then it asks a
  System O domain controller over LDAPS to change the password (an LDAP modify that deletes the old and adds the
  new `unicodePwd`, so AD applies the change-password permission and the domain's policy). The app does not
  reimplement length, complexity, history or minimum age.
- **W-32** For an expired password (W-24) the change is made over the service account's connection with the user's
  old and new passwords, relying on AD's default "change password" right. Prove this in the lab (*Doc › User
  flows › 7*, Test in the lab).
- **W-33** On success: the session ends, the user is sent to Sign in, which shows W-T05. Audit W-A03.
- **W-34** On failure the dialog stays open and shows one plain reason: wrong current password (W-T24), mismatch
  (W-T25) or policy (W-T26). Any other AD error shows W-T27 (proposed). A wrong current password counts towards
  AD's lockout; the app says so in W-T24. Audit W-A04 (proposed).
- **W-35** Rate-limited per user and per address (proposed: 5 attempts per user per 15 minutes, then W-T03).
- **W-36** Forgotten passwords are not handled in the app; they stay with the helpdesk (*Doc › Features for the
  first version*, Account).

## 6. Rooms page — Live now

*Doc › Rooms; Doc › Live now; Doc › User flows › 1, step 4; Canvas › Home, RoomsSiteDown.*

- **W-50** Live now lists every running meeting at both sites: its own rooms plus the peer feed. Every signed-in
  user sees every running meeting's name and owners; they cannot join without the room password.
- **W-51** Each card shows: the meeting name; `Owners: {names}` (or `Owner: {name}` for one) `· on site {hosting
  site}` (the site the meeting runs on, not the owner's home site); `{n} people · since {HH:mm}`; a **Join**
  button. Cards where the user is an owner also show an **OWNER** ribbon and a **Manage** button. Button
  accessible names: `Join {meeting}`, `Manage {meeting}`.
- **W-52** Order: meetings where the user is an owner first, then the rest; within each group by start time,
  oldest first (proposed; matches *Canvas › Home*).
- **W-53** A search box (placeholder `Search by meeting or owner`) filters by meeting name or any owner's display
  name or username, case-insensitive substring, on the client (proposed). No matches shows W-T32 (proposed).
- **W-54** **New meeting** is shown only to organisers.
- **W-55** The list updates by itself: the page polls its own Meet about every 15 s (proposed: a JSON endpoint
  returning the merged list; no SignalR in v1). The other site's meetings come from the cached peer feed, so page
  views and searches never cause extra peer calls (*Doc › Live now*).
- **W-56** Empty state: W-T30 heading and W-T31 text.
- **W-57** Live now shows only rooms created by Meet. A BBB meeting with no room row is never listed (proposed).
- **W-58** When the peer's status is stale (no status for about 45 s) or the peer feed fails, the other site's
  meetings are not listed and a banner shows W-T33 with W-T34 (*Canvas › RoomsSiteDown*). The banner goes away by
  itself when the peer recovers.
- **W-59** Owners in the peer feed are identified by AD object GUID (proposed; the doc allows GUIDs or usernames),
  with display names for showing.

## 7. Joining a meeting

*Doc › User flows › 3 and 4; Doc › Trust between the web apps; Doc › Meeting screen (BBB client); Canvas › AccessCode.*

- **W-60** An owner who clicks **Join** goes straight in as `MODERATOR`, with no password prompt.
- **W-61** Anyone else who clicks **Join** gets the room password dialog over Live now: title = meeting name, the
  card's meta line, a **Room password** field, help W-T41, buttons **Cancel** and **Join meeting**. Correct password
  → join as `VIEWER`. Wrong password → the dialog stays open with W-T40 and the field cleared.
- **W-62** The hosting site makes the final decision on owner, password and role. The home site uses the feed's
  owner list only to decide whether to show the dialog. If the hosting site reports that the user is an owner, any
  password sent is ignored and the user joins as moderator. If it reports that a password is required (for
  example the user was removed as owner since the feed was cached), the home site shows the dialog.
- **W-63** For a meeting at the other site, the home Meet calls `POST /internal/meetings/{id}/join-links` with the
  user's AD identity and, for non-owners, the password attempt. The hosting Meet checks the user in AD, checks
  owners and the password, rate-limits, signs the join URL with its own BBB secret and returns it. The home Meet
  redirects to it. Each Meet holds only its own BBB secret.
- **W-64** Failed room-password tries are rate-limited **per user and room** at the hosting site (proposed default:
  5 wrong tries within 15 minutes blocks that user for that room for 5 minutes, then W-T42). A correct password
  during the block is still refused. The block is not shown to other users.
- **W-65** The join URL is per person and signed: `fullName` = AD display name, `userID` = AD object GUID
  (proposed), `role` = `MODERATOR` for owners and `VIEWER` for everyone else, `userdata-bbb_client_title`,
  `userdata-bbb_auto_join_audio=true`, `userdata-bbb_skip_echotest_if_previous_device=true`; when the room's
  waiting room is on, `guest=true` for everyone except owners. Links always use `https://x.bbb.internal` or
  `https://y.bbb.internal`, never an internal port (*Doc › BBB API client*; *Doc › Meeting screen (BBB client)*).
- **W-66** Join opens BBB in the same browser tab. Leaving BBB returns to `https://meet.bbb.internal/` at the
  user's own site.
- **W-67** If the meeting has ended by the time the user clicks Join (or enters the password), the dialog closes,
  the card disappears and the page shows W-T43. If the hosting site can't be reached, the page shows W-T44
  (both proposed).
- **W-68** Joins are not audit-logged in v1 (the doc's audit list does not include them). A rate-limit block is
  logged as W-A15 (proposed).

## 8. New meeting

*Doc › User flows › 2. Start a new meeting; Doc › Live meetings per organiser; Doc › Choosing a site for a new
meeting; Canvas › NewRoom, SiteChoiceB.*

### 8.1 Form

Two columns: the meeting itself on the left, where and how it runs on the right. Intro text W-T50.

| Field | Column | Required | Rule |
| --- | --- | --- | --- |
| Meeting name | left | yes | 1–100 characters after trimming (proposed). Need not be unique; a display label only, passed as BBB `name`. |
| Room password | left | yes | 4–128 characters (proposed; Q-8). Help W-T51. Never shown again after submit. |
| Other owners | left | no (label `Optional`) | Search System O AD users (placeholder `Search by name or username`); chips with `Remove {name}`. Help W-T52. The creator is always an owner and is not listed here. At most 20 owners in total (proposed). |
| Presentation | left | no (label `Optional`) | One file, at most 30 MB. Allowed: `.pdf`, `.docx`, `.pptx`, `.xlsx`, `.odt`, `.odp`, `.ods`, `.png`, `.jpg` (`.jpeg` proposed). Help W-T53. |
| Host on | right | default **Automatic** | See §8.2. Help W-T55. |
| Mute people when they join | right | default on (*Canvas › NewRoom*) | Sent as `muteOnStart`, always explicitly. |
| Use a waiting room | right | default off | Help `A moderator lets each person in.` Sent as `guestPolicy=ASK_MODERATOR`. |

Buttons: **Start meeting** (primary), **Cancel** (back to Rooms). Footer note W-T56.

- **W-70** Validation errors show next to the field, keep everything entered except passwords and the file
  (proposed), and use W-T57 to W-T60.
- **W-71** Owner search finds enabled System O user accounts by display name or `sAMAccountName`, from 3
  characters, at most 20 results (proposed). Owners are stored by AD object GUID.
- **W-72** The file type is checked by extension and by content signature, not by the browser's MIME type
  (proposed). Whether uploads are virus-scanned is open (Q-9).

### 8.2 Host on and the load strip

- **W-73** **Host on** is a dropdown: **Automatic** first (default), then one option per site. Under it, a load
  strip (accessible name `Current load at each site`) shows one bar per site with its level and people count.
  This is option B of *Canvas › SiteChoiceB*; options A and C are not built.
- **W-74** Levels come from the shared site status (up to about 15 s old) and are shown as words, not raw numbers
  except the people count (*Doc › Choosing a site for a new meeting*):

| Level | Condition | Bar text | Option text | Pickable |
| --- | --- | --- | --- | --- |
| Light | healthy, accepting, load below 60% of the threshold | `Light · {n} people` | `Site X · light` | yes |
| Busy | healthy, accepting, 60% of the threshold up to (not including) the threshold | `Busy · {n} people` | `Site X · busy` | yes |
| Full | at or over the threshold, or CPU or memory over its cap | `Full · {n} people` | `Site X · full` | no (disabled) |
| Not taking new meetings | `acceptingMeetings = false` | `Not taking new meetings` | `Site X · not taking new meetings` | no (disabled) |
| Unavailable | status older than about 45 s, or `bbbHealthy = false` | `Unavailable` | `Site X · unavailable` | no (disabled) |

  The user's home site option adds `· your site` (for example `Site Y · busy · your site`). The threshold is
  "people or video streams" with CPU and memory as a safety cap; values are configuration (Setup canvas sample:
  full at 120 people or 40 video streams, also full at CPU 85% or memory 85%, busy from 60% of full; Q-13).
- **W-75** The Automatic option names where it would go now: `Automatic (your site, {home}, while it has room)`
  when the home site can take it, otherwise `Automatic (site {other} right now)`.

### 8.3 Live-meeting cap

*Doc › Live meetings per organiser.*

- **W-40** An organiser may have at most **2** live meetings at once (configuration `MaxLiveMeetingsPerOrganiser`,
  default 2). The cap counts meetings **created by** the organiser at both sites: the home Meet counts its own
  rooms plus the peer feed, by creator. Being a named owner of someone else's meeting does not count.
- **W-41** At the cap, New meeting shows a panel with W-T61 and W-T62 and a row per live meeting (name, `on site
  {site} · {n} people`, **Join**, **Manage**) instead of letting the user start; **Start meeting** is disabled.
- **W-42** The home Meet re-checks the cap when Start is submitted. If the cap is reached in the meantime, nothing is
  created and the form shows the cap panel (proposed).
- **W-43** Admins are not exempt (*Doc › Web app questions*; Q-4).

## 9. Starting a meeting — routing and the start dialog

*Doc › User flows › 2; Doc › Choosing a site for a new meeting; Doc › Meetings; Doc › BBB API client;
Canvas › NewRoom (`startState`, `siteLoad`).*

### 9.1 Routing

- **W-80** **Picked site**: use it while it is healthy, accepting meetings and not full. If it is not (status
  changed since the form loaded, or the create call fails), ask before using the other site (W-84). Never switch
  silently.
- **W-81** **Automatic**: use the home site if it is healthy, accepting meetings and under the threshold; otherwise
  the least-loaded site that is healthy and accepting. If the create call fails, try the next eligible site without
  asking. If no site is eligible, show W-86.
- **W-82** The create call's result decides, not the shared status. For the other site the home Meet calls
  `POST /internal/meetings` with name, owners, room password hash, settings and the presentation file; the hosting
  Meet saves the room and creates the meeting on its own BBB.
- **W-83** On create, the room password is hashed by the home Meet before the peer call (proposed: ASP.NET Core
  Identity's `PasswordHasher` format, PBKDF2), and only the hash crosses the peer API (P-8). This rule covers creation
  only: change password (P-10.2) and join-links (P-9) carry the plain value over mutual TLS, and the host hashes or
  verifies it and never logs or stores it (contracts X-13, W-140).

### 9.2 BBB create parameters (fixed)

*Doc › User flows › 2, step 3; Doc › BBB API client; Doc › Meeting screen (BBB client).*

`meetingID` = new GUID (never reused), `name` = meeting name, `record=false`, `allowStartStopRecording=false`,
`muteOnStart` from the form (always sent), `guestPolicy=ASK_MODERATOR` when the waiting room is on,
`meetingExpireWhenLastUserLeftInMinutes=1`, `meetingExpireIfNoUserJoinedInMinutes=5`,
`logoutURL=https://meet.bbb.internal/`, `meetingEndedURL` pointing at the hosting Meet with a signed single-use
token, `meta_bbb-origin=Meet` plus the site and room name as `meta_` values, `logo` and `darklogo`,
`meetingLayout=SMART_LAYOUT`, `disabledFeatures=externalVideos,liveTranscription` (plus `learningDashboard`, Q-11),
and `preUploadedPresentation` / `preUploadedPresentationName` when a file was added.

- **W-85** Recording is never on. Every create sends `record=false` and `allowStartStopRecording=false`, and no
  recording API is ever called (*Doc › Features for the first version*, Never).

### 9.3 Start dialog states

The dialog opens on **Start meeting** and is modal. Its states (from *Canvas › NewRoom*):

| State | When | Content | Buttons |
| --- | --- | --- | --- |
| Starting | immediately | Title W-T70; three steps with progress: `Site chosen`, `Starting on {site}'s server`, `Opening the meeting`; note W-T71 | none |
| Ready | create succeeded | Title W-T72; rows **Meeting** {name}, **Running on** `{site}'s server`, **Owners** {names}, **Room password** `Set · tell people yourself`; text W-T73 | **Join meeting** (primary) → moderator join, same tab, no password; **Back to Live now** → Rooms, meeting keeps running |
| Picked site now full | W-80 applies and the other site can take it | Title W-T74; text W-T75 | **Start on site {other}** (primary) → retry there; **Cancel** → back to the form |
| No site | neither site eligible | Title W-T76; text W-T77 | **Try again** (primary) → back to Starting; **Close** → back to the form |
| Failed | every eligible create call failed | Title W-T78; text W-T79 | **Try again**, **Close** |

- **W-84** "Picked site now full" names the actual reason when it is not "full" (proposed): the title becomes
  `Site {picked} is now unavailable` or `Site {picked} isn't taking new meetings`, with the body adjusted the same
  way.
- **W-86** In No site and Failed, nothing is created, and the form keeps everything entered (*Doc › User flows ›
  2*, step 2). Re-entering the presentation file is not needed: the home Meet keeps the upload for the life of the
  form post (proposed).
- **W-87** On success the hosting Meet records W-A10 and inserts a Meetings history row. A meeting placed away
  from the home site by fallback records why (for example `site X was full`), shown on Admin › Overview and in the
  audit details (proposed).
- **W-88** "Back to Live now" leaves the meeting running; if nobody joins, BBB ends it after 5 minutes and the room
  is deleted (W-100).

### 9.4 Presentation handling

*Doc › User flows › 2, Presentation (optional).*

- **W-89** The hosting Meet stores the file temporarily on the encrypted data disk and passes BBB a short-lived
  signed URL on itself as `preUploadedPresentation`. For a meeting at the other site, the file travels with the
  create call. BBB converts it after create, so a failed conversion shows inside the meeting, not on New meeting.
  The file is deleted when the meeting ends.

## 10. Manage meeting

*Doc › Managing a live meeting; Canvas › Room.*

- **W-90** Only owners of the meeting can open Manage meeting (non-owners get 404, proposed). For a meeting at the
  other site, every read and change goes through the peer API (`participants`, `owners`, `password`, `end`).
- **W-91** Header: meeting name; `You're an owner of this meeting`; a `Meeting live` badge; `Started {HH:mm} ·
  running on site {site}'s server · {n} people`; buttons **Join** (as W-60) and **End meeting for everyone**.
- **W-92** **Who's in the room** lists each person's display name and role (`Moderator` or `Viewer`) from BBB
  `getMeetingInfo`. It does not show which site anyone joined from. It updates by itself (proposed: every 15 s).
  Moderators first, then by name; after 20 people, `And {n} more.` (proposed; the canvas truncates after 4 as a
  sample; Q-12).
- **W-93** **Owners** lists every owner, `(you)` after the user's own name, each with a remove button (accessible
  name `Remove {name} as owner`), and **Add an owner** with the W-71 search. Note W-T84.
- **W-94** At least one owner MUST remain: the remove button is disabled when only one owner is left, and the
  hosting site rejects a change that leaves none. An owner MAY remove themselves; afterwards they are sent to Rooms
  (proposed).
- **W-95** A newly added owner skips the room password and joins as moderator from then on. An owner removed while
  in the meeting keeps their BBB role until they leave and join again (BBB can't demote from outside). Changes show
  in Live now at both sites within the next feed refresh. Each add or remove is audit-logged (W-A12, W-A13).
- **W-96** **Room settings** (read-only except the password): `Room password · Set · owners don't need it` with
  **Change**; `Mute on join · {On|Off} · change it in the meeting`; `Waiting room · {On|Off} · change it in the
  meeting`; `Recording · Never`. Mute and waiting room show the values the meeting started with; they are changed
  inside BBB with its moderator controls.
- **W-97** **Change** opens an inline form: **New room password** (same length rule as W-70), note W-T85, buttons
  **Save password** and **Cancel**. The hosting site stores the new hash and records W-A14. People already in stay
  in; anyone who joins afterwards needs the new password. Over the peer API the new password is sent in the
  mutual-TLS body and hashed by the hosting site (*Doc › Peer API (sketch)*, `PUT …/password`).
- **W-98** **End meeting for everyone** opens a confirmation: title `End the meeting for everyone?`, body W-T82,
  buttons **End meeting** (danger) and **Keep it running**. Confirming ends the meeting (§11) and returns to Rooms.
- **W-99** Footer note W-T86. If the meeting ends while the page is open, the page sends the user to Rooms with
  W-T43 (proposed).

## 11. Ending a meeting and deleting the room

*Doc › Meetings, End; Doc › User flows › 5. Leave or end a meeting; Doc › BBB API client.*

- **W-100** A meeting ends when: a moderator ends it in BBB; BBB ends it 1 minute after the last person leaves or
  5 minutes after create if nobody joined; an owner uses End meeting for everyone; or an admin uses End meeting on
  the Admin page. Nothing else ends meetings in v1 (`endWhenNoModerator` is off; Q-10).
- **W-101** Owner or admin end: the hosting Meet calls BBB `end` (via `POST /internal/meetings/{id}/end` when the
  meeting runs at the other site; the hosting site checks the user is an owner or an admin), then deletes the room
  at once.
- **W-102** BBB calls the hosting Meet's `meetingEndedURL` when the meeting ends. The URL carries Meet's own
  signed, single-use token tied to the room; Meet accepts it once, for that room only, and ignores anything else.
  The callback reaches Meet on an address BBB can reach on the same VM.
- **W-103** Room deletion removes, in one transaction: the room row, its owners, the password hash, the settings,
  the end-callback token hash, and the presentation file (file deleted after commit). The Meetings history row gets
  its end time and is kept. The meeting leaves Live now straight away. Nothing is ever shown for a room that isn't
  running.
- **W-104** Backstop: the local monitor's getMeetings check (about every 10 s) notices a room whose meeting is no
  longer running and does the same as W-103 when the callback never arrived.
- **W-105** Ending is idempotent: a second end request, callback or backstop for an already-deleted room is a no-op
  that succeeds (proposed). W-A11 is written exactly once per meeting.
- **W-106** If a site goes down, its meetings end and its rooms are gone. Organisers start a new meeting, which the
  router places on the healthy site. When the site comes back, its Meet deletes any room whose meeting is not
  running in its BBB at start-up (proposed).

## 12. Admin page

*Doc › Admin page; Canvas › Admin, AdminAudit, AdminSetup, AdminSiteDown.* Only members of the admin group see the
**Admin** link and can open these pages (others get 404, proposed). Tabs: **Overview**, **Audit log**, **Setup**
(tab list accessible name `Admin sections`).

### 12.1 Overview

- **W-110** Intro under **Sites**: W-T90.
- **W-111** One card per site, the home site marked `this site`. Status line: `Healthy · accepting meetings`,
  `Healthy · not taking new meetings`, `Healthy · taking all new meetings` (when the other site is unavailable) or
  `Unavailable`. Metrics: **Meetings**, **People**, **Video streams**, **CPU** (%), **Memory** (%). Age line: own
  site `Checked {n} seconds ago`; peer `Status from web app {site}, {n} seconds ago`. The card updates by itself
  (proposed: every 15 s, reading the same cached status the router uses).
- **W-112** A site whose BBB is not responding but whose Meet answers shows `Unavailable · BBB not responding`
  (proposed). An unreachable or stale peer card shows `Unavailable` and W-T95 and the three explanatory lines of
  *Canvas › AdminSiteDown*; a banner over the cards shows W-T96.
- **W-113** **Stop new meetings** on a site card opens a confirmation: title `Stop new meetings at site {site}?`,
  body W-T91, and the warning W-T92 when the other site is already stopped; buttons **Stop new meetings** (danger)
  and **Cancel**. Confirming sets `acceptingMeetings = false` at that site (via `PUT
  /internal/site-status/accepting-meetings` for the other site). Running meetings carry on; Automatic skips the
  site; New meeting shows it as not taking new meetings and won't let organisers pick it.
- **W-114** A stopped site's card shows **Resume new meetings** and the note W-T93 (who stopped it and when).
  **Resume new meetings** applies at once, without a confirmation (proposed, matching *Canvas › Admin*; Q-7).
  Accessible names: `Stop new meetings at site {site}`, `Resume new meetings at site {site}`.
- **W-115** `acceptingMeetings` is persisted with who changed it and when, so it survives a restart. Both changes
  are audit-logged (W-A20, W-A21) by the site whose setting changed. If the peer can't be reached the change
  fails with W-T97 and the failed peer call is logged (W-A30).
- **W-116** **Live meetings ({n})**: every live meeting at both sites, with columns **Meeting**, **Owners**,
  **Running on** (plus the fallback reason from W-87, for example `(site X was full)`), **Started**, **People**,
  **Actions** (**End meeting**, accessible name `End meeting: {meeting}`). All rows are shown (proposed; Q-14).
  The peer's meetings are fetched fresh from the peer when the page opens (W-T94), then follow the normal feed.
- **W-117** **End meeting** opens a confirmation: title `End {meeting} for everyone?`, body W-T98, buttons **End
  meeting** (danger) and **Keep it running**. It runs W-101 and records W-A11 with `ended by admin`. Admins see no
  **Join** or **Manage** here.

### 12.2 Audit log

- **W-120** Events from both sites, newest first, in a table **Time**, **Site**, **User**, **Event**,
  **Details**. Each site keeps its own events; this tab combines them through `GET /internal/audit`.
- **W-121** Filters (accessible name `Filter events`): **From**, **To** (dates), **Site** (`Both sites`, `Site X`,
  `Site Y`), **Event** (`All events`, `Sign-ins`, `Meetings`, `Owners and room passwords`, `Admin actions`,
  `Peer calls`), **User or meeting** (placeholder `for example slee`, matches username, display name or meeting
  name). Default range: the last 7 days (proposed).
- **W-122** Paging: `Showing {a}–{b} of {total} events` with **Previous** and **Next** (nav accessible name
  `Pages`); 50 per page (proposed; Q-14). Merging two sites (proposed): ask each site for its first `page × size`
  matching events and its total, merge by time, slice the page.
- **W-123** **Export CSV** exports every event matching the current filters (not only the page), both sites,
  columns `TimeUtc` (ISO 8601), `Site`, `User`, `Username`, `Event`, `Details` (proposed), UTF-8 with header row,
  file name `meet-audit-{from}-{to}.csv` (proposed). Exporting is itself audit-logged (W-A23, proposed).
- **W-124** If a site can't be reached, the tab says so (W-T99) and shows only the other site's events.
- **W-125** Footnote W-T100. Passwords are never logged. Events older than the retention period are deleted
  automatically (retention set by security; Q-17).

### 12.3 Setup (read-only)

- **W-126** Intro W-T101. Nothing can be changed here.
- **W-127** **Sites** table: **Site** (with `this site`), **Address**, **Versions** (`Meet {version} · BBB
  {version}`), **Peer certificate expires**, **HTTPS certificate expires**. A date within 30 days of expiry is
  flagged and shows `· in {n} days`. Note W-T102. The peer's row comes from `GET /internal/setup`; if the peer is
  unreachable its row shows `Unavailable` (proposed).
- **W-128** **Meetings**: Live meetings per organiser (`{n}, at both sites together`), Meeting ends (`1 minute after
  the last person leaves`), If nobody joins (`Ends after 5 minutes`), Presentation upload (`One file, up to 30
  MB`), Recording (`Off, always`).
- **W-129** **Load levels**: Full at (`{p} people or {v} video streams`), Also full at (`CPU {c}% or memory
  {m}%`), Busy from (`{b}% of full`), Status checked (`Every 10 seconds; the other site every 15`), Site
  unavailable after (`45 seconds without a status`). Values come from configuration.
- **W-130** **Roles and sign-in**: Admins `{group}`, Organisers `{group}`, Everyone else `Any System O user can sign
  in and join`, Directory `System O Active Directory, over LDAPS`.

## 13. Audit events

*Doc › Admin page, Audit log; Doc › Data model (sketch), AuditLog.* Each row: time (UTC), site that recorded it,
user (AD GUID + username + display name, or `System`), event, meeting id (if any), details. **Never a password,
password attempt or hash.** The site that performs the action records it.

| Id | Event (shown) | Filter group | Recorded by | Details (example) |
| --- | --- | --- | --- | --- |
| W-A01 | `Signed in` | Sign-ins | home site | — |
| W-A02 | `Sign-in failed` | Sign-ins | home site | `Wrong password`, `Account locked`, `Password expired`, `Unknown user`, `Too many attempts` |
| W-A03 | `Password changed` | Sign-ins | home site | `Own System O password` |
| W-A04 | `Password change failed` (proposed) | Sign-ins | home site | `Wrong current password`, `Policy`, `Too many attempts` |
| W-A10 | `Meeting started` | Meetings | hosting site | `{name}, on site {site}` + ` (site {x} was full)` when placed by fallback |
| W-A11 | `Meeting ended` / `Meeting ended by admin` | Meetings | hosting site | `{name}, on site {site}`; how: `ended by an owner`, `ended in BBB`, `ended by BBB (empty)`, `found ended (backstop)` |
| W-A12 | `Owner added` | Owners and room passwords | hosting site | `{meeting}: {name}` |
| W-A13 | `Owner removed` | Owners and room passwords | hosting site | `{meeting}: {name}` |
| W-A14 | `Room password changed` | Owners and room passwords | hosting site | `{meeting}` |
| W-A15 | `Room password blocked` (proposed) | Owners and room passwords | hosting site | `{meeting}: too many wrong tries` |
| W-A20 | `Stopped new meetings` | Admin actions | site whose setting changed | `Site {site}. Running meetings carry on` |
| W-A21 | `Resumed new meetings` | Admin actions | site whose setting changed | `Site {site}` |
| W-A22 | (admin end is W-A11 `Meeting ended by admin`) | Admin actions and Meetings | hosting site | — |
| W-A23 | `Audit log exported` (proposed) | Admin actions | home site | filter summary |
| W-A30 | `Peer call failed` | Peer calls | calling site, user `System` or the acting user | `{call} to web app {site} {timed out | refused | error}`; `retried and succeeded` when so |

## 14. Security and data rules that the product depends on

- **W-140** Room passwords are stored only as hashes, only at the hosting site, only while the room exists
  (*Doc › Data model (sketch)*, Rooms). No page, peer response, log or audit row contains a room password.
- **W-141** Every peer call is mutual TLS with client certificates from the internal CA; nothing else may call the
  peer API (*Doc › Trust between the web apps*).
- **W-142** Room data is deleted as in W-103; Meetings history (id, hosting site, creator, name, started, ended)
  and the audit log are kept (audit only for the retention period).
- **W-143** Sign-in, change password, room password and owner search inputs are validated at the server boundary;
  client-side checks are for convenience only.

## 15. Text catalogue

Exact user-visible text. Rows marked (proposed) are not on the canvas or in the doc.

| Id | Where | Text |
| --- | --- | --- |
| W-T01 | Sign in, error | `That username or password isn't right. Check you're using your System O account, not your laptop account.` |
| W-T02 | Sign in, footer | `You're connected to site {home site}` |
| W-T03 | Rate limit (proposed) | `Too many tries. Wait a few minutes, then try again.` |
| W-T04 | Sign in, locked (proposed) | `Your System O account is locked. Wait a while, or contact the helpdesk.` |
| W-T05 | Sign in, after password change | `Password changed. Sign in with your new password.` |
| W-T20 | Change password, intro | `This changes your System O password, which you use for Meet. After a change you'll sign in again with the new password.` |
| W-T21 | Change password, expired | `Your password has expired. Choose a new one, then sign in again.` |
| W-T22 | New password help | `System O's password policy applies: length, complexity and not one you've used recently.` |
| W-T24 | Wrong current password | `Your current password isn't right. Several wrong tries lock your System O account for a while.` |
| W-T25 | Mismatch | `The two new passwords don't match. Type the new one again in both boxes.` |
| W-T26 | Policy | `The new password doesn't meet System O's password policy. Try a longer password you haven't used before.` |
| W-T27 | Other AD error (proposed) | `Your password couldn't be changed just now. Try again in a few minutes, or contact the helpdesk.` |
| W-T30 | Live now, empty, heading | `No meetings are running` |
| W-T31 | Live now, empty, text | `When someone starts a meeting it appears here.` |
| W-T32 | Search, no match (proposed) | `No live meetings match "{query}".` |
| W-T33 | Site down banner, heading | `Site {site} is unavailable` |
| W-T34 | Site down banner, text | `Meetings that were running there have ended. To carry on, start a new meeting; it will run on site {other}. People at site {site} can't reach Meet until their site is back.` |
| W-T40 | Room password, wrong | `That room password isn't right. Check it and try again. After several wrong tries you'll have to wait a few minutes.` |
| W-T41 | Room password, help | `If you don't have it, ask an owner of the meeting.` |
| W-T42 | Room password, blocked (proposed) | `Too many wrong tries for this meeting. Wait a few minutes, then try again.` |
| W-T43 | Meeting gone (proposed) | `That meeting has ended.` |
| W-T44 | Hosting site unreachable (proposed) | `Site {site} can't be reached right now. Try again in a moment.` |
| W-T50 | New meeting, intro | `Only a name and a room password are required. The meeting starts right away and shows in Live now.` |
| W-T51 | Room password help | `Everyone except owners enters it. Share it yourself; Meet doesn't send it.` |
| W-T52 | Other owners help | `Same rights as you: no password, moderator, can manage and end the meeting.` |
| W-T53 | Presentation help | `One file up to 30 MB (PDF, Office, OpenDocument, PNG or JPG). Opens as the first slides.` |
| W-T55 | Host on help | `Most people should leave this on Automatic. Sites that are full, unavailable or not taking new meetings can't be picked.` |
| W-T56 | New meeting footer | `Meetings are never recorded. The room is deleted when the meeting ends, about a minute after the last person leaves.` |
| W-T57 | Name missing (proposed) | `Enter a meeting name.` |
| W-T58 | Password missing or too short (proposed) | `Enter a room password of at least 4 characters.` |
| W-T59 | File too large (proposed) | `Choose a file of 30 MB or less.` |
| W-T60 | File type (proposed) | `This file type can't be used. Choose a PDF, Office, OpenDocument, PNG or JPG file.` |
| W-T61 | Cap panel, heading | `You already have {n} live meetings` |
| W-T62 | Cap panel, text | `End one before starting another. This limit keeps room on the servers for everyone.` |
| W-T70 | Start dialog, starting | `Starting your meeting` |
| W-T71 | Starting note | `This usually takes a few seconds. If you picked a site in Host on and it fills up first, Meet asks before using the other one.` |
| W-T72 | Ready, title | `Your meeting is ready` |
| W-T73 | Ready, text | `It's now in Live now for everyone signed in. You'll join as a moderator.` |
| W-T74 | Picked site full, title | `Site {picked} is now full` |
| W-T75 | Picked site full, text | `Site {picked}, which you picked in Host on, filled up after you opened this form, so your meeting hasn't started yet. Site {other} has room.` |
| W-T76 | No site, title | `No site can take it right now` |
| W-T77 | No site, text | `Site {picked} filled up after you opened this form, and site {other} {is unavailable | isn't taking new meetings}. Nothing was created. Your details are kept; try again in a few minutes.` |
| W-T78 | Failed, title | `Couldn't start the meeting` |
| W-T79 | Failed, text | `Neither site could start it just now, so nothing was created. Your details are kept; try again in a few minutes. If it keeps happening, contact the helpdesk.` |
| W-T82 | Manage, end confirm body | `All {n} people leave the meeting, and the room is deleted. To meet again, start a new meeting.` |
| W-T84 | Owners note | `At least one owner must stay. Someone removed while in the meeting keeps their role until they leave and join again.` |
| W-T85 | Change room password note | `People already in the meeting stay in. Anyone who joins after this needs the new password.` |
| W-T86 | Manage footer | `This room is deleted when the meeting ends. To meet again, start a new meeting.` |
| W-T90 | Admin, Sites intro | `New meetings go to the site the organiser picks, or to their home site on Automatic. Sites that are down, full or not taking new meetings are skipped.` |
| W-T91 | Stop confirm body | `Meetings already running there carry on, and organisers can't pick site {site} until you resume. Automatic sends new meetings to site {other}. Use this before maintenance.` (drop the Automatic sentence when the other site is already stopped) |
| W-T92 | Stop confirm warning | `Site {other} isn't taking new meetings either, so nobody will be able to start one.` |
| W-T93 | Stopped card note | `Stopped by {name} at {HH:mm}. Its {n} running meetings carry on; new meetings go to site {other}.` or, when the other is also stopped, `…carry on; site {other} isn't taking new meetings either, so nobody can start one.` |
| W-T94 | Live meetings footnote | `Meetings at site {other} are fetched from web app {other} when this page opens.` / site down: `Only site {site}'s meetings are listed while site {other} is unavailable.` |
| W-T95 | Peer card, unavailable | `No status from web app {site} for {duration}. Last seen at {HH:mm:ss}.` |
| W-T96 | Admin banner, peer down | `All new meetings are going to site {site} until site {other} is back.` |
| W-T97 | Peer change failed (proposed) | `Couldn't reach web app {site}, so nothing was changed. Try again in a moment.` |
| W-T98 | Admin end confirm body | `All {n} people leave the meeting, and its room is deleted. This can't be undone.` |
| W-T99 | Audit, site unreachable (proposed) | `Site {site} can't be reached, so only site {other}'s events are shown.` |
| W-T100 | Audit footnote | `Each site keeps its own events; this view combines both. If a site can't be reached, the page says so and shows only the other site's events. Passwords are never logged. Events older than the retention period are removed automatically.` |
| W-T101 | Setup intro | `Read-only. These come from each web app's configuration, set when it's deployed. Changing one, or adding a site, goes through a change request to the infrastructure team.` |
| W-T102 | Setup certificate note | `If a peer certificate expires, the two sites stop seeing each other: each one then shows and starts only its own meetings. Renew it at least 30 days ahead.` |

## 16. Known discrepancies

| Topic | Doc says | Canvas / GL says | Resolution |
| --- | --- | --- | --- |
| Who records "Stopped new meetings" | The target site saves and audit-logs (*Doc › Peer API (sketch)*) | *Canvas › AdminAudit* shows the row under the acting admin's site Y for site X | Doc wins: the target site records it; the Site column is the recording site (W-115). |
| Cap panel links | Join and Manage (*Doc › Live meetings per organiser*) | *GL comparison* says "Rejoin" | Doc wins. |
| Origin metadata | `meta_bbb-origin=Meet` | *GL comparison* writes `meet` | Doc wins: `Meet`. |
| Who's-in truncation | Lists each person | *Canvas › Room* shows 4 and `And 10 more.` | Canvas is a sample; W-92 default of 20 (Q-12). |
| Admin live meetings / audit page size | Not stated | Canvas shows `Showing 3 of 10` and 10 events per page | Canvas is a sample; W-116 shows all, W-122 uses 50 (Q-14). |
| Resume confirmation | Confirmation described only for Stop | Canvas resumes at once | W-114: no confirmation on Resume (Q-7). |
| Site choice UI | "Host on" dropdown with a load bar per site | Canvas page "Site choice (options)" has A, B, C | Option B is built (W-73). |

## 17. Open questions

Each has a default. An implementer proceeds on the default and flags it in the PRP's *Deviations* if it matters.

| # | Question | Default | Decided by |
| --- | --- | --- | --- |
| Q-1 | Sign-in method: LDAPS form or AD FS? (*Doc › Web app questions*) | LDAPS sign-in form (W-21). | you |
| Q-2 | Which AD groups map to admin and organiser? | Configurable; defaults `Meet-Admins` and `Meet-Organisers` (*Canvas › AdminSetup*). | you |
| Q-3 | Does the admin role imply organiser? | No; roles are additive and separate (W-11). | you |
| Q-4 | Are admins exempt from the 2-meeting cap? | No (W-43). | you |
| Q-5 | Session lifetime and idle timeout. | 8 h absolute, no idle timeout, no "remember me" (W-27). | you / security |
| Q-6 | Should a locked account get its own message (reveals that the account exists)? | Yes, W-T04, because lockout is only reached with a real account name. | security |
| Q-7 | Does Resume new meetings need a confirmation? | No (W-114). | you |
| Q-8 | Room password length rules. | 4–128 characters, no complexity rule (W-70). | you |
| Q-9 | Virus-scan presentation uploads? (*Doc › Web app questions*) | No scanner in v1; type, signature and size checks only, as an accepted risk. If ClamAV is chosen, someone must own signature updates. | you / security |
| Q-10 | End the meeting when no owner is left (`endWhenNoModerator`)? (*Doc › Meeting screen › To decide*) | No. | you |
| Q-11 | Keep BBB's Learning Dashboard? (*Doc › Meeting screen › To decide*) | Off: add `learningDashboard` to `disabledFeatures`. | you |
| Q-12 | How many people does Who's in the room show before `And {n} more.`? | 20 (W-92). | you |
| Q-13 | Load threshold values. | Full at 120 people or 40 video streams; CPU or memory 85%; Busy from 60% (*Canvas › AdminSetup*); replace after the load test. | you (sizing) |
| Q-14 | Admin live meetings paging; audit page size. | Live meetings: all rows. Audit: 50 per page. | you |
| Q-15 | UI languages other than English? (*GL comparison*) | English only, strings in `.resx`. | you |
| Q-16 | Display time zone for users at X, Y and Z. | One configured zone per deployment (default the VM's zone), 24-hour clock. | you |
| Q-17 | Audit log retention. | 365 days, configurable, until security sets it (*Doc › Requests to other teams*). | security |
| Q-18 | Can an admin join any meeting as moderator (GL "server rooms")? | No. Admins join like anyone else (W-15). | you |
| Q-19 | Maintenance banner and helpdesk/accessibility links (*GL comparison › Worth adding to v1*, items 6–7)? | Not in v1; the site-down banners are the only banners. Helpdesk is named in texts without contact details. | you |
| Q-20 | Site-wide defaults or locks for mute and waiting room (*GL comparison › Worth adding to v1*, item 4)? | Not in v1. The organiser's two checkboxes on New meeting are the only control (form defaults: mute on, waiting room off); there are no `Meet:` config keys for defaults or locks, and Setup shows none. | you |
| Q-21 | Confirm or trim the first-version feature list (*Doc › Features for the first version*). | Build everything in this spec; nothing in "Not in v1" (scheduling, calendars, email invitations, per-room branding, guest-only rooms). | you |
| Q-22 | Does BBB 3.0 sign the `meetingEndedURL` callback? (*Doc › BBB API client*) | Assume not; rely on Meet's own single-use token (W-102). Confirm in the lab. | lab test |

## 18. External dependencies (not tasks)

Owned outside the PRPs (*Doc › Setup checklist*; *Doc › Requests to other teams*). PRPs depend on them; they never
schedule them.

| Dependency | Owner | Needed for |
| --- | --- | --- |
| Confirm sign-in method (Q-1) | you | §4 |
| Name the admin and organiser AD groups (Q-2) | you | §3 |
| Confirm or trim the first-version feature list (Q-21) | you | whole spec |
| Admin and organiser groups, read-only service account, test users, a System O DC reachable on LDAPS 636 at each site | System O AD team (requested by you) | §3, §4, §5, owner search |
| System O accounts for every user at X, Y and Z, joiners and leavers, password policy, lockouts, helpdesk resets | System O AD team | §4, §5 |
| Lab AD domain controller with test users and both groups | infra | lab testing of §3–§5 |
| Server certificates for `meet`, `x`, `y`, `webapp-x`, `webapp-y`; client certificates for the peer API | security | W-127, W-141 |
| Audit log retention (Q-17) | security | W-125 |
| Virus-scanning policy (Q-9) | you / security | W-72 |
| Sizing estimate and load test for thresholds (Q-13) | you / test | W-74 |
| DNS views resolving `meet.bbb.internal` to each site's own VM | network; XA, YA, ZA | W-1 |

## 19. Traceability

| Area | Rules | Doc section | Canvas |
| --- | --- | --- | --- |
| Roles | W-10 – W-17 | Users and roles; Signing in with System O's AD | AdminSetup |
| Sign in | W-20 – W-28 | User flows › 1 | Main |
| Change password | W-30 – W-36 | User flows › 7 | ChangePassword |
| Cap | W-40 – W-43 | Live meetings per organiser | NewRoom (`atLimit`) |
| Live now | W-50 – W-59 | Rooms; Live now | Home, RoomsSiteDown |
| Join | W-60 – W-68 | User flows › 3, 4; Trust between the web apps | AccessCode |
| New meeting | W-70 – W-75 | User flows › 2; Choosing a site | NewRoom, SiteChoiceB |
| Start dialog | W-80 – W-89 | User flows › 2; Meetings; BBB API client | NewRoom (`startState`, `siteLoad`) |
| Manage meeting | W-90 – W-99 | Managing a live meeting | Room |
| End and delete | W-100 – W-106 | Meetings; User flows › 5 | FlowMap |
| Admin | W-110 – W-130 | Admin page | Admin, AdminAudit, AdminSetup, AdminSiteDown |
| Audit | W-A01 – W-A30 | Admin page; Data model (sketch) | AdminAudit |
