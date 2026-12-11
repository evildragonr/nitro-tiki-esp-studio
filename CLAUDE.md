# Claude Code — Nitro Tiki's ESP Studio v0.1

## Mission

Build the 75-minute MVP (original 60-minute scope plus 15 minutes for local logging) defined in [README.md](README.md). The owner selected the [Firmware Garage reference](docs/design/firmware-garage-reference.png) as the visual direction. Read the full README and inspect the image before implementing. These instructions supplement the README; its safety and scope requirements govern all operations.

## Product branding

- Full product name: **Nitro Tiki's ESP Studio**. Publisher: **Nitro Tiki** (two words, never NitroTiki).
- Use the full name for the browser title, app metadata, header and footer; `Studio` is an acceptable compact shorthand. Use a two-tier italic racing wordmark: `NITRO TIKI’S` above `ESP STUDIO`, retaining the lime checker motif.
- The approved reference image retains the original wordmark. Treat the new name as an explicit override; do not copy the old header verbatim. Keep the original reference image unchanged.
- Suggested project slug: `nitro-tiki-esp-studio`. Use `esp-studio` for a new development branch; keep existing branch names if already created unless the owner authorizes a rename. Do not rename a live repo or deployment without approval.
- Preserve ESPConnect attribution and the unofficial/independent project disclosure. Do not imply endorsement by AIPI/XOrigin, ESPHome or Espressif.

## Upstream review and product scope

Read `docs/ESPConnect-REVIEW.md` and upstream `AGENTS.md` (preserve its Vue Composition API, TypeScript, Vuetify, i18n and testing conventions). Start from reviewed v1.1.25 or a newer stable tag after reviewing changes. The reviewed tag uses Node >=22.17.0, Vite relative base `./`, and tasmota-webserial-esptool 7.3.10. Do not rewrite `App.vue` or transport. Preserve existing diagnostic and advanced tools; gate destructive controls until safety and audit coverage is implemented. Keep the one-device state for MVP; device family and flash capacity must be generic, with AIPI as first hardware test target. ESP8266 features are limited; unsupported operations must be disabled. Add ESPHome Web as a directory entry and support documented compatible precompiled serial/factory images through the existing local BIN path; no YAML compilation, OTA orchestration or Home Assistant integration in MVP. Keep AIPI-specific logic in optional profiles, not generic flash code. Do not equate a chip match with board compatibility. Verify raw restore behavior, handle interrupted writes as recovery-required and distinguish file integrity, device readback and boot confirmation. Existing session logs are in memory and may include raw sensitive details, so persist only separately emitted allowlisted audit events. Use the upstream mocked Playwright and Vitest suites; production cannot enable mock paths.

## Non-negotiable boundaries

- Start with the owner's ESPConnect fork or help them create one; preserve Git history, upstream remote, MIT license, attribution and existing upstream workflows. Use a reviewed stable tag/commit. Do not overwrite unrelated work or rewrite history.
- Keep the existing Vue, TypeScript, Vuetify, Vite and flash implementation. Inspect the actual project before deciding filenames or dependencies. Do not rewrite the flashing engine or replace working controls with mockups.
- Static HTTPS web app for Chrome on macOS; GitHub source, Cloudflare Pages deployment. No backend, server database, accounts, cloud backups, remote logging, telemetry or extra framework for v0.1. Browser-local IndexedDB (or existing equivalent upstream local store) is allowed and required for the persistent audit trail.
- One selected device at a time; local backup downloads only. Defer multi-device enumeration, persistent backup history, boot logos, Wi-Fi injection, custom firmware settings and direct third-party flash automation.
- Do not perform physical flash, erase or restore operations without explicit owner approval. Never bypass secure boot/encryption, change eFuses, assume arbitrary BIN offsets, or write without required backup and compatibility checks. Do not upload private backup data.
- Reference image is authoritative for design only. Do not copy example versions, dates, counts, device states or unverified maturity labels from it. Do not use the screenshot as the interface background.

## Execution order

