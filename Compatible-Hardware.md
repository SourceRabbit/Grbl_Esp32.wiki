Rabbit GRBL is a high-performance CNC firmware designed for **ESP32-based CNC controllers**. It provides flexible machine configuration, fast motion control and support for multi-axis CNC systems.

Selecting the correct hardware is essential for stable operation, reliable STEP/DIR signal generation, sufficient I/O availability and consistent communication between the controller and the CNC machine.

This guide covers the main development boards and CNC controller platforms that are compatible with Rabbit GRBL. Although many ESP32 boards share a similar architecture, differences in GPIO availability, voltage regulation, USB interfaces and electrical design can significantly affect their suitability for CNC applications.

For users who require a dedicated and professionally designed CNC controller, the **Rabbit Board 4-Axis** provides a purpose-built hardware platform for running Rabbit GRBL inside real CNC control systems.

---

## ESP32 Hardware Requirements

Rabbit GRBL runs on the **Espressif ESP32 platform**.

The ESP32 is available as:

- A standalone microcontroller
- A preassembled ESP32 module
- A complete ESP32 development board
- A dedicated CNC controller based on the ESP32 architecture

For testing, firmware development and custom CNC projects, an ESP32 development board is usually the easiest option. These boards typically include USB connectivity, voltage regulation, programming circuitry and the supporting components required to upload and run Rabbit GRBL.

The image below shows the **ESP32-DevKitC-32D**, a widely used ESP32 development board that can be configured to run Rabbit GRBL.

<img src="https://github.com/SourceRabbit/RabbitGRBL/blob/main/Images/Wiki-Images/Compatible-Hardware/ESP32-NodeMCU-32D.png" width="360">

Common ESP32 development boards used with Rabbit GRBL include:

- ESP32 DevKit
- NodeMCU-32S
- DOIT ESP32 DEVKIT
- ESPduino-32

Many ESP32 development board variations are available. Although most use a similar pin layout, individual models may differ in:

- Available GPIO pins
- USB-to-Serial interface
- Voltage regulator quality
- Flash memory configuration
- Boot and reset circuitry
- Power supply stability

Before using an ESP32 development board with Rabbit GRBL, verify that its GPIO configuration matches the selected Rabbit GRBL pin definition and that the required pins are available for STEP/DIR outputs, limit switches, probe input, spindle control and other CNC functions.

Generic development boards can be suitable for prototyping and custom projects. However, they may require additional interface electronics, signal buffering, input protection and power filtering before they can be installed reliably inside a CNC control cabinet.

---

## Rabbit Board 4-Axis CNC Controller

