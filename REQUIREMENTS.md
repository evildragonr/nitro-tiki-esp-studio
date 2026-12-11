# Nitro Tiki's ESP Studio — Web App MVP (v0.1)

> **Implementation brief for Claude Code.** Build a usable, independently hosted browser firmware manager for ESP devices, with the XOrigin AIPI Lite as the first specialized target by customizing a fork of ESPConnect. Target approximately 75 minutes of implementation effort (original 60 minutes plus 15 for local logging), not a complete hardware certification or production launch.

**Project status:** MVP specification; not implemented or hardware-validated.  
**Primary platform:** Google Chrome on macOS, USB-C data connection.  
**Hosting:** Cloudflare Pages, with GitHub as the source repository.  
**Product name:** Nitro Tiki's ESP Studio (independent, unofficial community project by Nitro Tiki).  
**Branding convention:** Use `Nitro Tiki's ESP Studio` as the full public-facing name, including the browser title, header, application metadata, deployment documentation and footer. Use `Nitro Tiki` as the publisher name (two words). `Studio` is acceptable shorthand in compact UI. Suggested repository/hosting slug: `nitro-tiki-esp-studio`; retain existing branch names and URLs unless the owner authorizes changes.  
**Approved visual direction:** retro-futuristic racing, dark mode, neon green; see [design reference](docs/design/firmware-garage-reference.png) and [Claude instructions](CLAUDE.md).

## 1. Objective

Give ESP device owners a single website to connect a device, back up its complete readable flash, restore a personal backup, flash compatible custom firmware, discover community firmware, and review a persistent local system/action audit trail. Keep the app independent of any particular firmware vendor and make future firmware-specific workflows easy to add.

Do not build a new ESP32 flashing engine, a new frontend framework, a backend, or custom device firmware in this milestone. Reuse what already works.

## 2. Instructions for Claude Code

1. Inspect the local repository first. If it is not already an ESPConnect fork, guide the owner through forking it at <https://github.com/thelastoutpostworkshop/ESPConnect/fork>. Use the existing fork if present; do not overwrite unrelated work.
2. Read upstream `README.md`, `CONTRIBUTING.md`, `LICENSE`, `package.json`, the Vite configuration, and existing device, backup and flash components before making changes.
3. Start from a tagged stable upstream release, not the preview branch. Record its tag and commit SHA. Preserve the original Git history, license, notices and upstream remote.
4. Keep changes small and concentrated in a branded shell, theme tokens, a firmware catalog, a small local structured logger, and thin device-neutral wrappers and optional AIPI-specific adapters around existing features. Use the actual upstream component structure rather than inventing an incompatible directory layout. Read `CLAUDE.md` and inspect `docs/design/firmware-garage-reference.png` before editing UI components. The selected image is the visual target, not a source of firmware metadata. Its original AIPI STUDIO wordmark predates the rename; use the new Nitro Tiki branding instead.
5. Implement the mandatory requirements below in priority order. Run the existing build and relevant tests. Fix regressions introduced by your changes. Do not replace actual functionality with mock controls.
6. If the timebox is reached, stop adding features, document what works and what remains, and provide reproducible deployment instructions. Never bypass safety checks to meet the target.
7. Do not flash, erase, or restore a physical device without the owner's explicit approval for that operation. Do not claim hardware tests or deployment succeeded unless they actually did. Do not invent credentials, device identifiers or test results.

## 3. Scope and priorities

| ID | MVP requirement | Priority |
|---|---|---|
| MVP-01 | Fork ESPConnect, preserve upstream synchronization and license | P0 |
| MVP-02 | Nitro Tiki's ESP Studio racing-themed dark shell, sidebar and firmware cards matching the approved reference | P0 |
| MVP-03 | Connect, detect and display one selected supported ESP device; AIPI Lite is the first hardware acceptance target | P0 |
| MVP-04 | Full readable flash backup and local download | P0 |
| MVP-05 | Restore a compatible personal full-flash backup | P0 |
| MVP-06 | Install compatible local custom firmware with explicit flash offsets | P0 |
| MVP-07 | Firmware catalog with categories, official links and development status | P0 |
| MVP-08 | Backup and confirmation safeguards, progress and errors | P0 |
| MVP-09 | Static HTTPS deployment to Cloudflare Pages | P0 |
| MVP-10 | Backup metadata sidecar and SHA-256; reuse upstream verification where available | P0 |
| MVP-11 | Persistent browser-local system, operation and user action log; search/filter/export and clear | P0 |

**MVP decisions:** one active device at a time; local downloaded backup files only; logs persist in the current browser profile/origin only; external firmware installers and download links are acceptable. A visible list of every plugged-in device, a persistent backup library, boot-logo changes and Wi-Fi injection are deferred. Do not describe these as implemented.

## 4. Technical foundation

- Upstream: <https://github.com/thelastoutpostworkshop/ESPConnect>
- Stable reference app: <https://thelastoutpostworkshop.github.io/ESPConnect/>
- Upstream releases: <https://github.com/thelastoutpostworkshop/ESPConnect/releases>
- License: MIT; retain the upstream copyright and license text.
- Reuse upstream Vue / TypeScript / Vuetify / Vite and its existing Web Serial / WebUSB transport and flash implementation. The reviewed stable tag v1.1.25 pins `tasmota-webserial-esptool` 7.3.10; do not substitute another library merely for consistency with earlier planning.
- Use the pinned release's Node version, package manager and lockfile. The reviewed v1.1.25 `package.json` requires Node >= 22.17.0; verify the selected tag before configuring the build.
- Serve static assets over HTTPS (or localhost during development). No server API, analytics, authentication, server database, storage bucket or paid services for the MVP. Native browser-local IndexedDB is permitted for logs only. Existing upstream theme/locale preferences may remain local.
- Device communication and backup processing take place in the user's browser, not in Cloudflare.
- Do not add external runtime scripts or CDNs unless already required by upstream and reviewed. Preserve local-only behavior for backups and logs. Reuse any existing upstream local logging store if it meets the requirements; otherwise use native IndexedDB. Do not add remote log storage or telemetry even if upstream has an optional remote integration.

