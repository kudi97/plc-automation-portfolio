# Control Narrative - Automatic Glass Cutting and Polishing

## Purpose
A single push button advances a two-stage process: cutting, then polishing.

## Sequence of operation
1. **Idle.** All outputs are off.
2. **First button press.** %M0 latches on (Rung 0).
3. **Button released.** %M1 latches on (Rung 1: %M0 AND NOT %I0.0). This starts pulse timer %TM0.
4. **Cutting.** %Q0.0 (cutting) is on for the 10-second pulse of %TM0 (Rung 2).
5. **Second button press.** With %M1 latched, pressing the button latches %M2 (Rung 3).
6. **Button released.** %M3 latches on (Rung 4: %M2 AND NOT %I0.0). This starts pulse timer %TM1.
7. **Polishing.** %Q0.1 (polishing) is on for the 15-second pulse of %TM1 (Rung 5).

## Logic techniques used
- **Seal-in (latching) circuits:** each memory bit is held on by its own contact in parallel with its start condition.
- **Press/release sequencing:** using the input and its negated contact in consecutive rungs, so one physical button gives two separate sequence steps.
- **Pulse timers (TP):** each stage output runs for a fixed time after its trigger.

## Limitations
- There is no reset, so the latched bits stay on until the controller is restarted.
- There is no emergency stop input.
