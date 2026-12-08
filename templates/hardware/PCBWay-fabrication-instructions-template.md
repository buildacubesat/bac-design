# PCBWay Ordering Information

This file contains production and ordering parameters for the following PCB: 
**Name:** <PCB_NAME>

These specifications can be used for re-ordering the PCB through PCBWay or as reference during production review. 
All values reflect the configuration used during the initial successful manufacturing run. (First or sample run: "All values reflect the configuration ordered for the first manufacturing run and are confirmed once the boards are tested.")

## PCB Specifications

Panelization: <PANELIZATION> (Yes | No)  
Board Size: <BOARD_SIZE> (e.g. 100 mm × 100 mm)  
Different designs in panel: <DESIGNS>  
X-out Allowance in Panel: <XOUT> (Accept | Not Accept; panel orders only, otherwise leave this line out)  
Layers: <LAYERS> (2 | 4 | 6)  
Material: FR-4 TG150 (FR-4 S1000H TG150 for 4 and 6-layer boards)  
Thickness: 1.6 mm (0.8 mm only for bacBus interconnects and other M.2 cards)  
Min Track/Spacing: 6/6 mil, 0.15/0.15 mm  
Min Hole Size: 8 mil, 0.2 mm  
Surface Finish: ENIG 1U" (bacBus interconnects and other M.2 cards: ENIG for development, Hard Gold Au 10 µ" / Ni 120 µ" only for flight)  
Finished Copper: 1 oz outer, 1 oz inner (also the default for 6-layer boards, stackup PCBWay-6L-O1oz-I1oz | 2 oz outer with 1 oz or 2 oz inner only for high thermal loading)  
Solder Mask: Green (also for bacBus interconnects and other M.2 cards | Red for mechanical prototypes)  
Silkscreen: White (None for flight, where possible)  
Edge Connector: No (Yes | No)  
Castellations: No (Yes only for EPS modules)  
Via Processing: Tented (default for development, also for 0.2 mm vias in pads | Filled and Capped, IPC-4761 Type VII, only where a design needs flat via-in-pad pads)  
UL Marking: No (Yes | No)  
Date Code: No (Yes | No)  
Serial Numbers: No (Yes | No)  
Packaging: <PACKAGING> (e.g. Single PCB | Panel)

## Notes

Stackup: <STACKUP_FILE> (e.g. `PCBWay-6L-O1oz-I1oz-stackup.pdf` from `resources/pcbway-stackups/`)  
Narrowest Track/Spacing: <TRACK>/<SPACING> mm  
Impedance Control: <IMPEDANCE> (No | Yes, with the controlled nets and targets)  
V-Cut: <VCUT> (panel orders only: V-cut along the break lines between the boards; otherwise leave this line out)

<NOTES>
