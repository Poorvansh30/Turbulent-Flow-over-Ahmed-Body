# Turbulent-Flow-over-Ahmed-Body
OpenFOAM steady-RANS benchmarking (k-ω SST, k-ε, k-ω) of a 25° Ahmed body at Re = 2.78e6. , Validated drag (-2.3% SST error), 6-station Slant  velocity &amp; Cp validation against Lienhart et al. &amp; Igali et al., and 3D ParaView C-pillar vortex analysis
# Turbulence-Model Assessment & CFD Validation of a 25° Ahmed Body (OpenFOAM)

**Steady-RANS ($k\text{--}\omega$ SST, standard $k\text{--}\epsilon$, Wilcox $k\text{--}\omega$) benchmarking, 5-mesh sensitivity analysis, and 3D C-pillar vortex visualization in OpenFOAM.**

📄 **[Final Presentation & Results (PDF)](docs/Presentation3.pdf)** | 🌪️ **[3D Vortex Post-Processing Report (PDF)](docs/Post_processing.pdf)**

---

## 1. Project Overview
The $25^\circ$-slant Ahmed body operates near the critical drag-crisis angle ($30^\circ$), making it a stringent benchmark for RANS turbulence closures. Using OpenFOAM (`simpleFoam`), this study evaluates **Menter $k\text{--}\omega$ SST**, **standard $k\text{--}\epsilon$**, and **Wilcox $k\text{--}\omega$** at $U_\infty = 40\text{ m/s}$ ($Re_L = 2.78 \times 10^6$) on a common 2.69M-cell hybrid tet-prism mesh (SALOME, 11 prism layers, mean $y^+ \approx 25$), validated against Lienhart et al. (2002) wind-tunnel LDA/pressure-tap data and Igali et al. (2019).

---

## 2. Quantitative Validation Summary

| Model / Reference | $C_D$ | Error vs. Exp. | Slant Flow Topology | Mean Base $C_p$ |
| :--- | :---: | :---: | :---: | :---: |
| **Experiment (Lienhart et al.)** | **0.298** | -- | Separated & Reattached | $-0.174$ |
| **OpenFOAM $k\text{--}\omega$ SST** | 0.291 | **$-2.3\%$** | Separated & Reattached | $-0.152$ |
| **OpenFOAM Wilcox $k\text{--}\omega$** | 0.307 | $+3.1\%$ | Attached | $-0.147$ |
| **OpenFOAM Standard $k\text{--}\epsilon$** | 0.312 | $+4.8\%$ | Attached | $-0.158$ |

* **Prior CFD Agreement:** All three models agree with Igali et al. (2019) to within **2.5%** (SST: `0.291` vs. `0.290`).
* **Velocity Profiles (6 Probe Stations):** $k\text{--}\epsilon$ achieved the lowest mean RMS error ($0.046\,U_\infty$), while SST was the only closure to capture the physical slant separation bubble and reattachment line ($C_{f,s} < 0$) observed in experiments.

---

## 3. Key Flow-Field & Validation Visuals

### Slant Velocity Profiles & Wall Shear Stress Topology
Comparison against Lienhart et al. (2002) LDA data at six symmetry-plane stations and top-view $C_{f,s}$ separation/reattachment contours.
![Slant Velocity Validation](images/slant_velocity_profiles.png)
![Wall Shear Stress](images/slant_cf_topology.png)

### Wake Cross-Section ($x - x_{\text{base}} = 80\text{ mm}$)
All three RANS models accurately capture the C-pillar vortex core position ($y \approx 0.16\text{ m}, z \approx 0.27\text{ m}$) compared to mirrored LDA measurements.
![Wake Cross Section](images/wake_cross_section.png)

### 3D C-Pillar Vortex Roll-Up & Streamwise Vorticity ($\omega_x$)
ParaView 3D streamlines and streamwise vorticity iso-surfaces ($\omega_x = 100\text{--}1000\text{ s}^{-1}$) isolating the longitudinal trailing vortex tube.
![Vortex Isosurface](images/vorticity_iso_100.png)
![Vortex Isosurface](images/vorticity_iso_250.png)
![Vortex Isosurface](images/vorticity_iso_1000.png)


---

## 4. Repository Structure
```text
├── scripts/             # Python post-processing & validation plotting scripts
├── docs/                # Final presentation & ParaView post-processing PDFs
└── images/              # Figures embedded in this README
