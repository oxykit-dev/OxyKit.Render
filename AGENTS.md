# OxyKit.Render - agent guide

Token-efficient map. Prefer this over exploring the tree or loading the full README.

## What it is

**OxyKit** suite core. **MIT** · host version on Api + Core; Client/Contracts packable (nuget.org via Trusted Publishing / `release-nuget.yml` when their `<Version>` matches the tag). Core host-internal (`IsPackable=false`). See `docs/NUGET_PUBLISH.md`.

.NET 10 Minimal API **document render sidecar**: clients POST JSON -> PDF / XLSX / CSV / HTML. API key by default (optional Mail JWT). Shared contracts + HttpClient SDK for suite consumers (e.g. **OxyKit.Flow**).

**Host choice:** stay on **Minimal APIs** (not FastEndpoints). Suite priority here is **resources** (thin, few deps; not AOT-published — Scriban/ClosedXML and reflection JSON); Mail/Flow use FE+ErrorOr for DX. Binary file responses and dual `/` + `/v1` `MapGroup` fit this stack.

## Open these files first

| Task | Read first |
|------|------------|
| Add/change transform | `OxyKit.Render.Core/DocumentRenderService.cs` -> `Api/Endpoints/RenderEndpoints.cs` -> matching `Inputs/` or `Outputs/` |
| Request DTOs / public shapes | `OxyKit.Render.Contracts/` |
| Typed HTTP SDK | `OxyKit.Render.Client/RenderClient.cs` |
| Table/CSV limits & typing | `Core/Inputs/TableWorkbookConstraints.cs`, `Core/IsoDateCell.cs`, `Core/Inputs/CsvTableParser.cs` |
| Templates | `Core/Inputs/TemplateStore.cs` (pack cache + stamp invalidate), `TemplatePack.cs`, `TemplateDataValidator.cs`, `ScribanTemplateRenderer.cs`, `TemplateQrFunctions.cs`, `TemplateFormatFunctions.cs`, `TemplateAssetFunctions.cs` / `TemplateFileLoader.cs` (asset/partial stamp caches), `QrSvgEncoder.cs`, `BarcodeSvgEncoder.cs` |
| PDF | `Core/Outputs/HtmlToPdfRenderer.cs`, `PdfPageOptions.cs`, `Contracts/PdfPageEnums.cs` |
| Print CSS | `Core/assets/print-baseline.css`, `Outputs/PrintBaselineInjector.cs` |
| Auth | `Api/Security/InternalAccessMiddleware.cs` |
| DI / limits | `Api/Program.cs`, `Core/RenderingOptions.cs`, `Core/ServiceCollectionExtensions.cs` |
| OpenAPI shapes | `Api/OpenApi/RenderRequestSchemaTransformers.cs` |
| Tests | `tests/OxyKit.Render.Api.Tests/`, `tests/OxyKit.Render.Client.Tests/` |
| Hoppscotch | `hoppscotch/` (do not paste JSON into chat) |
| Local agent rules (gitignored) | `.devin/rules/` |

Ignore `bin/`, `obj/`, `output/`, `TestResults/`, and copied `appsettings` under test output.

**Suite layout:** sibling of `OxyKit.Flow/` (and other suite cores) under `oxykit.suite/` (see `../AGENTS.md`).

## Layout

```text
OxyKit.Render.slnx
src/
  OxyKit.Render.Contracts/   public DTOs + document metadata shapes
  OxyKit.Render.Client/      HttpClient SDK (integrators + Flow -> engine)
  OxyKit.Render.Core/        rendering engine (Inputs/, Outputs/) - Local API only
  OxyKit.Render.Api/         Local/engine host: Endpoints/, Security/, OpenApi/, templates/
tests/
  OxyKit.Render.Api.Tests/
  OxyKit.Render.Client.Tests/
hoppscotch/
```

## Transforms (`SupportedFormats`)

`csv/pdf` `csv/xlsx` `html/pdf` `table/csv` `table/html` `table/pdf` `table/xlsx` `template/html` `template/pdf`

