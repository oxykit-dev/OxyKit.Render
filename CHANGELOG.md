# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added

- `Dockerfile` + `.github/workflows/docker.yml`: multi-arch image `ghcr.io/oxykit-dev/oxykit-render` (release tags, `edge` from master)
- Template pack cache: `TemplateStore` keeps HTML + contract + parsed Scriban in memory; refreshes on pack zip/delete and when on-disk mtime/size stamps change
- Asset/partial stamp cache (`TemplateAssetFunctions` / `TemplateFileLoader`) with entry cap

### Changed

- Low-cost Core buffer/string assembly (then simplified): cached print-baseline style block; table HTML/CSV `StringBuilder` capacity; span CSV parse (`GetRange` / BOM); `ScriptArray` capacity; stackalloc `IsoDateCell.Format(DateTime)`; shared `SvgMarkup.AppendBlackRect` for QR/barcode

### Removed

- `RenderClient.GetDocumentAsync`, `VerifyDocumentAsync`, `RegisterDocumentAsync` and their Contracts types (`DocumentRecord`, `DocumentSource`, `RetentionOptions`, `RegisterDocumentRequest`, `VerifyDocumentResponse`). Streamlines the SDK to the render, template, format, and health endpoints the API serves. Breaking for Client/Contracts.

## [0.1.6] - 2026-11-06

### Added

- Template pack management: `GET/PUT/DELETE /templates/{id}`, `GET /templates/{id}/pack` (zip upload/download; replace-in-place under `Rendering:TemplatesRoot`)
- Optional Mail JWT under `Security:Jwt` (same issuer, audience, and key as Mail). API key remains full access; a non-empty key header that does not match is 401 (no Bearer fallback). Bearer roles: Admin pack write, Admin|User pack read, Admin|User|Sender render
- Per-template assets: `PUT|DELETE /templates/{id}/assets/{*path}` (label → `assets/…` for `{{ asset }}`; png/jpg/gif/webp/svg)
- Compose: durable `render-templates` volume + seed entrypoint (`fonts-liberation` already required for PDF)

### Changed

- `Rendering:MaxRequestBodyBytes` default raised to 5 MiB; new `MaxTemplatePackBytes` (2 MiB) for zip uploads
- Api csproj copies template HTML/SVG/`partials`/`assets` on publish (`None` + `Content` Update)

## [0.1.5] - 2026-11-04

### Added

- Observability via NuGet `OxyKit.Observability` (JSON console + `X-Correlation-Id`; no OTel package)
- Template Scriban helpers: `qr` / `barcode` (inline SVG); `money` / `number` / `percent` / `date` / `datetime`; `asset` (template-folder → `data:` img); `include` (path-safe `.html` partials); invoice starter (logo, footer partial, `@page` chrome, multi-page `sample-data.json`); print-baseline `.pf-header` / `.pf-footer` / `.pf-layout`; `qrcoder@` + `barcoder@` pins in `EngineIdentity`

### Changed

- Release workflow: `v*` always ships host zips; nuget.org only when Client/Contracts `<Version>` matches the tag (Api + Core carry the host version)

## [0.1.0] - 2026-10-22

### Added

- Engine identity on every successful render: `X-OxyKit-Render-Version` + `X-OxyKit-Render-Fingerprint` (Core version + SHA-256 of output-affecting pins / print baseline); same fields on `/health`
- `RenderClient` / `RenderFileResult` surface `EngineVersion` and `EngineFingerprint`
- Hoppscotch smoke (`hoppscotch/`)
- Scalar UI at `/scalar` (Development) alongside `/openapi/v1.json`
- Suite HOW-TO: .NET Framework 2.0 (`HttpWebRequest`) / 4.5+ (`HttpClient`) render ([`docs/DOTNET_FRAMEWORK_INTEGRATION.md`](../docs/DOTNET_FRAMEWORK_INTEGRATION.md))
- Packable `OxyKit.Render.Client` + `OxyKit.Render.Contracts` (`net10.0`); Trusted Publishing release workflow (`.github/workflows/release-nuget.yml`)

### Changed

- OpenAPI + Scalar gated to **Development** (suite OpenAPI convention)
- Tests: **xunit.v3.mtp-v2** (`OutputType=Exe`, `global.json` → Microsoft.Testing.Platform); **FluentAssertions** (suite pin)
