# Signal Processing and VMD Algorithm 

Extracting sub-millimeter physiological movements (respiration and heartbeat) from a raw Channel Impulse Response (CIR) requires a robust Digital Signal Processing (DSP) pipeline[cite: 4]. This page details the mathematical logic applied to the raw UWB data once it reaches the computer.

## 1. Why Phase over Amplitude?

A common misconception in radar telemetry is relying on the amplitude of the echo to detect movement. However, with a hardware sampling grid of approximately 1 nanosecond, the physical spatial resolution of a DW1000 memory bin is about 15 centimeters[cite: 4]. A chest displacement of 1 to 2 millimeters causes an infinitesimal variation in amplitude, which is completely invisible and drowned out by quantization noise[cite: 4].

To solve this, the algorithm analyzes the **phase** of the complex CIR signal[cite: 4].
* The DW1000 provides the signal in two hardware channels: the Real component (I - In-Phase) and the Imaginary component (Q - Quadrature)[cite: 4].
* The radar's carrier frequency on Channel 5 is 6.5 GHz, corresponding to a spatial wavelength of approximately 4.6 centimeters[cite: 4].
* Since the radar wave travels back and forth, a 1 mm chest displacement shortens the total path by 2 mm[cite: 4]. Over a 46 mm cycle, this minute shortening causes a phase rotation of about **15 degrees**[cite: 4].

By using the arctangent function on the I/Q data, the Python script calculates this phase angle with extreme precision, acting as a mathematical magnifying glass for sub-millimeter displacements[cite: 4].

## 2. Preprocessing and Clutter Removal

Before targeting the subject, the raw data must be cleaned. The radar pulse reflects off walls, ceilings, and furniture, creating a massive static background noise (radar clutter) that masks the rib cage's micro-variations[cite: 4].

To isolate the dynamic component, a **Background Subtraction Filter** is implemented using an **Exponential Moving Average (EMA)**[cite: 4].
The algorithm maintains a memory of the static environment, updating it very slowly with each new frame:

```text
Static_Env(t) = α * Raw_CIR(t) + (1 - α) * Static_Env(t - 1)
```
*Where `α` is a very low forgetting factor (e.g., 0.05)*[cite: 4]. 

Once this room profile is estimated, it is mathematically subtracted from the current raw frame to obtain the pure dynamic signal[cite: 4]:
```text
Pure_Motion(t) = Raw_CIR(t) - Static_Env(t)
```
![Clutter Removal](images/Figure_3.png)`)

## 3. Physiological Mode Separation (VMD)

The final challenge is separating the respiratory component (0.2 - 0.5 Hz, several millimeters) from the cardiac component (1 - 2 Hz, ~0.1 millimeters)[cite: 4]. Simple digital band-pass filters are ineffective because the massive amplitude of the respiratory signal generates harmonics that literally crush the heart's frequency band[cite: 4].

To bypass this, the pipeline uses the **Variational Mode Decomposition (VMD)** algorithm[cite: 4]. VMD decomposes the complex signal into several sub-signals (Intrinsic Mode Functions or IMFs) by forcing each mode to be as compact as possible around a central frequency[cite: 4].

Through empirical testing, the VMD hyperparameters were optimized specifically for vital sign telemetry[cite: 4]:
* **Number of modes (K = 3 or 4):** Prevents "mode aliasing" (where respiratory harmonics merge with the cardiac signal) while avoiding over-decomposition of the heart rate[cite: 4].
* **Penalty factor (α = 1500 to 2000):** Imposes an extremely strict bandwidth constraint on each mode, guaranteeing optimal rejection of residual thermal noise and interference[cite: 4].

By analyzing the central frequency of the generated IMFs, the algorithm automatically classifies and extracts the pure respiratory waveform[cite: 4].