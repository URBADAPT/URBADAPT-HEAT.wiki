# Framework Overview

URBADAPT is a modular, city-agnostic geospatial framework for urban climate risk assessment and adaptation cost-benefit analysis at the **Functional Urban Area (FUA)** scale. URBADAPT-HEAT is its heat-specific implementation.

---

## Architecture

The framework integrates the [CLIMADA](https://github.com/CLIMADA-project/climada_python) probabilistic risk engine (v6.1.0) with purpose-built pre- and post-processing workflows. Configuration is fully externalised to city-specific YAML files so that **the same analytical code operates across cities without modification**.

```
City YAML config
      │
      ▼
┌─────────────────────────────────────────────────────┐
│                  URBADAPT-HEAT pipeline              │
│                                                      │
│  Hazard ──► Exposure ──► Vulnerability               │
│      └──────────────────────────► Impact Functions   │
│                                        │             │
│                                        ▼             │
│                               CLIMADA risk calc      │
│                                        │             │
│                              Adaptation module       │
│                         (AC · Trees · EWS)           │
│                                        │             │
│                              Cost-Benefit Analysis   │
│                              + Uncertainty module    │
└─────────────────────────────────────────────────────┘
```

The workflow is a **sequential pipeline of modular computational notebooks**, each with a well-defined input–output interface. Individual stages can be re-run in isolation without reprocessing upstream steps.

---

## Spatial domain

| Item | Detail |
|---|---|
| Boundary | GHS-FUA (Global Human Settlement Layer Functional Urban Area) |
| Projection | EPSG:3035 — Lambert Azimuthal Equal-Area (all raster operations) |
| Resolution | ~100 m (UrbClim native grid) |
| CLIMADA coordinates | WGS84 / EPSG:4326 (centroid storage only) |

All raster layers are harmonised to the UrbClim reference grid in EPSG:3035. Area-preserving (conservative) resampling is used for all count-based variables (population, Census statistics).

---

## Target years and scenarios

| Dimension | Values |
|---|---|
| Target years | 2020 (synthetic baseline) · 2030 · 2040 · 2050 |
| Climate scenarios | CurPol · GS · SP · SSP5-8.5 (CMIP6 ensemble via PROVIDE) |
| Climate uncertainty | Low / Central / High (25th / 50th / 75th percentile across GCMs) |
| Demographic scenarios | SSP1–5, SSP2-DM, SSP2-ZM (Wittgenstein Centre) |

---

## Pipeline modules

The canonical notebooks live in `urban-heat/notebooks/city_agnostic/March2026/<CityName>/`, with one subdirectory per city (Rome, Athens, Lisbon, Copenhagen). Each city has its own copy of the full notebook set so that runs can proceed independently:

| Notebook pattern | Module | Output |
|---|---|---|
| `01_setup_0126_<City>.ipynb` | Setup | Config loaded, paths resolved, data synced from Drive |
| `02_grids_0126_<City>.ipynb` | Grids | Reference raster, FUA mask, reprojected layers |
| `03_hazard_exposure_0126_<City>.ipynb` | Hazard & Exposure | CLIMADA `Hazard` (daily T2M) + `Exposures` (3 age groups) |
| `04_impact_functions_sensitivity_<City>.ipynb` | Impact functions | `ImpactFuncSet` (age × year × scenario); per-pixel deaths |
| `05_AC_0126_<City>.ipynb` | Adaptation – AC | AC coverage map, avoided deaths, electricity demand, waste-heat penalty |
| `06_EWS_0126_<City>.ipynb` | Adaptation – EWS | Warning days, avoided deaths, EWS costs |
| `07_vegetation_0126_emulator2_<City>.ipynb` | Adaptation – Trees | ΔGVI allocation, ΔLST → ΔT2M cooling via emulator v2, avoided deaths, tree costs |
| `08_CBA_0126_<City>.ipynb` | CBA | PV costs/benefits, BCR, Pareto frontier, equity stratification |
| `09_uncertainty_0126_<City>_improved_fast.ipynb` | Uncertainty | Monte Carlo distributions, PAWN sensitivity indices |
| `10_summary_0126_<City>.ipynb` | Summary | Aggregated results tables and figures |

A thin driver notebook at `urban-heat/notebooks/00_run_city.ipynb` can orchestrate all stages via `cityheat/run_city.py`.

### `cityheat` Python module

The `cityheat` package (installed via `pip install -e .`) provides helpers used across all notebooks:

| Module | Purpose |
|---|---|
| `config.py` | Read and validate city YAML config files |
| `data_io.py` | Raster, NetCDF, and geodata loaders and writers |
| `grids.py` | Reference grid construction, reprojection, FUA mask |
| `hazards.py` | UrbClim T2M processing and tree-cooling hazard scaling |
| `impacts.py` | Age-varying impact functions; deaths with AC attenuation |
| `benefits.py` | Event-to-annual interpolation, discounting, PV calculation |
| `costs.py` | AC CAPEX, maintenance, and electricity PV calculators |
| `ac_downscale.py` | Logistic income-rank AC coverage downscaling |
| `trees.py` | ΔGVI to cost mapping, ramp years, O&M/CAPEX split |
| `mix.py` | Budget grid-search; Pareto-optimal trees/AC/EWS mixes |
| `vulnerability_layer.py` | Static and dynamic SVI construction |
| `dynamic_vulnerability.py` | Notebook-facing wrapper for projected vulnerability; loads ref grid and city mask from cached intermediates |
| `vulnerability_diagnostics.py` | Diagnostic plots and summary statistics for SVI layers |
| `nb09_improved.py` | Full uncertainty quantification (Monte Carlo, PAWN) |
| `nb09_improved_fast.py` | Faster Monte Carlo variant for large ensembles |
| `nb10_summary.py` | Summary statistics and final reporting |
| `nbsetup.py` | Common notebook setup utilities (paths, display config) |
| `plotting.py` | Standard maps and result figures |
| `run_city.py` | Orchestrates a full city run |

---

## Design principles

- **Mechanism-based adaptation** — each adaptation option operates on the correct model element (hazard, impact function, or event-specific mortality) rather than on a uniform risk metric.
- **Incremental against current-AC baseline** — policies are evaluated against observed AC penetration, not a hypothetical no-adaptation counterfactual.
- **Distributional tracking** — mortality benefits and costs are stratified by social vulnerability quintile and by public vs. private cost bearer.
- **Reproducibility** — all inputs, parameters, and intermediate outputs are stored in documented locations; output manifests record every configuration choice.
