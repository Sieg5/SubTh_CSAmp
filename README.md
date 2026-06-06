# Subthreshold Common-Source Amplifier with Constant Trans-Conductance Biasing

This repository contains the design and simulation of an ultra-low-power (100 nA) Common-Source (CS) amplifier operating in the weak inversion (subthreshold) region. The circuit features an integrated constant-gm current reference circuit to stabilize the amplifier's transconductance against thermal fluctuations by locking it directly to the process thermal voltage ($V_t$).

## Circuit Architecture & Topology
The design is cleanly segmented into three core functional blocks to ensure highly stable subthreshold operation:

1. Constant-gm Current Mirror 
- Operation: Formed by transistors M0, M1, M2, M3, and M4 alongside a $500\text{k}\Omega$ resistor (R1). A $1\text{pF}$ capacitor (C2) is placed at the internal PMOS mirror node to prevent high-frequency loop oscillations.
- Thermal Tracking: By sizing the NMOS pairs asymmetric to each other, the circuit establishes a bias current inversely proportional to the resistor, locking the transconductance ($g_m$) independent of threshold voltage ($V_{th}$) variations and power supply ripple.

2. Current Copier Stage
- Operation: Transistors M5 and M6 capture and mirror the stabilized reference current out of the core tracking loop, providing a clean biasing node for the next stage without loading the primary master reference.

3. Common-Source (CS) Amplifier
- Input & Load: M8 serves as the primary NMOS driver, while M7 acts as an active PMOS current source load. Both are biased inside the weak inversion region to minimize static current draw to 100 nA.
- AC Coupling: The input small-signal (V2) is injected into the gate of M8 via a $1\mu\text{F}$ coupling capacitor (C1). A massive $100\text{M}\Omega$ resistor (R2) isolation network establishes the DC operating point without clamping down the incoming high-frequency input impedance.


## Simulation Results & Analysis
An AC small-signal analysis was performed to evaluate the frequency constraints and gain stability of the subthreshold design.

### Bode Plot Analysis
- Midband Gain: The amplifier maintains an exceptionally flat, stable midband open-loop DC voltage gain of 37.3 dB.
- Dominant Pole (-3 dB Bandwidth): As verified by the simulation, at a frequency checkpoint of exactly 1 MHz, the voltage gain drops down to 33.94 dB. This represents an exact $-3.3\text{dB}$ attenuation drop from the baseline, confirming the dominant-pole location.
- High Frequency Response: Due to the weak-inversion characteristics, the Unity-Gain Bandwidth (GBW) successfully extends all the way up to 100 MHz.


## How to Run the Simulation
To open and simulate this circuit in LTspice:

1. Download or clone this repository to your computer.
2. Ensure SubThreshold_CS_Amp.asc, tsmc018.lib file, and the cmosp/cmosn symbols are located in the same folder.
3. Open SubThreshold_CS_Amp.asc in LTspice.
4. To view the operating point values, run the default .op command.
5. To reproduce the Bode plots, comment out .op, add the simulation command *.ac dec 10 1 100meg, and click the Run icon.
6. Click on the node labeled Vout to plot the gain and phase profiles.