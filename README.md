# SLC2A10 variants in Arterial Tortuosity Syndrome: a ClinVar–gnomAD concordance analysis

BIOL 8166 Bioinformatics for Biologists, University of Nebraska at Omaha. Course project final report (Phase 4) by Amanda Reke.

**Published book:** https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/  *(replace with the live URL once GitHub Pages is enabled)*

## What this is
A Jupyter Book that asks whether ClinVar pathogenic/likely pathogenic *SLC2A10* variants have lower gnomAD v4.1 allele frequencies than benign/likely benign variants (one-sided Mann-Whitney U test), and whether the result survives removal of frequency-driven benign calls. Code and text sit together: Methods and Results are notebooks that run the whole analysis.

## Contents
| File | Chapter |
|---|---|
| `index.md` | Cover page and table of contents |
| `abstract.md` | Abstract |
| `introduction.md` | Introduction |
| `methods.ipynb` | Materials and Methods (retrieval and merge code) |
| `results.ipynb` | Results (tests, figures, sensitivity analysis, validation) |
| `discussion.md` | Discussion |
| `summary.md` | Summary and references |
| `results/` | Derived tables and figures written by the notebooks |

## Reproduce
```bash
pip install -r requirements.txt
jupyter-book build .          # builds the site from the stored notebook outputs
```
To rerun the analysis, run `methods.ipynb` and then `results.ipynb` from the repository root (the first cell downloads the 459 MB ClinVar file into `data/`), or set `execute_notebooks: "force"` in `_config.yml`.

## Data
All data are public and permit redistribution: NCBI ClinVar (`variant_summary.txt.gz`, 30 Nov 2026) and gnomAD v4.1 (`gnomad_r4`, GRCh38) via its public GraphQL API.
