# 02 - Fish Feeding System

A timed, sensor-enabled feeding sequence in ladder logic. The system dispenses three types of food one after another, 5 seconds each, and only when fish movement is detected near the water. The cycle then repeats automatically.

| | |
|---|---|
| **Platform** | Schneider Electric EcoStruxure Machine Expert - Basic |
| **Controller** | Modicon TM221C24R |
| **Language** | Ladder Diagram (LD), 5 rungs |
| **Program file** | [`program/Fish_Feeding_System.smbp`](program/Fish_Feeding_System.smbp) |

## Problem statement
> The system should dispense 3 types of food for 5 sec every 15 sec. It will dispense food only if there is movement of fishes in the near water.

The exercise statement is from an Instrumentation Tools PLC tutorial.

![Problem statement](screenshots/problem-statement.png)

## How it works
1. The sequence runs only while the **start button** (`%I0.0`) and the **fish sensor** (`%I0.1`) are both on.
2. **Food 1** (`%Q0.0`) runs for 5 seconds.
3. When Food 1 ends, **Food 2** (`%Q0.1`) runs for 5 seconds.
4. When Food 2 ends, **Food 3** (`%Q0.2`) runs for 5 seconds. The three stages take 15 seconds in total.
5. A 30-second timer then resets the sequence, so it repeats automatically (15 s of feeding, then 15 s idle) while the start and sensor inputs remain on.

## I/O list
| Address | Symbol | Type | Function |
|---|---|---|---|
| %I0.0 | START_BUTTON | Digital input | Start command |
| %I0.1 | SENSOR | Digital input | Fish movement sensor |
| %Q0.0 | FOOD_1 | Digital output | Dispenser for food type 1 |
| %Q0.1 | FOOD2 | Digital output | Dispenser for food type 2 |
| %Q0.2 | FOOD3 | Digital output | Dispenser for food type 3 |
| %M0 | (no symbol) | Memory bit | Run condition: start AND sensor AND NOT repeat |
| %M1 | REPEATED_SYSTEM | Memory bit | Cycle reset (set after 30 s) |

## Timers
| Address | Type | Preset | Time base | Purpose |
|---|---|---|---|---|
| %TM0 | TP (pulse) | 5 | 1 s | Food 1 duration |
| %TM1 | TP (pulse) | 5 | 1 s | Food 2 duration |
| %TM2 | TP (pulse) | 5 | 1 s | Food 3 duration |
| %TM3 | TON (on-delay) | 30 | 1 s | Resets and repeats the cycle |

## Ladder logic
![Ladder rungs 0 to 4](screenshots/ladder-rungs-0-4.png)

| Rung | Logic | Result |
|---|---|---|
| 0 | START_BUTTON AND SENSOR AND NOT REPEATED_SYSTEM | Sets `%M0` (run condition) |
| 1 | `%M0` | Starts `%TM0`; output `FOOD_1` for 5 s |
| 2 | `%M0` AND NOT `FOOD_1` | Starts `%TM1`; output `FOOD2` for 5 s |
| 3 | `%M0` AND NOT `FOOD_1` AND NOT `FOOD2` | Starts `%TM2`; output `FOOD3` for 5 s |
| 4 | `%M0` | `%TM3` (30 s) sets `REPEATED_SYSTEM`, which briefly drops `%M0` and restarts the cycle |

## Techniques used
- **Sequencing with negated contacts:** each stage starts when the previous output has finished, using the negated contact of the earlier output(s).
- **Pulse timers (TP):** each food output runs for a fixed 5 s.
- **Self-resetting cycle:** an on-delay timer (TON) opens the run condition after 30 s so the sequence restarts without operator action.
- **Interlocking on a process condition:** the sensor input must be on before any food is dispensed.

## Simulation
Running in Machine Expert Basic online mode (Run, no errors):

![Simulation, online run](screenshots/simulation-online-run.png)

## How to run it
1. Open `program/Fish_Feeding_System.smbp` in EcoStruxure Machine Expert - Basic.
2. Start the simulation and set `%I0.0` and `%I0.1` on.
3. Watch `%Q0.0`, `%Q0.1`, and `%Q0.2` switch on one after another, 5 seconds each.

## Known limitations and planned improvements
- The sequence needs both inputs to stay on. If either drops, the run condition (`%M0`) turns off and the sequence restarts from the beginning when both are on again.
- There is no stop or emergency-stop input.
- The sensor is a single digital input with no filtering, so a flickering sensor would interrupt the cycle.
- Planned: add a stop input, a sensor debounce timer, and an operator display screen.
