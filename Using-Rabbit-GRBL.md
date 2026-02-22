_This wiki page is intended to provide basic instructions on how to talk to Rabbit GRBL and which G-code senders work well with it. Feel free to contribute and help keep this page up-to-date!_  

---

## Getting Started (For New Users)

After flashing **Rabbit GRBL** to your controller, connecting to it is very simple.  
You can use any serial terminal (Arduino IDE Serial Monitor, CoolTerm, PuTTY, etc.) or a dedicated G-code sender such as **UGS** or **Focus**.

1. Connect your Rabbit GRBL controller to your computer via USB (or serial).
2. Open your serial terminal or G-code sender.
3. Select the correct serial/COM port for your controller.
4. Set the baud rate to **115200**, 8 data bits, no parity, 1 stop bit (8N1).
5. Make sure the line ending is set to **LF (`\n`)** or **CR+LF (`\r\n`)**.
6. Connect to the port.

On a successful connection you should see a welcome message similar to:

```text
Rabbit GRBL v1.5 ['$' for help]
```

From here you can:

- Send simple G-code commands (e.g. `G0 X10 Y10`) to test motion.
- Type `$` to see a list of Rabbit GRBL system commands.
- Type `$$` to see all current settings.

When you feel comfortable and want to run full G-code programs, it’s recommended to use a dedicated G-code sender.

---

## G-Code Sending Programs for Rabbit GRBL

Rabbit GRBL is **protocol-compatible with Grbl 1.1h**, so most modern Grbl senders will work out of the box.  
Below are two recommended options that are well-tested with Rabbit GRBL.

---

### Focus – CNC Control Software by SourceRabbit – Java Cross-Platform

Download from: [https://www.sourcerabbit.com](https://www.sourcerabbit.com/Shop/pr-i-91-t-focus-cnc-control-software.htm)  

![Focus Screenshot](https://cdn.sourcerabbit.com/Data/FluidNCWiki/Focus.png)

**Focus** is not just another G-code sender – it is an **autonomous PC-based control system** for CNC machines running Rabbit GRBL or standard Grbl firmware.

Key characteristics:

- Modern, responsive, touch-friendly UI  
- Designed to simplify machine operation and reduce setup errors  
- Fully compatible with Rabbit GRBL and other Grbl-based controllers  
- Cross-platform: Windows, macOS, Linux, and single-board computers (e.g. Raspberry Pi)

**Highlighted Features:**

- Fast and intuitive interface
- Touch-screen compatible layout
- Ultra-fast G-code loader and sender  
  (_can load millions of lines of G-code in under a second_)
- UI themes (dark & light)
- Built-in G-code visualizer
- Canned cycles (G81, G73, G83)
- Easy operations:
  - Touch plate probing
  - Hole center detection
  - Face milling
  - Point cloud generator (3D scanner)
- Support for Raspberry Pi and other SBCs
- Technical support from SourceRabbit

Focus is the recommended choice if you want a **dedicated, production-ready control environment** tailored for Rabbit GRBL.

---

### Universal G-code Sender (UGS) – Java Cross-Platform

Download from: [https://github.com/winder/Universal-G-Code-Sender](https://github.com/winder/Universal-G-Code-Sender)  

![UGS main window](https://github.com/winder/Universal-G-Code-Sender/raw/master/pictures/2.0_platform_ugs_platform.png)

**UGS** is a full-featured cross-platform GUI (Windows, macOS, Linux) written in Java. It can:

- Stream G-code files to Rabbit GRBL
- Visualize toolpaths in 2D/3D
- Provide full control over jogging, homing, zeroing, and overrides
- Show live status, positions, and console messages

Version **2.0+** of UGS is recommended for best compatibility with Grbl 1.1 and Rabbit GRBL.

---

