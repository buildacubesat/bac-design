# PCBWay Assembly Ordering Information

This file contains assembly and ordering parameters for the following PCB:  
**Name:** <PCB_NAME>

These specifications can be used for re-ordering PCB assembly through PCBWay or as reference during production review.  
All values reflect the configuration used during the initial successful assembly run. (First or sample run: "All values reflect the configuration ordered for the first assembly run and are confirmed once the boards are tested.")

## Assembly Specifications

Assembly Side: <ASSEMBLY_SIDE> (Top | Bottom | Both)  
Number of Unique Parts: <UNIQUE_PARTS>  
Number of SMD Parts: <SMD_TOP> top, <SMD_BOTTOM> bottom  
Number of THT Parts: <THT_TOP> top, <THT_BOTTOM> bottom (in pieces: a footprint that takes several parts counts each one; default: 0)  
Sourcing: Turnkey (PCBWay sources all components, alternatives: Kitted or Consigned | Mix)  
BOM File: <BOM_FILE>  
Centroid File: <CENTROID_FILE> (.pos)

## Stencil

Stencil: No (Yes | No)  
Stencil Side: <STENCIL_SIDE> (Top | Bottom | Both | N/A when Stencil is No)  
Stencil Thickness: 0.12 mm (0.12 mm | 0.15 mm | 0.2 mm | N/A when Stencil is No)

## Special Instructions

Conformal Coating: No (Yes | No)  
Reflow Profile: Standard lead-free SAC305 (Standard lead-free SAC305 | Standard leaded | Custom)  
Additional Instructions: <ADDITIONAL_INSTRUCTIONS> (default: None)

## Notes

DNP: <DNP_LIST> (parts that are not placed; default: None)  
BOM Lines Without a Part Number: <NO_PART_NUMBER> (which lines, and what to fit; default: None)

<NOTES> (Please refer to BOM for alternative parts and sourcing instructions)
