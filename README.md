# Subthreshold Common-Source Amplifier with Constant Trans-Conductance Biasing

This repository contains the design and simulation of an ultra-low-power (100 nA) Common-Source (CS) amplifier operating in the weak inversion (subthreshold) region. The circuit features an integrated constant-gm current reference circuit to stabilize the amplifier's transconductance against thermal fluctuations by locking it directly to the process thermal voltage ($V_t$).

## Circuit Architecture & Topology
The design is cleanly segmented into three core functional blocks to ensure highly stable subthreshold operation:

1. Constant-gm Current Mirror 
- Operation: Formed by transistors M0, M1, M2, M3, and M4 alongside a $500\text{k}\Omega$ resistor (R1). A $1\text{pF}$ capacitor (C2) is placed at the internal PMOS mirror node to prevent high-frequency loop oscillations.