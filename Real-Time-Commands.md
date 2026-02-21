# Real-Time Commands – RabbitGRBL Reference

Real-Time Commands in RabbitGRBL are immediate firmware-level commands that:

- Are not buffered  
- Are not modal  
- Execute instantly  
- Can interrupt motion  

They are sent as single characters.

---

### ? — Status Report

**Description:**  
Requests the current machine status.

**Command Sent:**

```text
?
```

#### Reply (Typical):
```text
Idle|MPos:12.000,12.000,-22.000,0.000|FS:0,0|Pn:XYZA
```

#### Reply (Occasionally Includes WCO):
```text
Idle|MPos:12.000,12.000,-22.000,0.000|FS:0,0|Pn:XYZA|WCO:12.000,12.000,-22.000,0.000
```

#### Field Explanation:

- `Idle`, `Run`, `Hold`, `Alarm`, `Door` → Machine state  
- `MPos:` → Machine position (machine coordinate system)  
- `FS:` → Current Feed rate and Spindle speed (`F`,`S`)  
- `Pn:` → Active input pins  
- `WCO:` → Work Coordinate Offset  

#### About WCO

- `WCO` is **not included in every status report**
- It is transmitted periodically by the controller
- Used to reconstruct work position externally  

Relationship:

```text
WPos = MPos - WCO
```

RabbitGRBL always reports `MPos` deterministically.  
`WCO` is reported periodically when available.

#### Example Pin States

- `Pn:X` → X limit switch active  
- `Pn:Y` → Y limit switch active  
- `Pn:Z` → Z limit switch active  
- `Pn:A` → A limit switch active  
- `Pn:B` → B limit switch active  
- `Pn:C` → C limit switch active  
- `Pn:P` → Probe input  

---

### ~ — Cycle Start / Resume

**Description:**  
It releases the machine from Feed Hold (triggered by !) and continues the G-code execution safely from the point where it stopped.

**Command Sent:**

```text
~
```

Machine state changes to `Run`.

---

### ! — Feed Hold

**Description:**  
Places Rabbit GRBL into a suspend or HOLD state. If in motion, the machine will decelerate to a stop and then be suspended.
This command executes when Rabbit GRBL is in an IDLE, RUN, or JOG state. It is otherwise ignored.
If jogging, a feed hold will cancel the jog motion and flush all remaining jog motions in the planner buffer. 


**Command Sent:**

```text
!
```

---

### Ctrl + X — Soft Reset

**Character Sent:** ASCII 0x18

**Behavior:**

- Stops motion immediately  
- Clears planner buffer  
- Resets modal state  
- Machine position becomes undefined (homing required if enabled)  

---

### Feed Override

| Key (ASCII) | Function |
|-------------|----------|
| 0x90 | Reset feed override (100%) |
| 0x91 | Increase feed +10% |
| 0x92 | Decrease feed -10% |
| 0x93 | Increase feed +1% |
| 0x94 | Decrease feed -1% |

Effect visible in status report:

```text
Run|MPos:20.000,12.000,-22.000,0.000|FS:750,12000|Pn:
```

Feed adjusted in real time.

---

### Rapid Override

| Key (ASCII) | Function |
|-------------|----------|
| 0x95 | Reset rapid override |
| 0x96 | Set rapid to 50% |
| 0x97 | Set rapid to 25% |

Affects only `G0` motion speed.

---

### Spindle Override

| Key (ASCII) | Function |
|-------------|----------|
| 0x99 | Reset spindle override |
| 0x9A | Increase spindle speed |
| 0x9B | Decrease spindle speed |

Effect visible in status report:

```text
Run|MPos:22.000,12.000,-22.000,0.000|FS:500,15000|Pn:
```

Spindle speed adjusted in real time.

---


## Safety Note

- `!` is NOT a hardware emergency stop  
- `Ctrl+X` does NOT remove electrical power  
- Real-Time Commands affect firmware state only  
- Hardware E-STOP must physically cut power  