Route pattern: `POST /render/{input}/{output}` and aliases under `POST /v1/render/{input}/{output}`.
Also `GET /formats`, `/templates`, `GET|PUT|DELETE /templates/{id}`, `GET /templates/{id}/pack` (zip), `PUT|DELETE /templates/{id}/assets/{*path}`, `/health` (anon), `/v1/health` (anon).  
Successful renders stamp `X-OxyKit-Render-Version` + `X-OxyKit-Render-Fingerprint` (see `EngineIdentity`, `RenderEngineHeaders`); `/health` returns the same as JSON.  
OpenAPI (Development only, anon): `/openapi/v1.json` + Scalar `/scalar` (suite convention).  
**Template packs:** zip root (or one top-level folder) must include `template.html` + `contract.json`; optional `sample-data.json`, `partials/*.html`, `assets/*` (png/jpg/gif/webp/svg). Per-file asset upload uses a label (`logo.svg` → `assets/logo.svg`) for `{{ asset "assets/logo.svg" }}`. Trusted markup — machine API key **or** Mail JWT (`Admin` for pack write; `Admin|User` pack read; `Admin|User|Sender` render). A non-empty API key header is authoritative (a mismatch is 401, not a Bearer fallback). Client SDK stays key-oriented. Console: sibling `oxykit-console/` (Render module).

### Template helpers (Scriban)

| Helper | Emits | Notes |
|--------|-------|--------|
| `qr payload` | Inline SVG | QRCoder matrix (MIT) + custom SVG. Optional `pixels:` (2–16, default 4), `ecc:` (`L`\|`M`\|`Q`\|`H`, default `M`); max 2048 UTF-8 bytes |
| `barcode symbology payload` | Inline SVG | Barcoder (MIT). Symbologies: `code128`, `code39`, `ean13`. 1D uses `width="100%"` + viewBox (fills content). Optional `height:` (bar aspect px), `pixels:` (multi-row only). Custom SVG — no ImageSharp/SvgLib |
| `money value` | Text | Optional `currency:` (ISO 4217), `culture:` (default `en-US`), `decimals:` (default 2). Rounds `AwayFromZero`. |
| `number value` | Text | Optional `culture:`, `decimals:` (omit → culture default). |
| `percent value` | Text | Fraction → percent (`0.155` → `15.5%`). Optional `culture:`, `decimals:` (default 0). |
| `date value` | Text | ISO / date-like input. Optional `format:` (`short`\|`long`\|`iso`\|pattern), `culture:`. |
| `datetime value` | Text | Same `format:` / `culture:` knobs as `date`. |
| `asset path` | `<img data:…>` | File under the template folder (`png`/`jpg`/`gif`/`webp`/`svg`). Optional `width:` / `height:` / `alt:`. No `file:` or HTTP — PeachPDF data-URI only. |
| `include "partials/….html"` | Markup | Scriban include, path-safe under the template folder (`.html` only). |

