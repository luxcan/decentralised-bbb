# UI conventions — Razor Pages, design tokens, plain JavaScript

How the Meet web app looks and behaves in the browser: the screen list, page layout, design tokens,
components, accessibility rules, and how the static canvas prototype becomes Razor Pages with a little plain
JavaScript and no Node.js toolchain.

Sources:
- The canvas prototype `design/meet-canvas/*.dc.html` and `design/meet-canvas/canvas.json`. All 15 boards
  were read for this document. Their markup, inline styles and `renderVals()` scripts give exact wording,
  sizes, colours and state rules.
- The design doc `docs/architecture.html`. Most citations are to the Web App tab: "What the web app is",
  "Users and roles", "Rooms", "Live now", "Live meetings per organiser", "Managing a live meeting", "Meetings",
  "Admin page", "User flows" 1–7, "Routing and status sharing" with "Choosing a site for a new meeting",
  "Peer API (sketch)", "Meeting screen (BBB client)" and "Technology choices". From the Architecture tab:
  "Security architecture" › "Application (web app)" and "What we need from Systems XA, YA and ZA".
- `docs/greenlight-comparison.md`, sections 2 ("Worth adding to v1") and 4 ("Facts marked unsure").

Words: "MUST", "MUST NOT" and "SHOULD" are normative. PRPs and tests cite the rule ids `U-n`. A detail
that neither the design doc nor the canvas settles is marked **(proposed)**. It stays the default until the
matching open question (section 16) is closed. File, class and route names here are **(proposed)**.
`PRPs/ai_docs/contracts.md` is the authority for names and owning PRPs and wins where it differs.

Authority when sources disagree:
1. The agreed product rules (section 1) and the design doc's Web App tab decide behaviour.
2. The canvas decides visual detail and wording.
3. This file fills gaps, marked (proposed).

Section 15 lists the known conflicts between the canvas and the doc, and which source wins.

---

## 1. Product rules the UI must show

These rules are agreed, and the canvas shows them. No UI rule in this file may contradict them.

| # | Rule | Where it shows |
| --- | --- | --- |
| P-1 | A room is one-off. It exists only while its meeting runs and is deleted when the meeting ends. Rooms have no links. | Live now, New meeting footer note, Manage meeting note |
| P-2 | Live now lists the running meetings at both sites. | Rooms page |
| P-3 | Every room has a password. Owners (there can be several, all equal) skip it and join as moderator. Everyone else enters it in a dialog over Live now and joins as viewer. | Live now cards, room password dialog |
| P-4 | Every card has a Join button. Owner cards also have an OWNER ribbon and a Manage button. | Live now cards |
| P-5 | New meeting is a two-column form. It also has a start dialog and a cap of 2 live meetings per organiser (meetings they created). | New meeting |
| P-6 | Manage meeting has the who's-in list (name and role), add and remove owners, change the room password, and End meeting for everyone with a confirm. | Manage meeting |
| P-7 | Mute and the waiting room are changed inside BBB. Join opens BBB in the same tab. | Manage meeting settings list, every Join |
| P-8 | Change password is a dialog that goes through AD over LDAPS. An expired password opens it at sign-in. | Account menu, sign-in |
| P-9 | Admin has three tabs. Overview has site cards, Stop and Resume new meetings, and live meetings with End. Audit log covers both sites, with filters, paging and CSV export. Setup is read-only. | Admin |
| P-10 | Recording is never on. | New meeting footer note, Manage meeting settings, Setup |

---

## U-1 Screen inventory

`canvas.json` places the boards on four pages: Screens, Site down, Flow map, and Site choice (options). Each
board's `data-props` holds the "state tweaks": prototype switches that show each state. Every listed state
MUST be reachable in the real app, from real data.

| Screen | Canvas file (board title) | State tweaks in the canvas | Opened from | Doc section |
| --- | --- | --- | --- | --- |
| Sign in | `Main.dc.html` ("Sign in") | `showError` (wrong username or password), `passwordChanged` (success status after a password change) | Any page while signed out; Sign out; after a password change | User flows › 1. Sign in |
| Rooms – Live now | `Home.dc.html` ("Rooms – Live now") | `roomPassword`: Closed / Open / Wrong password; `isOrganiser` (shows New meeting); `meetings`: Some running / None running (empty state) | Brand link, Rooms nav, BBB `logoutURL`, after End | Live now; User flows › 1, 3 |
| Room password dialog | `AccessCode.dc.html` ("Room password (dialog over Live now)") | The same board as Home, with `roomPassword` set to Open by default | A non-owner's Join on a card | Live now; User flows › 3, 4 |
| New meeting | `NewRoom.dc.html` ("New meeting") | `atLimit` (cap notice, Start disabled); `startState`: Form / Starting / Ready / Site Y now full / Failed; `siteLoad`: Normal / Site Y full / Site X not taking new meetings / Site X unavailable. The "Site Y now full" state turns into "No site can take it right now" when the other site is also unavailable or not taking new meetings | New meeting button (organisers only) | User flows › 2; Live meetings per organiser; Choosing a site for a new meeting |
| Manage meeting (owner) | `Room.dc.html` ("Manage meeting (owner)") | `changingPassword` (inline change-password form). The End confirm panel opens from its button | Manage on an owner card; Manage link in the cap notice | Managing a live meeting |
| Admin – Overview | `Admin.dc.html` ("Admin – Overview") | `siteX`: Accepting / Confirm stop / Not taking new meetings. The End-meeting alertdialog opens from a row button; the "both sites stopped" warning appears when the other site is already stopped | Admin nav (admins only) | Admin page |
| Admin – Audit log | `AdminAudit.dc.html` ("Admin – Audit log") | None (one static state) | Admin tabs | Admin page › Audit log |
| Admin – Setup | `AdminSetup.dc.html` ("Admin – Setup") | None. The certificate-expiry warning pill is drawn on site Y | Admin tabs | Admin page › Setup |
| Change password dialog | `ChangePassword.dc.html` ("Change password (dialog from the account menu)") | `expired` (bare page behind the dialog, info notice, Cancel goes to sign in); `error`: None / Wrong current password / Passwords don't match / Policy | Account menu; sign-in when the password has expired | User flows › 7. Change password |
| Rooms while a site is down | `RoomsSiteDown.dc.html` ("Rooms while site X is down", Site down page) | `roomPassword`: Closed / Open / Wrong password | Same as Rooms | User flows › 6. When a site is down |
| Admin while a site is down | `AdminSiteDown.dc.html` ("Admin while site X is down", Site down page) | None. The End alertdialog opens from a row | Same as Admin | User flows › 6; Admin page |
| User flows | `FlowMap.dc.html` (Flow map page) | Reference only. Not built | — | User flows |
| Site choice A, B, C | `SiteChoiceA/B/C.dc.html` (Site choice page) | Design options for "Host on". **B (dropdown with load strip) was chosen**: it is the one used in `NewRoom.dc.html` and in User flows › 2. A (radio cards) and C (automatic, with a Change button) MUST NOT be built | — | User flows › 2 |

**U-1.1** Every canvas board above that is not reference-only MUST have a Razor page or partial
(section U-14). Each tweak state is the acceptance list for that screen's PRP.

**U-1.2** The canvas is drawn for a user at site Y ("You're connected to site Y", "this site" on Site Y). Site
names, "this site" and "your site" MUST come from configuration and the signed-in user's home site, never be
hard-coded.

---

## U-2 Pages and routes (proposed)

