# Adaptation Pathways

URBADAPT-HEAT evaluates three distinct policy pathways and their interactions. All policies share a **common mortality baseline defined as the current-AC world** (observed AC penetration in place, no additional policy) rather than a hypothetical no-adaptation counterfactual.

---

## 1. Air Conditioning (AC)

AC is modelled as a **private adaptation option** that attenuates the heat-mortality response of covered households. In CLIMADA terms, AC acts on the **impact function**: on a given day the effective mortality dose for cells with AC coverage *c* and age-specific efficacy ε_a is scaled by `(1 − ε_a · c)`.

### Coverage mapping

1. City-level AC penetration rates are obtained from NUTS3 regional statistics.
2. These are downscaled to local administrative zones (postal-code or sub-municipal) using a **logistic income-rank curve**, calibrated so the population-weighted zone average reproduces the NUTS3 input while the within-city income gradient is preserved.
3. The calibrated zone coverage is rasterised to the 100 m reference grid.

### Policy scenarios (equal-users constraint)
Both policies add the same total number of AC users citywide, so differences in mortality benefit arise from spatial allocation, not scale:

| Scenario | Description |
|---|---|
| **Income-targeted (catch-up)** | Coverage in zones of the lower half of income-ranked population is raised to a minimum prescribed threshold |
| **Uniform** | Equal percentage-point uplift to every zone (capped at the coverage ceiling), calibrated to match total new users; per-user costs do not vary within a city, so both policies cost the same to within about 1 % |

