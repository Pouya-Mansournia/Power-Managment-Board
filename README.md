# Power-Managment-Board

Robotics power-management PCB with ATmega8 firmware for switched power rails, current sensing, temperature monitoring, and board-level CAD assets.

![Power management schematic preview](PowerManagment_V1.01-1.jpg)

> Note: the repository name currently uses `Managment`. The README preserves the repository name while using `management` in prose.

## What This Project Does

Power-Managment-Board is a hardware design repository for a robot power distribution and monitoring board. It combines Altium PCB design files, schematic exports, mechanical 3D assets, Proteus project files, and AVR firmware for an ATmega8-based controller.

The board is intended to sit between a robot power source and downstream robot subsystems. The available design artifacts show:

- Labeled power sections for robot supply rails including 5 V, 12 V, and 15 V outputs.
- Relay-driven switching for selected rails.
- ACS712 current-sensing circuits for motor or load monitoring.
- LM35 temperature sensing.
- USART communication between the ATmega8 firmware and an external controller.
- Status LEDs and buzzer feedback.
- STEP and SolidWorks mechanical exports for enclosure or robot integration work.

This repository is useful when a robotics team needs a starting point for a custom power-management board instead of rebuilding the schematic, PCB, mechanical model, and embedded control logic from scratch.

## Who It Is For

| Audience | How this repository helps |
|---|---|
| Robotics engineers | Review and adapt an existing robot power-distribution PCB. |
| Embedded developers | Inspect or extend ATmega8 firmware for relay control, telemetry, and safety feedback. |
| Electrical engineers | Open the Altium project, schematic, and PCB documents for board-level design work. |
| Mechanical designers | Use STEP and SolidWorks files to evaluate fit and mounting constraints. |
| Students and contributors | Learn from a compact mixed hardware/firmware robotics board repository. |

## Repository Status

| Area | Status |
|---|---|
| Altium PCB project | Implemented: `PowerManagment_V2.PrjPcb`, `PowerManagment_V2.SchDoc`, `PowerManagment_V2.PcbDoc` |
| Earlier schematic set | Present: `FT232BL_PWM.SchDoc`, `PowerManagment_V1.01.PDF`, preview assets |
| Firmware | Implemented: CodeVisionAVR C project for ATmega8 |
| Mechanical exports | Present: `.step` and `.SLDPRT` files |
| Automated tests | Not yet documented |
| Fabrication package | Not yet documented; Gerber/NC drill exports are not present as standalone release files |
| License | Not yet present |

## Architecture

The repository is organized around a hardware board, the embedded controller firmware that manages it, and exported assets for review and integration.

```mermaid
flowchart TD
    PowerSource[Robot power source] --> Protection[Input protection and switching]
    Protection --> Regulators[Power conversion sections]
    Regulators --> Rails[5 V, 12 V, and 15 V rail outputs]
    Rails --> Loads[Robot subsystems]

    Loads --> CurrentSensors[ACS712 current sensing]
    Temperature[LM35 temperature sensor] --> MCU[ATmega8 firmware]
    CurrentSensors --> MCU
    MCU --> Relays[Relay control outputs]
    MCU --> Indicators[LEDs and buzzer]
    Host[External controller over USART] <--> MCU
    Relays --> Rails
```

The schematic preview and firmware show the ATmega8 reading current and temperature inputs, responding to serial commands, switching relay outputs, and driving local status indicators.

```mermaid
sequenceDiagram
    actor Host as External controller
    participant UART as USART 115200
    participant MCU as ATmega8 firmware
    participant ADC as ADC inputs
    participant Outputs as Relays, LEDs, buzzer

    Host->>UART: Send command
    UART->>MCU: Buffer received byte
    MCU->>ADC: Read current and temperature channels
    ADC-->>MCU: Return sampled values
    MCU->>Outputs: Update relay or buzzer state
    MCU-->>UART: Return telemetry for U command
    UART-->>Host: $current2,current1,temp
```

For a deeper component-level walkthrough, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Core Components

| Component | Responsibility | Inputs | Outputs | Source |
|---|---|---|---|---|
| Altium V2 project | Main PCB design container for the current board revision in this repository | Schematic and PCB documents | Editable Altium board project | `PowerManagment_V2.PrjPcb` |
| V2 schematic | Electrical design for the board revision | Power inputs, sensing circuits, MCU connections | Schematic source for review and PCB synchronization | `PowerManagment_V2.SchDoc` |
| V2 PCB layout | Board layout for the power-management hardware | Altium project and schematic netlist | PCB layout source | `PowerManagment_V2.PcbDoc` |
| Firmware project | ATmega8 application for relay control and telemetry | USART commands, ADC channels | Relay, LED, buzzer, serial telemetry actions | `Vrsion 3 - Code/` |
| Mechanical exports | 3D integration data for mechanical review | PCB assembly geometry | STEP and SolidWorks models | `PowerManagment_V1.2.step`, `PowerManagment_V1.2.SLDPRT` |
| Review assets | Human-readable preview and schematic materials | Exported design snapshots | Image and PDF references | `PowerManagment_V1.01-1.jpg`, `PowerManagment_V1.01.PDF` |

