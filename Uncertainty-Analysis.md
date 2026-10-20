# Uncertainty Analysis

URBADAPT-HEAT addresses uncertainty through a combination of structural and parametric sensitivity analyses, targeting each major source of uncertainty in the modelling chain.

## Implementation

Uncertainty quantification runs in **NB09** (`09_uncertainty_0126_improved_fast.ipynb`), a thin wrapper around **`cityheat.nb09_improved_fast`**. Relative to the original March-2026 uncertainty workflow (`cityheat.nb09_improved`, kept untouched), the fast/improved variant adds:

- **spatially explicit daily raster modifiers** for tree cooling, instead of city-level scalars (AC waste heat enters as a mortality penalty per member, see below);
- **event-level warning-day logic** for EWS (warnings evaluated day-by-day rather than aggregated);
- **EWS CBA uncertainty outputs** alongside the impact-uncertainty outputs.

All results are written to `outputs_variants/<variant>/<city>/tables/uncertainty_improved_fast/`, leaving the original NB09 outputs unchanged.

### Design

Structural and parametric uncertainty are propagated **jointly** with a Latin Hypercube sample (SciPy quasi-Monte Carlo sampler). The production analysis uses **N = 128** draws (`NB09_N`; an N = 64 design with the same seed is the sample-size check). On the standard daily-mean track the design declares 57 input coordinates: 55 shared across the modelling chain plus two EWS trigger coordinates (target activation days and threshold-recalibration interval). Some coordinates are conditional on other sampled choices, so not all 57 are active in every draw.

### Central parity control

Before the LHS starts, NB09 evaluates the central configuration once, outside the LHS and PAWN, and checks it against the deterministic NB01–NB08 outputs: annual reference deaths, AC, tree and EWS avoided deaths, the 25-year CBA totals, and — for deaths-triggered EWS — the warning threshold and the warning days in each year. Any mismatch stops the run and is reported in `central_parity_<slug>_improved_fast.csv`. The threshold is read from NB06's `ews_threshold_deaths_<slug>_nb06.json` (see [Adaptation Pathways](Adaptation-Pathways#threshold-calibration)).

---

## Uncertainty dimensions

### 1. Impact function uncertainty
Source: the choice of age-specific heat-mortality dose-response family and its high-temperature extrapolation (see [Impact Functions](Impact-Functions)).

| Sensitivity dimension | Values examined |
|---|---|
| IF family | Masselot (main, city+age-specific) in the headline LHS; Burke polynomial / power-law in two separate IF-conditional LHS experiments of the same size |
| High-temperature extrapolation | Constant tail vs. log-linear tail (Masselot), sampled in the headline LHS; both carry the main family's variance treatment, so with the default `masselot_tail_varcorr` the pair is `masselot_varcorr` / `masselot_tail_varcorr` |
| Anchor-point level scaling | ±50% (Burke family) |
| Reference temperature *T*_ref | Multiple lower threshold choices (Burke family) |
| Mortality displacement | Range of short-term displacement fractions (gross → net conversion) |

### 2. Climate uncertainty
Propagated through the **low, central, and high warming-delta bands** from the hazard module:
- Low: P25 of GCM ensemble
- Central: P50 of GCM ensemble
- High: P75 of GCM ensemble

Each band generates a distinct set of annual T2M fields and corresponding mortality outcomes.

### 3. Parametric uncertainty
Sampled jointly in the LHS, including:
- AC efficacy ranges (ε_a conservative / central / optimistic)
- Vegetation cooling coefficients
- Tree maturity timelines
- EWS efficacy
- AC waste-heat temperature sensitivity *S* (`WH_SENS`, 0.01–0.035 K per W m⁻²) and household AC electricity on a day at full activity (`AC_KWH_FULL`, 10–20 kWh), which also sets the member's AC electricity cost
- Discount rate assumptions

### 4. EWS cost uncertainty
- Choice of cost model (per-capita vs. per-day formulation)
- Empirical range of EWS efficacy estimates from the literature
- These can yield materially different BCRs for the same mortality reduction; both are reported as sensitivity bounds.

### 5. Vulnerability projection uncertainty
- SSP scenario choice for long-run SVI evolution
- Diverging social-inequality trajectories generate different distributional profiles of avoided deaths
- Affects equity assessments and optimal targeting of spatially differentiated policies

### 6. Vegetation cooling and AC waste heat
- Vegetation cooling applied through **monthly cell-level cooling maps** scaled by policy intensity and maturity (preserves within-city spatial heterogeneity).
- AC waste heat is not added to the hazard field. Each member computes an aggregate waste-heat mortality penalty, as the deterministic run does, from its own sensitivity *S*, full-activity electricity, COP case, AC users and daily city-mean temperatures, including the +1 °C marginal-response branches (see [Adaptation Pathways](Adaptation-Pathways#ac-waste-heat-externality)).

---

## Global sensitivity analysis (PAWN)

The same LHS draws are propagated to annual heat-attributable mortality, the daily heat-death distribution, the 25-year cost-effectiveness of AC, trees and EWS, and the projected vulnerability indicators. **PAWN** distribution-based sensitivity indices are computed for each parameter and outcome with ten conditioning intervals; NB09 exports the minimum, mean, median, maximum and coefficient of variation of the Kolmogorov–Smirnov statistic, and the summary figures use the median.

### Annual heat-attributable mortality (N = 128, pilot cities)

Pooled across sampled target years, climate scenarios and model parameters:

| City | Median | P5–P95 |
|---|---|---|
| Athens | 613 | 399–1,004 |
| Rome | 488 | 303–836 |
| Lisbon | 169 | 110–285 |
| Copenhagen | 30.2 | 15.7–70.3 |

These distributions do not include the statistical uncertainty of the Masselot coefficients (the 1000 coefficient-simulation draws distributed with the Zenodo archive), whose propagation is planned for a future version.

---

## Reporting convention

- All main results are reported for the **central** climate and demographic scenario.
- Uncertainty bounds are reported as shaded bands or explicit low/central/high columns in result tables.
- Sensitivity runs are summarised in standardised diagnostic tables exported alongside main results.
- Output manifests record every configuration choice for full reproducibility.
