# AGENTS.md

## Project scope
ESPConnect is a desktop application for connecting to and monitoring ESP devices, including serial communication and device management. Automated agents are authorized to modify code and assets within this repository.

## Code modification authority
Agents may create, edit, move, and delete files; refactor code when instructed; and apply migrations or architectural changes. Agents do not need confirmation for normal code changes. Do not modify or exfiltrate secrets, credentials, licenses, signing material, or CI/CD keys.

## Technology constraints
- Vue 3 Composition API only
- TypeScript required
- Vuetify UI
- No Options API
- No direct DOM manipulation
- No MutationObservers or DOM walkers

## Internationalization rules
- All UI text must use Vue I18n
- No hardcoded UI strings
- No DOM-based translation logic
- Serial/device output must never be translated
- Session log entries must remain English-only and must not be translated
- Translation keys must be namespaced (e.g., `common.*`, `serial.*`)
- Keep keys consistent with existing structure
- Preserve formatting/whitespace unless required
- Preserve placeholders exactly (e.g., `{fs}`, `{language}`, `{count}`)
- Do not translate technical terms unless the UI already does so consistently
- When adding a locale, mirror `en.ts`, register it in `src/plugins/i18n.ts`, extend `supportedLocales`, and add the language name in the `language` block

## Serial Monitor rules
- ANSI escape sequences must render as colors
- Raw ANSI codes must never be displayed
- Serial output must be preserved verbatim except for ANSI rendering

## Behavioral rules
- Prefer clarity over cleverness
- Keep diffs minimal and reviewable
- Keep changes focused (one feature/fix at a time)
- Do not introduce breaking changes unless explicitly instructed
- Follow existing project structure and naming

## Error handling philosophy
- Transport/probe failures should be non-fatal where possible
- Prefer graceful degradation over hard failure
- Improve error messages when upstream libraries are vague

## Acceptance criteria
- Changes must build successfully
- Typecheck, unit tests, and E2E tests must pass when applicable
- Existing functionality must not regress
- UI behavior must remain intuitive for end users

---

# Nitro Tiki's ESP Studio - Project Extensions

## Project Identity
- Product: Nitro Tiki's ESP Studio
- Publisher: Nitro Tiki
- Foundation: ESPConnect
- Architecture: Browser-first, local-first
- Initial deployment: Cloudflare Pages
- Initial target: v0.1 MVP
- Development budget: 75 minutes

## Required Project Documentation
Review the following before implementation:
- REQUIREMENTS.md
- CLAUDE.md
- ARCHITECTURE.md
- SECURITY.md
- UPSTREAM.md
- ROADMAP.md
- docs/ESPConnect-REVIEW.md
- docs/design/

## Development Boundaries
- Preserve all existing ESPConnect functionality.
- Reuse upstream components and services.
- Do not rewrite the flashing engine.
- Minimize changes to upstream core files.
- Keep Nitro Tiki customizations modular.
- Keep the device engine hardware-neutral.
- Support AIPI, ESPHome and general ESP devices.
- Do not introduce unnecessary dependencies.
- Do not implement future roadmap items without approval.
- Do not introduce a backend, database or authentication in v0.1.

## Design Requirements
- Follow the approved design reference in docs/design/.
- Retro-futuristic motorsports theme.
- Dark mode with neon racing green (#80FF00).
- Angular panels and checkered racing accents.
- Maintain accessibility and responsive layouts.
- Continue using Vue I18n for all new UI text.
- Never use simulated device information in production.

## Git Boundaries
- main: Clean ESPConnect upstream.
- develop: Integrated Nitro Tiki development.
- production: Tested production deployment.
- feature/*: Feature development.
- fix/*: Bug fixes.
- release/*: Release preparation.
- Never commit directly to main or production.
- Never force-push or rewrite shared history.
- Do not automatically merge upstream updates.
- Do not push, merge or deploy without user approval.
- Preserve upstream licensing and attribution.

## Firmware Safety
- Never flash or erase physical devices without user approval.
- Require verified backups before destructive operations.
- Validate device and firmware compatibility.
- Never modify eFuses or hardware security settings.
- Never bypass secure boot or flash encryption.
- Never claim untested firmware is compatible.
- Clearly label alpha, beta and experimental firmware.

## Local Data and Logging
- All firmware backups remain local to the user.
- All system and audit logs remain browser-local.
- Reuse existing ESPConnect diagnostic logging.
- Keep serial output separate from structured audit events.
- Persist audit events locally across browser sessions.
- Never transmit logs to external services.
- Never log passwords, tokens or private device credentials.
- Support local log search, filtering and export.

## AI Agent Workflow
- Inspect existing implementation before writing new code.
- Reuse functionality instead of duplicating it.
- Prefer targeted edits over broad refactoring.
- Avoid repeated full-repository scans when unnecessary.
- Run relevant tests after each implementation milestone.
- Document architectural decisions and known limitations.
- Never claim hardware testing was performed unless verified.

## Completion Requirements
- Application builds successfully.
- TypeScript validation passes.
- Relevant automated tests pass.
- Existing ESPConnect functionality is preserved.
- No secrets or private firmware backups are committed.
- Untested hardware functionality is clearly documented.
