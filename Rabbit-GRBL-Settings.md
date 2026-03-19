Settings are options that affect the behavior of Rabbit GRBL. They maintain their values when power is off, so when you change a value, the new value persists across reboots and power cycles.

You can change any setting at any time by sending:
```
$ID=VALUE
```

For example:

```
$100=250.000
```

Settings are stored in non-volatile memory, meaning their values are preserved even when power is turned off. 
Any change you make will persist across reboots and power cycles.

To view the Rabbit GRBL settings, send the `$$` command to Rabbit GRBL. Rabbit GRBL should respond with a list of the current system settings, as shown in the table below.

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
| $33=5000     | [Spindle PWM Frequency](#33---spindle-pwm-frequency)                |
| $34=0        | [Spindle PWM Off](#34---spindle-pwm-off)                            |
| $35=0        | [Spindle PWM Min](#35---spindle-pwm-min)                            |
| $36=100      | [Spindle PWM Max](#36---spindle-pwm-max)                            |
| $37=0.0      | [Spindle Spin Up Delay in seconds](#37---spindle-spin-up-delay-in-seconds)|
| $38=0.0      | [Spindle Spin Down Delay in seconds](#38---spindle-spin-down-delay-in-seconds)|
| $50=0        | [Axis homing order of the 1st homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $51=0        | [Axis homing order of the 2nd homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $52=0        | [Axis homing order of the 3rd homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $53=0        | [Axis homing order of the 4th homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $54=0        | [Axis homing order of the 5th homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $55=0        | [Axis homing order of the 6th homing sequence step](#50-51-52-53-54-and-55---axis-homing-order-mask)|
| $60=0.0      | [Flood Coolant start delay in seconds](#60---flood-coolant-start-delay-in-seconds)|
| $61=0.0      | [Mist Coolant start delay in seconds](#61---mist-coolant-start-delay-in-seconds)|
| $73=0        | [WiFi Mode](#73---wifi-mode)                                        |
| $74=         | [WiFi SSID](#74---wifi-ssid)                                        |
| $75=         | [WiFi Password](#75---wifi-password)                                |
| $100=250.000 | [X steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $101=250.000 | [Y steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $102=250.000 | [Z steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $103=250.000 | [A steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $104=250.000 | [B steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $105=250.000 | [C steps/mm](#100-101-102-103-104-and-105--xyzabc-stepsmm)          |
| $110=500.000 | [X Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $111=500.000 | [Y Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $112=500.000 | [Z Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $113=500.000 | [A Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $114=500.000 | [B Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $115=500.000 | [C Max rate, mm/min](#110-111-112-113-114-and-115--xyzabc-max-rate-mmmin)|
| $120=10.000  | [X Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $121=10.000  | [Y Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $122=10.000  | [Z Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $123=10.000  | [A Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $124=10.000  | [B Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $125=10.000  | [C Acceleration, mm/sec^2](#120-121-122-123-124-and-125--xyzabc-acceleration-mmsec2)|
| $130=200.000 | [X Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $131=200.000 | [Y Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $132=200.000 | [Z Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $133=200.000 | [A Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $134=200.000 | [B Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $135=200.000 | [C Max travel, mm](#130-131-132-133-134-and-135-xyzabc-max-travel-mm)|
| $180=0.000 | [X Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|
| $181=0.000 | [Y Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|
| $182=0.000 | [Z Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|
| $183=0.000 | [A Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|
| $184=0.000 | [B Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|
| $185=0.000 | [C Axis Backlash, mm](#180-181-182-183-184-and-185-xyzabc-backlash-mm-or-degrees)|

---

### $0 – Step pulse, microseconds

Stepper drivers are rated for a certain minimum step pulse length. Check the data sheet or just try some numbers. You want the shortest pulses the stepper drivers can reliably recognize. If the pulses are too long, you might run into trouble when running the system at very high feed and pulse rates, because the step pulses can begin to overlap each other. We recommend something around 10 microseconds, which is the default value.

------

### $1 - Step idle delay, milliseconds

Every time your steppers complete a motion and come to a stop, Grbl will delay disabling the steppers by this value. **OR**, you can always keep your axes enabled (powered so as to hold position) by setting this value to the maximum 255 milliseconds. Again, just to repeat, you can keep all axes always enabled by setting `$1=255`.

The stepper idle lock time is the time length Grbl will keep the steppers locked before disabling. Depending on the system, you can set this to zero and disable it. On others, you may need 25-50 milliseconds to make sure your axes come to a complete stop before disabling. This is to help account for machine motors that do not like to be left on for long periods of time without doing something. Also, keep in mind that some stepper drivers don't remember which micro step they stopped on, so when you re-enable, you may witness some 'lost' steps due to this. In this case, just keep your steppers enabled via `$1=255`.

------

### $2 – Step port invert, mask

This setting inverts the step pulse signal. By default, a step signal starts at normal-low and goes high upon a step pulse event. After a step pulse time set by `$0`, the pin resets to low, until the next step pulse event. When inverted, the step pulse behavior switches from normal-high, to low during the pulse, and back to high. Most users will not need to use this setting, but this can be useful for certain CNC-stepper drivers that have peculiar requirements. For example, an artificial delay between the direction pin and step pulse can be created by inverting the step pin.

This invert mask setting is a value which stores the axes to invert as bit flags. You really don't need to completely understand how it works. You simply need to enter the settings value for the axes you want to invert. For example, if you want to invert the X and Z axes, you'd send `$2=5` to Grbl and the setting should now read `$2=5 (step port invert mask:00000101)`.

| Setting Value | Mask (Binary) | Invert X | Invert Y | Invert Z | Invert A | Invert B | Invert C |
|:-------------:|:-------------:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0  | 000000 | N | N | N | N | N | N |
| 1  | 000001 | Y | N | N | N | N | N |
| 2  | 000010 | N | Y | N | N | N | N |
| 3  | 000011 | Y | Y | N | N | N | N |
| 4  | 000100 | N | N | Y | N | N | N |
| 5  | 000101 | Y | N | Y | N | N | N |
| 6  | 000110 | N | Y | Y | N | N | N |
| 7  | 000111 | Y | Y | Y | N | N | N |
| 8  | 001000 | N | N | N | Y | N | N |
| 16 | 010000 | N | N | N | N | Y | N |
| 32 | 100000 | N | N | N | N | N | Y |
| 63 | 111111 | Y | Y | Y | Y | Y | Y |

------

### $3 – Direction port invert, mask

This setting inverts the direction signal for each axis. By default, Grbl assumes that the axes move in a positive direction when the direction pin signal is low, and a negative direction when the pin is high. Often, axes don't move this way with some machines. This setting will invert the direction pin signal for those axes that move the opposite way.

This invert mask setting works exactly like the step port invert mask and stores which axes to invert as bit flags. To configure this setting, you simply need to send the value for the axes you want to invert. Use the table above. For example, if want to invert the Y axis direction only, you'd send `$3=2` to Grbl and the setting should now read `$3=2 (dir port invert mask:00000010)`

------

### $4 - Step enable invert, boolean

By default, the stepper enable pin is high to disable and low to enable. If your setup needs the opposite, just invert the stepper enable pin by typing `$4=1`. Disable with `$4=0`. (May need a power cycle to load the change.)

------

### $5 -  Limit pins invert, boolean

By default, the limit pins are held normally-high with the Arduino's internal pull-up resistor. When a limit pin is low, Grbl interprets this as triggered. For the opposite behavior, just invert the limit pins by typing `$5=1`. Disable with `$5=0`. You may need a power cycle to load the change.

NOTE: For more advanced usage, the internal pull-up resistor on the limit pins may be disabled in config.h.

------

### $6 -  Probe pin invert, boolean

By default, the probe pin is held normally-high with the Arduino's internal pull-up resistor. When the probe pin is low, Grbl interprets this as triggered. For the opposite behavior, just invert the probe pin by typing `$6=1`. Disable with `$6=0`. You may need a power cycle to load the change.

------

### $10 - Status report, mask

This setting determines what Grbl real-time data it reports back to the user when a '?' status report is sent. This data includes current run state, real-time position, real-time feed rate, pin states, current override values, buffer states, and the g-code line number currently executing (if enabled through compile-time options).

By default, the new report implementation in Grbl v1.1+ will include just about everything in the standard status report. A lot of the data is hidden and will appear only if it changes. This increases efficiency dramatically over of the old report style and allows you to get faster updates and still get more data about your machine. The interface documentation outlines how it works and most of it applies only to GUI developers or the curious.

To keep things simple and consistent, Grbl v1.1 has only two reporting options. These are primarily here just for users and developers to help set things up.

- Position type may be specified to show either machine position (`MPos:`)  or work position (`WPos:`), but no longer both at the same time. Enabling work position is useful in certain scenarios when Grbl is being directly interacted with through a serial terminal, but _machine position reporting should be used by default._
- Usage data of Grbl's planner and serial RX buffers may be enabled. This shows the number of blocks or bytes available in the respective buffers. This is generally used to helps determine how Grbl is performing when testing out a streaming interface. _This should be disabled by default._

Use the table below enables and disable reporting options. Simply add the values listed of what you'd like to enable, then save it by sending Grbl your setting value. For example, the default report with machine position and no buffer data reports setting is `$10=1`. If work position and buffer data are desired, the setting will be `$10=2`.

| Report Type | Value | Description |
|:-------------:|:----:|:----:|
| Position Type | 0 | Enable `WPos:` Disable `MPos:`. |
| Position Type | 1 | Enable `MPos:`. Disable `WPos:`. |
| Buffer Data | 2 | Enabled `Buf:` field appears with planner and serial RX available buffer.

------

### $11 - Junction deviation, mm

Junction deviation is used by the acceleration manager to determine how fast it can move through line segment junctions of a G-code program path. For example, if the G-code path has a sharp 10 degree turn coming up and the machine is moving at full speed, this setting helps determine how much the machine needs to slow down to safely go through the corner without losing steps.

How we calculate it is a bit complicated, but, in general, higher values gives faster motion through corners, while increasing the risk of losing steps and positioning. Lower values makes the acceleration manager more careful and will lead to careful and slower cornering. So if you run into problems where your machine tries to take a corner too fast, *decrease* this value to make it slow down when entering corners. If you want your machine to move faster through junctions, *increase* this value to speed it up. For curious people, hit this [link](http://t.co/KQ5BvueY) to read about Grbl's cornering algorithm, which accounts for both velocity and junction angle with a very simple, efficient, and robust method.

------

### $12 – Arc tolerance, mm

Grbl renders G2/G3 circles, arcs, and helices by subdividing them into teeny tiny lines, such that the arc tracing accuracy is never below this value. You will probably never need to adjust this setting, since `0.002mm` is well below the accuracy of most all CNC machines. But if you find that your circles are too crude or arc tracing is performing slowly, adjust this setting. Lower values give higher precision but may lead to performance issues by overloading Grbl with too many tiny lines. Alternately, higher values traces to a lower precision, but can speed up arc performance since Grbl has fewer lines to deal with.

For the curious, arc tolerance is defined as the maximum perpendicular distance from a line segment with its end points lying on the arc, aka a chord. With some basic geometry, we solve for the length of the line segments to trace the arc that satisfies this setting. Modeling arcs in this way is great, because the arc line segments automatically adjust and scale with length to ensure optimum arc tracing performance, while never losing accuracy.

------

### $13 - Report inches, boolean

Rabbit GRBL has a real-time positioning reporting feature to provide a user feedback on where the machine is exactly at that time, as well as, parameters for coordinate offsets and probing. By default, it is set to report in mm, but by sending a `$13=1` command, you send this boolean flag to true and these reporting features will now report in inches. `$13=0` to set back to mm.

------

### $20 - Soft limits, boolean

Soft limits is a safety feature to help prevent your machine from traveling too far and beyond the limits of travel, crashing or breaking something expensive. It works by knowing the maximum travel limits for each axis and where Grbl is in machine coordinates. Whenever a new G-code motion is sent to Rabbit GRBL, it checks whether or not you accidentally have exceeded your machine space. If you do, Grbl will issue an immediate feed hold wherever it is, shutdown the spindle and coolant, and then set the system alarm indicating the problem. Machine position will be retained afterwards, since it's not due to an immediate forced stop like hard limits.

NOTE: Soft limits requires homing to be enabled and accurate axis maximum travel settings, because Grbl needs to know where it is. `$20=1` to enable, and `$20=0` to disable.

------

### $21 - Hard limits, boolean

Hard limit work basically the same as soft limits, but use physical switches instead. Basically you wire up some switches (mechanical, magnetic, or optical) near the end of travel of each axes, or where ever you feel that there might be trouble if your program moves too far to where it shouldn't. When the switch triggers, it will immediately halt all motion, shutdown the coolant and spindle (if connected), and go into alarm mode, which forces you to check your machine and reset everything.

To use hard limits with Grbl, the limit pins are held high with an internal pull-up resistor, so all you have to do is wire in a normally-open switch with the pin and ground and enable hard limits with `$21=1`. (Disable with `$21=0`.) We strongly advise taking electric interference prevention measures. If you want a limit for both ends of travel of one axes, just wire in two switches in parallel with the pin and ground, so if either one of them trips, it triggers the hard limit.

Keep in mind, that a hard limit event is considered to be critical event, where steppers immediately stop and will have likely have lost steps. Grbl doesn't have any feedback on position, so it can't guarantee it has any idea where it is. So, if a hard limit is triggered, Grbl will go into an infinite loop ALARM mode, giving you a chance to check your machine and forcing you to reset Grbl. Remember it's a purely a safety feature.

------

### $22 - Homing cycle, boolean

Ahh, homing. For those just initiated into CNC, the homing cycle is used to accurately and precisely locate a known and consistent position on a machine every time you start up your Grbl between sessions. In other words, you know exactly where you are at any given time, every time. Say you start machining something or are about to start the next step in a job and the power goes out, you re-start Grbl and Grbl has no idea where it is due to steppers being open-loop control. You're left with the task of figuring out where you are. If you have homing, you always have the machine zero reference point to locate from, so all you have to do is run the homing cycle and resume where you left off.

To set up the homing cycle for Grbl, you need to have limit switches in a fixed position that won't get bumped or moved, or else your reference point gets messed up. Usually they are setup in the farthest point in +x, +y, +z of each axes. Wire your limit switches in with the limit pins, add a recommended RC-filter to help reduce electrical noise, and enable homing. If you're curious, you can use your limit switches for both hard limits AND homing. They play nice with each other.

Prior to trying the homing cycle for the first time, make sure you have setup everything correctly, otherwise homing may behave strangely. First, ensure your machine axes are moving in the correct directions per Cartesian coordinates (right-hand rule). If not, fix it with the `$3` direction invert setting. Second, ensure your limit switch pins are not showing as 'triggered' in Grbl's status reports. If are, check your wiring and settings. Finally, ensure your `$13x` max travel settings are somewhat accurate (within 20%), because Grbl uses these values to determine how far it should search for the homing switches.

By default, Grbl's homing cycle moves the Z-axis positive first to clear the workspace and then moves both the X and Y-axes at the same time in the positive direction. To set up how your homing cycle behaves, there are more Grbl settings down the page describing what they do (and compile-time options as well.)

Also, one more thing to note, when homing is enabled. Grbl will lock out all G-code commands until you perform a homing cycle. Meaning no axes motions, unless the lock is disabled ($X) but more on that later. Most, if not all CNC controllers, do something similar, as it is mostly a safety feature to prevent users from making a positioning mistake, which is very easy to do and be saddened when a mistake ruins a part. If you find this annoying or find any weird bugs, please let us know and we'll try to work on it so everyone is happy. :)

NOTE: Check out config.h for more homing options for advanced users. You can disable the homing lockout at startup, configure which axes move first during a homing cycle and in what order, and more.

------

### $23 - Homing dir invert, mask

By default, Grbl assumes your homing limit switches are in the positive direction, first moving the z-axis positive, then the x-y axes positive before trying to precisely locate machine zero by going back and forth slowly around the switch. If your machine has a limit switch in the negative direction, the homing direction mask can invert the axes' direction. It works just like the step port invert and direction port invert masks, where all you have to do is send the value in the table to indicate what axes you want to invert and search for in the opposite direction.

------

### $24 - Homing feed, mm/min

The homing cycle first searches for the limit switches at a higher seek rate, and after it finds them, it moves at a slower feed rate to home into the precise location of machine zero. Homing feed rate is that slower feed rate. Set this to whatever rate value that provides repeatable and precise machine zero locating.

------

### $25 - Homing seek, mm/min

Homing seek rate is the homing cycle search rate, or the rate at which it first tries to find the limit switches. Adjust to whatever rate gets to the limit switches in a short enough time without crashing into your limit switches if they come in too fast.

------

### $26 - Homing debounce, milliseconds

Whenever a switch triggers, some of them can have electrical/mechanical noise that actually 'bounce' the signal high and low for a few milliseconds before settling in. To solve this, you need to debounce the signal, either by hardware with some kind of signal conditioner or by software with a short delay to let the signal finish bouncing. Grbl performs a short delay, only homing when locating machine zero. Set this delay value to whatever your switch needs to get repeatable homing. In most cases, 5-25 milliseconds is fine.

------

### $27 - Homing pull-off, mm

To play nice with the hard limits feature, where homing can share the same limit switches, the homing cycle will move off all of the limit switches by this pull-off travel after it completes. In other words, it helps to prevent accidental triggering of the hard limit after a homing cycle. Make sure this value is large enough to clear the limit switch. If not, Grbl will throw an alarm error for failing to clear it.

------

### $30 - Max spindle speed, RPM

This sets the spindle speed for the maximum 5V PWM pin output. For example, if you want to set 10000rpm at 5V, program `$30=10000`. For 255rpm at 5V, program `$30=255`. If a program tries to set a higher spindle RPM greater than the `$30` max spindle speed, Grbl will just output the max 5V, since it can't go any faster. By default, Grbl linearly relates the max-min RPMs to 5V-0.02V PWM pin output in 255 equally spaced increments. When the PWM pin reads 0V, this indicates spindle disabled. Note that there are additional configuration options available in config.h to tweak how this operates.

------

### $31 - Min spindle speed, RPM

This sets the spindle speed for the minimum 0.02V PWM pin output (0V is disabled).  Lower RPM values are accepted by Grbl but the PWM output will not go below 0.02V, except when RPM is zero. If zero, the spindle is disabled and PWM output is 0V.

------

### $32 - Laser mode, boolean

When enabled, Grbl will move continuously through consecutive `G1`, `G2`, or `G3` motion commands when programmed with a `S` spindle speed (laser power). The spindle PWM pin will be updated instantaneously through each motion without stopping. Please read the [GRBL laser documentation](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Laser-Mode) and your laser device documentation prior to using this mode. Lasers are very dangerous. They can instantly damage your vision permanently and cause fires. Grbl does not assume any responsibility for any issues the firmware may cause, as defined by its GPL license.

When disabled, Grbl will operate as it always has, stopping motion with every `S` spindle speed command. This is the default operation of a milling machine to allow a pause to let the spindle change speeds.

------

### $33 - Spindle PWM Frequency

This is the frequency of the Spindle/laser PWM. The ESP32 must be restarted for this to take effect.

------

### $34 - Spindle PWM Off

This is the PWM off value as a percentage. This is typically left at the default of 0. It is used on ESC type spindles to keep a pulse going in the off state to keep the ESC happy.

------

### $35 - Spindle PWM Min

This is the PWM minimum value as a percentage. This is typically left at the default of 0. Some lasers and spindles will not start until some minimum PWM is reached.

------

### $36 - Spindle PWM Max

This is the PWM maximum value as a percentage. This is typically left at the default of 100.0

------

### $37 - Spindle Spin Up Delay in seconds

This is the time that will given for the spindle to spin up to maximum RPM. The gcode following the speed change will wait until the spin up has completed.<br>
Min: 0 seconds<br>
Max: 30 seconds

------

### $38 - Spindle Spin Down Delay in seconds

This is the time that will given for the spindle to spin down to minimum RPM. The gcode following the speed change will wait until the spin down has completed.<br>
Min: 0 seconds<br>
Max: 30 seconds

------

### $50, $51, $52, $53, $54 and $55 - Axis homing order, mask

This Setting tells Grbl the order of axes to home and how many to home in each cycle.<br>
Example: $50=00000100  to home Z on the first cycle and $51=00000011 to home X and Y on the second cycle.

| Setting Value | Mask (Binary) | X | Y | Z | A | B | C |
|:-------------:|:-------------:|:-:|:-:|:-:|:-:|:-:|:-:|
| 0  | 000000 | N | N | N | N | N | N |
| 1  | 000001 | Y | N | N | N | N | N |
| 2  | 000010 | N | Y | N | N | N | N |
| 3  | 000011 | Y | Y | N | N | N | N |
| 4  | 000100 | N | N | Y | N | N | N |
| 5  | 000101 | Y | N | Y | N | N | N |
| 6  | 000110 | N | Y | Y | N | N | N |
| 7  | 000111 | Y | Y | Y | N | N | N |
| 8  | 001000 | N | N | N | Y | N | N |
| 16 | 010000 | N | N | N | N | Y | N |
| 32 | 100000 | N | N | N | N | N | Y |
| 63 | 111111 | Y | Y | Y | Y | Y | Y |

------

### $60 - Flood Coolant start delay in seconds

The delay in seconds after the turn on before more gcode will run.<br>
Min: 0 seconds<br>
Max: 10 seconds

------

### $61 - Mist Coolant start delay in seconds

The delay in seconds after the turn on before more gcode will run.<br>
Min: 0 seconds<br>
Max: 10 seconds

------

### $73 - WiFi Mode

> **Available from Rabbit GRBL v1.6.0 and later.**

Controls whether WiFi is enabled and how the machine connects to a network.

| Value | Description |
|:-----:|-------------|
| `0`   | **WiFi Off** — WiFi is disabled. This is the default. |
| `1`   | **Station Mode** — The machine connects to your existing WiFi router. |
| `2`   | **Access Point Mode** — The machine creates its own WiFi hotspot that you connect to. |

The new setting takes effect after a **reboot**.

To enable WiFi in Station mode:
```
$73=1
```

To disable WiFi:
```
$73=0
```

> **Note:** WiFi and Bluetooth cannot be used at the same time. If your firmware was compiled with Bluetooth enabled, this setting will have no effect.

For a complete guide on setting up WiFi, see the [WiFi Connection](WiFi-Connection) page.

------

### $74 - WiFi SSID

> **Available from Rabbit GRBL v1.6.0 and later.**

The name of the WiFi network (SSID).

- In **Station Mode** (`$73=1`): enter the name of your WiFi router.
- In **Access Point Mode** (`$73=2`): enter the name you want the machine's hotspot to have.

Maximum length: **32 characters**.

```
$74=MyHomeNetwork
```

> If this is left empty and `$73` is set to `1` or `2`, WiFi will not start and the machine will print a warning message.

------

### $75 - WiFi Password

> **Available from Rabbit GRBL v1.6.0 and later.**

The password for the WiFi network.

- In **Station Mode** (`$73=1`): the password of your WiFi router.
- In **Access Point Mode** (`$73=2`): the password that clients must use to connect to the machine's hotspot.

Maximum length: **64 characters**.

```
$75=MyPassword123
```

------

### $100, $101, $102, $103, $104 and $105 – [X,Y,Z,A,B,C] steps/mm

Grbl needs to know how far each step will take the tool in reality. To calculate steps/mm for an axis of your machine you need to know:

* The mm traveled per revolution of your stepper motor. This is dependent on your belt drive gears or lead screw pitch.
* The full steps per revolution of your steppers (typically 200)
* The microsteps per step of your controller (typically 1, 2, 4, 8, or 16). _Tip: Using high microstep values (e.g., 16) can reduce your stepper motor torque, so use the lowest that gives you the desired axis resolution and comfortable running properties._

The steps/mm can then be calculated like this: ```steps_per_mm = (steps_per_revolution*microsteps)/mm_per_rev```

Compute this value for every axis and write these settings to Grbl.

------

### $110, $111, $112, $113, $114 and $115 – [X,Y,Z,A,B,C] Max rate, mm/min

This sets the maximum rate each axis can move. Whenever Grbl plans a move, it checks whether or not the move causes any one of these individual axes to exceed their max rate. If so, it'll slow down the motion to ensure none of the axes exceed their max rate limits. This means that each axis has its own independent speed, which is extremely useful for limiting the typically slower Z-axis.

The simplest way to determine these values is to test each axis one at a time by slowly increasing max rate settings and moving it. For example, to test the X-axis, send Grbl something like `G0 X50` with enough travel distance so that the axis accelerates to its max speed. You'll know you've hit the max rate threshold when your steppers stall. It'll make a bit of noise, but shouldn't hurt your motors. Enter a setting at 10-20% below this value, so you can account for wear, friction, and the mass of your workpiece/tool. Then, repeat for your other axes.

NOTE: This max rate setting also sets the G0 seek rates.

------

### $120, $121, $122, $123, $124 and $125 – [X,Y,Z,A,B,C] Acceleration, mm/sec^2

This sets the axes acceleration parameters in mm/second/second. Simplistically, a lower value makes Grbl ease slower into motion, while a higher value yields tighter moves and reaches the desired feed rates much quicker. Much like the max rate setting, each axis has its own acceleration value and are independent of each other. This means that a multi-axis motion will only accelerate as quickly as the lowest contributing axis can.

Again, like the max rate setting, the simplest way to determine the values for this setting is to individually test each axis with slowly increasing values until the motor stalls. Then finalize your acceleration setting with a value 10-20% below this absolute max value. This should account for wear, friction, and mass inertia. We highly recommend that you dry test some G-code programs with your new settings before committing to them. Sometimes the loading on your machine is different when moving in all axes together.

------

### $130, $131, $132, $133, $134 and $135– [X,Y,Z,A,B,C] Max travel, mm

This sets the maximum travel from end to end for each axis in mm. This is only useful if you have soft limits (and homing) enabled, as this is only used by Grbl's soft limit feature to check if you have exceeded your machine limits with a motion command.

------

### $180, $181, $182, $183, $184 and $185– [X,Y,Z,A,B,C] Backlash, mm or degrees

This sets the backlash, sometimes called lash, play, or slop for each axis. If the axis is rotational then the unit of this setting is degrees, otherwise is millimeters. You can read more about the Backlash Compensation feature at [https://github.com/SourceRabbit/RabbitGRBL/wiki/Backlash-Compensation](https://github.com/SourceRabbit/RabbitGRBL/wiki/Backlash-Compensation)