### Upstream review and multi-device-family boundary (2026-12-10)

Read [ESPConnect review](docs/ESPConnect-REVIEW.md) before implementation. Reviewed stable release: `v1.1.25` (short SHA `6be5da9`, listed 2026-11-22); check the full SHA and latest stable release when cloning. Source inspection identifies existing single-device state, chunked flash reads, single-BIN writes, in-memory session logs and busy-guarded loader calls. Keep original `AGENTS.md`, i18n rules, package patches, Vitest and mocked Playwright tests. Preserve all working features, including partition/app inspection, filesystems, serial monitor, read-only experimental NVS inspector and diagnostic logs. Keep dangerous advanced write/erase/register controls gated or disabled until the relevant safety checks and event capture are integrated. Desktop packaging and Docker remain upstream capabilities; not MVP deployment deliverables.

- Device core is generic: chip family, detected capacity, optional board/model and USB transport; a chip match alone never proves board compatibility. No global 16 MiB or AIPI-only assumptions. The AIPI profile is just one device family. Unknown devices may be inspected; writes require a known compatible image/layout and safety gate.
- ESP8266 has limited upstream support: do not promise partition/file-system/NVS or full backup/restore parity. Disable unsupported or unverified operations; retain upstream detection and documented capabilities. Other chip families are upstream candidates, not Studio-certified devices.
- MVP ESPHome support is deliberately small: add an official ESPHome Web link (`https://web.esphome.io/`), and allow compatible precompiled factory/serial BINs via the existing local flash path on supported chips. Require correct board and documented offset, not OTA-only images or YAML. External installer outcomes are unknown to Studio. No compiler, YAML editor, Home Assistant API, automatic Wi-Fi injection or ESPHome-specific flash engine in v0.1.
- Future profiles should separate device identity/compatibility, firmware artifact type and offsets, and operation-specific settings. ESPHome manifest/Improv Serial integration is a future option; no new library needed now. Release serial ownership before starting another installer. Do not require AIPI cloud connectivity for generic ESP devices.
- Full raw restoration requires verifying the pinned loader's behavior (including whether it patches headers) before enabling it. File hash is not proof of device readback or boot. Existing upstream write success/reboot text is not evidence of a functional boot. Reuse chunked reading and explicitly validate each chunk/total. Treat interrupted writes as recovery-required. Check security flags and fail closed on unclear write eligibility.
- macOS ESP32-S3 native USB partition-read issue #180 is a known reported risk. Test read-only with actual hardware before writes; try upstream lower-baud and BOOT/RESET guidance if needed. A partition-read failure must not become a successful backup or proof of compatibility. Document native esptool fallback if browser backup is blocked.

## 5. UI requirements — approved Firmware Garage design

