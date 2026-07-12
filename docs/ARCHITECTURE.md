# Architecture

This document describes the architecture that can be verified from the repository files. It avoids lab-performance claims because bring-up reports, calibrated measurements, and release fabrication outputs are not currently included.

## System Overview

Power-Managment-Board combines four artifact groups:

| Group | Purpose | Files |
|---|---|---|
| Electrical design | Schematic and PCB source for the board | `PowerManagment_V2.PrjPcb`, `PowerManagment_V2.SchDoc`, `PowerManagment_V2.PcbDoc` |
| Firmware | ATmega8 control and telemetry application | `Vrsion 3 - Code/V3Cand.c` |
| Mechanical integration | Board/assembly geometry for CAD workflows | `PowerManagment_V1.2.step`, `PowerManagment_V1.2.SLDPRT` |
| Review exports | Read-only design previews | `PowerManagment_V1.01.PDF`, `PowerManagment_V1.01-1.jpg`, `*.PcbDoc.htm` |

## Hardware Blocks

```mermaid
flowchart LR
    Input[Robot supply input] --> Protection[Input protection and stop controls]
    Protection --> Conversion[DC rail conversion sections]
    Conversion --> Outputs[Output connectors]
    Outputs --> Current[ACS712 current sensors]
    Current --> MCU[ATmega8 ADC inputs]
    Temp[LM35 temperature input] --> MCU
    Host[External serial controller] <--> MCU
    MCU --> Relays[Relay drive outputs]
    MCU --> UI[LEDs and buzzer]
    Relays --> Outputs
```

The schematic preview shows rail-generation and sensing sections separated from the ATmega8 control section. Current sensors feed analog inputs. The MCU also receives a temperature signal and drives relay, LED, and buzzer outputs.

## Firmware Runtime

The firmware is a single C application generated with CodeWizardAVR and maintained in the CodeVisionAVR project files. The verified target is ATmega8 at a 14.745600 MHz clock.

```mermaid
stateDiagram-v2
    [*] --> Boot
    Boot --> InitPeripherals
    InitPeripherals --> StartupBeep
    StartupBeep --> MainLoop
    MainLoop --> SampleADC
    SampleADC --> CommandAvailable
    CommandAvailable --> HandleCommand: rx_counter > 0
    CommandAvailable --> TemperatureGuard: rx_counter == 0
    HandleCommand --> MainLoop
    TemperatureGuard --> MainLoop
```

Important runtime behavior:

- USART receive and transmit buffers are interrupt-driven.
- ADC reads use AVCC reference and 8-bit result handling.
- The main loop samples ADC5, ADC4, and ADC2.
- The `U` command returns telemetry.
- `A`/`B` and `C`/`D` control the 5 V and 12 V relay outputs in the current firmware.
- The buzzer reacts to temperature logic and can also be controlled by serial commands.

## Data and Control Flow

```mermaid
sequenceDiagram
    actor Host
    participant RX as USART RX buffer
    participant Main as Main loop
    participant ADC as ADC sampler
    participant IO as Relay and buzzer outputs

    Host->>RX: One-byte command
    RX->>Main: Command available
    Main->>ADC: Read current and temperature channels
    ADC-->>Main: Sample values
    alt Telemetry command U
        Main-->>Host: $C2,C1,Lm
    else Relay or buzzer command
        Main->>IO: Set output state
    end
```

The firmware protocol is deliberately small. It is suitable for local embedded control, but it is not authenticated and should not be exposed to untrusted networks without a separate control layer.

## Boundaries and Open Items

The current repository does not include:

- A verified manufacturing release folder.
- BOM exports with supplier/manufacturer part numbers.
- Firmware flashing instructions.
- Electrical validation data.
- Current-sensor calibration notes.
- Thermal and load testing results.

Those items should be added before the repository is treated as a reproducible open hardware release.
