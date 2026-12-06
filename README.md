\# Biri: 10cm × 7cm Discrete Diode Matrix Digital Piano

Designed by \*\*Dr. Rusty Allred\*\* (板描大助)    
\*Dallas College — Wichita Hall Skunkworks (2026)\*

\!\[Biri Digital Piano\](Biri.jpg)  
\*Figure 1: Biri Rev 2 PCB populated and running on 9V battery power, resting on Digital Filters for Everyone (Third Edition).\*

\---

\#\# 📌 Architectural Overview

\*\*Biri\*\* is an open-hardware 96-note discrete digital piano designed to demonstrate classical CMOS ripple counter logic and passive semiconductor decoding. The board contains \*\*no microcontrollers, no firmware, and no ROM lookup tables\*\*.

\- \*\*Master Oscillator:\*\* 4.000 MHz Pierce crystal oscillator using a single 2N7000 NMOS transistor inverter \[1-4\].  
\- \*\*Note Selection Counter:\*\* CD4040 12-bit CMOS binary ripple counter \[3-5\].  
\- \*\*Frequency Decoding Matrix:\*\* 63× 1N4148 signal diodes configured as 12 discrete single-stage AND gates \[1-6\].  
\- \*\*Octave Divider:\*\* Second CD4040 counter dividing note frequencies across 8 octaves \[3, 4\].  
\- \*\*Audio Output Stage:\*\* LM386 power amplifier driving an onboard 8Ω dynamic speaker \[1-4\].  
\- \*\*Dimensions:\*\* 100mm × 70mm (3.94" × 2.75") double-sided PCB \[1, 2, 4, 7, 8\].

\---

\#\# 🧮 Frequency Derivation Math

To generate note \$A\_4\$ (440 Hz standard pitch), the master 4.000 MHz clock is divided by \*\*568\*\* to produce a base note frequency of \*\*7042.25 Hz\*\* \[3, 9\]:

\$\$\\frac{4,000,000\\text{ Hz}}{568} \= 7042.25\\text{ Hz}\$\$ \[9\]

Converting the divisor 568 to 10-bit binary \[9\]:  
\$\$568\_{10} \= 1000111000\_2 \\implies (\\text{Q10}, \\text{Q6}, \\text{Q5}, \\text{Q4})\$\$ \[9, 10\]

When key \$A\$ is depressed, the 4-diode AND gate tied to outputs Q10, Q6, Q5, and Q4 conducts when all four pins go HIGH, pulsing the CD4040 reset pin HIGH \[3, 9, 10\]. The resulting 7042.25 Hz pulse stream clocks the octave counter, which divides by \$2^N\$ to produce all \$A\$ notes across 8 octaves (\$3521\\text{ Hz}\$, \$1761\\text{ Hz}\$, \$880\\text{ Hz}\$, \$440\\text{ Hz}\$, \$220\\text{ Hz}\$, \$110\\text{ Hz}\$, \$55\\text{ Hz}\$, \$27.5\\text{ Hz}\$) \[3, 9\].

\---

\#\# 📁 Repository Structure  
├── hardware/ │   ├── biri.kicad\_sch          \# KiCad 8 Schematic │   ├── biri.kicad\_pcb          \# PCB Layout (10cm x 7cm) │   └── gerbers/               \# Gerber ZIP files ready for JLCPCB / PCBWay ├── docs/ │   ├── Biri.jpg                \# High-res bench photo │   ├── Biri\_Schematic.pdf      \# Exported PDF Schematic │   └── Biri\_PCB\_Top.png        \# KiCad 3D Raytrace Rendering └── [README.md](http://README.md)

\#\# 🛠️ Bill of Materials (Key Components)

\| Qty \| Component \| Reference \| Description \|  
\|---\|---\|---\|---\|  
\| 2 \| CD4040BE \| IC1, IC2 \| 12-Bit CMOS Binary Ripple Counter DIP-16 \[3, 4\] \|  
\| 1 \| LM386N-1 \| IC3 \| Low Voltage Audio Power Amplifier DIP-8 \[1-4\] \|  
\| 1 \| 2N7000 \| Q1 \| N-Channel MOSFET TO-92 (Pierce Oscillator) \[1, 2, 4\] \|  
\| 63 \| 1N4148 \| D1–D63 \| High-Speed Switching Signal Diodes (DO-35) \[1, 2, 4\] \|  
\| 1 \| 4.000 MHz \| X1 \| HC-49/US Fundamental Quartz Crystal \[1-4\] \|  
\| 20 \| Tactile Switches \| SW1–SW20 \| 6mm × 6mm Pushbuttons (12 Keys \+ 8 Octaves) \[3, 11\] \|  
\| 1 \| 4Ω Speaker \| SPK1 \| 40 mm Dynamic Mylar Speaker \[1, 2, 4\] \|