The doc fixes only `https://meet.bbb.internal/` as the Rooms page (it is BBB's `logoutURL`; see "Meeting
screen (BBB client)" › Leaving). The other routes are proposed.

| Route | Page | Who | Layout |
| --- | --- | --- | --- |
| `/` | Rooms – Live now (`Pages/Index.cshtml`) | Any signed-in user | Shell |
| `/Account/SignIn` | Sign in | Anonymous | Bare |
| `/Account/SignOut` | POST only. Ends the session and redirects to Sign in | Signed in | — |
| `/Account/ChangePassword` | Standalone change-password page: used when the password has expired, and as the no-script fallback of the dialog | Signed in, or holding a pending "must change" sign-in | Bare when expired, Shell otherwise |
| `/Meetings/New` | New meeting | Organisers | Shell |
| `/Meetings/{id:guid}/Manage` | Manage meeting | Owners of that meeting | Shell |
| `/Admin` | Admin – Overview | Admins | Shell + admin tabs |
| `/Admin/Audit` | Admin – Audit log | Admins | Shell + admin tabs |
| `/Admin/Setup` | Admin – Setup | Admins | Shell + admin tabs |

**U-2.1** A page the user's role does not allow MUST return 403 (or redirect to Sign in when signed out). It
MUST NOT render a disabled version of the page.

**U-2.2** Page titles MUST be `Meet – <page>`, with an en dash, as in the canvas `<title>`s: "Meet – Sign in",
"Meet – Rooms", "Meet – New meeting", "Meet – <meeting name>" on Manage, "Meet – Admin", "Meet – Audit log",
"Meet – Setup", "Meet – Change password". BBB's own tab title "Meet – room name" uses the same pattern
("Meeting screen (BBB client)" › Branding).

---

## U-3 Page layout

### U-3.1 Shell (every signed-in page except the expired-password page)

| Part | Spec (from the canvas) |
| --- | --- |
| Page | `body` background `--meet-page` #F4F5F7, text `--meet-text` #1B1F24, font stack in U-5.2 |
| Header | `<header>`, white background, 1 px bottom border `--meet-border` #D8DCE1. Inner row: max width **1120 px**, centred, padding 8 px 24 px, min height **56 px**, flex with wrap, gap 8 px 24 px |
| Brand | A link to `/`: a 22 px camera glyph in `--meet-accent` + "Meet", 18 px / 700, text colour, no underline |
| Main nav | `<nav aria-label="Main">`, grows to fill (`flex: 1 1 auto`), gap 4 px. Items: **Rooms**, and **Admin** for admins only. Each item is 40 px min height, padding 0 12 px, radius 6, 15 px. The current item has `aria-current="page"`, background `--meet-accent-subtle` #E8EFFA, text `--meet-accent-strong` #174A96, weight 600 |
| Account menu | At the right end. See U-4 |
| Main | `<main>`, max width **1120 px** (New meeting: **1040 px**), centred, padding 32 px 24 px 48 px, a flex column with gap **24 px** (Admin pages: **32 px**) |
| Footer | None in the canvas (open question Q-17) |

**U-3.2 Page heading block.** Subpages (New meeting, Manage meeting) start with a column (gap 6 px) holding a
back link "Rooms" (14 px link) above the `<h1>`, then an optional lead paragraph (15 px / 22 px,
`--meet-text-muted`). Top-level pages (Live now, Admin) have no back link. Each page MUST have exactly one
`<h1>`.

**U-3.3 Current nav item.** Rooms stays the current item on Live now, New meeting and Manage meeting. Admin is
the current item on all three Admin tabs.

**U-3.4 Admin sub-navigation.** Below the `<h1>Admin</h1>`: `<nav aria-label="Admin sections">` with links
**Overview · Audit log · Setup**, separate pages (not ARIA tabs). Each link is 44 px min height, padding 0 14 px,
15 px. The nav has a 1 px bottom border #D8DCE1, and each link has `margin-bottom: -1px`. The current link
has `aria-current="page"`, a 3 px bottom border `--meet-accent`, text `--meet-accent-strong` and weight 600.
The other links have a 3 px transparent border.

**U-3.5 Bare layout** (Sign in; the expired-password page):
- Sign in: a full-height column, centred both ways, padding 48 px 16 px, gap 24 px. On top, the brand
  (28 px glyph + "Meet", 24 px / 700, not a link). Then a `<main>` card: max width **420 px**, white,
  1 px #D8DCE1 border, radius 8, padding 32 px, gap 20 px, `<h1>` "Sign in" at 22 px / 600. Below it, a
  13 px muted line: "You're connected to site Y".
- Expired password: the brand alone, centred, 40 px from the top, then the Change password dialog (U-9) over
  it. No nav and no account menu ("User flows › 7": "without the rest of Meet behind it").

**U-3.6 Widths.** The canvas uses no media queries. Layouts MUST wrap through `flex-wrap` and
`repeat(auto-fit, minmax(min(<n>px, 100%), 1fr))` grids, with these minimum track sizes:

| Grid | Min track | Gap |
| --- | --- | --- |
| Live now cards | 320 px | 16 px |
| New meeting columns | 380 px (gap 24 px row, 40 px column) | — |
| Manage meeting main / aside | flex `999 1 560px` / `1 1 280px` | 24 px |
| Who's in list | 220 px | 4 px 24 px |
| Admin site cards, Setup cards | 420 px | 16 px |
| Audit filters | 170 px | 12 px |

**U-3.7** The page MUST NOT scroll sideways at 320 CSS px. The one exception is tables: they scroll inside
their own card (U-10).

---

## U-4 Account menu

From `Home.dc.html` (identical on every shell page).

| Part | Spec |
| --- | --- |
| Element | `<details class="meet-menu">` with `<summary>`. The disclosure marker is hidden (`summary{list-style:none}` and `::-webkit-details-marker{display:none}`) |
| Summary | `aria-label="Account menu for <display name>"`. A 32 px round avatar (`--meet-accent` background, white initials at 13 px / 700, `aria-hidden`), the display name (14 px / 600) and a 14 px chevron (`aria-hidden`). Min height 40 px, pill radius |
| Panel | Absolutely positioned under the right edge (`top: calc(100% + 6px)`), 240 px wide, white, 1 px #D8DCE1 border, radius 8, shadow `--meet-shadow-menu`, padding 6, `z-index` 10 |
| Panel header | Display name (14 px / 600). Under it, "<username> · signed in at site <home>" (13 px, muted), then a 1 px #E4E7EB bottom rule |
| Items | **Change password** (key icon) and **Sign out** (exit icon). Each is 40 px min height, padding 0 10 px, radius 6, 14 px, with a 16 px muted icon. Hover: background #F4F5F7 |

**U-4.1** Change password MUST be a link to `/Account/ChangePassword`. Script intercepts it and opens the
dialog over the current page (U-9.6), so the link still works without script.

**U-4.2** Sign out MUST be a `<form method="post">` with an anti-forgery token, styled like a menu item. It
MUST NOT be a GET link as in the canvas, because sign-out changes state. (proposed)

**U-4.3** Escape and a click outside MUST close the open menu, and Escape returns focus to the summary. This
takes a few lines of `site.js`; `<details>` gives no Escape handling on its own. (proposed)

**U-4.4** Initials are the first letters of the first and last words of the AD display name, upper-cased.
(proposed)

---

## U-5 Design tokens

All tokens are CSS custom properties on `:root` in `wwwroot/css/site.css`. **No hex literal may appear
outside the token block** (a test enforces it, see U-15). The token names are (proposed). The values are
taken from the canvas.

### U-5.1 Colours

| Token | Hex | Meaning and use |
| --- | --- | --- |
| `--meet-accent` | #1F5FBF | Primary action: primary buttons, links, brand glyph, avatar, owner card border and OWNER ribbon, checkbox `accent-color`, current admin-tab underline, spinner arc, focus ring (U-5.6) |
| `--meet-accent-strong` | #174A96 | Link hover, current nav text, current admin-tab text, owner chip text |
| `--meet-accent-subtle` | #E8EFFA | Current nav background, owner chip background, info notice background |
| `--meet-info-border` | #A9C1E8 | Info notice border |
| `--meet-info-text` | #123B78 | Info notice text ("Your password has expired…") |
| `--meet-text` | #1B1F24 | Body text, headings, secondary button text |
| `--meet-text-secondary` | #3D444C | Body text inside dialogs and confirms, load-strip labels, Setup lead, site-down bullet text |
| `--meet-text-muted` | #59616B | Hints, meta lines, captions, `<dt>`, table headers, "Optional", status age, icons in menus |
| `--meet-text-disabled` | #858E99 | Text of a disabled secondary button (Previous on page 1) |
| `--meet-page` | #F4F5F7 | Page background; menu item hover |
| `--meet-surface` | #FFFFFF | Cards, header, dialogs, inputs, secondary buttons |
| `--meet-surface-subtle` | #F9FAFB | Table header row, load-strip panel, file-input drop area, inline change-password form |
| `--meet-border` | #D8DCE1 | Card, header and dialog-adjacent borders; admin-tab baseline; disabled secondary button border |
| `--meet-divider` | #E4E7EB | Inner rules (table rows, card sections, menu header), load-bar track, disabled primary button background |
| `--meet-border-control` | #858E99 | Text input, select and search borders (3.3:1 on white); dashed file-area border; "unavailable / not taking" bar fill |
| `--meet-border-button` | #B9C0C9 | Secondary button border |
| `--meet-step-pending` | #C3C9D1 | Hollow ring of a pending step in the start dialog |
| `--meet-ok` | #1D7A4C | Live dot, healthy dot, completed-step tick, "Light" load bar |
| `--meet-ok-bg` | #E3F1EA | Healthy pill and success notice background, Ready-dialog icon disc |
| `--meet-ok-border` | #A8D1BB | Success notice border |
| `--meet-ok-text` | #1D5E3D | Healthy pill text and success notice text |
| `--meet-attention-bg` | #FCEFE3 | Error and attention notices (wrong password, cap reached, site down), Unavailable pill, warning icon disc |
| `--meet-attention-border` | #E3B58C | Border of those notices |
| `--meet-attention-text` | #7A3A06 | Notice body text, Unavailable pill text, secondary text inside the cap notice |
| `--meet-attention-strong` | #5E2E05 | Notice text in page-level banners (cap notice, site-down banner) |
| `--meet-attention-icon` | #A4500B | Warning and cross icon strokes |
| `--meet-load-busy` | #C9773A | "Busy" load bar; 2 px border of a site card whose site is unavailable |
| `--meet-load-full` | #8A4513 | "Full" load bar |
| `--meet-caution-bg` | #FDF3E1 | Admin-set or pending states: "not taking new meetings" pill and note, certificate-expiry pill |
| `--meet-caution-border` | #E9C98F | Caution note border |
| `--meet-caution-text` | #7A4A06 | Caution pill text |
| `--meet-caution-strong` | #5E3A05 | Caution note text |
| `--meet-caution-marker` | #B7791F | Square marker in the "not taking new meetings" pill |
| `--meet-danger` | #9B2C24 | Destructive actions: danger-outline text, danger-filled background, failure events in the audit log |
| `--meet-danger-border` | #C9A6A3 | Danger-outline button border |
| `--meet-danger-bg` | #FDF1F0 | Inline End-meeting confirm panel background |
| `--meet-danger-panel-border` | #E2B4AF | Inline End-meeting confirm panel border |
| `--meet-overlay` | rgba(20, 26, 34, 0.45) | Dialog backdrop |
| `--meet-shadow-dialog` | 0 16px 48px rgba(20, 30, 45, 0.25) | Dialogs |
| `--meet-shadow-menu` | 0 8px 24px rgba(20, 30, 45, 0.14) | Account menu, owner-search results (proposed) |
| `--meet-shadow-ribbon` | 0 1px 3px rgba(20, 40, 80, 0.3) | OWNER ribbon |

**U-5.1.1** Use the colour families by meaning:
- Accent means action and ownership.
- Ok (green) means live or healthy.
- Attention (orange) means something went wrong, or the user must act: a wrong password, the cap reached, a
  site down, a site full.
- Caution (amber) means a deliberate or upcoming condition: not taking new meetings, a certificate expiring.
- Danger (red) is only for destructive controls and failure events in the audit log.

Error notices MUST use the attention family, not danger, as in the canvas.

**U-5.1.2** These colours are prototype-only and MUST NOT become tokens: #F5F8FD (selected radio card,
SiteChoiceA, not built); #5F6873, #EEF1F5 and #DCE6F6 (FlowMap, not built); #B3261E (Room's inline End
button; the canvas conflict is in section 15, and the app uses `--meet-danger`).

