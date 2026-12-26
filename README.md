# 04 · IT Department Spend Dashboard

**Module:** Power BI  **Dataset:** [Microsoft IT Spend Analysis sample](https://github.com/microsoft/powerbi-desktop-samples/blob/main/powerbi-service-samples/IT%20Spend%20Analysis%20Sample-no-PV.xlsx), data © obviEnce  **Column profile:** [DATA_PROFILE.md](DATA_PROFILE.md)

---

## 1. Project description

**Business context.** The CIO of a global company must explain the year's IT spending to the CFO: did IT stay within its plan, which areas overspent, who is accountable, and how good were the mid-year forecasts? Spending is tracked against a **Plan** and three **Latest Estimates (LE1–LE3)** made during the year.

**Objective.** Build a multi-page Power BI report on a star-schema model that compares Actual vs Plan, drills from IT Area down to VP and department, and measures forecast accuracy.

**Stakeholders.** CIO, CFO / finance controllers, VPs who own cost centres.

**Key questions**
1. What is total actual IT spend against plan? What are the variance and variance %?
2. Which IT areas, business areas, regions and cost groups overspent?
3. In which months did the overspend happen?
4. Which VPs and departments are over or under budget?
5. How accurate was each forecast (LE1, LE2, LE3) over the months it actually forecast?

## 2. Dataset: a star schema (8 CSVs exported from the workbook's Power Pivot model)

| Table | Rows | Key | Columns |
|---|---|---|---|
| **`Fact.csv`** | 166,216 | (fact) | `Date, Value, Department, Cost Element ID, Country/Region ID, Business Area ID, IT Sub Area ID, Scenario ID` |
| `Date.csv` | 48 | `Date` | `Year, Period, Month` (2011–2014) |
| `Department.csv` | 471 | `Department` | `VP` (63 VPs) |
| `Cost_Element.csv` | 253 | `Cost Element ID` | `Cost element name, Cost Element Group` (7), `Cost Element Sub Group` (25) |
| `Country_Region.csv` | 52 | `Country/Region ID` | `Country/Region, Sales Region` (6) |
| `Business_Area.csv` | 7 | `Business Area ID` | `Business Area` |
| `IT_Area.csv` | 40 | `IT Sub Area ID` | `IT Area` (5), `IT Sub Area` |
| `Scenario.csv` | 5 | `Scenario ID` | Actual, Plan, LE1, LE2, LE3 |

`IT_Spend_Analysis_Sample.xlsx` is the untouched original (its data is in Power Pivot, so it looks empty in plain Excel).

---

## 3. Data cleaning (Power Query)

The full scripts are in [powerbi/POWER_QUERY.md](powerbi/POWER_QUERY.md).

| # | Step | Why |
|---|---|---|
| 1 | Load the CSVs except `Date.csv`; **promote headers** | A daily `Calendar` table replaces `Date.csv` (step 6) |
| 2 | Change every `… ID` column and `Department` to **Whole Number** | They were exported as `5.0`; relationships fail on text or decimal mismatches |
| 3 | `Date` → Date type in Fact | |
| 4 | Check for orphan keys: merge Fact with each dimension (Left Anti join) | **0 orphans.** Every fact row matches a dimension |
| 5 | Check duplicate keys in dimensions (Group By key → count > 1) | **0 duplicates.** Dimension keys must be unique for 1:* relationships |
| 6 | Create a daily `Calendar` table for 2014 | `Date.csv` has only the first day of each month, but a Power BI date table needs every day. **All facts fall in 2014** |
| 7 | Keep negative `Value`s | Credits and reversals are real accounting entries. Don't delete them |
| 8 | Rename columns to business-friendly names; hide the ID columns in Report view | Clean field list |
| 9 | Sort `Calendar[Month]` by `Month No` | Months sort Jan → Dec, not alphabetically |

**Model view.** Create 7 one-to-many, single-direction relationships from each dimension to `Fact`. Mark `Calendar` as the date table.

---

## 4. Analysis (EDA in Power BI)

**DAX measures.** The full set is in [powerbi/measures.dax](powerbi/measures.dax), ready to paste into DAX query view. The main ones:
```DAX
Actual               = CALCULATE(SUM('Fact'[Value]), 'Scenario'[Scenario] = "Actual")
Plan                 = CALCULATE(SUM('Fact'[Value]), 'Scenario'[Scenario] = "Plan")
Variance             = [Actual] - [Plan]
Variance %           = DIVIDE([Variance], ABS([Plan]))   -- ABS: some plan lines are negative
Variance ex Admin    = CALCULATE([Variance], KEEPFILTERS('Cost Element'[Cost Element Group] <> "Administrative"))
Actual YTD           = TOTALYTD([Actual], 'Calendar'[Date])
LE2                  = CALCULATE(SUM('Fact'[Value]), 'Scenario'[Scenario] = "LE2")   -- same pattern for LE1, LE3
LE2 Error %          = DIVIDE([LE2] - [Actual], ABS([Actual]))
LE2 Forecast Error % = CALCULATE([LE2 Error %], KEEPFILTERS('Calendar'[Month No] >= 10))   -- LE1 from month 4, LE3 from month 7
```

**Page 1 – Executive overview:** KPI cards (Actual, Plan, Variance, Var %); monthly Actual vs Plan line; **waterfall** of variance by IT Area. Show the variance **with and without** the Administrative cost group.
**Page 2 – Where the money goes:** treemap of Cost Element Group › Sub Group; bar of the ten largest countries (Power BI maps need a sign-in or a changed security setting); bar by Business Area; decomposition tree (Variance → IT Area → Sub Area → Cost Element).
**Page 3 – Accountability:** matrix VP › Department with Actual, Plan, Var %, conditional formatting (red = over), Top-N filter. Add a note on the offsetting adjustments (observation 7).
**Page 4 – Forecast accuracy:** clustered column of LE1, LE2, LE3, Plan vs Actual; full-year error % and forecast-months error % per LE.
**Interactivity:** slicers (Region, IT Area, Business Area, Month), drill-through IT Area → detail page, tooltips with Var %, bookmarks for "Plan with and without Administrative".

---

## 5. Testing

Expected values for every measure are in [powerbi/VALIDATION.md](powerbi/VALIDATION.md).

**A. Model and measure validation**

| Test | How | Pass condition |
|---|---|---|
| Totals reconcile | Card `[Actual]` vs `SUM` of Value where Scenario ID = 1 in Power Query | Equal (**858.4 M**) |
| Scenarios are never mixed | Table visual with no Scenario filter: `SUM(Value)` ≈ 4.2 B is a **wrong** number | Every measure filters Scenario |
| Relationships work | Slice by IT Area; the total of rows equals the grand total | Equal |
| No blank dimension members | A visual by each dimension shows no "(Blank)" | No blanks |
| Time intelligence | `Actual YTD` in December = full-year Actual | Equal |
| Cross-check in Excel | Pivot the CSVs and compare 3 numbers | Match |

**B. Analytical checks**
- Is the variance concentrated? A Pareto of variance by IT Sub Area shows what % of overspend comes from the top 3 sub-areas. Run it with and without the Administrative cost group. **Result:** yes. The top 3 sub-areas make up **83%** of all over-plan variance as reported, and **64%** without Administrative (details in [VALIDATION.md](powerbi/VALIDATION.md)).
- Forecast-accuracy test: compare each LE only over the months it forecast. Full-year error is flattering because each LE already contains actual months.

---

## 6. Observations (from this data)

1. **The headline overspend depends on one plan line.** Actual was **$858.4 M** against a Plan of **$811.0 M**: **+$47.5 M (+5.9%)**. But the *Administrative* cost group has a **−$84.0 M plan and no actuals**. Without it, the plan is $895.0 M and IT finished **$36.6 M (4.1%) under**. The data does not explain the line, so finance must confirm what it is.
2. **By IT area:** Infrastructure spent $249.9 M against $168.9 M planned (+$81.1 M, +48%), but **$73.0 M of that gap is the Administrative line**. Without it, Infrastructure was **+$8.1 M (+3.4%)** over. It is the only area over plan either way.

   | IT area | Variance | Without Administrative |
   |---|---:|---:|
   | Infrastructure | +$81.1 M (+48.0%) | +$8.1 M (+3.4%) |
   | Functional | −$24.5 M (−8.4%) | −$27.7 M (−9.4%) |
   | BU Support | −$6.5 M (−2.5%) | −$8.0 M (−3.1%) |
   | Governance | −$1.8 M (−3.7%) | −$3.6 M (−6.9%) |
   | Enablement | −$0.8 M (−1.8%) | −$5.5 M (−11.5%) |

3. **By business area:** Infrastructure (+$78.5 M, +44%) and Services (+$1.9 M, +5.5%) were over. Without Administrative, Infrastructure falls to +$5.5 M (+2.2%) and Services moves to 7.0% under.
4. **Year-end spike:** December was **+$29.3 M (+45%)** over plan, and still **+$21.8 M (+30%)** over without Administrative. January was well under plan (−27%). May (+12.7%), September (+11.3%) and November (+15.1%) also look over plan, but without Administrative they are close to it (+1.9%, −0.3% and +2.9%).
5. **By region:** Europe was over plan (+$7.1 M, +6.8%). The USA shows +$43.0 M (+6.3%), but the whole Administrative line sits there; without it the USA was **$41.1 M (5.4%) under**. Latin America and Canada were both 13% under. Africa & Asia has $0.2 M of actuals with **no plan at all**.
6. **No forecast saw December coming.** Full-year errors were LE1 −5.7%, LE2 −0.1% and LE3 +1.0%, but each estimate already contains actual months: LE1 roughly through March, LE3 through June and LE2 through September (apart from a small March difference). Over the months each one forecast, the errors were LE1 −7.4%, LE2 −0.1% and LE3 +1.9%. LE2's small error comes from too-high October and November forecasts cancelling out a too-low December. All three were **18–25% too low in December**.
7. **Accountability:** 33 of the 58 VPs finished over plan, or 26 counting only VPs with a plan. Jim Wheeler's **−$85.9 M actual** comes from a −$125.3 M adjustment that is offset exactly under Sara Berg (+$105.4 M), Brian Jinx (+$17.7 M) and Clark Kent (+$2.1 M). It nets to zero, so their individual variances are misleading.
8. **Data questions for finance:** what the −$84.0 M Administrative plan represents, why some VPs have actuals with no plan, and whether LE2 and LE3 are labelled in the right order, since LE2 contains more actual months.

## 7. Recommendations

1. **Confirm the −$84.0 M Administrative plan line with finance first.** It decides whether IT was over or under plan. Until then, report both views.
2. **Investigate December:** find what drove the spike and whether it was planned work, late invoices or year-end spending, then consider approval for large Q4 spend.
3. **Judge forecasts only on the months they forecast,** and focus on improving the December estimate. Don't adopt LE2 as the official checkpoint on this evidence.
4. **Fix planning gaps:** every cost centre with actuals (Africa & Asia, VPs with no plan) must have a plan line.
5. **Show offsetting adjustments together** on the Accountability page so no VP is judged on a reallocation.
6. **Hold off on an Infrastructure spend review or moving under-spend** from Functional and BU Support until the Administrative line is explained.

## 8. Deliverables

- **[IT_Spend_Dashboard.pbix](IT_Spend_Dashboard.pbix):** 4 pages plus an IT Area drill-through page. To refresh it on another computer, set the `DataFolder` parameter to your own `data` folder (**Transform data > Edit parameters**).
- **[CFO_Brief.docx](CFO_Brief.docx):** 1-page brief for the CFO.

### Executive overview
![Executive overview: actual, plan and variance, with and without the Administrative plan line](screenshots/1-executive-overview.jpg)

### Where the money goes
![Where the money goes: spend by cost group, country and business area, and a variance breakdown](screenshots/2-where-the-money-goes.jpg)

### Accountability
![Accountability: actual against plan by VP, and the ten largest variances](screenshots/3-accountability.jpg)

### Forecast accuracy
![Forecast accuracy: estimates against actual by quarter and month, with error rates](screenshots/4-forecast-accuracy.jpg)

### IT Area detail (drill-through, showing Infrastructure)
![IT Area detail: Infrastructure variance by sub area, month and cost group](screenshots/5-it-area-detail.jpg)

**Required attribution on report pages:** "Data provided by obviEnce (www.obvience.com). obviEnce ©".