Trusted template markup only — `data` strings stay HTML-escaped on import; helper output is Core-generated. Pins: `qrcoder@`, `barcoder@` in `EngineIdentity`. Format helpers use BCL only (fixed default culture — not host OS).  
**Starter template:** `templates/invoice/` — logo via `asset`, footer via `include`, document/`@page` chrome, helpers showcase; multi-page demo in `sample-data.json`. Shared classes in `print-baseline.css`. Print CSS refs: MDN [`@page`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@page) + [paged media](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_paged_media); engine: [PeachPDF HTML/CSS support](https://peachpdf.net/html-css-support.html).

## Add a transform (checklist)

1. Normalize under `Core/Inputs/` if needed
2. Emitter in `Core/Outputs/` -> `RenderResult`
3. Method on `DocumentRenderService` (use `ExecuteAsync` for gate + logging)
4. `MapPost` in `RenderEndpoints` via `ExecuteRender` (root + `/v1` via `MapGroup`)
5. Public request DTO in `OxyKit.Render.Contracts` if new
6. Client method on `RenderClient` if public
7. Append to `SupportedFormats`
8. OpenAPI schema transformer if new request DTO
9. Tests under matching `tests/...` folder (xUnit v3 / MTP; `dotnet test --project …`) + Hoppscotch request if public API
10. Note in `CHANGELOG.md` `[Unreleased]` when behavior changes

Validation failures -> `ArgumentException` / `NotSupportedException` -> HTTP 400 `{ "error": "..." }`.

## Hard constraints (do not regress)

- Keep Core/Api types `internal sealed` where practical; Local API tests use `InternalsVisibleTo`
- Public surface for integrators lives in `OxyKit.Render.Contracts` + `OxyKit.Render.Client`
- Framework 2.0 / 4.5+: no Client — [`../docs/DOTNET_FRAMEWORK_INTEGRATION.md`](../docs/DOTNET_FRAMEWORK_INTEGRATION.md)
- **Do not reference `OxyKit.Render.Core` from Flow or other consumers.** They use `OxyKit.Render.Client` -> OxyKit.Render API. Core stays a transform engine — no orchestration, mail, or durable storage.
- Template `data` is untrusted: JSON Schema + HTML-escape on interpolate
- Template helpers (`qr`, `barcode`, `money`, `number`, `percent`, `date`, `datetime`, `asset`) and `include` return trusted Core / template-folder output; do not add a generic raw-HTML escape hatch; register builtins after data import so they cannot be shadowed; format helpers must not use the host OS locale (default `en-US`)
- Prefer MIT encode-only deps (QRCoder + Barcoder); do not pull proprietary barcode libs into Core
- PDF page options use OxyKit.Render `PdfPageSize` / `PdfPageOrientation` (not PeachPDF types); mapped in `PdfPageOptionsResolver`
- PeachPDF: no remote HTTP fetch; `AllowLocalFileAccess = false`; images via `data:` only (`asset`, `qr`, `barcode`); no `<link>` styles in templates - inline via `PrintBaselineInjector` / `<style>`
- Template `asset` / `include` paths must stay under the template directory (no `..`); allowlisted extensions only
- Output-affecting packages (QRCoder, Barcoder, …) must appear in `EngineIdentity` components
- Path-safe template ids only under `Rendering:TemplatesRoot`
- Table limits live in `TableWorkbookConstraints` (single source of truth)
- Auth/render errors use shared `ErrorResponse` (`{ "error": "..." }`); anonymous paths via `AnonymousPaths`
- Do not weaken `Security:ApiKey` startup validation or anonymous-path list without intent
- Render concurrency gate covers parse/validate/template work as well as emit

## Commands

```bash
cd OxyKit.Render
dotnet run --project src/OxyKit.Render.Api          # :5066
dotnet test --project tests/OxyKit.Render.Api.Tests/OxyKit.Render.Api.Tests.csproj
dotnet test --project tests/OxyKit.Render.Client.Tests/OxyKit.Render.Client.Tests.csproj
```

Dev key: `X-OxyKit-Render-Key: dev-local-key`.  
Hoppscotch: import `hoppscotch/*`, env **OxyKit.Render Local**, run folders in order.

## Observability

Shared lib (NuGet): `OxyKit.Observability` only — see [Observability AGENTS](https://github.com/oxykit-dev/OxyKit.Observability/blob/master/AGENTS.md).

- `AddOxyKitJsonConsole` + `UseOxyKitCorrelation`
- **Do not** reference `OxyKit.OpenTelemetry` (size)

## Config knobs

`Security:RequireLocalRequests`, `ApiKeyHeader`, `ApiKey` (startup fails if missing / `change-me-in-production`); optional `Security:Jwt:Key|Issuer|Audience` (same as Mail `Jwt:*` for human Bearer); `Rendering:MaxHtmlContentChars`, `MaxCsvContentChars`, `MaxRequestBodyBytes`, `MaxConcurrentRenders`, `TemplatesRoot`, `MaxTemplateChars`, `MaxContractChars`, `MaxTemplateAssetBytes`, `MaxTemplatePartialChars`, `MaxTemplatePackBytes`; `Logging:JsonConsole`. Templates on disk: `templates/{id}/template.html` + `contract.json` (required); optional `assets/` (`asset` helper), `partials/` (`include`); `sample-data.json` is demo-only (not loaded by the engine). Compose mounts `TemplatesRoot` at `/data/templates` (seed from image when empty). Table/CSV limits: `TableWorkbookConstraints`. Pack write path: `Core/Inputs/TemplatePack.cs` (partial `TemplateStore`).

## Docker image

`Dockerfile` (context = repo root) + `.github/workflows/docker.yml` publish `ghcr.io/oxykit-dev/oxykit-render` for linux/amd64 + arm64: `v*` tag → `X.Y.Z`, `X.Y`, `latest`; `master` → `edge`; every build → `sha-<short>`. PRs build without pushing. The Compose stack + smoke test live in [oxykit-compose](https://github.com/oxykit-dev/oxykit-compose).

## Docs policy for agents

- Prefer this file over dumping README / OpenAPI / Hoppscotch JSON.
- Prefer editing the smallest owner: Contracts ≠ Client ≠ Core ≠ Api endpoints.
- Orchestration, mail delivery, and durable storage do not belong in Core/Api.
- Suite map: `../AGENTS.md`.