**U-5.1.3** There is no dark theme. The canvas is light only (open question Q-20).

### U-5.2 Typography

Font stack: `"Segoe UI", system-ui, -apple-system, sans-serif`. Monospace for addresses and AD group names:
`Consolas, monospace` at 13 px. No web fonts: nothing is fetched from outside the app ("Technology choices" ›
No CDN links). Weights: 400, 600 and 700 only.

| Token | Size / line height | Weight | Use |
| --- | --- | --- | --- |
| `--meet-fs-h1` | 26 px | 600 | Page `<h1>` (Live now, New meeting, Manage meeting, Admin) |
| `--meet-fs-stat` | 24 px | 600 | Site-card stat values; Sign-in brand text (700) |
| `--meet-fs-signin-h1` | 22 px | 600 | "Sign in" heading |
| `--meet-fs-dialog` | 20 px | 600 | Dialog `<h2>` |
| `--meet-fs-section` | 18 px | 600 | Section `<h2>` (Sites, Live meetings, Audit log), site-card `<h3>`, "Meeting live", empty-state heading; header brand (700) |
| `--meet-fs-card` | 17 px | 600 | Live now card title |
| `--meet-fs-lg` | 16 px | 600 | Large buttons (Manage meeting hero); the room-password input in the join dialog |
| `--meet-fs-body` | 15 px / 22 px | 400 | Body copy, inputs, standard buttons, nav, notices in banners, dialog body |
| `--meet-fs-sm` | 14 px / 20 px | 400–600 | Labels (600), hints, meta lines, table cells, compact buttons, inline notices, menu items |
| `--meet-fs-xs` | 13 px / 18 px | 400–600 | Table headers (600), pills (600), load-strip rows, `<dt>` in stats, status age, compact labels |
| `--meet-fs-2xs` | 12 px / 14 px | 700 | OWNER ribbon (letter-spacing 0.1em) |

### U-5.3 Radii

| Token | Value | Use |
| --- | --- | --- |
| `--meet-radius-control` | 6 px | Buttons, inputs, selects, notices, nav items, menu items, inline panels |
| `--meet-radius-card` | 8 px | Cards, table wrappers, filter panel, account menu, page-level banners |
| `--meet-radius-dialog` | 10 px | Dialog panels |
| `--meet-radius-pill` | 999 px | Pills, owner chips, account summary |
| `--meet-radius-bar` | 4 px | Load-bar track and fill |
| — | 50 % | Status dots, avatar, icon discs, chip remove button |
| — | 2 px | Square "not taking new meetings" marker |

### U-5.4 Spacing

The scale has a 2 px base: **2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 40, 48**. Each step is a token,
named `--meet-space-<n>` (proposed). Use only these values.

| Where | Value |
| --- | --- |
| Label to control | 6 px |
| Fields in a dialog or the sign-in form | 16 px |
| Fields in the New meeting columns | 24 px |
| Card padding | 20 px (Live now card); 20 px 24 px (site cards, Setup cards, Manage aside); 24 px (Manage main card); 28 px (New meeting form card) |
| Dialog padding / gap | 28 px / 20 px (16 px in alertdialogs) |
| Notice padding | 12 px 14 px inline; 16 px 20 px for page-level banners |
| Button groups | gap 8 px (in cards and dialogs with left-aligned actions), 12 px (right-aligned dialog actions and form footers) |

**U-5.4.1** A card with a 2 px border reduces its padding by 1 px (Live now owner card: 19 px; unavailable
site card: 19 px 23 px), so the content does not shift.

### U-5.5 Control heights

| Height | Use |
| --- | --- |
| 48 px | Hero actions on Manage meeting (Join, End meeting for everyone) |
| 44 px | Default: text inputs, selects, search on Live now, form and dialog buttons, Sign in, New meeting, admin tabs |
| 40 px | Compact: card buttons (Join, Manage), nav items, menu items, site-card buttons, audit filters and paging, Manage aside inputs and buttons |
| 36 px | Table row actions (End meeting) |
| 32 px / 28 px | Icon-only buttons: remove owner on Manage (32), remove chip on New meeting (28) |

### U-5.6 Focus (proposed; the canvas draws no focus style)

**U-5.6.1** Every focusable element MUST show `:focus-visible { outline: 2px solid var(--meet-accent);
outline-offset: 2px; }`. The offset keeps the ring visible on accent-filled buttons, because the ring falls on
the page or card background. Focus MUST NOT be hidden with `outline: none` unless a replacement of the same
strength is drawn.

**U-5.6.2** Inputs inside the search label wrapper (Live now) take the ring on the wrapper, through
`:focus-within`.

**U-5.6.3** Headings that receive focus programmatically (`tabindex="-1"`, as in the start dialog) show no
ring. They are not interactive.

### U-5.7 Motion

The only animation is the spinner (`@keyframes meet-spin`, 1.1 s linear, infinite). Under
`@media (prefers-reduced-motion: reduce)`, it MUST stop (`.meet-spinner { animation: none }`), as in the
canvas.

---

## U-6 Buttons and links

| Variant (class, proposed) | Look | Used for |
| --- | --- | --- |
| `.btn.btn--primary` | `--meet-accent` fill, white 600 text, no border | Sign in, New meeting, Start meeting, Join, Join meeting, Save password, Try again, Start on site X |
| `.btn.btn--secondary` | White fill, 1 px `--meet-border-button`, text colour, 600 | Cancel, Manage, Back to Live now, Keep it running, Stop / Resume new meetings, Export CSV, Next |
| `.btn.btn--danger-outline` | White fill, 1 px `--meet-danger-border`, `--meet-danger` text | End meeting for everyone (Manage), End meeting (admin table row) |
| `.btn.btn--danger` | `--meet-danger` fill, white text | The confirming button in a destructive alertdialog: End meeting, Stop new meetings |
| `.btn--link` | No fill or border, accent text, underline, 600 | In-line actions inside text: "Change" (room password) |
| Disabled | Primary: `--meet-divider` fill, muted text. Secondary: `--meet-border` border, disabled text. `cursor: not-allowed` | Start meeting at the cap; Previous on page 1 |
| Sizes | `.btn--lg` 48 px / 16 px, padding 0 24 px; default 44 px / 15 px, padding 0 20 px; `.btn--sm` 40 px / 14 px, padding 0 16 px; `.btn--xs` 36 px / 14 px, padding 0 14 px | See U-5.5 |

**U-6.1** Every `<button>` MUST have an explicit `type` (`button` or `submit`).