## Features

### Implemented

- **Robot rail distribution.** The schematic assets include labeled output sections for robot power rails including 5 V, 12 V, and 15 V.
- **Firmware-controlled switching.** The ATmega8 firmware exposes commands for enabling and disabling the 5 V and 12 V relay outputs.
- **Current telemetry path.** ACS712-based current sensing is wired into ADC channels that the firmware samples and reports.
- **Temperature monitoring.** An LM35 input is sampled by firmware and used for buzzer behavior around a 45-degree threshold in the current code.
- **Serial command interface.** USART is configured as asynchronous 8N1 at 115200 baud.
- **Local feedback.** Status LEDs and a buzzer are controlled from the MCU firmware.
- **Design review artifacts.** The repository includes PCB, schematic, PDF, image, and 3D model files.

### Planned or Not Yet Documented

- Fabrication-ready Gerber, drill, pick-and-place, and BOM release package.
- Board bring-up procedure with measurement checkpoints.
- Firmware build instructions that identify the exact CodeVisionAVR and programmer setup.
- Electrical validation results for current range, thermal behavior, and rail regulation.
- Safety limits, fuse ratings, connector pinouts, and load-current ratings in a dedicated hardware specification.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| PCB design | Altium Designer project files | Schematic capture and PCB layout |
| Circuit simulation / legacy project | Proteus project files | Earlier simulation or design reference |
| Firmware target | ATmega8 AVR microcontroller | Relay control, ADC telemetry, UART communication |
| Firmware language | C generated/maintained with CodeWizardAVR / CodeVisionAVR | Embedded application source |
| Mechanical CAD | STEP, SolidWorks part | Mechanical integration and enclosure planning |
| Documentation assets | PDF, JPG, HTML reports | Human-readable design review |

## Quick Start

### Prerequisites

Install the tools for the part of the project you want to inspect:

| Task | Required tool |
|---|---|
| Open PCB and schematic design | Altium Designer |
| Review exported schematic | PDF reader or image viewer |
| Open firmware project | CodeVisionAVR / CodeWizardAVR-compatible environment |
| Inspect 3D model | CAD tool that supports STEP or SolidWorks files |
| Open Proteus project | Proteus, if using `PWM-V2.pdsprj` |

### Clone

```bash
git clone https://github.com/Pouya-Mansournia/Power-Managment-Board.git
cd Power-Managment-Board
```

### Review the Hardware Design

1. Open `PowerManagment_V2.PrjPcb` in Altium Designer.
2. Confirm the project includes `PowerManagment_V2.SchDoc` and `PowerManagment_V2.PcbDoc`.
3. Use `PowerManagment_V1.01.PDF` and `PowerManagment_V1.01-1.jpg` for quick visual review when Altium is unavailable.
4. Open `PowerManagment_V1.2.step` in a CAD viewer for mechanical fit checks.

### Review the Firmware

1. Open `Vrsion 3 - Code/V3Cand.cproj` or `Vrsion 3 - Code/V3Cand.prj` in the CodeVisionAVR toolchain.
2. Inspect `Vrsion 3 - Code/V3Cand.c`.
3. Verify the target is ATmega8 and the clock is 14.745600 MHz before rebuilding or flashing.

The repository includes generated firmware outputs such as `V3Cand.hex`, but the exact programmer and flashing workflow is not yet documented.

## Firmware Interface

The firmware reads one-character commands from USART and performs simple control or telemetry actions.

| Command | Behavior in `V3Cand.c` |
|---|---|
| `U` | Print telemetry as `$C2,C1,Lm` followed by newline and carriage return |
| `A` | Set the 5 V relay output high |
| `B` | Set the 5 V relay output low |
| `C` | Set the 12 V relay output high |
| `D` | Set the 12 V relay output low |
| `Z` | Turn the buzzer output off |
| `M` | Turn the buzzer output on |

Serial parameters in the firmware are 115200 baud, 8 data bits, 1 stop bit, no parity.

## Configuration

This repository does not use environment variables or runtime configuration files. Hardware and firmware configuration are embedded in the design files and source code.

| Configuration | Value verified in repository | Source |
|---|---|---|
| MCU | ATmega8 | `Vrsion 3 - Code/V3Cand.c`, `Vrsion 3 - Code/V3Cand.cproj` |
| Clock | 14.745600 MHz | `Vrsion 3 - Code/V3Cand.c` |
| UART | 115200 baud, 8N1 | `Vrsion 3 - Code/V3Cand.c` |
| ADC reference | AVCC | `Vrsion 3 - Code/V3Cand.c` |
| ADC channels | ADC5, ADC4, ADC2 | `Vrsion 3 - Code/V3Cand.c` |

