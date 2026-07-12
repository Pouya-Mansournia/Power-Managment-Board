# Contributing

Thanks for helping improve Power-Managment-Board. This repository contains hardware design files, mechanical exports, and embedded firmware, so changes should include enough context for another engineer to review them safely.

## Development Setup

Use the toolchain that matches the file type you are changing:

| Area | Suggested tool |
|---|---|
| PCB and schematic | Altium Designer |
| Firmware | CodeVisionAVR / CodeWizardAVR-compatible environment |
| Mechanical files | STEP or SolidWorks-compatible CAD tool |
| Proteus reference project | Proteus |

## Contribution Guidelines

- Keep schematic, PCB, and firmware changes in separate commits when practical.
- Explain the hardware revision and tool version used.
- Include exported screenshots, PDFs, or generated reports for visual PCB/schematic changes.
- For firmware changes, describe the command, ADC, relay, or UART behavior affected.
- Do not commit private tool paths, credentials, or machine-specific configuration unless the file is already an intentional project artifact.
- Mark unvalidated hardware assumptions clearly.

## Pull Request Checklist

- [ ] The changed source files are identified in the pull request.
- [ ] Generated artifacts are included only when they are useful for review or release.
- [ ] Hardware changes include schematic or PCB review evidence.
- [ ] Firmware changes include build or smoke-test notes.
- [ ] Documentation has been updated when behavior or setup changed.
- [ ] Safety-impacting changes call out load, thermal, relay, or connector considerations.

## Reporting Issues

Open a GitHub Issue with:

- The file or design revision involved.
- The observed problem.
- Expected behavior.
- Tool versions, if relevant.
- Screenshots, logs, or measurements when available.