**U-6.2** A control that moves to another page is an `<a>`, for example Manage, Cancel on New meeting and Back
to Live now. A control that changes state is a `<button>` inside a POST form, for example Join, End, Stop,
Resume, Save and Remove owner. The canvas draws some state changes as links (End meeting in Room's confirm,
Change password's submit); they MUST be built as buttons.

**U-6.3** When the same visible label repeats on one page, each control MUST have an `aria-label` that names
its target. The canvas wording:
- "Join <meeting name>" and "Manage <meeting name>"
- "End meeting: <meeting name>"
- "Stop new meetings at site X" and "Resume new meetings at site X"
- "Remove <name>" (chip) and "Remove <name> as owner"

**U-6.4** A button that opens a dialog MUST have `aria-haspopup="dialog"`: a non-owner's Join, a row's End
meeting, and Stop new meetings.

**U-6.5** Primary comes before secondary in left-aligned groups (card actions, start-dialog actions, form
footers). In right-aligned dialog footers, Cancel (or the safe action) comes first and the primary or
destructive action last, as drawn.

---

## U-7 Cards, ribbon, pills, chips, dots

### U-7.1 Live now meeting card

`<article>`, white, 1 px `--meet-border`, radius 8, padding 20, a flex column with gap 12:
1. Title block (gap 4): `<h2>` meeting name (17 px / 600). Under it, a meta line (14 px, muted): "Owner: J. Park
   · on site Y", or "Owners: R. Okafor, Sam Lee · on site X" when there are several. The site is where the
   meeting runs, not the owner's home site ("User flows › 1", step 4).
2. Status line (14 px): an 8 px `--meet-ok` dot (`aria-hidden`), then "<n> people · since <HH:mm>".
3. Actions:
   - Owner card: a row (gap 8) with **Join** (primary, 40 px) and **Manage** (secondary link, 40 px).
   - Non-owner card: a single **Join** (primary, 40 px, `align-self: flex-start`) with a 14 px lock icon
     before the label. It opens the room password dialog (U-9.4).

**Owner variant.** The border is 2 px `--meet-accent` and the padding 19 px (U-5.4.1). The card has
`position: relative; overflow: hidden`. The title block gets `padding-right: 56px` so the ribbon never covers
the name.

**U-7.1.1** The Live now grid lists owner cards first, then the rest ("Live now" › Your meetings first). Within
each group, cards are ordered by start time, oldest first, as in the canvas (open question Q-6).

**U-7.1.2** Empty state, when no meeting runs at either reachable site: a white card, padding 48 px 24 px,
centred, `<h2>` "No meetings are running" (18 px). Under it, the 15 px muted text "When someone starts a
meeting it appears here." (max width 440 px).

**U-7.1.3** The page MUST NOT show any text about refresh timing ("Live now" › Updates by itself).

### U-7.2 OWNER ribbon

A `<span>` absolutely positioned at `top: 20px; right: -38px`, width 150 px, padding 5 px 0, rotated 45°.
Background `--meet-accent`, white 12 px / 700 text, letter-spacing 0.1em, centred, shadow
`--meet-shadow-ribbon`. The text is literally "OWNER". It stays in the accessibility tree, so screen readers
hear it with the card. The 2 px accent border and the Manage button also mark ownership, so colour is never
the only signal.

### U-7.3 Status pills

`display: inline-flex; gap: 6px; padding: 2px 10px; border-radius: 999px; font-size: 13px;
font-weight: 600`, with a leading marker. **The marker's shape differs per state**, so colour is not the only
signal.

| State | Background / text | Marker | Text (canvas) |
| --- | --- | --- | --- |
| Healthy, accepting | `--meet-ok-bg` / `--meet-ok-text` | 8 px round dot `--meet-ok` | "Healthy · accepting meetings"; while the other site is down: "Healthy · taking all new meetings" |
| Healthy, not taking new meetings | `--meet-caution-bg` / `--meet-caution-text` | 8 px square (radius 2) `--meet-caution-marker` | "Healthy · not taking new meetings" |
| Unavailable | `--meet-attention-bg` / `--meet-attention-text` | 12 px cross icon `--meet-attention-icon` | "Unavailable" |
| Certificate expiring (≤ 30 days) | `--meet-caution-bg` / `--meet-caution-text` | 14 px warning-triangle icon | "21 Dec 2026 · in 21 days" |

Markers are `aria-hidden="true"`. The text carries the meaning.

### U-7.4 Owner chip (New meeting)

`inline-flex`, padding 4 px 4 px 4 px 12 px, pill radius, `--meet-accent-subtle` background,
`--meet-accent-strong` 14 px / 600 text. After the name comes a 28 px round icon button (×) with
`aria-label="Remove <name>"`. The chips sit in a wrapping row (gap 8) under the owner search.

### U-7.5 Dots

The 8 px live dot (10 px in "Meeting live" on Manage) is `aria-hidden` and always sits next to text that
says the same thing ("14 people · since 09:02", "Meeting live").

### U-7.6 Site card (Admin Overview)

`<article>`, white, 1 px border, radius 8, padding 20 px 24 px, gap 16.
- Head row: `<h3>` "Site X" (18 px), plus "this site" (14 px / 400, muted) on the local site, with the
  pill at the right.
- Stats: `<dl>` in a 3-column grid (gap 16) of `<div>` pairs: `<dt>` (13 px muted) and `<dd>` (24 px / 600).
  The order is Meetings, People, Video streams, CPU, Memory ("Admin page" › Overview).
- Optional caution note (`<p>`, caution colours, radius 6), when the site is not taking new meetings:
  "Stopped by <name> at <HH:mm>. Its <n> running meetings carry on; new meetings go to site Y." When both
  sites are stopped, the ending is "site Y isn't taking new meetings either, so nobody can start one."
- Foot row (wraps, `space-between`): the status age (13 px muted), then Stop new meetings or Resume new
  meetings (secondary, 40 px). The status age reads "Status from web app X, 8 seconds ago" for the peer site
  and "Checked 3 seconds ago" for the local site.
- **Unavailable variant** (AdminSiteDown): border 2 px `--meet-load-busy`, padding 19 px 23 px, the
  Unavailable pill, no stats and no Stop or Resume button. It shows "No status from web app X for 2 minutes.
  Last seen at 09:14:02." (15 px), then a 14 px bulleted list: "Meetings that were running on site X have
  ended, and their rooms are gone." / "New meetings start on site Y." / "Users at site X can't reach Meet until
  their VM is back."

**U-7.6.1** A site counts as unavailable when its status is older than about 45 s ("Routing and status
sharing" › Peer sharing). The age shown MUST come from `checkedAtUtc` in the site status, never from the time
of the page load.

### U-7.7 Key-value lists

Use `<dl>` with `grid-template-columns: auto 1fr` (Ready dialog, Manage room settings) or two equal columns
(Setup cards), 14–15 px, `<dt>` muted. Never use a table for key-value pairs.

---

## U-8 Load strip and "Host on" (New meeting)

Chosen design: Site choice option B ("Option B – dropdown with load strip"), as used in `NewRoom.dc.html`.

**U-8.1 Host on select.** A `<label>` "Host on" wraps a `<select>` (44 px). Option texts:

| Option | Text | Enabled |
| --- | --- | --- |
| Automatic, home site has room | "Automatic (your site, Y, while it has room)" | Yes, selected by default |
| Automatic, home site full | "Automatic (site X right now)" | Yes, selected by default |
| A site | "Site X · light", "Site Y · busy · your site" | Yes |
| A site that cannot be picked | "Site Y · full · your site", "Site X · not taking new meetings", "Site X · unavailable" | `disabled` |

**U-8.2 Load strip.** Under the select: `<div role="group" aria-label="Current load at each site">`, background
`--meet-surface-subtle`, 1 px `--meet-divider` border, radius 6, padding 14 px 16 px, with one row per site.
Each row is a grid `56px minmax(0,1fr) 176px`, gap 12, 13 px:
- the site name (600);
- the bar (`aria-hidden`): an 8 px track in `--meet-divider` with a fill;
- a label (`--meet-text-secondary`).

| Level | Rule ("Choosing a site for a new meeting") | Fill colour | Fill width | Label |
| --- | --- | --- | --- | --- |
| Light | below about 60 % of the threshold | `--meet-ok` | load ÷ threshold | "Light · 52 people" |
| Busy | 60 % up to the threshold | `--meet-load-busy` | load ÷ threshold | "Busy · 84 people" |
| Full | at or over the threshold | `--meet-load-full` | 100 % | "Full · 118 people" |
| Not taking new meetings | `acceptingMeetings = false` | `--meet-border-control` (grey) | load ÷ threshold (proposed) | "Not taking new meetings" |
| Unavailable | status older than about 45 s | `--meet-border-control` (grey) | 0 % (proposed) | "Unavailable" |

The "load ÷ threshold" fraction is the larger of the participant, video-stream, CPU and memory ratios against
their "full" limits (Setup › Load levels). The router PRP owns the computation; this file only draws it.

**U-8.3** A hint under the strip (13 px muted): "Most people should leave this on Automatic. Sites that are
full, unavailable or not taking new meetings can't be picked."

**U-8.4** The levels can be up to about 15 s old, and the create call decides ("Choosing a site…"). The UI MUST
NOT promise a site. That is why the start dialog has the "Site Y is now full" state.

**U-8.5** The strip and the select's enabled states SHOULD refresh with the status poll (U-13.2) without
changing the user's selection. If the selected site becomes unpickable, the selection stays. The start dialog
then asks (U-9.5). (proposed)

---

## U-9 Dialogs and alertdialogs

### U-9.1 Anatomy

| Part | Spec |
| --- | --- |
| Element | Native `<dialog>` opened with `showModal()` (proposed). This gives the top layer, an inert background and an Escape `cancel` event. It works in Chrome/Edge 109 and Firefox 115 ESR, the Windows 7 browsers ("What we need from Systems XA, YA and ZA") |
| Backdrop | `dialog::backdrop { background: var(--meet-overlay) }` |
| Panel | White, radius 10, padding 28, shadow `--meet-shadow-dialog`, flex column (gap 20; 16 in alertdialogs), `width: 100%`, max width **440 px** (room password) or **460 px** (all others), with a 16 px viewport margin |
| Roles | `role="dialog"` with `aria-modal="true"` (the native default for `showModal`) for forms and progress. `role="alertdialog"` for destructive confirmations |
| Naming | `aria-labelledby` → the dialog's `<h2>` (20 px). `aria-describedby` → the lead or meta paragraph when there is one (`pw-meta`, `cp-sub`, `end-d`, `stop-d`) |
| Ids | Ids MUST be unique on the page. Generated ids include the meeting id where several dialogs can exist (proposed) |

### U-9.2 Focus rules

1. **Initial focus**, chosen per dialog type, as in the canvas `autofocus` attributes:
   - Form dialogs → the first input: Room password; Current password.
   - Progress and result dialogs → the `<h2>` (`tabindex="-1"`): Starting, Ready, Site now full, No site,
     Failed. Each state change moves focus to the new heading.
   - Destructive alertdialogs → the **safe** button: "Keep it running", "Cancel".
2. **Trap.** Tab and Shift+Tab stay inside the dialog (the native modal `<dialog>` does this).
3. **Escape** closes the dialog and works like Cancel. Two exceptions:
   - The Starting state, where a create request is in flight, ignores Escape. Closing would hide a meeting
     that is being created.
   - The expired-password dialog, where Escape works like its Cancel: back to Sign in.
4. **Return focus.** On close, focus goes back to the control that opened the dialog. If that control is
   gone, for example because the card disappeared in a refresh, focus goes to the page `<h1>`.
5. **No click-outside close.** A click on the backdrop does nothing (proposed). This avoids losing typed
   passwords.
6. **Server round trip.** When a dialog's form posts and the server finds an error, the page is rendered
   again with that dialog marked `data-open-on-load`, the error notice inside it, and focus on the first
   field (proposed).

### U-9.3 Destructive confirmations

| Confirm | Where | Form | Text (canvas) | Buttons |
| --- | --- | --- | --- | --- |
| End a meeting (admin) | Admin Overview, AdminSiteDown | Modal alertdialog | "End <name> for everyone?" / "All <n> people leave the meeting, and its room is deleted. This can't be undone." | **Keep it running** (secondary, focused), **End meeting** (danger) |
| Stop new meetings | Admin Overview | Modal alertdialog | "Stop new meetings at site X?" / "Meetings already running there carry on, and organisers can't pick site X until you resume. Automatic sends new meetings to site Y. Use this before maintenance." When the other site is already stopped, the "Automatic…" sentence is dropped and an attention `role="alert"` box adds "Site Y isn't taking new meetings either, so nobody will be able to start one." | **Cancel** (focused), **Stop new meetings** (danger) |
| End meeting for everyone | Manage meeting | **Inline** panel `role="alertdialog"` under the hero buttons: danger-bg, radius 6, padding 16 | "End the meeting for everyone?" / "All 14 people leave the meeting, and the room is deleted. To meet again, start a new meeting." | **End meeting** (danger), **Keep it running** (secondary) |

**U-9.3.1** Resume new meetings acts at once, with no confirm, as in the canvas and in "Admin page" › Stop new
meetings ("'Resume new meetings' undoes it").

**U-9.3.2** When the inline Manage panel opens, focus moves to "Keep it running". Escape closes the panel and
returns focus to "End meeting for everyone". The danger fill is `--meet-danger`, not the canvas #B3261E
(conflict C-3 in section 15).

### U-9.4 Room password dialog (Live now)

- Title: "Join <name>". Meta (`aria-describedby`): "Owner: J. Park · on site Y · 9 people".
- Optional attention alert: "That room password isn't right. Check it and try again. After several wrong
  tries you'll have to wait a few minutes."
- Field: a separate `<label for="room-pw">` "Room password" and a `type="password"` input (16 px), with
  `required`, `aria-required="true"`, `autocomplete="off"` and `aria-describedby` pointing at the hint "If you
  don't have it, ask an owner of the meeting."
- Actions, right-aligned: **Cancel**, then **Join meeting** (submit).

On success, the server answers with a redirect to the signed BBB join URL, in the same tab (P-7).

### U-9.5 Start-meeting dialog (New meeting)

One modal dialog with five states. Only one state is shown at a time, each with `<h2 id="start-h"
tabindex="-1">`.

| State | Icon | Heading | Body | Actions |
| --- | --- | --- | --- | --- |
| Starting | 32 px spinner | "Starting your meeting" | A step list (`<ol>`): ✓ "Site chosen"; spinner + bold "Starting on site Y's server"; hollow ring + muted "Opening the meeting". Note: "This usually takes a few seconds. If you picked a site in Host on and it fills up first, Meet asks before using the other one." | None |
| Ready | Green tick on an ok-bg disc | "Your meeting is ready" | `<dl>`: Meeting / Running on ("site Y's server") / Owners / Room password ("Set · tell people yourself"). Then "It's now in Live now for everyone signed in. You'll join as a moderator." | **Join meeting** (primary, POST → BBB in the same tab), **Back to Live now** (secondary link) |
| Picked site now full | "!" on an attention disc | "Site Y is now full" | "Site Y, which you picked in Host on, filled up after you opened this form, so your meeting hasn't started yet. Site X has room." | **Start on site X**, **Cancel** |
| No site | "!" | "No site can take it right now" | "Site Y filled up after you opened this form, and site X isn't taking new meetings (or: is unavailable). Nothing was created. Your details are kept; try again in a few minutes." | **Try again**, **Close** |
| Failed | "!" | "Couldn't start the meeting" | "Neither site could start it just now, so nothing was created. Your details are kept; try again in a few minutes. If it keeps happening, contact the helpdesk." | **Try again**, **Close** |

**U-9.5.1** Close or Cancel returns to the form with every entered value kept, including the room password.
Start is a `fetch` POST and the page does not reload, so the fields stay as typed ("User flows › 2": "the form
keeps what was entered"). (proposed mechanism)

**U-9.5.2** The step list is cosmetic. The create call is a single request, and the steps are not streamed.
(proposed)

**U-9.5.3** The step list SHOULD have `aria-live="polite"`, so the change to Ready is announced even before
focus moves. (proposed)

### U-9.6 Change password dialog

- Title "Change password". Lead (`aria-describedby`): "This changes your System O password, which you use for
  Meet. After a change you'll sign in again with the new password."
- Expired variant: an info `role="alert"` notice, "Your password has expired. Choose a new one, then sign in
  again.". Cancel goes to Sign in.
- Error alert texts (attention):
  - Wrong current password: "Your current password isn't right. Several wrong tries lock your System O
    account for a while."
  - Mismatch: "The two new passwords don't match. Type the new one again in both boxes."
  - Policy: "The new password doesn't meet System O's password policy. Try a longer password you haven't used
    before."
- Fields: Current password (`autocomplete="current-password"`, initial focus); New password
  (`autocomplete="new-password"`, `aria-describedby="pw-policy"` → "System O's password policy applies: length,
  complexity and not one you've used recently."); Confirm new password. All required.
- Actions, right-aligned: **Cancel**, then **Change password** (submit).
- On success, redirect to Sign in with the success status (U-11.2).
- The dialog stacks above any other dialog. In the canvas it uses `z-index` 60 against 50. With
  `showModal()`, the top-layer order does this.

---

## U-10 Tables

From the Admin `<style>` block.

| Part | Spec |
| --- | --- |
| Wrapper | White card (1 px border, radius 8) with `overflow-x: auto`. The table is `width: 100%`, with `min-width` 820 px (live meetings) or 860 px (audit, Setup sites), and `border-collapse: collapse` |
| Cells | `th, td { text-align: left; padding: 12px 16px; border-bottom: 1px solid var(--meet-divider); font-size: 14px; vertical-align: middle }` |
| Header | `th { font-size: 13px; font-weight: 600; color: var(--meet-text-muted); background: var(--meet-surface-subtle) }`, with `scope="col"` on every header cell |
| First column | The row's identity (meeting name, site), weight 600 |
| Action column | The header text "Actions" is visually hidden. The cell is right-aligned and holds an `.btn--xs` danger-outline button with a row-specific `aria-label` |
| Caption | Visually hidden `<caption>` that describes order, such as "Audit events, newest first" (proposed for every table) |
| Failure rows (audit) | The Event cell holds a 14 px circle-"!" icon and text in `--meet-danger` / 600: "Sign-in failed", "Peer call failed" |
| Annotations | A muted inline `<span>` after the value, for example "Site Y (site X was full)" (open question Q-11) |

**U-10.1 Footer row.** Under a paged table, a wrapping row with `space-between`: a count ("Showing 1–10 of 248
events", 14 px muted), then `<nav aria-label="Pages">` with **Previous** and **Next** (secondary, 40 px).
Disabled ends use the `disabled` attribute.

**U-10.2 Explanatory notes.** Short muted paragraphs (14 px / 20 px) under tables and cards explain behaviour,
for example "Each site keeps its own events; this view combines both. If a site can't be reached, the page says
so and shows only the other site's events. Passwords are never logged. Events older than the retention period
are removed automatically." The canvas wording MUST be kept.

**U-10.3 Partial results.** When the peer site cannot be reached, a table that combines both sites MUST show
only the local site's rows. It MUST also say so in a `role="status"` attention notice above the table, and in
the footer note ("Only site Y's meetings are listed while site X is unavailable."). It MUST NOT show an error
page.

---

## U-11 Forms, hints and notices

### U-11.1 Form fields

| Rule | Spec |
| --- | --- |
| Labels | Every control has a visible label above it: a column with gap 6, 14 px / 600 (13 px in compact filter and aside forms). Either the `<label>` wraps the control, or `<label for>` is used when a hint sits between them |
| Optional fields | Required fields are unmarked. Optional fields carry "Optional" in the label (400, muted): "Other owners Optional", "Presentation Optional". Only a name and a room password are required on New meeting |
| Required | `required` and `aria-required="true"` on every required control |
| Hints | A muted 14 px / 20 px `<span id>`, referenced by the control's `aria-describedby`. Each id MUST exist on the page. Placement as drawn: below the control (room password on New meeting and in the join dialog; new password) or between the label and the control (other owners, presentation) |
| Inputs | Min height 44 px (40 px compact), padding 0 12 px, 1 px `--meet-border-control`, radius 6, 15 px (14 px compact), white background |
| Checkboxes | 20 × 20 px, `accent-color: var(--meet-accent)`. The `<label>` wraps the box and text (15 px / 22 px). A description sits inside the label on a new line (14 px muted): "Use a waiting room / A moderator lets each person in." |
| Groups | `<fieldset>` with no border and a `<legend>` styled as a label: "Meeting settings" |
| Autocomplete | `username`, `current-password`, `new-password` (room password on New meeting and Manage; new AD password), `off` (room password at join) |
| File | Native `<input type="file">` with `accept=".pdf,.docx,.pptx,.xlsx,.odt,.odp,.ods,.png,.jpg,.jpeg"`, inside a dashed `--meet-border-control` box on `--meet-surface-subtle`, radius 6, padding 16. Hint: "One file up to 30 MB (PDF, Office, OpenDocument, PNG or JPG). Opens as the first slides." |
| Search inputs | `type="search"`. On Live now, the visible field is a 300 px wrapper label with a 16 px magnifier icon and a visually hidden label text "Search live meetings". Placeholder "Search by meeting or owner" |
| Placeholders | Examples only ("for example slee", "Search by name or username"). Never a substitute for a label |

**U-11.1.1 Validation (proposed).** Validation runs on the server through Razor Pages model binding and
DataAnnotations, plus HTML attributes in the browser (`required`, `maxlength`, `accept`). There is no jQuery
and no unobtrusive-validation library. A field error renders as a 14 px `--meet-danger` message under the
field, with `id` "<field>-error" added to the field's `aria-describedby`, `aria-invalid="true"`, and the border
in `--meet-danger`. Results of a whole action (wrong password, cap, AD refusal) use the notice above the form,
as in the canvas.

**U-11.1.2** The client checks the presentation's 30 MB limit before upload and shows a field error. The server
checks it again. (proposed)

### U-11.2 Notices

| Type | Colours | Role | Examples (canvas) |
| --- | --- | --- | --- |
| Error / attention (inline) | attention bg, border, text; radius 6; padding 12 px 14 px; 14 px / 20 px | `role="alert"`, rendered with the response that caused it | Sign-in failure; wrong room password; change-password errors; the "both sites stopped" warning |
| Attention banner (page level) | attention bg and border; `--meet-attention-strong` text; radius 8; padding 16 px 20 px; 15 px / 22 px; bold first line | `role="alert"` when caused by the user's action (the cap notice on New meeting); `role="status"` for a state of the system (the site-down banner on Live now) | "You already have 2 live meetings" with a list of the user's live meetings and Join / Manage links; "Site X is unavailable" |
| Success | ok bg, border, text; inline style | `role="status"` | "Password changed. Sign in with your new password." |
| Info | `--meet-accent-subtle` / `--meet-info-border` / `--meet-info-text` | `role="alert"` (canvas) | "Your password has expired. Choose a new one, then sign in again." |
| Caution note | caution bg, border, strong text; radius 6; padding 10 px 12 px | none (static content) | "Stopped by Sam Lee at 09:31…" |

**U-11.2.1** Notice text says what happened and what to do next, in plain sentences, as the canvas wording
does. It MUST NOT show error codes, exception text or a peer's raw response.

**U-11.2.2** Live regions MUST NOT be added to content that refreshes on its own (U-13). A refresh is not an
event the user caused.

### U-11.3 Cap notice (New meeting)

When the organiser has 2 live meetings, counted at both sites ("Live meetings per organiser"):
- A page-level attention banner, `role="alert"`, comes above the form. Title: "You already have 2 live
  meetings". Body: "End one before starting another. This limit keeps room on the servers for everyone."
- Under it, a list of those meetings: name (600), then "on site Y · 14 people", then **Join** and **Manage**.
  Join is a POST form styled as a link (U-6.2).
- The form stays visible. **Start meeting** is rendered `disabled` in its disabled style. The number "2" comes
  from configuration.

---

## U-12 Wording and formats

**U-12.1 Case.** Use sentence case everywhere, except the OWNER ribbon. Use British spelling ("organiser").
Write "site X" in running text and "Site X" at the start of a label or cell.

**U-12.2 Separator.** Use " · " (a middle dot with spaces) between facts: "on site Y · 14 people", "Meet 1.4.0 ·
BBB 3.0.39", "Set · owners don't need it".

**U-12.3 Times and dates.** Use the 24-hour clock with no seconds in the UI ("since 09:02"). Seconds appear
only in the audit log and the "last seen" line ("09:31:04"). Dates are written "21 Dec 2026". All times are
stored in UTC ("Data model (sketch)") and shown in the site's local time zone (open question Q-10).

**U-12.4 Counts.** Write "1 person" and "<n> people". Percentages are integers ("41%").

**U-12.5 Names.** Show people by their AD display name. Use the username only when no display name is known
(a failed sign-in: "dsilva"). The system actor is "System". Mark the current user with "(you)" in owner
lists.

**U-12.6 Secrets.** A room password is never shown, echoed or prefilled. Screens say "Set". Join URLs are
never rendered into page HTML: Join always answers with an HTTP redirect (proposed).

**U-12.7 Recording.** Wherever settings are listed, recording appears as "Never" or "Off, always", and no
control for it exists (P-10).

**U-12.8 In-meeting settings.** Manage meeting shows mute on join and waiting room as the values the meeting
started with, followed by "· change it in the meeting" ("Managing a live meeting"). They are not editable in
Meet (P-7).

---

## U-13 Live updates (plain JavaScript)

The doc requires these pages to update by themselves: Live now ("Live now" › Updates by itself); the Who's
in list ("Managing a live meeting"); and admin status ("Technology choices": "A little plain JavaScript where
pages need to update (Live now, admin status)").

**U-13.1 Mechanism (proposed).** Each live region has a page handler that returns a **server-rendered
partial**, for example `GET /?handler=Cards` → `_LiveNowGrid.cshtml`. `site.js` fetches it and swaps the
region's `innerHTML`. Markup stays in Razor, so the client needs no templating. If the swap would replace the
element that has focus, the script restores focus to the element with the same `data-focus-key` (for example
`join-<meetingId>`).

**U-13.2 Intervals.**

| Region | Interval | Source |
| --- | --- | --- |
| Live now grid | about 15 s | "Live now" (the other site's meetings come from the cached peer feed, so a refresh causes no extra peer call) |
| Who's in (Manage) | about 15 s (proposed) | `getMeetingInfo` locally, or `GET /internal/meetings/{id}/participants` through the peer |
| Admin site cards and live meetings table | about 15 s (proposed) | Local monitor about every 10 s; peer status about every 15 s |
| New meeting load strip | about 15 s (proposed) | Same shared status |

**U-13.3** Polling pauses while `document.hidden` and resumes, with an immediate fetch, on `visibilitychange`.
A failed fetch keeps the old content and tries again at the next tick. It shows nothing unless 3 fetches in a
row fail; then a `role="status"` attention notice says "Can't reach Meet. Retrying." (proposed)

**U-13.4** A 401 response, or a redirect to Sign in, means the session ended. The script then reloads the page,
which shows Sign in. (proposed)

**U-13.5 Search on Live now** filters the rendered cards on the client, matching meeting name or owner names
(stored in `data-search` on each `<article>`, case-insensitive). The filter is re-applied after every
refresh. With no match: "No live meetings match "<text>"." (open question Q-7).

**U-13.6** An open dialog is never inside a refreshed region, so a refresh MUST NOT close it. If the meeting in
an open room password dialog has ended, the server answers the submit with the dialog's alert "This meeting has
ended." (open question Q-14).

---

## U-14 From the static prototype to Razor Pages

### U-14.1 What maps to what

| Canvas construct | Razor Pages and plain JS |
| --- | --- |
| `<x-dc>`, `<helmet>`, `support.js`, `data-dc-script`, `DCLogic`, `renderVals()` | Prototype runtime only. Delete. `renderVals()` is the spec of state: each value becomes a page-model property or a view-model field |
| `<sc-if value="{{ x }}">` | `@if (Model.X) { … }` |
| `<sc-for list=…>` | `@foreach` |
| `{{ name }}` text | `@Model.Name` (Razor HTML-encodes it) |
| `this.props.<tweak>` | Real state from services: the user's role, the meeting list, site status, the cap count |
| `this.state` + `onClick` toggles (open dialog, confirm, inline form) | `site.js` handlers keyed by `data-*` attributes (`data-dialog-open="room-pw"`, `data-toggle="change-room-pw"`), and server re-render after a POST |
| Inline `style="…"` | Classes in `wwwroot/css/site.css` using the tokens. **No `style` attributes** in views: the strict Content Security Policy ("Security architecture" › Application) blocks inline styles. Bar widths use 5 % step classes `.bar-fill--w0` … `.bar-fill--w100`, not inline width (proposed) |
| Inline `<svg>` icons | Razor partials `Pages/Shared/Icons/_<Name>.cshtml`, each with `aria-hidden="true"`, `viewBox="0 0 24 24"`, stroke 2, round caps, `stroke="currentColor"` (proposed) |
| `<a href="X.dc.html">` | `asp-page` tag helpers to the routes in U-2 |
| Visually hidden spans (`position:absolute; width:1px; …clip`) | One `.visually-hidden` utility class |
| `<details>` account menu | Kept as-is, plus U-4.3 |

### U-14.2 Files (proposed)

```
src/Meet.Web/
  Pages/
    Shared/_Layout.cshtml            header, nav, account menu, <main>, change-password <dialog>
    Shared/_BareLayout.cshtml        sign-in and expired-password page
    Shared/_ChangePasswordForm.cshtml  shared by the dialog and the standalone page
    Shared/_Notice.cshtml            model: kind (Error|Banner|Success|Info|Caution), role, title, body
    Shared/_StatusPill.cshtml        model: SiteState
    Shared/Icons/_*.cshtml
    Index.cshtml(.cs)                Live now; handler Cards
    Shared/_LiveNowGrid.cshtml, _MeetingCard.cshtml, _RoomPasswordDialog.cshtml
    Account/SignIn, SignOut, ChangePassword
    Meetings/New.cshtml(.cs)         handlers: Start (JSON), Join
    Meetings/_LoadStrip.cshtml, _StartDialog.cshtml, _CapNotice.cshtml, _OwnerPicker.cshtml
    Meetings/Manage.cshtml(.cs)      handlers: Participants, AddOwner, RemoveOwner, Password, End, Join
    Admin/_AdminTabs.cshtml, Index, Audit, Setup; _SiteCard, _LiveMeetingsTable, _EndMeetingDialog, _StopNewMeetingsDialog
  wwwroot/css/site.css               tokens (U-5) + components, hand-written
  wwwroot/js/site.js                 dialogs (U-9), menu (U-4.3), poller (U-13), focus restore
  wwwroot/js/live-now.js, new-meeting.js, owner-picker.js, manage.js, admin.js
```

### U-14.3 Rules for scripts and styles

1. There is no Node.js, npm, bundler, Sass, Tailwind or TypeScript ("Technology choices"). CSS and JS are
   hand-written and served from `wwwroot`. The app serves every asset itself: no CDN.
2. Scripts are plain ES2020 (no transpiling), so they run in Chrome/Edge 109 and Firefox 115 ESR. They load
   with `<script src defer asp-append-version="true">`. There is no inline `<script>` and no inline event
   handler (CSP `script-src 'self'`).
3. Script enhances server-rendered HTML. Without script, these still work: Sign in, Sign out, the
   change-password page, New meeting form posts (with the start dialog replaced by a redirect to Live now
   with a status, proposed), and every plain POST button. Dialogs that only exist to ask for something (the
   room password; the End and Stop confirmations) and live updates need script (open question Q-19).
4. Every POST carries the anti-forgery token. `fetch` POSTs read it from the page's
   `__RequestVerificationToken` hidden field and send it as the `RequestVerificationToken` header
   ("Security architecture": anti-forgery tokens).
5. State-changing JSON endpoints (Start) return small DTOs: `{ state: "Ready" | "PickedSiteFull" | "NoSite" |
   "Failed", site, …}`. Joining is always a full-page POST answered with a 302 to BBB (U-12.6).

### U-14.4 Role-driven rendering

| Element | Shown to |
| --- | --- |
| Admin nav item, `/Admin*` | Members of the admin AD group ("Admin page": "Only members of the admin group see it") |
| New meeting button and page | Organisers |
| OWNER ribbon, Manage, password-free Join | Owners of that meeting (from the room's owner list, or the peer feed for the other site) |
| End meeting in the admin table | Admins, on every live meeting at both reachable sites |
| Remove-owner buttons | Owners. Hidden on the last remaining owner (open question Q-12) |

---

## U-15 Accessibility rules

The target is WCAG 2.1 AA (proposed; the doc names no standard).

| # | Rule | Source |
| --- | --- | --- |
| A-1 | `<html lang="en">`. Landmarks `<header>`, `<nav aria-label>`, `<main>` and `<aside>` (Manage). Sections have `aria-labelledby` pointing at their heading | Canvas |
| A-2 | One `<h1>` per page. Headings never skip a level inside a region: card titles are `<h2>` on Live now; site cards are `<h3>` under the "Sites" `<h2>` | Canvas |
| A-3 | Every control has a programmatic name: a visible label, a visually hidden label, or `aria-label` for icon-only buttons | Canvas |
| A-4 | Hints are linked with `aria-describedby`, and so are errors (U-11.1.1) | Canvas, proposed |
| A-5 | Colour is never the only signal. Dots and bars sit next to text; pill markers differ in shape; owner cards have a ribbon and a Manage button | Canvas |
| A-6 | Decorative SVGs and dots have `aria-hidden="true"` | Canvas |
| A-7 | The current location is marked with `aria-current="page"` (main nav, admin tabs) | Canvas |
| A-8 | Repeated actions name their target (U-6.3). Buttons that open dialogs have `aria-haspopup="dialog"` | Canvas |
| A-9 | Dialog roles, naming and focus as in U-9.2 | Canvas `autofocus`, proposed details |
| A-10 | Visible focus on every focusable element (U-5.6) | Proposed |
| A-11 | Target size: 40 px or more for primary interactions. Icon buttons are at least 28 px; table row actions are 36 px | Canvas |
| A-12 | Text contrast 4.5:1 or more. The canvas pairs pass: #59616B on #FFFFFF is about 6.3:1, and on #F4F5F7 about 5.8:1. Control borders reach 3:1 (#858E99 on white is about 3.3:1). New colour pairs MUST be checked | Proposed check |
| A-13 | Reflow at 320 CSS px without sideways page scroll (U-3.7), and usable at 200 % zoom | Proposed |
| A-14 | Reduced motion is respected (U-5.7) | Canvas |
| A-15 | Status messages use `role="status"` or `role="alert"` as in U-11.2. Auto-refreshing regions are not live regions | Canvas, proposed |
| A-16 | `autofocus` is used only inside dialogs. Page loads never move focus, except for the U-9.2(6) re-render | Canvas |
| A-17 | Tables have `scope="col"` headers and a caption (visible or visually hidden) | Canvas |

### U-15.1 Tests (proposed)

These are integration tests with `WebApplicationFactory`. They render each page as each role and parse the
HTML with AngleSharp, then assert:

- No `style=` attribute and no inline `<script>` in rendered HTML. No `http(s)://` asset URL that leaves the
  app.
- No `#RRGGBB` in `site.css` outside the `:root` token block.
- Every `input`, `select` and `textarea` has a label: wrapping, `for`, or `aria-label`.
- Every `aria-describedby`, `aria-labelledby` and `for` id exists, and ids are unique.
- Every `<button>` has a `type`.
- There is exactly one `<h1>`.
- `aria-current="page"` appears on exactly one main-nav item.
- The Admin nav item is absent for non-admins, and New meeting is absent for non-organisers.
- No room password or BBB join URL appears in any rendered page.

Each screen PRP adds one test per canvas state tweak (U-1).

Manual check before sign-off: keyboard only through every flow, NVDA with Firefox and Chrome, and 320 px and
200 % zoom. axe-core may be run in the lab browser, which is outside the air gap (Dev & Test Lab tab).

---

## 15. Known conflicts and which source wins

| # | Conflict | Resolution |
| --- | --- | --- |
| C-1 | The doc ("User flows › 2") lists the start dialog's steps as "room saved, starting on the chosen site's server, getting the join link". The canvas says "Site chosen / Starting on site Y's server / Opening the meeting" | Canvas wording (rule 2 of the authority order). Open question Q-5 |
| C-2 | The canvas Manage `<h1>` is 28 px; every other page `<h1>` is 26 px | 26 px (one token). Q-4 |
| C-3 | Room's inline End uses a #B3261E fill and puts End before Keep; the admin alertdialogs use #9B2C24 and put the safe action first | Keep the inline panel and its button order as drawn, but use `--meet-danger` (#9B2C24) and move focus to "Keep it running". Q-3 |
| C-4 | The canvas draws Sign out, Change password's submit and End meeting as `<a>` links | Build them as POST buttons (U-6.2) |
| C-5 | The canvas shows the Admin nav item to the sample user (an admin) on every page | Show it to admins only (U-14.4) |
| C-6 | `ChangePassword.dc.html` uses a fixed `z-index` 60 over 50 | Use the native `<dialog>` top layer (U-9.6) |
| C-7 | The canvas Admin table shows "Showing 3 of 10", and the audit log 10 rows a page | These are sample sizes. See Q-9 and Q-15 |

---

## 16. Open questions

None blocks implementation. Build the default until a question is answered.

| # | Question (what the doc and canvas leave undecided) | Default |
| --- | --- | --- |
| Q-1 | Focus style: the canvas draws none | 2 px `--meet-accent` outline, offset 2 px, on `:focus-visible` (U-5.6) |
| Q-2 | Mobile and small screens: no breakpoints are drawn; users are on laptops | Fluid layout as drawn; must reflow at 320 px (U-3.7); no separate mobile design |
| Q-3 | Manage's End confirm: inline panel or modal alertdialog, and which red | Inline as drawn, `--meet-danger`, focus on "Keep it running" (C-3) |
| Q-4 | `<h1>` size on Manage meeting | 26 px like every page (C-2) |
| Q-5 | Start dialog step labels (C-1) | Canvas labels |
| Q-6 | Order of cards within the owner and non-owner groups on Live now | Start time ascending (as in the canvas) |
| Q-7 | Live now search with no match | Inline muted text "No live meetings match "<text>"." in place of the grid; empty-state card unchanged when nothing runs |
| Q-8 | Who's in list length: the canvas shows 4 names, then "And 10 more." | Moderators first, then by name; show up to 50, then "And <n> more." |
| Q-9 | Audit log page size | 50 events per page; filters and page in the query string |
| Q-10 | Time zone for displayed times | One display time zone per deployment from configuration (proposed key `Meet:DisplayTimeZone`, default the container's local zone); both sites set the same value |
| Q-11 | Where "(site X was full)" in the Running on column and in audit details comes from | Shown only when the router recorded a placement reason for the meeting; omitted otherwise. `contracts.md` decides whether the field exists |
| Q-12 | Removing owners: the last owner, and removing yourself | The remove button is hidden when one owner remains. Removing yourself needs no confirm; then redirect to Live now with a `role="status"` notice "You're no longer an owner of <name>." |
| Q-13 | Owner search behaviour (AD user search; greenlight-comparison section 4 notes GL uses 3 characters) | ARIA 1.2 combobox with a listbox; search from 3 characters, 250 ms debounce, at most 10 results; excludes existing owners; Enter or click adds a chip (New meeting) or posts AddOwner (Manage) |
| Q-14 | Messages not drawn: meeting ended while its dialog was open; room-password lockout reached; sign-in lockout; the peer site unreachable on Live now | Attention alerts: "This meeting has ended."; "Too many wrong tries. Wait a few minutes, then try again."; "Your System O account is locked for a while. Try again later or contact the helpdesk."; a Live now banner like RoomsSiteDown: "Site X is unavailable" |
| Q-15 | Paging of the Admin live meetings table | No paging: list every live meeting at both sites (at most a few dozen) |
| Q-16 | The state where only BBB X is down but VM X is up ("User flows › 6") is not drawn | The site card uses the Unavailable variant with the text "BBB on site X isn't responding. Web app X is up."; the load strip label is "Unavailable"; no Rooms banner (users are unaffected except at the start of a meeting) |
| Q-17 | Footer with helpdesk and accessibility links, and an admin maintenance banner (greenlight-comparison section 2, items 6 and 7) | Not in v1. Keep a `@RenderSection("Banner", required: false)` slot above `<main>`'s content, and add no footer |
| Q-18 | Interface language (greenlight-comparison: "Adapt (later)") | English only. Strings stay in the Razor views; no `.resx` in v1 |
| Q-19 | Behaviour without JavaScript | Script is required for dialogs, live updates and the owner picker. Forms degrade as in U-14.3(3). Show a `<noscript>` attention banner: "Meet needs JavaScript turned on." |
| Q-20 | Dark mode | None. Light theme only, as drawn |
| Q-21 | Room password and meeting name rules (length, characters) | Name 1–100 characters, trimmed; room password 4–128 characters, any characters. `contracts.md` and the rooms PRP may override |
| Q-22 | Audit time column when the date range spans several days | Time only ("09:31:04") when From equals To; otherwise "30 Nov 09:31:04" |
| Q-23 | Audit filters: the canvas has no Apply button | Filters apply on change (selects and dates) or on Enter (search), through a GET re-render. A visually hidden submit button keeps it working without script. The count line has `aria-live="polite"` |
| Q-24 | Certificate already expired on Setup | An attention pill "Expired <date>" with the cross icon |
| Q-25 | Admins joining someone else's meeting (greenlight-comparison section 2, "Also decide") | No admin-only Join. Admins use Live now like anyone else (password, viewer) unless they are owners ("Admin page": admins can't join as moderator unless they're owners) |
| Q-26 | Load-bar width for "not taking new meetings" and "Unavailable" | Not taking: real load in grey. Unavailable: empty track (U-8.2) |
| Q-27 | Session lifetime, shown as a forced return to Sign in (greenlight-comparison: "Not specified") | Out of scope for UI. The poller handles expiry as in U-13.4 |

---

## 17. External dependencies (not tasks for any PRP)

These items in the design doc's Checklist tab, and in its "Web app questions", affect the UI but are owned
outside the PRPs. Implementers MUST NOT plan work for them, only depend on them.

| Dependency | Owner (Checklist) | Why it matters to the UI |
| --- | --- | --- |
| Agree the requests with the XA, YA and ZA owners: CA trust, DNS records, proxy bypass, browser policy | you | Users reach `meet.bbb.internal` without certificate warnings; the browser policy decides which browsers render the UI |
| Inventory every BBB laptop (Windows version, browser and version, TPM version) | XA, YA, ZA | Confirms the browser floor (Chrome/Edge 109, Firefox 115 ESR) assumed in U-9.1 and U-14.3 |
| Decide what happens to Windows 7 laptops | client | If they are retired, the ES2020 and `<dialog>` floor can rise |
| Pilot BBB on the exact Windows 7 browser | test | Validates the UI floor on real laptops |
| Proxy bypass, browser versions, and camera, microphone and screen-sharing policy | XA, YA, ZA | Join lands in BBB, which needs these |
| Which AD groups map to admin and organiser ("Web app questions") | open decision (the canvas shows `Meet-Admins`, `Meet-Organisers` as samples) | Drives role-based rendering (U-14.4) |
| Issue client certificates for the peer API | security | Without them, the UI shows only the local site (U-10.3) |
| Create fresh VMs with internet access blocked (rehearsal) | infra | Proves that no asset is fetched from outside (U-14.3(1)) |
