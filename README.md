NOTE: Although the project seem to be able to carry a 50 Ohm resistor but it still have impractical
characteristics as I cannot find the same technology node of CMOS and BJT. In this
project, it just pairing 018 micrometes with discrete BJT. So there is no really practical
application of this.

This project presents the internal circuit design of a high-current operational amplifier
(Op-Amp) implemented in BiCMOS technology. Operating from a ±5 V dual supply, the
Op-Amp is capable of driving a heavy 50 Ω resistive load. The architecture combines the
high input impedance advantage of CMOS transistors with the superior transconductance
and current-driving capability of BJTs. The circuit consists of five core functional blocks:
a PTAT Cascode current reference, a CMOS Cascode differential input stage, a Flipped
Voltage Follower (FVF) buffer, a common-source main gain stage with Miller compensation,
and a Class AB output stage.
LTspice simulation results demonstrate that the amplifier achieves an open-loop DC
gain AOL ≈ 70.8 dB (≈ 3466) across a 50 Ω load, a unity-gain bandwidth (GBW) of
approximately 4.83 MHz, a phase margin (PM) of 46.83◦, and a peak output current of
nearly 20 mA, meeting the requirements for a 50 Ω coaxial line driver and dedicated audio
amplifier.
Keywords: BiCMOS, Op-Amp, 50 Ω Line Driver, Flipped Voltage Follower (FVF), PTAT,
Class AB, Miller Compensation.
Circuit Schematic:
<img width="2566" height="1130" alt="Screenshot 2026-12-15 151330" src="https://github.com/user-attachments/assets/7996c2c8-6689-4b8f-9817-30b25ca141d0" />
Design Specification:
<img width="986" height="326" alt="thongso" src="https://github.com/user-attachments/assets/1e74caec-317d-4e8c-aa76-d4b9939cc939" />
Simulation:
-Bode Plot:
<img width="936" height="680" alt="Screenshot 2026-12-15 142122" src="https://github.com/user-attachments/assets/cf995acb-c412-435c-9479-665046c759b9" />
A0, Bandwidth, Phase Margin:
<img width="888" height="132" alt="BW" src="https://github.com/user-attachments/assets/9a7473e0-3317-4a05-ad14-e80aa5968936" />


