### Hi there, I'm Sule Ozturk 👋

**Physics Engineer | M.B.A. | M.Sc. Candidate in Mechanical Engineering (Full Scholarship)**  
---

### 🚀 About Me
I am a multidisciplinary R&D engineer with **10+ years of experience** spanning thermal/optical simulation (3D CFD, ANSYS Icepak, LightTools), semiconductor nanofabrication, and energy technologies. Currently, I focus on transforming computationally expensive 3D CFD simulations into **real-time ML Surrogate Models**, achieving **~600,000× speedup** and optimizing data center cooling energy under **ASHRAE TC 9.9** standards.

- 🔭 **Currently working on:** 3D CFD + ML Surrogate Modeling M.Sc. Thesis at Özyeğin University
- 🧠 **Core Focus:** Physics-Informed ML, Thermal Digital Twins, Conjugate Heat Transfer, Design of Experiments (LHS)
- 💼 **Open to:** Remote & Hybrid Full-Time Roles (*Thermal/CFD Engineer, Physics-AI Engineer, Digital Twin Specialist*)
- 📫 **Reach me:**  `suleozt@gmail.com`

---

### 🛠️ Tech Stack & Simulation Tools

![Python](https://shields.io)
![scikit-learn](https://shields.io)
![Streamlit](https://shields.io)
![ANSYS](https://shields.io)
![SimScale](https://shields.io)

* **Thermal & Optical Simulation:** 3D CFD (SimScale, $k\text{-}\omega$ SST), ANSYS Icepak, LightTools, Mesh Independence (GCI), ASHRAE TC 9.9
* **Physics-AI & Optimization:** SVR (RBF Kernel), Gaussian Process, LOOCV, Latin Hypercube Sampling (LHS), SLSQP Optimization, FAIR Pipelines
* **Hardware & Quality Standards:** Cleanroom Nanofabrication (Photolithography, PECVD, Sputter, AFM, XRD), ISO 9001/14001, MIL-STD 810F/810G

---

### 🌟 Featured Physics-AI Projects

#### 1. [Data Center Thermal Digital Twin & ML Surrogate Optimizer](https://github.com)
- Combines 3D $k\text{-}\omega$ SST CFD simulations with Python SVR (RBF kernel) in an interactive Streamlit Digital Twin.
- **Impact:** Achieved $MAE = 0.1537\,^\circ\text{C}$ and $R^2 = 0.8732$ under zero-leakage LOOCV, reducing single-scenario evaluation from **~10 minutes to <1 ms** while optimizing fan power ($P \propto V^3$) within ASHRAE Class A2 limits ($\le 35\,^\circ\text{C}$).

#### 2. [SEMUR – Autonomous Local Physics-AI Engineer](https://github.com)
- Offline local physics-AI simulation and cooling optimization engine trained on 3D CFD datasets for rapid thermal design exploration without cloud dependency.
- ### Direct-to-Chip Liquid Cooling Thermo-Hydraulic Digital Twin
* **Tech Stack:** OpenFOAM 14 (`foamRun -solver fluid`), Python, Scikit-Learn (Ridge / SVR), Streamlit, Plotly
* **Live Demonstrator:** [liquid-cooling-digital-twin.streamlit.app](https://streamlit.app)
* Developed a real-time reduced-order thermo-hydraulic surrogate digital twin trained on a 25-point Latin Hypercube Sampling (LHS) 3D Boussinesq CFD dataset ($100 \times 50 \times 10\text{ mm}$ cold plate channel).
* Achieved a **~39,345× computational speedup** (reducing evaluation time from ~44 s to **1.12 ms**) with LOOCV accuracy of **$R^2 = 0.974$** ($\text{MAE}: \pm 3.54\text{ }^\circ\text{C}$) for maximum chip junction temperature and **$R^2 = 0.979$** ($\text{MAE}: \pm 6.00\text{ Pa}$) for channel pressure drop.
* Deployed an interactive safety-aware web dashboard enforcing an **$80.0\text{ }^\circ\text{C}$ operational guardrail** below the $85.0\text{ }^\circ\text{C}$ silicon limit for real-time Coolant Distribution Unit (CDU) control, accompanied by a technical preprint.

