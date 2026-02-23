
When Rabbit GRBL encounters a problem while parsing or executing a command, it responds with an error message in the following format:

```
error:X
```

Where `X` is the numeric error code.

To get a full list of error codes directly from the controller, use the [`$E`](https://github.com/SourceRabbit/RabbitGRBL/wiki/Dollar-Commands#e--list-error-codes) command.

---

# Summary of Error Codes

| Code | Title | Description |
|------|-------|-------------|
| `0` | No error | No error has occurred. |
| `1` | Expected GCode command letter | A G-code command letter was expected but not found. |
| `2` | Bad GCode number format | A numeric value in the G-code block was formatted incorrectly. |
| `3` | Invalid $ statement | The `$` command is not recognized or is malformed. |
| `4` | Negative value | A negative value was provided where only positive values are allowed. |
| `5` | Setting disabled | The requested setting or feature is disabled in the firmware configuration. |
| `6` | Step pulse too short | The step pulse time is too short and may cause stepper driver issues. |
| `7` | Failed to read settings | Rabbit GRBL could not read settings from EEPROM. Defaults may have been loaded. |
| `8` | Command requires idle state | The command can only be executed when the controller is idle. |
| `9` | GCode cannot be executed in lock or alarm state | The controller is in ALARM or LOCK state. Use `$X` to clear or `$H` to home. |
| `10` | Soft limit error | A soft limit was violated during a motion command. |
| `11` | Line too long | The received G-code line exceeds the maximum buffer length. |
| `12` | Max step rate exceeded | The combination of steps/mm and feed rate exceeds the maximum step rate. |
| `13` | Check door | The door is open. Close the door before continuing. |
| `14` | Startup line too long | A stored startup block exceeds the maximum allowed length. |
| `15` | Max travel exceeded during jog | The jog command would exceed the machine travel limits. |
| `16` | Invalid jog command | The jog command is malformed or contains unsupported G-code. |
| `17` | Laser mode requires PWM output | Laser mode is enabled but the spindle output does not support PWM. |
| `18` | No Homing/Cycle defined in settings | A homing cycle was requested but no homing axes are configured. |
| `20` | Unsupported GCode command | The G-code command is not supported by Rabbit GRBL. |
| `21` | GCode modal group violation | Two conflicting G-code commands from the same modal group were used in one block. |
| `22` | GCode undefined feed rate | A motion command was issued without a feed rate defined. |
| `23` | GCode command value not integer | A G-code command requires an integer value but received a decimal. |
| `24` | GCode axis command conflict | Two conflicting axis commands were used in the same block. |
| `25` | GCode word repeated | A G-code word appeared more than once in the same block. |
| `26` | GCode no axis words | A motion command was issued without any axis words (X, Y, Z). |
| `27` | GCode invalid line number | The line number (`N`) value is invalid or out of range. |
| `28` | GCode value word missing | A required value word is missing from the G-code block. |
| `29` | GCode unsupported coordinate system | An unsupported work coordinate system was specified. |
| `30` | GCode G53 invalid motion mode | G53 was used with a motion mode other than G0 or G1. |
| `31` | GCode extra axis words | Axis words were provided but are not allowed for this command. |
| `32` | GCode no axis words in plane | The selected arc plane does not contain the required axis words. |
| `33` | GCode invalid target | The target position is invalid for the current motion command. |
| `34` | GCode arc radius error | The arc radius is too small or geometrically inconsistent. |
| `35` | GCode no offsets in plane | Arc offsets (I, J, K) are missing for the selected plane. |
| `36` | GCode unused words | One or more G-code words in the block were not used or recognized. |
| `37` | GCode G43 dynamic axis error | G43 tool length offset was used with an invalid or missing axis. |
| `38` | GCode max value exceeded | A G-code value exceeds the maximum allowed limit. |
| `39` | P param max exceeded | The `P` parameter value exceeds the maximum allowed value. |
| `80` | Number out of range for setting | The value provided for a `$` setting is outside the valid numeric range. |
| `81` | Invalid value for setting | The value provided for a `$` setting is invalid or of the wrong type. |
| `100` | Failed to store setting | Rabbit GRBL could not write the setting to EEPROM. |
| `101` | Failed to get setting status | Rabbit GRBL could not read the status of a setting from EEPROM. |

---

# Detailed Error Descriptions

## Errors 1–2 — G-Code Parsing Errors

These errors occur when Rabbit GRBL cannot parse the structure of a G-code block.

| Code | Title | Common Cause |
|------|-------|--------------|
| `1` | Expected GCode command letter | A block starts with a number or invalid character instead of a letter. |
| `2` | Bad GCode number format | A value like `X1.2.3` or `Fabc` was received. |

---

## Errors 3–7 — System & Settings Errors

These errors are related to `$` commands and controller settings.

| Code | Title | Common Cause |
|------|-------|--------------|
| `3` | Invalid $ statement | Unknown `$` command was sent. |
| `4` | Negative value | A negative feed rate or step value was provided. |
| `5` | Setting disabled | Feature is not enabled in firmware. |
| `6` | Step pulse too short | `$0` (step pulse time) is set too low. |
| `7` | Failed to read settings | EEPROM may be corrupted. Try `$RST=*`. |

---

## Errors 8–9 — Controller State Errors

These errors occur when a command is sent at the wrong time.

| Code | Title | How to Resolve |
|------|-------|----------------|
| `8` | Command requires idle state | Wait for the current job to finish or perform a soft reset (`Ctrl+X`). |
| `9` | GCode locked — alarm or lock state | Run `$H` to home, or `$X` to force-clear the alarm. |

---

## Errors 10–18 — Motion & Configuration Errors

These errors are related to motion limits and firmware configuration.

| Code | Title | Common Cause |
|------|-------|--------------|
| `10` | Soft limit error | A move would exceed the soft limit boundaries. |
| `11` | Line too long | The G-code line is too long. Split it into shorter blocks. |
| `12` | Max step rate exceeded | Reduce feed rate or increase `$0` (step pulse time). |
| `13` | Check door | Door is open. Close and resume. |
| `15` | Max travel exceeded during jog | Jog distance exceeds machine travel.
