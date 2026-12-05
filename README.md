# 400 V SiC Half-Bridge Gate Driver & Double Pulse Test Board (Rev 2.0)

![PCB 3D Render](Images/01_PCB_3D_Iso.png)

## Overview

**Objective:** To design a four-layer PCB for an isolated 400 V SiC MOSFET half-bridge gate driver and Double Pulse Test (DPT) evaluation board based on the UCC21750. The board integrates bipolar gate drive, short-circuit protection, and coaxial probing. The PCB layout was completed and DRC-checked in KiCad, and the switching and fault behaviour was verified through LTspice simulation.

This project is an improved revision (2.0) of a two-layer UCC21520 gate driver that I designed earlier. It upgrades from a bootstrap +15 V / 0 V supply and 3-pin MOSFETs to a four-layer board with isolated +15 V / −3 V bipolar supplies (R12P21503D), 4-pin Kelvin-source SiC MOSFETs (C3M0060065K), smart drivers with Active Miller Clamp and DESAT protection (UCC21750), and built-in coaxial DPT probing ports.

📄 **[LTspice Verification Report (PDF)](Docs/SiC_Gate_Driver_Rev2_LTspice_Report.pdf)**  
📄 **[PCB Layout & Isolation Report (PDF)](Docs/SiC_Gate_Driver_Rev2_PCB_Layout_Report.pdf)**

---

## Design Motivation

SiC MOSFETs are a newer type of transistor that can reduce losses by switching much faster than silicon IGBTs. The caveat is that fast switching makes the circuit highly sensitive to PCB parasitics. Basic 2-layer bootstrap drivers (like Rev 1.0) are vulnerable to Miller-induced false turn-on, source-inductance ringing, and lack fast short-circuit protection—critical since SiC devices only survive a short circuit for ~2–3 µs. This board combines a low-inductance 4-layer smart gate driver with coaxial Double Pulse Test (DPT) ports to safely characterize switching losses, overshoot, and fault protection before converter integration.

---

## System Block Diagram

![System Block Diagram](Images/02_System_Block_Diagram.png)

The 5 V control logic (PWM conditioning, ~100 ns dead-time, and fault lockout) is separated from the 400 V power stage by an 8.0 mm all-layer isolation barrier crossed only by the two UCC21750 drivers and two R12P21503D DC-DC converters. On the secondary side, each driver switches its C3M0060065K MOSFET at +15 V / −3 V while monitoring V<sub>DS</sub> through a DESAT network, and the low-side device is instrumented with a coaxial shunt and MMCX/BNC probe ports.

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **DC Bus Voltage** | 400 V DC (20 A nominal DPT load current) |
| **Power Switches** | 2 × Wolfspeed C3M0060065K (650 V, 60 mΩ, TO-247-4 Kelvin source) |
| **Gate Drivers** | 2 × TI UCC21750DWR (5.7 kVrms isolation, 4 A Active Miller Clamp, DESAT + soft turn-off) |
| **Gate-Drive Supply** | +15 V / −3 V per channel via 2 × RECOM R12P21503D isolated DC-DC converters |
| **Hardware Dead Time** | ~100 ns via RC and Schmitt-trigger AND gate network (bypassable for DPT) |
| **PCB Stackup** | 4-layer, 140 mm × 100 mm, 2 oz outer / 1 oz inner copper (JLC04161H-7628) |
| **Isolation & Clearance** | 8.0 mm primary-to-secondary gap, 4.0 mm HS-to-LS gap, 2.5 mm outer HV clearance |

---

## Hardware Design and PCB Layout

### 1. Schematic

The schematic is made up of four hierarchical sheets: auxiliary power, control logic, gate driver and the 400 V power stage. A 12 V bench input enters through a reverse-polarity Schottky diode (D1) and 15 V TVS (D2), feeding two isolated DC-DC converters (U2 and U3 – R12P21503D) as well as a 5 V LDO (U1 – TPS70950) that powers the control logic and the primary side of the gate drivers.

To control the gate drivers, external PWM signals can enter through J2 with 10 kΩ pull-downs and 100 Ω series resistors. An RC network (1.2 kΩ and 100 pF C0G) is used to add ~100 ns of turn-on dead time while turn-off is kept fast via a parallel BAT54WS Schottky diode. When Double Pulse Testing is intended to be performed, jumpers J3 and J4 bypass the dead-time circuit so DPT waveforms from a pulse generator on J2 pass directly to the drivers. FLT and RDY pins of both drivers will shut the PWM channels down until pushbutton SW1 is pressed to reset.

