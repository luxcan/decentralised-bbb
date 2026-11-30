# Greenlight v3 vs Meet: what to adopt

Basis: the verified Greenlight v3 inventory (master branch, fetched 2026-11-30; the release tag was not re-checked) and the Web App tab of `C:\Users\taton\Documents\GitHub\DecentralisedBBB\docs\architecture.html`.

GL = Greenlight. Source keys [S1]–[S20] are listed at the end.

## 1. Feature comparison

| Area | Greenlight v3 | Our design | Gap? | Rec. | Why |
|---|---|---|---|---|---|
| **Sign-in** | Local email/password accounts, with an optional 7-day "extend session" cookie [S1] | AD over LDAPS only | No | Skip | Local accounts conflict with AD-only sign-in |
| Sign-in | Exactly one OIDC provider. LDAP is only possible through a Keycloak broker [S2][S3] | Direct LDAPS bind | No | Skip | We already do natively what GL needs Keycloak for |
| Sign-in | hCaptcha on sign-up and sign-in [S4] | Account lockout and rate limiting | No | Skip | Calls an external service, which the air gap blocks. Lockout and rate limiting already cover this |
| Sign-in | Session lifetime of 1 day by default or 7 days extended (OIDC only) [S5] | Not specified | Yes | Adapt | Set a fixed lifetime (for example one working day) with no "remember me", and rotate the session on password change as GL does [S20] |
| **Registration** | Open, invite or approval sign-up; allowed email domains; default role; role mapping by email suffix; resync on login [S6][S7][S8][S2] | AD groups map to Admin, Organiser and Participant | No | Skip | AD is the single source of users and roles. The closest match to "resync on login" is re-reading groups and display name at each sign-in, which we already do |
| Registration | AllowNameUpdate setting. External users can never rename themselves [S9] | Display name comes from AD | No | Skip | Same rule as GL applies to its external users |
| **Email** | Verification, password reset, invitations, admin notice of new sign-ups [S1][S10][S11] | No mail server; forgotten passwords go to the helpdesk | No | Skip | No SMTP |
| **Account** | Profile with avatar, language and name; change password (local accounts only); delete own account [S9] | Change own AD password, including when expired at sign-in | Partly | Skip | GL cannot change an external user's password at all. We go further. Avatars and account deletion make no sense for AD accounts |
| **Roles** | Admin, User and Guest, plus custom roles with per-permission toggles [S12] | Three fixed roles from AD groups | No | Skip | Custom roles would duplicate AD group management |
| Roles | RoomLimit per role (default 100) [S12][S13] | No limit | Yes | Adapt | Cap concurrent live meetings per organiser (for example 2) to protect site capacity |
| **Rooms** | Persistent rooms. Every user gets a default room. Rooms can be renamed and deleted [S13] | One-off rooms deleted when the meeting ends | No | Skip | One-off rooms are a core decision |
| Rooms | Room list: own and shared rooms, online first, searchable [S13] | Live now: every running meeting at both sites | Partly | Adapt | Add a search box (name, owner), put my meetings first, auto-refresh |
| Rooms | Live join page over ActionCable; polls until the meeting starts [S14] | Our meetings start at creation | Partly | Adapt | No waiting is needed, but Live now should update live (poll or SignalR) |
| Rooms | Presentation pre-upload: one file per room, 30 MB, Office/PDF/image types, optional ClamAV scan [S15] | Not in the web app (in-meeting upload only) | Yes | Adapt (optional) | Add an optional file on New meeting, passed to BBB as the preloaded presentation. ClamAV in the air gap needs offline signature updates, so decide the scanning policy first |
| Rooms | Server tags for Scalelite routing [S16] | Own placement on the owner's home site with failover | No | Skip | Our peer routing replaces this |
| **Room settings** | Mute on join; moderator approval (waiting room) [S17] | Mute on join; BBB waiting room | No | — | Already matched |
| Room settings | "Allow any user to start", "All users join as moderators", "Require sign-in" [S17] | Meeting starts at creation; owners are moderators; everyone is signed in | No | Skip | None of these apply to one-off, signed-in rooms. "All moderators" would undo the owner model |
| Room settings | Generated viewer and moderator access codes [S18] | One required room password; owners skip it | No | Skip | Our "other owners" replaces GL's moderator code, and a moderator code would hand out moderator rights without AD identity |
| Room settings | Shared access: shared users have the owner's rights [S19] | Other owners with equal rights, chosen at creation | Partly | Adapt | Allow adding and removing owners from Manage meeting while the meeting is live, using an AD user search |
| **Sharing** | Friendly room links (xxx-xxx-xxx-xxx) and share URL [S20] | No links | No | Skip | Conflicts with "nothing to share in advance" |
| **Meeting** | Sends the meetingEndedURL callback (JWT) and meta_bbb-origin/context metadata on create [S16] | Polls getMeetings every ~10 s | Yes | Adopt | A signed meetingEndedURL removes the room from Live now at once, with polling kept as a backstop. The meta_bbb-origin=meet, site and room-name metadata help BBB-side operations |
| Meeting | moderatorOnlyMessage containing the join URL and access code [S16] | No links | No | Skip | It would expose a link, or the password, in BBB |
| **Recording** | Recordings list, five visibilities, recording-ready callback, admin management [S21][S22] | Permanently off | No | Skip | Recording is permanently off |
| **Admin** | Manage users: create, invite, approve, ban, delete [S23] | AD manages accounts | No | Skip | Disabling an account in AD replaces banning |
| Admin | Server rooms: admins see all rooms and can open, start, join or delete them [S24] | All live meetings and End meeting; health cards | Partly | Adapt (decide) | Our design gives Admin no "Join" on someone else's meeting. Decide whether to add it, as moderator and audit-logged |
| Admin | Room configuration: for each option, Enabled / Default / Optional / Disabled [S25] | Not specified | Yes | Adapt | Site-wide defaults and locks for Mute on join and Waiting room (config file or Admin page), applied to the New meeting form |
| Admin | Maintenance banner text; Terms, Privacy, Accessibility and Help links [S26] | Site-down banners only | Yes | Adopt | An admin-set maintenance banner, plus configurable helpdesk and accessibility links. All are internal URLs, so they are safe in the air gap |
| Admin | Site settings: brand colour and logo upload [S27] | Fixed Meet logo and dark logo | No | Skip | Per-room branding is out of v1. A fixed logo is enough |
| Admin | Multi-tenancy by subdomain [S28] | One app per site with a peer API | No | Skip | Not our model |
| **i18n** | 25 UI locales, per-user language [S29] | Not specified | Yes? | Adapt (later) | Keep strings in .resx resource files so translation is possible later. Confirm whether users need anything other than English |
| **Ops** | S3 or GCS storage, ClamAV, subpath hosting, rake admin:create, remote logging [S30] | Local data disk, audit log, admins from AD groups | No | Skip | Cloud storage is unavailable in the air gap. Admins come from AD, so there is no bootstrap admin. ClamAV is covered under presentation pre-upload |

