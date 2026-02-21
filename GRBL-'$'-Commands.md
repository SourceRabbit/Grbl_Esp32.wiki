The `$` commands in **Rabbit GRBL** are special system-level commands used to read and modify settings, view controller state, run homing cycles, store startup blocks, and perform configuration actions.  
They are **not G-code** and execute immediately when received.

To view available system commands, open a serial terminal and type:

```
$
```

Rabbit GRBL will respond with a help list of all `$` commands.

---

# 📋 Summary of `$` Commands

| Command | Description |
|---------|-------------|
| `$$` | View all Rabbit Grbl settings |
| `$x=val` | Change a Rabbit Grbl setting |
| `$#` | View G-code parameters (offsets, probe data) |
| `$G` | View G-code parser modal state |
| `$I` | View build info string |
| `$N` | View startup blocks |
| `$Nx=line` | Save a startup block |
| `$C` | Check G-code mode (no movement) |
| `$X` | Kill alarm lock |
| `$H` | Run homing cycle |
| `$J=line` | Execute jog command |
| `$RST=$` | Restore settings to defaults |
| `$RST=#` | Clear work coordinate offsets |
| `$RST=*` | Factory reset Rabbit Grbl EEPROM |
| `$SLP` | Enter sleep mode |

---

# Detailed Command Descriptions

## `$$` — View Rabbit Grbl Settings
Prints all configuration settings (steps/mm, max rate, acceleration, limits, etc.).  
Values are stored in EEPROM and persist across power cycles.

---

## `$x=val` — Write Setting
Writes a value to a setting.  
Example:

```
$100=80
```

Sets X-axis steps/mm to 80.

---

## `$#` — View G-Code Parameters
Displays stored coordinate offsets and system values:

- G54–G59 work coordinate offsets  
- G28/G30 stored positions  
- G92 offset  
- Tool length offset (`TLO`)  
- Last probe position (`PRB`)

Example response:

```
[G54:0.000,0.000,0.000]
[PRB:10.000,5.000,-2.000:1]
```

---

## `$G` — View Parser State
Shows all currently active G-code modal states.

Example:

```
[GC:G0 G54 G17 G21 G90 G94 M5 M9 T0 F500 S0]
```

---

## `$I` — View Build Info
Prints firmware version and optional custom identifier.

To set an identifier:

```
$I=MYMACHINE
```

---

## `$N` — View Startup Blocks
Shows stored startup lines executed automatically on reset.

Example:

```
$N0=
$N1=
```

---

## `$Nx=line` — Save Startup Block
Stores a G-code line to run at startup.

Example:

```
$N0=G20 G17 G54
```

⚠️ **Do NOT store motion commands (G0/G1/etc.).**  
They will run after reset and may cause unintended movement.

---

## `$C` — Check G-Code Mode
Processes incoming G-code **without moving the machine**.  
Useful for validating programs and catching errors.

Turning off check mode triggers an automatic soft reset.

---

## `$X` — Kill Alarm Lock
Clears an alarm lock state so movement commands can be executed again.  
Used after limit switch triggers, lost position errors, etc.

---

## `$H` — Run Homing Cycle
Starts the homing routine to establish machine coordinates.  
Required if homing is enabled.

---

## `$J=line` — Jog Mode
Executes a real-time jog movement.

Example:

```
$J=G91 X5 F200
```

Notes:

- Jog commands do **not** modify modal state.
- Can be cancelled with real-time commands (`!`, jog cancel, etc.).
- Soft-limit violations return an error but do not trigger an ALARM.

---

## `$RST=$` — Restore Rabbit Grbl Settings
Resets all `$$` settings to their compiled defaults.

## `$RST=#` — Clear Offsets
Clears all `$#` coordinate offsets (G54–G59, G28, G30, G92, TLO, PRB).

## `$RST=*` — Full EEPROM Reset
Clears all settings, offsets, startup lines, and the build info string.

---

## `$SLP` — Sleep Mode
De-energizes stepper motors, spindle, and coolant.  
Rabbit Grbl will enter ALARM state when woken via reset or power cycle.

---

# Notes

- `$` commands are *configuration* or *state* commands — not motion commands.
- Real-time commands (`~`, `!`, `?`, `Ctrl+X`) are completely separate from `$` commands.
- Startup blocks do not execute if Rabbit Grbl powers up in ALARM state.
