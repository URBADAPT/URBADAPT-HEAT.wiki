# Impact Functions

Age-specific heat-mortality impact functions translate **daily ambient temperature into a conditional probability of heat-attributable death** for each exposed age group.

---

## Calibration

Functions are implemented as anchor-point approximations to the age-differentiated European panel of [Burke et al. (2025)](https://doi.org/10.1038/s41591-024-03094-4), estimated from daily mortality and temperature records across >1,000 European locations using a two-stage meta-regression design.

This is a **literature-constrained approximation** — impact functions are not re-estimated from raw mortality records in URBADAPT-HEAT. Structural uncertainty in curve level and shape is therefore handled explicitly in the [uncertainty module](Uncertainty-Analysis).

---

## Dose-response function

The baseline dose-response relationship is a polynomial in daily mean 2 m temperature *T* (°C), restricted to operate above a reference temperature *T*_ref = 20°C:

$$D_a(T) = \max\!\left(0,\;\sum_{k=0}^{K}\beta_{a,k}(T - T_{\mathrm{ref}})^k\right)$$

where:
- *D*_a(*T*) is excess deaths per 100,000 population per day for age group *a*.
- β_a,k are age-group-specific polynomial coefficients fitted to the Burke (2025) anchor points.
- *T*_ref = 20°C — threshold below which no heat-attributable mortality is assumed.

The 65+ group has a dose-response roughly **20× steeper** than the working-age group at 40°C; the <15 group has the lowest sensitivity.

---

## Interface with CLIMADA

CLIMADA impact functions require mean damage degrees (mdd) in [0, 1]:

$$\mathrm{mdd}_a(T) = \mathrm{clip}\!\left(\frac{D_a(T)}{100{,}000},\; 0,\; 1\right)$$

---

## Annual scaling

Impact functions are adjusted for each target year to account for two modulating factors:

### 1. Baseline mortality scaling
Age-specific all-cause mortality rates evolve following SSP-consistent epidemiological transitions (WCDE life-table projections):

$$\mathrm{mdd}_{a,y}(T) = \frac{M^{\mathrm{base}}_{a,y}}{M^{\mathrm{base}}_{a,2020}} \cdot \mathrm{mdd}_a(T)$$

### 2. Air-conditioning attenuation
Current AC coverage attenuates the effective heat-mortality dose in the baseline:

$$\mathrm{mdd}^{\mathrm{eff}}_{a,y}(T,x) = \mathrm{mdd}_{a,y}(T) \cdot \mathrm{clip}\!\left(1 - \varepsilon_a\, c_y(x),\; 0,\; 1\right)$$

where:
- *c*_y(*x*) = local AC coverage fraction at grid cell *x* in year *y*.
- ε_a = age-specific AC efficacy parameter.

### Age-specific AC efficacy (ε_a)

| Age group | Conservative | Central | Optimistic |
|---|---|---|---|
| < 15 | — | 0.20 | — |
| 15–64 | — | 0.30 | — |
| 65+ | — | 0.40 | — |

For each target year and climate scenario, a distinct CLIMADA `ImpactFuncSet` is constructed with appropriately scaled mdd curves.

---

## Sensitivity dimensions

| Dimension | Values examined |
|---|---|
| Anchor-point level scaling | ±50% |
| Functional form | Polynomial (main) vs. convex power-law |
| Reference temperature *T*_ref | Multiple thresholds |
| Mortality displacement | Range of short-term displacement fractions |

See [Uncertainty Analysis](Uncertainty-Analysis) for full details.
