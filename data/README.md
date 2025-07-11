# Data Sources (Not Included)

Raw datasets are intentionally excluded from this repository. Download the sources below and place the files in `data/` using the exact filenames shown.

## BCCWJ Frequency Lists (Version 1.0)
- Source portal: https://clrd.ninjal.ac.jp/bccwj/freq-list.html
- Download the TSV bundles from the CLRD BCCWJ frequency list page.
- Required files:
  - `BCCWJ_frequencylist_luw_ver1_0.tsv` (~497 MB)
  - `BCCWJ_frequencylist_luw2_ver1_0.tsv` (~189 MB)
  - `BCCWJ_frequencylist_suw_ver1_0.tsv` (~47 MB)
  - `BCCWJ_frequencylist_pos_ver1_0.tsv` (~20 KB)
  - `BCCWJ_frequencylist_wtype_ver1_0.tsv` (~13 KB)

## CHJ Integrated Frequency List (2023.3)
- Update page: https://ccd.ninjal.ac.jp/chj/update.html
- Place the following tab-delimited CSV files (UTF-16LE):
  - `CHJ-LEX_SUW_2023.3_premodern.csv` (~89 MB)
  - `CHJ-LEX_SUW_2023.3_modern_mag.csv` (~119 MB)
  - `CHJ-LEX_SUW_2023.3_modern_nonmag.csv` (~61 MB)
  - `CHJ-LEX_LUW_2023.3.csv` (~56 MB)

## Japanese WordNet Synonyms Database 1.0
- Dataset page (Bond Lab): https://github.com/bond-lab/wnja
- Direct download: https://github.com/bond-lab/wnja/releases/download/v1.1/wnjpn-syn-database.1.0.zip
- Unzip into `data/wnjpn-syn-database.1.0/` so the file `jwn_synonyms.ver.1.0` is present.

## Local/Project-Specific Files
- `中文借词data.xlsx` is a curated list used in the frequency-change notebook.
- `CHJ_SUW_WC_202303.csv` is a derived summary table used for quick checks.

If any filenames differ, update the notebook paths under `notebooks/` accordingly.