![Approved Nitro Tiki's ESP Studio Firmware Garage visual reference](docs/design/firmware-garage-reference.png)

**Design authority:** the owner selected the image above. Recreate its visual language as a real responsive web interface, not as a screenshot background or a collection of nonfunctional controls. Retain the existing Vue/Vuetify/Vite stack and upstream device/flash components. No new UI framework. Match the screenshot's hierarchy, typography, layout, angular treatment and racing aesthetic within the 75-minute scope. If necessary, reduce decoration rather than compromise device operations or safety.

### Visual tokens

| Token | Value / intent |
|---|---|
| Page background | `#070B09` near-black with a green cast |
| Surface / raised surface | `#0C1410` / `#111C15` |
| Primary action / active nav | `#80FF00` bright racing lime (reference-inspired); dark text `#081008` |
| Accent / glow | `#39FF14` used sparingly |
| Border / subdued border | `#659D37` / `#263D27` |
| Main text / muted text | `#F0F5F0` / `#A6B4A7` |
| Warning / danger | `#FFB347` / `#FF5252` |
| Beta / experimental / in development | `#F5C451` / `#B77BFF` / `#9B9BFF` (always include text labels) |
| Unverified / discontinued | neutral gray / muted red with explicit label |
| Heading typography | bold italic or oblique motorsport-style sans; use existing fonts or local licensed font if already available; system fallback |
| Body / technical text | readable system sans / monospace for MAC, offsets, logs |
| Corners / spacing | modest 4–8px corners, chamfered decorative edges, 12–20px gaps; avoid large pill-shaped cards |

Set Vuetify dark theme tokens and scoped CSS custom properties; apply dark mode by default across all screens. Keep accessible contrast and visible keyboard focus; do not rely on glow or color alone. Use CSS or lightweight locally authored SVG for checker flags, stripes, chevrons, subtle grid/track accents and line-art device motifs. Do not add a heavy animation library, remote font service, large photoreal banner or copyrighted brand art for the MVP. Respect reduced-motion preferences.

### App shell and layout

- **Header:** full-width low-height branded banner, italic `ESP STUDIO` main wordmark with a clearly visible `NITRO TIKI’S` brand line above it and neon checker motif (together reading `Nitro Tiki's ESP Studio`), subtitle `DEVICE CONTROL & FIRMWARE MANAGEMENT`, optional abstract racing-track/stripe graphic at right. Use live text and CSS/SVG, not a flattened screenshot. Compact version on mobile.
- **Left navigation:** desktop sidebar about 200–220px wide with line icons and labels `Dashboard`, `Devices`, `Firmware Garage`, `Backup Vault`, `Restore / Flash`, `System Log`. Highlight the active route with lime fill and dark text; an angled end is desirable. Reuse existing upstream navigation/router patterns. Add a mobile drawer or compact nav at narrow widths.
- **Main content:** dark bordered panels with restrained glow, slanted section headings and chevrons, consistent padding. Firmware Garage should be the most visually faithful screen; make it the default landing view if this is simpler than adding a new dashboard. Dashboard may be a compact view of actual device state and quick links.
- **Footer:** compact telemetry-style catalog summary on Garage (counts from actual data) and upstream attribution, version and experimental MVP notice. Avoid fixed overlays that hide content on small screens.
- **Responsive:** target reference desktop proportions at 1536×864; three catalog columns on wide screens, two at medium width and one on mobile. Avoid horizontal scrolling at 375px. Chrome desktop is the hardware target; mobile may browse the catalog but must show an unsupported-browser message if hardware APIs are missing.

### Firmware Garage (main visual priority)

1. Show `FIRMWARE GARAGE` in a large bold italic heading with lime chevrons and subtitle `BROWSE, INSTALL, AND MANAGE ESP FIRMWARE`.
2. Provide status filters: `All`, `Stable`, `Beta`, `Alpha`, `Experimental`, `In Development`, plus access to `Unverified`, `Coming Soon` and `Discontinued` when applicable. Include category filtering in a compact control; include a search field (name, developer, description). All filters and search must actually work together.
3. Render cards in the approved reference's three-column grid. Order the initial featured entries Original AIPI, DigiTamer, Xiaozhi, Muse, AILite-CF and AIPI Funware when verified/eligible; remaining catalog entries follow. Never hide an applicable uncertainty to mimic the image.
4. Each card: thin lime/subdued border, small diagonal corner stripe, square icon panel with simple green line/pixel icon, title, visible release-status label, developer, version, release date, install method, concise description, supported model and Studio test status. Wrap or truncate with accessible detail disclosure as needed. Unknown values show `Unknown` or `Not verified`; no fabricated dates or versions.
5. Bottom actions: outline `View Project` or `Details`, filled lime context-appropriate action (`Open Installer`, `Download`, `Restore`, etc.). Unreleased/source-only projects get a project or build-guide action, not a fake Install button. Mark external links and present warnings as required by sections 7–8. The screenshot's generic Install label is visual inspiration, not permission to bypass these rules.
6. Show a useful empty state and dynamic counts derived from visible/all catalog records (label which is being counted). Count every status consistently; do not hardcode the reference's totals.

### Remaining screens in the same design system

| Navigation | MVP behavior |
|---|---|
| Dashboard | Actual connection status, selected device summary, quick links to backup, flash, restore and Garage. No invented device counts or operational telemetry. |
| Devices | Existing connect/disconnect and hardware details for one selected device; unsupported/denied/disconnected states. |
| Backup Vault | Full flash backup and local download with checksum/metadata; local file selection for restore. No persistent history, cloud vault or file inventory claim in v0.1. |
| Restore / Flash | Reuse existing upstream forms, exact offsets and progress; separate restore and local firmware install actions; confirmation and backup gates remain mandatory. |
| System Log | Persistent local structured system/action audit trail plus existing diagnostic/serial view; real events only, search/filter, JSON/CSV export and confirmed clear; no remote upload. See section 8A. |

Keep useful upstream diagnostics, partitions and serial tools accessible in an Advanced area rather than deleting functionality. Do not surface erase as a quick action. Disable actions requiring a connected device when disconnected or busy. Error and warning dialogs must remain legible and clearly identify the destructive action, target and consequences. Do not style destructive confirmations as routine green success actions.

### Design implementation boundary

Use a single theme/token file, a lightweight branded shell, and a reusable firmware card component (names/locations follow actual upstream layout). Keep upstream flash engine changes isolated. A CSS-only shell and responsive card layout are preferable to recreating every upstream screen. Do not introduce a backend, login, persistent backup library, multi-device manager, boot-logo editor or Wi-Fi provisioning in v0.1. The image is retained unchanged as a design reference; its old wordmark must be replaced in the live UI with the new brand. The image is a design reference only: its dates, versions, labels, device drawings and catalog totals are illustrative and not verified requirements. Do not ship the reference image itself as live UI; keep it under `docs/design/`.

### Device connection

- Use the upstream connection flow and browser permission dialog. The browser cannot enumerate every previously unauthorized USB serial device automatically.
- First hardware acceptance target: AIPI Lite, ESP32-S3, commonly 16 MiB flash. Other supported ESP boards remain selectable. Read the actual capacity from the device. Do not identify a generic ESP32-S3 as an AIPI based on chip alone. Use explicit owner model confirmation when automatic identification is unavailable.
- AIPI Lite EVO is not certified for MVP. Display it as untested unless a firmware project's own documentation explicitly supports it (which does not establish Nitro Tiki's ESP Studio compatibility).
- One device session and one flash operation at a time. If disconnected, invalidate session-specific backup readiness and stop safely. Explain port conflicts and suggest reconnecting using a USB data cable and the upstream troubleshooting flow.
- Show firmware version only if reliably identifiable; otherwise show `Unknown`.

## 6. Backup and restore

### Backup

1. Connect, identify chip, capacity and device identifier when available, and inspect relevant security restrictions using existing supported tooling.
2. Read the entire accessible flash from address zero through detected flash capacity. A partition-only or used-area dump is **not** a full backup. If the upstream UI cannot do this in one click, use its arbitrary-region reader through a minimal wrapper.
3. Verify returned byte count. A 16 MiB device requires exactly 16,777,216 bytes. Compute SHA-256 locally (Web Crypto). Where upstream supports device-side checksum over the same readable range, compare using the same algorithm; otherwise explicitly label the backup as file-integrity checked, not device-readback verified.
4. Download a raw `.bin` and matching `.json` metadata file. Suggested basename: `<device-model-or-chip>_<device-id>_<UTC-timestamp>`. Sanitize filenames. Do not overwrite previous files. Tell the user to keep a separate private copy and confirm that both downloads were saved.
5. A successful file download is not a demonstrated recovery. Show limitations and keep the first factory backup private and protected from deletion/overwrite by default (the browser cannot enforce retention of files outside its control).

