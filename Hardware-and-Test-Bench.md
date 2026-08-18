# Hardware Architecture and Test Bench Design 

This page details the physical setup of the UWB radar system, the hardware limitations encountered during initial testing, and the mechanical solutions engineered to overcome them.

## 1. The Bistatic Configuration
The core of the system relies on two **DWM1001-DEV** development boards. To transition these modules from standard localization tools into a radar system, they are configured in a **bistatic mode**. 
* One board acts exclusively as the transmitter (TX).
* The other board acts exclusively as the receiver (RX).

## 2. The Direct Coupling Challenge
Initial experiments were conducted in free space, with the TX and RX boards simply placed side-by-side and pointed directly at the target. 

However, these initial tests resulted in failure because the received signal was completely unusable. Data analysis revealed that the immediate proximity of the transmitting and receiving antennas caused **massive direct coupling**. The electromagnetic wave traveled directly from one board to the other (line-of-sight leakage), completely saturating the receiver. This saturation totally masked the very weak echo reflected by the human chest wall, which was located approximately 60 centimeters away.

## 3. Electromagnetic Shielding & 3D-Printed Test Bench
To solve this critical saturation issue, it was imperative to physically isolate the two radiofrequency streams. 

A specific test bench incorporating a central barrier was designed and modeled using **Fusion 360**. 

* **The Shield:** The bench was 3D-printed and lined with aluminum tape to create a physical barrier between the antennas. This passive conditioning successfully fulfilled its requirements: the aluminum blocked the primary direct wave.
* **The Horns:** Directional horns were added to the design to suppress radar clutter caused by peripheral reflections in the room. 

By eliminating both the direct line-of-sight leakage and peripheral room clutter, the custom test bench effectively isolated the target's echo, allowing for clear data acquisition.

---
![Experimental Setup](images/image1.png)
*(Note: Insert `Figure 1: Experimental setup of the UWB radar system` here by dragging and dropping your image into the GitHub editor)*