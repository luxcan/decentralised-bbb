---
id: NN-slug
title: <Human title>
status: draft            # draft | ready | in-progress | done
depends_on: [NN-slug]    # PRP ids that must be done first
group: N                 # writer group (1-5)
milestone: v1            # v1 for this set
confidence: N/10         # one-pass implementation confidence
---

# PRP NN — <Title>

> One line per `depends_on` entry: what this PRP takes from it.

## 1. Goal

One paragraph. What exists at the end of this PRP that did not exist before, written so someone can tell from the
repo (and, for deployment work, from a lab VM) whether it is done.

**Definition of done**
- [ ] Concrete, checkable outcome (a file, a type from `contracts.md`, a passing named test)
- [ ] Every type this PRP owns in `contracts.md` exists, one public type per file
- [ ] `tools/check-all.sh` passes (build, format, tests; shellcheck and bats when shell files changed)
- [ ] Level 3 checks ticked, or listed under *Deviations* as "needs a human / needs the lab" with the reason

## 2. Why

- User or operator value in one or two bullets.
- What this unblocks (name the downstream PRPs).
- Where it sits in the design: *Doc › Tab › Section*, canvas board(s), rule ids (`W-60`, `P-9`, `B-21`, `D-41`, `U-9.4`).

## 3. Scope

**In scope**
- ...

**Explicitly out of scope** (and the PRP that owns it instead)
- ... (PRP NN)

**External dependencies** (owned by you, security, infra, network, XA/YA/ZA, client, test or engineer — never tasks here)
| Dependency | Owner | What this PRP does without it |
| --- | --- | --- |
| ... | infra | Unit and integration tests run; the Level 3 lab check waits |

## 4. Context

> Everything the implementing agent needs. Assume it has read `CLAUDE.md` and nothing else.

### Design references
| What | Where |
| --- | --- |
| Product rules | `PRPs/ai_docs/web-app-spec.md` W-nn … |
| Seams and names | `PRPs/ai_docs/contracts.md` § n |
| Design doc | `docs/architecture.html` › Tab › "Section" (grep the heading; do not copy) |
| Canvas | `design/meet-canvas/<Board>.dc.html` (markup + `renderVals()`), state tweaks: ... |

### Existing code and files to read first
| File | Why |
| --- | --- |
| ... | ... |

### Library / API notes (pinned versions from `Directory.Packages.props` or `deploy/upstream/images.lock`)
- Package or image + exact version, and the specific API used.
- Air gap: nothing here may fetch from the internet at runtime.

### Known gotchas
```
# CRITICAL: <the thing that will silently break, and how this PRP avoids it>
```

## 5. Implementation blueprint

### Contracts used and created
```csharp
// exact signatures copied from contracts.md; mark which are created here and which are extended
```

### Task list — in order
1. **CREATE** `src/Meet.<Project>/<Folder>/<Type>.cs` — ...
2. **MODIFY** `src/Meet.Web/Composition/ServiceRegistration.cs` — find `<anchor>`, add ...
3. **CREATE** `deploy/<area>/<script>.sh` — ...
4. **UPDATE** `docs/test-plan.md` — add lab case `TP-nn` ...

### Pseudocode for the non-obvious parts
```csharp
// only where the approach matters; skip boilerplate
```

### Integration points
| Concern | Change |
| --- | --- |
| DI | `ServiceRegistration` → `services.AddSingleton<IX, X>()` |
| Options | `Meet:<Section>` bound and `ValidateOnStart()` |
| Migrations | `dotnet tool run dotnet-ef migrations add <Name> -p src/Meet.Data -s src/Meet.Web -o Migrations` |
| Razor | page, partials, `wwwroot/js/<page>.js`, classes in `wwwroot/css/site.css` (tokens only) |
| Peer API | route in `PeerRoutes`, DTO in `Meet.Peer.Contracts`, endpoint in `Meet.Web.PeerApi`, client method in `PeerClient` |
| Deploy | file under `deploy/`, row in `deploy/upstream/images.lock` or `site.env.template` |

## 6. Validation loop

Conforms to PRP 01 (testing strategy): naming, fakes, traits, lab cases.

### Level 1 — build, format, lint
```bash
dotnet build Meet.sln -warnaserror
dotnet format Meet.sln --verify-no-changes
tools/check-shell.sh            # only when *.sh or bats files changed
```

### Level 2 — automated tests
Cases this PRP must add (`Method_Condition_Expectation`; xUnit; `[Trait("Category", "Integration")]` where a host,
real SQLite file or Kestrel listener is involved):
| Test | Project | Asserts | Rule |
| --- | --- | --- | --- |
| `X_Y_Z` | `Meet.Core.Tests` | ... | W-nn |

```bash
dotnet test Meet.sln -c Release
```

Razor pages: one `Meet.Web.Tests` case per canvas state tweak (U-1.1) plus `HtmlAssert` checks (U-15.1).
Shell: bats cases for every pure function (template rendering, parsing, checks).

### Level 3 — run it
Web app (workstation): `dotnet run --project src/Meet.Web` with `appsettings.Development.json` and the fakes, then:
- [ ] observable behaviour matching the canvas board and its state tweaks
- [ ] keyboard-only path through the flow (U-15)

Lab (when this PRP touches a VM or the container): run on lab VM Y first, then X, from a clean checkout:
```bash
ssh <lab-vm> 'cd /srv/secure/repo && sudo deploy/<script>.sh <args>'
```
- [ ] expected output / check, and the matching `docs/test-plan.md` case passes
- [ ] re-running the script changes nothing (idempotent)

## 7. Anti-patterns

- Don't put a secret, password, room password, hash, token or join URL in a log, URL, page, audit row or config file.
- Don't call BBB, AD or the peer from a page request when a cache exists (P-7.3, P-13.5).
- Don't create a type another PRP owns (`contracts.md` C-1); extend it.
- Don't add a hex colour, `style=` attribute or inline script (U-5, U-14.3).
- Don't fetch anything from the internet at runtime or in a script that runs on a site VM.
- Don't hand-edit a VM or the upstream bbb-docker checkout; change a file in `deploy/` and re-run.

## 8. Open questions

Every decision the design doc leaves open, with a default. Proceed on the default and flag it.
| # | Question | Blocking? | Default if unanswered | Decided by |
| --- | --- | --- | --- | --- |
| 1 | ... | no | ... | you / security / lab proof (PRP 22) |

## Contract gaps raised by this PRP

Types, keys or routes this PRP needed that `contracts.md` lacked, and the edit made to it (C-2).

## Deviations

Filled while building: every place the implementation differs from this PRP or an ai_doc, why, and the file fixed
to match. "Not done, needs a human / the lab" items go here with the reason.
