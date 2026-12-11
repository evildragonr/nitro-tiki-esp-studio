# Security Policy

## Supported Versions

ESPConnect is under active development.  
Security fixes are applied only to the **latest released version** available in the main branch.

If you are running an older version, please update before reporting a security issue.

---

## Reporting a Vulnerability

To report a vulnerability, please email thelastoutpostworkshop@gmail.com.

Please include as much information as possible:
- A clear description of the vulnerability
- Steps to reproduce the issue
- Affected versions (if known)
- Any proof-of-concept or screenshots (if applicable)

## Scope

This security policy applies to:
- The ESPConnect web application
- Its interaction with ESP32 devices via WebSerial / USB
- Included tooling such as flashing, backup, restore, and filesystem features

It does **not** cover:
- Security vulnerabilities in third-party libraries or browser implementations
- Issues caused by modified or unsupported firmware running on the ESP32

---

## Responsible Disclosure

We appreciate responsible disclosure and the efforts of security researchers and contributors who help keep ESPConnect safe for everyone.

Thank you for helping improve the security of this project.


---

# Nitro Tiki's ESP Studio - Security Extensions

## Scope
These additional requirements apply to the Nitro Tiki
ESP Studio fork and its custom functionality.

The original ESPConnect security policy remains applicable
to vulnerabilities in upstream ESPConnect code.

## Firmware Operations
- Require explicit confirmation for destructive operations.
- Require verified backups before flashing or erasing.
- Validate firmware sizes and flash addresses.
- Validate device and chip compatibility.
- Block cross-device full backup restoration by default.
- Never modify eFuses.
- Never bypass flash encryption or secure boot.
- Clearly report incomplete or failed verification.

## Firmware Backup Privacy
Firmware backups may contain:
- Wi-Fi credentials.
- Authentication tokens.
- Unique hardware identifiers.
- Factory provisioning data.
- Device-specific certificates and credentials.

During the MVP:
- Backups remain local to the user.
- No automatic cloud uploads are permitted.
- Never commit private firmware backups to GitHub.
- Never transmit firmware contents to analytics services.

## System and Audit Logging
- Logs must remain browser-local.
- No remote telemetry or cloud log synchronization.
- Exclude passwords, tokens and private credentials.
- Support local export and deletion.
- Target a maximum of 10,000 retained audit events.
- Target a default retention period of 90 days.
- Report failures to persist local audit records.

Browser-local logs are operational records and are not
tamper-proof compliance audit logs.

## Third-Party Firmware
- Verify official project sources.
- Clearly identify development and release status.
- Do not distribute binaries without permission.
- Do not claim unsupported hardware compatibility.
- Distinguish upstream release maturity from our own
  hardware testing status.

## Browser and Hosting Security
- Require HTTPS for production hardware access.
- Request explicit browser hardware permissions.
- Minimize external scripts and dependencies.
- Do not introduce unnecessary external services.
- Do not expose device credentials in URLs.
- Do not store private backups in public static hosting.

## Vulnerability Reporting
For vulnerabilities specific to Nitro Tiki's ESP Studio,
use the repository's private vulnerability reporting
feature when available.

A dedicated Nitro Tiki security contact will be
established before the public production release.

Do not publish sensitive firmware data, credentials
or exploitable vulnerability details in public issues.
