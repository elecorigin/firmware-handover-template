# Embedded Firmware Handover & Bench Acceptance Template

A copy-pasteable Markdown template kit for structuring embedded firmware deliverables, locking firmware releases to exact PCB revisions, documenting reproducible builds, and recording verifiable bench pass/fail sign-offs.

Maintained by the engineering team at [ElecOrigin](https://elecorigin.com/).

## Why This Template Exists

When external or cross-team firmware handovers break down during EVT/DVT, the root cause is rarely code syntax. It is usually missing engineering artifacts:

- A binary or archive delivered without the exact PCB revision and pin map it was tested on
- A project that only compiles on one developer's laptop due to unlocked SDK or toolchain versions
- Informal claims like "sleep mode works" instead of measured bench results tied to written pass/fail criteria
- Unclear separation between custom client-owned source code and third-party or open-source libraries

This repository provides four lightweight Markdown templates designed to drop directly into a Git repository, DVT sign-off package, or milestone delivery folder.

## What Is Included

| File | Purpose |
| :--- | :--- |
| [`templates/01-release-manifest.md`](./templates/01-release-manifest.md) | Pairs firmware version, Git commit, and SHA-256 artifacts to exact PCB/schematic revisions, release archive structure, pin contracts, and errata |
| [`templates/02-reproducible-build-and-flash.md`](./templates/02-reproducible-build-and-flash.md) | Locks toolchain/SDK or container versions, clean-room build steps, SHA-256 verification, debugger wiring, and target flashing / UART self-test |
| [`templates/03-bench-acceptance-report.md`](./templates/03-bench-acceptance-report.md) | Structured bench test setup, pass/fail acceptance matrix (including OTA rollback, fault/watchdog, soak, and rebuild gates), raw log references, waivers, responsibility split, and sign-off |
| [`templates/04-ip-and-oss-license-manifest.md`](./templates/04-ip-and-oss-license-manifest.md) | Separates custom source code (transferred after full payment of project fees, per agreement) from third-party/OSS SPDX licenses and pre-existing libraries |

## How to Use It

1. Copy the `templates/` directory into your firmware repo under `docs/handover/` (or attach it to each EVT/DVT milestone release tag).
2. Fill out `01-release-manifest.md` and `02-reproducible-build-and-flash.md` before handing boards to a second engineer for clean-machine build verification.
3. Execute target-board checks on the stated PCB revision and log measured values directly in `03-bench-acceptance-report.md`.
4. Complete `04-ip-and-oss-license-manifest.md` prior to final milestone acceptance so legal and engineering teams have a clean BOM of software licenses.

## Full Sanitized Sample & Companion Engineering References

- **Full Sanitized Delivery Sample:** [Sample Firmware Delivery & Bench Acceptance Package](https://elecorigin.com/firmware-delivery-sample/)
- **Partner Vetting Checklist:** [Firmware Development Partner: 7 Checks to Vet](https://elecorigin.com/how-to-choose-an-embedded-firmware-development-partner/)
- **Project Scoping Guide:** [Firmware Project Brief Guide](https://elecorigin.com/firmware-project-brief/)
- **Companion GitHub Repo (Hardware Pre-Fab):** [elecorigin/hardware-design-review-checklist](https://github.com/elecorigin/hardware-design-review-checklist)

## Contributing

Issues and pull requests adding practical bench-acceptance checks (e.g., low-power current profiling, OTA rollback verification, safety interlocks, or Embedded Linux BSP handovers) are welcome.

## License

Released under the [MIT License](./LICENSE). Free to adapt for internal engineering teams and commercial embedded projects.
