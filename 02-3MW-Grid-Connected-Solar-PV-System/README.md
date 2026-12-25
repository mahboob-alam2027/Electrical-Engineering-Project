# ☀️ 3 MW Grid-Connected Solar PV System

A MATLAB/Simulink model of a grid-connected photovoltaic (PV) generation system. The uploaded model combines a PV array, maximum power point tracking (MPPT), a DC–DC boost converter, a DC link, a three-phase inverter, grid synchronization and control loops, and a three-phase grid interface.

> **Project designation:** 3 MW Grid-Connected Solar PV System  
> **Simulation platform:** MATLAB / Simulink  
> **Model file:** `Grid_Connected_PV_System.slx`

The 3 MW rating is the project designation. Confirm the actual rated capacity from the PV array, converter, inverter, and grid-side parameter settings before treating it as a validated simulation output.

---

## 1. System Overview

The power-conversion path represented by the Simulink model is:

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

A separate control section measures electrical signals, transforms three-phase quantities between abc and dq0 reference frames, uses PID controllers, and obtains grid phase/frequency information from a three-phase phase-locked loop (PLL).

## 2. Complete Simulink Circuit Diagram

The complete uploaded circuit is shown first to help readers understand the connections between the PV source, converter, inverter, control subsystem, and grid.

![Complete MATLAB Simulink model of the grid-connected PV system](./Grid%20connected%20PV%20system.png)

*Figure 1 — Complete grid-connected PV system model in MATLAB/Simulink.*

## 3. Main Subsystems

### 3.1 Solar PV Array

The PV Array block represents the solar generation source. The visible model inputs are:

- Irradiance constant: **1000** (typically W/m²; confirm the block input units).
- Temperature constant: **25** (typically °C; confirm the block input units).

The PV array supplies DC voltage and current to the boost-converter stage.

### 3.2 Maximum Power Point Tracking (MPPT)

A MATLAB Function block labelled `mppt` receives PV voltage and current signals through a Bus Selector. It generates a reference/duty signal labelled `Dref` for the DC–DC converter's PWM generator.

The purpose of MPPT is to adjust the converter operating point so the PV array operates near its maximum power point as irradiance and temperature vary. The exact MPPT algorithm should be confirmed by reviewing the MATLAB Function code.

### 3.3 DC–DC Boost Converter

The boost-converter stage contains an inductor, IGBT switching device, diode, and capacitor. A PWM Generator (DC-DC) drives the IGBT.

The converter raises the PV-side DC voltage to the DC-link level. The control section also shows a reference constant labelled **600** associated with DC-link voltage control; verify its units and exact role in the model.

### 3.4 DC Link

The DC-link capacitor provides an intermediate energy-storage stage between the boost converter and inverter. A Voltage Measurement block and scope monitor the DC-link voltage response.

### 3.5 Three-Phase Inverter

A Universal Bridge converts DC-link power into three-phase AC. Its gate signals are supplied by the inverter control/PWM subsystem.

### 3.6 Grid Synchronization and Control

The visible control subsystem includes:

- Three-phase PLL for grid phase/frequency estimation
- abc-to-dq0 and dq0-to-abc transformations
- PID controllers
- Reference and measured-signal summation
- Multiplexing and demultiplexing blocks

The PLL provides grid-angle information for reference-frame transformations. The control loops compare reference and measured signals to generate inverter control commands. Confirm the exact control strategy and PID tuning from the model settings.

### 3.7 Grid Interface and Measurements

The inverter connects through three-phase V-I measurement blocks and series inductive branches to a Three-Phase Source. These measurement blocks provide signals for monitoring grid-side voltage, current, and power.

---

## 4. Simulation Results and Scope Captures

The uploaded screenshots are presented in the order of the system operation: PV generation, DC-link voltage response, three-phase electrical waveforms, and grid-side power measurements.

### 4.1 PV Array Voltage, Current, and Power

The PV monitoring scope displays PV voltage and current signals. A product block combines the voltage and current signals to observe PV power.

![PV array voltage current and power scope](./PV%20power.png)

*Figure 2 — PV voltage, PV current, and the product signal used to observe PV power.*

### 4.2 DC-Link Voltage Response

The DC-link measurement is connected to a scope in the model. The uploaded capture shows an initial transient followed by a comparatively steady response. Use logged simulation data to determine the exact voltage, ripple, and settling time.

![DC link voltage response scope](./designing%20voltage.png)

*Figure 3 — DC-link voltage response captured from the Simulink model.*

### 4.3 Three-Phase Voltage and Current Waveforms

The uploaded Scope1 capture contains three-phase waveform groups. The precise assignment of each trace should be confirmed from the scope input wiring and signal labels in Simulink.

![Three phase voltage and current waveforms](./scope%201.png)

*Figure 4 — Three-phase electrical waveforms monitored by Scope1.*

### 4.4 Grid-Side Active and Reactive Power

The grid measurement subsystem includes a block with active-power (P) and reactive-power (Q) outputs connected to Scope2. The screenshot shows the corresponding power traces. Check the scope scaling and logged simulation data before quoting numerical values.

![Grid side active and reactive power scope](./scope2.png)

*Figure 5 — Active and reactive power signals monitored at the grid interface.*

---

## 5. Project Files

| File | Description |
|---|---|
| `Grid_Connected_PV_System.slx` | Main MATLAB/Simulink model |
| `Grid connected PV system.png` | Complete circuit diagram |
| `PV power.png` | PV voltage, current, and product/power scope |
| `designing voltage.png` | DC-link voltage response scope |
| `scope 1.png` | Three-phase waveform scope |
| `scope2.png` | Active and reactive power scope |

## 6. Software Requirements

- MATLAB
- Simulink
- The electrical power-system libraries required by the model blocks (for example, the libraries providing the PV Array, Universal Bridge, PLL, and measurement blocks)

The exact MATLAB release and toolbox versions have not yet been recorded. If MATLAB reports missing blocks, identify the library for the unavailable block and install or enable the corresponding toolbox.

## 7. How to Open and Run the Model

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to this project folder.
4. Open `Grid_Connected_PV_System.slx`.
5. Review the PV array, converter, DC-link, inverter, PLL, controller, and grid parameters.
6. Check the simulation stop time, solver, and power-system configuration.
7. Run the simulation.
8. Open the scopes and inspect the PV-side, DC-link, inverter, and grid-side signals.

## 8. Further Validation and Analysis

For a complete engineering report, record these values from the model and simulation logs:

- PV array rated power and series/parallel module configuration
- Irradiance and temperature conditions
- MPPT algorithm and tracking performance
- Boost-converter input/output voltage and duty ratio
- DC-link reference, average voltage, and ripple
- Inverter output voltage, current, and frequency
- Grid voltage, current, frequency, and phase synchronization
- Active power (P), reactive power (Q), and power factor
- Harmonic distortion / THD, if measured

Do not treat the project name or scope-axis appearance as proof of a 3 MW delivered output. Add numerical claims only after checking the model ratings and validated simulation data.

## 9. Notes

This documentation is based on the uploaded circuit screenshot and scope images. The Simulink model is included, but its internal block parameters and MATLAB Function implementation have not been independently validated here. Verify component ratings, controller logic, and quantitative results directly in MATLAB before using them in a technical report.
