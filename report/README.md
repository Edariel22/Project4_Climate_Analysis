# IEEE report

`Project4_Team4_IEEE_Report.pdf` is the 12-page report. `main.tex` is its LaTeX source.

All numbers come from the saved notebook results in `../outputs/`. Figures come from `../figures/`, plus a few combined figures in `figures/`.

To rebuild: run `python scripts/build_report.py` from the project root, then compile `report/main.tex` twice with pdfLaTeX. The script fills `manuscript_template.tex` with the saved results to make `main.tex`.
