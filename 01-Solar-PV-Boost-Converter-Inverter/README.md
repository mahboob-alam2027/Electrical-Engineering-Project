# ☀️ Solar PV Boost Converter & Inverter

A MATLAB/Simulink study of a solar photovoltaic (PV) power-conversion system using a **DC–DC boost converter** and a **DC–AC inverter**. This project compares the inverter output **before and after adding an LC filter**, and includes two complete Simulink circuit configurations.

> **Simulation software:** MATLAB / Simulink  
> **Main comparison:** PV system without an output LC filter vs. PV system with an output LC filter

---

## 📌 Project at a Glance

The PV array supplies the DC side of the system. A boost-converter stage raises the DC-link voltage, and a PWM-controlled inverter converts the DC power into an AC output. The filtered configuration adds an LC stage at the inverter output.

### Power-conversion path

```text
Solar PV Array → Boost Converter → DC Link → PWM Inverter → AC Output
                                                        ↓
                                                  Optional LC Filter
```

## ⚡ Complete Simulink Circuit Diagrams

The two diagrams below are the main circuit designs in this project. They are presented in circuit-comparison order: **first without the output LC filter, then with the LC filter**.

### 1. PV system without LC filter

This configuration shows the PV array, boost-converter stage, DC link, PWM inverter, and load without an LC filter connected at the inverter output.

![Complete Solar PV system without LC filter](./PV_System_Without_LC_Filter.png)

*Figure 1 — Complete MATLAB/Simulink model without the output LC filter.*

### 2. PV system with LC filter

This configuration adds an inductor-capacitor (LC) filter between the inverter and the load. The filter is intended to attenuate high-frequency switching components and produce a smoother AC output waveform.

![Complete Solar PV system with LC filter](./PV_System_LC_Filter.png)

*Figure 2 — Complete MATLAB/Simulink model with the output LC filter.*

## 📈 Simulation Waveforms — In Power-Conversion Order

The following results are arranged along the system's energy-conversion path: **PV/boost-converter DC voltage first, followed by the inverter AC output before and after filtering**.

### 3. DC voltage before the boost converter

The uploaded scope capture is labelled **120 V** and shows the measured DC voltage before the boost-converter stage.

![DC voltage before boost converter - 120 V](./Before%20Boost%20Converter%20(120V).png)

*Figure 3 — DC-side voltage before the boost converter (image filename indicates 120 V).*

### 4. DC voltage after the boost converter

The next scope capture is labelled **240 V** and shows the boosted DC voltage. It rises from its initial value and settles with visible switching ripple.

![DC voltage after boost converter - 240 V](./After%20Boost%20converter%20(240V).png)

*Figure 4 — DC-side voltage after the boost converter (image filename indicates 240 V).*

### 5. Inverter AC output before LC filtering

Before the LC filter, the inverter output waveform contains high-frequency PWM switching pulses. This is the unfiltered inverter-side waveform shown in the uploaded scope capture.

![Inverter AC waveform before LC filter](./Inverter%20(AC%20current)%20before%20LC%20connection.png)

*Figure 5 — Inverter AC waveform before the LC filter.*

### 6. Inverter AC output after LC filtering

After the LC filter, the uploaded scope capture shows a much smoother, approximately sinusoidal waveform. This illustrates the filtering effect on the inverter output.

![Inverter AC waveform after LC filter](./Inverter%20(AC%20current)%20after%20LC%20connection.png)

*Figure 6 — Inverter AC waveform after the LC filter.*

## 🔍 What This Project Demonstrates

- A PV array connected to a DC–DC boost-converter stage.
- DC-link voltage conversion before the inverter.
- PWM-based DC–AC conversion using a universal bridge.
- Comparison of inverter output waveforms before and after LC filtering.
- The visual effect of an LC filter on high-frequency switching components.

**Important:** The descriptions above are based on the uploaded model diagrams and scope screenshots. Exact voltage, current, power, ripple, efficiency, and harmonic/THD values should be taken from validated simulation measurements; they are not inferred from screenshots.

## 🗂️ Project Files

| File | Description |
|---|---|
| `PV_System_Without_LC_Filter.slx` | Simulink model without output LC filter |
| `PV_System_With_LC_Filter.slx` | Simulink model with output LC filter |
| `PV_System_Without_LC_Filter.png` | Circuit diagram without LC filter |
| `PV_System_LC_Filter.png` | Circuit diagram with LC filter |
| `Before Boost Converter (120V).png` | DC voltage scope capture before boost converter |
| `After Boost converter (240V).png` | DC voltage scope capture after boost converter |
| `Inverter (AC current) before LC connection.png` | Inverter output waveform before LC filtering |
| `Inverter (AC current) after LC connection.png` | Inverter output waveform after LC filtering |

## 🧰 Requirements

- MATLAB
- Simulink
- Any additional Simulink/Simscape or Specialized Power Systems libraries required by the models, depending on the MATLAB release

The exact MATLAB release and required toolbox versions have not yet been documented. Please check the model dependencies in your MATLAB installation if a model reports missing blocks.

## ▶️ Run the Simulation

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the `01-Solar-PV-Boost-Converter-Inverter` project directory.
4. Open either `PV_System_Without_LC_Filter.slx` or `PV_System_With_LC_Filter.slx`.
5. Review the model parameters and simulation configuration.
6. Run the simulation and inspect the measurement scopes.
7. Compare the inverter output with and without the LC filter.

## 📊 Further Analysis

For a quantitative comparison, consider recording the following from both simulations:

- DC-link voltage and ripple
- Inverter output voltage and current
- Output frequency
- RMS voltage and current
- Total harmonic distortion (THD), if the required analysis tools are available
- LC filter component values and their effect on the output response

Add measured values and plots here after confirming them from the simulation.

## 📁 Current Folder Contents

```text
01-Solar-PV-Boost-Converter-Inverter/
├── README.md
├── PV_System_Without_LC_Filter.slx
├── PV_System_With_LC_Filter.slx
├── PV_System_Without_LC_Filter.png
├── PV_System_LC_Filter.png
├── Before Boost Converter (120V).png
├── After Boost converter (240V).png
├── Inverter (AC current) before LC connection.png
└── Inverter (AC current) after LC connection.png
```

## 👨‍💻 Author

Created as an electrical engineering simulation project. Contributions, suggestions, and technical feedback are welcome.
