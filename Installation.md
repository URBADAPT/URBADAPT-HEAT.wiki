# Installation & Usage

## Requirements

| Requirement | Version |
|---|---|
| Python | 3.10 |
| Conda (Anaconda or Miniconda) | any recent |
| Git | any recent |
| CLIMADA | 6.1.0 (managed by conda env) |

All heavy Python dependencies are pinned in `urban-heat/environment.yml` and installed via conda.

---

## 1. Clone the repository

```bash
git clone https://github.com/URBADAPT/URBADAPT-HEAT.git
cd URBADAPT-HEAT
```

---

## 2. Create the conda environment

The environment file is at `urban-heat/environment.yml`. All packages install from the `conda-forge` channel.

```bash
conda env create -f urban-heat/environment.yml
conda activate urbanheat
```

Key packages installed:

| Package | Version |
|---|---|
| climada | 6.1.0 |
| python | 3.10 |
| numpy | 1.26.4 |
| pandas | 2.1.4 |
| xarray | 2025.6.1 |
| rasterio | 1.4.3 |
| geopandas | 1.1.1 |
| fiona | 1.10.1 |
| pyproj | 3.7.1 |
| rioxarray | latest |
| scikit-learn | latest |
| dask | latest |
| osmnx | latest |
| gdown | ≥5 |

---

## 3. Install the `cityheat` package

The `cityheat` Python package (located at `urban-heat/cityheat/`) provides helper modules used by all notebooks. Install it in editable mode so notebook imports stay in sync with any local edits:

```bash
cd urban-heat
pip install -e .
```

---

## 4. Register the Jupyter kernel

Register the `urbanheat` environment as a named Jupyter kernel so all notebooks can find it:

```bash
python -m ipykernel install --user --name urbanheat --display-name "Python (urbanheat)"
```

---

## 5. Launch JupyterLab

```bash
cd urban-heat
jupyter-lab
```

### Windows shortcut

A convenience batch script is provided for Windows users at `urban-heat/launch_windows.bat`. Edit the `PROJECT_DIR` variable at the top of the file to match your local path, then double-click to launch. The script will:
1. Activate the base conda installation (Miniconda or Anaconda).
2. Create the `urbanheat` environment from `environment.yml` if it does not yet exist.
3. Register the Jupyter kernel on first creation.
4. Launch JupyterLab.

---

## 6. Obtain and sync input data

Input data are **not included in the repository** (too large for git). They are stored on Google Drive and synced via city-specific JSON manifests in `urban-heat/data_manifests/`.

Available manifests:
- `rome_gdrive.json`
- `athens_gdrive.json`
- `copenhagen_gdrive.json`
- `lisbon_gdrive.json`
- `genova_gdrive.json`

The framework uses `gdown` (≥5) to fetch files from Drive. The first notebook in the pipeline (`01_setup_*.ipynb`) performs the sync automatically when given a valid manifest path and Drive permissions.

In addition, the DRMKC Risk Data Hub vulnerability data requires a **personal JWT token** obtained manually:
1. Register at https://drmkc.jrc.ec.europa.eu/risk-data-hub
2. Copy your JWT token.
3. Pass it to `scripts/download_drmkc_vulnerability.py`:
   ```bash
   python scripts/download_drmkc_vulnerability.py --token YOUR_JWT_TOKEN --country IT
   ```

UrbClim climate data are fetched from the PROVIDE/VITO API; the API endpoint and city-specific identifiers are configured in each city YAML file.

---

## 7. Configure a city

Each city is controlled by a YAML file in `urban-heat/configs/`. Copy an existing city config (e.g. `rome.yml`) and adjust the parameters for your target city. See [City Configuration](City-Configuration) for the full parameter reference.

```bash
cp urban-heat/configs/rome.yml urban-heat/configs/mycity.yml
# edit mycity.yml
```

---

## 8. Run the pipeline

The pipeline consists of a numbered series of Jupyter notebooks in `urban-heat/notebooks/city_agnostic/March2026/<CityName>/`. Open them in order and run each from top to bottom, pointing to your city YAML at the top of each notebook.

| Notebook | Purpose |
|---|---|
| `01_setup_0126_<City>.ipynb` | Load config, resolve paths, sync data from Drive |
| `02_grids_0126_<City>.ipynb` | Build reference grid, reproject layers, create FUA mask |
| `03_hazard_exposure_0126_<City>.ipynb` | Build daily T2M hazard fields; map age-stratified population exposure |
| `04_impact_functions_sensitivity_<City>.ipynb` | Construct age-specific heat-mortality impact functions; calculate per-pixel baseline deaths |
| `05_AC_0126_<City>.ipynb` | Downscale AC penetration; model policy scenarios; compute electricity demand and waste-heat feedback |
| `06_EWS_0126_<City>.ipynb` | Model early warning system; compute warning days, avoided deaths, and costs |
| `07_vegetation_0126_emulator2_<City>.ipynb` | Compute GVI → LST → T2M cooling via city emulator; allocate tree-planting policy; compute costs |
| `08_CBA_0126_<City>.ipynb` | 25-year discounted CBA; budget-constrained portfolio optimisation; equity stratification |

For uncertainty quantification and summary reporting (currently applied to Rome, Athens, Lisbon, Copenhagen):

| Notebook | Purpose |
|---|---|
| `09_uncertainty_0126_<City>_improved_fast.ipynb` | Monte Carlo uncertainty propagation; PAWN global sensitivity indices |
| `10_summary_0126_<City>.ipynb` | Aggregate results, reporting tables, and figures |

A thin **driver notebook** at `urban-heat/notebooks/00_run_city.ipynb` can orchestrate the full pipeline for a named city in one go (calls `cityheat/run_city.py`).

---

## 9. Outputs

All outputs are written to `urban-heat/outputs/<city>/` (excluded from git via `.gitignore`). Key outputs per notebook:

| Stage | Key output files |
|---|---|
| Hazard | `hazard_T2M_<scenario>_<year>.hdf5` (CLIMADA Hazard objects) |
| Exposure | `exposure_<agegroup>_<year>.hdf5` (CLIMADA Exposures objects) |
| Vulnerability | `svi_<year>.tif` (gridded SVI rasters) |
| Impact functions | `impactfuncset_<year>_<scenario>.pkl` |
| Baseline mortality | `baseline_deaths_<year>_<scenario>.csv` |
| Adaptation modules | Per-policy avoided-deaths and cost CSVs |
| CBA | `cba_results_<city>.xlsx`, Pareto frontier figures |
| Uncertainty | Sensitivity index tables, Monte Carlo distributions |

Output manifests (JSON) record every configuration choice alongside each run for full reproducibility.

---

## Troubleshooting

**Conda env creation fails on Windows**: ensure you are running from an Anaconda/Miniconda Prompt with conda in PATH, or use the provided `launch_windows.bat`.

**`climada` not found**: CLIMADA 6.1.0 is on `conda-forge`; make sure you are not mixing pip and conda installs for this package.

**Data sync fails**: check that your Google Drive is shared with your account and that `gdown` can authenticate. For large files, Drive may throttle downloads — retry after a short wait.

**`cityheat` import errors in notebooks**: ensure you ran `pip install -e .` from inside the `urban-heat/` directory with the `urbanheat` kernel active.
