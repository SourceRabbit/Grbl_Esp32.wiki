G-Code commands define how a CNC machine moves and behaves.  
RabbitGRBL follows the standard GRBL specification and executes commands deterministically.

Rabbit GRBL is a **modal controller**, meaning many commands remain active until replaced by another command in the same modal group.

---

# Modal Groups Overview

Only one command from each modal group can be active at a time.  
When a new command from the same group is issued, it replaces the previous one.

| Modal Group | Member Words | Default |
|-------------|--------------|---------|
| Motion Mode | [G0](#g0--rapid-positioning), [G1](#g1--linear-interpolation), [G2/G3](#g2--g3--circular-interpolation), [G38.2/G38.3/G38.4/G38.5](#g382--g383--g384--g385--probing-cycles), [G73](#g73--peck-drilling-chip-breaking), [G80](#g80--cancel-motion-mode), [G81](#g81--drilling-canned-cycle), [G83](#g83--peck-drilling-chip-removing) | G1 |
| Plane Select | [G17/G18/G19](#g17--g18--g19--plane-select) | G17 |
| Distance Mode | [G90/G91](#g90--g91--distance-mode) | G90 |
| Arc IJK Distance Mode | [G91.1](#g911--arc-ijk-distance-mode) | G91.1 |
| Feed Rate Mode | [G93/G94](#g93--g94--feed-rate-mode) | G94 |
| Units Mode | [G20/G21](#g20--g21--units-mode) | G21 |
| Cutter Radius Compensation | [G40](#g40--cancel-cutter-radius-compensation) | G40 |
| Tool Length Offset | [G43.1/G49](#g431--g49--tool-length-offset) | G49 |
| Coordinate System Select | [G54/G55/G56/G57/G58/G59](#g54--g55--g56--g57--g58--g59--coordinate-system-select) | G54 |
| Control Mode | G61 | G61 |
| Program Mode | [M0](#m0--program-pause), [M1](#m0--program-pause), [M2/M30](#m2--m30--program-end) | — |
| Spindle State | [M3/M4/M5](#m3--m4--m5--spindle-state) | M5 |
| Coolant State | [M7/M8/M9](#m7--m8--m9--coolant-state) | M9 |
| Tool Change | [M6](#m6--tool-change), [M61](#m61--set-current-tool) | — |
| User I/O Control | M62, M63, M64, M65, M67, M68<br>[(See User I/O Commands Page)](https://github.com/SourceRabbit/RabbitGRBL/wiki/User-I-O-Commands) | — |

---

# Non-Modal Commands Overview

Non-modal commands execute **once** and do not persist as modal state.  
Multiple non-modal commands cannot appear in the same block.

| Command | Description |
|---------|-------------|
| [G4](#g4--dwell) | Dwell — pause for P milliseconds |
| [G10 L2](#g10-l2--set-absolute-coordinate-values) | Set work coordinate system axis values |
| [G10 L20](#g10-l20--set-coordinate-system-at-current-position) | Set coordinate system at current position |
| [G28](#g28--g30--go-to-predefined-position) | Go to predefined home position 0 |
| [G28.1](#g281--g301--save-home-position) | Save current position as home 0 |
| [G30](#g28--g30--go-to-predefined-position) | Go to predefined home position 1 |
| [G30.1](#g281--g301--save-home-position) | Save current position as home 1 |
| [G53](#g53--absolute-machine-coordinate-override) | Move in absolute machine coordinates (one block only) |
| [G92](#g92--set-coordinate-offset) | Set coordinate offset |
| [G92.1](#g921--reset-coordinate-offset) | Clear coordinate offset |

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

## G73 — Peck Drilling (Chip Breaking)

G73 is a **chip-breaking** peck drilling canned cycle.  
The tool drills in incremental steps (pecks), retracting slightly after each peck to break chips,
but does **not** fully retract to the R plane between pecks.  
A full retract to R is performed only at the end of the cycle.

```gcode
G81 X10 Y10 Z-15 R2 F100     (first hole — defines Z, R, F)
G73 X10 Y10 Z-15 R2 Q3 F100  (first hole — defines Z, R, Q, F)
G73 X30 Y10                  (second hole at X30 Y10 — reuses Z, R, Q, F)
G73 X50 Y10                  (third hole at X50 Y10)
G80                          (cancel canned cycle)
```

### Parameters

| Word | Description | Required |
|------|-------------|----------|
| X, Y | Target hole position in the XY plane | Optional (modal repeat) |
| Z | Final drilling depth | Required on first call |
| R | Retract plane height (must be above Z) | Required on first call |
| Q | Peck increment — depth of each step (positive, mm or inches) | Required on first call |
| F | Feed rate | Required |
| P | Dwell time at final depth in seconds (e.g. `P0.5` = 500 ms) | Optional |

### Cycle Sequence (per hole)

1. **Rapid** to target XY at current Z
2. **Rapid** to R plane (if not already there)
3. **Loop** until final depth Z is reached:
   - **Feed** down by Q (clamped to Z on last peck)
   - If final depth reached:
     - Optional dwell (P)
     - **Rapid** retract to R plane → cycle ends
   - Otherwise:
     - **Rapid** up to previous peck level (`current_depth + Q`)
     - **Rapid** down slightly to `current_depth + 0.1 × Q` (chip-breaking retract)
4. Tool ends at R plane

### Modal Repeat

Once active, G73 persists as the motion mode.  
Subsequent blocks with only X/Y words repeat the cycle at the new position,
reusing the stored Z, R, Q, P, and F values.

Use [G80](#g80--cancel-motion-mode) to cancel the canned cycle.

> ⚠️ R must be strictly above Z — if R ≤ Z an error occurs.  
> Q must be greater than 0 — if Q ≤ 0 an error occurs.

---

## G80 — Cancel Motion Mode

Cancels the current motion mode (including any active canned cycle).  
No axis words are allowed when G80 is active.  
All stored canned cycle parameters (Z, R, Q, P) are cleared.

```gcode
G80
```

---

## G81 — Drilling Canned Cycle

G81 is a **simple drilling** canned cycle.  
The tool rapids to the target XY, feeds down to the drilling depth Z,
then rapids back to the retract plane R.

```gcode
G81 X10 Y10 Z-15 R2 F100   (first hole — defines Z, R, F)
G81 X30 Y10                (second hole at X30 Y10 — reuses Z, R, F)
G81 X50 Y10                (third hole at X50 Y10)
G80                        (cancel canned cycle)
```

### Parameters

| Word | Description | Required |
|------|-------------|----------|
| X, Y | Target hole position in the XY plane | Optional (modal repeat) |
| Z | Final drilling depth | Required on first call |
| R | Retract plane height (must be above Z) | Required on first call |
| F | Feed rate | Required |

### Cycle Sequence (per hole)

1. **Rapid** to target XY at current Z
2. **Rapid** to R plane (if not already there)
3. **Feed** to drilling depth Z
4. **Rapid** retract to R plane

### Modal Repeat

Once active, G81 persists as the motion mode.  
Subsequent blocks with only X/Y words repeat the cycle at the new position,
reusing the stored Z, R, and F values.

Use [G80](#g80--cancel-motion-mode) to cancel the canned cycle.

> ⚠️ R must be strictly above Z — if R ≤ Z an error occurs.

---

## G83 — Peck Drilling (Chip Removing)

G83 is a **full-retract** peck drilling canned cycle.  
The tool drills in incremental steps (pecks), **fully retracting to the R plane** after each peck
to clear chips before continuing.

```gcode
G83 X10 Y10 Z-15 R2 Q3 F100  (first hole — defines Z, R, Q, F)
G83 X30 Y10                  (second hole at X30 Y10 — reuses Z, R, Q, F)
G83 X50 Y10                  (third hole at X50 Y10)
G80                          (cancel canned cycle)
```

### Parameters

| Word | Description | Required |
|------|-------------|----------|
| X, Y | Target hole position in the XY plane | Optional (modal repeat) |
| Z | Final drilling depth | Required on first call |
| R | Retract plane height (must be above Z) | Required on first call |
| Q | Peck increment — depth of each step (positive, mm or inches) | Required on first call |
| F | Feed rate | Required |
| P | Dwell time at final depth in seconds (e.g. `P0.5` = 500 ms) | Optional |

### Cycle Sequence (per hole)

1. **Rapid** to target XY at current Z
2. **Rapid** to R plane (if not already there)
3. **Loop** until final depth Z is reached:
   - **Feed** down by Q (clamped to Z on last peck)
   - **Rapid** retract to R plane (full chip-clearing retract)
4. On the last peck only: optional dwell (P) before retracting
5. Tool ends at R plane

### Modal Repeat

Once active, G83 persists as the motion mode.  
Subsequent blocks with only X/Y words repeat the cycle at the new position,
reusing the stored Z, R, Q, P, and F values.

Use [G80](#g80--cancel-motion-mode) to cancel the canned cycle.

> ⚠️ R must be strictly above Z — if R ≤ Z an error occurs.  
> Q must be greater than 0 — if Q ≤ 0 an error occurs.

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

## M61 — Set Current Tool

Sets the current tool number **without performing a physical tool change**.  
Use this command when the tool is already in the spindle and only the firmware's
internal tool state needs to be updated.

```gcode
M61 Q2
```

### Parameters

| Word | Description | Range | Required |
|------|-------------|-------|----------|
| `Q` | Tool number to set as current | 0 – 255 | ✅ Yes |

### Examples

```gcode
M61 Q0    ; set tool 0 as current (no physical change)
M61 Q3    ; set tool 3 as current (no physical change)
M61 Q12   ; set tool 12 as current (no physical change)
```

### Behavior

- Updates the internal tool state to the specified `Q` value
- **No physical movement** is performed
- **No tool change routine** is triggered (unlike [M6](#m6--tool-change))
- After execution, the firmware sends a confirmation message to the host:
  ```
  [MSG:Info: Tool <n>]
  ```

### Errors

| Condition | Error |
|-----------|-------|
| `Q` word is missing | `GcodeValueWordMissing` |
| `Q` value is negative or greater than 255 | `GcodeMaxValueExceeded` |

### Difference Between M6 and M61

| Command | Description |
|---------|-------------|
| `T2 M6` | Executes a **physical tool change** routine and updates the tool number |
| `M61 Q2` | **Only updates** the internal tool number — no physical action, no routine triggered |

### Use Cases

- **After a manual tool change** — when the operator has already swapped the tool and only needs to inform the firmware
- **After a machine restart** — to restore the correct tool state without re-running the tool change routine
- **When resuming a program** — to synchronize the firmware tool state with the actual tool in the spindle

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

See [User I/O Commands Page](https://github.com/SourceRabbit/RabbitGRBL/wiki/User-I-O-Commands)

---

## M67 / M68 — Analog Output Control

Controls analog output pins directly from G-code.

See [User I/O Commands Page](https://github.com/SourceRabbit/RabbitGRBL/wiki/User-I-O-Commands)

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
| 19 | Motion (G0/G1/G2/G3/G38.x/G73/G81/G83) |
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
- **Expression evaluation, variables, and macros** are not supported
- **G73, G81, G83** support modal repeat — subsequent X/Y-only blocks reuse stored Z, R, Q, P values
- Use **G80** to cancel any active canned cycle and clear all stored cycle parameters

---

# Unsupported Features

| Feature | Commands |
|---------|----------|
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