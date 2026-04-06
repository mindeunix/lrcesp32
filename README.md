# Lightroom MIDI Controller (ESP32-S3)

A custom DIY MIDI controller built with an ESP32-S3 microcontroller and rotary encoders. This project configures the ESP32-S3 to act as a **native plug-and-play USB MIDI device**, sending "Relative" (Binary Offset) Control Change (CC) messages. 

It is perfectly optimized for controlling **Adobe Lightroom** via the free [MIDI2LR](https://github.com/rsjaffe/MIDI2LR) plugin.

## The Problem It Solves

Photo editing in Adobe Lightroom using a standard mouse and keyboard can be tedious and unergonomic. Dragging sliders one by one breaks the creative flow and slows down the editing process. While professional photo editing consoles (like Loupedeck or Palette Gear) exist, they are often quite expensive.

**The Solution:** This DIY MIDI controller provides a tactile, physical interface for photo editing at a fraction of the cost. 
* **Speed:** Adjust multiple parameters (e.g., Exposure and Contrast) simultaneously.
* **Precision:** Rotary encoders offer fine-tuned, step-by-step control over sliders.
* **Ergonomics:** Keep your eyes on the photo, not on the UI panels.
* **Native USB MIDI:** Thanks to the ESP32-S3 chip, this device is recognized by your computer instantly as a MIDI instrument. No extra background software (like Hairless MIDI) is required to bridge Serial to MIDI.

---

## Hardware Requirements
* **Microcontroller:** ESP32-S3 N16R8 (Selected specifically for native USB OTG support).
* **Components:** Up to 9x KY-040 (or similar) mechanical rotary encoders with built-in push buttons.
* **USB Connection:** * UART port: Used for flashing/programming the board.
  * USB/OTG port: Used for actual MIDI operation with the PC/Mac.

---

## Dependencies
To compile this project in the Arduino IDE or PlatformIO, you need:
* **[RotaryEncoder](https://github.com/mathertel/RotaryEncoder):** Library by Matthias Hertel (ensures fast and accurate software polling).
* **System Libraries:** Built-in ESP32 `USB` and `USBMIDI` libraries.

---

## Configuration
* **MIDI Channel:** All outgoing messages are transmitted on **Channel 1**.
* **Number of Encoders:** The default configuration supports **9 encoders**. 
> **Warning:** If you are building a version with fewer encoders, you **must** change the `NUM_ENCODERS` variable in the code to match your physically connected modules. Leaving unused pins active will cause floating pin noise and crash the microcontroller.

---

## Pin Assignments
This project maps encoders to safe ESP32-S3 pins, explicitly avoiding Flash/PSRAM pins (26-37) and dedicated USB/TX/RX pins to ensure stability:

| Encoder | CLK (Phase A) | DT (Phase B) | SW (Button) |
| :---: | :---: | :---: | :---: |
| **1** | 1 | 2 | 38 |
| **2** | 4 | 5 | 39 |
| **3** | 6 | 7 | 40 |
| **4** | 8 | 9 | 41 |
| **5** | 10 | 11 | 42 |
| **6** | 12 | 13 | 47 |
| **7** | 14 | 15 | 48 |
| **8** | 16 | 17 | 0 |
| **9** | 18 | 21 | 3 |

---

## MIDI CC Mapping
When mapping this device in MIDI2LR (or your DAW of choice), look for the following Control Change (CC) addresses:

* **Rotation (Relative CC):** CC 10 through CC 18
* **Push Buttons:** CC 20 through CC 28

---

## Logic & Features
* **Optimized Polling:** The `RotaryEncoder` objects use `LatchMode::FOUR3`, which is the optimal setting for eliminating skipped steps and bouncing on standard mechanical encoders like the KY-040.
* **Relative MIDI Output:** Instead of absolute values (0-127), the controller sends "Binary Offset" relative values. This is perfect for Lightroom sliders, as the controller doesn't need to know the current slider position.
  * `64` = Center (No movement)
  * `> 64` (e.g., 65, 66) = Turning Right (Increase value)
  * `< 64` (e.g., 63, 62) = Turning Left (Decrease value)
* **Velocity Limiting:** The maximum delta (step difference) per loop is clamped between -60 and +60. This safeguards against exceeding the standard 7-bit MIDI range during very fast, aggressive spins.
* **Hardware/Software Debounce:** Push buttons utilize the ESP32's internal pull-up resistors (`INPUT_PULLUP`) alongside a custom 50ms software debounce window to reliably prevent double-clicks.
  * Button Pressed = Sends Value `127`
  * Button Released = Sends Value `0`
