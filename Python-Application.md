# Real-Time Python Application 🐍

Processing radar data in real time presents a significant software engineering challenge. The Python application must simultaneously handle an ultra-high-speed incoming serial stream and execute heavy mathematical computations (Exponential Moving Average, arctangent phase extraction, and VMD) without crashing or dropping packets.

To achieve this, the software relies on an asynchronous, multithreaded architecture.

## 1. High-Speed Serial Synchronization

Data is transferred from the receiving DWM1001-DEV board via a serial link configured at **460,800 baud**. This high baud rate is strictly necessary to stream the large volume of complex samples (In-Phase and Quadrature components) without creating a hardware bottleneck.

However, receiving a continuous byte stream at such a speed raises the issue of frame alignment. To ensure data integrity, the Python script implements a continuous synchronization mechanism:
* It reads the incoming stream byte by byte to track the specific hexadecimal header: `0xDECAADDE`.
* Only when this exact 4-byte sequence is identified does the program validate the start of a frame, lock the synchronization, and extract the subsequent payload.
* If alignment is lost, the script discards the inconsistent data and resumes searching for a header.

## 2. Asynchronous Multithreaded Architecture

A conventional sequential approach (read data -> process data -> update GUI -> read next data) would inevitably lead to a serial port buffer overflow and a complete freeze of the computer's software interface. 

To prevent any crashes, the architecture is decoupled into two independent threads communicating via secure, asynchronous data structures (such as queues):

* **The Acquisition Thread:** Its sole, high-priority mission is to monitor the serial port, detect the `0xDECAADDE` header, reconstruct the valid radar frame, and push it into a secure buffer.
* **The Processing Thread:** It pops the frames stored in this buffer at its own pace to perform the mathematical calculations (clutter removal, spatial targeting, and VMD) and update the rendering. This occurs entirely asynchronously from the hardware reception.

![Algorithmic Architecture](images/image1.png)

## 3. Real-Time Visualization

The output of the Processing Thread feeds a graphical user interface (GUI) built to monitor the radar's performance on the fly. The interface visualizes the four critical steps of the Digital Signal Processing (DSP) pipeline:

1. **Spatial Analysis:** Displays the raw CIR, the estimated static environment, and the pure motion after subtraction, highlighting the targeted distance bin.
2. **Raw Phase Drift:** Shows the erratic phase rotation caused by the hardware clock desynchronization between the TX and RX modules.
3. **Corrected Phase:** Displays the signal after phase unwrapping and referencing.
4. **VMD Output:** Plots the perfectly stable sine wave corresponding to the isolated respiratory mode (inhalation and exhalation cycles).

![Real-Time Interface](images/image5.png)