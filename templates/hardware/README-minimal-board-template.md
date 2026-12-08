# [Subsystem] [Board Name] v[X]

**Subsystem**: [Subsystem]<br>
**Status**: `[DEVELOPMENT | TESTING | RELEASED | DEPRECATED | DO NOT USE]` (one label, Project & Tooling Guide §2.11)<br>
**Docs**: [bac.page/](https://bac.page/)

**Design Files**:
- **Version**: [vXrX]
- **KiCad**: [`kicadXX/`](kicadXX/)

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

## Overview

[High-level description of what the board does and how it fits into the CubeSat system.]

## Specifications

- **Dimensions**: [Width] mm × [Height] mm
- **Thickness**: [X] mm
- **Layer Count**: [X]
- **Copper Weight**: [e.g. 1 oz outer, 1 oz inner, 70% residual]
- **Stackup**: [PCBWay standard XL](../../resources/pcbway-stackups/[stackup].pdf).
    1. F.Cu-[role]
    2. B.Cu-[role]
- **Impedance Targets**: [Not controlled / controlled, with details]
- **Panelization**: [Yes, boards per panel / No]
- **Mounting**: [e.g. "Standoff mounts on 4× M2 holes, aligns with SBC"]
- **Stacking**: bacBus A on the Ym edge and/or bacBus B on the Yp edge, bacBus pinout [v4r2]
- **ECAD**: [Schematic and layout created in KiCad X.X.X.]

## Connectors and Interfaces

- **bacBus [A (Ym) / B (Yp)]**: [Connector type, pinout version, integration notes]
- **[Connector Name]**: [Description, part number if relevant]
- **Communication**: [I2C / SPI / UART / GPIO]

## Test Points, Indicators & Buttons

- **[TPXXX]**: [Net, function]
- **[DXXX]** ([color], silkscreen [LABEL]): on – [active condition]; off – [what unlit means: unpowered, disabled or idle] (Interface Design Guide §12)
- **[SWXXX]**: [Description, part number, integration notes]
- **[JPXXX]**: [Function, default state]

## Known Limitations & Design Decisions

- **[Limitation title]**: [Description and rationale.]

## Revision History

| Version | Date | Summary |
|---|---|---|
| [vXrX] | [YYYY-MM-DD or "Unreleased"] | [Summary of changes from previous version, including license if it changed] |

## Notes

[Any important info not covered above. Include flight-qualification status here.]

## License

[CERN OHL-S 2.0](../../LICENSE) (one `../` per folder level: `../../LICENSE` two levels deep, `../../../LICENSE` three)

## Contributing

Contributions are welcome – see [CONTRIBUTING.md](../../CONTRIBUTING.md) for the workflow and the sign-off every commit needs. Everyone in BAC's spaces follows the [BAC Code of Conduct](https://bac.page/conduct). (one `../` per folder level, as for the license)

## Supporting This Project

If you'd like to support the _Build a CubeSat_ project further, consider these options:
- [Patreon](https://bac.page/patreon)
- [YouTube Membership](https://bac.page/youtube-join)
- [Ko-fi](https://bac.page/kofi)
- [PayPal](https://bac.page/paypal-donate)