- **Manufacturer:** SourceRabbit
- **Controller type:** ESP32-based 4-axis CNC motion controller
- **Firmware:** Rabbit GRBL
- **Product page:** [Rabbit Board 4-Axis CNC Controller](https://www.sourcerabbit.com/Shop/pr-i-106-t-rabbit-board-4-axis.htm)

<a href="https://www.sourcerabbit.com/Shop/pr-i-106-t-rabbit-board-4-axis.htm">
<img src="https://github.com/SourceRabbit/RabbitGRBL/blob/main/Images/Wiki-Images/Compatible-Hardware/Rabbit-Board-4-Axis.png" width="500">
</a>

The **Rabbit Board 4-Axis** is a purpose-built **ESP32 CNC controller** developed by SourceRabbit for reliable four-axis motion control.

Unlike a generic ESP32 development board, the Rabbit Board 4-Axis is specifically designed for installation inside real CNC control boxes. It combines the ESP32 processing platform with the power regulation, signal conditioning, input isolation and machine connections required for dependable CNC operation.

The board provides dedicated STEP and DIR outputs for the:

- X axis
- Y axis
- Z axis
- A axis

This makes it suitable for CNC routers, milling machines, rotary-axis systems, plasma machines, laser systems and custom CNC equipment that use external stepper or servo drivers.

### Buffered STEP/DIR Motion Outputs

The motion outputs of the Rabbit Board 4-Axis are buffered before being sent to the external motor drivers.

Instead of connecting the ESP32 GPIO pins directly to the machine electronics, the board uses dedicated signal-buffering circuitry to provide stronger and cleaner STEP/DIR signals.

This is particularly important in CNC installations where signals may be affected by:

- Long control cables
- Stepper and servo drivers
- Switching power supplies
- Spindle motors
- Variable-frequency drives
- Electromagnetic interference

Buffered outputs help improve signal integrity and create a more dependable connection between Rabbit GRBL and the machine’s external motion drivers.

### Opto-Isolated CNC Inputs

The Rabbit Board 4-Axis includes opto-isolated field inputs for important machine functions such as:

- Limit switches
- Homing switches
- Probe input

Optical isolation separates the low-voltage controller logic from the external machine wiring. This helps protect the ESP32 and the control electronics from electrical noise, voltage spikes and interference generated inside the CNC cabinet.

Reliable input isolation is especially important during homing, probing and machine fault detection, where false signals can interrupt operation or affect machine positioning.

### Protected and Filtered Power Supply

The board includes protected power-input circuitry designed for stable DC operation inside a CNC control system.

Its power architecture includes:

- Reverse-polarity protection
- Input filtering
- Power-supply decoupling
- Dedicated voltage regulation
- Stable logic supply rails

These features help reduce the effect of electrical noise generated by motor drivers, switching power supplies and other machine components.

Clean and stable power is essential for reliable ESP32 operation, predictable startup behaviour and consistent USB or wireless communication.

### Reliable Programming and Startup

A dedicated programming and reset circuit provides predictable boot behaviour and reliable firmware flashing.

This allows Rabbit GRBL to be installed and updated without relying on improvised external programming circuits. It also reduces the risk of unstable startup conditions that can occur with some generic ESP32 development boards.

### CNC-Oriented PCB Design

The Rabbit Board 4-Axis PCB was designed specifically for CNC applications.

The layout separates sensitive logic signals from power and field wiring, while maintaining controlled grounding and organised signal routing.

This design approach helps improve:

- Electrical noise resistance
- Motion-signal stability
- Input reliability
- Long-term controller operation
- Installation inside CNC enclosures

### Part of the SourceRabbit CNC Ecosystem

The Rabbit Board 4-Axis is designed to operate as part of the wider SourceRabbit CNC control ecosystem.

A typical workflow can include:

1. Creating CNC toolpaths with CAM software
2. Sending G-code using Focus CNC Control Software or another compatible G-code sender
3. Processing motion commands with Rabbit GRBL
4. Generating STEP/DIR signals through the Rabbit Board 4-Axis
5. Driving external stepper or servo motor drivers

Rabbit GRBL can also be used with supported third-party ESP32 hardware. However, the Rabbit Board 4-Axis provides a complete, dedicated hardware platform for users who require a reliable **4-axis GRBL CNC controller** without designing additional interface electronics.

Learn more about the [Rabbit Board 4-Axis CNC Controller](https://www.sourcerabbit.com/Shop/pr-i-106-t-rabbit-board-4-axis.htm).

---

## ESPduino-32 with Protoneer CNC Shield v3.0

<img src="https://github.com/SourceRabbit/RabbitGRBL/blob/main/Images/Wiki-Images/Compatible-Hardware/ESPDuino32-protoneer-v3-cnc-shield.png" width="500">

Rabbit GRBL can also run on an **ESPduino-32 combined with a Protoneer CNC Shield v3.0**.

Rabbit GRBL includes a dedicated pin configuration for this hardware combination. By selecting the corresponding pin-definition file in the Rabbit GRBL source code, the firmware can use the standard STEP/DIR layout of the Protoneer CNC Shield.

Depending on the selected Rabbit GRBL configuration, this setup can provide access to functions such as:

- STEP/DIR motor-driver connections
- Limit switch inputs
- Probe input
- Spindle control
- Coolant control

This configuration can be useful for experimentation, firmware testing and custom CNC projects. However, the CNC Shield must be modified before it can operate correctly with the ESPduino-32.

> ⚠️ **Required Hardware Modification**
>
> The **R1 end-stop resistor must be removed from the Protoneer CNC Shield v3.0**.
>
> If the resistor remains installed, it can affect the ESP32 boot configuration and cause the controller to enter a continuous reset loop.
>
> Removing the R1 resistor resolves the issue and allows the ESPduino-32 to boot normally with Rabbit GRBL.

---

## Choosing the Right Rabbit GRBL Hardware

The best hardware platform depends on the intended application.

An ESP32 development board may be suitable for:

- Rabbit GRBL development
- Firmware testing
- Educational projects
- Custom controller designs
- Bench-top experiments

An ESPduino-32 and CNC Shield combination may be useful for:

- Existing CNC Shield projects
- Low-cost prototypes
- Custom experimental machines

The **Rabbit Board 4-Axis** is the recommended option for users who need:

- A dedicated four-axis CNC motion controller
- Buffered STEP/DIR outputs
- Opto-isolated machine inputs
- Protected and filtered power circuitry
- Reliable operation inside a CNC control box
- A controller designed specifically for Rabbit GRBL
- Integration with the SourceRabbit CNC ecosystem

For production machines and permanent CNC installations, a purpose-built controller such as the Rabbit Board 4-Axis offers important electrical and practical advantages over a generic ESP32 development board.