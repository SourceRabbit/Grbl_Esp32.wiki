Settings are options that affect the behavior of Rabbit_Grbl. They maintain their values when power is off, so when you change a value, the new value persists across reboots and power cycles. 

## Grbl settings
To view the Grbl settings, type `$$` and press enter after connecting to Grbl. Grbl should respond with a list of the current system settings, as shown in the example below. 

| Settings and sample values | Description |
| --- | --- |
| $0=10        | [Step pulse, microseconds](#0--step-pulse-microseconds)             |
| $1=25        | [Step idle delay, milliseconds](#1---step-idle-delay-milliseconds)  |
| $2=0         | [Step port invert, mask](#2--step-port-invert-mask)                 |
| $3=0         | [Direction port invert, mask](#3--direction-port-invert-mask)       |
| $4=0         | [Step enable invert, boolean](#4---step-enable-invert-boolean)      |
| $5=0         | [Limit pins invert, boolean](#5----limit-pins-invert-boolean)       |
| $6=0         | [Probe pin invert, boolean](#6----probe-pin-invert-boolean)         |
| $10=1        | [Status report, mask](#10---status-report-mask)                     |
| $11=0.010    | [Junction deviation, mm](#11---junction-deviation-mm)               |
| $12=0.002    | [Arc tolerance, mm](#12--arc-tolerance-mm)                          |
| $13=0        | [Report inches, boolean](#13---report-inches-boolean)               |
| $20=0        | [Soft limits, boolean](#20---soft-limits-boolean)                   |
| $21=0        | [Hard limits, boolean](#21---hard-limits-boolean)                   |
| $22=1        | [Homing cycle, boolean](#22---homing-cycle-boolean)                 |
| $23=0        | [Homing dir invert, mask](#23---homing-dir-invert-mask)             |
| $24=25.000   | [Homing feed, mm/min](#24---homing-feed-mmmin)                      |
| $25=500.000  | [Homing seek, mm/min](#25---homing-seek-mmmin)                      |
| $26=250      | [Homing debounce, milliseconds](#26---homing-debounce-milliseconds) |
| $27=1.000    | [Homing pull-off, mm](#27---homing-pull-off-mm)                     |
| $30=1000.    | [Max spindle speed, RPM](#30---max-spindle-speed-rpm)               |
| $31=0.       | [Min spindle speed, RPM](#31---min-spindle-speed-rpm)               |
| $32=0        | [Laser mode, boolean](#32---laser-mode-boolean)                     |
| $100=250.000 | X steps/mm                                                          |
| $101=250.000 | Y steps/mm                                                          |
| $102=250.000 | Z steps/mm                                                          |
| $103=250.000 | A steps/mm                                                          |
| $104=250.000 | B steps/mm                                                          |
| $105=250.000 | C steps/mm                                                          |
| $110=500.000 | X Max rate, mm/min                                                  |
| $111=500.000 | Y Max rate, mm/min                                                  |
| $112=500.000 | Z Max rate, mm/min                                                  |
| $113=500.000 | A Max rate, mm/min                                                  |
| $114=500.000 | B Max rate, mm/min                                                  |
| $115=500.000 | C Max rate, mm/min                                                  |
| $120=10.000  | X Acceleration, mm/sec^2                                            |
| $121=10.000  | Y Acceleration, mm/sec^2                                            |
| $122=10.000  | Z Acceleration, mm/sec^2                                            |
| $123=10.000  | A Acceleration, mm/sec^2                                            |
| $124=10.000  | B Acceleration, mm/sec^2                                            |
| $125=10.000  | C Acceleration, mm/sec^2                                            |
| $130=200.000 | X Max travel, mm                                                    |
| $131=200.000 | Y Max travel, mm                                                    |
| $132=200.000 | Z Max travel, mm                                                    |
| $133=200.000 | A Max travel, mm                                                    |
| $134=200.000 | B Max travel, mm                                                    |
| $135=200.000 | C Max travel, mm                                                    |

### $0 – Step pulse, microseconds

Stepper drivers are rated for a certain minimum step pulse length. Check the data sheet or just try some numbers. You want the shortest pulses the stepper drivers can reliably recognize. If the pulses are too long, you might run into trouble when running the system at very high feed and pulse rates, because the step pulses can begin to overlap each other. We recommend something around 10 microseconds, which is the default value.


## Extended Grbl settings



------