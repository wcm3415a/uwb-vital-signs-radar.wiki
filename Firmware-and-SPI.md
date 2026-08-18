# C++ Firmware and SPI Communication ⚙️

To transform the standard **DWM1001-DEV** boards from simple geolocation modules into a radar capable of reading the Channel Impulse Response (CIR), the factory firmware had to be completely bypassed. 

Development was shifted from the Arduino IDE to **PlatformIO** (via Visual Studio Code), allowing direct C++ access to the nRF52832 microcontroller and the DW1000 radio chip registers. While the basic communication layer relies on Decawave's open-source libraries (`deca_device_api.h` and `deca_regs.h`), the entire radar operating logic was developed from scratch.

## 1. Unified Firmware Architecture

To streamline experiments, a unified firmware was developed and flashed onto both boards. The role of each module is determined dynamically at boot using a physical input:

* **Transmitter (TX):** If the `SW2` push button (pin 2) is pressed during startup, the board assigns itself the TX role and activates the **Green LED**.
* **Receiver (RX):** If the button is untouched, the board defaults to the RX role and activates the **Blue LED**.

## 2. Transmitter (TX) Logic

The transmitter is configured to maximize echo energy density:

* **Frequency:** Channel 5 (6.5 GHz).
* **Pulse Repetition Frequency (PRF):** 64 MHz.
* **Behavior:** It continuously broadcasts a dummy message in a loop at a rate of 20 pulses per second (20 Hz). Hardware interrupt flags are carefully cleared at each cycle to prevent system saturation.

## 3. Receiver (RX) and Memory Extraction

The receiver does not blindly download the entire chip memory. Instead, it precisely targets the incoming wave:

1. **First Path Index:** Upon receiving a wave, the C++ program queries the registers to locate the exact mathematical index where the radio wave struck the antenna.
2. **Time Shift:** The cursor is intentionally shifted **10 samples back in time**. This ensures the clear capture of the signal's rising edge emerging from the background noise.
3. **Window Extraction:** From this newly shifted starting point, a 1024-byte window is extracted directly from the accumulator memory.

## 4. Low-Level Hardware Fixes

Directly interacting with the radiofrequency chip revealed several hardware instabilities that required strict code-level fixes:

### Wake-up Sequence
The module frequently got stuck in a deep sleep state upon booting. This was bypassed by programming a forced wake-up sequence: sending physical pulses to pin 17, followed by a strict hardware reset on pin 24.

### SPI Throttling (Data Corruption Fix)
When initiating SPI communication between the microcontroller and the DW1000 chip at high speeds, the extracted CIR data arrived heavily corrupted. The solution was a brute-force register overwrite to intentionally throttle the speed:

```cpp
// Forcing the SPI bus speed down to 1 MHz
NRF_SPI2->FREQUENCY = 0x10000000; 
```

Throttling the SPI bus down to 1 MHz immediately stabilized the memory readout and ensured data integrity.

### Serial Synchronization Tag
To stream the massive continuous data flow to the computer at 460,800 baud without packet loss, a specific synchronization mechanism was implemented. Before pushing each 1024-byte packet over the serial port, the code sends a custom hexadecimal header:

```cpp
0xDECAADDE
```

This specific tag acts as a vital anchor, allowing the Python script to successfully parse, align, and extract the high-speed payload on the fly.