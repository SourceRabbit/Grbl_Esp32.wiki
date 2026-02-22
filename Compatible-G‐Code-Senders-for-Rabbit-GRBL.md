Rabbit GRBL is **fully protocol-compatible with Grbl 1.1h**, meaning it uses the same communication structure, status report format, and command handling behavior. Because of this strict compatibility, most modern Grbl-compatible G-code senders can connect and operate with Rabbit GRBL out of the box, without requiring special configuration or custom drivers.

This allows users to choose the interface that best fits their workflow — whether that is a lightweight streaming tool or a fully featured CNC control environment.

For the best compatibility, stability, and full feature support, we recommend using one of the tested applications listed below.

---

### Focus – 6-Axis CNC Control Software by SourceRabbit – Java Cross-Platform

Download from: [https://www.sourcerabbit.com](https://www.sourcerabbit.com/Shop/pr-i-91-t-focus-cnc-control-software.htm)  

![Focus Screenshot](https://cdn.sourcerabbit.com/Data/FluidNCWiki/Focus.png)

**Focus** is not just another G-code sender — it is a complete, PC-based CNC control system designed to fully leverage the capabilities of **Rabbit GRBL, including native 6-axis support (X, Y, Z, A, B, C).**

Focus is engineered for both advanced hobbyists and professional environments where multi-axis control, reliability, and performance are essential.

### Why Focus is Ideal for Rabbit GRBL (6-Axis Ready)

- Full support for **6-axis machines (XYZABC)**
- Independent control and visualization of rotary axes (A, B, C)
- Real-time overrides and synchronized multi-axis motion handling
- Fully compatible with Rabbit GRBL’s extended features
- Stable, optimized serial streaming engine

### Key Characteristics

- Modern, responsive, touch-friendly UI  
- Designed to simplify machine operation and reduce setup errors  
- Fully compatible with Rabbit GRBL and other Grbl-based controllers  
- Cross-platform: Windows, macOS, Linux, and single-board computers (e.g. Raspberry Pi)

### Highlighted Features

- Fast and intuitive interface
- Touch-screen compatible layout
- Ultra-fast G-code loader and sender  
  (_can load millions of lines of G-code in under a second_)
- Native **multi-axis (up to 6-axis) workflow support**
- Built-in G-code visualizer with multi-axis awareness
- Canned cycles (G81, G73, G83)
- Easy operations:
  - Touch plate probing
  - Hole center detection
  - Face milling
  - Point cloud generator (3D scanner)
- UI themes (dark & light)
- Support for Raspberry Pi and other SBCs
- Professional technical support from SourceRabbit

Focus is the recommended choice if you want a **dedicated, production-ready 6-axis control environment** tailored for Rabbit GRBL.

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

