# I/O List - Automatic Glass Cutting and Polishing

Controller: Modicon TM221C24R

## Inputs
| Address | Symbol | Description |
|---|---|---|
| %I0.0 | PUSH_BUTTON | Operator push button (normally open). Used for both start of cutting and start of polishing. |

## Outputs
| Address | Symbol | Description |
|---|---|---|
| %Q0.0 | CUTINGG | Cutting stage output |
| %Q0.1 | POLISHING | Polishing stage output |

## Internal memory bits
| Address | Purpose |
|---|---|
| %M0 | Latched after the first push of the button |
| %M1 | Latched when the button is released after the first push; starts the cutting timer |
| %M2 | Latched on the second push (only possible after %M1 is set) |
| %M3 | Latched when the button is released after the second push; starts the polishing timer |

## Timers
| Address | Type | Preset | Time base | Drives |
|---|---|---|---|---|
| %TM0 | TP (pulse) | 10 | 1 second | Cutting output %Q0.0 |
| %TM1 | TP (pulse) | 15 | 1 second | Polishing output %Q0.1 |
