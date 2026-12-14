# 02 — Reproducible Build & Target Flashing Guide

> A handover is only verifiable when a second engineer can clone the repository on a clean machine, reproduce the exact binary, verify checksums, and flash target hardware independently. Replace all `[placeholder]` values before delivery.

## Toolchain & Environment Lock

Pin every compiler, SDK, build tool, and container image digest so host OS differences cannot break or alter builds:

| Component | Locked Version / Digest | Source / Notes |
| :--- | :--- | :--- |
| **Container Image (Recommended)** | `[registry/image:tag@sha256:...]` | `[Built from build/Dockerfile]` |
| **Compiler Toolchain** | `[e.g., arm-none-eabi-gcc X.Y.Z / Zephyr SDK X.Y.Z]` | `[Exact release archive or package version]` |
| **RTOS / SDK Manifest** | `[e.g., west.yml / submodule commit SHA]` | `[Pinned commit hashes; no floating main branches]` |
| **Build System** | `[e.g., CMake X.Y.Z, Ninja X.Y.Z, Python X.Y.Z]` | `[Exact versions verified in clean build]` |
| **Signing / Packaging Tool** | `[e.g., imgtool X.Y.Z / nrfutil X.Y.Z]` | `[Development key only in repo; client holds production key]` |
| **Host OS Tested** | `[e.g., Ubuntu 22.04 LTS / Windows 11 + Docker Desktop]` | `[Clean workstation test date: YYYY-MM-DD]` |

> **Signing Key Hygiene:** Never commit production private signing keys to Git. Use a clearly labeled development key for clean-room verification, and rotate to client-controlled production keys before pilot/mass production.

## Clean Build Steps

```bash
# 1. Check out the exact hardware-paired release tag
git clone [repo-url]
cd [repo-dir]
git checkout [git-tag]        # e.g. fw-vX.Y.Z-hwRevX
git status --short            # Must return empty (clean working tree)

# 2. Build inside the locked container (or pinned toolchain environment)
docker build -t [project]-fw-env:[sdk-ver] -f build/Dockerfile .
docker run --rm -v "$PWD":/workspace -w /workspace [project]-fw-env:[sdk-ver] \
  ./build/scripts/build_release.sh --board [board-rev] --sign-key [dev-or-prod-key.pem]

# 3. Verify generated build artifacts
ls -lh build/artifacts/
```

*(If building natively without Docker, list the exact dependency installation and environment export commands here.)*

## Binary Verification

Confirm that the clean-room rebuild matches the release manifest checksums:

```bash
# Compare generated binaries against the signed-off handover checksums
sha256sum -c build/artifacts/SHA256SUMS.txt
```

- [ ] Clean build completed with zero errors and no untracked local patches.
- [ ] Rebuilt artifact SHA-256 hashes match `build/artifacts/SHA256SUMS.txt` (or expected deterministic-build variance is explicitly documented, e.g., embedded build timestamps disabled).
- [ ] Verified on a clean machine / CI runner outside the primary developer's workstation (`[CI run URL or verifier name + date]`).

## Target Flashing & Debug Setup

### Programmer & Interface Wiring

| Field | Specification |
| :--- | :--- |
| **Debug Probe / Programmer** | `[e.g., SEGGER J-Link / ST-LINK V3 / CMSIS-DAP]` |
| **Host Flashing Utility & Version** | `[e.g., nrfjprog vX.Y.Z / STM32CubeProgrammer vX.Y.Z / OpenOCD vX.Y.Z]` |
| **Target Debug Connector** | `[e.g., J3 — 10-pin 1.27 mm Cortex SWD header / Tag-Connect TC2030]` |
| **Target Power During Flash** | `[e.g., Bench PSU at 3.3 V, 200 mA current limit — do not power from probe]` |
| **UART Console Port** | `[e.g., TP12 (TX), TP13 (RX), TP14 (GND) — 115200 8N1, 3.3 V logic]` |

### Erase, Program, Verify & Readback Commands

```bash
# Replace with exact commands for your target MCU and programmer
# 1. Full chip erase (note any protected/OTP/UICR regions before erasing)
[flash-tool] --erase-command [options]

# 2. Program and verify the signed release image
[flash-tool] --program build/artifacts/[app]_signed.[hex|bin] --verify --reset

# 3. Optional: read back memory region or verify version over UART self-test
[flash-tool] --readback [readback.hex]
python3 verification/run_uart_selftest.py --port [serial-port] --expect-fw [vX.Y.Z]
```

### Expected First-Boot UART Output

Paste the exact expected boot banner and self-test pass lines (sanitized of any confidential tokens):

```text
[00:00:00.010] *** Booting [RTOS/Bootloader] [version] ***
[00:00:00.045] [APP] Product=[project-name] FW=[vX.Y.Z] HW=[hwRevX]
[00:00:00.120] [INIT] Power rails OK | Peripherals probed: [list]
[00:00:00.250] [SELFTEST] PASS (0 errors)
```
