G-Code commands define how a CNC machine moves and behaves.  
RabbitGRBL follows the standard GRBL specification and executes commands deterministically.

GRBL is a **modal controller**, meaning many commands remain active until replaced by another command in the same modal group.

---

# Modal Groups Overview

Only one command from each modal group can be active at a time.  
When a new command from the same group is issued, it replaces the previous one.

| Modal Group | Member Words | Default |
|-------------|--------------|---------|
| Motion Mode | G0, G1, G2, G3, G38.2, G38.3, G38.4, G38.5, G80 | G1 |
| Plane Select | G17, G18, G19 | G17 |
| Distance Mode | G90, G91 | G90 |
| Arc IJK Distance Mode | G91.1 | G91.1 |
| Feed Rate Mode | G93, G94 | G94 |
| Units Mode | G20, G21 | G21 |
| Cutter Radius Compensation | G40 | G40 |
| Tool Length Offset | G43.1, G49 | G49 |
| Coordinate System Select | G54, G55, G56, G57, G58, G59 | G54 |
| Control Mode | G61 | G61 |
| Program Mode | M0, M1, M2, M30 | — |
| Spindle State | M3, M4, M5 | M5 |
| Coolant State | M7, M8, M9 | M9 |
| Tool Change | M6 | — |
| User I/O Control | M62, M63, M64, M65, M67, M68<br> [(See User I/O Commands Page)](https://github.com/SourceRabbit/RabbitGRBL/wiki/User-I-O-Commands) | — |

---

# Non-Modal Commands Overview

Non-modal commands execute **once** and do not persist as modal state.  
Multiple non-modal commands cannot appear in the same block.

| Command | Description |
|---------|-------------|
| G4 | Dwell — pause for P milliseconds |
| G10 L2 | Set work coordinate system axis values |
| G10 L20 | Set coordinate system at current position |
| G28 | Go to predefined home position 0 |
| G28.1 | Save current position as home 0 |
| G30 | Go to predefined home position 1 |
| G30.1 | Save current position as home 1 |
| G53 | Move in absolute machine coordinates (one block only) |
| G92 | Set coordinate offset |
| G92.1 | Clear coordinate offset |

---

# G-Code Command Reference

## G0 — Rapid Positioning

Moves at the maximum machine rapid speed.  
Feed rate is ignored.

```gcode
G0 X100 Y50
G0 Z5
```

- Axis words are optional — if omitted, the command has no effect
- Does not require an F word

---

## G1 — Linear Interpolation

Controlled feed motion at a specified feed rate.

```gcode
G1 X50 Y25 F300
```

- `F300` → Feed rate in mm/min (G94 mode) or inverse time (G93 mode)
- Feed rate is **mandatory** — if undefined and no previous F value exists, an error occurs
- Axis words are optional — if omitted, the command has no effect

---

## G2 / G3 — Circular Interpolation

- `G2` → Clockwise arc
- `G3` → Counter-clockwise arc

Two modes are supported:

### Offset Mode (I, J, K)

Arc center defined as offset from current position.

```gcode
G17
G90
G0 X40 Y50
G2 X50 Y50 I5 J0
```

- `I`, `J`, `K` → Arc center offsets relative to current position (always incremental in RabbitGRBL)
- At least one axis word in the selected plane is required
- At least one offset word (I/J/K) in the selected plane is required

### Radius Mode (R)

Arc defined by target point and radius.

```gcode
G2 X50 Y50 R5
```

- `R` → Arc radius
- **Negative R** → Arc with more than 180° of travel
- Target point must differ from current position

> ⚠️ If `4*R² - X² - Y² < 0`, the radius is too small to reach the target and an error occurs.

---

## G4 — Dwell

Pauses execution for a specified time.

```gcode
G4 P500
```

- `P500` → Pause for 500 milliseconds
- **P word is mandatory** — omitting it causes an error

---

## G10 — Set Coordinate System

### G10 L2 — Set Absolute Coordinate Values

Sets coordinate system axis positions to absolute values.

```gcode
G10 L2 P1 X10 Y20 Z0
```

- `P1` → G54, `P2` → G55, `P3` → G56, `P4` → G57, `P5` → G58, `P6` → G59
- `P0` → Currently active coordinate system
- At least one axis word is required
- **R word is NOT supported**

### G10 L20 — Set Coordinate System at Current Position

Sets the coordinate system so that the current machine position equals the given values.

```gcode
G10 L20 P1 X0 Y0
```

Formula used internally:
```
WCS = MPos - G92 - TLO - WPos
```

---

## G17 / G18 / G19 — Plane Select

Defines the plane used for circular interpolation (G2/G3) and tool length offset axis.

| Command | Plane | Primary Axes | Linear Axis |
|---------|-------|--------------|-------------|
| G17 | XY plane (default) | X, Y | Z |
| G18 | ZX plane | Z, X | Y |
| G19 | YZ plane | Y, Z | X |

```gcode
G18             ; select ZX plane
G2 X10 Z5 I5 K0 F200
```

---

## G20 / G21 — Units Mode

| Command | Units |
|---------|-------|
| G20 | Inches |
| G21 | Millimeters (default) |

```gcode
G20             ; switch to inches
G1 X1.0 F10    ; move to X=1 inch at 10 inches/min

G21             ; switch back to millimeters
```

> ⚠️ Changing units does not modify existing coordinate system offsets or stored positions.

---

## G28 / G30 — Go to Predefined Position

Moves the machine to a previously saved position.

```gcode
G28              ; go directly to saved G28 position
G28 X0 Y0        ; move to X0 Y0 first, then go to saved G28 position
```

- If **axis words are present**, the machine first moves to the intermediate position,
  then proceeds to the saved home position
- If **no axis words** are given, goes directly to the saved position
- Obeys current coordinate system, G92 offsets, and distance mode

> ⚠️ **G28 is NOT a homing command.**  
> Use `$H` to run the homing cycle.  
> G28 moves to a user-saved position stored via G28.1.

---

## G28.1 / G30.1 — Save Home Position

Saves the current machine position as the G28 or G30 home position.

```gcode
G28.1   ; save current position as G28 home
G30.1   ; save current position as G30 home
```

---

## G38.2 / G38.3 / G38.4 / G38.5 — Probing Cycles

Probing cycles move toward or away from a surface and detect contact via the probe pin.

> ⚠️ A probe pin must be defined in the firmware configuration.  
> If no probe pin is configured, all G38 commands will return an error.

### G38.2 — Probe Toward (Error on Fail)

```gcode
G38.2 Z-20 F100
```

- Moves toward target until probe triggers
- Generates **ALARM:4** if no contact occurs before reaching the target

### G38.3 — Probe Toward (No Error)

```gcode
G38.3 Z-20 F100
```

- Moves toward target until probe triggers
- Stops at target without alarm if no contact occurs

### G38.4 — Probe Away (Error on Fail)

```gcode
G38.4 Z10 F100
```

- Moves away from a triggered probe until it releases
- Generates **ALARM:5** if the probe does not release before reaching the target

### G38.5 — Probe Away (No Error)

```gcode
G38.5 Z10 F100
```

- Moves away from a triggered probe until it releases
- Stops at target without alarm if the probe does not release

> ⚠️ **Known firmware issue:** In the current version, G38.5 behaves
> identically to G38.4 (Probe Away with error on fail).
> The "no error" behavior is not yet active.

---

## G40 — Cancel Cutter Radius Compensation

Cancels cutter radius compensation.

```gcode
G40
```

> ⚠️ G41 and G42 (dynamic cutter compensation) are **NOT supported** in RabbitGRBL.  
> G40 is accepted for compatibility with G-code program headers.

---

## G43.1 / G49 — Tool Length Offset

### G43.1 — Dynamic Tool Length Offset

Applies a tool length offset dynamically using an axis word.

```gcode
G43.1 Z10
```

- Only the axis configured as `TOOL_LENGTH_OFFSET_AXIS` is valid
- No other axis words may be present in the same block
- The offset is added to all subsequent moves on the configured axis

### G49 — Cancel Tool Length Offset

Cancels the active tool length offset.

```gcode
G49
```

> ⚠️ G43 (table-based tool length offset) is **NOT supported**.  
> Only G43.1 (dynamic) and G49 (cancel) are available.

---

## G53 — Absolute Machine Coordinate Override

Moves in absolute machine coordinates for **one block only**.  
Valid only with **G0 or G1**.

```gcode
G53 G0 X0 Y0 Z0
```

> ⚠️ Using G53 with any motion mode other than G0/G1 causes an error.  
> G53 does not persist — it only applies to the block it appears in.

---

## G54 / G55 / G56 / G57 / G58 / G59 — Coordinate System Select

Selects the active work coordinate system (WCS).  
Each system stores an independent offset from machine zero.

| Command | Description |
|---------|-------------|
| G54 | Work Coordinate System 1 (default) |
| G55 | Work Coordinate System 2 |
| G56 | Work Coordinate System 3 |
| G57 | Work Coordinate System 4 |
| G58 | Work Coordinate System 5 |
| G59 | Work Coordinate System 6 |

```gcode
G55         ; switch to WCS 2
G0 X0 Y0    ; move to WCS 2 origin
```

- Coordinate system offsets are stored in non-volatile memory
- Use G10 to configure coordinate system values
- Changing the active coordinate system updates the WCO immediately

---

## G80 — Cancel Motion Mode

Cancels the current motion mode.  
No axis words are allowed when G80 is active.

```gcode
G80
```

---

## G90 / G91 — Distance Mode

| Command | Mode | Description |
|---------|------|-------------|
| G90 | Absolute | Coordinates are relative to WCS origin |
| G91 | Incremental | Coordinates are relative to current position |

```gcode
G90
G1 X100 Y50    ; move to absolute position X100 Y50

G91
G1 X10 Y5      ; move 10mm in X and 5mm in Y from current position
```

---

## G91.1 — Arc IJK Distance Mode

Forces I, J, K arc center offsets to be interpreted as **incremental** (relative to current position).  
This is the **only supported mode** in RabbitGRBL — G90.1 (absolute IJK) is not supported.

```gcode
G91.1
```

---

## G92 — Set Coordinate Offset

Sets a coordinate offset (G92 offset) relative to the current machine position.

```gcode
G92 X0 Y0
```

Formula used internally:
```
G92 = MPos - WCS - TLO - WPos
```

- At least one axis word is required
- Offset remains active until cleared with G92.1 or a system reset

### G92.1 — Reset Coordinate Offset

Clears all G92 offsets by zeroing the offset vector.

```gcode
G92.1
```

---

## G93 / G94 — Feed Rate Mode

| Command | Description |
|---------|-------------|
| G93 | Inverse time — F value = 1 / (time to complete move in minutes) |
| G94 | Units per minute — F value in mm/min or inches/min (default) |

### G94 — Units Per Minute

```gcode
G94
G1 X100 F300   ; move to X100 at 300 mm/min
```

### G93 — Inverse Time

```gcode
G93
G1 X100 F2.0   ; complete the move in 0.5 minutes (1/2.0)
```

- In G93 mode, **F word is mandatory** for every motion block
- F value resets to zero after each block in G93 mode

---

# M-Code Command Reference

## M0 — Program Pause

Pauses program execution. The buffer is flushed before pausing.  
Resume with the cycle start command.

```gcode
M0
```

---

## M2 / M30 — Program End

Ends the program and resets a subset of modal states to defaults.

```gcode
M2
M30
```

Upon completion, the following modal states are **reset to defaults**:

| Modal Group | Reset Value |
|-------------|-------------|
| Motion Mode | G1 — Linear |
| Plane Select | G17 — XY |
| Distance Mode | G90 — Absolute |
| Feed Rate Mode | G94 — Units/min |
| Coordinate System | G54 |
| Spindle | M5 — Off |
| Coolant | M9 — Off |

The following are **NOT reset**: F, S, T values and modal groups G4, G6, G8, G10, G13, G14, G15, M4, M5, M6.

- Spindle and coolant are **physically turned off** via hardware calls
- A `ProgramEnd` feedback message is sent to the host

---

## M3 / M4 / M5 — Spindle State

| Command | Description |
|---------|-------------|
| M3 | Spindle ON — clockwise |
| M4 | Spindle ON — counter-clockwise |
| M5 | Spindle OFF |

```gcode
M3 S12000   ; spindle ON clockwise at 12000 RPM
M5          ; spindle OFF
```

- `S` → Spindle speed in RPM
- **M4 requires either laser mode or a reversible spindle** to be configured —
  issuing M4 without this support causes an error
- Spindle state changes are always synchronized with the motion buffer

---

## M6 — Tool Change

```gcode
T2 M6
```

- `T` → Tool number (0–255)
- Executes the user-defined tool change routine if `USE_TOOL_CHANGE` is enabled
- Tool number is tracked but not automatically applied

---

## M7 / M8 / M9 — Coolant State

| Command | Description |
|---------|-------------|
| M7 | Mist coolant ON |
| M8 | Flood coolant ON |
| M9 | All coolant OFF |

```gcode
M8          ; flood coolant ON
M7          ; mist coolant ON (both can be active simultaneously)
M9          ; turn all coolants OFF
```

- M7 and M8 can be **active simultaneously** — they are independent bits in the coolant state
- M9 turns off **both** mist and flood at once
- There is no G-code command to turn them off individually —
  use real-time overrides for individual control
- M7 requires `COOLANT_MIST_PIN` to be defined in the firmware
- M8 requires `COOLANT_FLOOD_PIN` to be defined in the firmware

---

## M62 / M63 / M64 / M65 — Digital Output Control

Controls digital output pins directly from G-code.

| Command | Description |
|---------|-------------|
| M62 P{n} | Digital output ON — synchronized with motion buffer |
| M63 P{n} | Digital output OFF — synchronized with motion buffer |
| M64 P{n} | Digital output ON — immediate |
| M65 P{n} | Digital output OFF — immediate |

```gcode
M62 P0    ; turn ON digital pin 0, wait for buffer sync
M63 P1    ; turn OFF digital pin 1, wait for buffer sync
M64 P2    ; turn ON digital pin 2 immediately
M65 P3    ; turn OFF digital pin 3 immediately
```

- **Sync variants (M62/M63):** execution waits for the motion buffer to empty before applying
- **Immediate variants (M64/M65):** applied instantly without waiting for motion to complete
- **P word is mandatory** — omitting it causes an error
- Valid pin range: `P0` to `P3` — exceeding it causes an error

---

## M67 / M68 — Analog Output Control

| Command | Description |
|---------|-------------|
| M67 E{n} Q{value} | Analog output — synchronized with motion buffer |
| M68 E{n} Q{value} | Analog output — immediate |

```gcode
M67 E0 Q75.0   ; set analog output 0 to 75%, synced to motion
M68 E0 Q50.0   ; set analog output 0 to 50%, immediately
```

- `E` → Output channel (0–3)
- `Q` → Output value as a percentage (0.0–100.0), automatically clamped to valid range
- **Both E and Q words are mandatory** — omitting either causes an error
- Sync variant (M67) waits for the motion buffer to empty before applying

---

# Jogging

Jogging is triggered by prefixing the command with `$J=`.  
It allows manual moves without altering the G-code parser modal state.

```gcode
$J=G91 X10 F500        ; incremental jog 10mm in X at 500mm/min
$J=G90 G21 X50 F1000   ; absolute jog to X50 in mm at 1000mm/min
$J=G53 X0 Y0 F800      ; jog to machine coordinate X0 Y0
```

**Rules:**
- **F word is mandatory** — omitting it causes an error
- The parser always enforces **G94 (units per minute)** mode for jog moves
- Only the following modal commands are allowed within a jog block:

| Allowed | Description |
|---------|-------------|
| G90 / G91 | Distance mode |
| G20 / G21 | Units mode |
| G53 | Absolute machine coordinate override |

- The G-code **parser state is NOT updated** after a jog completes (except position),
  so all modal states remain unchanged for subsequent regular G-code blocks
- A jog can be cancelled at any time with the real-time command `0x85`
- Sequential jog targets are computed correctly from the previous jog position

---

# G-Code Execution Order

Within a single block, commands are executed in the following fixed order,
regardless of the order they appear in the line:

| Step | Action |
|------|--------|
| 1 | Comments (ignored) |
| 2 | Set feed rate mode (G93/G94) |
| 3 | Set feed rate (F) |
| 4 | Set spindle speed (S) |
| 5 | Select tool (T) |
| 6 | Change tool (M6) |
| 7 | Spindle control (M3/M4/M5) |
| 8 | Coolant control (M7/M8/M9) |
| 9 | Override control |
| 10 | Dwell (G4) |
| 11 | Set active plane (G17/G18/G19) |
| 12 | Set length units (G20/G21) |
| 13 | Cutter radius compensation (G40) |
| 14 | Tool length offset (G43.1/G49) |
| 15 | Coordinate system selection (G54–G59) |
| 16 | Set path control mode (G61) |
| 17 | Set distance mode (G90/G91) |
| 18 | Non-modal actions (G10/G28/G30/G92) |
| 19 | Motion (G0/G1/G2/G3/G38.x) |
| 20 | Program flow (M0/M2/M30) |

---

# Position and Coordinate System Reference

```
MPos = Machine Position (absolute, from homing)
WPos = Work Position (what the operator sees)

WPos = MPos - WCS - G92 - TLO

Where:
  WCS = Work Coordinate System offset (G54–G59, set via G10)
  G92 = G92 coordinate offset
  TLO = Tool Length Offset (G43.1)
```

---

# Important Notes

- Only **one command per modal group** can be active at a time —
  issuing two commands from the same group in one block causes a `ModalGroupViolation` error
- Motion commands **remain active** until replaced by another motion command
- **Line numbers** (N word) are optional and can be up to `10,000,000`
- **Tool numbers** (T word) are tracked but not automatically applied — range: 0–255
- Probe commands may generate:
  - `ALARM:4` — Probe failed to make contact (G38.2)
  - `ALARM:5` — Probe failed to release (G38.4)
- `G28` is **not** a homing command — use `$H` to perform the homing cycle
- **G41/G42** (cutter radius compensation) are not supported
- **G43** (table-based tool length offset) is not supported — use G43.1
- **G90.1** (absolute arc IJK mode) is not supported — only incremental IJK (G91.1)
- **G59.1, G59.2, G59.3** extended work coordinate systems are not supported
- **Canned cycles** (G81–G89) are not supported
- **Expression evaluation, variables, and macros** are not supported

---

# Unsupported Features

| Feature | Commands |
|---------|----------|
| Canned cycles | G81–G89 |
| Cutter radius compensation | G41, G42 |
| Table-based tool length offset | G43 |
| Absolute arc IJK mode | G90.1 |
| Extended coordinate systems | G59.1, G59.2, G59.3 |
| G92 offset cancel/restore | G92.2, G92.3 |
| Feed and speed override switches | M48, M49 |
| Return mode for canned cycles | G98, G99 |
| Exact path / continuous mode | G61.1, G64 |
| Expression evaluation | — |
| Variables | — |
| Macros | — |