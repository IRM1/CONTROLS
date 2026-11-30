# CompactLogix Sequential Taillight Controller

## Overview
A sequential taillight system built on an Allen-Bradley CompactLogix PLC in Studio 5000 and tested on a physical lab station. Each side has three lights (green, amber, and red). The green push button starts the left side, the black push button starts the right side, and the red push button stops both. The running side steps through a repeating pattern with two seconds between steps: green, then green and amber, then green, amber, and red, then all off. Only one side can run at a time. A proximity sensor works as a hazard switch: triggering it turns off the sequence and flashes both red lights at 2 Hz, and triggering it again turns the hazard off.

The light pattern is driven by a Sequencer Output (SQO) instruction stepping through a four-value array. Each value's low three bits are the green, amber, and red lights, so `SEQ_ARRAY = [1, 3, 7, 0]` (binary 001, 011, 111, 000) gives the full sequence, and a mask of 7 limits the sequencer to those three bits. A self-resetting 2-second TON steps the sequencer, and a second self-resetting 500 ms TON with a LES compare creates the hazard flash.

### Sequence
| Step | SEQ_ARRAY value | Lights on |
|------|-----------------|-----------|
| 1 | 1 (001) | Green |
| 2 | 3 (011) | Green, amber |
| 3 | 7 (111) | Green, amber, red |
| 4 | 0 (000) | All off, then repeat |

I/O mapping:
- Green push button (start left): `Local:1:I.Data.2`
- Black push button (start right): `Local:1:I.Data.3`
- Red push button (stop): `Local:1:I.Data.1`
- Proximity sensor (hazard): `Local:1:I.Data.8`
- Left red / amber / green: `Local:1:O.Data.0` / `.1` / `.2`
- Right red / amber / green: `Local:1:O.Data.3` / `.4` / `.5`

Internal tags:
- `PROX_PULSE`: one-scan pulse from the proximity sensor
- `HAZARD`: hazard mode on/off
- `LEFT_ACTIVE`, `RIGHT_ACTIVE`: latched side-active bits that interlock each other
- `SEQ_KICK`: start pulse that steps the sequencer immediately
- `STEP_TMR`: TON, 2000 ms, self-resetting step timer
- `FLASH_TMR`: TON, 500 ms, self-resetting hazard flash timer
- `SEQ_ARRAY`: DINT[4] = [1, 3, 7, 0]
- `SEQ_OUT`: sequencer destination (bit 0 = green, bit 1 = amber, bit 2 = red)
- `SEQ_CTRL`: sequencer control, length 4, mask 7

### Logic as built
- **Rung 0:** ONS on the proximity sensor gives `PROX_PULSE`, so holding the sensor does not toggle hazard repeatedly.
- **Rung 1:** Each `PROX_PULSE` toggles `HAZARD`. The red push button forces hazard off.
- **Rung 2:** The red push button or hazard mode unlatches both sides and resets `SEQ_CTRL` and `STEP_TMR`.
- **Rung 3:** Green push button starts the left side if neither side is running, hazard is off, and stop is not pressed. Latches `LEFT_ACTIVE`, resets the sequencer and timer, and latches `SEQ_KICK` so green comes on immediately.
- **Rung 4:** Black push button starts the right side under the same conditions, latching `RIGHT_ACTIVE`.
- **Rung 5:** `STEP_TMR` (2 s) runs while either side is active and resets itself with its own DN bit, giving a pulse every 2 seconds.
- **Rung 6:** SQO steps through `SEQ_ARRAY` into `SEQ_OUT` on each timer pulse or start kick, wrapping after step 4.
- **Rung 7:** Unlatches `SEQ_KICK` after the sequencer has used it.
- **Rung 8:** `FLASH_TMR` (500 ms) runs and resets itself while hazard mode is on.
- **Rungs 9–14:** Each light is on when its side is active and its `SEQ_OUT` bit is set. The red lights are also on during hazard mode while `FLASH_TMR.ACC` is less than 250 ms, giving the 2 Hz flash.

### Debugging
1. **Building the sequencer array and fitting the SQO into the logic.** At first it was not clear how to turn the light patterns into array values or how the sequencer would write them to the outputs. Solved by treating each pattern as a number whose low three bits are the green, amber, and red lights, giving `[1, 3, 7, 0]`. The SQO then needed a length of 4, a mask of 7 so it only writes the light bits, a self-resetting timer to step it, and a start kick so the first step happens as soon as a side starts.

### Testing
The program downloaded with no errors. Tested on hardware:
- Green push button runs the left side through green, green and amber, green, amber, and red, and all off, 2 seconds per step, repeating.
- Black push button runs the same sequence on the right side.
- While one side is running, the other side's button does nothing.
- Red push button stops the running side and turns all lights off.
- Triggering the proximity sensor turns off the sequence and flashes both red lights at 2 Hz. Triggering it again turns the hazard off.

## Tech / Tools
Studio 5000, CompactLogix, RSLinx, ladder logic, SQO sequencer, DINT arrays and bit masking, TON timers, ONS one-shot, latch/unlatch, LES compare, proximity sensor

## Files
- [`docs/lab10.ACD`](docs/lab10.ACD): Studio 5000 project file (requires Studio 5000 Logix Designer to open)

## Screenshots
![Ladder logic, rungs 0–5](assets/screenshot-1-ladder-logic-rungs-0-5.png)
*Rungs 0–5: hazard toggle, stop/clear, interlocked left and right starts, and the 2-second step timer*

![Ladder logic, rungs 6–13](assets/screenshot-2-ladder-logic-rungs-6-13.png)
*Rungs 6–13: SQO sequencer, start kick clear, hazard flash timer, and light outputs*

![Ladder logic, rung 14](assets/screenshot-3-ladder-logic-rung-14.png)
*Rung 14: right red light with the 2 Hz hazard flash branch*

![Lab station](assets/screenshot-4-plc-station.png)
*Physical lab station during testing: CompactLogix PLC, push buttons, proximity sensor, and the two taillight stacks*

## Status
Complete
