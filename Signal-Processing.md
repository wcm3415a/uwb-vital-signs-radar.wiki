# Signal Processing and VMD Algorithm 

Extracting sub-millimeter physiological movements (respiration and heartbeat) from a raw Channel Impulse Response (CIR) requires a robust Digital Signal Processing (DSP) pipeline. This page details the mathematical logic applied to the raw UWB data once it reaches the computer.

## 1. Why Phase over Amplitude?

A common misconception in radar telemetry is relying on the amplitude of the echo to detect movement. However, with a hardware sampling grid of approximately 1 nanosecond, the physical spatial resolution of a DW1000 memory bin is about 15 centimeters. A chest displacement of 1 to 2 millimeters causes an infinitesimal variation in amplitude, which is completely invisible and drowned out by quantization noise.

To solve this, the algorithm analyzes the **phase** of the complex CIR signal.
* The DW1000 provides the signal in two hardware channels: the Real component (I - In-Phase) and the Imaginary component (Q - Quadrature).
* The radar's carrier frequency on Channel 5 is 6.5 GHz, corresponding to a spatial wavelength of approximately 4.6 centimeters.
* Since the radar wave travels back and forth, a 1 mm chest displacement shortens the total path by 2 mm. Over a 46 mm cycle, this minute shortening causes a phase rotation of about **15 degrees**.

By using the arctangent function on the I/Q data, the Python script calculates this phase angle with extreme precision, acting as a mathematical magnifying glass for sub-millimeter displacements.

## 2. Preprocessing and Clutter Removal

Before targeting the subject, the raw data must be cleaned. The radar pulse reflects off walls, ceilings, and furniture, creating a massive static background noise (radar clutter) that masks the rib cage's micro-variations.

To isolate the dynamic component, a **Background Subtraction Filter** is implemented using an **Exponential Moving Average (EMA)**.
The algorithm maintains a memory of the static environment, updating it very slowly with each new frame:

```text
Static_Env(t) = α * Raw_CIR(t) + (1 - α) * Static_Env(t - 1)
```
*Where `α` is a very low forgetting factor (e.g., 0.05)*. 

Once this room profile is estimated, it is mathematically subtracted from the current raw frame to obtain the pure dynamic signal:
```text
Pure_Motion(t) = Raw_CIR(t) - Static_Env(t)
```
![Clutter Removal](images/image3.png)

## 3. Physiological Mode Separation (VMD)

The final challenge is separating the respiratory component (0.2 - 0.5 Hz, several millimeters) from the cardiac component (1 - 2 Hz, ~0.1 millimeters). Simple digital band-pass filters are ineffective because the massive amplitude of the respiratory signal generates harmonics that literally crush the heart's frequency band.

To bypass this, the pipeline uses the **Variational Mode Decomposition (VMD)** algorithm. VMD decomposes the complex signal into several sub-signals (Intrinsic Mode Functions or IMFs) by forcing each mode to be as compact as possible around a central frequency.

Through empirical testing, the VMD hyperparameters were optimized specifically for vital sign telemetry:
* **Number of modes (K = 3 or 4):** Prevents "mode aliasing" (where respiratory harmonics merge with the cardiac signal) while avoiding over-decomposition of the heart rate.
* **Penalty factor (α = 1500 to 2000):** Imposes an extremely strict bandwidth constraint on each mode, guaranteeing optimal rejection of residual thermal noise and interference.

By analyzing the central frequency of the generated IMFs, the algorithm automatically classifies and extracts the pure respiratory waveform.