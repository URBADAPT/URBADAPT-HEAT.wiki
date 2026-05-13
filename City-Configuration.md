# City Configuration

URBADAPT-HEAT is designed to operate across any European city with a single city-specific **YAML configuration file** and a corresponding **data manifest**. The same analytical code runs everywhere — only the config changes.

---

## Config file structure

City configs live in `urban-heat/configs/<city>.yml`. The YAML is divided into named sections, each consumed by the corresponding notebook stage. Below is an annotated representative excerpt (see `rome.yml` for a full example):

```yaml
# ── Identity ────────────────────────────────────────────────
slug: rome
city_name: Rome
wp_iso3: ITA
wp_country: Italy
base_dir: data/Rome
drive_manifest: data_manifests/rome_gdrive.json

# ── Demographic scenario ─────────────────────────────────────
# Available: SSP1, SSP2, SSP3, SSP4, SSP5, SSP2DM, SSP2ZM
exp_scenario: SSP2

# ── Spatial layers ───────────────────────────────────────────
layers:
  fua: fua           # Functional Urban Area boundary
  cap: cap           # Capital/core boundary
  regions: regions   # Sub-city policy regions
  muni: muni         # Municipal boundaries

# ── Air conditioning module ──────────────────────────────────
ac:
  ssp: 2
  years: [2020, 2030, 2040, 2050]
  nuts_id: ITI43                        # NUTS3 region identifier (penetration)
  tariff_eur_per_kwh: 0.25
  capex_per_user: 500.0
  maint_rate: 0.05
  lifetime_years: 10
  waste_heat:
    enabled: true
    lut_case_default: central           # low / central / high
    dailymean_from_night_default: 0.50
    dailymean_from_night_range: [0.33, 0.67]
    cop_degradation:
      enabled: true
      sensitivity_per_C: {low: 0.04, central: 0.065, high: 0.09}
      cop_ref: 3.0

# ── Trees / vegetation module ────────────────────────────────
trees:
  capex_per_tree_eur: 210       # EUR per tree
  om_per_tree_per_year_eur: 27  # EUR/year per tree
  lifetime_years: 25
  ramp_years: 12                # maturity ramp in years
  veg_emulator_bundle: "emulator/bundles/emulator_bundle_rome_quadratic_holdout_safe.json"

# ── EWS module ───────────────────────────────────────────────
ews:
  archetype: mature_hhwws
  warning_season:
    mode: exact_dates
    start_md: "05-01"
    end_md: "09-30"
  threshold_method: epi_deaths_file   # epi_deaths_file | event_mask
  threshold_recalib_interval: 5       # years; options: 3 / 5 / 7
  ramp_years: 3
  interpretation: marginal            # marginal | counterfactual
  cost_model: pavanello               # pavanello | chiabai

# ── Vulnerability ─────────────────────────────────────────────
vulnerability:
  weights:
    thermal: 0.333
    foreign_born: 0.333
    unemployment: 0.333
  dynamic:
    enabled: true
    baseline_year: 2021
    k:
      default: 0.85
    phi:
      default_2030: 0.92
      default_2050: 0.75
    thermal_projection:
      retrofit_rate_per_year: 0.011
      new_build_vulnerability: 0.15

# ── Climate / hazard ─────────────────────────────────────────
climate:
  t2m_clim_scen_default: CurPol       # default scenario
  t2m_clim_scen_options: [CurPol, GS, SP, ssp585]
  t2m_baseline_mode_default: climatology_mean   # climatology_mean | pixelwise_doy_max |
                                                # domain_peak_day | warmest_summer
  t2m_delta_pct_band_default: central  # low | central | high (GCM spread)
  t2m_var: tas
  years: [2020, 2030, 2040, 2050]

# ── CBA ──────────────────────────────────────────────────────
cba:
  discount_rate: 0.03
  horizon_years: 25
```

> **Note on Track-B (northern/maritime cities)**: The event-exceedance hazard track is enabled via the `extreme_hazard` section rather than a top-level `track_b` flag. For cities like Copenhagen, add:
> ```yaml
> extreme_hazard:
>   enabled: true
>   run_standard_track: true
>   run_extreme_track: true
>   event_track:
>     threshold_percentile_default: 95
>     min_duration_default: 3
>     intensity_method: exceedance
> ```
> The Copenhagen EWS also sets `nonpositive_threshold_fallback: event_mask` so that when the deaths-based threshold is non-positive (too few heat deaths to calibrate), it falls back to the extreme event-day mask as the warning trigger.

---

## Data requirements per city

| Data layer | Source | Notes |
|---|---|---|
| UrbClim T2M (2008–2017) | PROVIDE/VITO API | ~100 m, EPSG:3035, daily NetCDF |
| GHS-FUA boundary | GHSL JRC | FUA identifier needed |
| WorldPop age-structured rasters (2020, 2030) | worldpop.org | Three age groups |
| GHS-AGE raster | GHSL JRC (2025 release) | 100 m, epoch codes 1–10 |
| EUROSTAT Census 2021 | Eurostat | Foreign-born share + employment rasters |
| Green View Index (GVI) | Huisman et al. (2025) dataset | 356-city dataset |
| Local Climate Zone (LCZ) raster | LCZ global map | `lcz_filter_v3.tif` |
| AC penetration (NUTS3) | National/regional statistics | City-level aggregate |
| Income data (sub-municipal) | National tax records | For logistic AC downscaling |
| CMIP6 warming deltas | PROVIDE climate service | Monthly, per scenario |
| WCDE demographics | Wittgenstein Centre | Age-specific, SSP-consistent |
| DRMKC trend indicators | Risk Data Hub | NUTS3, for SVI short-run projection |

---

## Adding a new city

1. Identify the GHS-FUA boundary and NUTS3 code for your target city.
2. Download all required data layers (see table above) and place them under `urban-heat/data/<CityName>/`.
3. Create a data manifest JSON file in `urban-heat/data_manifests/<city>_gdrive.json` pointing to your Drive files.
4. Copy an existing city YAML and adjust all parameters:
   ```bash
   cp urban-heat/configs/rome.yml urban-heat/configs/mycity.yml
   ```
5. Create a city notebook subdirectory and copy notebooks from an existing city as a template:
   ```bash
   mkdir urban-heat/notebooks/city_agnostic/March2026/MyCity
   cp urban-heat/notebooks/city_agnostic/March2026/Rome/*.ipynb \
      urban-heat/notebooks/city_agnostic/March2026/MyCity/
   ```
6. Run NB01 (`01_setup_0126_<City>.ipynb`) to verify paths and sync data.
7. Execute notebooks `02` through `08` in order.
8. Optionally run `09_uncertainty` and `10_summary` for uncertainty quantification and reporting.

> **Note on Track-B**: For cities in maritime or northern-latitude climates where daily-mean T2M provides limited signal for heat events, set `track_b: true` in the city config. This activates the event-exceedance hazard representation and event-mask EWS activation mode. Copenhagen is the reference Track-B implementation.

---

## Implemented city configurations

| City | Config file | Country | Climate | Track-B |
|---|---|---|---|---|
| Rome | `rome.yml` | Italy | Hot-summer Mediterranean | No |
| Athens | `athens.yml` | Greece | Hot-summer Mediterranean | No |
| Lisbon | `lisbon.yml` | Portugal | Warm-summer Mediterranean | No |
| Copenhagen | `copenhagen.yml` | Denmark | Oceanic | **Yes** |
| Genova | `genova.yml` | Italy | Humid subtropical | No |
| Barcelona | `barcelona.yml` | Spain | Hot-summer Mediterranean | No (stub) |
