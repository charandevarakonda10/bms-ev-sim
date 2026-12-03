# BMS - Battery Management System

> Battery protection for EV using MATLAB / Simulink R2026a

## 1. What is this project?

This project is a Battery Management System (BMS) for an Electric Vehicle.

It checks 4 battery cells and temperature. If anything is dangerous,
it turns OFF the battery and stops the motor.

**Goal:** If battery is safe, motor can run. If battery is in danger,
battery must be disconnected.

No need to draw Simulink by hand. `BMS.m` will build the model and run it.

**Model:** `bms_sim.slx`  
**Time:** 0 to 3.0 sec

## 2. Files

| File | Work |
| :--- | :--- |
| `BMS.m` | Main file. Builds and runs the model |
| `bms_sim.slx` | Simulink model (made by BMS.m) |
| `README.md` | This file |

## 3. How BMS Works?
| State | When? | What happens? |
| :--- | :--- | :--- |
| NORMAL | All cells 150-210V, Temp below 50C | Contactor ON, Motor can run at 100% |
| DERATE | Cell above 210V OR Temp above 50C | Warning. Motor speed is reduced to 50% |
| FAULT | Cell above 230V OR Cell below 120V OR Temp above 65C | Danger. Contactor OFF, Motor OFF |
| RESET | `rst = 1` | Fault is cleared, back to NORMAL |
### Fault Types

| Fault | Means | Condition |
| :--- | :--- | :--- |
| OV | Over Voltage | Cell > 230V |
| UV | Under Voltage | Cell < 120V |
| OT | Over Temperature | Temp > 65C |

## 4. Code Meaning
`StopTime` = 3.0 means simulation runs for 3 seconds.
`FixedStep` = 0.01 means it checks every 10 ms, like a real BMS.

## 5. Waveform results
Scope has three plots
- Plot 1 - Cell Voltages
- 0 to 0.8s: All cells are at ∼180V. Battery is healthy.
- 0.8 to 2.3s: One cell goes to ∼210V. This is warning.
- At 2.3s: One cell goes to ∼230V (OV) or drops to ∼100V (UV). Fault is found.
- After 2.8s: After reset, all cells come back to ∼180V.
- Meaning: BMS is checking cell voltages correctly.
- Plot 2: Temperature + Contactor
- 0 to 0.8s: Temp is ∼35C. Contactor = 1 (ON). Battery is connected.
- 0.8 to 2.3s: Temp goes to ∼55C. Contactor is still ON, but power is reduced to 50%.
- At 2.3s: Temp goes to ∼70C. Contactor goes from 1 to 0 (OFF). Battery is disconnected.
- At 2.8s: After reset, contactor goes back to 1 (ON).
- Meaning: When temperature rises, BMS first gives warning, then turns OFF to save battery.
- Plot 3: Flags
- Normal: fault = 0, derate = 0, contactor = 1
- Derate: derate = 1, fault = 0, contactor = 1
- Fault: fault = 1, contactor = 0
- Reset: fault = 0, contactor = 1
- Meaning: Flags control the contactor ON / OFF.
- Timeline
- | Time | What happened? |
  |:----|:----|
  |0.0s |Battery OK, Contactor ON|
  |0.8s| Temperature high, Derate ON, Power 50%|
  |2.3s| Fault, Contactor OFF, Motor OFF|
  |2.8s| Reset, Back to Normal|
## 6. Result
- OV fault is detected
- UV fault is detected
- OT fault is detected
- Derate works - power is reduced before fault
- Contactor works - OFF in fault, ON in normal
- Recovery works - after reset, system starts again
- Conclusion: BMS is working correctly. Battery is protected.
## 7. How to run?
- Open MATLAB R2026a
- Open BMS.m
- Click Run
- Model will build and Scope will open
  **To Test**
- Normal: v1 = 180, temp = 35
- Derate: temp = 55
- OV Fault: v1 = 230
- UV Fault: v1 = 110
- OT Fault: temp = 70
