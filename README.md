# Operation-Aware-Energy-and-Delay-Modeling-of-a-180-nm-6T-SRAM-Using-Extra-Trees-Regression
# 6T SRAM Design and Operation-Aware ML-Based Performance Prediction

### Overview

This project focuses on the transistor-level design, simulation, and performance analysis of a 6T Static Random Access Memory (SRAM) cell using GPDK180 CMOS technology in Cadence Virtuoso.

The main objective is to study how transistor sizing affects SRAM read/write delay, energy consumption, hold power, and read stability, and to integrate Machine Learning for predicting these performance parameters.

### Tools and Technologies
- **EDA:** Cadence Virtuoso, Spectre, ADE L
- **Technology:** GPDK180 CMOS (180 nm)
- **Supply Voltage:** 1.8 V
- **Programming:** Python
- **Machine Learning:** Scikit-learn, Extra Trees Regression, Random Forest
- **Data Processing:** Pandas, NumPy
- **Interface:** Streamlit

### Project Implementation

**1. 6T SRAM Circuit Design**
- Designed a conventional 6T SRAM cell consisting of two cross-coupled CMOS inverters and two NMOS access transistors.
- Simulated write 0, write 1, read 0, read 1, and hold operations.
- Analyzed internal storage nodes, bitline behaviour, and read disturbances.

**2. Transistor Sizing and Characterization**
- Performed a parametric sweep of access NMOS (WAX), pull-down NMOS (WPD), and pull-up PMOS (WPU) widths.
- Varied each transistor-pair width from 1 µm to 3 µm, generating 27 unique sizing combinations.
- Collected operation-specific energy, power, delay, and state-retention measurements.
- Analyzed trade-offs between energy efficiency, read/write performance, and read disturbance.

**3. Machine Learning Integration**
- Developed eight independent Extra Trees regression models to predict operation-specific SRAM performance.
- Used transistor widths as input features and simulation-derived energy, delay, and hold power as prediction targets.
- Evaluated models using Leave-One-Out Cross-Validation (LOOCV).
- Compared Extra Trees against Random Forest for write-energy prediction.
- Developed a Streamlit-based interface for exploring performance predictions at different transistor widths.

### Key Results
- **27** transistor-sizing configurations characterized.
- **48.5% lower** cell-supply mean write energy for the 1/1/1 µm configuration compared with the 2/2/2 µm reference, accompanied by approximately 62% slower read delay.
- **0.844 R²** for Extra Trees write-energy prediction, with a 6.108 fJ mean absolute error.
- **0.99783 and 0.99795 R²** for read-0 and read-1 delay prediction.
- **22.6% lower write-energy MAE** for Extra Trees compared with the recorded Random Forest baseline.
- Identified energy-focused, performance-focused, and balanced transistor-sizing configurations over the evaluated grid.

### Physical Design and Scope

A 6T SRAM layout is included in the project work. The reported regression results are based on nominal-condition transistor-level characterization. A matched post-layout extracted-netlist validation and PVT variation analysis are not established by the current results.

### Conclusion

The project demonstrates the integration of CMOS circuit simulation with data-driven regression models for SRAM design exploration. The ML models provide preliminary performance estimates, helping screen transistor-sizing combinations before further circuit-level verification.

**Project Team:** Deepak Balu M, R. B. Srihari, Richard Tom Benny, and Papanasam E.