Metadata example (illustrative values, not real device data):

```json
{
  "schemaVersion": 1,
  "kind": "full-flash",
  "deviceModel": "aipi-lite",
  "chip": "ESP32-S3",
  "deviceId": null,
  "flashSizeBytes": 16777216,
  "startAddress": 0,
  "lengthBytes": 16777216,
  "createdAt": "2026-12-10T00:00:00Z",
  "firmwareName": null,
  "firmwareVersion": null,
  "sha256": "<computed digest>",
  "verification": "file-integrity-only"
}
```

Do not store actual backups, EUI, Wi-Fi passwords, tokens or personal device metadata in the Git repository, URL, browser console or remote telemetry. Sidecars are private files too. Do not use localStorage for binary backups or secrets.

### Restore

- Use the existing flash engine to restore a full compatible raw backup, at address `0x0`, only when the backup is known to be a complete raw flash image for that device and recovery is supported.
- Load the `.bin` and its metadata. Verify checksum, length, model, chip and device ID before enabling normal restore. If identity is unavailable or metadata is missing, block one-click restore and provide documented manual recovery guidance (including the official AIPI tool for its supported backup formats). Never invent missing metadata. Do not assume another tool's backup container is a raw image.
- Block mismatch, out-of-bounds writes, and cross-device full restores. Backups can contain device-specific factory identity and credentials. Treat encryption/secure-boot restrictions as blockers; no security bypass or eFuse changes.
- Show exact target, write address and file size; warn that existing firmware and data may be replaced. Require explicit confirmation. Offer a fresh backup of current firmware first.
- Use non-transforming/raw restore options if supported: do not silently patch image headers, flash modes or partition layouts. Verify written contents using the engine's supported checks and report the actual level of verification. Reboot only after the transfer completes; verify device boot separately with the owner.
- If transfer fails or is interrupted, report recovery-required status, not success. Do not retry destructive operations automatically.

## 7. Custom firmware installation

- Reuse upstream local `.bin` flashing UI. Allow a known compatible merged firmware image or a documented set of files/offsets supported by upstream. The reviewed core handles one local firmware buffer and offset at a time; multi-part automation is deferred unless already supported in the selected stable version. Never assume every `.bin` is a full image or belongs at `0x0`.
- Display filename, source (local file), intended hardware, exact offsets and lengths. Require user confirmation of the firmware's documented model and layout. Reject invalid or overlapping ranges, chip mismatches and out-of-bounds writes; enforce flash capacity.
- Require a valid, current-session full backup of the target device before normal custom firmware flashing; require user confirmation that it was saved. If a backup cannot be made reliably, do not proceed through the normal MVP install workflow. Keep recovery flows explicit and separate.
- Do not silently erase the whole flash. If a firmware's documented installation requires an erase, make it explicit and separately confirmed. No eFuse writes or changes to secure boot or flash encryption.
- Use upstream progress, cancellation and verification where available. Report actual result and any remaining reboot/functional check.
- External firmware installers must be labeled as external. Show a backup reminder and ask the user to disconnect/free the serial port before leaving. Nitro Tiki's ESP Studio cannot enforce what a third-party site does after navigation.
- Keep all community binaries on the original projects' distribution sites for v0.1. Do not mirror closed-source or copyrighted firmware/assets, circumvent signature checks, or silently fetch and flash an unreviewed latest binary. Do not add server-side firmware downloads or automatic installations.

## 8. Community firmware library (required)

Add a device-family filter (`All`, `AIPI`, `General ESP`); firmware catalog browsing remains available without a connection. Use a static `firmware-library.json` or equivalent typed data module within the existing project. No database. Provide working category and release-status filters and text search, using the card grid in section 5. Each card shows name, short description, author/project, supported models, development status, version/date when verified, installation method, requirements, link(s), and Nitro Tiki's ESP Studio testing status. Keep the catalog data-driven and render the same card component for all projects.

### Release status rules

| Status | Meaning / behavior |
|---|---|
| Stable | Developer explicitly labels release stable; do not infer from download availability |
| Beta | Developer labels it beta; prominent caution before installer/download |
| Alpha | Developer labels it alpha; prominent caution before installer/download |
| Experimental | Documented prototype or experimental project; caution and link to project |
| In development | Documented ongoing work without an established public install release; View Project |
| Coming soon | Planned project; no active install action |
| Unverified | Release status not established; never imply stability; View Project or reviewed download with warning |
| Discontinued | Only with evidence from maintainer; show notice |

Keep **upstream release status** separate from **Nitro Tiki's ESP Studio hardware testing** (`Not tested`, `Passed`, `Failed`, `Partial`). All entries start `Not tested`. A developer-tested firmware is not automatically Studio-tested. Display alpha/beta/experimental text visibly even if color is unavailable. Use official release notes/README to determine stage; version numbers alone are not evidence. If evidence is unavailable, use `Unverified`, not `Stable` or invented beta labels.

### Seed catalog

The first five rows are mandatory (including the general ESPHome directory entry). Additional rows are lightweight directory entries only: include them after confirming source existence, AIPI relevance and links. The table intentionally leaves uncertain release stages unverified; recheck sources at implementation and store evidence/verification date. Do not turn a source repository into an Install button without a verified install path.

