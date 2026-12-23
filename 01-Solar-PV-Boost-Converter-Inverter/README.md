# ☀️ Solar PV Boost Converter & Inverter

## 📖 Overview

This project contains MATLAB/Simulink models of a solar photovoltaic (PV) system with a boost-converter and inverter stage. Two model variants are provided to support comparison of the system response with and without an LC filter.

## 🎯 Objectives

- Study the behavior of a solar PV power-conversion system.
- Simulate the PV system with a boost converter and inverter.
- Compare model responses with and without an LC filter.
- Observe and document relevant electrical waveforms and simulation results.

## 📂 Project Structure

```text
01-Solar-PV-Boost-Converter-Inverter/
├── README.md
├── Models/
│   ├── PV_System_Without_LC_Filter.slx
│   └── PV_System_With_LC_Filter.slx
├── Images/
│   ├── Model_1.png
│   └── Model_2.png
└── Results/
```

## 🖥️ Simulation Models

| Model | File | Purpose |
|---|---|---|
| Without LC Filter | `Models/PV_System_Without_LC_Filter.slx` | PV system model without an LC output filter. |
| With LC Filter | `Models/PV_System_With_LC_Filter.slx` | PV system model with an LC filter. |

## 🖼️ Model Diagrams

Add or view the model screenshots in the Images folder:

- **Model 1:** `Images/Model_1.png`
- **Model 2:** `Images/Model_2.png`

## ⚙️ Requirements

- MATLAB
- Simulink
- Any additional toolboxes required by the models (to be confirmed after the models are tested)

## ▶️ How to Run

1. Download or clone this repository.
2. Open MATLAB and navigate to this project folder.
3. Open the required `.slx` file from the `Models/` directory.
4. Review the model configuration and run the simulation.
5. Save exported plots, measurements, and other outputs in the `Results/` directory.

## 📊 Results & Analysis

Place simulation outputs in the `Results/` folder. Add a comparison here after validating the models, including relevant waveforms, observations, and measured performance. No numerical results are stated until simulations have been run and verified.

## 📝 Notes

- Confirm model parameters, PV specifications, switching settings, and filter values in the Simulink files.
- Update this README with tested MATLAB/toolbox versions and verified results.