The MOSFETs are driven by each UCC21750 through separate resistance paths (4.7 Ω – R16 and R19 for turn-on and 2.2 Ω – R17 and R20 for turn-off). The CLMPI pin is wired directly to the gate to clamp Miller current. 10 kΩ pull-down resistors (R26 and R27) ensure the gates are off when unpowered. Short-circuit protection is also present: each DESAT pin gets a 56 pF C0G blanking capacitor, a BAT54WS diode, a 1 kΩ resistor, and two series 1200 V STTH112A diodes to sense the MOSFET drain. Two 2-pin jumpers (J5 and J6) disable DESAT while DPT is conducted.

Moving on to the power stage, the 400 V bus is stabilized by 20 µF / 600 V film capacitors (C30 and C31) and four 100 nF / 630 V ceramic capacitors (C32–C35). Four series 33 kΩ bleeder resistors (R22–R25) are also present (100 V experienced by each). For high precision measurement, a 0.1 Ω coaxial shunt (R28, SDN-414-10) probes the low-side drain current; a vertical MMCX jack (J11) and a 500 Vrms BNC jack probe the low-side V<sub>GS</sub> and V<sub>DS</sub>.

### 2. Four-Layer PCB Layout

![2D PCB Floorplan](Images/07_PCB_Floorplan.png)

The board is organized left to right from the 12 V/5 V logic to the 400 V power stage. An 8.0 mm copper-free gap is maintained through all four layers between the primary and secondary sides, upon which only U2, U3, U6, and U7 are allowed to sit. The high-side and low-side gate driver sections similarly have a 4.0 mm all-layer horizontal gap.

As a major improvement from rev 1.0, the power loop inductance is drastically reduced by placing a +400V_BUS copper pour on the top layer directly above the GNDPWR return plane on Layer 2 across a 0.21 mm prepreg.

To avoid adding stray capacitance, the inner and bottom copper planes are cut out beneath the switch node (SW) and under the four STTH112A DESAT diodes. On the bottom layer, the GNDPWR pour is kept clear of the +400 V M4 lug (J7) so a metal nut or washer does not unintentionally short to ground when tightened.

![Zoomed Gate Drive Layout](Images/08_Gate_Drive_Zoom.png)

The gate drive traces (turn-on, turn-off, and CLMPI) run directly to the MOSFET gates on the top layer with no vias, sitting right above their Layer 2 return planes (COM_HS and COM_LS). On the low-side switch (Q4), COM_LS connects only to the Kelvin source pin (Pin 3) and the V<sub>GS</sub> MMCX shield, keeping it separate from GNDPWR. Finally, the V<sub>DS</sub> BNC shield (J12) links to the top of the current shunt (S2_P) instead of GNDPWR so the voltage drop across the shunt does not influence the V<sub>DS</sub> measurement.

---

## LTspice Simulation

![LTspice Schematic](Images/03_LTspice_Schematic.png)

![Turn-Off Waveform](Images/04_Turn_Off_Zoom.png)
![Turn-On and Miller Clamp Waveform](Images/05_Turn_On_Miller.png)
![DESAT Fault Waveform](Images/06_DESAT_Fault.png)

The half-bridge and DESAT network were simulated in LTspice 26.1 using Wolfspeed's C3M0060065K model at 400 V DC and 20 A. Lumped parasitics were added for the bus and shunt loop (10 nH positive bus, 10 nH negative bus, 2 nH shunt), capacitor ESR/ESL, and 3 nH on the gate traces. The Double Pulse Test used a 200 µH load inductor, and the short-circuit DESAT check reduced the load inductance to 100 nH.

### Results

| Objective | Achieved result |
| :--- | :--- |
| 1. Keep turn-off overshoot within the 650 V MOSFET rating | Peak V<sub>DS</sub> reached 498.8 V (+98.8 V overshoot) at 98.2 V/ns and −3.47 A/ns, leaving 151.2 V of margin. |
| 2. Evaluate switching losses at 400 V / 20 A | Simulated E<sub>off</sub> was 10.49 µJ and E<sub>on</sub> was 30.71 µJ (41.20 µJ total, or 4.12 W per device at 100 kHz), with a 37.70 A turn-on current peak. |
| 3. Prevent Miller-induced false turn-on on the high side | Without the Active Miller Clamp, V<sub>GS</sub> peaked at +2.46 V (above the ~2.1 V threshold). With the clamp engaged, the peak stayed at −0.27 V. |
| 4. Verify DESAT noise margin during normal switching | At 20 A, V<sub>DESAT</sub> clamped at 2.82 V, well below the 9.0 V trip threshold. |
| 5. Verify DESAT short-circuit response time | Under a 100 nH hard short circuit, V<sub>DESAT</sub> crossed 9.0 V in 238.7 ns, clearing in under 1 µs with driver delay and 400 mA soft turn-off. |

