# Japanese Lexicon Frequency Analysis

## Overview
This repository documents a small-scale linguistic analysis of Japanese lexical frequency change, loanword usage, and synonym patterns across time. The work is organized around Jupyter notebooks and curated figure outputs suitable for academic presentation.

## Repository Layout
- `notebooks/`: analysis notebooks (frequency trends, synonym analysis, diachronic CHJ study).
- `outputs/`: selected charts exported from the notebooks for reporting.
- `data/`: empty by default; see `data/README.md` for download instructions.

## Data Sources
Raw datasets are **not** tracked in Git. The analysis uses:
- BCCWJ frequency lists (Version 1.0) from CLRD: https://clrd.ninjal.ac.jp/bccwj/freq-list.html
- CHJ integrated frequency list (2023.3) from NINJAL: https://ccd.ninjal.ac.jp/chj/update.html
- Japanese WordNet Synonyms Database 1.0 (Bond Lab): https://github.com/bond-lab/wnja

Details, filenames, and download steps are in `data/README.md`.

## Results (Selected Figures)
![Overall frequency change](outputs/frequency-change.png)
Overall frequency change across word types.

![Frequency share change](outputs/frequency-share-change.png)
Change in frequency composition over time.

![Loanwords vs. Chinese-origin words (log-log)](outputs/loanword-vs-chinese-loglog.png)
Concept-level usage comparison on a log-log scale.

![Loanwords vs. Chinese-origin ratio](outputs/loanword-vs-chinese-ratio.png)
Distribution of frequency ratios between loanwords and Chinese-origin words.

![Edo-era lexicon share](outputs/edo-era-lexicon-share.png)
Lexicon source composition by rank during the Edo period.

## Reproducing the Analysis
1. Download datasets listed in `data/README.md` and place them under `data/`.
2. Open notebooks in `notebooks/` (Jupyter or VS Code).
3. Run cells; figures will be saved to `outputs/` by default.

## Notes
- Some intermediate spreadsheets are generated during execution (e.g., merged synonym tables).
- Paths inside notebooks assume you run them from the `notebooks/` folder.
