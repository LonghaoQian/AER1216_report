# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A LaTeX report (`main.tex`) for the AER1216 course final design project: a fixed-wing agricultural mapping drone. There is no source code to build — this is a document-authoring repo.

## Build commands

```bash
latexmk -pdf main.tex          # compile main.tex -> main.pdf (handles pdflatex + bibtex reruns)
latexmk -C                     # remove all build artifacts (aux/log/bbl/... and main.pdf)
```

`latexmk -pdf` is the standard way to build; it reruns `bibtex`/`pdflatex` as many times as needed to resolve references and citations. Do not invoke `pdflatex`/`bibtex` manually in sequence — use `latexmk`.

Build artifacts (`*.aux`, `*.log`, `*.bbl`, `*.fls`, `*.fdb_latexmk`, `main.pdf`, etc.) are gitignored; regenerate them with the command above rather than editing them.

## Structure

- `main.tex` — the entire report; all sections live in this single file (no `\input`/`\include` splitting).
- `Images/` — every figure referenced from `main.tex`. All `\includegraphics` paths are `Images/<file>`; new figures must be added here and referenced the same way (root-level images are not used).
- `Mendeley.bib` — the bibliography database (exported from Mendeley). Cited with `\cite{...}` and built with `\bibliographystyle{IEEEtran}` / `\bibliography{Mendeley.bib}`.
- `IEEEtran.bst` — the IEEE bibliography style file, vendored directly in the repo (not part of the base TeX Live install here) so `bibtex` can find it without a system package install.

## Known pre-existing issues in main.tex

- Labels `tab:dp` and `table:Design Summary` are each defined twice (multiply-defined warnings from LaTeX).
- `\ref{tab:tail parameters}` (around line 557) has no matching `\label`, so it renders as `??`.

These are content bugs in the report text, not build-environment problems — `latexmk -pdf` still succeeds despite the warnings.