### Costs (incremental only)
- Per-unit capital expenditure (CAPEX)
- Annual maintenance (fixed share of CAPEX per user)
- Electricity costs: city-level tariff × kWh per user × number of users
- kWh per user follows the daily heat of each year through one rule applied identically in every city (see [AC electricity use](#ac-electricity-use))

### AC electricity use
On each day the cooling activity is set by the city-mean daily 2 m air temperature *T*: *a* = clip((*T* − 18 °C) / (25 °C − 18 °C), 0, 1). An AC household uses *e* = 2.5 + 12.5 *a* kWh on a day with *a* > 0 (2.5 kWh on the first cooling day, *e*<sub>full</sub> = 15 kWh at full activity) and nothing otherwise. Annual electricity per AC user is the sum of *e* over the year's days divided by 2.3 persons per household (EU-27 mean). Within the city, per-user consumption is dispersed across zones in proportion to each zone's annual-mean temperature relative to the city mean (ratio clipped to 0.25–4), then rescaled so that the mean over current AC users reproduces the city value.

The rule replaced regional (NUTS) projections of kWh per AC user, which did not follow the cities' climates. In cooler cities the annual totals it implies match national statistics; in the hottest cities it gives more (about 1,470 kWh per AC household in Rome in 2020, against 230–490 kWh for Italy), so there it is an upper envelope for both the electricity cost and the waste heat it drives. Uncertainty runs sample *e*<sub>full</sub> over 10–20 kWh. Defaults live in `cityheat/ac_heat_energy.py` and are documented in `urban-heat/docs/ac_heat_energy.md`; a city overrides them under `ac.heat_energy` in its config.

---

## 2. Urban Street Trees

Urban vegetation is modelled as a **public adaptation pathway** that cools the outdoor thermal environment, reducing hazard intensity before it reaches the exposed population. Trees act on the **hazard**, not on exposure or vulnerability.

### Baseline greenness
Each grid cell's greenness is described by the **Green View Index (GVI)** — a point-based measure of street-level visible greenery from street-view imagery ([Huisman et al. 2025](https://doi.org/10.1038/s41597-025-04491-7); 356-city dataset).

GVI observations are associated with **Local Climate Zone (LCZ)** classes and rasterised onto the reference grid.

### Two-step cooling pathway
The translation from vegetation to temperature change operates in two steps:

**Step 1: ΔGVI → ΔLST**  
A change in GVI is converted to a change in Land Surface Temperature using city-, month-, and LCZ-specific **linear regression coefficients** derived from paired satellite LST and GVI data across European cities. Positive (warming) coefficients are clipped to zero — the model is cooling-only.

**Step 2: ΔLST → ΔT2M**  
ΔLST is translated into a change in daily mean air temperature using a **quadratic emulator** ([Falchetta & Hammad 2025](https://doi.org/10.1038/s41467-025-58199-y)) that approximates the local LST–T2M slope as a function of the daily temperature state and LCZ context. The emulator bundle (pooled or city-specific "safe" holdout bundle) is set per city via `trees.veg_emulator_bundle`. The direct ΔGVI→ΔT2M coefficient table is retained only as a bridge diagnostic, not as the main pathway.

### Default policy: regional Q3 catch-up
Each policy region whose mean GVI falls below the **75th percentile (Q3)** of the city-wide regional distribution receives a ΔGVI equal to its shortfall. The policy is restricted to built LCZ classes (1–10); natural, water, and agricultural pixels are excluded.

An **equity-weighted variant** reallocates ΔGVI toward the most SVI-vulnerable regions, improving distributional outcomes at the same total investment.

### Tree costs

CAPEX and O&M are **city-specific** (PLI purchasing-power-adjusted from a common D5.1 base):

| Item | Config key | Rome | Athens | Lisbon | Copenhagen |
|---|---|---|---|---|---|
| CAPEX per tree | `capex_per_tree_eur` | €680 | €612 | €606 | €978 |
| Annual O&M per tree | `om_per_tree_per_year_eur` | €63 | €57 | €56 | €91 |
| CAPEX per +1 GVI point | `capex_per_index_pt_eur` | €10M | €10M | €10M | €10M |

Common timing parameters: `ramp_years: 12` (zero benefit at installation, full at year 12; central case assumes pre-grown trees with a ~5-year head start), and `lifetime_years: 25` (CAPEX distributed linearly as a gradual planting rollout). The tree allocation geography is set by `veg_regions` (`regions` or `zones`).

---

## 3. Early Warning Systems (EWS)

EWS are modelled as a **public, city-level mortality-reduction policy** layered on top of the current-AC baseline. EWS do not modify the hazard or exposure layers — they reduce the conditional probability of a heat-attributable death **on days when a warning is declared**.

### Warning activation modes

| Mode | Trigger | Used for |
|---|---|---|
| **Standard (deaths-threshold)** | `threshold_method: epi_deaths_file`; daily heat-death threshold calibrated in NB06 (see below); recalibrated every N years (`threshold_recalib_interval`, default 5) | All cities |
| **Non-positive-threshold fallback** | Deaths-based threshold as above; if it is non-positive, warning days are the warning season intersected with the extreme event-day mask (`nonpositive_threshold_fallback: event_mask`) | Enabled only for Copenhagen |

### Threshold calibration

The warning threshold is a number of heat-attributable deaths per day. **NB06 calibrates it on the same series it counts warning days on**: the modelled 2020 daily heat deaths under current AC, within the warning season. Of the observed daily values, it takes the one whose activation count is closest to the target (`target_activation_days`: 23 days for Rome, Athens and Lisbon, 15 for Copenhagen), with ties going to the higher threshold. The result is written to `interim/ews_threshold_deaths_<slug>_nb06.json`.

NB05 also writes a threshold, calibrated on its own AC-attenuated series. That series fills gaps in the AC coverage map differently from the current-AC reference, so where the map has holes inside the city its threshold activates on more days than the target (40 instead of 23 in Athens). NB06 therefore no longer reuses it. NB09 reads the `_nb06.json` threshold first, so its central run uses the same threshold and warning days as the deterministic workflow (see [Uncertainty Analysis](Uncertainty-Analysis)).

### Efficacy interpretation (city-specific)

The `interpretation` config key governs whether EWS efficacy is marginal (benefit on top of an existing mature system) or counterfactual (full benefit from establishing a new system):

| City | Archetype | Interpretation |
|---|---|---|
| Rome | `mature_hhwws` | Marginal |
| Athens | `weak_threshold` | **Counterfactual** — Greece lacks a comprehensive HHAP; the full benefit of establishing one is modelled |
| Lisbon | `mature_hybrid_icaro` | Marginal — ICARO system operational since 1999 |
| Copenhagen | `cold_city_extreme_focus` | Counterfactual |

### Key parameters

| Parameter | Description |
|---|---|
| Warning season | Default May 1–September 30 for Rome/Athens; May 15–September 30 for Lisbon/Copenhagen (configurable via `start_md`/`end_md`) |
| Efficacy interpretation | `marginal` or `counterfactual`; city-specific (see table above) |
| AC–EWS overlap | EWS efficacy scaled down as function of population-weighted AC coverage |
| Mortality displacement | Gross → net avoided deaths via configured short-term displacement factor |
| Ramp-up period | 3 years (`ramp_years`; institutional uptake and behavioural adaptation) |

### Cost models

| Model | Basis |
|---|---|
| [Pavanello et al. (2025)](https://doi.org/10.1007/s10640-025-00969-8) *(default)* | Per-capita per-warning-day |
| [Chiabai et al. (2018)](https://doi.org/10.1007/s10584-017-2123-6) | Per-warning-day city-level |

---

## Interactions among adaptation options

Three interaction channels are explicitly represented:

### AC waste-heat externality
AC units reject the electricity they use, times 1 + COP, outdoors as sensible heat (COP = 3.5 for the installed split-unit stock). On a day at full cooling activity the resulting heat flux, averaged over the city's built-up area *A* (Local Climate Zones 1–10 within the FUA), is

*Q*<sub>full</sub> = *U* × *e*<sub>full</sub> × 1000 × (1 + COP) / (*h* × 24 × *A*)  [W m⁻²]

where *U* is the number of AC users, *h* = 2.3 persons per household and *e*<sub>full</sub> = 15 kWh (see [AC electricity use](#ac-electricity-use)). The flux raises the city-wide daily-mean air temperature by *S* × *Q*<sub>full</sub>, with *S* = 0.02 K per W m⁻². A first-order correction for the efficiency loss of units running in warmer air (Kou et al. 2026; κ = 0.065 per °C, COP<sub>ref</sub> = 3, config block `ac.waste_heat.cop_degradation`) amplifies this warming by about 0.1 % in the pilot cities. On each day the warming scales with that day's AC electricity, Δ*T*<sub>d</sub> = Δ*T*<sub>full</sub> × *e*<sub>d</sub> / *e*<sub>full</sub>, and the annual waste-heat penalty is the warming times the marginal deaths per °C of each day, summed over the year. Weighting each day by its AC electricity places the penalty on the hot days when AC runs and heat deaths concentrate. Only the **incremental** penalty from policy-added users is charged to the AC policy in the CBA; waste heat from the existing AC stock stays in the current-AC baseline.

**Choice of *S*.** City-scale modelling studies give a median of 0.017 K per W m⁻² of anthropogenic heat flux (interquartile range 0.008–0.029; [Li et al. 2026](https://arxiv.org/abs/2608.17782), preprint). Other anchors: the weekday–weekend contrast in Tokyo and Osaka, 0.007–0.009 ([Kikegawa et al. 2014](https://doi.org/10.1007/s00704-013-0996-8)); Paris, 0.005 per W m⁻² of peak flux ([Tréméac et al. 2012](https://doi.org/10.1016/j.apenergy.2012.02.015); [de Munck et al. 2013](https://doi.org/10.1002/joc.3415)); Berlin, about 0.01 ([Jin et al. 2020](https://doi.org/10.3390/ijerph17134645)); ten central-European cities, 0.006–0.007 ([Karlický et al. 2026](https://doi.org/10.1088/2752-5295/ae228c)); the continental US, about 0.01 ([Wang et al. 2023](https://doi.org/10.1088/1748-9326/ace7e0)). The central 0.02 sits at the upper end because European cities are compact; uncertainty runs sample 0.01–0.035, the upper bound corresponding to Phoenix under extreme heat ([Salamanca et al. 2014](https://doi.org/10.1002/2013JD021225)). The only study that carries AC waste heat through to mortality finds that it takes back about 7–8 % of the protective benefit of near-universal household AC in Kansai cities ([Chua et al. 2023](https://doi.org/10.1016/j.envint.2023.108310)); in the four pilot cities the modelled penalty is 1.2–3.0 % of the AC policy's gross benefit.

**Where the values live.** All defaults are in `cityheat/ac_heat_energy.py` (`DEFAULTS`), with their sources in `urban-heat/docs/ac_heat_energy.md`; a city overrides any of them under `ac.heat_energy` in its config. The earlier lookup from AC penetration to nighttime warming (Salamanca et al. 2014, whose percentages are air-conditioned floor-area shares at Phoenix extreme-heat loads, about ten times the warming per W m⁻² that city-scale studies support) remains available for sensitivity runs with `ac.waste_heat.method: lut`.

### EWS–AC overlap
Higher AC penetration reduces the residual mortality pool addressable by warnings. EWS efficacy is scaled downward as a function of population-weighted current-AC coverage on warning days.

### Vegetation–AC electricity co-benefit
Vegetation cooling reduces peak ambient temperatures, lowering AC energy demand ([Falchetta, De Cian & Lunghi 2026](https://doi.org/10.1016/j.eneco.2026.109311); config block `electricity_feedback`, default ~0.8% AC-electricity reduction per GVI point). This co-benefit is now integrated **directly into NB08's AC cost computation** — trees reduce `kwh_per_user` in the combined `AC + trees` scenario — and is reported as an explicit tree-owned interaction term, not silently subtracted from either policy's standalone cost (see [Cost-Benefit Analysis](Cost-Benefit-Analysis)).
