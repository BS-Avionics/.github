# BS-Avionics

**Compact telemetry gateways, GPS flight loggers, and smart RC avionics for fixed-wing aircraft — engineered in Austria.**

[![Web Flasher & Docs](https://img.shields.io/badge/Web_Flasher_%26_Docs-bs--avionics.github.io-38bdf8?style=for-the-badge)](https://bs-avionics.github.io)

---

## Quick Links

- **USB Web Flasher & Phone OTA Downloads:** [bs-avionics.github.io](https://bs-avionics.github.io/#flasher)
- **HW v1.0 Pinout & Wiring Guide:** [bs-avionics.github.io/#wiring](https://bs-avionics.github.io/#wiring)
- **Setup & Beta-Tester Guide:** [bs-avionics.github.io/#guide](https://bs-avionics.github.io/#guide)

---

## Current Project: BS Logger (`HW v1.0`)

A compact **45 × 20 mm** ESP32-S3 flight logger and universal telemetry gateway designed for fixed-wing RC models.

- **RC Protocols:** ExpressLRS / CRSF (`420k` full-duplex with native EdgeTX `Other Devices` configuration) & Jeti EX Bus (`125k` 1-wire half-duplex)
- **Navigation:** Auto-baud UBX/NMEA GPS with optional **Dual-GPS Diversity** failover
- **ESC & Sensor Gateway:** Hobbywing V4/V5, YGE, BLHeli32/AM32, RadioMaster ERS / ESCape32 (CRSF bridge), and SM-Modellbau UniSens-E (S.Port with native hardware inversion — no inverter cable needed)
- **Onboard Logging & Offline WebUI:** Compact `.bsl` binary flight logging, per-airframe logbook, interactive speed/altitude chart, CSV & Google Earth 3D KML export, JSON backup/restore, and wireless **Web-OTA** updates right from your phone
- **Flight Safety First:** Wi-Fi boots strictly OFF, auto-disables on arming, and includes hardware watchdog & stale-telemetry protection

---

## Public vs. Private Repositories

| Repository | Visibility | Contents |
| :--- | :---: | :--- |
| **[`bs-avionics.github.io`](https://github.com/BS-Avionics/bs-avionics.github.io)** | Public | 1-click ESP Web Tools USB Flasher, OTA `.bin` releases, wiring diagrams & setup docs |
| `bs-logger-firmware` | Private | Core ESP32-S3 firmware & automated release pipeline |
| `bs-logger-hardware` | Private | PCB schematics, layouts & manufacturing files |

All compiled firmware releases (`*_ota.bin` and merged `*_usb_factory.bin`) are published automatically to **[bs-avionics.github.io](https://bs-avionics.github.io)** with SHA-256 checksums.

---

## Roadmap

- **BS Logger `HW v1.0`** — Closed club beta testing (ExpressLRS/CRSF, Dual-GPS, ESC telemetry, Jeti EX Bus)
- **BS Logger Pro** — Full single-chip integration with onboard barometer, expanded sensor inputs, and microSD logging
- **TBD...**

---

*Built with care for fixed-wing pilots in Upper Austria.*