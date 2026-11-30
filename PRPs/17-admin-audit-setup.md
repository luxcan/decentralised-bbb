---
id: 17-admin-audit-setup
title: Admin — Audit log and Setup
status: ready
depends_on: [16-admin-overview]
group: 3
milestone: v1
confidence: 7/10
---

# PRP 17 — Admin — Audit log and Setup

> `depends_on`: **16** gives the admin tab strip `_AdminTabs`, the `AdminEndpoints` class in the peer `/internal`
> group, the admin 404 mechanism, the W-A30 pattern for admin peer calls, the admin CSS (tables, pills, cards) and
> `DisplayFormat` additions. Through 16 and its dependencies: 03 (`IAuditLog.QueryAsync` with keyset cursors, the
> `AuditLog` table, retention), 09 (`IPeerClient`, `PeerCallerFilter`, `PersonDto`, `PeerPairFixture`), 08
> (`ISiteStatusBoard` freshness, `LoadLevelOptions`, `StatusOptions`), 04 (`DirectoryOptions` group names), 05
> (`BbbOptions` end timers), 06 (`WebOptions.Version`), 10/11 (`MeetingOptions`, `PresentationOptions`), 02
> (`AuditQuery`, `AuditPage`, `AuditRecord`, `AuditEventTypes`, `DisplayFormat`).

## 1. Goal

An admin can read the audit events of both sites on `/admin/audit` — filtered by dates, site, event group and user or
meeting, newest first, 50 per page, merged across sites — and export every matching event as a CSV file; and can see
on `/admin/setup` the read-only configuration of both sites: addresses, versions, certificate expiry (flagged from 30
days) and the meeting, load and role settings. The other site's events and setup come over the peer API
(`GET /internal/audit`, `GET /internal/setup`), checked against AD at that site; if it can't be reached the page says
so and shows only this site. Non-admins get 404.

**Definition of done**
- [ ] `AuditMerge` exists in `src/Meet.Core/Audit/`; `SiteSetup` in `src/Meet.Core/Peers/`; `SetupDisplayOptions` in
      `src/Meet.Core/Options/`.
- [ ] `AuditItemDto`, `AuditPageDto`, `SetupDto`, `CertificateInfoDto` exist in `src/Meet.Peer/Contracts/` and
      `PeerJsonContext`; `IPeerClient.GetAuditAsync` and `GetSetupAsync` exist; `AdminEndpoints` maps
      `GET /internal/audit` and `GET /internal/setup`.
- [ ] `Pages/Admin/Audit` (filters, table, paging, Export CSV) and `Pages/Admin/Setup` render *Canvas › AdminAudit*
      and *Canvas › AdminSetup* from real data and pass `HtmlAssert`.
- [ ] Merge, paging beyond 500, peer-down, CSV (columns, encoding, injection, all pages, audit row) and the 30-day
      boundary pass the tests in § 6; the setup DTO contains no secret.
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations*.

## 2. Why

- Security and operators need one combined trail across both sites, and an export they can file (*Doc › Web App ›
  Admin page*, Audit log); the Setup tab lets them see expiring peer certificates before the sites stop seeing each
  other (W-T102; P-2.6; R-4 runbook).
- Completes the "Admin page" feature row (*Doc › Web App › Features for the first version*) for milestone 17; unblocks
  **23** (runbooks point to Setup and the CSV export).
- Rules: W-120–W-130, W-A23, W-T99–W-T102; P-11.2, P-11.3, P-2.6, P-20.3, P-20.4; X-10; U-3.4, U-3.6 (filters
  170 px; Setup cards 420 px), U-7.3 (certificate pill), U-7.7, U-10, U-10.1, U-10.2, U-10.3, U-11.1, U-12.3, U-15;
  U Q-9, Q-22, Q-23, Q-24; *Canvas › AdminAudit*, *Canvas › AdminSetup*.

## 3. Scope

**In scope**
- Core: `AuditMerge` (pure X-10), `SiteSetup`, `SetupDisplayOptions`; `UiText` additions (`DisplayFormat` is used as
  PRP 02 built it: `AuditTime`, `Date`, both with a `TimeZoneInfo zone`).
- Peer: four DTOs; `PeerClient.GetAuditAsync`, `GetSetupAsync`; `AdminEndpoints` routes (extend 16).
- Web: `Pages/Admin/Audit.cshtml(.cs)` (handler `Csv`), `Pages/Admin/Setup.cshtml(.cs)`, internal helpers
  `AuditCollector`, `AuditCsvWriter`, `SiteSetupReader`, `CertificateExpiryView`; CSS for filters and Setup cards.
- Tests and `docs/test-plan.md` cases.

