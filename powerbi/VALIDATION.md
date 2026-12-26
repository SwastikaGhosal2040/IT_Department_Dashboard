# Validation

The expected values were calculated from the CSVs in Python, separately from Power BI. The measures were then run in Power BI Desktop on 26 December 2026, and every value matched.

## Expected results from `measures.dax`

| Measure | Expected |
|---|---:|
| Actual, and Actual YTD | 858,418,988.84 |
| Plan, and Plan YTD | 810,951,355.08 |
| Variance | 47,467,633.76 |
| Variance % | 5.85% |
| Plan ex Admin | 894,996,311.91 |
| Variance ex Admin | -36,577,323.07 |
| Variance ex Admin % | -4.09% |
| LE1 | 809,426,468.96 |
| LE2 | 857,899,253.06 |
| LE3 | 866,977,981.38 |
| LE1 / LE2 / LE3 Error % | -5.71% / -0.06% / 1.00% |
| LE1 / LE2 / LE3 Forecast Error % | -7.41% / -0.13% / 1.91% |

## Data checks

- 166,216 fact rows.
- 0 orphan keys and 0 duplicate dimension keys across all 7 relationships.
- All ID values are whole numbers.

## Report interaction checks

Tested in Power BI Desktop on 27 December 2026. Each filter was compared with totals calculated from the CSVs.

| Check | Actual | Plan | Result |
|---|---:|---:|---|
| Region = Europe | $111.8M | $104.7M | Match; the filter also carries over to page 2 |
| IT Area = Governance | $48.2M | $50.0M | Match |
| Business Area = Infrastructure | $255.3M | $176.8M | Match |
| Month = March | $72.2M | $70.4M | Match |
| Drill through on Infrastructure | $249.9M | $168.9M | Match; the back arrow returns to page 1 |

## Findings behind the README observations

### 1. The overspend comes from a negative plan line

The Administrative cost group has a plan of -$84.0M and no actuals. Without it, IT spent $858.4M against $895.0M: **$36.6M (4.1%) under plan**, not $47.5M over.

| | Actual | Plan | Variance |
|---|---:|---:|---:|
| Infrastructure, as reported | $249.9M | $168.9M | +$81.1M (+48.0%) |
| Infrastructure, without Administrative | $249.9M | $241.8M | +$8.1M (+3.4%) |

$48.7M of the negative plan sits with one VP, Drew Judsen, in Core Infrastructure. The data does not say what the line is. It could be a savings target that was never allocated, or credits posted elsewhere. **Ask finance before presenting an overspend or recommending an Infrastructure spend review.** Show both views on page 1.

### 2. LE2 is not proven to be the best forecast

The estimates already contain actual months, so full-year error flatters them. LE2 matches Actual through September (apart from a small March difference), LE3 through June, and LE1 roughly through March. LE2 therefore contains more actuals than LE3; check with finance that the labels are in the right order.

LE2's October-December total is only 0.1% off because errors cancel: it was too high in October and November, then 18.3% too low in December. All three estimates missed December by 18-25%.

### 3. Jim Wheeler's -$85.9M is a reallocation

It comes from -$125.3M of "Adjustments", offset exactly by adjustments under Sara Berg (+$105.4M), Brian Jinx (+$17.7M) and Clark Kent (+$2.1M). The net is zero. On the Accountability page, show these four together or add a note, because their individual variances are misleading.

### 4. The overspend is concentrated in a few sub-areas

Shares are of the total over-plan variance, adding up only the sub-areas that finished over plan (38 sub-areas have data).

| | Sub-areas over plan | Total over plan | Top 3 | Top 3 share |
|---|---:|---:|---|---:|
| As reported | 17 | $99.5M | Core Infrastructure ($51.0M), Networking ($21.8M), Productivity ($9.7M) | 83% |
| Without Administrative | 16 | $30.3M | Networking ($9.2M), Productivity ($7.7M), SSO ($2.5M) | 64% |

All of these sub-areas are in the Infrastructure IT area. Core Infrastructure drops from first to fourth ($2.3M) without the Administrative line.

### 5. Other checked figures

- VPs over plan: 33 of 58, or 26 counting only VPs with a plan.
- Total variance is +$47.5M (+5.9%) after rounding.
- The Services business area was over plan as reported (+$1.9M, +5.5%), but 7.0% under without Administrative.

The December spike does hold up: even without Administrative, December was $21.8M over plan.
