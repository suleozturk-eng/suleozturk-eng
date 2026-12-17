# Hi there, I'm Sule Ozturk 👋
**Physics Engineer | M.B.A. | M.Sc. Candidate in Mechanical Engineering (Full Scholarship)**  

[![GitHub](https://shields.io)](https://github.com)
[![Email](https://shields.io)](mailto:suleozt@gmail.com)
<a href="https://lounge.ai/@suleozt"><img src="https://lounge.ai/api/badge/suleozt" alt="Sule Ozturk on AI Lounge" height="28"></a>


---

### 🚀 About Me
I am a multidisciplinary R&D engineer with **10+ years of experience** bridging **thermal/optical simulation** (3D CFD, OpenFOAM, ANSYS Icepak, LightTools), **semiconductor nanofabrication**, and **energy technologies**. Currently, I specialize in transforming computationally expensive 3D CFD simulations into real-time **ML Surrogate Models**—achieving up to **~600,000× speedup** while optimizing data center cooling energy under **ASHRAE TC 9.9** standards.

* 🔭 **Currently working on:** 3D CFD + ML Surrogate Modeling M.Sc. Thesis at Özyeğin University
* 🧠 **Core Focus:** Physics-Informed ML, Thermal Digital Twins, Direct-to-Chip Liquid Cooling, Design of Experiments (LHS)
* 💼 **Open to:** Remote & Hybrid Full-Time Roles (*Thermal/CFD Engineer, Physics-AI Engineer, Digital Twin Specialist*)

---

### 🛠️ Tech Stack & Simulation Tools

![Python](https://shields.io)
![OpenFOAM](https://shields.io)
![scikit-learn](https://shields.io)
![Streamlit](https://shields.io)
![ANSYS](https://shields.io)
![SimScale](https://shields.io)

* **Thermal & Optical Simulation:** 3D CFD (OpenFOAM 14, SimScale, $k\text{-}\omega$ SST), ANSYS Icepak, LightTools, Mesh Independence (GCI), ASHRAE TC 9.9
* **Physics-AI & Optimization:** Ridge Regression, SVR (RBF Kernel), Gaussian Process, LOOCV, Latin Hypercube Sampling (LHS), SLSQP Optimization, FAIR Pipelines
* **Hardware & Quality Standards:** Cleanroom Nanofabrication (Photolithography, PECVD, Sputter, AFM, XRD), ISO 9001/14001, MIL-STD 810F/810G

---

### 🌟 Featured Physics-AI Projects

#### 1. Data Center Thermal Digital Twin & ML Surrogate Optimizer
[![GitHub Repo](https://shields.io)](https://github.com)
[![Live Demo](https://shields.io)](#)

Combines 3D $k\text{-}\omega$ SST CFD simulations with Python SVR (RBF kernel) in an interactive Streamlit Digital Twin for room-level air cooling optimization.
* **Impact:** Achieved $\text{MAE} = 0.1537\,^\circ\text{C}$ and $R^2 = 0.8732$ under zero-leakage LOOCV, reducing single-scenario evaluation from **~10 minutes to <1 ms (~600,000× speedup)** while optimizing fan power ($P \propto V^3$) within ASHRAE Class A2 limits ($\le 35\,^\circ\text{C}$).

#### 2. Direct-to-Chip Liquid Cooling Thermo-Hydraulic Digital Twin
[![GitHub Repo](https://shields.io)](https://github.com)
[![Preprint](https://shields.io)](#)
[![Live Demo](https://shields.io)](#)

Real-time reduced-order thermo-hydraulic surrogate digital twin trained on automated OpenFOAM 14 (`foamRun -solver fluid`) 3D Boussinesq CFD simulations across a 25-point LHS cold plate design space ($100 \times 50 \times 10\text{ mm}$).
* **Impact:** Achieved a **~39,345× computational speedup** (~44 s to 1.12 ms) with LOOCV accuracy of $R^2 = 0.974$ ($\text{MAE}: \pm 3.54\,^\circ\text{C}$) for maximum chip junction temperature and $R^2 = 0.979$ ($\text{MAE}: \pm 6.00\text{ Pa}$) for channel pressure drop.
* **Safety & Deployment:** Deployed an interactive web dashboard enforcing an $80.0\,^\circ\text{C}$ operational guardrail below the $85.0\,^\circ\text{C}$ critical silicon limit for real-time CDU control, accompanied by a technical preprint.

#### 3. SEMUR – Autonomous Local Physics-AI Engineer
[![GitHub Repo](https://shields.io)](https://github.com)

Offline local physics-AI simulation and cooling optimization engine trained on 3D CFD datasets for rapid thermal design exploration without cloud dependency.

---

### 📊 GitHub Activity
<p align="center">
  <img src="https://vercel.app" alt="Sule's GitHub Stats" />
</p>
