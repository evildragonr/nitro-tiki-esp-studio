# AIPI Lite Hardware Baseline

## Test Date
December 10, 2026

## Environment
- macOS
- Google Chrome
- ESPConnect v1.1.25
- Local Vite development server
- Native USB connection
- Connection baud: 921600

## Hardware
- ESP32-S3 QFN56
- Chip revision: v0.2
- Dual-core 240 MHz
- Flash: 16 MiB
- PSRAM: 8 MiB
- Flash ID: 0x184046
- Flash encryption: disabled
- Secure Boot: disabled
- JTAG protection: enabled
- USB protection: enabled

## Successful Tests
- Chrome Web Serial connection
- Device detection
- Chip identification
- Flash capacity detection
- PSRAM detection
- Security inspection
- Partition table inspection
- Used flash backup
- Complete flash backup
- Local SHA-256 checksum verification

## Factory Partition Layout
| Partition | Offset | Size |
|---|---|---|
| Bootloader | 0x0 | 32 KiB |
| Partition Table | 0x8000 | 4 KiB |
| NVS | 0x9000 | 16 KiB |
| OTA Data | 0xD000 | 8 KiB |
| PHY Init | 0xF000 | 4 KiB |
| Model SPIFFS | 0x10000 | 960 KiB |
| OTA 0 | 0x100000 | 6 MiB |
| OTA 1 | 0x700000 | 6 MiB |
| Unallocated | 0xD00000 | 3 MiB |

## Backup Results
- Default flash backup: 13,631,488 bytes
- Full flash backup: 16,777,216 bytes
- Full backup start address: 0x0
- Full backup length: 0x1000000
- Backup stored outside Git repository
- SHA-256 checksum verification: PASS

## MVP Improvements Identified
- Dedicated full flash backup button
- Automatically detect full flash capacity
- Distinguish full and used flash backups
- Generate SHA-256 checksums
- Include device-specific backup metadata
- Improve backup filenames
- Add guided restoration workflow
- Record operations in local audit log

## Remaining Tests
- Independent full flash read comparison
- Custom firmware installation
- Full factory firmware restoration
- Post-restore factory functionality
- Boot logo customization
- Wi-Fi provisioning

## Conclusion
The existing ESPConnect flash-reading engine works
with the tested AIPI Lite on macOS and Chrome.

Reuse existing upstream functionality rather than
rewriting the device communication engine.

No destructive hardware operations were performed.
Successful restoration has not yet been demonstrated.
