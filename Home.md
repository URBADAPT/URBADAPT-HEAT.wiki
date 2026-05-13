# URBADAPT-HEAT

**URBADAPT-HEAT v1.0** is an open-source geospatial framework for city-level urban heat risk assessment and public–private adaptation cost-benefit analysis. It is the heat-specific implementation of the broader URBADAPT modular architecture for urban climate risk.

> Manuscript: *URBADAPT-HEAT v1.0: a scalable geospatial framework for city-level public-private adaptation infrastructure cost-benefit analysis and its urban heat risk implementation* — Aboudrar-Méda & Falchetta, submitted to *Geoscientific Model Development*.

---

## What URBADAPT-HEAT does

Given a European city, URBADAPT-HEAT:

1. **Maps the heat hazard** at 100 m resolution using the UrbClim urban climate dataset, for a 2020 baseline and climate-change projections to 2050 across four CMIP6 scenarios.
2. **Quantifies heat-attributable mortality** with age-stratified exposure (WorldPop / Wittgenstein Centre demographics) and epidemiologically calibrated impact functions.
3. **Evaluates three adaptation pathways** — air conditioning (AC), urban street trees, and early warning systems (EWS) — through their physical mechanisms, not just as percentage-reduction labels.
4. **Integrates a 25-year discounted cost-benefit analysis** including externalities (AC waste heat), co-benefits (vegetation → reduced AC electricity demand), and distributional outcomes across social vulnerability quintiles.
5. **Identifies cost-effective adaptation portfolios** via Pareto-frontier budget optimisation.

---

## Key features

| Feature | Detail |
|---|---|
| Spatial resolution | ~100 m (UrbClim native grid, EPSG:3035) |
| Temporal horizon | 2020 · 2030 · 2040 · 2050 |
| Climate scenarios | CurPol, GS, SP, SSP5-8.5 (CMIP6 ensemble) |
| Demographic scenarios | SSP1–5, SSP2-DM, SSP2-ZM (Wittgenstein Centre) |
| Cities demonstrated | Rome · Athens · Lisbon · Copenhagen |
| Risk engine | [CLIMADA v6.1.0](https://github.com/CLIMADA-project/climada_python) |
| Configuration | City-specific YAML files — same code runs everywhere |

---

## Quick start

URBADAPT-HEAT runs on Python 3.10 inside a dedicated conda environment. The full environment — including CLIMADA 6.1.0 and all geospatial dependencies — is defined in `urban-heat/environment.yml` and installs from `conda-forge`:

```bash
git clone https://github.com/URBADAPT/URBADAPT-HEAT.git
cd URBADAPT-HEAT
conda env create -f urban-heat/environment.yml
conda activate urbanheat
pip install -e urban-heat          # installs the cityheat helper package
jupyter-lab urban-heat/notebooks   # open the notebook pipeline
```

Input data (UrbClim, WorldPop, Census, GVI) are synced from Google Drive via city-specific JSON manifests inside `urban-heat/data_manifests/`. The first pipeline notebook handles the sync automatically. Windows users can double-click `urban-heat/launch_windows.bat` for a one-click environment setup and launch.

The analysis runs as a sequence of eight numbered Jupyter notebooks (`01_setup` → `08_CBA`), one per modelling stage, driven by a city-specific YAML config file. Notebooks are organised under `urban-heat/notebooks/city_agnostic/March2026/<CityName>/`. See the [Installation & Usage](Installation) page for complete setup instructions and a full pipeline walkthrough.

---

## Wiki contents

| Page | Description |
|---|---|
| [Installation & Usage](Installation) | Setup, dependencies, data sync, running the notebook pipeline |
| [Framework Overview](Framework-Overview) | Architecture, pipeline structure, spatial domain |
| [Hazard](Hazard) | UrbClim T2M fields, synthetic baseline, climate deltas |
| [Exposure](Exposure) | Age-stratified population, WorldPop, demographic projections |
| [Vulnerability](Vulnerability) | Social Vulnerability Index (SVI), dynamic projection |
| [Impact Functions](Impact-Functions) | Age-specific heat-mortality dose-response curves |
| [Adaptation Pathways](Adaptation-Pathways) | AC, street trees, early warning systems |
| [Cost-Benefit Analysis](Cost-Benefit-Analysis) | 25-year CBA, interactions, budget optimisation |
| [Uncertainty Analysis](Uncertainty-Analysis) | Structural, climate, parametric sensitivity |
| [City Configuration](City-Configuration) | How to configure URBADAPT-HEAT for a new city |
| [Case Studies](Case-Studies) | Rome, Athens, Lisbon, Copenhagen results |

---

## Authors

- **Armande Aboudrar-Méda** — CMCC · Ca'Foscari University of Venice · EIEE
- **Giacomo Falchetta** — CMCC · Ca'Foscari University of Venice · EIEE · IIASA  
  Contact: giacomo.falchetta@cmcc.it

## License

See [LICENSE](../blob/main/LICENSE) in the main repository.