Before proceeding with PCB fabrication, the LTspice simulations indicate that the half-bridge can switch safely at 400 V / 20 A. The power loop keeps V<sub>DS</sub> overshoot well under the 650 V device rating, the Active Miller Clamp prevents high-side shoot-through, and the DESAT network clears a hard short circuit comfortably within SiC's ~2–3 µs withstand limit. The switching energies recorded during turn-on and turn-off also provide the baseline thermal load for each MOSFET to analyze efficiency and size heatsinks. To verify real-world ringing and thermal behaviour, physical fabrication and bench testing still need to be done.

---

## Selected Bill of Materials (BOM)

The table below lists the core power, driver, protection, and probing components. The complete 102-component BOM is available in [`Fabrications/BOM_Gate_Driver.csv`](Fabrications/BOM_Gate_Driver.csv).

| Ref. | Qty. | Value / Role | Footprint | Manufacturer | Part Number (MPN) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| Q3, Q4 | 2 | 650 V, 60 mΩ SiC MOSFET | TO-247-4 | Wolfspeed | C3M0060065K |
| U6, U7 | 2 | Isolated smart gate driver | SOIC-16W | Texas Instruments | UCC21750DWR |
| U2, U3 | 2 | Isolated DC-DC (+15 V / −3 V) | SIP-7 | RECOM | R12P21503D |
| U1 | 1 | 5 V logic LDO | SOT-23-5 | Texas Instruments | TPS70950DBVR |
| U4, U5 | 2 | Quad Schmitt-trigger AND gate | SOIC-14 | Texas Instruments | SN74HCS08DR |
| C30, C31 | 2 | 20 µF / 600 V DC-link film cap | 4-pin radial | KEMET | C4AQHBW5200P3FJ |
| C32–C35 | 4 | 100 nF / 630 V local HF MLCC | 1812 SMD | Generic / TDK | — |
| D7, D9, D11, D12 | 4 | 1200 V ultrafast DESAT diode | SMA | STMicroelectronics | STTH112A |
| R16, R19 / R17, R20 | 4 | 4.7 Ω (on) / 2.2 Ω (off) gate resistor | 1206 SMD | Pulse-rated | — |
| R28 | 1 | 0.1 Ω coaxial current shunt | Radial coax | T&M Research | SDN-414-10 |
| J11 | 1 | Vertical MMCX jack (V<sub>GS</sub>) | THT MMCX | Molex | 0734151471 |
| J12 | 1 | 500 Vrms vertical BNC jack (V<sub>DS</sub>) | THT BNC | Amphenol RF | 112404 |

---

## Design Limitations and Possible Improvements

1. All switching and fault results are currently based on LTspice simulation; the board has not yet been fabricated or hardware-validated.
2. Heatsinks were omitted from the DPT layout to allow the V<sub>GS</sub> MMCX jack (J11) to be placed directly beside Q4. Average power during pulsed testing is negligible, so this is acceptable. Continuous 100 kHz operation will require electrically isolated or floating clip-on TO-247 heatsinks, as the C3M0060065K back tab is connected to Drain.
3. The SDN-414-10 coaxial shunt is a specialized component with higher cost and longer lead time. For initial low-cost bring-up, the shunt footprint can be bridged with a short copper strap, with drain current measured using an external current probe.

---

## Applications

* **SiC Device Characterization (DPT):** Measuring switching energy (E<sub>on</sub>, E<sub>off</sub>), voltage overshoot, and gate-resistor trade-offs for 650 V TO-247-4 SiC MOSFETs.
* **Gate-Drive & Protection Validation:** Benchmarking Active Miller Clamp immunity and DESAT short-circuit response in a controlled lab setup.
* **400 V Power Converters:** The isolated half-bridge and smart gate-driver stage serves as a building block for EV traction inverters, onboard chargers (OBCs), solar inverters, and high-frequency DC-DC converters (with appropriate heatsinking).
```[cite: 4]
