# 04 — IP Boundary & Open-Source License Manifest (SBOM)

> Separate commissioned custom source code from third-party and open-source components at every milestone handover so engineering and legal teams can audit ownership cleanly. Replace all `[placeholder]` values before delivery.

## Release Identification

- **Project / Product Name:** `[project-name]`
- **Firmware Release Tag:** `[vX.Y.Z-hwRevX]`
- **Git Commit Hash:** `[40-char-git-commit-sha]`
- **Prepared By / Date:** `[@engineer]` · `[YYYY-MM-DD]`

## Custom Project Source Code

**Ownership Statement:** Client-owned custom application and driver source code transferred **after full payment of project fees**, per project agreement.

List all directories and artifacts commissioned specifically for this project:

| Path / Artifact | Description | Ownership Boundary |
| :--- | :--- | :--- |
| `firmware/src/app/` | Custom application state machine, control loops, and business logic | Client-owned custom source code (transferred after full payment of project fees, per project agreement) |
| `firmware/src/drivers_custom/` | Custom peripheral, sensor, actuator, and protocol wrappers | Client-owned custom source code (transferred after full payment of project fees, per project agreement) |
| `firmware/boards/[board]_[hw_rev]/` | Board-specific pinmux, Device Tree overlays, and hardware config | Client-owned custom configuration (transferred after full payment of project fees, per project agreement) |
| `build/Dockerfile`, `build/scripts/` | Project build automation, packaging, and checksum scripts | Client-owned project tooling (transferred after full payment of project fees, per project agreement) |
| `verification/` | Bench acceptance reports, raw power/timing captures, and self-test scripts | Client-owned verification records (transferred after full payment of project fees, per project agreement) |

## Third-Party / Open-Source Components

Upstream RTOS kernels, bootloaders, silicon vendor HALs, and third-party libraries remain governed by their respective SPDX licenses:

| Component | Version / Commit | License (SPDX) | Scope / Modification Notes | Upstream URL |
| :--- | :--- | :--- | :--- | :--- |
| `[e.g., Zephyr RTOS]` | `[vX.Y.Z / commit SHA]` | `[Apache-2.0]` | `[Unmodified upstream / board overlay only]` | `[https://github.com/zephyrproject-rtos/zephyr]` |
| `[e.g., MCUboot]` | `[vX.Y.Z / commit SHA]` | `[Apache-2.0]` | `[Unmodified bootloader; signed slot swap]` | `[https://github.com/mcu-tools/mcuboot]` |
| `[e.g., FreeRTOS Kernel]` | `[vX.Y.Z / commit SHA]` | `[MIT]` | `[Unmodified kernel]` | `[https://github.com/FreeRTOS/FreeRTOS-Kernel]` |
| `[e.g., Silicon Vendor HAL / SDK]` | `[vX.Y.Z]` | `[BSD-3-Clause]` | `[Vendor peripheral HAL; check redistribution terms]` | `[https://vendor-sdk-url]` |
| `[e.g., Crypto / Protocol Library]` | `[vX.Y.Z]` | `[MIT / Apache-2.0 / GPL-2.0-only]` | `[State whether static/dynamic linked and any patches]` | `[https://upstream-url]` |

## Pre-Existing / Reusable Libraries Notice

Declare any pre-existing internal helper modules, test harnesses, or vendor-supplied binary blobs included in the deliverable (leave explicitly marked `None` if no pre-existing modules are used):

- **Pre-Existing Internal Modules Included:** `[None — or list exact module path, scope, and license grant per project agreement]`
- **Vendor Binary Blobs / SoftDevices / Radio Firmware:** `[None — or list exact filename, version, checksum, and vendor license reference]`

## Legal & Release Hygiene Checklist

- [ ] Every third-party and open-source dependency linked into the final firmware binary is listed in the table above with an exact version or commit SHA.
- [ ] Any copyleft components (e.g., `GPL-2.0-only`, `LGPL-2.1-only`) and their source-disclosure or linking obligations have been explicitly flagged for client legal review.
- [ ] No third-party license headers or copyright notices were stripped from upstream files.
- [ ] No client confidential credentials, API keys, or production private signing keys are committed inside the handover repository.
