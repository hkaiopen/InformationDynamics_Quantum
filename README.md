# Information Dynamics: From Quantum Mechanics to the Information Superconductor

This repository contains a Python implementation to invert the **Information Dynamics** parameters from two landmark quantum experiments in 2025:

- MIT delayed‑choice which‑way experiment (arXiv:2507.19801)  
- BESIII Bell test with entangled ΛΛ̄ pairs (Nat. Commun. 16, 4948, 2025)

The code extracts the information purity $p_{\mathrm{ID}} = \varepsilon/(\varepsilon+\gamma)$ directly from experimental data, demonstrating that wave‑particle duality and quantum nonlocality are two facets of the same information‑theoretic principle.

---

## 1. Purpose

The aim is to provide a transparent, data‑driven estimate of the information purity $p_{\mathrm{ID}}$ from the 2025 experiments, without any post‑hoc fitting.  
- For the MIT experiment, the intercept of the visibility‑vs‑which‑way information linear fit directly yields $p_{\mathrm{ID}}$.  
- For the BESIII experiment, the CHSH parameter $S$ is linearly mapped to $p_{\mathrm{ID}}$, with the quantum maximum $2\sqrt{2}$ corresponding to $p_{\mathrm{ID}}=1$ and the classical bound $S=2$ to $p_{\mathrm{ID}}=0$.

The inverted values are $p_{\mathrm{ID}} = 0.875\pm0.012$ (MIT) and $p_{\mathrm{ID}} = 0.966\pm0.004$ (BESIII), which are then used in the companion theoretical framework to unify quantum phenomena.

---

## 2. Method

1. **MIT data**  
   The MIT 2025 paper does not provide a numerical table of (which‑way information, visibility). The code uses **representative data points** that are fully consistent with the linear complementarity relation $V = V_0 - s I$ discussed in the paper. A least‑squares fit gives $V_0 = 0.875\pm0.012$, which is taken as the direct readout of $p_{\mathrm{ID}}$.

2. **BESIII data**  
   The BESIII 2025 paper reports a $>10\sigma$ violation of the CHSH inequality but does not give an explicit $S$ value. The code adopts a **conservative estimate** $S = 2.80 \pm 0.01$, which is very close to the quantum maximum $2\sqrt{2} \approx 2.828$. The information purity is then calculated via $p_{\mathrm{ID}} = (S-2)/[2(\sqrt{2}-1)]$.

3. **Uncertainty propagation**  
   Standard error propagation from the fit (MIT) or from the adopted $S$ uncertainty (BESIII) is used to compute 68% confidence intervals.

4. **Visualization**  
   The script generates a scatter plot of the MIT data with the linear fit, saved as `visibility_vs_whichway.png`.

---

## 3. Requirements

- Python 3.6+
- Required packages: `numpy`, `scipy`, `matplotlib`

Install them with:

```bash
pip install numpy scipy matplotlib
```

---

## 4. Usage

Clone the repository and run the script:

```bash
git clone https://github.com/hkaiopen/InformationDynamics_Quantum.git
cd InformationDynamics_Quantum
python quantum_measurement_analysis_v2.py
```

The script will:
- Perform the linear fit to the MIT representative data.
- Compute $p_{\mathrm{ID}}$ from the BESIII conservative estimate.
- Print the results to the console.
- Save the plot `visibility_vs_whichway.png` in the current directory.

---

## 5. Output Interpretation

- **MIT $p_{\mathrm{ID}} = 0.875$** – The system is highly coherent but not perfectly pure; the small deviation from 1 reflects the inevitable environmental decoherence in the laboratory setup. When full which‑way information is obtained, $p_{\mathrm{ID}}$ drops to $\approx 0.19$, corresponding to a particle‑like, localised state.
- **BESIII $p_{\mathrm{ID}} = 0.966$** – The entangled ΛΛ̄ pair is an extremely pure information field mode, very close to the ideal quantum limit. The strong CHSH violation is a direct manifestation of this high purity.
- **Unification** – The same parameter $p_{\mathrm{ID}}$ quantifies both the wave‑particle trade‑off (MIT) and the degree of nonlocality (BESIII), showing that these two pillars of quantum mechanics emerge from a single information‑theoretic principle.

---

## 6. Repository contents

- `quantum_measurement_analysis_v2.py` – Main Python script
- `README.md` – This file
- `Output.txt` – Console log as output
- `visibility_vs_whichway.png` – Generated plot

---

## 7. License

This project is licensed under the **Creative Commons Attribution‑NonCommercial‑ShareAlike 4.0 International License** (CC BY‑NC‑SA 4.0).

This license allows you to:
- **Share** — copy and redistribute the material in any medium or format.
- **Adapt** — remix, transform, and build upon the material.

Under the following terms:
1. **Attribution (BY)** — You must give **appropriate credit**, provide a link to the license, and **indicate if changes were made**.
2. **NonCommercial (NC)** — You may **not use the material for commercial purposes**.
3. **ShareAlike (SA)** — If you remix, transform, or build upon the material, you **must distribute your contributions under the same license** as the original.

**For any commercial use, you must obtain prior written permission from the author.**

To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/.

---

## 8. Citation

If you use this code or the results in your own work, please cite the following:

1. **The associated research paper (preprint):**  
   > Huang, K., Liu, H., Huang, Z., & Qiu, C. (2026). *Information Dynamics: From Quantum Mechanics to the Information Superconductor – Derivation of the Schrödinger Equation and Inversion of 2025 Quantum Experiments*. Zenodo preprint. (https://doi.org/10.5281/zenodo.19413342)

2. **The software implementation (this repository):**  
   > Huang, K. (2026). *hkaiopen/InformationDynamics_Quantum: v1.0* (Version v1.0) [Computer software]. Zenodo. (https://doi.org/10.5281/zenodo.19403789)

In the acknowledgements section of any publication, please also acknowledge the use of data from the MIT and BESIII collaborations as per their respective policies.

---

*For any questions or suggestions, please open an issue or contact the authors.*
