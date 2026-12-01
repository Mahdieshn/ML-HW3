# Machine Learning — Homework 3 (ML-HW3)

Repository for preparing **Homework 3** of the Machine Learning course (Persian LaTeX/XePersian theory handout + English practical Jupyter notebooks).

- **Instructor:** Dr. Davoodabadi
- **Teaching Assistants:** Mahdi Eshraghi, Mahdi Oshani
- **Deadline (in header):** Tuesday, 26 Aban

---

## Repository Structure

```text
ML-HW3/
├── main.tex                  # Main LaTeX entrypoint (geometry, fonts, header, page frames)
├── main.pdf                  # Compiled assignment PDF
├── notebooks/
│   └── HWP1_SVM.ipynb        # Practical 1: Dual L1/L2-SVM, Kernels, Outlier Sensitivity, One-Class SVM & RFF
├── sections/
│   ├── theoretical.tex       # Theoretical section (complete — 100 points)
│   ├── practical.tex         # Practical section overview & instructions (25 points)
│   └── notes.tex             # Supplementary closing notes
├── assets/
│   ├── university_logo.png   # University logo used in the repeated header
│   └── fonts/                # Bundled ParsiMatn and NimbusRoman fonts
├── texmf/                    # Bundled xepersian and bidi packages for portable builds
└── .gitignore                # Ignores LaTeX build artifacts, .venv, Python/Jupyter caches, and OS files
```

---

## Current Status

### 1. Theoretical Section (`sections/theoretical.tex`) — Ready (100 points)
Contains 6 graduate-level questions covering **SVM**, **Decision Trees**, and **Learning Theory**:

| # | Topic | Points |
| :---: | :--- | :---: |
| 1 | Kernel Algebra & Feature Scaling Effects in SVM | 15 |
| 2 | L2 Soft-Margin SVM & Outlier Sensitivity Analysis | 20 |
| 3 | Support Vector Data Description (SVDD) & Equivalence to One-Class SVM | 15 |
| 4 | Decision Tree Foundations, Greedy Failures & Pruning Paradox | 15 |
| 5 | Learning Theory (1): Exact VC-Dimension Proofs & Parameter Count Relationship | 20 |
| 6 | Learning Theory (2): PAC Sample Complexity for Decision Trees & SVM Generalization Bounds | 15 |

### 2. Practical Section (`sections/practical.tex` & `notebooks/`) — Practical 1 Ready (25 points)
- **`notebooks/HWP1_SVM.ipynb`** (in English, aligned with Theoretical Questions 1–3):
  1. **Part 1:** Dual L1-SVM & L2-SVM solver from scratch (`scipy.optimize.minimize` SLSQP) + KKT verification against `sklearn.svm.SVC`.
  2. **Part 2:** Numerical Mercer/PSD verification (including $\exp(-|x-z|^3)$ counterexample), custom Histogram Intersection kernel (`kernel='precomputed'`), and uniform feature scaling ($C' = C / \lambda^2$).
  3. **Part 3:** Outlier sensitivity comparison between L1-SVM and L2-SVM.
  4. **Part 4:** Anomaly detection with `OneClassSVM` ($\nu$-property on Breast Cancer) & scalability benchmark (`SVC` vs. `RBFSampler` + `SGDClassifier`).
- A commented placeholder for `HWP2` (e.g., Decision Trees) remains in `sections/practical.tex` if a second practical notebook is added later.

---

## Compiling the PDF & Running Notebooks

Compile `main.tex` using **XeLaTeX** from the repository root (run **twice** for TikZ headers and frames):

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

To run the practical notebook locally:

```bash
python -m venv .venv
# Activate .venv, then:
pip install numpy scipy scikit-learn matplotlib jupyter
```

---

## Collaboration Notes

- Temporary LaTeX outputs (`.aux`, `.log`, `.out`, `.synctex.gz`), `.venv/`, and Jupyter checkpoints are excluded via `.gitignore`.
- Edit question content inside `sections/` and recompile `main.pdf` after updates.