## 2. Worth adding to v1

1. **meetingEndedURL callback plus origin metadata** (Rooms – Live now): BBB calls the hosting web app with a signed token and the room disappears at once. The 10 s poll stays as a backstop.
2. **Live now search, "mine first" and auto-refresh** (Rooms – Live now): a name/owner filter, meetings I own at the top, and live updates over polling or SignalR.
3. **Concurrent meeting cap per organiser** (New meeting): over the cap, show "You already have N live meetings" with links to Rejoin.
4. **Site defaults and locks for meeting settings** (New meeting, Admin): Mute on join and Waiting room each take Enabled / Default / Optional / Disabled. A locked option shows as a disabled toggle.
5. **Add or remove owners while live** (Manage meeting): an AD user search adds an owner, and the change is audit-logged. A newly added owner skips the room password.
6. **Maintenance banner** (Admin; all pages): an admin sets the text, and it shows beside the existing site-down banners.
7. **Helpdesk and accessibility links** (Change password, sign-in, footer): a configurable "Forgot your password? Contact the helpdesk" line with contact details, and an accessibility statement link.
8. **Optional presentation on New meeting** (New meeting), only if the virus-scanning policy is settled: a single file of at most 30 MB in GL's file types, sent as the preloaded presentation.

Also decide, without adding it by default: an Admin "Join" on any live meeting (Admin page), like GL's server rooms [S24].

## 3. Things we do that Greenlight doesn't

- Direct AD/LDAPS sign-in. GL v3 has no LDAP and needs a Keycloak broker [S3].
- Changing your own AD password in the app, including when it expired at sign-in. GL refuses password changes for external users [S2].
- Roles taken from AD groups at sign-in. GL uses its own database roles or email-suffix mapping [S8].
- One-off rooms with nothing persistent and no links. GL rooms are persistent, with link-based sharing [S13][S20].
- A Live now view across two sites, with cross-site placement and failover over a mutual-TLS peer API. GL's closest feature is server tags through Scalelite [S16].
- Admin health cards per site (BBB health, meetings, people, video streams, CPU, memory) and site-down banners. GL has no BBB health view.
- Room password plus owners as the only moderators, with the waiting room mapped to BBB guest=true for everyone except owners.
- Recording turned off at the protocol level (`record=false`, `allowStartStopRecording=false`).
- An audit log of sign-ins, meetings and password changes, and meeting history kept after the room is deleted.

