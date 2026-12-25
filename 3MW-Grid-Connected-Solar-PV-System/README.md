# ☀️ 3 MW Grid-Connected Solar PV System

A MATLAB/Simulink project modelling a grid-connected photovoltaic (PV) generation system. The model combines a PV array, maximum power point tracking (MPPT), a DC–DC boost converter, a DC-link, a three-phase voltage-source inverter, synchronization and control loops, and a three-phase grid connection.

> **Project designation:** 3 MW grid-connected solar PV system  
> **Simulation platform:** MATLAB / Simulink  
> **Model file:** `Grid_Connected_PV_System.slx`

The 3 MW rating is the project designation. Confirm the actual rated capacity from the PV array, converter, inverter, and grid-side parameter settings in the Simulink model before using it as a validated simulation result.

---

## 1. System Overview

The uploaded Simulink model shows the following main power-conversion path:

```text
Solar PV Array
     │
     ▼
DC–DC Boost Converter ◄──── MPPT Controller / PWM
     │
     ▼
DC-Link Capacitor
     │
     ▼
Three-Phase Voltage-Source Inverter
     │
     ▼
Three-Phase V-I Measurement
     │
     ▼
Grid-Side Series Inductors
     │
     ▼
Three-Phase Grid
```

A separate control section measures electrical signals, transforms three-phase quantities between abc and dq0 reference frames, uses PID controllers, and obtains grid angle/frequency information from a three-phase phase-locked loop (PLL).

## 2. Complete Simulink Model

The diagram below is the uploaded overall circuit model. It is shown first so visitors can understand how the PV source, DC–DC converter, inverter, control system, and grid are connected.

![Complete MATLAB Simulink model of the grid-connected PV system](./Grid%20connected%20PV%20system.png)

*Figure 1 — Complete grid-connected PV system model in MATLAB/Simulink.*

## 3. Main Subsystems

### 3.1 Solar PV Array

The PV Array block represents the solar generation source. The visible model inputs are:

- Solar irradiance: **1000** (typically specified in W/m²; confirm the block input units).
- Temperature: **25** (typically specified in °C; confirm the block input units).

The PV array provides DC voltage and current to the boost-converter stage.

### 3.2 Maximum Power Point Tracking (MPPT)

A MATLAB Function block labelled `mppt` receives PV voltage and current signals through a Bus Selector. It generates a duty/reference signal (`Dref`) for the DC–DC converter's PWM generator.

MPPT is intended to adjust the converter operating point so that the PV array operates near its maximum power point as irradiance and temperature change. The exact MPPT algorithm should be confirmed by inspecting the MATLAB Function code.

### 3.3 DC–DC Boost Converter

The boost stage in the diagram contains:

- Input inductor
- IGBT switching device
- Diode
- DC-link capacitor
- PWM Generator (DC-DC)

The converter raises and regulates the PV-side DC voltage for the inverter DC input. The control section includes a visible **600** reference constant associated with DC-link voltage control; verify its units and role in the model parameters.

### 3.4 DC-Link

The DC-link capacitor provides an intermediate DC energy-storage stage between the boost converter and the inverter. A Voltage Measurement block and scope monitor the DC-link response.

### 3.5 Three-Phase Inverter

A Universal Bridge block converts DC-link power into three-phase AC. Its gate signal is supplied by the control/PWM subsystem.

### 3.6 Grid Synchronization and Control

The visible control subsystem includes:

- Three-phase PLL for grid phase/frequency estimation
- abc-to-dq0 and dq0-to-abc transformations
- PID controllers
- Reference and measured-signal summation
- Multiplexing/demultiplexing blocks

The PLL provides the grid angle used by the reference-frame transformations. The control loops use measured and reference signals to generate inverter control commands. Confirm the exact control strategy and PID tuning from the model configuration.

### 3.7 Grid Interface and Measurements

The inverter connects through three-phase V-I measurement blocks and series inductive branches to a Three-Phase Source. The measurement blocks provide signals for observing grid-side voltage, current, and power.

---

## 4. Simulation Results and Scope Captures

The uploaded screenshots are arranged in the order of the system operation: PV generation, DC-link voltage response, three-phase electrical waveforms, and grid-side power measurements.

### 4.1 PV Array Voltage, Current, and Power

