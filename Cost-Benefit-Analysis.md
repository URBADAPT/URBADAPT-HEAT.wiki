# Cost-Benefit Analysis

The CBA module (**NB08**, `08_CBA_0126.ipynb`) integrates all three adaptation modules on a common **25-year discounted horizon** (3% annual discount rate). Present-value costs and benefits are computed separately for each standalone policy and for explicit combined scenarios.

## Hazard track

NB08 reads the active hazard track via `HAZARD_TRACK` (defaulting to Track B where the city config enables `extreme_hazard`). All CBA outputs are interpreted within the selected track. For **Track-A** cities (Rome, Athens, Lisbon) the standard daily-mean workflow drives the policy analysis. For **Track-B** cities (Copenhagen) the extreme-event workflow is the policy-analysis track, while the standard track is kept only for cross-city comparability with policies disabled.

---

## Benefits

Benefits are measured as **heat-attributable deaths avoided annually** relative to the current-AC baseline:

1. Mortality results at the four anchor years (2020, 2030, 2040, 2050) are **linearly interpolated** across all intervening years to produce annual benefit streams.
2. For vegetation, avoided deaths are scaled by a **tree maturity function** so that benefit timing tracks the biological development of planted stock.
3. **Gross avoided deaths → net avoided deaths** via mortality displacement factors.
4. Optionally weighted by residual life expectancy to produce **life-years saved**.

---

## Costs

Costs are year-specific and **incremental** (attributable to the policy above the no-intervention trajectory):

| Policy | Cost components |
|---|---|
| AC | CAPEX + annual maintenance + electricity (daily household rule, see [Adaptation Pathways](Adaptation-Pathways#ac-electricity-use)); CAPEX is the largest component in the pilot cities |
| Trees | CAPEX (distributed linearly over 25 years) + annual maintenance (scaled by maturity profile) |
| EWS | Per-capita per-warning-day operational cost (very low relative to other options) |

### Standalone vs. combined bookkeeping

NB08 keeps standalone policy rows standalone and reports interactions explicitly, rather than silently folding co-benefits into either policy:

| Row | Meaning |
|---|---|
| `AC (NET)` | Standalone AC policy: CAPEX + maintenance + electricity, **minus the standalone waste-heat penalty**, with no tree discount |
| `AC (NET + trees)` | Explicit combined scenario: same AC policy but with lower operating cost because trees reduce `kwh_per_user`, and a reduced incremental waste-heat penalty |
| `Trees (base O&M)` | Standalone tree policy on direct health benefits only |

The **AC waste-heat penalty** is subtracted from AC benefits as an incremental negative cost (only the **incremental** penalty from policy-added users is charged). A marginal interaction correction factor **λ_y** scales that incremental penalty in the combined scenario: it is the mean daily AC electricity weight *e*(*T*)/*e*<sub>full</sub> on the tree-cooled city-mean temperature divided by the same mean on the base temperature, computed at the anchor years and interpolated. It corrects the policy margin only and does not re-solve background waste heat from existing AC users (mean λ_y is 0.93 in Lisbon and 0.99–1.00 in the other pilot cities, so the omitted background term is small). Because waste heat is spread over the built-up area as one city-wide warming, the offset does not depend on where the AC units are: trees reduce it only by lowering the city-mean temperature and hence AC electricity, so there is no offset on days at full activity (city-mean *T* at or above *t*<sub>full</sub> = 25 °C) or where the greening has no retained cooling coefficient (Local Climate Zone-months without a significant estimate).

The **vegetation → AC electricity co-benefit** ([Falchetta, De Cian & Lunghi 2026](https://doi.org/10.1016/j.eneco.2026.109311); config block `electricity_feedback`) is integrated directly into NB08's AC cost computation: trees lower AC electricity demand per user, reducing the AC operating cost in the combined `AC + trees` scenario. It is reported as a **tree-owned co-benefit** (on both current-AC users and all AC users in the combined scenario), not silently subtracted from either policy's standalone cost.

---

## Equity assessment

Mortality benefits are stratified by:
- Quintiles of the composite SVI surface (both equal-area and population-weighted).
- **Public vs. private cost** separation — AC costs fall on private households; trees and EWS on public budgets.

**Drivers of the targeting results.** AC attenuation is linear in coverage, so a roll-out avoids exactly Σ<sub>k</sub> *A*<sub>k</sub> Δ*c*<sub>k</sub>, with *A*<sub>k</sub> the deaths avoided per unit of coverage in AC zone *k*. With the same added users under both policies, the relative change in deaths avoided from income targeting equals the share of added users placed in different zones times the gap in deaths avoided per added user between the zones that gain and those that lose users; the equity gain decomposes the same way, with the share of *A* falling in the two most vulnerable SVI quintiles. The change in deaths avoided counts all cells, as the city totals do; the equity share counts the cells with an SVI quintile. For greening, the uniform catch-up allocates each region's canopy deficit and the SVI-weighted variant spreads the same total in proportion to SVI, so the weighted allocation is more progressive exactly when ρ(deficit, SVI) × CV(deficit) < CV(SVI) (with every region below the target). `visual_items/multi_city/targeting_drivers.py` computes both decompositions.

---

## Budget optimisation

URBADAPT-HEAT identifies **Pareto-efficient adaptation portfolios** across the three policy options:

1. Linear combinations of the three policy scales are evaluated on a grid: steps of 0.02 at the reference budget of €1.5 billion, and 0.04 across eight budgets from €0.5 to 2.0 billion.
2. The **Pareto frontier** is identified in (avoided deaths, present-value cost) space.
3. **Incremental cost-effectiveness ratios (ICERs)** are reported for transitions along the frontier.
4. Sensitivity of the optimal mix to budget level and discount rate is reported.

In the budget figure (`<slug>_budget_optimization.png`) the budget panels start at €0.75 billion (`cba.budget_axis_min_eur`), and the maximum-benefit, best-€-per-death and Pareto-frontier series use colours distinct from the trees/AC/EWS colours. Where two options have nearly the same cost per avoided death (in Rome, trees and AC differ by about 1 %), many splits between them come within 0.5 % of the maximum benefit, so the grid's split between those two is not a robust result.

### Typical cost-effectiveness ranking

| Policy | Cost-effectiveness | Notes |
|---|---|---|
| EWS | Most cost-effective | Very low operational cost; dominates at low budgets |
| Trees | Intermediate | Higher CAPEX/death but co-benefits (equity, amenity, cooling) not fully captured in mortality-only metric |
| AC | Large absolute benefit at full scale | About 140–590 avoided deaths over 25 years in the Mediterranean pilots; CAPEX is the largest cost component |

EWS alone lies on the Pareto-efficient frontier; full-scale trees or AC alone lie below it, because adding EWS to either avoids many more deaths at little extra cost.

---

## Output indicators

| Indicator | Description |
|---|---|
| Avoided deaths (gross/net) | Annual and cumulative over 25 years |
| Life-years saved | Net avoided deaths × residual life expectancy |
| PV cost | Total discounted cost over 25 years |
| NPV | PV benefits − PV costs (benefits monetised via VSL or cost-per-QALY) |
| BCR | Benefit-cost ratio |
| Cost per avoided death | PV cost / net avoided deaths |
| Cost per life-year saved | PV cost / life-years saved |
| ICER | Incremental cost per additional unit of health benefit |
| SVI-stratified benefits | Avoided deaths by vulnerability quintile |
