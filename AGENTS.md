# Repository Guidelines

## Project Structure & Module Organization
This repository is a data-analysis workspace organized by study topic.
Key locations:
- `数据准备：关于频率和数量/`: frequency/quantity analysis notebooks (`analyze.ipynb`), outputs (`assets/`), and source data (`data/`).
- `数据准备：历时与同义词/`: diachronic/synonym analysis notebooks (`同义词.ipynb`), writeups (`数据准备.md`), and derived tables (`table.md`).
- `数据准备：历时与同义词/CHJ_integratedFequencyList_202303/`: large source corpus and supporting assets.
- `数据准备：历时与同义词/wnjpn-syn-database.1.0/`: reference database materials.

## Build, Test, and Development Commands
No build scripts were found. Use notebook tooling directly:
- `jupyter lab`: open and run notebooks interactively.
- `jupyter notebook`: lightweight alternative for running `.ipynb` files.
If you use VS Code, open the folder and run notebooks with the built-in Jupyter extension.

## Coding Style & Naming Conventions
Most logic lives in Jupyter notebooks and Markdown notes.
- Python (inside notebooks): use 4-space indentation and keep cells focused on one step.
- File names: follow the existing mix of descriptive Chinese/English names (e.g., `Frequency_Change_of_名詞.png`).
- Outputs: place generated plots in the nearest `assets/` folder and keep raw inputs in `data/`.

## Testing Guidelines
No automated test framework is present.
- Validate changes by re-running the affected notebooks and confirming output plots/tables update as expected.
- For large datasets, spot-check summary statistics rather than recomputing the full pipeline when possible.

## Commit & Pull Request Guidelines
This directory is not a Git repository, so there is no commit history to infer conventions from.
If you initialize version control:
- Use short, imperative commit subjects (e.g., "Add synonym frequency plot").
- In PRs, describe datasets touched, notebooks rerun, and include key output images or tables.

## Data Handling Notes
- Preserve original datasets in `data/` and source subfolders; avoid overwriting vendor files.
- Save derived datasets with clear suffixes (e.g., `_filtered`, `_summary`) to keep provenance clear.