| Firmware / project | Category | Initial release status | MVP action / primary source |
|---|---|---|---|
| Original AIPI (XOrigin) | AI assistants | Unverified stage; official factory firmware | [Official restore tool](https://muse.aipi.com/restore.html); prefer personal backup |
| DigiTamer (mxrkymxrk) | Games | **Alpha**, upstream README reports 0.2.7-alpha | [Official installer](https://mxrkymxrk.github.io/DigiTamer-Firmware/) / [status and terms](https://github.com/mxrkymxrk/DigiTamer-Firmware) |
| Xiaozhi (78) | AI assistants | Unverified for the selected AIPI build | [AIPI-Lite release listing](https://docs.xiaozhi.me/en/firmware/releases/v2.6.0.html) / [upstream releases](https://github.com/78/xiaozhi-esp32/releases); select `xorigin-aipi-lite` only |
| Meta Muse (AIPI distribution) | AI assistants | Unverified stage; official optional firmware | [Official installer](https://muse.aipi.com/) |
| ESPHome (general ESP devices) | Smart home | Unverified for any specific selected build | [Official ESPHome Web](https://web.esphome.io/) / [ESPHome installation guidance](https://esphome.io/guides/faq/); supported ESP32/ESP8266 hardware only as documented; not a generic AIPI build |
| SoloRolls DM (arshem) | Games | Unverified | [View project](https://github.com/arshem/solorolls-dm); local Python server / Gemini API requirements |
| AIPI Funware (brianetaveras) | Games | Unverified; review development stage | [View project](https://github.com/brianetaveras/aipi-lite-funware) |
| Hermes Gadget (Adolanium) | AI assistants | Unverified | [View project](https://github.com/Adolanium/hermes-gadget-sdk); verify available AIPI build and recovery guidance |
| Xiaozhi XOrigin Mod (Doomed316) | AI assistants | Unverified | [Project/download](https://doomed316.itch.io/aipifirmwareesp); verify platform-specific instructions, do not promise Chrome install |
| AILite-CF (konsumer) | AI assistants | Unverified | [View project](https://github.com/konsumer/ailite-cf); Cloudflare Worker setup required |
| AIPI Selfhost (Heretikio) | AI assistants | Unverified | [View project](https://github.com/Heretikio/aipi-lite-selfhost); local service required |
| AIPI ESPHome (sticks918) | Smart home | Unverified | [View project](https://github.com/sticks918/AIPI-Lite-ESPHome); configuration/build required |
| AIPI-HA (seanmusick572-arch) | Smart home | In development, project described as starting custom firmware; confirm current status | [View project](https://github.com/seanmusick572-arch/AIPI-HA) |
| AIPI Voice Bridge (noise754) | Smart home | Unverified | [Candidate project](https://github.com/noise754/AIPI-Lite-Voice-Bridge); verify before publication |
| Muse Gadget Enhanced (Drotnip) | AI assistants | Unverified | [Candidate project](https://github.com/Drotnip/muse-gadget-aipi); verify before publication |
| AIPI-Screen (DaveMath) | Development | Unverified stage; hardware library/test firmware | [View project](https://github.com/DaveMath/AIPI-Screen); not a consumer installer |
| AIPI Local Firmware (bcarroll) | Development | Unverified; review local MVP/development notes | [View project](https://github.com/bcarroll/aipi-lite) |
| PocketDex (our future project) | Games | Coming soon | No install; not yet developed |

Special notes: DigiTamer's public repository provides binaries and installer files, not implementation source. Xiaozhi AIPI documentation warns that overwriting unique factory data may prevent original cloud service access after restoration. Muse may have regional/account requirements. Show a reminder to check each developer's terms and current instructions. No third-party project is implied to endorse Nitro Tiki's ESP Studio.

### Example catalog schema

```json
{
  "id": "digitamer",
  "name": "DigiTamer",
  "author": "mxrkymxrk",
  "category": "games",
  "description": "Virtual-pet firmware for AIPI Lite",
  "supportedModels": ["aipi-lite"],
  "version": "0.2.7-alpha",
  "releaseDate": null,
  "status": "alpha",
  "statusSourceUrl": "https://github.com/mxrkymxrk/DigiTamer-Firmware",
  "lastVerified": "2026-12-10",
  "studioTestStatus": "not-tested",
  "installMethod": "external-installer",
  "installerUrl": "https://mxrkymxrk.github.io/DigiTamer-Firmware/",
  "projectUrl": "https://github.com/mxrkymxrk/DigiTamer-Firmware",
  "requiresBackup": true,
  "notes": "Alpha software; verify hardware revision and read developer terms."
}
```

Use `null` or omit unknown version/date/URLs. Recheck actual version before shipping; the example is not a promise of latest release. Supported model labels describe upstream claims, not verified Studio compatibility. Allow only reviewed HTTPS links; open external pages with safe link attributes. Do not invent unsupported models or installation paths.

Future profiles may add a vetted manifest, signed firmware URL, offsets, required partitions, configuration schema, boot asset support and Wi-Fi provisioning method. Do not build a general workflow engine in v0.1.

## 8A. Local system, operation and action audit log (required MVP-11)

**Owner decision:** add 15 minutes to the original 60-minute implementation target for a mandatory local operational audit trail. No server-side logging, log uploads, accounts, remote telemetry, Cloudflare storage or backend. Logs are private to the user's Chrome profile and site origin; no cross-device, cross-browser or cross-origin sync. Reuse upstream logging and local persistence if suitable; otherwise add a small native IndexedDB store. Do not introduce a logging framework or new backend dependency. Preserve the existing serial/diagnostic console; raw serial bytes, verbose debug output and unreviewed exception payloads must not be automatically persisted or exported.

### Capture requirements

Hook into real connection, validation and operation lifecycle events rather than only button clicks. Record the user action and the actual outcome separately. For each operation, log start, relevant confirmation or cancellation, success/failure/interruption, duration and verification result where available; correlate by operation ID. Log meaningful events, not every progress byte or keystroke.

| Category | Minimum events |
|---|---|
| System | Application startup/version, unsupported browser, logging initialization/storage failure |
| Device | Connect requested, permission denied/cancelled if distinguishable, connected/detected, disconnected, reboot requested and confirmed only when observed |
| Backup | Requested, started, read completed, length/checksum results, download initiated, save acknowledged by user, failed/cancelled |
| Flash/install | Firmware selected (catalog ID or sanitized label), validation, backup gate, confirmation/cancel, write start, completed/failed/interrupted, verification outcome |
| Restore | Backup selected, integrity and same-device checks, confirmation/cancel, start, completed/failed/interrupted, verification outcome |
| Security | Invalid/incompatible file or offsets, blocked operation, identity mismatch, integrity failure, separately authorized erase if exposed upstream |
| User actions | External installer/download navigation, warnings acknowledged, operation confirmations/cancellations, log export and confirmed log clear |
| Errors | USB/serial failure, timeouts, operation exceptions, storage unavailable/quota failures (sanitized reason code/message) |

An external installer launch is **not** an installation success. A generated file hash is not device readback verification; a browser download request is not proof a file was saved. A write result is not a verified successful reboot. On reload, a recorded start without terminal event should display as outcome unknown/interrupted, never fabricated success. Reuse current progress UI; do not record high-frequency progress in the persistent trail. Define optional categories for boot logos, Wi-Fi provisioning and firmware settings, but do not implement these future features.

### Structured schema

Use a typed schema with version, unique event ID, UTC ISO-8601 timestamp, severity (`info`, `success`, `warning`, `error`), category, action, session ID, optional operation ID, optional non-sensitive local device reference, short sanitized message and allowlisted metadata. Generate session and operation IDs locally. Never persist a full MAC/EUI, actual serial number or raw identity record in the log; use a masked identifier or local alias where necessary. Separate device backup metadata remains governed by section 6.

Illustrative event (not production mock data):

```json
{
  "schemaVersion": 1,
  "eventId": "<local UUID>",
  "timestamp": "2026-12-10T23:46:22Z",
  "level": "success",
  "category": "backup",
  "action": "backup.read_completed",
  "sessionId": "<local session UUID>",
  "operationId": "<local operation UUID>",
  "deviceId": "device-001",
  "message": "Full flash read completed",
  "metadata": {"sizeBytes": 16777216, "durationMs": 192000}
}
```

### Storage and privacy

- Reuse existing compatible browser-local persistence, otherwise IndexedDB. Keep one small logging service and a storage adapter; no dependency-heavy logging system. Persist discrete events across normal refreshes and Chrome restarts, scoped to this origin/profile. Use a bounded store (default 90 days and at most 10,000 events, whichever limit is reached first); prune at startup and periodically on write. No retention setting UI required for MVP.
- Sanitize and allowlist at the event capture boundary before persistence, UI rendering or export. Never include Wi-Fi credentials, auth tokens, API keys, raw firmware/backup data, raw serial data, full device identifiers, absolute local paths, URLs with secrets, or unfiltered exception objects. Do not send logs to Cloudflare, GitHub, analytics, third-party monitoring or other users; no background uploads. Do not commit real logs or exports.
- Handle unavailable storage, private browsing, quota/transaction failures and cleared site data gracefully. Show a clear `Session only — persistent log unavailable` notice with in-memory fallback and export available; do not claim persistence succeeded. Logging failures must not conceal device operation errors, trigger automatic destructive retries, or weaken existing backup/confirmation gates.
- This is a local operational audit trail, not tamper-proof compliance logging. It can be edited, evicted or deleted by the browser/user. Changing site origin, browser profile or clearing site data can remove access to the history. No automatic synchronization. Exports are user-initiated local downloads only.

### System Log UI and export

Use the approved dark neon-green racing style: italic `SYSTEM LOG` header, compact event/warning/error counts derived from actual entries, text severity labels, timestamp, category/action, message and device alias if present. Provide a newest-first list/table, search by text/action/category, severity filter and category filter; show real empty/error states. Keep existing raw serial diagnostics separate. Use browser APIs for local JSON and CSV exports, indicate whether exporting all or filtered events, escape CSV cells (including spreadsheet formula injection), and ensure sanitized content only. A confirmed `Clear local logs` clears this origin's app log; record a new sanitized `log.cleared` event after clearing. Log export initiation rather than claiming the user saved a file. A visible label must say `Stored on this browser only`. No fake counts or sample events in the production view.

### Implementation boundary

Prefer the existing upstream logging hooks + small persistence adapter + one log view. Test with synthetic fixtures, including reload persistence, failures, redaction, exports, clear and retention. Do not implement a remote log sink, cross-user dashboard, account-based storage, tamper-proof signatures or a full observability platform. If the extra 15-minute budget is insufficient, document missing items and keep core safety gates; MVP-11 remains required and must not be reported complete unless verified.

## 9. GitHub fork and upstream strategy

Keep the original fork relationship and history. Recommended branches:

- `main`: upstream mirror, no Studio-specific modifications.
- `esp-studio`: Studio development, starting from a selected stable upstream tag.
- `production`: reviewed build deployed by Cloudflare, optionally created after local validation.

If starting with a new fork (replace `YOUR-ACCOUNT` and `YOUR-FORK` with real values):

```bash
git clone https://github.com/YOUR-ACCOUNT/YOUR-FORK.git
cd YOUR-FORK
git remote add upstream https://github.com/thelastoutpostworkshop/ESPConnect.git
git fetch upstream --tags
git remote -v
git switch -c esp-studio <reviewed-stable-tag-or-commit>
```

Skip `remote add` if already configured; inspect before altering existing branches. Keep the owner's README brief as `README.md` or `docs/MVP.md`, and preserve upstream README material in `docs/UPSTREAM-README.md` if replacing it. Keep original LICENSE and notices intact. Add the footer brand “Nitro Tiki's ESP Studio” and retain attribution “Based on ESPConnect by The Last Outpost Workshop.” Clearly identify the app as unofficial and independent of AIPI/XOrigin.

For future upstream changes, fetch tags, review the selected release, merge it into an integration/development branch and run regression tests before promoting to production. GitHub's Sync fork can update the upstream mirror. Do not auto-deploy unreviewed upstream changes or use force pushes. Automated upstream sync PRs may be added later, not required for MVP.

## 10. Local build and Cloudflare deployment

### Local development

Use upstream's documented commands and lockfile. For npm-based selected versions, typical commands are:

```bash
npm ci
npm run dev
npm run build
npm run test
```

Run additional relevant upstream tests when available. `npm run build` currently includes TypeScript type checking. Confirm actual script names in pinned `package.json`. For production preview use the existing preview script (typically `npm run preview`). A localhost origin is suitable for local Web Serial testing; opening `index.html` directly is not the supported approach.

### Cloudflare Pages (preferred MVP host)

1. Push the reviewed branch to the owner's GitHub fork (with explicit permission if Claude is operating GitHub).
2. In Cloudflare Dashboard, create a Pages project, connect the GitHub repository, and select the intended production branch (`production`, or `esp-studio` for an initial approved MVP deployment).
3. Use the project's actual Node engine and build settings. Typical settings for this Vite project: root = repository root, build = `npm run build`, output = `dist` (verify Vite config), Node version = compatible with pinned package. The reviewed v1.1.25 Vite config uses relative base `./`; keep it if deployment testing succeeds, otherwise adjust explicitly for the host. Verify assets, refresh/navigation and service worker behavior if any.
4. Keep HTTPS enabled. Use the assigned `pages.dev` address; custom domain is optional. Confirm Web Serial is available on the deployed origin, not just localhost.
5. Configure previews/reviewed production branch deployment. Avoid accidental upstream mirror deployment. No R2/D1/Workers backend for MVP.

Cloudflare references: <https://developers.cloudflare.com/pages/get-started/git-integration/> and <https://developers.cloudflare.com/pages/configuration/build-configuration/>.

If Cloudflare login or deployment permission is not available, provide the built static `dist` output and exact dashboard settings to the owner. A GitHub Pages deployment is an acceptable fallback (adjust base path for repository subdirectory). Do not claim the app is hosted if only built locally.

## 11. Suggested 75-minute implementation order

| Budget | Task |
|---|---|
| 0–10 minutes | Inspect fork, choose stable tag, run baseline setup, identify existing flash actions |
| 10–20 minutes | Dark racing theme tokens, branded header/sidebar, existing device information; keep upstream behavior |
| 20–35 minutes | Reuse full backup/restore/custom flash; add minimum safety gates, integrity metadata |
| 35–45 minutes | Reference-inspired Garage card grid, search/status/category filters, official links and warnings |
| 45–60 minutes | Reuse upstream logging hooks; structured local event store, System Log view, filters/export/clear |
| 60–70 minutes | Build, typecheck, targeted tests including logging, Cloudflare deployment configuration |
| 70–75 minutes | Document completion, blockers, owner smoke-test steps; deploy if authorized and ready |

This is a prioritization budget, not a guarantee. If safety gates or recovery support require more work, keep destructive UI disabled until ready. Full flash reads on macOS may take considerable time; do not rush or count unperformed physical tests as complete. Defer extra catalog entries, decorative artwork and advanced visual polish before cutting safety features. If necessary, report any uncompleted design requirements instead of claiming a pixel-perfect match.

## 12. Acceptance criteria and testing

### Software checks (Claude can perform without hardware)

- [ ] Original upstream license and credit remain; fork/upstream reference and selected tag/commit documented.
- [ ] Existing build and relevant tests pass, or exact failures and blockers reported.
- [ ] App shows the approved dark racing/lime theme, branded header, sidebar, Garage card grid and real upstream controls.
- [ ] Public-facing title, header, metadata and footer use `Nitro Tiki's ESP Studio`; the Nitro Tiki publisher name is spelled with two words; original ESPConnect attribution remains visible.
- [ ] Garage layout reviewed at desktop (1536×864), medium and mobile widths (375px); readable labels, keyboard focus, no clipped controls or horizontal page overflow. Capture a desktop screenshot if browser testing is available; compare with `docs/design/firmware-garage-reference.png`.
- [ ] Status and category filters, search, catalog counts and empty states use actual catalog data; no fake release metadata, backup counts or connected-device states.
- [ ] Missing Web Serial support, denied permissions, disconnected devices, invalid files and cancellation are handled clearly.
- [ ] Full backup uses detected capacity and correct starting address; truncated data fails validation; SHA-256 generated and checked; test with synthetic fixtures only.
- [ ] Wrong device, altered backup, incompatible image, invalid offsets and oversized image fail safe. Normal flashing cannot proceed without required backup/confirmation. Test guard logic without physical writes.
- [ ] Generic device model and capacity are not hardcoded to AIPI; ESPHome official link works; unsupported operations are gated.
- [ ] All five mandatory firmware entries exist (including ESPHome); DigiTamer visibly labeled Alpha; uncertain status marked Unverified; unreleased projects not installable. Links and status sources reviewed. External installer warning is present.
- [ ] No private files or secrets committed, uploaded or logged. No new telemetry.
- [ ] Structured log captures actual system/device events, operation lifecycle, guard failures and user confirmations/cancellations; success, failure, interruption and external launch are distinct, with consistent timestamps and operation correlation.
- [ ] Local events survive refresh and normal browser restart on the same origin/profile; retention and 10,000-event cap enforced; no log requests sent off-device. Test local persistence failure and session-only fallback.
- [ ] System Log search, severity/category filters, actual counts, JSON/CSV exports and confirmed clear work; CSV formula injection handled; clear leaves only a fresh clear event. No synthetic records in production.
- [ ] Sensitive fixture data (credentials, full identifiers, paths, raw firmware/serial and tokens) is excluded from log storage, display and export. Missing outcomes never appear as successful operations.
- [ ] Static production build loads correctly on the intended HTTPS origin, or deployment steps are documented if access is unavailable.

### Owner hardware acceptance (separate from 75-minute coding goal)

- [ ] On Chrome/macOS, attach one AIPI Lite with a data cable. Grant permission, connect and record actual chip/capacity/model and redacted identifier. Verify disconnect/reconnect behavior.
- [ ] Perform a read-only full backup of factory firmware; save `.bin` and metadata in two private locations. Verify length and checksum; if feasible repeat read independently and compare digest for an unchanged device in bootloader mode.
- [ ] Confirm stock device still boots and operates after read-only backup. Record limitations, transfer duration and errors if any.
- [ ] Only after explicit owner approval and a verified saved backup, test compatible firmware install and restore on a designated test device. If the first device is the only one available, treat risk explicitly; stop if security or identity checks fail.
- [ ] Confirm restored factory firmware boots and original AIPI service/account connectivity works, not just that bytes were written. Record actual verification outcome.
- [ ] Test external installer navigation and port release; do not claim third-party installation is Studio-tested unless physically tested.
- [ ] Confirm real device backup, connection/disconnection and any approved write/restore outcomes appear in the local log; reload and verify history, then export locally if desired.

Use `Pass / Fail / Not tested / Blocked` for each test. Until hardware validation, display the application as an experimental MVP, not a guaranteed recovery solution.

## 13. Explicitly deferred roadmap

| Future phase | Features |
|---|---|
| v0.2 | List all browser-authorized plugged-in ESP devices; connection/disconnection monitoring; persistent device names; local backup history/library (IndexedDB or user-selected filesystem); restore by selected backup version |
| v0.3 | Device and firmware profiles, ESPHome manifest-based install workflows, richer firmware version library, vetted direct installation manifests, optional upstream sync automation |
| v0.4 | Boot logo/image editor and uploader; firmware-specific asset formats; Wi-Fi provisioning via Improv Serial where supported; firmware-specific settings |
| v0.5+ | User login; per-user backup list; private Cloudflare R2 backup/firmware storage; Workers API and D1 metadata; authorization, deletion and quotas |
| Later | PocketDex/custom image viewer firmware, batch device operations, ESPHome Device Builder/ Home Assistant integration (optional), community firmware submissions |

Boot logo replacement and Wi-Fi injection are not universal ESP32 capabilities. Require documented firmware-specific adapters and device testing before enabling either, particularly on closed-source firmware. Never patch arbitrary NVS or flash offsets. Wi-Fi passwords must not enter logs or public artifacts. Future cloud backups require private access controls and encryption appropriate to the data before storage; no public firmware backup buckets.

## 14. Claude's final handoff

At completion, report:

1. Files changed and why; upstream tag/commit; local branch and working tree status.
2. Implemented requirements versus deferred/blocked items; actual tests run and results.
3. Exact commands to run locally and deploy; live URL only if deployment was verified.
4. Any dependency, licensing, USB, security, flash recovery or firmware-specific limitations; design deviations from the approved reference and any visual checks not performed.
5. The next owner action: connect the AIPI in Chrome and perform a read-only backup before approving any write.

Do not claim to have published, forked, committed, or tested hardware if those actions were not performed. Keep the project ready for review and continued collaboration by Claude Code and other coding assistants.

## 15. Reference sources

Sources used to prepare this specification (recheck at implementation):

- ESPConnect repo/README, license, capabilities: <https://github.com/thelastoutpostworkshop/ESPConnect>
- ESPConnect reviewed stable package metadata: <https://github.com/thelastoutpostworkshop/ESPConnect/blob/v1.1.25/package.json>
- ESPConnect source review, limits, and exact references: [docs/ESPConnect-REVIEW.md](docs/ESPConnect-REVIEW.md)
- ESPHome Web: <https://web.esphome.io/>; ESP Web Tools: <https://esphome.github.io/esp-web-tools/>
- DigiTamer README, explicit alpha status, installation terms: <https://github.com/mxrkymxrk/DigiTamer-Firmware>
- Xiaozhi AIPI release listing: <https://docs.xiaozhi.me/en/firmware/releases/v2.6.0.html>
- Xiaozhi AIPI board warning (community mirror): <https://github.com/tiem-alpha/xiaozhi/blob/master/main/boards/aipi-lite/README_en.md>; verify against selected upstream version at <https://github.com/78/xiaozhi-esp32>.
- Official Muse/AIPI recovery: <https://muse.aipi.com/> and <https://muse.aipi.com/restore.html>
- Web Serial API: <https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API>
- Future firmware development reference: <https://github.com/DaveMath/AIPI-Screen>

**Definition of success:** a minimal, independently hosted Nitro Tiki's ESP Studio fork with the approved neon-green racing interface, working upstream-based device management, explicit safety checks, a labeled community firmware directory, a persistent browser-local system/action audit trail, and a clear path to extend it—without rebuilding the flashing engine or pretending untested firmware recovery is guaranteed.
