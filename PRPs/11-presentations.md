---
id: 11-presentations
title: Presentations — validation, storage, signed fetch, cleanup
status: ready
depends_on: [10-meetings-local-lifecycle]
group: 3
milestone: v1
confidence: 7/10
---

# PRP 11 — Presentations — validation, storage, signed fetch, cleanup

> `depends_on`: **10** gives `HostedMeetingService.CreateAsync` (the B-17 create order this PRP slots into),
> `MeetingEndHandler` (B-27, where the file is deleted after commit), `StartupSweepService` (W-106, where the
> B-37 sweep runs), `IRoomPasswordHasher`/`EndCallbackToken` (the pattern for a token that is never logged) and the
> anonymous `/bbb/meeting-ended/…` endpoint mapping that `PresentationEndpoint` sits beside. Through 10 this PRP also
> uses 03 (`IRoomStore`, the `Rooms.PresentationFilePath`/`PresentationName` columns, Data Protection keys in the
> database), 05 (`BbbCreateMeetingRequest.PresentationUrl`/`PresentationName`, `BbbOptions.CallbackBaseUrl`) and 06
> (`ServiceRegistration`, `KestrelSetup`, `MeetWebApplicationFactory`).

## 1. Goal

A hosting Meet accepts one optional presentation file with a create, checks it by extension, size and content
signature (never by the browser's MIME type), stores it on the encrypted data disk under
`/data/presentations/{meetingId}/{random}.{ext}`, and hands BBB a 15-minute, reusable, signed URL on itself as
`preUploadedPresentation` with a safe `preUploadedPresentationName`. BBB fetches the file anonymously from
`GET /bbb/presentations/{meetingId}?token=…`; anything else gets 404. The file disappears when the meeting ends (end
handler), when the create fails (any step after the file was written), and at start-up when no room owns it (sweep).
The two upload routes (New meeting, PRP 14; peer create, PRP 12) can raise their request limits to the presentation
limit plus 1 MB with one helper; every other route keeps Kestrel's default.

**Definition of done**
- [ ] `PresentationUpload`, `PresentationRules`, `IPresentationStore`, `IPresentationLinkSigner` exist in
      `src/Meet.Core/Presentations/`, and `PresentationOptions` in `src/Meet.Core/Options/`, one public type per file,
      with the members in § 5.
- [ ] `FilePresentationStore`, `DataProtectionPresentationLinkSigner` exist in `src/Meet.Web/Infrastructure/`;
      `PresentationEndpoint` in `src/Meet.Web/BbbEndpoints/`; the internal `PresentationRequestLimits` helper in
      `src/Meet.Web/Infrastructure/`.
- [ ] `HostedMeetingService.CreateAsync` validates the file before the room is saved, stores it, passes the signed URL
      and safe name to BBB, and deletes the file on every failure after it was written (tests in § 6).
- [ ] `MeetingEndHandler` deletes the meeting's presentation folder after commit; a failure is logged and left for the
      sweep (B-27). `StartupSweepService` deletes orphan presentation folders after its W-106 pass (B-37).
- [ ] `GET /bbb/presentations/{meetingId:guid}?token=` serves the file with the content type for its extension, and
      answers 404 for a missing, bad, expired or mismatched token, a missing room or a missing file.
- [ ] A Kestrel-level test proves a body of `MaxBytes + 1 MB` passes on a route with the helper and a body over the
      default 30,000,000 bytes is refused on a route without it.
- [ ] No token, URL with a token, or file content appears in any log line (log-capture test).
- [ ] `tools/check-all.sh` passes.
- [ ] Level 3 checks ticked, or listed under *Deviations* (the real BBB fetch is L-10, PRP 22).

## 2. Why

- Organisers can open a meeting with their slides already loaded (*Doc › Web App › User flows › 2. Start a new
  meeting*, "Presentation (optional)"; *Canvas › NewRoom* `#deck`). The only control on uploads in v1 is type, size and
  signature (W Q-9, B OQ-6), so those checks must be exact and must run at the hosting site every time (B-35).
- A file left on disk after its meeting is data kept longer than the product promises (W-89, W-103, *Doc › Data model
  (sketch)* Rooms row: "deleted when the meeting ends, along with its presentation file").
- Unblocks **12** (the peer create carries the file; the host re-validates through `CreateAsync`), **14** (the New
  meeting form posts the file; its client check mirrors `PresentationRules`), **22** (L-10 proves each type opens
  offline with Collabora off) and **17** (Setup shows `One file, up to 30 MB` from `PresentationOptions`).
- Rules: W-72, W-86, W-89, W-103, W-T53, W-T59, W-T60; B-17, B-27, B-35–B-40; P-4.8, P-8.1, P-8.3; X-3; U-11.1 (file
  row), U-11.1.2.

## 3. Scope

**In scope**
- Core: `PresentationUpload`, `PresentationRules` (pure), `IPresentationStore`, `IPresentationLinkSigner`,
  `PresentationOptions`; `MeetDefaults` additions (extended by 11).
- Web: `FilePresentationStore`, `DataProtectionPresentationLinkSigner`, `PresentationEndpoint`,
  `PresentationRequestLimits` (internal), options binding and start-up validation, DI.
- Extensions: `HostedMeetingService.CreateAsync` (presentation branch), `MeetingEndHandler` (file delete),
  `StartupSweepService` (B-37 sweep), `IRoomStore`/`RoomStore` `GetPresentationPathAsync` (Contract gap 1).
- Tests in `Meet.Core.Tests` and `Meet.Web.Tests` (§ 6); a lab case in `docs/test-plan.md` that PRP 22 runs.

**Explicitly out of scope** (and the PRP that owns it instead)
- The file input on New meeting, its `accept` list, the 30 MB client check (U-11.1.2), keeping the upload for the
  form post and applying the request limit to `/meetings/new` — **PRP 14** (it calls this PRP's helper).
- Carrying the file over the peer API (multipart part `presentation`) and applying the limit to
  `POST /internal/meetings` — **PRP 12** (it calls this PRP's helper).
- The BBB `create` parameter encoding of `preUploadedPresentation` / `preUploadedPresentationName` — **PRP 05**
  (this PRP fills `BbbCreateMeetingRequest.PresentationUrl` and `PresentationName`).
- The `Rooms.PresentationFilePath`/`PresentationName` columns and Data Protection key storage — **PRP 03** (already
  in `InitialCreate`; no migration here).
- Proving that BBB 3.0.39 fetches the URL and converts every type offline, and the HAProxy/bbb-web trust path to
  `https://meet.bbb.internal` — **PRP 22** (L-2, L-10, T-7).
- Admin › Setup's `Presentation upload` row — **PRP 17** (reads `PresentationOptions.MaxBytes`).
- Virus scanning — not in v1 (W Q-9; external decision below).

**External dependencies** (never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| Virus-scanning policy for uploads (W Q-9, B OQ-6, D OQ-D22) | you, security | Ships type, size and signature checks only, as the accepted v1 risk; § 8 Q1 |
| Server certificate for `meet.bbb.internal` trusted by bbb-web (BBB fetches the signed URL through HAProxy) | security | Unit and integration tests run; the real fetch waits for PRP 22 in the lab |
| Lab VMs, lab CA, lab DNS (`meet.bbb.internal` → own VM) | infra | Level 3 lab check waits |

## 4. Context

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` W-72 (check by extension and signature), W-86 (upload kept for the life of the post), W-89 (store, signed URL, delete at end), W-103 (file deleted after commit), § 8.1 Presentation row, W-T53, W-T59, W-T60 |
| BBB rules | `PRPs/ai_docs/bbb-integration.md` B-17 (create order), B-27 (end routine, file after commit), B-35 (accepted file), B-36 (storage path, safe name), B-37 (lifetime, sweep), B-38 (signed fetch URL), B-39, B-40, § 4.1 rows `preUploadedPresentation*`, § 8 item 8 (tests), L-10, OQ-6, OQ-16, OQ-17 |
| Peer rules | `PRPs/ai_docs/peer-and-routing.md` P-4.8 (request size), P-8.1 (part `presentation`), P-8.3 (host deletes room and file on BBB failure) |
| Seams and names | `PRPs/ai_docs/contracts.md` § 3.9, § 3.13 rows `FilePresentationStore`, `DataProtectionPresentationLinkSigner`, `PresentationEndpoint`, `StartupSweepService`; § 4.6 (`HostCreateCommand`, `HostCreateResult.TooLarge`); § 6 `Rooms` columns; § 7 `Meet:Presentations:*`; § 9 route row; X-3, X-12, X-19 |
| Deployment | `PRPs/ai_docs/deployment.md` D-62 (data on the encrypted disk), D-100 (`read_only: true`, `tmpfs: /tmp`, 2 GB memory), D-110 |
| Design doc | `docs/architecture.html` › Web App › "User flows" › "2. Start a new meeting (organiser)" (paragraph "Presentation (optional)"); › "Data model (sketch)" (Rooms row); › "Web app questions" ("Presentation uploads"); › "Meeting screen (BBB client)" |
| Canvas | `design/meet-canvas/NewRoom.dc.html` — `#deck`, `#deck-hint`, `accept` list (the form itself is PRP 14) |

### Existing code and files to read first
| File | Why |
| --- | --- |
| `PRPs/ai_docs/contracts.md` §§ 3.9, 4.2, 4.6, 6, 7 | Every signature here is copied from there |
| `src/Meet.Core/Meetings/HostedMeetingService.cs`, `HostCreateCommand.cs`, `HostCreateResult.cs` (PRP 10) | Find where input validation ends and `IRoomStore.AddAsync` starts; how failures call `DeleteUnstartedAsync`; how P-8.5 idempotent retry / `MeetingExists` is decided |
| `src/Meet.Core/Meetings/MeetingEndHandler.cs` (PRP 10) | Where `IRoomStore.EndAsync` commits and returns `EndedRoom` |
| `src/Meet.Web/Background/StartupSweepService.cs` (PRP 10) | The W-106 pass this PRP's sweep follows |
| `src/Meet.Web/BbbEndpoints/MeetingEndedEndpoint.cs` (PRP 10) | The mapping pattern (anonymous, user listener, no token in logs) to copy |
| `src/Meet.Core/MeetDefaults.cs`, `src/Meet.Core/Text/UiText.cs` (PRP 02) | Add constants here; find the W-T59 and W-T60 members (search for `W-T59`) |
| `src/Meet.Core/Options/BbbOptions.cs` (PRP 05) | `CallbackBaseUrl` type and value |
| `src/Meet.Data/Stores/RoomStore.cs` (PRP 03) | Add `GetPresentationPathAsync` (Contract gap 1) |
| `src/Meet.Web/Composition/ServiceRegistration.cs`, `Hosting/KestrelSetup.cs` (PRP 06) | DI, options binding; confirm the user listener keeps Kestrel's default body limit |
| `appsettings.json`, `appsettings.Development.json` (PRP 06) | Add the `Meet:Presentations` section and a dev path |
| `tests/Meet.Testing/**` (PRP 01, 03, 05, 06) | `TempFolder`, `TempDatabase`, `FakeBbbServer` (records create parameters), `MeetWebApplicationFactory`, `FixedOptionsMonitor<T>` |

### Library / API notes (pinned in `Directory.Packages.props` by PRP 00; .NET 10 shared framework)
| Package / API | Used for |
| --- | --- |
| `Microsoft.AspNetCore.DataProtection` (shared framework 10.0.x) — `IDataProtectionProvider.CreateProtector(string purpose)`, `DataProtectionAdvancedExtensions.ToTimeLimitedDataProtector()`, `ITimeLimitedDataProtector.Protect(string, DateTimeOffset expiration)`, `Unprotect(string, out DateTimeOffset expiration)` | The fetch token (B-38). Keys persist in the database (PRP 03), so a token survives a restart |
| `Microsoft.AspNetCore.Mvc.RequestSizeLimitAttribute` (implements `IRequestSizeLimitMetadata`), `RequestFormLimitsAttribute` (implements `IFormOptionsMetadata`), `IHttpMaxRequestBodySizeFeature`, `Microsoft.AspNetCore.Http.Features.FormOptions` | Per-route upload limits (P-4.8) |
| `Microsoft.AspNetCore.Http.Results.File(Stream, string contentType)` | Serving the file |
| BCL `System.IO`: `Directory.CreateDirectory(string, UnixFileMode)`, `FileStreamOptions { Mode, Access, Share, Options, UnixCreateMode }`, `Stream.ReadAtLeastAsync`, `ArrayPool<byte>.Shared`, `System.Security.Cryptography.RandomNumberGenerator.GetBytes` | Storage |
| Tests: xUnit 2.9.x, FluentAssertions 7.2.x, `Microsoft.AspNetCore.Mvc.Testing` 10.0.x, `Microsoft.Extensions.TimeProvider.Testing` 10.0.x | § 6 |

Air gap: nothing here fetches from outside. BBB fetches from this Meet through the local HAProxy (X-19).

### Known gotchas
```
# CRITICAL G1: Kestrel's default MaxRequestBodySize is 30,000,000 bytes (≈ 28.6 MiB), LESS than the 31,457,280-byte
#   limit. A 30 MB file fails with 413 before any Meet code runs unless the upload route raises the limit.
#   FormOptions.MultipartBodyLengthLimit defaults to 128 MiB, so only the Kestrel limit bites today; set both anyway
#   so a later default change can't break uploads. Do NOT raise the global Kestrel limit: every other route keeps
#   the default (P-4.8). PresentationRequestLimits applies RequestSizeLimitAttribute + RequestFormLimitsAttribute as
#   endpoint metadata. The Kestrel-level test in § 6 proves the metadata is honoured; if it is not, the fallback is
#   an endpoint filter that sets IHttpMaxRequestBodySizeFeature.MaxRequestBodySize before the form is read (only
#   possible while IsReadOnly is false, i.e. before anything reads the body) — record it as a Deviation.
# CRITICAL G2: TestServer (WebApplicationFactory's in-memory server) does NOT enforce MaxRequestBodySize. A limit test
#   through MeetWebApplicationFactory passes even when the limit is wrong. The limit test runs on real Kestrel
#   (127.0.0.1, port 0).
# CRITICAL G3: The MeetingExists / idempotent-retry path (P-8.5) must be decided BEFORE the file is stored, and must
#   never call IPresentationStore.DeleteAsync: DeleteAsync(meetingId) removes the whole folder of that meeting id,
#   which then belongs to the EXISTING room. Order in CreateAsync: organiser → input → accepting → healthy → not full
#   → id unused (or P-8.5) → presentation checks → SaveAsync → AddAsync → BBB create. Cheap refusals before the 30 MB
#   write.
# CRITICAL G4: Data Protection's time-limited protector checks expiry against the SYSTEM clock, not TimeProvider.
#   Use the Protect(string, DateTimeOffset expiration) overload with expiration = TimeProvider.GetUtcNow() + lifetime,
#   AND compare the expiration returned by Unprotect with TimeProvider.GetUtcNow() yourself. Then FakeTimeProvider
#   tests work and production has two consistent checks.
# CRITICAL G5: Unprotect throws CryptographicException for a tampered/expired/foreign payload and FormatException for
#   text that is not base64url. Catch both, return false. Never let either become a 500 (a 500 tells a scanner more
#   than a 404).
# CRITICAL G6: ASP.NET Core's hosting diagnostics log "Request starting HTTP/1.1 GET https://…/bbb/presentations/…
#   ?token=…" at Information (category Microsoft.AspNetCore.Hosting.Diagnostics). PRP 10 faced the same with the
#   callback token: confirm that category is at Warning in appsettings.json (PRP 06/10) and keep the log-capture
#   test in § 6. Never log the token, the full URL or the query string yourself (B-6).
# G7: Directory.CreateDirectory(path, UnixFileMode) and FileStreamOptions.UnixCreateMode throw
#   PlatformNotSupportedException on Windows, and the workstation is Windows. Guard with
#   if (!OperatingSystem.IsWindows()) (the platform analyzer CA1416 then stays quiet). Linux: folders 0700
#   (UserRead|UserWrite|UserExecute), files 0600.
# G8: Never trust upload.Length or the multipart Content-Type. Length is checked first (cheap refusal), and the copy
#   loop counts real bytes and aborts as soon as the count passes MaxBytes (a client can lie about Length). The
#   store then deletes the partial file and throws System.IO.InvalidDataException; CreateAsync maps it to TooLarge.
# G9: The signature check needs the first bytes, and the store needs the whole stream. PresentationUpload.OpenAsync
#   MUST return a new stream positioned at 0 on every call (IFormFile.OpenReadStream does; the PRP 12 host endpoint
#   uses IFormFile too). CreateAsync opens once for the head, disposes, and the store opens again (Contract gap 2).
# G10: ASP.NET Core buffers a multipart file over 64 KiB to a temp file in Path.GetTempPath(); the container has
#   read_only: true and tmpfs /tmp (D-100), and tmpfs counts against the 2 GB memory limit. Two concurrent 30 MB
#   uploads are fine; do not raise MemoryBufferThreshold.
# G11: The original file name is attacker-controlled ("..\..\x.pdf", "a/b.pdf", "x.pdf\0.exe", 4,000 characters, RTL
#   override). It is NEVER part of a path: the stored name is random + the validated lower-case extension. It is
#   reduced by SafeDisplayName only for BBB's preUploadedPresentationName and Rooms.PresentationName.
# G12: BBB chooses its converter by the extension of preUploadedPresentationName; SafeDisplayName must keep the
#   (lower-case) extension (B-36). ".jpeg" stays ".jpeg"; do not rename it to ".jpg".
# G13: The sweep must not delete a folder whose create is still in flight (file saved, room not yet added). The
#   sweep runs once after the first successful getMeetings, which can coincide with a create. FilePresentationStore
#   skips folders last written within MeetDefaults.PresentationSweepGrace (10 minutes) of TimeProvider.GetUtcNow().
# G14: OpenRead(path) receives a path that came from the database. Resolve it with Path.GetFullPath and refuse
#   anything not under the configured root + separator (defence in depth; a tampered row must not serve /etc/passwd).
# G15: Office and OpenDocument files are ZIPs; the signature check only proves "a ZIP". A renamed .zip or .jar passes
#   as .docx. That is the documented v1 risk (W Q-9); BBB's converter rejects it visibly in the meeting (B-39).
```
```
# NOT problems — do not defend against them:
#   - BBB fetching the same URL more than once: the token is reusable for its 15 minutes by design (B-38, OQ-16).
#   - A token outliving its room: the endpoint checks the room and file exist on every request.
#   - Path.GetRandomFileName: not used; 16 random bytes from RandomNumberGenerator, hex, are the file name.
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// CREATE src/Meet.Core/Presentations/PresentationUpload.cs  (contracts § 3.9; OpenAsync re-openable, G9)
namespace Meet.Core.Presentations;
public sealed record PresentationUpload(string FileName, long Length, Func<CancellationToken, Task<Stream>> OpenAsync);

// CREATE src/Meet.Core/Presentations/PresentationRules.cs  (pure; B-35, W-72)
public static class PresentationRules
{
    public const string Field = "presentation";                       // ValidationError.Field
    public const int SignatureLength = 8;                              // bytes read for CheckSignature
    public static IReadOnlyList<string> AllowedExtensions { get; }     // ".pdf",".docx",".pptx",".xlsx",".odt",".odp",".ods",".png",".jpg",".jpeg"
    public static string NormalisedExtension(string fileName);         // lower-case ".ext" of the last segment; "" when none
    public static bool IsTooLarge(long length, long maxBytes);         // length > maxBytes (MaxBytes itself is allowed)
    public static ValidationError? Check(string fileName, long length, long maxBytes); // extension (W-T60) then size (W-T59)
    public static ValidationError? CheckSignature(string extension, ReadOnlySpan<byte> head); // W-T60 on mismatch
    public static string SafeDisplayName(string fileName);             // B-36: safe characters, keeps extension
    public static string ContentTypeFor(string extension);             // throws ArgumentException for a non-allowed extension
}

// CREATE src/Meet.Core/Presentations/IPresentationStore.cs  (contracts § 3.9, verbatim + CancellationToken last)
public interface IPresentationStore
{
    Task<string> SaveAsync(MeetingId id, PresentationUpload upload, CancellationToken cancellationToken);  // returns the full path;
                                                                     // throws InvalidDataException when the stream passes MaxBytes (G8)
    Task DeleteAsync(MeetingId id, CancellationToken cancellationToken);   // removes presentations/{id}/; no-op when absent
    Stream OpenRead(string path);                                          // FileNotFoundException when gone; refuses paths outside the root (G14)
    Task<int> SweepAsync(IReadOnlySet<MeetingId> keep, CancellationToken cancellationToken); // B-37; returns folders deleted
}

// CREATE src/Meet.Core/Presentations/IPresentationLinkSigner.cs  (contracts § 3.9)
public interface IPresentationLinkSigner
{
    string CreateToken(MeetingId id);                 // B-38: payload = id.ToString() (lower-case D), lifetime = LinkLifetime
    bool Validate(MeetingId id, string token);        // false for null/empty/garbage/expired/other id; never throws
}

// CREATE src/Meet.Core/Options/PresentationOptions.cs  (section Meet:Presentations, contracts § 7)
public sealed class PresentationOptions
{
    public const string SectionName = "Meet:Presentations";
    public string Path { get; set; } = "/data/presentations";
    public long MaxBytes { get; set; } = 31_457_280;               // inclusive (B-35)
    public TimeSpan LinkLifetime { get; set; } = TimeSpan.FromMinutes(15);
}

// EXTEND src/Meet.Core/MeetDefaults.cs (owner 02; extended by 11 per contracts § 3.1)
public const string PresentationProtectorPurpose = "Meet.Presentation";
public const int PresentationFileNameBytes = 16;                   // random part of the stored name (hex)
public static readonly TimeSpan PresentationSweepGrace = TimeSpan.FromMinutes(10);   // G13
public const int PresentationDisplayNameMaxLength = 100;           // base + extension

// EXTEND src/Meet.Core/Persistence/IRoomStore.cs (owner 03) — Contract gap 1
Task<string?> GetPresentationPathAsync(MeetingId id, CancellationToken cancellationToken); // null = no room or no file

// USED, unchanged (contracts § 4.6, PRP 10):
// HostCreateCommand(..., PresentationUpload? Presentation, ...); HostCreateResult.TooLarge / Invalid(errors)
// NewRoom.PresentationFilePath, Room.PresentationName (filled here); EndedRoom.PresentationFilePath
// BbbCreateMeetingRequest(..., Uri? PresentationUrl, string? PresentationName, ...)
```

```csharp
// CREATE src/Meet.Web/Infrastructure/FilePresentationStore.cs
public sealed class FilePresentationStore(IOptions<PresentationOptions> options, TimeProvider timeProvider,
    ILogger<FilePresentationStore> logger) : IPresentationStore;

// CREATE src/Meet.Web/Infrastructure/DataProtectionPresentationLinkSigner.cs
public sealed class DataProtectionPresentationLinkSigner(IDataProtectionProvider provider,
    IOptions<PresentationOptions> options, TimeProvider timeProvider) : IPresentationLinkSigner;

// CREATE src/Meet.Web/BbbEndpoints/PresentationEndpoint.cs
public static class PresentationEndpoint
{
    public static IEndpointRouteBuilder MapPresentationEndpoint(this IEndpointRouteBuilder endpoints); // GET /bbb/presentations/{meetingId:guid}
}

// CREATE src/Meet.Web/Infrastructure/PresentationRequestLimits.cs  (internal; used by PRP 12 and PRP 14 — Contract gap 4)
internal static class PresentationRequestLimits
{
    public const long MultipartAllowanceBytes = 1_048_576;                         // P-4.8 "+ 1 MB"
    public static long MaxRequestBytes(PresentationOptions options);               // options.MaxBytes + 1 MB
    public static TBuilder WithPresentationUploadLimits<TBuilder>(this TBuilder builder, PresentationOptions options)
        where TBuilder : IEndpointConventionBuilder;                               // minimal API routes (PRP 12)
    public static void AddPresentationUploadLimits(this PageConventionCollection conventions, string pageName,
        PresentationOptions options);                                              // Razor page (PRP 14: "/Meetings/New")
}
```

### Task list — in order
1. **CREATE** `src/Meet.Core/Presentations/PresentationUpload.cs`, `PresentationRules.cs`, `IPresentationStore.cs`,
   `IPresentationLinkSigner.cs` and `src/Meet.Core/Options/PresentationOptions.cs` as above. `PresentationRules` uses
   the W-T59/W-T60 members PRP 02 put in `UiText` (never a literal string).
2. **MODIFY** `src/Meet.Core/MeetDefaults.cs` — add the four constants above; update `contracts.md` § 3.1
   `MeetDefaults` row (already lists 11) only if the notes column names them.
3. **MODIFY** `src/Meet.Core/Persistence/IRoomStore.cs` and `src/Meet.Data/Stores/RoomStore.cs` — add
   `GetPresentationPathAsync` (one `AsNoTracking` select of `PresentationFilePath` by `MeetingId`). Update
   `contracts.md` § 4.2 and § 3.7 "Extended by" in the same piece of work (Contract gap 1).
4. **CREATE** `src/Meet.Web/Infrastructure/FilePresentationStore.cs` (pseudocode below).
5. **CREATE** `src/Meet.Web/Infrastructure/DataProtectionPresentationLinkSigner.cs` (pseudocode below).
6. **CREATE** `src/Meet.Web/Infrastructure/PresentationOptionsValidator.cs` — `internal sealed class
   PresentationOptionsValidator : IValidateOptions<PresentationOptions>`: `Path` absolute; `MaxBytes` 1 … 104,857,600;
   `LinkLifetime` 1 minute … 1 hour; the folder exists or can be created (0700 on Linux) and a probe file can be
   written and deleted ("folder writable", contracts § 3.11). Failure messages name the key, never a file content.
7. **CREATE** `src/Meet.Web/Infrastructure/PresentationRequestLimits.cs` — metadata = `new
   RequestSizeLimitAttribute(MaxRequestBytes(o))` and `new RequestFormLimitsAttribute { MultipartBodyLengthLimit =
   MaxRequestBytes(o) }`. For pages: `conventions.AddPageApplicationModelConvention(pageName, m => { m.Filters.Add(…);
   m.Filters.Add(…); })` (both attributes are MVC filters as well as metadata; G1).
8. **CREATE** `src/Meet.Web/BbbEndpoints/PresentationEndpoint.cs` (pseudocode below). **MODIFY** the place PRP 10 maps
   `MeetingEndedEndpoint` (search `MapMeetingEndedEndpoint`) — add `endpoints.MapPresentationEndpoint();` next to it,
   on the user listener (it must not be inside the peer-only `/internal` group).
9. **MODIFY** `src/Meet.Core/Meetings/HostedMeetingService.cs` — inject `IPresentationStore`,
   `IPresentationLinkSigner`, `IOptions<PresentationOptions>`; add the presentation branch (pseudocode below) exactly
   between PRP 10's "id unused / P-8.5" decision and `IRoomStore.AddAsync` (G3).
10. **MODIFY** `src/Meet.Core/Meetings/MeetingEndHandler.cs` — after `IRoomStore.EndAsync` commits and returns an
    `EndedRoom` whose `PresentationFilePath` is not null, call `IPresentationStore.DeleteAsync(id)`; catch
    `IOException` and `UnauthorizedAccessException`, log a warning once (event `PresentationDeleteFailed`, meeting id
    only) and return normally (B-27). Never delete before the commit.
11. **MODIFY** `src/Meet.Web/Background/StartupSweepService.cs` — after PRP 10's W-106 pass: `keep = (await
    rooms.ListAsync()).Select(r => r.Id).ToHashSet()`; `deleted = await presentations.SweepAsync(keep)`; log the count
    at Information when non-zero. A sweep exception is logged and swallowed (the app must start).
12. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` — bind `PresentationOptions` from
    `PresentationOptions.SectionName`, add `PresentationOptionsValidator`, `ValidateOnStart()`; `AddSingleton<IPresentationStore,
    FilePresentationStore>()`; `AddSingleton<IPresentationLinkSigner, DataProtectionPresentationLinkSigner>()`.
    Confirm Data Protection is already registered with the database key store (PRP 03/06); do not register it again.
13. **MODIFY** `appsettings.json` — add `"Presentations": { "Path": "/data/presentations", "MaxBytes": 31457280,
    "LinkLifetime": "00:15:00" }` under `Meet`; **MODIFY** `appsettings.Development.json` — `Path` under the same temp
    root PRP 06 uses for the development database. Confirm `Logging:LogLevel:Microsoft.AspNetCore.Hosting.Diagnostics`
    is `Warning` (G6); if PRP 06/10 did not set it, set it here and record a Deviation.
14. **CREATE** the tests in § 6.
15. **UPDATE** `docs/test-plan.md` — add a lab case (next free id) "Presentation per type, offline, Collabora off":
    start a meeting at Y with each allowed type; BBB fetches the signed URL once or more within 15 minutes; the file
    opens as first slides or fails visibly in the meeting (B-39); after End the folder is gone. Owner: PRP 22 (L-10).

### Pseudocode for the non-obvious parts
```csharp
// PresentationRules
static readonly byte[] Pdf = "%PDF"u8.ToArray();
static readonly byte[] Zip = [0x50, 0x4B, 0x03, 0x04];                   // Office Open XML and OpenDocument (G15)
static readonly byte[] Png = [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A];
static readonly byte[] Jpeg = [0xFF, 0xD8, 0xFF];
// signature by extension: .pdf→Pdf; .docx .pptx .xlsx .odt .odp .ods→Zip; .png→Png; .jpg .jpeg→Jpeg
// CheckSignature: head.StartsWith(expected) else Error(UiText W-T60). An empty or short head fails.
// Check(fileName, length, max): ext not allowed → W-T60 (first: a wrong type is the more useful message);
//                               length > max → W-T59; length < 1 → W-T60 (an empty file is not a presentation).

// SafeDisplayName(fileName)
var last = fileName.Replace('\\', '/').Split('/')[^1];                   // G11: drop any directory part
var ext = NormalisedExtension(last);                                     // lower-case, validated by the caller
var stem = last[..^ext.Length];                                          // case-insensitive tail removal
var sb = new StringBuilder();
foreach (var rune in stem.EnumerateRunes())                              // letters, digits, space . _ - ( ) kept
    sb.Append(Rune.IsLetterOrDigit(rune) || " ._-()".Contains((char)rune.Value) ? rune.ToString() : "_");
var safe = Collapse(sb.ToString(), '_').Trim(' ', '.', '_');             // no leading dots, no runs of _
if (safe.Length == 0) safe = "presentation";
return Truncate(safe, MeetDefaults.PresentationDisplayNameMaxLength - ext.Length) + ext;
// Control characters, bidi overrides (U+202E) and NUL are not letters/digits → "_".

// FilePresentationStore.SaveAsync(id, upload, ct)
var ext = PresentationRules.NormalisedExtension(upload.FileName);
if (!PresentationRules.AllowedExtensions.Contains(ext)) throw new ArgumentException("extension not allowed", nameof(upload));
var dir = Path.Combine(_root, id.ToString());
CreateDirectorySecure(_root); CreateDirectorySecure(dir);               // 0700 on Linux (G7)
var path = Path.Combine(dir, Convert.ToHexStringLower(RandomNumberGenerator.GetBytes(MeetDefaults.PresentationFileNameBytes)) + ext);
var fileOptions = new FileStreamOptions { Mode = FileMode.CreateNew, Access = FileAccess.Write, Share = FileShare.None,
                                          Options = FileOptions.Asynchronous };
if (!OperatingSystem.IsWindows()) fileOptions.UnixCreateMode = UnixFileMode.UserRead | UnixFileMode.UserWrite;
try
{
    await using var source = await upload.OpenAsync(ct);
    await using var target = new FileStream(path, fileOptions);
    var buffer = ArrayPool<byte>.Shared.Rent(81_920);
    try
    {
        long total = 0; int read;
        while ((read = await source.ReadAsync(buffer, ct)) > 0)
        {
            total += read;
            if (total > _maxBytes) throw new InvalidDataException("presentation over the limit");  // G8; no name, no size in text
            await target.WriteAsync(buffer.AsMemory(0, read), ct);
        }
        await target.FlushAsync(ct);
    }
    finally { ArrayPool<byte>.Shared.Return(buffer); }
    return path;
}
catch
{
    TryDelete(path); TryDeleteIfEmpty(dir);                               // never leave a partial file
    throw;
}

// FilePresentationStore.SweepAsync(keep, ct)
foreach (var dir in Directory.EnumerateDirectories(_root))
{
    if (!Guid.TryParseExact(Path.GetFileName(dir), "D", out var g)) { LogUnknownFolderOnce(); continue; }
    if (keep.Contains(new MeetingId(g))) continue;
    if (Directory.GetLastWriteTimeUtc(dir) > _time.GetUtcNow().UtcDateTime - MeetDefaults.PresentationSweepGrace) continue; // G13
    Directory.Delete(dir, recursive: true); deleted++;
}

// DataProtectionPresentationLinkSigner
_protector = provider.CreateProtector(MeetDefaults.PresentationProtectorPurpose).ToTimeLimitedDataProtector();
public string CreateToken(MeetingId id) => _protector.Protect(id.ToString(), _time.GetUtcNow() + _lifetime);   // G4
public bool Validate(MeetingId id, string token)
{
    if (string.IsNullOrEmpty(token) || token.Length > 2048) return false;
    try
    {
        var payload = _protector.Unprotect(token, out var expiration);
        return expiration > _time.GetUtcNow()
            && CryptographicOperations.FixedTimeEquals(Encoding.ASCII.GetBytes(payload), Encoding.ASCII.GetBytes(id.ToString()));
    }
    catch (Exception ex) when (ex is CryptographicException or FormatException) { return false; }     // G5
}

// PresentationEndpoint — GET /bbb/presentations/{meetingId:guid}?token=   (X-3; anonymous; user listener)
endpoints.MapGet("/bbb/presentations/{meetingId:guid}", async (Guid meetingId, string? token,
        IPresentationLinkSigner signer, IRoomStore rooms, IPresentationStore store, HttpContext http, CancellationToken ct) =>
    {
        var id = new MeetingId(meetingId);
        if (token is null || !signer.Validate(id, token)) return Results.NotFound();
        var path = await rooms.GetPresentationPathAsync(id, ct);                       // null: no room, or no file
        if (path is null) return Results.NotFound();
        Stream stream;
        try { stream = store.OpenRead(path); }
        catch (Exception ex) when (ex is FileNotFoundException or DirectoryNotFoundException) { return Results.NotFound(); }
        http.Response.Headers.CacheControl = "no-store";
        return Results.File(stream, PresentationRules.ContentTypeFor(Path.GetExtension(path)));  // Results.File disposes the stream
    })
    .AllowAnonymous();                       // plus whatever PRP 10 applied to MeetingEndedEndpoint to keep it off the peer listener

// HostedMeetingService.CreateAsync — inserted after the id-unused / P-8.5 decision, before AddAsync (G3)
string? storedPath = null; string? displayName = null;
if (command.Presentation is { } file)
{
    var max = _presentationOptions.MaxBytes;
    if (PresentationRules.Check(file.FileName, file.Length, max) is { } error)
        return PresentationRules.IsTooLarge(file.Length, max) && PresentationRules.AllowedExtensions.Contains(
                   PresentationRules.NormalisedExtension(file.FileName))
            ? new HostCreateResult.TooLarge()
            : new HostCreateResult.Invalid([error]);
    var head = new byte[PresentationRules.SignatureLength];
    int n;
    await using (var s = await file.OpenAsync(ct)) n = await s.ReadAtLeastAsync(head, head.Length, throwOnEndOfStream: false, ct);
    if (PresentationRules.CheckSignature(PresentationRules.NormalisedExtension(file.FileName), head.AsSpan(0, n)) is { } bad)
        return new HostCreateResult.Invalid([bad]);
    try { storedPath = await _presentations.SaveAsync(command.Id, file, ct); }
    catch (InvalidDataException) { return new HostCreateResult.TooLarge(); }          // store already cleaned up
    displayName = PresentationRules.SafeDisplayName(file.FileName);
}
try
{
    // PRP 10's AddAsync(new NewRoom { …, PresentationFilePath = storedPath, PresentationName = displayName })
    // PRP 10's BBB create with:
    //   PresentationUrl  = storedPath is null ? null : PresentationUrl(command.Id)
    //   PresentationName = displayName
    // PRP 10's failure branches (BbbUnavailable, BbbFailed) call DeleteUnstartedAsync — and now also:
    //   if (storedPath is not null) await DeletePresentationQuietlyAsync(command.Id);
}
catch when (storedPath is not null)
{
    await DeletePresentationQuietlyAsync(command.Id);   // e.g. AddAsync threw; logs on failure, never masks the original exception
    throw;
}

Uri PresentationUrl(MeetingId id) =>
    new($"{CallbackBase}/bbb/presentations/{id}?token={Uri.EscapeDataString(_signer.CreateToken(id))}");  // B-38; never logged
// CallbackBase = BbbOptions.CallbackBaseUrl without a trailing '/'. PRP 05 encodes the whole URL as one value (B-8).
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `ServiceRegistration`: options + validator + `ValidateOnStart()`; two singletons (task 12) |
| Options | `Meet:Presentations:Path`, `MaxBytes`, `LinkLifetime` (contracts § 7); defaults in `appsettings.json` |
| Endpoint | `MapPresentationEndpoint()` beside `MapMeetingEndedEndpoint()` (user listener; X-3) |
| Request limits | `PresentationRequestLimits.WithPresentationUploadLimits` (PRP 12 on `POST /internal/meetings`), `AddPresentationUploadLimits(conventions, "/Meetings/New", …)` (PRP 14) |
| Room store | `IRoomStore.GetPresentationPathAsync` (Contract gap 1); no migration (columns exist, PRP 03) |
| Host create | `HostedMeetingService.CreateAsync` presentation branch; `MeetingEndHandler`; `StartupSweepService` |
| Deploy | Nothing new: `/data` is already the encrypted, writable volume (D-62, D-100). `presentations/` is created by the validator at start |

## 6. Validation loop

Conforms to PRP 01: names `Method_Condition_Expectation`, hand-written fakes, `[Trait("Category", "Integration")]` for
anything with a host, a real SQLite file or a Kestrel listener.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
```

### Level 2 — automated tests
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `Check_ExactlyMaxBytes_ReturnsNull` | `Meet.Core.Tests` (`Presentations/PresentationRulesTests.cs`) | 31,457,280 bytes accepted | B-35 |
| `Check_OneByteOverMaxBytes_ReturnsFileTooLarge` | Core | 31,457,281 → error with the W-T59 text, field `presentation` | B-35, W-T59 |
| `Check_EachAllowedExtension_ReturnsNull` (`[Theory]` × 10, plus `.PDF` and `.Jpeg`) | Core | every allowed type passes, case-insensitive | B-35 |
| `Check_DisallowedExtension_ReturnsFileType` (`.exe`, `.doc`, `.svg`, `.html`, `.zip`, `report.pdf.exe`, no extension) | Core | W-T60 | W-72 |
| `Check_EmptyFile_ReturnsFileType` | Core | length 0 refused | B-35 |
| `CheckSignature_EachAllowedTypeWithItsMagic_ReturnsNull` (`[Theory]` × 10) | Core | PDF, ZIP, PNG, JPEG heads match | B-35 |
| `CheckSignature_RenamedExe_ReturnsFileType` | Core | `MZ…` bytes named `.pdf`, `.pptx`, `.png` refused | B §8 item 8 |
| `CheckSignature_WrongSignature_ReturnsFileType` | Core | PNG bytes named `.pdf`; PDF bytes named `.docx`; JPEG bytes named `.png`; empty-ZIP `PK\x05\x06` named `.docx` | W-72 |
| `CheckSignature_HeadShorterThanSignature_ReturnsFileType` | Core | 2 bytes refused | W-72 |
| `SafeDisplayName_PathTraversal_KeepsOnlyTheFileName` (`[Theory]`: `../../etc/passwd.pdf`, `..\..\x.pdf`, `C:\Users\a\deck.pptx`, `/abs/x.png`) | Core | `passwd.pdf`, `x.pdf`, `deck.pptx`, `x.png` | G11 |
| `SafeDisplayName_UnsafeCharacters_ReplacedAndCollapsed` | Core | `a<b>|c?.pdf` → `a_b_c.pdf`; NUL and U+202E removed | G11 |
| `SafeDisplayName_LongName_TruncatedKeepingExtension` | Core | 300-character stem → total ≤ 100, ends `.pptx` | B-36 |
| `SafeDisplayName_OnlyDots_UsesPresentation` | Core | `....pdf` → `presentation.pdf` | B-36 |
| `SafeDisplayName_UppercaseExtension_IsLowerCasedJpegKept` | Core | `Photo.JPEG` → `Photo.jpeg` | G12 |
| `ContentTypeFor_EachAllowedExtension_ReturnsMediaType` (`[Theory]`) | Core | `application/pdf`, the three `vnd.openxmlformats-officedocument…`, the three `vnd.oasis.opendocument…`, `image/png`, `image/jpeg` | B-38 |
| `SaveAsync_ValidUpload_WritesUnderMeetingFolderWithRandomLowercaseName` | `Meet.Web.Tests` (`Infrastructure/FilePresentationStoreTests.cs`, `TempFolder`) | path = `{root}/{id}/{32 hex}.pdf`; bytes equal; original name nowhere in the path | B-36, G11 |
| `SaveAsync_ExactlyMaxBytes_Succeeds` | Web | 31,457,280-byte stream stored | B-35 |
| `SaveAsync_StreamLongerThanDeclaredLength_ThrowsInvalidDataAndLeavesNothing` | Web | `Length` says 10, stream has MaxBytes + 1 → `InvalidDataException`; folder empty or gone | G8 |
| `SaveAsync_OnLinux_CreatesFolder0700AndFile0600` | Web | Unix modes (returns early on Windows; use PRP 01's OS-conditional fact if it has one) | B-36, G7 |
| `DeleteAsync_ExistingFolder_RemovesItAndFile` / `DeleteAsync_MissingFolder_DoesNotThrow` | Web | idempotent | B-27 |
| `OpenRead_PathOutsideRoot_Throws` | Web | `{root}/../x.pdf` and an absolute path elsewhere refused | G14 |
| `SweepAsync_OrphanOlderThanGrace_DeletedAndRoomFoldersKept` | Web (`FakeTimeProvider`, `Directory.SetLastWriteTimeUtc`) | only the orphan goes; return value 1 | B-37 |
| `SweepAsync_OrphanWrittenWithinGrace_Kept` | Web | in-flight create safe | G13 |
| `SweepAsync_NonGuidFolder_Ignored` | Web | `lost+found` untouched | B-37 |
| `Validate_FreshToken_ReturnsTrue` / `Validate_SameTokenTwiceWithinLifetime_ReturnsTrueBothTimes` | Web (`Infrastructure/DataProtectionPresentationLinkSignerTests.cs`, ephemeral Data Protection provider, `FakeTimeProvider`) | reusable | B-38 |
| `Validate_AfterLifetime_ReturnsFalse` / `Validate_OneSecondBeforeLifetime_ReturnsTrue` | Web | advance 15 min + 1 s / 14:59 | B-38, G4 |
| `Validate_TokenForOtherMeeting_ReturnsFalse` | Web | mismatched id | B-38 |
| `Validate_GarbageEmptyOrForeignPurposeToken_ReturnsFalse` (`[Theory]`: `""`, `"abc"`, `"%%%"`, a token from purpose `Meet.Other`) | Web | never throws | G5 |
| `PresentationEndpoint_ValidToken_ServesBytesWithContentType` (`[Theory]` pdf, pptx, odp, png, jpeg) | Web (Integration, `MeetWebApplicationFactory`, `TempDatabase`) | 200, exact bytes, `Content-Type`, `Cache-Control: no-store` | B-38 |
| `PresentationEndpoint_ExpiredToken_Returns404` / `_MismatchedToken_Returns404` / `_GarbageToken_Returns404` / `_NoToken_Returns404` | Web (Integration) | 404, empty body | B-38 |
| `PresentationEndpoint_RoomGone_Returns404` / `_FileMissing_Returns404` | Web (Integration) | 404 | B-38 |
| `PresentationEndpoint_AnyRequest_TokenNotInLogs` | Web (Integration, log capture) | no captured log line contains the token or `token=` | G6, B-6 |
| `PresentationEndpoint_NoSession_IsAnonymous` | Web (Integration) | served without a cookie | B-38 |
| `CreateAsync_WithPresentation_SendsSignedUrlAndSafeName` | the test class PRP 10 made for `CreateAsync` (same fakes; `FakeBbbServer` records the create) | `preUploadedPresentation` starts with `{CallbackBaseUrl}/bbb/presentations/{id}?token=`, the token validates, `preUploadedPresentationName` = safe name; room row has path and name | W-89, B-36, B-38 |
| `CreateAsync_PresentationTooLarge_ReturnsTooLargeAndStoresNothing` | same | `TooLarge`; no room row; no folder | B-35 |
| `CreateAsync_PresentationWrongSignature_ReturnsInvalidWithFileTypeText` | same | `Invalid` with W-T60; nothing stored | W-72 |
| `CreateAsync_BbbCreateFails_DeletesRoomAndFile` | same (`FakeBbbServer` returns FAILED) | no room, no folder | B-17, P-8.3 |
| `CreateAsync_RoomStoreAddThrows_DeletesFileAndRethrows` | same | folder gone | B-17 |
| `CreateAsync_MeetingIdAlreadyExists_KeepsExistingRoomsFile` | same | existing folder and file untouched | G3 |
| `CreateAsync_SiteFull_DoesNotStoreFile` | same | no folder created | G3 |
| `EndAsync_RoomWithPresentation_DeletesFolderAfterCommit` | the test class PRP 10 made for `MeetingEndHandler` | folder gone; history row ended | B-27, W-103 |
| `EndAsync_PresentationDeleteFails_LogsAndStillReturnsTrue` | same (store fake that throws `IOException`) | end succeeds; one warning | B-27 |
| `StartupSweep_AfterW106_RemovesOrphanFoldersOnly` | the test class PRP 10 made for `StartupSweepService` | room folders kept | B-37 |
| `WithPresentationUploadLimits_AddsSizeAndFormMetadata` | Web | endpoint metadata has `IRequestSizeLimitMetadata.MaxRequestBodySize` = MaxBytes + 1 MB and `IFormOptionsMetadata.MultipartBodyLengthLimit` the same | P-4.8 |
| `PresentationRequestLimits_RealKestrel_AcceptsMaxPlusAllowanceAndRefusesMore` | Web (Integration; a minimal `WebApplication` on `127.0.0.1:0` with one route using the helper and one without) | route with helper: multipart of MaxBytes + 1 MB → 200, one byte more → 413; route without: 30,000,001 bytes → 413 | G1, G2 |
| `PresentationOptionsValidator_RelativePathOrZeroBytes_Fails` / `_UnwritableFolder_Fails` | Web | start-up refuses with the key name | contracts § 3.11 |

```bash
dotnet test Meet.sln -c Release
```

### Level 3 — run it
Workstation (`dotnet run --project src/Meet.Web`, development settings, fake BBB):
- [ ] Until PRP 14 exists there is no form: run `CreateAsync_WithPresentation_SendsSignedUrlAndSafeName` and the endpoint
      tests; then, with the app running, copy the logged meeting id from a development create (PRP 10's dev path) and
      confirm `curl -i "http://localhost:5000/bbb/presentations/<id>?token=bogus"` answers 404 and the console shows no
      token. Record "full form path waits for PRP 14" under *Deviations* if so.
- [ ] `presentations/` under the development data folder is empty again after the meeting ends (fake BBB callback or
      End).

Lab (needs PRP 21/22 and the lab from infra; record under *Deviations* until run):
- [ ] The `docs/test-plan.md` case from task 15 passes on lab Y: BBB fetches each type through
      `https://meet.bbb.internal` (L-2), the slides open or fail visibly in the meeting (B-39), and after End
      `/srv/secure/meet/data/presentations/<id>` is gone.

## 7. Anti-patterns

- Don't use the original file name, or anything derived from it, in a path. Don't trust `Content-Type` or `Length`.
- Don't raise Kestrel's global `MaxRequestBodySize` or `FormOptions` defaults; only the two upload routes get more.
- Don't log the token, the `preUploadedPresentation` URL, the query string or file bytes; log the meeting id only.
- Don't delete a presentation folder before the end transaction commits (B-27), and never in the `MeetingExists`
  path (G3).
- Don't make the endpoint answer 400/401/403/500 for a bad token: always 404 (B-38).
- Don't check the signature with a library that parses the whole file; first bytes only (W-72). Don't add a virus
  scanner or a call out of the VM.
- Don't put presentation files anywhere but under `Meet:Presentations:Path` on `/data` (encrypted disk, D-62); never
  `/tmp` beyond ASP.NET Core's own form buffering (G10).
- Don't create a type another PRP owns (C-1): `IRoomStore` and `HostedMeetingService` are extended, not copied.

## 8. Open questions

| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | Virus-scan uploads (W Q-9, B OQ-6, D OQ-D22)? | no | No scanner in v1; type, size and first-bytes signature checks are the control, as an accepted risk. If ClamAV is chosen later, someone must own offline signature updates | you, security |
| 2 | Office files don't convert offline with Collabora off (B OQ-17, L-10)? | no | Keep accepting `.docx/.pptx/.xlsx/.odt/.odp/.ods`; a failed conversion shows in the meeting (B-39); PRP 22 reports the L-10 result for a decision | you (after PRP 22) |
| 3 | Accept `.jpeg` as well as `.jpg` (W § 8.1 "proposed")? | no | Yes (both in `AllowedExtensions` and the `accept` list) | you |
| 4 | PDF signature: must `%PDF` be at offset 0, or anywhere in the first 1,024 bytes (some generators prepend bytes)? | no | Offset 0 (strict); a rejected real file is reported and the rule relaxed in one place (`PresentationRules`) | you |
| 5 | Does BBB 3.0.39 send `HEAD` before `GET` for `preUploadedPresentation`? | no | GET only; if L-10 shows HEAD, PRP 22 adds `MapMethods(["GET","HEAD"], …)` as a small confirmed fix | lab proof (PRP 22) |
| 6 | Sweep grace for in-flight creates | no | 10 minutes (`MeetDefaults.PresentationSweepGrace`) | — |
| 7 | Rate-limit the presentation endpoint like the callback (B-25.6)? | no | No: the token is required and 404s are cheap; revisit if logs show scanning | security |

## Contract gaps raised by this PRP

1. **No way to read a room's presentation path.** `Room` carries `PresentationName` only; `PresentationFilePath`
   lives on `NewRoom` and `EndedRoom`. The fetch endpoint needs the path from the room row (B-36). This PRP adds
   `Task<string?> GetPresentationPathAsync(MeetingId id, CancellationToken)` to `IRoomStore` (owner 03, extended by 11)
   and updates `contracts.md` § 4.2 and § 3.7 in the same piece of work.
2. **`PresentationUpload.OpenAsync` semantics.** § 3.9 does not say whether it may be called more than once. This PRP
   requires "each call returns a new stream positioned at 0" (G9); PRP 12 (peer host, home retries across sites) and
   PRP 14 (form) rely on it. Add the sentence to § 3.9.
3. **Option location conflict not in § 1.** `bbb-integration.md` § 5 lists `PresentationMaxBytes` and
   `PresentationLinkLifetime` under the `Bbb` section; `contracts.md` § 7 puts them under `Meet:Presentations`
   (`MaxBytes`, `LinkLifetime`). This PRP follows `contracts.md`. Add an X-row (or extend X-11) so PRP 00's ai_doc
   edits mark B § 5 superseded.
4. **`PresentationRequestLimits` is used by PRPs 12 and 14** but is not in § 3.13. It is `internal` to `Meet.Web`
   (C-2 allows that); list it in § 3.13 with owner 11 so 12 and 14 find it instead of writing their own.
5. **Over-limit signal from `IPresentationStore.SaveAsync`** is the BCL `System.IO.InvalidDataException` (no new
   type). Note it in § 3.9 so PRP 12's host endpoint and any other caller map it to `TooLarge`/413.

## Deviations

