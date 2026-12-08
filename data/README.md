# data/

Put raw data files for this assignment here.

- Treat files in this folder as read-only inputs — don't overwrite raw data with
  cleaned/processed versions. Save cleaned data elsewhere (e.g. write out to a
  new file) if you need to persist it.
- Reference files from your scripts/`.qmd` using the **here** package rather than
  relative paths, e.g. `read_csv(here::here("data", "your_file.csv"))`.

## Why `here`

`here::here()` builds a path from the project root (the folder containing the
`.Rproj`/git repo), regardless of what file is currently running or where your
working directory happens to be. This matters when you move code between an
`.R` script and a `.qmd` document:

- In `explore.R`, your working directory is usually the project root, so
  `"data/your_file.csv"` works fine.
- When you render a `.qmd`, Quarto sets the working directory to the folder
  containing that `.qmd` file — which is often still the root here, but this
  breaks the moment a `.qmd` lives in a subfolder, or if you knit from a
  different location.

Using `here::here("data", "your_file.csv")` everywhere means the same code works
unchanged whether it's run interactively from `explore.R`, sourced, or rendered
via Quarto — one less thing to debug when copying code from your scratch script
into the report.
- Large or sensitive data files may be excluded from version control — check
  with your instructor if a dataset shouldn't be committed to git.
