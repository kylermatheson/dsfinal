# Template Repository: Assignments

__Base repo for class assignments in Data Wrangling and Visualization.__

This template gives you a ready-to-go R + Quarto project. Each assignment repo built
from this template contains a report and a presentation, and uses `rig`, `renv`, and
`pak` to keep everyone on the same R version and package versions.

## First-time setup

1. **Install R with rig** (if you haven't already): <https://github.com/r-lib/rig>
   ```sh
   rig add 4.6.1
   ```
   This repo pins R **4.6.1** via `.R-version`, so `rig` will automatically switch to
   it when you open a terminal in this project (if you have `rig` shell integration
   enabled) or you can run `rig default 4.6.1`.

2. **Open the project in Positron/RStudio** and let `renv` bootstrap itself — the
   `.Rprofile` activates `renv` automatically on startup.

3. **Restore packages** from the lockfile:
   ```r
   renv::restore()
   ```
   This installs the exact package versions in `renv.lock` (tidyverse, quarto,
   rmarkdown, and their dependencies), using `pak` under the hood for speed.

## Files

- `data/` — put raw data files here (see `data/README.md`).
- `explore.R` — scratch script for exploratory work; prototype code here before
  moving polished pieces into `report.qmd` / `presentation.qmd`.
- `report.qmd` — your written assignment report (renders to both HTML and PDF;
  PDF uses the Typst engine).
- `presentation.qmd` — a companion slide deck (`revealjs`) summarizing your findings.
- `renv.lock` — locked package versions for the project.
- `.R-version` — the R version this project expects (used by `rig`).

## Project conventions

- **File paths use `here::here()`**, not relative paths like `"data/x.csv"`. See
  `data/README.md` for why this matters when moving code from `explore.R` into a
  rendered `.qmd` document.

## Day-to-day workflow

- Add packages with `renv::install("pkgname")`, then run `renv::snapshot()` to record
  them in `renv.lock` and commit the updated lockfile.
- Render either document from the Positron/RStudio Render button, or:
  ```sh
  quarto render report.qmd                # renders both HTML and PDF (Typst)
  quarto render report.qmd --to html
  quarto render report.qmd --to typst
  quarto render presentation.qmd
  ```

