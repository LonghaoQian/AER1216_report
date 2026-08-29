# AER1216 Report

Final design report for AER1216 (University of Toronto): a fixed-wing agricultural mapping drone designed to survey a 0.3 km x 0.3 km crop field with an onboard camera.

**Authors:** Longhao Qian, Joshua Furtado, Qi Zhang
**Supervisor:** Prof. Peter R. Grant

![Overall UAV Configuration](Images/45deg.JPG)

## Building the report

Requires a TeX Live installation (`pdflatex`, `bibtex`, `latexmk`).

```bash
latexmk -pdf main.tex   # compiles main.tex -> main.pdf
latexmk -C              # removes build artifacts
```

## Structure

- `main.tex` — the report source
- `Images/` — all figures referenced by the report
- `Mendeley.bib` — bibliography database
- `IEEEtran.bst` — IEEE bibliography style used for references

## License

Released under the [MIT License](LICENSE).
