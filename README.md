# Grid-Connected ANFIS-Based Solar PV–BESS EV Fast-Charging Station

MATLAB/Simulink model of a grid-connected solar PV and Battery Energy Storage System (BESS) electric vehicle fast-charging station developed during the S. N. Bose Summer Internship at NIT Silchar (Jun 2026 – Jul 2026).

## System Overview
* **Solar PV Array:** 19.23 kWp array with ANFIS-based MPPT control
* **DC Bus:** Regulated 700 V DC bus
* **EV Charging Ports:** Dual 10 kW CC/CV fast-charging ports
* **Energy Storage (BESS):** 400 V, 100 Ah battery bank managed by a rule-based Energy Management System (EMS)
* **Grid Interface:** 50 kVA two-level Voltage Source Converter (VSC) connected to an 11 kV utility grid via an LCL filter and a 100 kVA Dyn11 transformer

## Tools Used
* MATLAB R2025a
* Simulink (Specialized Power Systems / Simscape Electrical)
* Fuzzy Logic Toolbox (ANFIS)

## Files
* `*.slx` – Main Simulink model file
* `figures/` – Simulation waveforms and system block diagram *(optional)*

## Author
**Hamim Dilshad Hussain**  
B.Tech. Electrical Engineering, NIT Silchar
