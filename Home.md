# URBADAPT-HEAT

<!-- wiki-only -->
> 🌐 **This documentation is also published at [urbadapt.github.io](https://urbadapt.github.io/urbadapt-heat/)** — searchable, cross-linked, and rebuilt automatically from this wiki.
> This wiki remains the source of truth: edit here, and the website follows.
<!-- /wiki-only -->

**URBADAPT-HEAT v1.0** is an open-source geospatial framework for city-level urban heat risk assessment and public–private adaptation cost-benefit analysis. It is the heat-specific implementation of the broader URBADAPT modular architecture for urban climate risk.

> Manuscript: *URBADAPT-HEAT v1.0: a scalable geospatial framework for city-level public-private adaptation infrastructure cost-benefit analysis and its urban heat risk implementation* — Aboudrar-Méda & Falchetta (2026), in preparation.

---

## What URBADAPT-HEAT does

Given a European city, URBADAPT-HEAT:

1. **Maps the heat hazard** at 100 m resolution using the UrbClim urban climate dataset, for a 2020 baseline and climate-change projections to 2050 across four CMIP6 scenarios. Two hazard tracks are supported — a standard daily-mean track and an extreme-event (heatwave) track for cool/maritime cities.
2. **Quantifies heat-attributable mortality** with age-stratified exposure (WorldPop / Wittgenstein Centre demographics) and city- and age-specific epidemiological impact functions (Masselot et al. main family; Burke et al. as sensitivity).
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
| Cities configured | 40+ European FUAs (see `urban-heat/configs/`) |
| Cities demonstrated end-to-end | Rome · Athens · Lisbon · Copenhagen |
| Impact functions | Masselot et al. city- and age-specific (main); Burke et al. (sensitivity) |
| Risk engine | [CLIMADA v6.1.0](https://github.com/CLIMADA-project/climada_python) |
| Configuration | One city-specific YAML file — the same city-agnostic notebooks run everywhere |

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

The analysis runs as a sequence of **ten numbered Jupyter notebooks** (`01_setup` → `10_summary`), one per modelling stage. The notebooks are now **city-agnostic**: a single `template/` set is selected onto a city by setting one line — `os.environ["CITY"] = "<City>"` — near the top of NB01, and every downstream path resolves from that city's YAML config. The template lives at `urban-heat/notebooks/city_agnostic/March2026_agnostic/template/`, with per-city copies (`Rome/`, `Athens/`, `Lisbon/`, `Copenhagen/`) in the same folder for convenience. See the [Installation & Usage](Installation) page for complete setup instructions and a full pipeline walkthrough.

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

- **Armande Aboudrar-Méda** — CMCC · EIEE
- **Giacomo Falchetta** — CMCC · EIEE, IIASA  
  Contact: giacomo.falchetta@cmcc.it

## License

See [LICENSE](../blob/main/LICENSE) in the main repository.
