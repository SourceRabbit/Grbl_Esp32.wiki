G-Code commands define how a CNC machine moves and behaves.  
RabbitGRBL follows the standard GRBL specification and executes commands deterministically.

GRBL is a **modal controller**, meaning many commands remain active until replaced by another command in the same modal group.

---

# Modal Groups Overview

Only one command from each modal group can be active at a time.

| Modal Group | Member Words |
|-------------|--------------|
| Motion Mode | G0, G1, G2, G3, G38.2, G38.3, G38.4, G38.5, G80 |
| Coordinate System Select | G54, G55, G56, G57, G58, G59 |
| Plane Select | G17, G18, G19 |
| Distance Mode | G90, G91 |
| Arc IJK Distance Mode | G91.1 |
| Feed Rate Mode | G93, G94 |
| Units Mode | G20, G21 |
| Cutter Radius Compensation | G40 |
| Tool Length Offset | G43.1, G49 |
| Program Mode | M0, M1, M2, M30 |
| Spindle State | M3, M4, M5 |
| Coolant State | M7, M8, M9 |

---

# Motion Mode

## G0 — Rapid Positioning

Moves at maximum machine rapid speed.

```gcode
G0 X100 Y50
```

- `G0` → Rapid motion  
- `X100 Y50` → Target coordinates  

---

## G1 — Linear Interpolation

Controlled feed motion.

```gcode
G1 X50 Y25 F300
```

- `G1` → Linear motion  
- `X50 Y25` → Target position  
- `F300` → Feed rate  

---

## G2 / G3 — Circular Interpolation

- `G2` → Clockwise arc  
- `G3` → Counter-clockwise arc  

```gcode
G17
G90
G0 X40 Y50
G2 X50 Y50 I5 J0
```

- `G17` → XY plane  
- `I5 J0` → Arc center offsets (always relative in GRBL)  

---

## G38.x — Probing Cycles

### G38.2 — Probe Toward (Error on Fail)

```gcode
G38.2 Z-20 F100
```

Generates alarm if no contact occurs.

---

### G38.3 — Probe Toward (No Error)

```gcode
G38.3 Z-20 F100
```

Stops at target if no contact, no alarm.

---

### G38.4 — Probe Away (Error on Fail)

```gcode
G38.4 Z10 F100
```

Fails if probe does not release.

---

### G38.5 — Probe Away (No Error)

```gcode
G38.5 Z10 F100
```

Stops at target without alarm.

---

## G80 — Cancel Motion Mode

Cancels current motion mode (primarily cancels probing cycle state).

---

# Coordinate System Select

Selects active work coordinate system.

| Command | Description |
|----------|------------|
| G54 | Work Coordinate 1 |
| G55 | Work Coordinate 2 |
| G56 | Work Coordinate 3 |
| G57 | Work Coordinate 4 |
| G58 | Work Coordinate 5 |
| G59 | Work Coordinate 6 |

Example:

```gcode
G54
```

---

# Plane Select

| Command | Plane |
|----------|--------|
| G17 | XY plane |
| G18 | ZX plane |
| G19 | YZ plane |

---

# Distance Mode

| Command | Mode |
|----------|------|
| G90 | Absolute positioning |
| G91 | Relative positioning |

---

# Arc IJK Distance Mode

## G91.1

Forces I, J, K arc offsets to be interpreted as incremental (relative).  
GRBL uses incremental arc offsets by default.

---

# Feed Rate Mode

| Command | Description |
|----------|------------|
| G93 | Inverse time feed rate |
| G94 | Units per minute feed rate |

GRBL typically operates in `G94`.

---

# Units Mode

| Command | Units |
|----------|--------|
| G20 | Inches |
| G21 | Millimeters |

---

# Cutter Radius Compensation

## G40

Cancels cutter radius compensation.  
(GRBL does not support G41/G42 dynamic cutter comp.)

---

# Tool Length Offset

## G43.1 — Dynamic Tool Length Offset

```gcode
G43.1 Z10
```

Applies tool length offset.

## G49 — Cancel Tool Length Offset

Cancels active tool length compensation.

---

# Program Mode (M Codes)

| Command | Description |
|----------|------------|
| M0 | Program pause |
| M1 | Optional pause |
| M2 | Program end |
| M30 | Program end and rewind |

---

# Spindle State

| Command | Description |
|----------|------------|
| M3 | Spindle ON (clockwise) |
| M4 | Spindle ON (counter-clockwise) |
| M5 | Spindle OFF |

Example:

```gcode
M3 S12000
```

- `S12000` → Spindle speed (RPM)

---

# Coolant State

| Command | Description |
|----------|------------|
| M7 | Mist coolant ON |
| M8 | Flood coolant ON |
| M9 | Coolant OFF |

---

# Important Notes

- Only one command per modal group can be active at a time.
- Motion commands remain active until replaced.
- Probe commands may generate:
  - `ALARM:4`
  - `ALARM:5`
- G28 is not a homing command (`$H` performs homing).
- GRBL executes commands deterministically and does not reinterpret G-code.

RabbitGRBL follows GRBL behavior strictly.