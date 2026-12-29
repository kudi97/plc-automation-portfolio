# 01 - Automatic Glass Cutting and Polishing

A two-stage sequential control program for a glass processing line. A single push button
starts the **cutting** stage, and a second press starts the **polishing** stage. Each stage
runs for a fixed time using a pulse timer.

| | |
|---|---|
| **Platform** | Schneider Electric EcoStruxure Machine Expert - Basic |
| **Controller** | Modicon TM221C24R |
| **Language** | Ladder Diagram (LD) |
| **Program file** | [`program/Automatic_Glass_Cutting_and_Polishing.smbp`](program/Automatic_Glass_Cutting_and_Polishing.smbp) |

## How it works (summary)
1. Press and release the push button -> **cutting** output turns on for **10 seconds**.
2. Press and release the push button again -> **polishing** output turns on for **15 seconds**.

Full description: [docs/control-narrative.md](docs/control-narrative.md)

## I/O
| Address | Symbol | Type | Function |
|---|---|---|---|
| %I0.0 | PUSH_BUTTON | Digital input | Operator push button |
| %Q0.0 | CUTINGG | Digital output | Cutting stage |
| %Q0.1 | POLISHING | Digital output | Polishing stage |

Full list: [docs/io-list.md](docs/io-list.md)

## Ladder logic
Screenshots of the rungs: see the [screenshots](screenshots/) folder.

## Testing
Test plan with expected results: [docs/test-plan.md](docs/test-plan.md)

## Known limitations and planned improvements
- No emergency stop or reset input: the memory bits that track the sequence are latched,
  so as written the sequence runs once until the controller is restarted.
- No sensor feedback (for example, glass-in-position or cut-complete sensors); stage durations are fixed by timers.
- Planned: add a reset input, an emergency stop interlock, and an operator display screen.
