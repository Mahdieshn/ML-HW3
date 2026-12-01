# DL_HW1 — Persian LaTeX reconstruction

This project reconstructs **DL_HW1 (2).docx** as an editable, nine-page A4
assignment. It preserves the twelve questions, theoretical and practical
sections, supplementary notes, numeric datasets, blank answer table, original
university logo, and mathematical expressions. No questions have been solved.

## Compile

Use **XeLaTeX**, from the project directory:

```sh
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

Run twice so TikZ can position the repeated headers and page frames correctly.
The result is `main.pdf`. You can also use `latexmk -xelatex main.tex`.
For Overleaf, upload the complete project and select **XeLaTeX** as the compiler.

A recent TeX Live or MiKTeX installation is required. The usual LaTeX packages
used here are `fontspec`, `geometry`, `amsmath`, `amssymb`, `graphicx`, `xcolor`,
`colortbl`, `array`, `tabularx`, `multirow`, `tikz`, `needspace`, and `hyperref`.
The `texmf/` folder contains unmodified XePersian and bidi packages from the
TeX Live 2024/Debian 2025 distribution, for installations missing those packages.

All text fonts are loaded from `assets/fonts/`; no system-installed Persian or
Latin text font is assumed. Parsi Matn provides the Persian academic typeface;
Nimbus Roman provides the English text. Font licenses are included beside them.

## Edit

- `main.tex`: page geometry, fonts, colors, repeated university header, borders,
  page numbers, and reusable formatting commands.
- `sections/theoretical.tex`: Questions 1–9 and the three editable data/answer
  tables. The small boxed output example is also editable text.
- `sections/practical.tex`: practical instructions and Questions 10–12.
- `sections/notes.tex`: the final supplementary notes.
- `assets/university_logo.png`: the original image, extracted without changes.

Explicit page breaks follow the nine page divisions recorded in the DOCX.
The first page has no visible frame, matching the reference render; later pages
use a triple-rule frame. The header is repeated on every page. Formatting macros
include `\universityheader`, `\question`, `\subquestion`, `\score`,
`assignmenttable`, and `\pagedecoration`.

## Reconstruction notes

The original Word fonts are not installed in the build environment. Parsi Matn
is a complete, freely redistributable Persian alternative; small glyph and line
spacing differences are expected. The original's deliberate prose line breaks
are retained. Its inline logits vector is placed on its own line for readability.
The nested Office Math matrices were reconstructed as ordinary `bmatrix`
environments with their original values.

The source text **“Classificationan”** in the first row of Question 2 is retained
exactly as stored in the DOCX. The section totals **93** and **37**, all scores,
and the deadline wording are also retained. Repeated drawing/textbox versions
of page numerals in the DOCX are represented by a single page number per page.

The source was inspected through its XML and a LibreOffice PDF render. That
render expanded to ten pages because of missing original fonts; the LaTeX
reconstruction follows the DOCX's saved nine-page organization. The compiled PDF
was rendered and visually checked, including its headers, RTL column order,
colored cells, equations, and matrices.
