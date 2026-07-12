# Security and Safety Policy

Power-Managment-Board is a hardware and embedded firmware repository. Reports may involve conventional software security issues, but safety-impacting electrical behavior is equally important.

## Supported Versions

There is no formal release series yet. Report issues against the current `master` branch and include the exact commit SHA when possible.

## Reporting a Vulnerability or Safety Issue

Use GitHub Issues for non-sensitive reports. If the issue could create immediate physical risk, avoid publishing exploit-style details and contact the maintainer through verified GitHub profile channels first.

Please include:

- Affected file or board revision.
- Firmware commit or hex file, if relevant.
- Hardware setup and supply conditions.
- Steps to reproduce.
- Measurements, logs, screenshots, or photos when available.
- Expected impact on relay control, current sensing, temperature behavior, or power outputs.

## Known Security Boundaries

- The firmware serial protocol is local and unauthenticated.
- The repository does not currently document a secure remote-control layer.
- Safety depends on external system design, power source limits, fusing, wiring, enclosure, and validation.
- The design should be reviewed before use in robots, high-current systems, or unattended installations.
