## Alarm Messages – Rabbit GRBL

An Alarm is an emergency state. When something has gone seriously wrong during machine operation,  
Rabbit GRBL enters **alarm mode** to protect the machine and the workpiece.

While Rabbit GRBL is in alarm mode:

- all motion is blocked,
- only a **small, safe subset** of g-code commands is accepted,
- you **must acknowledge and clear** the alarm before normal operation can continue.

This ensures the user is fully aware of the problem and takes action to fix the cause  
before resuming machining.

All alarm messages are reported as:

`ALARM:x`

where **`x`** is the numeric alarm code.

The table below describes the meaning of each alarm code.

| ID | Alarm Code Description |
|----|------------------------|
| 1  | **Hard limit triggered.** A limit switch was activated. Machine position is no longer guaranteed and motion stopped immediately. Re-homing the machine is strongly recommended. |
| 2  | **G-code motion target outside machine travel.** The commanded move exceeds the configured axis limits. Machine position is still valid. The alarm can be cleared after you fix the program or adjust travel limits. |
| 3  | **Reset while in motion.** The controller was reset during active motion. Rabbit GRBL cannot guarantee the current position. Lost steps are likely. Perform a full homing cycle before continuing. |
| 4  | **Probe failure – unexpected initial state.** The probe / tool setter was not in the expected state when a probe cycle (G38.2 / G38.3 / G38.4 / G38.5) was started. Check wiring, configuration and probe position. |
| 5  | **Probe failure – no contact within programmed travel.** The probe did not touch the workpiece inside the allowed search distance for the active probing command. Verify probe position, work offset and travel limits. |
| 6  | **Homing failure – reset during homing.** A reset occurred while a homing cycle was in progress. Run homing again from the beginning. |
| 7  | **Homing failure – safety door / interlock opened.** The safety door was opened or an interlock was triggered during the homing cycle. Close the door, check all safety inputs and re-start homing. |
| 8  | **Homing failure – pull-off not reached.** During the homing pull-off move the limit switch did not clear. Increase the homing pull-off distance or inspect the limit switch and wiring. |
| 9  | **Homing failure – limit switch not found.** The axis did not hit the limit switch within the allowed search distance. Check the switch position, wiring, and the homing direction / travel settings. |
| 10 | **Homing failure – second switch not found (dual axis).** On machines with dual motors / dual limit switches on one axis, Rabbit GRBL could not find the second limit switch for auto-squaring. Check switch placement, wiring and configuration. |