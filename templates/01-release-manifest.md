# 01 — Firmware Release Manifest & Hardware Pairing

> Reference structure aligned with the [ElecOrigin Sample Firmware Delivery & Bench Acceptance Package](https://elecorigin.com/firmware-delivery-sample/). Replace all `[placeholder]` fields before tagging a milestone release.

## Release Metadata

| Field | Value |
| :--- | :--- |
| **Project / Product Name** | `[project-name]` |
| **Milestone / Stage** | `[EVT / DVT / PVT / Pilot]` |
| **Firmware Version / Git Tag** | `[vX.Y.Z-hwRevX]` |
| **Git Commit Hash** | `[40-char-git-commit-sha]` |
| **Target PCB Revision** | `[PCB Rev X]` |
| **Schematic Revision** | `[SCH Rev X]` |
| **Paired BOM Revision** | `[BOM Rev X]` |
| **Target MCU / SoC** | `[e.g., Nordic nRF52833 / STM32U5 / i.MX8M]` |
| **RTOS & SDK Version** | `[e.g., Zephyr RTOS vX.Y.Z / FreeRTOS vX.Y.Z / pinned manifest commit]` |
| **Build Artifact Filename(s)** | `[<app>_signed.hex, <app>_dfu.zip]` |
| **Build Artifact SHA-256 Checksum** | `[sha256-digest-matching-SHA256SUMS.txt]` |
| **Release Date & Prepared By** | `[YYYY-MM-DD]` · `[@engineer]` |

## Standard Release Archive Structure

Confirm that the handover package matches the repository layout and includes checksum-verified artifacts:

```text
[project]-fw-[version]-[hw_rev]/
├── 01-release-manifest.md              # Paired PCB/BOM rev, Git tag, SHA-256 verification
├── 04-ip-and-oss-license-manifest.md   # Client-owned custom source vs. OSS SPDX SBOM
├── firmware/
│   ├── [west.yml / sdk.lock]           # Pinned RTOS / SDK manifest (exact commit SHAs)
│   ├── CMakeLists.txt                  # Deterministic release build definition
│   ├── [prj.conf / config.h]           # Production config (sleep, OTA, watchdog)
│   ├── boards/[board]_[hw_rev]/        # Pinmux / Device Tree overlay & power-rail bindings
│   └── src/
│       ├── app/                        # Custom application state machine & control loop
│       └── drivers_custom/             # Custom sensor, actuator & comms wrappers
├── build/
│   ├── Dockerfile                      # Locked compiler & SDK container (or toolchain lockfile)
│   ├── scripts/build_release.sh        # Clean-room build + SHA-256 generation script
│   └── artifacts/
│       ├── [app]_signed.[hex|bin]      # Factory flashing image
│       ├── [app]_dfu.[zip|bin]         # Signed OTA package (if in scope)
│       └── SHA256SUMS.txt              # Verified artifact checksums
└── verification/
    ├── 03-bench-acceptance-report.md   # Target board serials, instruments, pass/fail matrix
    ├── power_and_timing_logs/          # Raw CSV / oscilloscope captures paired to PCB rev
    └── 02-reproducible-build-and-flash.md
```

## Hardware–Firmware Interface Contract

Verify every item below against the stated **Schematic Revision** and **PCB Revision** before releasing the tag:

- [ ] **Pin Map & Overlay Locked:** All GPIO, ADC, PWM, interrupt, and power-enable pins match `[boards/<board>_<hw_rev>/]` and `[pinmap-table-doc-ref]`.
- [ ] **Bus Configuration Verified:** I2C addresses, SPI modes/frequencies/CS polarity, UART baud rates/flow control, and CAN/USB parameters match the target hardware and pull-up/termination population.
- [ ] **Boot & Strap Pin States Confirmed:** Boot mode pins, reset supervisors, external crystal/clock sources, and power-rail sequencing delays match firmware init order.
- [ ] **Hardware Revision Identification:** Document how firmware detects or enforces board revision compatibility (`[resistor divider ADC / GPIO strap pins / EEPROM / compile-time board target]`).
- [ ] **Board Rework Dependencies Documented:** Any ECOs or blue-wire reworks required on `[PCB Rev X]` for this firmware to operate are listed below.

| Interface / Bus | Target Pins / Net Names | Config (Freq / Addr / Polarity) | Hardware Dependency / Notes |
| :--- | :--- | :--- | :--- |
| `[e.g., I2C0]` | `[SDA=P0.xx, SCL=P0.xx]` | `[400 kHz, addr 0xXX]` | `[Pull-ups on VREG_3V3; gated by EN_SENS]` |
| `[e.g., SPI1]` | `[SCK/MOSI/MISO/CS]` | `[Mode 0, X MHz]` | `[Level shifter / power-on settle X ms]` |
| `[e.g., UART0]` | `[TX/RX]` | `[115200 8N1]` | `[Console / self-test port]` |
| `[e.g., HW Rev ID]` | `[ADC_REV / GPIO_ID0..1]` | `[Threshold table ref]` | `[Expected reading for PCB Rev X]` |

## Known Limitations & Errata

Document all known hardware errata, software limitations, deferred items, and required workarounds for `[vX.Y.Z-hwRevX]`:

| ID | Category (`HW` / `FW` / `Tooling`) | Description & Impact | Workaround / Target Fix Revision |
| :--- | :--- | :--- | :--- |
| `[ERR-01]` | `[HW / FW]` | `[Describe symptom, affected board rev, and reproduction conditions]` | `[Workaround or target rev]` |
| `[ERR-02]` | `[HW / FW]` | `[Describe any unverified optional feature or deferred milestone item]` | `[Planned scope / milestone]` |
