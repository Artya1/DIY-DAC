# Status

_Last updated: 2026-12-25_

Phase: build 1, stage 1 (DAC and EQ on the desk). Nothing built or tested yet.

| Item | Status |
|---|---|
| Pico 2 W | Have it |
| Rest of stage 1 (DAC board, USB-C adapters, jumper wires) | User said they were buying it on 2026-12-24. Order not confirmed |
| Resistors, capacitor, splitter, screw terminals | Advice was to hold these until stage 1 passes. Not confirmed whether any were ordered |
| Stage 2 (USB isolator, optical wiring) | Not ordered |
| Stage 3 (headphone amp) | Not decided, not ordered |
| Stage 4 (case, jacks, 5 V regulator) | Not ordered |

## Cost estimate (from bom.csv, before sales tax)

| | Total |
|---|---|
| Stage 1 without the Pico | $54.93 |
| Full build with the CIRMECH amp | $140.74 |
| Same, if the separate optical receiver is needed | $148.57 |
| Full build with the Lusya amp | at least $175 |

The CIRMECH totals include $4.95 for the proposed splitter parts and $4.99 for shipping the held parts separately. Optional OLED and op-amp are not included.

## To check
- Charger label: does it list 9 V or 12 V, at 18 W or more?
- Pico 2 W: does it have header pins, and does DSPi run on it?
- Stage 1 test: silent when paused?
- Stage 2: is the DAC board's optical jack 3.3 V or 5 V?

## Open decisions
- Headphone amp: CIRMECH WM-004 or Lusya. Decide after stage 1.
- Splitter parts for the amp's power (only for the CIRMECH amp).
