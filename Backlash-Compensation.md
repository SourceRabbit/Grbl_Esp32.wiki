## What is “Backlash” ?
In mechanical engineering, backlash, sometimes called lash, play, or slop, is a clearance or lost motion in a mechanism caused by gaps between the parts. It can be defined as "the maximum distance or angle through which any part of a mechanical system may be moved in one direction without applying appreciable force or motion to the next part in the mechanical sequence (source: [Wikipedia](https://en.wikipedia.org/wiki/Backlash_(engineering))).

On a CNC milling machine, Backlash can be “translated” as a non-movement when the machine reverses the direction of an axis. For example, if we put the machine to move 20 millimeters in a positive X and then move 20 millimeters in the opposite direction (negative X), if the X Axis of the machine has backlash then, exactly at the point in which the machine changes its direction the machine won’t move, and the distance will not be 20 millimeters exactly on the way back.

## How can we “fix” backlash ?
The best way to avoid backlash, on CNC milling machines, is to use high precision ballscrews. Any other motion transmission parts such as trapezoidal and ACME leadscrews will have backlash. 

Most CNC manufacturers world wide use ballscrews on their CNC machines and they all do it to avoid backlash. There are also a few using trapezoidal and ACME leadscrews with special anti-backlash nuts made from brass or Delrin. Anti-Backlash nuts are a good solution to backlash problems but their main disadvantage, compared to ballscrews, is that they wear out quickly.

## What is Software Backlash Compensation ?
Software backlash compensation is the software way to subtract out the backlash. The control software knows which side of the travel the backlash is at all times and adds a small movement to fill the backlash “lost motion” when an axis is changing direction.

Our version of the Grbl_ESP32 features software backlash compensation. Just put the backlash distance, in millimeters, in the parameters of each axis and our controller will compensate backlash on every machine move.

$180 = X Axis Backlash in mm
$181 = Y Axis Backlash in mm
$182 = Z Axis Backlash in mm
$183 = A Axis Backlash in mm
$184 = B Axis Backlash in mm
$185 = C Axis Backlash in mm

By using [Focus - CNC Control System](https://www.sourcerabbit.com/Shop/pr-i-91-t-focus-cnc-control-software.htm) together with the [4-Axis CNC Motherboard](https://www.sourcerabbit.com/Shop/pr-i-86-t-4-axis-cnc-motherboard.htm) you can take advantage of Software Backlash Compensation. Just put the backlash distance in millimeters in the parameters of each axis and our controller will compensate backlash on every machine move.