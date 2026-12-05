# Architecture and Design Flow — 16-Bit Carry Select Adder

## Architectural Overview
- **Design Type:** 16-bit Carry Select Adder (CSLA) implemented using a full-custom design approach
- **Core Concept:** Computes sum/carry branches in parallel and selects the final result using carry-select/multiplexing logic to reduce carry-propagation delay compared to a simple ripple-carry chain
- **Circuit Foundations:** Built using CMOS circuit fundamentals and structured digital logic blocks

## Custom IC Design Flow
- **Schematic Design:** Captured the transistor-level / logic schematic for the 16-bit CSLA blocks and verified functional behavior
- **Physical Layout Implementation:** Translated the schematic into a full-custom physical layout with attention to block placement, routing, and symmetry/area organization
- **Verification & GDSII Generation:** Performed physical/design verification checks prior to generating the GDSII layout database using Cadence tools

## Design Trade-Offs & Observations
- **Speed vs. Area/Power:** Parallel carry computation improves speed over sequential ripple propagation while requiring additional hardware resources for duplicate/select paths
- **Layout Considerations:** Organized sub-blocks cleanly to keep interconnects manageable and support clean verification sign-off

## Notes & Compliance
- Proprietary foundry PDK files, encrypted model decks, and restricted library cells are excluded from this repository.