The scope titled `<V_PV>` and `<I_PV>` displays PV voltage and current, with a product signal shown in the lower plot. This is the PV-side monitoring capture.

![PV array voltage current and power scope](./PV%20power.png)

*Figure 2 — PV voltage, PV current, and the product signal used to observe PV power.*

### 4.2 DC-Link Voltage Response

The following scope capture is connected to the DC-link voltage measurement path in the model. It shows a large initial transient followed by a comparatively steady response. Use the model's measurement settings and exported data to determine the exact voltage value and settling characteristics.

![DC link voltage response scope](./designing%20voltage.png)

*Figure 3 — DC-link voltage response captured from Scope3.*

### 4.3 Three-Phase Voltage and Current Waveforms

The Scope1 screenshot contains multiple three-phase waveform groups. The upper group appears sinusoidal and balanced; other groups show switching-related/current waveform detail. The precise signal assignment should be confirmed from the Scope1 input wiring and signal labels in Simulink.

![Three phase voltage and current waveforms](./scope%201.png)

*Figure 4 — Three-phase electrical waveforms monitored by Scope1.*

### 4.4 Grid-Side Active and Reactive Power

The grid measurement subsystem includes a block with `P` and `Q` outputs, which are connected to Scope2. The screenshot shows the corresponding power traces. The displayed scale and transient should be checked against logged simulation data before quoting numerical power or reactive-power values.

![Grid side active and reactive power scope](./scope2.png)

*Figure 5 — Active and reactive power signals monitored at the grid interface.*

---

## 5. Model Files

| File | Description |
|---|---|
| `Grid_Connected_PV_System.slx` | Main MATLAB/Simulink model |
| `Grid connected PV system.png` | Overall circuit diagram |
| `PV power.png` | PV voltage, current, and product/power scope |
| `designing voltage.png` | DC-link voltage response scope |
| `scope 1.png` | Three-phase waveform scope |
| `scope2.png` | Active/reactive power scope |

## 6. Software Requirements

- MATLAB
- Simulink
- Required electrical power-system libraries for the blocks used in the model (for example, the library providing the PV Array, Universal Bridge, PLL, and measurement blocks)

The exact MATLAB release and toolbox versions have not yet been recorded. If MATLAB reports missing blocks, check which library provides the unavailable block and install/enable the corresponding toolbox.

## 7. How to Open and Run

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the `3MW-Grid-Connected-Solar-PV-System` folder.
4. Open `Models/Grid_Connected_PV_System.slx` (or the model at the project root if you have not reorganized the files).
5. Review the PV array, converter, DC-link, inverter, PLL, controller, and grid parameters.
6. Check the simulation stop time and solver/power-system configuration.
7. Run the simulation.
8. Open the scopes and compare the PV-side, DC-link, inverter, and grid-side signals.

## 8. Further Validation and Analysis

For a complete engineering report, record and document these values from the model and simulation logs:

- PV array rated power and number of series/parallel modules
- Irradiance and temperature conditions
- MPPT algorithm and tracking performance
- Boost-converter input/output voltage and duty ratio
- DC-link reference, average voltage, and ripple
- Inverter output voltage/current and frequency
- Grid voltage, current, frequency, and phase synchronization
- Active power (P), reactive power (Q), and power factor
- Harmonic distortion / THD, if measured

Do not treat the project name or scope-axis appearance as proof of a 3 MW delivered output. Add numerical claims only after checking model ratings and validated simulation data.

## 9. Current Project Structure

```text
3MW-Grid-Connected-Solar-PV-System/
├── README.md
├── Models/
│   └── Grid_Connected_PV_System.slx
├── Images/
│   └── Grid connected PV system.png
└── Results/
    ├── PV power.png
    ├── designing voltage.png
    ├── scope 1.png
    └── scope2.png
```

*The repository currently stores the uploaded model and screenshots together. The structure above is a suggested organization; move files into these subfolders if you want the folders to match exactly.*

## 10. Project Notes

This documentation is based on the uploaded circuit screenshot and scope images. The Simulink `.slx` file is included as the executable model, but its internal block parameters and MATLAB Function implementation have not been independently inspected here. Please verify component ratings, controller logic, and quantitative results directly in MATLAB before using them in a technical report.

---
