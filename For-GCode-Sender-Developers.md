This page targets developers building G-code sender software (desktop, web, mobile, embedded) that communicates with **Rabbit GRBL**.

Rabbit GRBL is designed to remain **100% backward compatible with GRBL v1.1h (AVR)** command set and to work with **standard GRBL senders**, while providing deterministic performance on ESP32.

## Connecting

On many Arduino-based GRBL controllers, opening the serial port (USB Serial) typically triggers a **hard reset** of the MCU, resulting in a clean startup. In practice, this means the controller enters a well-defined state and usually prints the **welcome/startup message** right after connecting.

This is **not** the case with **Rabbit GRBL**. Due to **ESP32 USB/serial behavior** (i.e., the MCU is not necessarily reset when the host opens the serial port), opening the connection does **not** guarantee a reset. Therefore, you should **not** assume that the welcome/startup message will be sent automatically on connect.

To bring the controller into a known state and to receive the **welcome message**, the sender **must** issue a **Soft Reset** (byte 18) after connecting (optionally followed by `?` to synchronize/confirm the current status).