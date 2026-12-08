# [Subsystem] [Board Name] v[X]

**Subsystem**: [Subsystem]<br>
**Status**: `[DEVELOPMENT | TESTING | RELEASED | DEPRECATED | DO NOT USE]` (one label, Project & Tooling Guide §2.11)<br>
**Docs**: [bac.page/](https://bac.page/)

**Design Files**:
- **Version**: [vXrX]
- **KiCad**: [`kicadXX/`](kicadXX/)
- **STM32CubeMX**: [`stm32cubemx/`](stm32cubemx/)

**Manufacturing Files**:
- **Version**: [vXrX]
- **KiCad**: [vXX]
- **Date**: [YYYY-MM-DD]
- **Release**: [tag](URL)
- **Artifacts**:
    - **Schematics**: [Included (PDF) / WIP / Not Included]
    - **Gerbers, Drill and Centroid**: [Included (ZIP) / WIP / Not Included]
    - **BOM**: [Included (CSV, HTML) / WIP / Not Included]
    - **Panel File**: [Included in release / WIP] (leave this line out when the board is not panelized)
    - **Instructions**:
        - **Ordering**: [Included (PCBWay: MD) / WIP / Not Included]
        - **Sourcing**: [Included (DigiKey: CSV, URL) / Included (PCBWay list) / WIP / Not Included]
        - **Assembly**: [Included (PCBWay: MD) / WIP / Not Included]
    - **3D Model**: [Included (STEP) / WIP / Not Included]
    - **3D Render**: [Included (WebP) / WIP / Not Included]

    ![3D Render](https://codeberg.org/buildacubesat-project/bac-hardware/releases/download/[tag]/bac-[tag]-render.webp)

## Table of Contents

1. [Overview](#1-overview)
2. [Block Diagram](#2-block-diagram)
3. [Specifications](#3-specifications)
4. [Key Components](#4-key-components)
5. [Connectors and Interfaces](#5-connectors-and-interfaces)
    - 5.1 [Side Panel Connectors](#51-side-panel-connectors)
6. [On-Board Functions](#6-on-board-functions)
7. [Inhibit Logic](#7-inhibit-logic)
    - 7.1 [Lines](#71-lines)
    - 7.2 [Pull-Up and Pull-Down Logic](#72-pull-up-and-pull-down-logic)
    - 7.3 [Power-Up Sequence](#73-power-up-sequence)
8. [MCU Pinout](#8-mcu-pinout)
9. [MCU Watchdog Behavior](#9-mcu-watchdog-behavior)
    - 9.1 [Default Configuration](#91-default-configuration)
    - 9.2 [Optional Configuration](#92-optional-configuration)
10. [I2C Address Table](#10-i2c-address-table)
    - 10.1 [I2C Bus 1](#101-i2c-bus-1)
    - 10.2 [I2C Bus 2](#102-i2c-bus-2)
11. [Configurable Components](#11-configurable-components)
12. [Test Points, Indicators & Buttons](#12-test-points-indicators--buttons)
    - 12.1 [Test Points](#121-test-points)
    - 12.2 [Indicators](#122-indicators)
    - 12.3 [Buttons](#123-buttons)
    - 12.4 [Jumpers](#124-jumpers)
13. [Known Limitations & Design Decisions](#13-known-limitations--design-decisions)
14. [Revision History](#14-revision-history)
15. [Notes](#15-notes)
16. [License](#16-license)
17. [Contributing](#17-contributing)
18. [Supporting This Project](#18-supporting-this-project)

## 1. Overview

[High-level description of what the board does and how it fits into the CubeSat system. Mention the MCU (if any), the bacBus pinout version, and any high-level architectural choices that distinguish this revision.]

## 2. Block Diagram

```mermaid
flowchart TB
    Input --> Processing
    Processing --> Output
```

## 3. Specifications

- **Dimensions**: [Width] mm × [Height] mm
- **Thickness**: [X] mm
- **Layer Count**: [X]
- **Copper Weight**: [e.g. 1 oz outer, 1 oz inner, 70% residual]
- **Stackup**: [PCBWay standard XL](../../resources/pcbway-stackups/[stackup].pdf).
    1. F.Cu-[role]
    2. In1.Cu-[role]
    3. In2.Cu-[role]
    4. B.Cu-[role]
- **Impedance Targets**: [Not controlled / controlled, with details]
- **Panelization**: [Yes, boards per panel / No]
- **Mounting**: [e.g. "Top of EPS bay with standoffs and M3×30 bolts and nuts"]
- **Stacking**: bacBus A on the Ym edge and/or bacBus B on the Yp edge, bacBus pinout [v4r2]
- **ECAD**: [Schematic and layout created in KiCad X.X.X.]

## 4. Key Components

| Designator | Part | Function | Grade | Upgrade Path |
|---|---|---|---|---|
| [UXXX] | [Manufacturer Part Number] | [Function] | [Industrial / Automotive] | [Alternative part or –] |

## 5. Connectors and Interfaces

- **bacBus A (Ym)**: [Connector type, pinout version, integration notes]
- **bacBus B (Yp)**: [Connector type, pinout version, integration notes]
- **[Connector Name]**: [Description, part number if relevant]
- **Communication**: [I2C / SPI / UART / CAN / GPIO – with bus references where relevant]

### 5.1 Side Panel Connectors

[Optional: describe side panel pad arrays if present. Remove this subsection if the board has none.]

| Pin | Net | Function | Notes |
|---|---|---|---|
| 1 | [Net] | [Function] | [Notes] |

## 6. On-Board Functions

- [Function 1]
- [Function 2]
- [Monitoring or control of system-wide signals, if applicable]

## 7. Inhibit Logic

[Describe the inhibit system if the board implements one. Otherwise remove this section.]

### 7.1 Lines

- **[Line Name]**: [Description of behavior]

### 7.2 Pull-Up and Pull-Down Logic

[Describe the pull-up/pull-down resistors and jumper behavior.]

### 7.3 Power-Up Sequence

1. **[Step 1]** – [Description]
2. **[Step 2]** – [Description]

## 8. MCU Pinout

[Remove this section if the board has no MCU.]

MCU: [Manufacturer Part Number] ([Package])

| Pin | [MCU] | Net | Dir | Peripheral | Function | Notes |
|---|---|---|---|---|---|---|
| 1 | [Pin] | [Net] | [I/O/IO/–] | [Peripheral] | [Function] | [Notes] |

## 9. MCU Watchdog Behavior

[Remove this section if no external watchdog is present.]

[Brief description of the watchdog part and its role.]

### 9.1 Default Configuration

[Describe the default jumper configuration and timing behavior.]

### 9.2 Optional Configuration

[Describe alternative configurations and their behavior.]

## 10. I2C Address Table

[Remove if no I2C peripherals are on the board.]

[Brief description of which buses are used and where pull-ups live.]

### 10.1 I2C Bus 1

| Device | Designator | Function | Binary | Hex | Dec |
|---|---|---|---|---|---|
| [Part] | [UXXX] | [Function] | [0000000] | [0xXX] | [0] |

### 10.2 I2C Bus 2

| Device | Designator | Function | Binary | Hex | Dec |
|---|---|---|---|---|---|
| [Part] | [UXXX] | [Function] | [0000000] | [0xXX] | [0] |

## 11. Configurable Components

### 11.1 [Component Name (UXXX, Part)]

| Ref | Default | Function | Notes |
|---|---|---|---|
| [RefDes] | [Default value/state] | [Function] | [Notes, datasheet page references where relevant] |

## 12. Test Points, Indicators & Buttons

### 12.1 Test Points

[Describe the test point grid convention if applicable.]

| Ref | Net | Function |
|---|---|---|
| [TPXXX] | [Net] | [Function] |

### 12.2 Indicators

- **[DXXX]** ([color], silkscreen [LABEL]): on – [active condition]; off – [what unlit means: unpowered, disabled or idle] (Interface Design Guide §12)

### 12.3 Buttons

- **[SWXXX]**: [Description, part number, integration notes]

### 12.4 Jumpers

| Ref | Function | Default |
|---|---|---|
| [JPXXX] | [Function] | [Populated / Unpopulated / Open / etc.] |

## 13. Known Limitations & Design Decisions

- **[Limitation title]**: [Description and rationale.]

## 14. Revision History

| Version | Date | Summary |
|---|---|---|
| [vXrX] | [YYYY-MM-DD or "Unreleased"] | [Summary of changes from previous version, including license if it changed] |

## 15. Notes

[Any important info not covered above. Include flight-qualification status here.]

## 16. License

[CERN OHL-S 2.0](../../LICENSE) (one `../` per folder level: `../../LICENSE` two levels deep, `../../../LICENSE` three)

## 17. Contributing

Contributions are welcome – see [CONTRIBUTING.md](../../CONTRIBUTING.md) for the workflow and the sign-off every commit needs. Everyone in BAC's spaces follows the [BAC Code of Conduct](https://bac.page/conduct). (one `../` per folder level, as for the license)

## 18. Supporting This Project

If you'd like to support the _Build a CubeSat_ project further, consider these options:
- [Patreon](https://bac.page/patreon)
- [YouTube Membership](https://bac.page/youtube-join)
- [Ko-fi](https://bac.page/kofi)
- [PayPal](https://bac.page/paypal-donate)
