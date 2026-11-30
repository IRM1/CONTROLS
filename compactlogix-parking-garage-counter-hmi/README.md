# CompactLogix Parking Garage Counter with HMI

## Overview
A parking garage monitoring and control system built on an Allen-Bradley CompactLogix PLC in Studio 5000, with a FactoryTalk View HMI on a PanelView screen, tested on a physical lab station. The garage has a capacity of five cars. A green ENTER button counts a car in, a black EXIT button counts a car out, and a red RESET button clears the count. Three pilot lights show when a car is entering, when a car is leaving, and when the garage is full.

The car count is kept by a count-up (CTU) and count-down (CTD) counter that share one counter tag. Limit logic keeps the count between zero and the capacity: the counter's DN bit blocks further count-ups once the garage is full, and a LES/MOV pair forces the count back to zero if it ever drops below it. The HMI mirrors the station with a barrier gate graphic that lifts when a car enters, live capacity and car-count displays, ENTER/EXIT/FULL indicators, and a soft RESET button.

I/O mapping:
- Green ENTER button: `Local:1:I.Data.2`
- Black EXIT button: `Local:1:I.Data.3`
- Red RESET button: `Local:1:I.Data.1`
- Proximity sensor: `Local:1:I.Data.9`
- Green Enter light: `Local:1:O.Data.2`
- Amber Exit light: `Local:1:O.Data.1`
- Red Full light: `Local:1:O.Data.0`

Internal tags:
- `Counter1`: COUNTER, preset 5, used by both the CTU and CTD
- `HMI_RESET`: soft reset button from the HMI

### Logic as built
- **Rung 0:** CTU on `Counter1` when a car enters (ENTER button, or the proximity sensor in parallel). A normally closed `Counter1.DN` contact blocks counting once the garage is full, so the count never goes above 5.
- **Rung 1:** CTD on `Counter1` when the EXIT button is pressed.
- **Rung 2:** If `Counter1.ACC` is less than 0 (LES), a MOV writes 0 back into the accumulator, so the count never goes negative.
- **Rung 3:** Green Enter light from `Counter1.CU`.
- **Rung 4:** Amber Exit light from `Counter1.CD`.
- **Rung 5:** Red Full light from `Counter1.DN`.
- **Rung 6:** RES on `Counter1` from the red RESET button or `HMI_RESET`.

### HMI design
Built in FactoryTalk View and linked to the PLC tags:
- "DAYTON PARKING AUTHORITY" title
- Barrier gate graphic that animates up when a car enters and sits down otherwise
- Number displays for the garage capacity and the current number of cars
- LOT ENTER, LOT EXIT, and LOT FULL indicators that light with their PLC outputs
- CAPACITY button to update the capacity, and a RESET button that resets the counter from the screen

### Debugging
1. **The gate graphic would not move.** The barrier gate was on the screen but did not animate when ENTER was triggered. Fixed by setting up the animation on the gate object and tying it to the enter tag, so the gate lifts when a car enters and drops back down afterward.

### Testing
Tested on hardware with the HMI running:
- ENTER counts a car in, turns on the green Enter light, and lifts the gate on the HMI.
- EXIT counts a car out and turns on the amber Exit light.
- At 5 cars the red Full light and the LOT FULL indicator come on, and the count will not go higher.
- The count never drops below 0.
- The red RESET button and the HMI RESET both return the count to 0.

## Tech / Tools
Studio 5000, CompactLogix, FactoryTalk View, PanelView HMI, RSLinx, ladder logic, CTU/CTD counters, LES compare, MOV, RES, proximity sensor

## Screenshots
![Ladder logic](assets/screenshot-1-ladder-logic.jpg)
*Ladder logic: CTU/CTD on a shared counter, LES/MOV lower limit, pilot lights from the CU/CD/DN bits, and reset*

![HMI, car exiting](assets/screenshot-2-hmi-exit.jpg)
*HMI with the gate down and the LOT EXIT indicator on as a car leaves*

![HMI, car entering](assets/screenshot-3-hmi-enter-gate-up.jpg)
*HMI with the gate lifted and the LOT ENTER indicator on as a car enters*

![HMI, garage full](assets/screenshot-4-hmi-full.jpg)
*HMI at full capacity with 5 cars and the LOT FULL indicator on*

## Status
Complete
