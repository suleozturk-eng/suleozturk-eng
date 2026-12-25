Hi there, I'm Sule Ozturk 👋

Physics Engineer (B.Sc.) | M.B.A. (Digital Transformation)
Bridging High-Fidelity 3D CFD Simulations, Real-Time Physics-AI Digital Twins & Strategic R&D

[![ORCID](https://shields.io)](https://orcid.org/0009-0004-8791-2412)



🚀 About Me

I am a multidisciplinary R&D engineer and technical leader with 10+ years of experience spanning thermal/optical simulation (3D CFD, OpenFOAM, ANSYS Icepak, LightTools), cleanroom semiconductor nanofabrication, and energy technologies.
Combining a Physics Engineering foundation and Mechanical Engineering graduate coursework with a Thesis M.B.A. in Digital Transformation, I translate computationally expensive 3D physics simulations into cloud-deployed, real-time ML Surrogate Models—achieving up to ~600,000× speedup while driving operational efficiency, PUE reduction, and CAPEX/OPEX optimization under ASHRAE TC 9.9 standards.

• 🔭 Currently working on: 3D CFD + ML Surrogate Modeling & Automated FAIR Pipelines

• 🧠 Core Focus: Physics-Informed ML, Thermal Digital Twins, Direct-to-Chip Liquid Cooling, Design of Experiments (DoE)

• 🔬 R&D & Multi-Consortium Track Record: Served as a Research Engineer at NANOTAM (Bilkent University, under Prof. Dr. Ekmel Özbay) and Bilkent Dept. of EEE—utilizing UNAM cleanroom facilities across ASELSAN, TÜBİTAK, BOREN, and EU COST Actions projects. Later secured a SANTEZ industrial R&D grant and contributed to İSTKA project development under Prof. Dr. Mehmet Arık at Özyeğin University.

• 🏆 Recognition & Publications: 7th Place nationwide in İnovaLİG (out of 488 companies); peer-reviewed author in Journal of Advanced Science Letters & Microwave and Optical Technology Letters.

• 💼 Open to: Global Remote (EOR) & Hybrid Full-Time Roles (Physics-AI Engineer, Thermal/CFD Engineer, Digital Twin Specialist)

🛠️ Tech Stack & Simulation Tools

• Thermal & Optical Simulation: 3D CFD (OpenFOAM, SimScale), ANSYS Icepak, LightTools, Conjugate & Convective Heat Transfer, Mesh Independence (GCI), ASHRAE TC 9.9

• Physics-AI & Optimization: Reduced-Order Modeling (ROM), Surrogate Modeling, Cross-Validation, Design of Experiments (DoE), Multi-Objective Optimization, FAIR Data Pipelines

• Hardware, Cleanroom & Defense Standards: Cleanroom Nanofabrication (Photolithography, PECVD, Sputter, Evaporator, AFM, XRD), ISO 9001/14001, MIL-STD-810F/810G, AECTP 200

🌟 Featured Physics-AI & Digital Twin Projects


1. Direct-to-Chip Liquid Cooling Thermo-Hydraulic Digital Twin

🔗 GitHub Repo | 🚀 Launch Live App

Real-time reduced-order thermo-hydraulic surrogate trained on high-fidelity 3D CFD simulations across a multi-parameter cold plate operational envelope (0.20–2.50 m/s; 200–1,500 W).
• Accuracy & Speedup: Achieved a ~39,345× computational speedup (~44 s to 1.12 ms) with cross-validated accuracy of R² = 0.97 (MAE: ± 3.54 °C) for maximum chip junction temperature and R² = 0.98 (MAE: ± 6.00 Pa) for channel pressure drop.
• Safety & CDU Governance: Deployed an interactive web dashboard enforcing an 80.0 °C operational guardrail below the 85.0 °C critical silicon threshold for real-time Coolant Distribution Unit (CDU) control.

2. Real-Time Data Center Thermal Digital Twin & ML Surrogate Optimizer

🔗 GitHub Repo | 🚀 Launch Live App

Integrates 3D convective heat transfer CFD datasets with a real-time ML surrogate inside an interactive Streamlit Digital Twin across a wide data center operational envelope (0.1–2.5 m/s; 1,000–5,000 W).

• Accuracy & Speedup: Benchmarked multiple regression architectures under zero-leakage validation, achieving MAE = 0.15 °C and R² = 0.87 while cutting runtime from ~10 minutes to <1 ms (~600,000× speedup).
• Energy Optimization: Optimizes fan power (\(P \propto V^3\)) in real time while strictly enforcing ASHRAE Class A2 thermal limits (≤ 35 °C).

3. SEMUR – Autonomous Local Physics-AI Engineering Engine

🔗 Project Overview | 🚀 Launch Demo 

(Proprietary Architecture – IP Protection Pending)
Standalone, zero-cloud local Physics-AI simulation and cooling optimization engine engineered for rapid, air-gapped thermal design exploration in data-sensitive defense and R&D environments.
• Key Capabilities: Enables sub-second thermal field estimation and boundary condition optimization without external cloud dependencies, ensuring full compliance with strict defense/industrial data security protocols.