1. **Inspect:** check Git status/remotes, upstream release/commit, package scripts and actual backup/flash APIs; preserve existing work. Identify how to reuse the app shell and components. Run baseline checks where feasible.
2. **Style:** implement a dark Vuetify theme and scoped CSS tokens. Create the racing lime/black branded header for Nitro Tiki's ESP Studio, checkered motif, angular sidebar and active states using CSS/local SVG. Use bold italic headings, legible body text and monospace technical values. No dependency-heavy effects.
3. **Core:** connect/detect, full flash read/download with length and SHA-256 metadata, local custom BIN installation with explicit offsets, restore compatible same-device backup, progress/errors and safety gates. Reuse existing components. Keep unsafe or unimplemented destructive actions disabled.
4. **Garage:** match the reference grid: three columns desktop, two medium, one mobile; icon tile, title, status, developer/version/date/install method, description and context-specific actions. Implement live text search, release and category filters, counts and empty state. Use a typed static catalog. Verify sources for Original AIPI, DigiTamer (Alpha unless upstream says otherwise), Xiaozhi, Muse and general ESPHome; include the remaining candidates from README only with evidence. Mark Beta, Alpha, Experimental and In Development visibly; keep Studio testing status separate. External installer links must be labeled and show backup/disconnect warnings. Source-only or unreleased projects are not install buttons. Add general ESPHome as an official external installer / Device Builder documentation entry; do not implement a second flash engine.
5. **Other views and local audit trail (MVP-11):** Dashboard, Devices, Backup Vault, Restore / Flash and System Log reuse actual upstream functionality in the same shell. Implement README section 8A as a mandatory requirement, allowing 15 extra minutes. Inspect and reuse upstream logger and storage if available; otherwise use a thin typed event service and native IndexedDB. Instrument real operation lifecycle, user confirmations/cancellations, safety checks, errors and external navigation. Correlate events by session/operation ID. Use sanitized, allowlisted metadata only; no raw serial/firmware or secrets and no full device identifiers in persisted logs. Provide local persistence (90 days/10,000 entries), search, severity/category filters, actual counts, JSON/CSV exports, confirmed clear, and a clearly labeled session-only fallback when persistence fails. Keep existing raw diagnostics separate. No fabricated state/history or remote log sinks, even if upstream supports optional telemetry. Do not infer external install success, download completion or boot verification from a click or write result.
6. **Validate and deploy:** run available build/typecheck/tests, verify guards using synthetic inputs, inspect desktop/mobile layout if possible, prepare Cloudflare Pages build settings and base path. Deploy only if authorized and account access is available; otherwise provide exact instructions. Do not publish private assets or data.

## Timebox and priorities

Use the README's 75-minute implementation budget (including the additional 15 minutes for browser-local logging) as a prioritization target, not a reason to skip safety. Core operations, local audit trail, release labels and a recognizable racing-themed shell/Garage come first; advanced artwork and exhaustive catalog research may be deferred. Do not introduce new functionality just to resemble illustrative data in the image. If blocked, record what remains and preserve a safe, buildable app.

## Acceptance / handoff

Use the README acceptance checklist, including local log persistence, redaction, retention, export/clear, failure fallback, and zero remote log transfer. Report the upstream tag/SHA, files changed, commands and actual test results; include screenshots if browser tooling is available, deviations from the visual reference, limitations, deployment status and next owner action. Explicitly separate software tests from physical device tests. Do not assert device recovery, live hosting or successful hardware operations without evidence. Provide the owner a read-only factory-backup smoke test before any approved hardware write.

## Git hygiene

Keep Studio-specific work concentrated in dedicated modules where practical. Keep the upstream mirror clean, use the Studio development branch and promote reviewed changes to the deployment branch. Preserve upstream README in `docs/UPSTREAM-README.md` if replacing it; never overwrite the owner's specification. No force pushes, unreviewed automatic upstream deployment or committing backup BINs, private metadata, real logs/exports, credentials or secrets. Ask for permission before remote mutations when needed.
