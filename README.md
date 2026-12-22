# Hi there, I'm Sule Ozturk 👋
**Physics Engineer (B.Sc.) | M.B.A. (Digital Transformation)**  
*Bridging High-Fidelity 3D CFD Simulations, Real-Time Physics-AI Digital Twins & Strategic R&D*

[![GitHub](https://shields.io)](https://github.com)
[![Email](https://shields.io)](mailto:suleozt@gmail.com)
[![Location](https://shields.io)](https://github.com/suleozturk-eng)
[![ORCID](https://shields.io)](https://orcid.org/0009-0004-8791-2412)


<a href="https://lounge.ai/@suleozt"><img src="https://lounge.ai/api/badge/suleozt" alt="Sule Ozturk on AI Lounge" height="28"></a>

---

### 🚀 About Me
I am a multidisciplinary R&D engineer and technical leader with **10+ years of experience** spanning thermal/optical simulation (3D CFD, OpenFOAM, ANSYS Icepak, LightTools), cleanroom semiconductor nanofabrication, and energy technologies. Combining a **Physics Engineering** foundation and **Mechanical Engineering graduate coursework** with a **Thesis M.B.A. in Digital Transformation**, I translate computationally expensive 3D physics simulations into **cloud-deployed, real-time ML Surrogate Models**—achieving up to **~600,000× speedup** while driving operational efficiency, PUE reduction, and CAPEX/OPEX optimization under **ASHRAE TC 9.9** standards.

- 🔭 **Currently working on:** 3D CFD + ML Surrogate Modeling & Automated FAIR Pipelines
- 🧠 **Core Focus:** Physics-Informed ML, Thermal Digital Twins, Direct-to-Chip Liquid Cooling, Design of Experiments (LHS)
- 🔬 **R&D & Multi-Consortium Track Record:** Served as a Research Engineer at **NANOTAM** (*Nanotechnology Research Center*, Bilkent University, under Director **Prof. Dr. Ekmel Özbay**) and previously within Bilkent's Dept. of EEE—utilizing **UNAM** cleanroom facilities for semiconductor nanofabrication across **ASELSAN**, **TÜBİTAK**, **BOREN**, and **EU COST Actions** projects; later secured a **SANTEZ** industrial R&D grant and contributed to **İSTKA** project development under **Prof. Dr. Mehmet Arık** at Özyeğin University.
- 🏆 **Recognition & Publications:** 7th Place nationwide in **İnovaLİG** (*Innovation Organization & Culture*, out of 488 companies); peer-reviewed author in *Journal of Advanced Science Letters* & *Microwave and Optical Technology Letters*.
- 💼 **Open to:** Global Remote (EOR) & Hybrid Full-Time Roles (*Physics-AI Engineer, Thermal/CFD Engineer, Digital Twin Specialist*)

---

### 🛠️ Tech Stack & Simulation Tools

![Python](https://shields.io)
![OpenFOAM](https://shields.io)
![scikit-learn](https://shields.io)
![Streamlit](https://shields.io)
![ANSYS](https://shields.io)
![SimScale](https://shields.io)

- **Thermal & Optical Simulation:** 3D CFD (OpenFOAM 14, SimScale, k-ω SST, Boussinesq), ANSYS Icepak, LightTools, Conjugate & Convective Heat Transfer, Mesh Independence (GCI), ASHRAE TC 9.9
- **Physics-AI & Optimization:** Ridge Regression, SVR (RBF Kernel), Gaussian Process, LOOCV, Latin Hypercube Sampling (LHS), SLSQP Optimization, FAIR Pipelines
- **Hardware, Cleanroom & Defense Standards:** Cleanroom Nanofabrication (Photolithography, PECVD, Sputter, Evaporator, AFM, XRD), ISO 9001/14001, MIL-STD-810F/810G, AECTP 200

---

### 🌟 Featured Physics-AI & Digital Twin Projects

#### 1. Direct-to-Chip Liquid Cooling Thermo-Hydraulic Digital Twin
🔗 **[GitHub Repo](https://github.com/suleozturk-eng)**

🚀 **[Launch Live App](https://liquid-cooling-digital-twin.streamlit.app/)**

Real-time reduced-order thermo-hydraulic surrogate trained on automated OpenFOAM 14 (`foamRun -solver fluid`) 3D Boussinesq CFD simulations across a 25-point LHS cold plate design space (100 × 50 × 10 mm; 0.20–2.50 m/s; 200–1,500 W).
- **Accuracy & Speedup:** Achieved a **~39,345× computational speedup** (~44 s to 1.12 ms) with LOOCV accuracy of **R² = 0.97 (MAE: ± 3.54 °C)** for maximum chip junction temperature and **R² = 0.98 (MAE: ± 6.00 Pa)** for channel pressure drop.
- **Safety & CDU Governance:** Deployed an interactive web dashboard enforcing an **80.0 °C operational guardrail** below the **85.0 °C critical silicon threshold** for real-time Coolant Distribution Unit (CDU) control.

#### 2. Real-Time Data Center Thermal Digital Twin & ML Surrogate Optimizer
🔗 **[GitHub Repo](https://github.com/suleozturk-eng)**

🚀 **[Launch Live App](https://cfd-thermal-digital-twin-brb2yfogirmjng9m5hjuft.streamlit.app/)**

Combines 3D k-ω SST CFD convective heat transfer simulations (SimScale) with a Python SVR (RBF kernel) model inside an interactive Streamlit Digital Twin across a multi-parameter operational envelope (0.1–2.5 m/s; 1,000–5,000 W).
- **Accuracy & Speedup:** Benchmarked Ridge, Gaussian Process, and SVR (RBF) under zero-leakage LOOCV, achieving **MAE = 0.15 °C** and **R² = 0.87** while cutting runtime from **~10 minutes to <1 ms (~600,000× speedup)**.
- **Energy Optimization:** Optimizes fan power ($P \propto V^3$) in real time while strictly enforcing **ASHRAE Class A2** thermal limits (≤ 35 °C).

#### 3. SEMUR – Autonomous Local Physics-AI Engineering Engine
🔗 **[GitHub Repo](https://github.com/suleozturk-eng)** 

🚀 **[Launch Live App](https://semur-physics-ai-cb3vf9ou4uahcvcpm7zv8m.streamlit.app/)**

Standalone, zero-cloud local Physics-AI simulation and cooling optimization engine trained on 3D k-ω SST CFD datasets for rapid, air-gapped thermal design exploration in data-sensitive defense and R&D environments.
