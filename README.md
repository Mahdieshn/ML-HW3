# Machine Learning — Homework 3 (ML-HW3)

Repository for preparing **Homework 3** of the Machine Learning course (Persian LaTeX/XePersian theory handout + practical notebooks).

- **Instructor:** Dr. Davoodabadi
- **Teaching Assistants:** Mahdi Eshraghi, Mahdi Oshani
- **Deadline (in header):** Tuesday, 26 Aban

---

## Repository Structure

```text
ML-HW3/
├── main.tex                  # Main LaTeX entrypoint (geometry, fonts, header, page frames)
├── main.pdf                  # Current compiled assignment PDF
├── sections/
│   ├── theoretical.tex       # Theoretical section (complete — 100 points)
│   ├── practical.tex         # Practical section (WIP — still holds previous template questions)
│   └── notes.tex             # Supplementary closing notes
├── assets/
│   ├── university_logo.png   # University logo used in the repeated header
│   └── fonts/                # Bundled ParsiMatn and NimbusRoman fonts
├── texmf/                    # Bundled xepersian and bidi packages for portable builds
└── .gitignore                # Ignores LaTeX build artifacts, Python/Jupyter caches, and OS files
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

### 2. Practical Section (`sections/practical.tex`) — In Progress
* Currently contains leftover placeholder items (`HWP1`: Loss Functions, `HWP2`: Forward-Only MLP) from a previous assignment template (`DL_HW1`). These need to be replaced with the practical questions for Homework 3.
* Practical Jupyter notebooks have not been added to the repository yet.

---

## Compiling the PDF

Compile `main.tex` using **XeLaTeX** from the repository root. Run it **twice** so TikZ positions the repeated headers and page frames properly:

```bash
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

Or with `latexmk`:

```bash
latexmk -xelatex main.tex
```

> Fonts are loaded directly from `assets/fonts/` and `xepersian`/`bidi` are bundled in `texmf/`, so no extra system fonts or TeX packages are required (works out of the box locally or on Overleaf with the XeLaTeX compiler).

---

## Collaboration Notes

- Temporary LaTeX outputs (`.aux`, `.log`, `.out`, `.synctex.gz`), Python caches, and Jupyter checkpoints are excluded via `.gitignore`.
- Edit question content only inside `sections/` and recompile `main.pdf` after updates.
