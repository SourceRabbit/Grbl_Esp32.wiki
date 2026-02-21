# G-Code Commands

G-Code commands define how a CNC machine moves and behaves.  
RabbitGRBL follows the standard GRBL G-Code specification and executes commands deterministically.

This page covers commonly used motion and positioning commands.

---

# Motion Commands

## G0 — Rapid Positioning

**Description:**  
Rapid positioning move without cutting.

**Behavior:**  
Moves the tool to the specified coordinates at the machine's maximum rapid speed.

**Example:**

```gcode
G0 X100 Y50
```

**Parameter Explanation:**

- `G0` → Rapid positioning command  
- `X100` → Target position on X-axis (100 units)  
- `Y50` → Target position on Y-axis (50 units)  

Moves the tool to X100 Y50 without applying feed rate.

---

## G1 — Linear Interpolation (Feed Move)

**Description:**  
Linear move with controlled feed rate.

**Behavior:**  
Moves in a straight line using the programmed feed rate (F).

**Example:**

```gcode
G1 X50 Y25 F300
```

**Parameter Explanation:**

- `G1` → Linear interpolation (cutting move)  
- `X50` → Target X position  
- `Y25` → Target Y position  
- `F300` → Feed rate (300 units per minute)  

---

## G2 — Clockwise Arc

**Description:**  
Clockwise circular interpolation.

**Important (GRBL behavior):**

- `I` and `J` are **always relative offsets from the start point**
- Arc calculation depends on:
  - Current position (start point)
  - End point (X/Y)
  - Center offsets (I/J)
  - Active plane (G17/G18/G19)

**Example (fully defined):**

```gcode
G17
G90
G0 X40 Y50
G2 X50 Y50 I5 J0
```

**Parameter Explanation:**

- `G17` → Select XY plane  
- `G90` → Absolute positioning mode  
- `G0 X40 Y50` → Move to arc start point  
- `G2` → Clockwise arc  
- `X50 Y50` → Arc end point  
- `I5` → X offset from start point to arc center  
- `J0` → Y offset from start point to arc center  

---

## G3 — Counter-Clockwise Arc

**Description:**  
Counter-clockwise circular interpolation.

**Example:**

```gcode
G17
G90
G0 X40 Y50
G3 X50 Y50 I5 J0
```

**Parameter Explanation:**

- `G3` → Counter-clockwise arc  
- `X50 Y50` → Arc end point  
- `I5` → X offset to center  
- `J0` → Y offset to center  

---

## G4 — Dwell

**Description:**  
Pauses execution for a specified time.

**Example:**

```gcode
G4 P2
```

**Parameter Explanation:**

- `G4` → Dwell command  
- `P2` → Pause duration (2 seconds in GRBL)  

---

# Plane Selection

## G17 / G18 / G19

Selects the active machining plane:

| Command | Plane |
|----------|--------|
| G17 | XY plane |
| G18 | ZX plane |
| G19 | YZ plane |

**Example:**

```gcode
G17
```

- `G17` → Select XY plane for arc calculations  

---

# Units

## G20 / G21

| Command | Units |
|----------|--------|
| G20 | Inches |
| G21 | Millimeters |

**Example:**

```gcode
G21
```

- `G21` → Set units to millimeters  

---

# Positioning Modes

## G90 — Absolute Positioning

```gcode
G90
```

- `G90` → Coordinates are interpreted as absolute values

## G91 — Relative Positioning

```gcode
G91
```

- `G91` → Coordinates are interpreted relative to current position

---

# Stored Position Commands

## G28 — Go to Stored G28 Position

**Description:**  
Moves the machine to the predefined G28 position stored in the controller.

**Important:**

- The G28 position is stored in **machine coordinates**
- It is NOT the same as the homing command (`$H`)
- The position must be previously defined using `G28.1`

**Example:**

```gcode
G28
```

**Parameter Explanation:**

- `G28` → Move to stored G28 machine position  

---

## G28.1 — Set G28 Position

**Description:**  
Stores the current machine position as the G28 position.

**Example:**

```gcode
G28.1
```

**Parameter Explanation:**

- `G28.1` → Save current machine position as G28 reference  

After executing `G28.1`, calling `G28` will return the machine to that saved location.

---

# Coordinate System Command

## G92 — Set Current Position

**Description:**  
Defines the current position as a new coordinate reference.

**Example:**

```gcode
G92 X0 Y0 Z0
```

**Parameter Explanation:**

- `G92` → Set current position  
- `X0` → Set current X as 0  
- `Y0` → Set current Y as 0  
- `Z0` → Set current Z as 0  

---

# RabbitGRBL Motion Behavior

RabbitGRBL:

- Executes G-Code deterministically  
- Does not reinterpret or modify commands  
- Follows GRBL motion planning rules  
- Executes exactly what is parsed  

Machine behavior depends on:

- GRBL firmware configuration  
- Machine calibration (steps/mm)  
- Feed rate and acceleration limits  
- Mechanical condition  

---

# Important Notes

- G28 is NOT a homing command  
- Homing in GRBL is performed with: `$H`  
- G-Code execution depends on modal state (plane, units, positioning mode)  

Correct CAM post-processing is essential for predictable CNC behavior.