## 4. Facts marked unsure

These come from the GL inventory, which lists them as "likely" or "not re-checked":

- The release tag was not re-checked. All facts come from the master branch.
- Password reset: the route paths were not checked, and the feature itself is only "likely" [S10].
- Activation email: whether it can be resent from /verify.
- The default room name format ("<name>'s Room") and the bare /<friendly_id> redirect.
- Built-in roles: whether they can be deleted, and whether v2 role colours were dropped [S12].
- Room list: shared badges, participant counts and recordings count [S13].
- Shared access: user search rules (minimum 3 characters, excluding the owner and existing shares) [S19].
- Access codes: the 6-character format, and whether forced-on codes are auto-generated [S18][S25].
- Recordings: page sizes, sort options, rename syncing to meta_name, Protected visibility rules and one-time links [S21][S22].
- Manage users: tab names and actions (only statuses and admin-create were re-checked) [S23].
- Server rooms: columns and search fields [S24].
- Profile: avatar size and layout [S9].
- Branding: hex defaults and whether the dark colour is derived [S27].
- Placement of the legal and help links and the maintenance banner (footer, dropdown or header) [S26].
- Absence of dark mode (not exhaustively checked).
- Whether avatars are passed to BBB [S16].
- v2 migration details.

On our side, the design does not specify:

- the sign-in session lifetime
- whether an Admin can join any meeting
- the UI language requirement

## Sources

- S1 https://github.com/bigbluebutton/greenlight/blob/master/app/models/user.rb
- S2 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/external_controller.rb
- S3 https://github.com/bigbluebutton/greenlight/blob/master/sample.env
- S4 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/users_controller.rb
- S5 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/admin/site_settings/settings/Settings.jsx
- S6 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/admin/site_settings/registration/Registration.jsx
- S7 S4 (allowed domains)
- S8 https://github.com/bigbluebutton/greenlight/blob/master/app/services/user_creator.rb
- S9 S4 (AllowNameUpdate, profile)
- S10 S1 (reset token, verification)
- S11 https://github.com/bigbluebutton/greenlight/blob/master/app/models/invitation.rb and https://github.com/bigbluebutton/greenlight/blob/master/db/data/20231117151542_add_email_on_sign_up_permission.rb
- S12 https://github.com/bigbluebutton/greenlight/blob/master/db/data/20220531182437_populate_roles.rb and https://github.com/bigbluebutton/greenlight/blob/master/db/data/20220721145933_populate_role_permissions.rb
- S13 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/rooms_controller.rb
- S14 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/rooms/room/join/JoinCard.jsx
- S15 https://github.com/bigbluebutton/greenlight/blob/master/config/application.rb
- S16 https://github.com/bigbluebutton/greenlight/blob/master/app/services/meeting_starter.rb
- S17 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/rooms/room/room_settings/RoomSettings.jsx
- S18 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/meetings_controller.rb
- S19 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/shared_accesses_controller.rb
- S20 https://github.com/bigbluebutton/greenlight/blob/master/app/models/room.rb (session rotation on password change: S4)
- S21 S2 (recording callbacks)
- S22 https://github.com/bigbluebutton/greenlight/blob/master/app/models/recording.rb
- S23 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/admin/users_controller.rb
- S24 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/admin/server_rooms/ServerRoomRow.jsx
- S25 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/admin/room_configuration/RoomConfigRow.jsx
- S26 https://github.com/bigbluebutton/greenlight/blob/master/app/javascript/components/admin/site_settings/administration/Administration.jsx
- S27 https://github.com/bigbluebutton/greenlight/blob/master/db/data/20220713143528_populate_site_settings.rb
- S28 https://github.com/bigbluebutton/greenlight/blob/master/app/controllers/api/v1/admin/tenants_controller.rb
- S29 https://docs.bigbluebutton.org/greenlight/v3/customize/
- S30 https://docs.bigbluebutton.org/greenlight/v3/install/

Our design: `C:\Users\taton\Documents\GitHub\DecentralisedBBB\docs\architecture.html`, Web App tab: features table, data model and "Meeting screen (BBB client)".