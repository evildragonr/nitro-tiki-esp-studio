# System Architecture

## Product
Nitro Tiki's ESP Studio

## Foundation
ESPConnect:
https://github.com/thelastoutpostworkshop/ESPConnect

Retain the existing upstream technology stack.
Verify dependencies against the actual repository.

## MVP Architecture
- Static browser-based application.
- Vue, TypeScript, Vuetify and Vite.
- Existing ESPConnect device communication engine.
- Web Serial API.
- Static JSON firmware catalog.
- Browser-local persistent audit logging.
- Local firmware backup downloads.
- GitHub source control.
- Cloudflare Pages hosting.

## Logical Modules
- Device Manager
- Firmware Garage
- Backup Vault
- Flash and Restore
- Serial Monitor
- System and Audit Log
- Advanced Tools

## Design Boundaries
- Keep the core device engine hardware-neutral.
- Isolate AIPI-specific functionality.
- Support future ESPHome and general ESP devices.
- Implement firmware-specific workflows through profiles.
- Minimize modifications to upstream source files.
- Do not introduce a backend during the MVP.

## Visual Design
- Retro-futuristic motorsports theme.
- Dark mode.
- Neon racing green: #80FF00.
- Follow the approved design reference in docs/design/.
- Prioritize readability and accessibility.

## Future Architecture
Cloudflare Workers, D1 and R2 may be evaluated
when authentication and cloud storage are approved.