## Folder Structure

```text
Power-Managment-Board/
|-- README.md                         # Project overview and start point
|-- PowerManagment_V2.PrjPcb           # Main Altium PCB project
|-- PowerManagment_V2.SchDoc           # Main schematic source
|-- PowerManagment_V2.PcbDoc           # Main PCB layout source
|-- PowerManagment_V1.01.PDF           # Exported schematic/reference PDF
|-- PowerManagment_V1.01-1.jpg         # Schematic preview image
|-- PowerManagment_V1.2.step           # STEP mechanical export
|-- PowerManagment_V1.2.SLDPRT         # SolidWorks part file
|-- PWM-V2.pdsprj                      # Proteus project reference
|-- FT232BL_PWM.SchDoc                 # Earlier FT232BL/PWM schematic source
|-- Vrsion 3 - Code/                   # AVR firmware project and generated outputs
|   |-- V3Cand.c                       # ATmega8 firmware source
|   |-- V3Cand.cproj                   # CodeVisionAVR project metadata
|   |-- V3Cand.prj                     # CodeVisionAVR project file
|   `-- Debug/                         # Generated build artifacts
|-- __Previews/                        # Altium preview files
`-- docs/
    `-- ARCHITECTURE.md                # Detailed hardware/firmware architecture notes
```

## Use Cases

| Use Case | Input | Output | Relevant Files |
|---|---|---|---|
| Adapt the PCB for another robot | Altium project and schematic | Modified board design | `PowerManagment_V2.PrjPcb`, `PowerManagment_V2.SchDoc`, `PowerManagment_V2.PcbDoc` |
| Integrate board geometry into a robot assembly | STEP or SolidWorks model | Mechanical fit review | `PowerManagment_V1.2.step`, `PowerManagment_V1.2.SLDPRT` |
| Extend relay-control firmware | Serial command requirements | Updated AVR firmware | `Vrsion 3 - Code/V3Cand.c` |
| Review power and sensing topology without Altium | PDF or image export | Visual understanding of schematic blocks | `PowerManagment_V1.01.PDF`, `PowerManagment_V1.01-1.jpg` |

## Testing and Quality

Automated tests are not currently present. Before using the design in a robot, validate at least the following:

- Altium compile and electrical rules check.
- PCB design rule check.
- BOM and footprint availability.
- Firmware rebuild from source.
- UART command behavior on hardware or simulator.
- Rail voltage, current-sensor calibration, thermal behavior, and relay switching under expected load.
- Isolation, fusing, connector ratings, and emergency-stop behavior for the target robot.

## Deployment and Manufacturing

This repository should be treated as a design-source repository, not a complete fabrication release.

The Altium project contains output job categories for fabrication, assembly, validation, and STEP export, but standalone Gerber, NC drill, pick-and-place, BOM, and assembly drawing outputs are not included as a verified release package. Generate and review those outputs from Altium before ordering boards.

## Security and Safety

This is a power electronics hardware repository. Safety depends on component ratings, layout, fusing, wiring, enclosure design, firmware behavior, and real-world validation.

- Do not connect the board to high-current systems without reviewing the schematic, PCB layout, connector ratings, and load requirements.
- Treat the firmware serial interface as unauthenticated local control.
- Do not expose relay-control commands to untrusted systems without an external authorization layer.
- See [SECURITY.md](SECURITY.md) for vulnerability and safety reporting guidance.

## Limitations

- No license file is currently present. Add a license before treating the repository as reusable open-source software.
- The exact fabrication and assembly release package is not included.
- The firmware build and flashing workflow is not fully documented.
- Current, thermal, and reliability validation results are not included.
- The repository includes generated build artifacts and legacy preview files, so contributors should be careful when separating source files from generated outputs.
- The board's production readiness requires electrical and mechanical validation for the target robot.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the working roadmap.

| Status | Item |
|---|---|
| Completed | Altium PCB project, schematic, PCB document, firmware source, mechanical exports |
| In progress | Documentation cleanup and repository presentation |
| Planned | Fabrication package, BOM, bring-up guide, firmware build guide, validation checklist |

## Contributing

Contributions are welcome when they are grounded in the actual hardware and firmware files. Start with [CONTRIBUTING.md](CONTRIBUTING.md), then open an issue or pull request with:

- The design revision or firmware file being changed.
- Tool versions used.
- Screenshots or exports for schematic/PCB changes when possible.
- Test or validation evidence for electrical or firmware behavior.

## Community and Support

Use GitHub Issues for questions, bug reports, documentation improvements, and hardware review notes. GitHub Discussions are not currently documented for this repository.

## License

No license file is currently present. Add a license before treating the repository as reusable open-source software.

## Maintainer

Maintained by [Pouya Mansournia](https://github.com/Pouya-Mansournia).
