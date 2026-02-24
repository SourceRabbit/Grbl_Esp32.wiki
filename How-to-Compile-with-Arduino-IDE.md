**To compile this project with the Arduino IDE you need to follow the following steps.**

If you do not have the Arduino IDE installed on your computer visit https://www.arduino.cc/ and download it.

This guide explains the correct and official way to install **Espressif ESP32 boards** in the Arduino IDE in order to compile and upload **Rabbit GRBL**.

---

# ⚠ REQUIRED VERSION

Rabbit GRBL requires:

## **ESP32 Boards package version 2.0.0**

Other versions (older or newer) are **NOT supported** and may cause:
- Compilation errors
- Missing libraries
- Incompatible toolchain issues

You must explicitly install **version 2.0.0** from the Boards Manager.

---

## Step 1 -- Add Espressif Board Manager URL

1.  Open **Arduino IDE**

2.  Go to:

        File → Preferences

3.  Locate the field:

        Additional Boards Manager URLs

4.  Add the following URL:

        https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

    If there are already URLs in the field, separate them with a comma.

5.  Click **OK**

---

## Step 2 -- Install ESP32 Board Package (Version 2.0.0)

1.  Go to:

        Tools → Board → Boards Manager

2.  Search for:

        esp32

3.  Locate:

        esp32 by Espressif Systems

4.  Select **Version 2.0.0** from the version dropdown.

5.  Click **Install**

⚠ Make sure that the installed version is exactly **2.0.0**.

Wait until installation completes.

---

## Step 3 -- Select the Correct Board

1.  Go to:

        Tools → Board

2.  Select the appropriate ESP32 board (for example):

    - ESP32 Dev Module  
    - DOIT ESP32 DEVKIT V1  
    - or the specific ESP32 board used by your hardware  

3.  Configure the required board settings:

    - Flash Size  
    - Partition Scheme  
    - Upload Speed  
    - CPU Frequency  

Use the board settings recommended by the Rabbit GRBL documentation.

---

## Step 4 -- Compile & Upload

![Board Settings](https://github.com/SourceRabbit/GRBL_ESP32/blob/main/Images/IDE_Board.png?raw=true)


1.  Connect your ESP32 board via USB.

2.  Select the correct **COM Port** from:

        Tools → Port

3.  Click **Upload**