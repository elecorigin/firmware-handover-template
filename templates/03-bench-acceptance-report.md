# 03 — Bench Acceptance Report

> Record actual measured bench results tied to specific board serial numbers, PCB revision, and written pass/fail thresholds. Replace all `[placeholder]` entries with observed hardware data.

## Test Setup & Equipment

| Parameter | Details |
| :--- | :--- |
| **Project / Milestone** | `[project-name]` · `[EVT / DVT / PVT]` |
| **Firmware Version & Git Tag** | `[vX.Y.Z-hwRevX]` (`[commit-sha]`) |
| **Target PCB & BOM Revision** | `[PCB Rev X]` / `[BOM Rev X]` |
| **Units Tested (Board Serials)** | `[SN-001, SN-002, SN-003]` |
| **Bench Power Supply / Battery Sim** | `[Model, voltage setting, current limit]` |
| **Power Profiler / Multimeter** | `[e.g., Nordic PPK2 / Joulescope / Keysight DMM, cal date]` |
| **Oscilloscope / Logic Analyzer** | `[Model, bandwidth, probe setup]` |
| **Load / Actuator / RF Test Fixture** | `[Fixture ID or representative connected system]` |
| **Test Environment & Date** | `[Ambient temp °C]` · `[YYYY-MM-DD]` · `[@tester]` |

## Pass/Fail Acceptance Matrix

Populate measured numbers directly from target-board logs and link each row to its raw capture or CSV under `verification/power_and_timing_logs/`:

| Test ID | Functional / Performance Check | Operating State | Pass Criteria | Measured Result | Log / Capture Ref | Pass/Fail |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-01` | **Cold Boot & Peripheral Enumeration** | Power-on from `0 V` rail at nominal supply | Boot completes within `[X ms]`; all `[N]` peripherals probe with 0 bus errors | `[Measured boot time & probe status]` | `[logs/tc01_boot.txt]` | `[PASS / FAIL]` |
| `TC-02` | **Deep-Sleep / Standby Current** | Target sleep state with peripherals gated, debug probe disconnected | Average standby current `<= [X µA]` over `[Y min]` window | `[Measured µA avg / peak]` | `[logs/tc02_sleep.csv]` | `[PASS / FAIL]` |
| `TC-03` | **Communication Interface Stability** | Active `[BLE / Wi-Fi / UART / CAN / USB]` transfer at agreed rate | `[X]` packets / `[Y]` cycles with `<= [Z%]` loss and clean reconnect | `[Measured throughput / reconnect]` | `[logs/tc03_comms.log]` | `[PASS / FAIL]` |
| `TC-04` | **Fault, Stall & Watchdog Protection** | Injected `[sensor fault / actuator stall / task lockup / brown-out]` | Safe output disable within `[X ms]`; fault logged and recoverable | `[Measured cutoff ms & fault code]` | `[logs/tc04_fault_scope.png]` | `[PASS / FAIL]` |
| `TC-05` | **Power-Cut Recovery & Signed OTA Rollback** *(if in scope)* | Mid-write / mid-OTA supply cut across `[N]` trials | Clean revert to confirmed boot slot; `0` bricked units; NVM intact | `[Measured trials passed]` | `[logs/tc05_ota_powercut.txt]` | `[PASS / FAIL / N/A]` |
| `TC-06` | **Flash / RAM Headroom & Stress Soak** | Extended soak (`[X hours]`) under worst-case radio + peripheral load | Free Flash `>= [X%]`, free RAM `>= [Y%]`, `0` stack overflows or unplanned resets | `[Measured headroom & soak duration]` | `[logs/tc06_soak_stats.csv]` | `[PASS / FAIL]` |
| `TC-07` | **Clean-Room Rebuild & Checksum Check** | Fresh container / clean workstation executing `build_release.sh` | Clean build succeeds; output matches `SHA256SUMS.txt` | `[Verified by @engineer / CI ID]` | `[logs/tc07_ci_build.txt]` | `[PASS / FAIL]` |

*(Add application-specific functional, calibration, or accuracy test rows below as defined in the project specification.)*

## Intentional Waivers & Open Items

Any failed, deferred, or out-of-scope check must be explicitly recorded with the exact board revision so downstream teams know what was and was not verified:

| Waiver ID | Test ID | Affected Board Rev | Technical Rationale / Risk | Mitigation / Next Revision Plan | Approved By |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `[W-01]` | `[TC-XX]` | `[PCB Rev X]` | `[Reason check was waived or deferred]` | `[Target milestone or hardware spin]` | `[Name / Date]` |

## Responsibility Split & Engineering Sign-Off

Confirm milestone handover boundaries (per project agreement):
- **Delivered by Engineering Team:** Tagged custom source code, pinned build/flashing instructions, OSS license manifest, and recorded bench verification logs for the agreed scope.
- **Client / Downstream Ownership:** Hosting production repository, rotating production signing keys, formal regulatory submissions, QMS documentation, and factory production sign-off.

| Role | Name | Verification Scope | Signature / Handle | Date |
| :--- | :--- | :--- | :--- | :--- |
| **Firmware Lead** | `[Name]` | Build reproducibility, code tag & bench test execution | `[@handle]` | `[YYYY-MM-DD]` |
| **Hardware / System Reviewer** | `[Name]` | Board revision pairing & electrical/timing captures | `[@handle]` | `[YYYY-MM-DD]` |
| **Client Acceptance Sign-Off** | `[Name]` | Milestone acceptance & waiver acknowledgement | `[@handle]` | `[YYYY-MM-DD]` |
