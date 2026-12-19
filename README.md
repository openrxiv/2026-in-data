# bioRxiv & medRxiv: 2026 in data

A scrollytelling report on bioRxiv and medRxiv preprints posted in 2026. It includes data on posted preprints, revisions, days to posting, preprints with comments and community reviews, preprints later published in journals, wordclouds of abstract terms, and a world map of corresponding authors. It is built with [Quarto](https://quarto.org/), R and the [closeread](https://closeread.dev/) extension.

## Contents

| Path | Description |
|------|-------------|
| `index.qmd` | Main report. Uses data hosted in Zenodo ([10.5281/zenodo.25399403](https://doi.org/10.5281/zenodo.25399403)) |
| `_brand/` | openRxiv brand settings (`_brand.yml`). |
| `_extensions/` | The closeread Quarto extension. |
| `img/` | Images used in the report. |

## Rendering

You need [Quarto](https://quarto.org/docs/get-started/) and R with these packages:

```r
install.packages(c(
  "tidyverse", "scales", "tidytext", "ggwordcloud", "brand.yml",
  "rworldmap", "countrycode", "sf", "showtext", "janitor", "zendown"
))
```

To render locally:

```bash
quarto render index.qmd
```
This repository renders the report to: [openrxiv.github.io/2026-in-data](https://openrxiv.github.io/2026-in-data)

## Data

The datasets behind the report are on Zenodo: [10.5281/zenodo.25399403](https://doi.org/10.5281/zenodo.25399403).

## AI use statement

Claude Code (Anthropic) was used to help with writing, debugging and documenting the code in this repository. All AI-assisted code was reviewed, tested and edited by the author, who takes full responsibility for the code, the analysis and the conclusions.