**Explicitly out of scope** (and the PRP that owns it instead)
- Writing audit events, the `AuditLog` table, its keyset query and cursor format, retention deletion — **PRP 03**
  (and each event's producer PRP).
- The Overview tab, `_AdminTabs`, `AdminEndpoints`' PUT — **PRP 16**.
- Rendering the configuration values into `appsettings.Site.json` (`Meet:Setup:BbbVersion` from `bbb-docker.lock`)
  and mounting `meet.crt` — **PRP 21** (D-101, D-59).
- Certificate issuance and renewal — security (external); renewal runbook — **PRP 23**.

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Audit log retention period (W Q-17) | security | 365 days (PRP 03 default), shown nowhere as a number |
| Peer and HTTPS certificates with real expiry dates | security | `TestCertificateAuthority` certificates in tests |
| Admin group named (W Q-2) | you | Setup shows the configured display names |
| Lab VMs for the cross-site check | infra | Level 3 lab waits |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` § 12.2 W-120–W-125, § 12.3 W-126–W-130, § 13 (event names, groups, W-A23, W-A30), § 15 W-T99–W-T102, § 16 row "Admin live meetings / audit page size", § 17 Q-14, Q-17 |
| Peer rules | `PRPs/ai_docs/peer-and-routing.md` P-11.2 (setup shape), P-11.3 (audit query, keyset), P-2.6, P-4.1, P-20.3, P-20.4, P Q-14 |
| Settled conflict | `PRPs/ai_docs/contracts.md` X-10 (audit paging across sites) |
| UI | `PRPs/ai_docs/ui-conventions.md` U-3.4, U-3.6, U-7.3 (certificate pill), U-7.7 (key-value lists), U-10 (tables, failure rows, caption), U-10.1 (paging row), U-10.2, U-10.3, U-11.1 (labels, compact filters), U-11.2 (notices), U-12.3 (times and dates), U-12.5 (names), U-15; § 16 Q-9, Q-22, Q-23, Q-24 |
| Seams and names | `PRPs/ai_docs/contracts.md` § 3.8 (`AuditQuery`, `AuditPage`, `AuditRecord`, `IAuditLog`, `AuditMerge` owner 17), § 3.11 (`SetupDisplayOptions`), § 3.13 `AdminEndpoints` (extended by 17), § 4.8 (`GetSetupAsync`, `GetAuditAsync`, `SiteSetup`), § 7 (`Meet:Setup:*` and every key Setup shows), § 8 rows owned by 17, § 9 rows `/admin/audit`, `/admin/setup` |
| Deployment | `PRPs/ai_docs/deployment.md` D-55, D-56 (renew ≥ 30 days ahead), D-59 (public parts only), D-101 (versions) |
| Design doc | `docs/architecture.html` › Web App › "Admin page" (Audit log, Setup); › "Data model (sketch)" (AuditLog row); › "Peer API (sketch)" rows `GET /internal/setup`, `GET /internal/audit` |
| Canvas | `design/meet-canvas/AdminAudit.dc.html`, `design/meet-canvas/AdminSetup.dc.html` (no state tweaks; the expiry pill is drawn on site Y) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §§ 3.8, 3.11, 4.8, 7, 8, 9, X-10 | Signatures and keys |
| `src/Meet.Core/Audit/*` (02), `src/Meet.Data/Stores/AuditLog.cs` (03) | Query semantics: `[FromUtc, ToUtc)`, `Group`, `UserOrMeeting` matching, cursor, `Total` |
| `src/Meet.Web/Pages/Admin/_AdminTabs.cshtml`, `Index.cshtml.cs`, `SiteCardViews.cs` (16) | Tab strip, 404 mechanism, notice rendering |
| `src/Meet.Web/PeerApi/AdminEndpoints.cs` (16) | Where the two GET routes go |
| `src/Meet.Peer/PeerClient.cs`, `Contracts/PersonDto.cs` (09) | Query-string building, `PersonDto` (`username` member) |
| `src/Meet.Core/Options/*` (02–11) | Every value Setup shows |
| `src/Meet.Core/Text/DisplayFormat.cs`, `UiText.cs` (02, 16) | `AuditTime(utc, zone, sameDay)`, `Date(utc, zone)`, `TimeWithSeconds(utc, zone)` (02); W-T99–W-T102 |

### Library / API notes (pinned by PRP 00)
| Package / API | Used for |
| --- | --- |
| `System.Security.Cryptography.X509Certificates.X509Certificate2.CreateFromPem(ReadOnlySpan<char>)` (.NET 10; loads the first `CERTIFICATE` block, no key), `X509Certificate2.NotAfter`, `GetNameInfo(X509NameType.DnsName, false)` | Certificate expiry from public PEM files (D-59) |
| `System.Text.Encoding.UTF8` (`GetPreamble()` for the BOM), `StringBuilder` | CSV |
| ASP.NET Core Razor Pages 10.0.x: `[BindProperty(SupportsGet = true)]`, `File(byte[], contentType, fileDownloadName)` | Filters in the query string; CSV download |
| `MeetOptions.ResolveDisplayTimeZone()` (02; wraps `TimeZoneInfo.FindSystemTimeZoneById(Meet:DisplayTimeZone)`) | The `zone` for `DisplayFormat` and the day boundaries of the From/To filter |
| Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x, AngleSharp 1.x | § 6 |

### Known gotchas
```
# CRITICAL G1: Merge (X-10). Page p (1-based, 50 per page) needs the newest p×50 matching events of EACH selected
#   site; the merged page is items [(p−1)×50, p×50) of their union ordered newest first. Each site is asked for
#   min(p×50, 500) in one call; above 500 the caller walks `before` cursors (500 per call) until it holds p×50 or the
#   cursor is null. Total = sum of the sites' totals. Order key: TimeUtc DESC, then Site ASC (ordinal), then Id DESC
#   (ties, AuditMerge). Never re-sort by a display string.
# CRITICAL G2: The CSV holds EVERY matching event of both sites, not the page (W-123): walk each site's cursor until
#   nextCursor is null, then merge. Prefix any cell starting with = + - @ TAB or CR with a single quote (CSV
#   injection), double embedded quotes, quote cells containing , " CR or LF. UTF-8 WITH a BOM (Excel otherwise reads
#   it as ANSI); header row first.
# CRITICAL G3: Exporting writes W-A23 at the home site (W-123) — a state change, so Export is a POST with the
#   anti-forgery token (W-5), the filters in hidden fields. The audit detail is the filter summary, never the CSV.
# CRITICAL G4: The host decides "admin" from AD (P-3.2). GET /internal/audit and GET /internal/setup answer 403
#   not-admin otherwise. `limit` outside 1–500 → 400; missing/unparsable fromUtc/toUtc → 400.
# CRITICAL G5: Setup reads only PUBLIC certificate parts (D-59): Meet:PeerTls:ServerCertificateFile,
#   Meet:PeerTls:ClientCertificateFile and Meet:Setup:HttpsCertificateFile. Never open a *KeyFile, never return a
#   file path, file content, secret, hash or password in SetupDto (P-11.2 "No secrets"). A source scan + DTO scan test
#   guards it.
# G6: From/To are DATES in Meet:DisplayTimeZone (U-12.3). Query range = [From 00:00 local, To+1 00:00 local) converted
#   to UTC. Default: To = today, From = today − 6 (last 7 days, W-121). From > To → swap (no error). The date inputs
#   carry yyyy-MM-dd; parse with InvariantCulture.
# G7: P-11.3 has separate `user` and `meeting` query parameters and `eventType`; AuditQuery has one UserOrMeeting and
#   an AuditEventGroup. Wire mapping (Contract gap 1): the caller sends the text as `user` and the group name as
#   `eventType`; the host maps `user ?? meeting` → UserOrMeeting and `eventType` → AuditEventGroup (unknown → 400).
# G8: The peer is skipped without a call when ISiteStatusBoard says it is stale (fast page, no W-A30); a failed call
#   to a fresh peer is a user-initiated peer-call failure → W-A30 at the caller (P-20.3) and W-T99 on the page.
#   Reads are never audited (P-20.4) — only the export (W-A23).
# G9: An AuditItemDto whose `action` this version doesn't know (a newer peer) is skipped and counted in a Debug log,
#   not a failure (P-4.1). Its total still includes it, so "Showing a–b of N" may overstate by those rows; acceptable.
# G10: The Audit page is not auto-refreshing, so the W-T99 notice may be role="status" (U-10.3) and the count line
#   aria-live="polite" (U Q-23). Filters apply on change/Enter by GET (U Q-23); keep a visually hidden submit button
#   so it works without script; changing a filter resets page to 1.
# G11: Certificate "in {n} days" counts calendar days in the display zone: n = (expiryLocal.Date − todayLocal.Date).
#   Flagged when the certificate has not expired and n ≤ 30; expired when NotAfter ≤ now (U Q-24: attention pill
#   "Expired {d MMM yyyy}"). n = 0 → "· today" (§ 8 Q5).
# G12: X509Certificate2 is IDisposable — dispose after reading NotAfter/name. CreateFromPem on a file without a
#   CERTIFICATE block throws CryptographicException: treat as "unreadable", log once (path only, never content), and
#   show "Unavailable" in that cell.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// ---------- Meet.Core.Audit.AuditMerge (CREATE; contracts § 3.8, owner 17) ----------
public static class AuditMerge
{
    // Union of the sites' newest events, ordered TimeUtc desc, Site asc (ordinal), Id desc; Items = [skip, skip+take);
    // Total = Σ page.Total; NextCursor = null. Pure, no I/O (G1).
    public static AuditPage Merge(IReadOnlyList<AuditPage> sitePages, int skip, int take);
}

// ---------- Meet.Core.Peers.SiteSetup (CREATE; contracts § 4.8 note) ----------
public sealed record SiteSetup(SiteId Site, string Address, string WebAppVersion, string BbbVersion,
    DateTime? PeerCertificateExpiresUtc,      // earliest of peer-client and peer-server (P-11.2)
    DateTime? HttpsCertificateExpiresUtc);

// ---------- Meet.Core.Options.SetupDisplayOptions (CREATE; section Meet:Setup) ----------
public sealed class SetupDisplayOptions
{
    public const string SectionName = "Meet:Setup";
    public string HttpsCertificateFile { get; set; } = "/run/config/certs/meet.crt";
    public string BbbVersion { get; set; } = "";                    // rendered by PRP 21, e.g. "3.0.39 · 1a2b3c4"
}

// ---------- IPeerClient (EXTEND, owner 09) ----------
Task<PeerResult<SiteSetup>> GetSetupAsync(SiteId peer, Guid actor, CancellationToken cancellationToken);                       // P-11.2, 10 s
Task<PeerResult<AuditPage>> GetAuditAsync(SiteId peer, Guid actor, AuditQuery query, CancellationToken cancellationToken);     // P-11.3, 10 s

// ---------- Meet.Peer.Contracts (CREATE; contracts § 8) ----------
public sealed record AuditMeetingDto(Guid Id, string? Name);   // see Contract gap 2 (the `meeting` member's shape)
public sealed record AuditItemDto(long Id, DateTime TimeUtc, string Site, PersonDto? User, string Action,
    AuditMeetingDto? Meeting, string Details);                 // Action = AuditEventType name
public sealed record AuditPageDto(IReadOnlyList<AuditItemDto> Items, string? NextCursor, int Total);
public sealed record CertificateInfoDto(string Kind, string Name, DateTime ExpiresAtUtc);   // Kind: peer-client | peer-server | https
public sealed record SetupDto(string Site, string Address, string WebAppVersion, string BbbVersion,
    IReadOnlyList<CertificateInfoDto> Certificates,
    IReadOnlyDictionary<string, long> Limits,      // liveMeetingsPerOrganiser, endAfterLastLeftMinutes, endIfNoneJoinedMinutes, presentationMaxBytes
    IReadOnlyDictionary<string, int> LoadLevels,   // fullAtParticipants, fullAtVideoStreams, fullAtCpuPercent, fullAtMemoryPercent, busyFromPercent
    IReadOnlyDictionary<string, int> Timers,       // localMonitorSeconds, peerPullSeconds, staleAfterSeconds
    IReadOnlyDictionary<string, string> Groups);   // admins, organisers (display names)

// ---------- Meet.Web.PeerApi.AdminEndpoints (EXTEND, owner 16) ----------
//   GET /internal/audit?fromUtc&toUtc&eventType&user&meeting&limit&before   → AuditPageDto
//   GET /internal/setup                                                        → SetupDto

// ---------- Web (internal helpers; C-2) ----------
// src/Meet.Web/Pages/Admin/Audit.cshtml(.cs):  public sealed class AuditModel : PageModel   (OnGetAsync, OnPostCsvAsync)
// src/Meet.Web/Pages/Admin/Setup.cshtml(.cs):  public sealed class SetupModel : PageModel   (OnGetAsync)
// src/Meet.Web/Pages/Admin/AuditFilter.cs      internal sealed record: From, To, Site ("both"|site id), Group, Text, Page; ToQuery(zone) → AuditQuery
// src/Meet.Web/Pages/Admin/AuditCollector.cs   internal sealed class: CollectNewestAsync(source, query, need), CollectAllAsync(source, query)
// src/Meet.Web/Pages/Admin/AuditCsvWriter.cs   internal static: byte[] Write(IEnumerable<AuditRecord>) (G2)
// src/Meet.Web/Infrastructure/SiteSetupReader.cs  internal sealed class: LocalSetup() → (SiteSetup, IReadOnlyList<CertificateInfoDto>)
// src/Meet.Web/Pages/Admin/CertificateExpiryView.cs internal static: Describe(DateTime? expiresUtc, DateTime nowUtc, TimeZoneInfo zone) (G11)
```

### Task list — in order
1. **CREATE** `src/Meet.Core/Audit/AuditMerge.cs`, `src/Meet.Core/Peers/SiteSetup.cs`,
   `src/Meet.Core/Options/SetupDisplayOptions.cs`; bind `Meet:Setup` in `ServiceRegistration` with `ValidateOnStart()`
   (nothing to validate beyond non-null strings; an empty `BbbVersion` shows `BBB unknown`, § 8 Q6).
2. **CREATE** the DTOs in `src/Meet.Peer/Contracts/`; **MODIFY** `PeerJsonContext.cs` (incl. the dictionary types),
   `PeerRoutes.cs` (`Audit = "/internal/audit"`, `Setup = "/internal/setup"`, query parameter names).
3. **MODIFY** `src/Meet.Core/Peers/IPeerClient.cs`, `src/Meet.Peer/PeerClient.cs` — `GetSetupAsync` (DTO → `SiteSetup`:
   earliest `peer-*` expiry, the `https` expiry) and `GetAuditAsync` (query string per G7 with `Uri.EscapeDataString`;
   times as ISO-8601 `Z`; `AuditPageDto` → `AuditPage`; unknown actions skipped, G9; `PersonDto` → `UserRef` incl.
   username; `site` parsed with `SiteId.Parse`, an invalid one → `InvalidResponse`).
4. **CREATE** `src/Meet.Web/Infrastructure/SiteSetupReader.cs` — reads the three public certificates (G5, G12), versions
   (`WebOptions.Version`, `SetupDisplayOptions.BbbVersion`), address (`SiteOptions.BbbHost`), and the option values for
   the DTO dictionaries.
5. **MODIFY** `src/Meet.Web/PeerApi/AdminEndpoints.cs` — the two GET routes (pseudocode below).
6. **MODIFY** `src/Meet.Core/Text/UiText.cs` — W-T99–W-T102 producers if missing; `AuditExportedDetails(AuditFilter summary parts)` for
   W-A23 (e.g. `24 Nov 2026 – 30 Nov 2026 · Both sites · All events · "slee"`) with `// W-A23 (proposed)`.
7. **CREATE** `src/Meet.Web/Pages/Admin/AuditFilter.cs`, `AuditCollector.cs`, `AuditCsvWriter.cs`,
   `CertificateExpiryView.cs`.
8. **CREATE** `src/Meet.Web/Pages/Admin/Audit.cshtml(.cs)` and `Setup.cshtml(.cs)` (structure below). Both start with
   the 16 admin check (404 for non-admins) and `<h1>Admin</h1>` + `_AdminTabs` with `Audit` / `Setup` current.
9. **CREATE** `src/Meet.Web/wwwroot/js/admin-audit.js` — submit the filter form on `change` of selects and dates, and on
   Enter in the text field (U Q-23); nothing else (paging buttons are plain submits).
10. **MODIFY** `src/Meet.Web/wwwroot/css/site.css` — filter panel grid `minmax(min(170px,100%),1fr)` gap 12, compact
    40 px controls, failure-event cell (`--meet-danger`, 600, icon), paging row (U-10.1), Setup cards grid 420 px,
    certificate pills (caution/attention), `<dl>` two equal columns (U-7.7).
11. **CREATE** tests (§ 6); **UPDATE** `docs/test-plan.md` — "Audit log across sites: an event at X and one at Y appear
    merged; Export CSV opens in Excel with UTF-8 names; stop the peer: W-T99 and local only" and "Setup: peer
    certificate within 30 days shows the caution pill" (lab).

### Pseudocode for the non-obvious parts
```csharp
// AuditMerge.Merge(sitePages, skip, take)
var all = sitePages.SelectMany(p => p.Items)
    .OrderByDescending(r => r.Entry.TimeUtc)
    .ThenBy(r => r.Entry.Site.Value, StringComparer.Ordinal)
    .ThenByDescending(r => r.Id);
return new AuditPage(all.Skip(skip).Take(take).ToList(), NextCursor: null, Total: sitePages.Sum(p => p.Total));

// AuditCollector.CollectNewestAsync(Func<AuditQuery, CancellationToken, Task<AuditPage>> source, AuditQuery q, int need, ct)
var first = await source(q with { Limit = Math.Min(need, 500), Before = null }, ct);
var items = new List<AuditRecord>(first.Items); var cursor = first.NextCursor;
while (items.Count < need && cursor is not null)                                   // X-10 beyond 500
{
    var next = await source(q with { Limit = 500, Before = cursor }, ct);
    items.AddRange(next.Items); cursor = next.NextCursor;
}
return new AuditPage(items.Take(need).ToList(), null, first.Total);
// CollectAllAsync: same loop with need = int.MaxValue (CSV, G2).
// Sources: local  = (q, ct) => _auditLog.QueryAsync(q, ct)
//          remote = async (q, ct) => (await _peers.GetAuditAsync(site, me, q, ct)) is { IsSuccess: true } r ? r.Value : throw new PeerUnavailable(r.Failure)
//          (private exception type inside the collector, caught in the page → W-T99 + W-A30 once per request)

// AuditModel.OnGetAsync()  — filters bound from the query string (SupportsGet)
if (!Me.IsAdmin) return NotFound();
var f = AuditFilter.FromQuery(Request.Query, today: TodayLocal());                // G6 defaults, swap, page ≥ 1
var q = f.ToQuery(_zone);   // _zone = meetOptions.Value.ResolveDisplayTimeZone() (02), read once in the ctor; AuditQuery(FromUtc, ToUtc, Group, Text, Limit, Before null)
var need = f.Page * PageSize;                                                      // PageSize = 50 (W-122, U Q-9)
var pages = new List<AuditPage>(); SiteInfo? unreachable = null;
foreach (var site in f.SelectedSites(_sites))
{
    if (site.IsHome) { pages.Add(await _collector.CollectNewestAsync(Local, q, need, ct)); continue; }
    if (!_board.Get(site.Id) is fresh) { unreachable = site; continue; }           // G8: no call
    try { pages.Add(await _collector.CollectNewestAsync(Remote(site), q, need, ct)); }
    catch (PeerUnavailable e) { unreachable = site; await AuditPeerFailureAsync(site, e.Failure); }   // W-A30, P-20.3
}
Page = AuditMerge.Merge(pages, (f.Page - 1) * PageSize, PageSize);
Notice = unreachable is null ? null : UiText.AuditSiteUnreachable(unreachable, _sites.Home);   // W-T99, role="status"
// "Showing {a}–{b} of {total} events": a = skip+1, b = skip + Items.Count; total 0 → "No events match these filters." (view label)
// Previous disabled when Page = 1; Next disabled when b ≥ total.

// AuditModel.OnPostCsvAsync()  — hidden fields carry the filters (G3)
if (!Me.IsAdmin) return NotFound();
collect ALL from each selected site (CollectAllAsync); a peer failure → that site's events are left out (§ 8 Q4) and the
  W-A23 details get " · site X unreachable"; W-A30 for the failed call
var rows = AuditMerge.Merge(pages, 0, int.MaxValue).Items;
await _auditLog.WriteAsync(new AuditEntry(now, home, new ActorRef(Me.User, null), AuditEventType.AuditLogExported,
    null, null, UiText.AuditExportedDetails(...)), ct);                             // W-A23, home site
return File(AuditCsvWriter.Write(rows, _sites), "text/csv; charset=utf-8", $"meet-audit-{f.From:yyyy-MM-dd}-{f.To:yyyy-MM-dd}.csv");

// AuditCsvWriter.Write(rows)  (W-123, G2)
// header: TimeUtc,Site,User,Username,Event,Details
// TimeUtc = r.Entry.TimeUtc.ToString("yyyy-MM-ddTHH:mm:ssZ", InvariantCulture)
// Site = site id (x/y); User = display name or "System"; Username = sAMAccountName or ""; Event = AuditEventTypes display name
// Cell(v): if v starts with '=', '+', '-', '@', '\t', '\r' → "'" + v;  if v contains ',', '"', '\r', '\n' → "\"" + v.Replace("\"", "\"\"") + "\""
// lines joined with "\r\n" (RFC 4180); bytes = UTF8 preamble + UTF8.GetBytes(text)

// AdminEndpoints (extend 16)
group.MapGet("/audit", async (HttpRequest req, PeerRequestContext peer, IAuditLog log, CancellationToken ct) =>
{
    if (!IsAdmin(peer)) return PeerProblem.Forbidden(PeerErrorCodes.NotAdmin);                            // G4
    if (!TryParseAuditQuery(req.Query, out var q)) return PeerProblem.InvalidRequest();                   // limit 1–500, times, group (G7)
    var page = await log.QueryAsync(q, ct);
    return Results.Json(ToDto(page), PeerJsonContext.Default.AuditPageDto);                              // never audited (P-20.4)
});
group.MapGet("/setup", (PeerRequestContext peer, SiteSetupReader reader) =>
    IsAdmin(peer) ? Results.Json(reader.LocalSetupDto(), PeerJsonContext.Default.SetupDto) : PeerProblem.Forbidden(PeerErrorCodes.NotAdmin));

// CertificateExpiryView.Describe(expiresUtc, nowUtc, zone) → (string Text, Kind Plain|Caution|Attention|Unknown)  (G11)
// Date = DisplayFormat.Date(expiresUtc, zone) (02, "21 Dec 2026")
// null → ("Unavailable", Unknown); expiresUtc <= nowUtc → ($"Expired {Date}", Attention)
// n = (ToLocal(expiresUtc).Date − ToLocal(nowUtc).Date).Days; n <= 30 → ($"{Date} · in {n} days" | $"{Date} · today", Caution); else (Date, Plain)

// SetupModel.OnGetAsync()
if (!Me.IsAdmin) return NotFound();
Rows = [ Local row from SiteSetupReader (marked "this site") ] + for each peer:
   stale → Row(site, address from Meet:Peers config BbbHost, "Unavailable" cells)                         // W-127, G8
   else GetSetupAsync → Success → Row(value) | failure → "Unavailable" cells + W-A30
Meetings / Load levels / Roles lists from THIS site's options (W-128–W-130):
   "2, at both sites together" (MeetingOptions.MaxLiveMeetingsPerOrganiser)
   "1 minute after the last person leaves" (BbbOptions.ExpireWhenLastUserLeftMinutes; "minute"/"minutes")
   "Ends after 5 minutes" (ExpireIfNoUserJoinedMinutes)
   "One file, up to 30 MB" (PresentationOptions.MaxBytes / 1,048,576, rounded down)
   "Off, always" (Recording)
   "120 people or 40 video streams", "CPU 85% or memory 85%", "60% of full" (LoadLevelOptions)
   "Every 10 seconds; the other site every 15", "45 seconds without a status" (StatusOptions)
   Admins / Organisers: DirectoryOptions.AdminGroupName / OrganiserGroupName (monospace, U-5.2); "Any System O user can sign in and join";
   "System O Active Directory, over LDAPS"
```

```html
<!-- Audit.cshtml — title "Meet – Audit log" (U-2.2) -->
<h1>Admin</h1> <partial name="_AdminTabs" model="AdminTab.Audit" />
<section aria-labelledby="audit-h">
  <div class="section-head"><h2 id="audit-h">Audit log</h2>
    <form method="post" asp-page-handler="Csv"> hidden from,to,site,group,q
      <button type="submit" class="btn btn--secondary btn--sm">download-icon Export CSV</button></form></div>
  <form id="filters" method="get" role="search" aria-label="Filter events" class="filters">
    <label>From <input type="date" name="from" value="yyyy-MM-dd"></label>  <label>To <input type="date" name="to" …></label>
    <label>Site <select name="site"><option value="both">Both sites</option><option value="x">Site X</option>…</select></label>
    <label>Event <select name="group"><option value="">All events</option><option value="SignIns">Sign-ins</option>
      <option value="Meetings">Meetings</option><option value="OwnersAndRoomPasswords">Owners and room passwords</option>
      <option value="AdminActions">Admin actions</option><option value="PeerCalls">Peer calls</option></select></label>
    <label>User or meeting <input type="search" name="q" placeholder="for example slee" maxlength="100"></label>
    <button type="submit" class="visually-hidden">Apply filters</button>                     <!-- G10 -->
  </form>
  @if (Model.Notice is not null) { <div role="status" class="notice notice--attention">@Model.Notice</div> }   <!-- W-T99 -->
  <div class="table-card"><table class="table table--audit">
    <caption class="visually-hidden">Audit events, newest first</caption>
    <thead><tr><th scope="col">Time</th><th scope="col">Site</th><th scope="col">User</th><th scope="col">Event</th><th scope="col">Details</th></tr></thead>
    <tbody> row: Time = DisplayFormat.AuditTime(utc, zone, sameDay: From == To) (U Q-22; zone from MeetOptions.ResolveDisplayTimeZone()); Site = X/Y; User = display name, username, or System (U-12.5);
            Event: failure types (SignInFailed, PasswordChangeFailed, PeerCallFailed, RoomPasswordBlocked) → <span class="event--failure">icon text</span>;
            Details </tbody></table></div>
  <div class="paging"><p aria-live="polite">Showing a–b of N events</p>
    <nav aria-label="Pages"><button type="submit" form="filters" name="page" value="p-1" class="btn btn--secondary btn--sm" disabled?>Previous</button>
                            <button type="submit" form="filters" name="page" value="p+1" class="btn btn--secondary btn--sm" disabled?>Next</button></nav></div>
  <p class="note">@W-T100</p>
</section>

<!-- Setup.cshtml — title "Meet – Setup" -->
<h1>Admin</h1> <partial name="_AdminTabs" model="AdminTab.Setup" />
<p class="lead">@W-T101</p>
<section aria-labelledby="setup-sites-h"><h2 id="setup-sites-h">Sites</h2>
  table (caption visually hidden "Sites and their certificates"): Site (+ "this site"), Address (monospace), Versions "Meet 1.4.0 · BBB 3.0.39 · 1a2b3c4",
  Peer certificate expires, HTTPS certificate expires → plain date | caution pill (warning icon) "21 Dec 2026 · in 21 days" | attention pill (cross icon) "Expired 2 Nov 2026"
  <p class="note">@W-T102</p></section>
<div class="setup-grid"> three <section aria-labelledby> cards: Meetings, Load levels, Roles and sign-in — each a <dl> </div>
```

### Integration points
| Concern | Change |
| --- | --- |
| Options | `Meet:Setup:HttpsCertificateFile`, `Meet:Setup:BbbVersion` (`SetupDisplayOptions`); reads `Meet:PeerTls:*CertificateFile` (never `*KeyFile`) |
| Peer API | `GET /internal/audit`, `GET /internal/setup` in `AdminEndpoints` (extend 16); DTOs; client methods |
| Razor | `Pages/Admin/Audit`, `Pages/Admin/Setup`; `_AdminTabs` (16) links already point here |
| JS/CSS | `wwwroot/js/admin-audit.js`; filter, paging, Setup, pill classes in `site.css` |
| Audit | W-A23 at the home site on export; W-A30 for failed peer reads; no audit for views |
| Deploy | PRP 21 renders `Meet:Setup:BbbVersion` and mounts `meet.crt` (D-59, D-101) — no change here |

## 6. Validation loop

Conforms to PRP 01.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `Merge_TwoSites_NewestFirstAcrossSites` | `Meet.Core.Tests` (`Audit/AuditMergeTests.cs`) | interleaved by time | X-10, W-120 |
| `Merge_SameTime_TiesBySiteThenIdDescending` | Core | x before y; higher id first | G1 |
| `Merge_SkipTake_SlicesPageAndTotalIsSum` | Core | page 2 of 50; total = Σ | W-122 |
| `Merge_OneSiteEmpty_ReturnsOther` | Core | — | W-124 |
| `CollectNewestAsync_NeedUpTo500_OneCall` / `CollectNewestAsync_Need1200_WalksCursorsThreeCalls` | `Meet.Web.Tests` (`Admin/AuditCollectorTests.cs`, fake source) | limits 500,500,500; stops at need | X-10 |
| `CollectAllAsync_WalksUntilCursorNull` | Web | every item | W-123 |
| `AuditFilter_Defaults_LastSevenDaysInDisplayZone` / `_FromAfterTo_Swapped` / `_ToQuery_ConvertsLocalDayBoundsToUtc` | Web (`FakeTimeProvider`, zone `Europe/London` across a DST change) | `[From 00:00, To+1 00:00)` local → UTC | G6, W-121 |
| `Write_HeaderColumnsAndIsoTimes` | Web (`AuditCsvWriterTests`) | `TimeUtc,Site,User,Username,Event,Details`; `2026-11-30T09:31:04Z` | W-123 |
| `Write_StartsWithUtf8Bom_NonAsciiNamesRoundTrip` | Web | `EF BB BF`; `Zoë Ó'Brien` intact | G2 |
| `Write_FormulaLikeCells_PrefixedWithQuote` (`[Theory]` `=1+1`, `+SUM()`, `-2`, `@cmd`, `\tx`) | Web | `'=1+1` … | G2 |
| `Write_CommaQuoteNewline_QuotedAndEscaped` | Web | RFC 4180 | G2 |
| `Describe_ExpiresIn31Days_Plain` / `_In30Days_CautionWithCount` / `_Today_CautionToday` / `_Expired_AttentionExpired` / `_Null_Unavailable` | Web (`CertificateExpiryViewTests`, `FakeTimeProvider`) | 30-day boundary in the display zone | W-127, U Q-24, G11 |
| `SiteSetupReader_ReadsPublicCertsOnly_EarliestPeerExpiry` | Web (`TestCertificateAuthority` PEM files in `TempFolder`, chain file with leaf first) | leaf `NotAfter`; earliest of client/server | P-11.2, G5 |
| `SiteSetupReader_UnreadableCertificate_UnavailableAndOneLog` | Web | no exception; log has the path only | G12 |
| `SetupSource_NeverOpensKeyFiles` | Web (`SourceScanner` over `SiteSetupReader.cs`, `AdminEndpoints.cs`) | no `KeyFile`, `SecretFile.Read`, `PRIVATE KEY` | G5, D-59 |
| `Setup_Get_DtoContainsNoSecret` | Web (Integration, `PeerPairFixture`) | serialised JSON contains none of: DB key, BBB secret, LDAP password, any key file content, `PRIVATE KEY`, `/run/secrets` | P-11.2 |
| `Audit_GetPeer_NotAdminInAd_403` / `Setup_GetPeer_NotAdminInAd_403` | Web (Integration) | caller-side admin ignored | P-3.2, G4 |
| `Audit_GetPeer_LimitOutOfRangeOrBadTimes_400` / `_UnknownEventType_400` | Web (Integration) | — | P-11.3, G7 |
| `Audit_GetPeer_TextFilterAppliesToUserAndMeeting` | Web (Integration) | `user=slee` matches username and a meeting named "slee review" | G7, W-121 |
| `Audit_Page_FiltersAndPagingAcrossTwoSitesWithTies` | Web (Integration, `PeerPairFixture`, 120 events per site, some equal times) | page 3 rows = merge slice; count line `Showing 101–150 of 240 events`; Previous/Next states | W-122, X-10 |
| `Audit_Page_PageElevenWalksCursorsBeyond500` | Web (Integration) | correct rows for page 11 (needs 550 per site) | X-10 |
| `Audit_Page_SiteFilterYOnly_NoPeerCall` | Web (Integration, `FakePeerClient` count 0 when only home selected) | — | W-121 |
| `Audit_Page_PeerDown_ShowsW_T99LocalOnlyAndAuditsW_A30` / `Audit_Page_PeerStale_ShowsW_T99WithoutCall` | Web (Integration) | `role="status"` notice; local rows; W-A30 only when a call failed | W-124, G8 |
| `Audit_Page_FailureEventsStyledAndNamed` | Web (Integration) | `Sign-in failed`, `Peer call failed` cells carry the failure class and icon | U-10 |
| `Audit_Page_TimeColumn_SecondsOnlyWhenFromEqualsTo` | Web (Integration) | `09:31:04` vs `30 Nov 09:31:04` | U Q-22 |
| `Audit_PostCsv_AllMatchingEventsBothSitesAndAuditRow` | Web (Integration, 1,200 events across sites) | every row present, newest first; one W-A23 at home with the filter summary; file name `meet-audit-2026-11-24-2026-11-30.csv` | W-123, W-A23 |
| `Audit_PostCsv_WithoutAntiforgery_400` | Web (Integration) | G3 | W-5 |
| `Audit_NonAdmin_GetAndPost_404` / `Setup_NonAdmin_404` | Web (Integration) | — | W § 12 |
| `Audit_Get_RendersCanvasAdminAudit` | Web (Integration, AngleSharp) | tab strip `aria-current` on Audit log; `role="search"` `aria-label="Filter events"`; five labelled controls; caption; `scope="col"`; `nav aria-label="Pages"`; W-T100 | U-1, U-15 |
| `Setup_Get_RendersCanvasAdminSetup` | Web (Integration) | W-T101, Sites table with `this site`, versions line, W-T102, three `<dl>` sections with values from options | W-126–W-130 |
| `Setup_Get_PeerUnreachable_RowShowsUnavailable` | Web (Integration) | address from config, other cells `Unavailable`; W-A30 | W-127 |
| `Audit_AllStates_PassHtmlAssert` / `Setup_AllStates_PassHtmlAssert` | Web (Integration) | U-15.1 | U-15 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, development fakes, signed in as a fake admin):
- [ ] `/admin/audit` shows the sign-in and meeting events made while clicking around; filters apply on change and on
      Enter; Previous/Next keep the filters in the URL; keyboard-only works.
- [ ] Export CSV downloads `meet-audit-<from>-<to>.csv`; it opens in Excel (or LibreOffice) with correct accents and a
      header row; a cell crafted to start with `=` shows as text; the audit log then shows `Audit log exported`.
- [ ] `/admin/setup` matches *Canvas › AdminSetup*; with a development certificate expiring in 21 days the caution
      pill shows `· in 21 days`.

Lab (needs PRP 21, the lab and peer certificates; record under *Deviations* until run):
- [ ] The two `docs/test-plan.md` cases from task 11 pass from Y and from X.

## 7. Anti-patterns

- Don't merge by asking each site for "page p" (X-10): ask for the newest p×50 and slice the union (G1).
- Don't export only the visible page; don't build CSV by string concatenation without escaping (G2).
- Don't GET the export (it writes W-A23, G3); don't audit page views (P-20.4).
- Don't read private keys or secret files for Setup, and never return a path or secret in `SetupDto` (G5).
- Don't call a stale peer (G8); don't show a peer's raw error or code to the admin (U-11.2.1).
- Don't compute "in {n} days" from UTC midnight or from `TotalDays` rounding (G11).
- Don't make Setup editable or add any control to it (W-126).

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | W Q-14 / U Q-9: audit page size | no | 50 per page; filters and page in the query string | you |
| 2 | W Q-17: audit retention | no | 365 days (PRP 03's `AuditRetentionDays`), until security sets it | security |
| 3 | U Q-22: audit time format | no | `HH:mm:ss` when From = To, else `d MMM HH:mm:ss` (e.g. `30 Nov 09:31:04`), display zone | you |
| 4 | CSV when the other site can't be reached | no | Export this site's events only; W-A23 details say `· site X unreachable`; the page already shows W-T99 | you |
| 5 | Certificate expiring today (n = 0) | no | Caution pill `{date} · today` | you |
| 6 | `Meet:Setup:BbbVersion` empty (not rendered yet) | no | Versions cell `Meet {version} · BBB unknown` | — |
| 7 | CSV site column: id (`x`) or name (`Site X`) | no | Site id, lower case (machine-friendly); the page shows `X` as drawn | you |
| 8 | Cap on CSV size | no | None (365 days of events fit in memory); revisit if exports exceed ~50 MB | you |
| 9 | Event filter "Admin actions" also lists `Meeting ended by admin` (W-A22 is in two groups) | no | `AuditEventTypes.GroupOf` (02) decides; a type has one group (`Meetings`), so it appears under Meetings | you |

## Contract gaps raised by this PRP

1. **Audit query wire mapping.** P-11.3 has `eventType`, `user` and `meeting`; `AuditQuery` has `Group` and one
   `UserOrMeeting`. This PRP sends the group name as `eventType` and the text as `user`, and the host maps
   `user ?? meeting` → `UserOrMeeting` (G7). Write it into § 8's audit row and P-11.3.
2. **`AuditItemDto.meeting` shape** is `{id,name}?` in § 8 with no DTO type. This PRP adds `AuditMeetingDto(Guid Id,
   string? Name)` (owner 17). Add its row to § 8. **Resolved:** the row is in contracts § 8.
3. **`SetupDto` sub-shapes** (`limits`, `loadLevels`, `timers`, `groups`) have no types. This PRP uses string-keyed
   dictionaries with the P-11.2 member names as keys (no new types). Record it in § 8.
4. **`SiteSetup` members** are not defined in § 4.8. This PRP defines them (§ 5): only what the Sites table needs; the
   Meetings, Load levels and Roles lists come from this site's own options (W-128–W-130 "values come from
   configuration"). Write the members into § 4.8.
5. **CSV `Username` column needs the peer's usernames.** `PersonDto.username` is marked "proposed additive" (09);
   this PRP requires it on `AuditItemDto.user`. Confirm 09 shipped it; if not, add it (additive, P-4.1) and record a
   *Deviation*.

## Deviations

