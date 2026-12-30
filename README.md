<div align="center">

# Scenario-Based P&L Forecasting in Excel

**Financial Planning & Analysis (FP&A) · Financial Modeling · Scenario Analysis · Variance Reporting**

A formula-driven five-year income statement model for **Sample Inc.**, built to evaluate growth assumptions, expense drivers, profitability and forecast performance.

[View Excel Workbook](./PL_Forecast_Solved.xlsx) · [Forecast Results](#five-year-pl-forecast) · [Variance Analysis](#actual-vs-forecast-variance) · [Model Limitations](#data-quality-and-model-limitations)

</div>

---

## Executive Summary

The project uses 2023–2025 classroom financial data to project the 2026–2030 profit and loss statement under three revenue-growth scenarios: Best, Base and Worst.

| Historical period | Forecast horizon | Growth scenarios | Workbook sheets |
|:---:|:---:|:---:|:---:|
| 2023–2025 | 2026–2030 | 3 | 5 |

### Base-case financial highlights

| Metric | 2026E | 2030E |
|---|---:|---:|
| Revenue | 5,977.75 | 7,216.96 |
| Gross profit | 2,231.09 | 2,720.58 |
| Operating income | 826.43 | 1,039.59 |
| Net income | 543.50 | 692.72 |
| Net profit margin | 9.09% | 9.60% |

**Key takeaway:** In the Base case, forecast revenue increases by 20.73% and net income by 27.45% between 2026 and 2030. However, supplied 2026 actual gross profit is 10.36% below its Base-case forecast.

All monetary figures use classroom USD units, with no additional scaling assumed. The data is educational, not an actual company's audited financial statements.

![Executive summary showing the selected Base scenario, financial projections and available 2026 variance](./01-project-summary.png)

## Contents

- [Business objectives](#business-objectives)
- [Workbook architecture](#workbook-architecture)
- [Historical financial analysis](#historical-financial-analysis)
- [Scenario assumptions](#scenario-assumptions)
- [Forecast methodology](#forecast-methodology)
- [Five-year P&L forecast](#five-year-pl-forecast)
- [Scenario comparison](#scenario-comparison)
- [Actual vs. forecast variance](#actual-vs-forecast-variance)
- [Business insights and recommendations](#business-insights-and-recommendations)
- [Data quality and model limitations](#data-quality-and-model-limitations)
- [How to use the workbook](#how-to-use-the-workbook)
- [Skills demonstrated](#skills-demonstrated)
- [Author](#author)

## Business Objectives

- Analyze historical revenue growth and operating expense ratios.
- Build a connected five-year P&L forecast from revenue and cost drivers.
- Evaluate alternative growth assumptions using a scenario selector.
- Calculate gross profit, operating income, pre-tax income, income tax and net income.
- Compare available actuals against the selected forecast and identify unfavorable variances.
- Document source-data inconsistencies and distinguish known results from missing inputs.

## Workbook Architecture

| Worksheet | Purpose |
|---|---|
| Project | Executive summary and scenario selector |
| Historical | 2023–2025 reported income statements, financial ratios and reconciliation checks |
| Assumptions | Editable scenario adjustment, historical averages, expense ratios and tax inputs |
| Forecast | Formula-driven 2026–2030 income statement and margins |
| Variance | 2026 actual vs. selected forecast, P&L impact and reconciliation bridge |

### Model Data Flow

```mermaid
flowchart LR
    H[Historical financial data] --> A[Forecast assumptions]
    P[Scenario selector] --> A
    A --> F[Five-year P&L forecast]
    F --> V[Actual vs. forecast]
    X[Available 2026 actuals] --> V
    F --> S[Executive summary]
    V --> S
```

## Historical Financial Analysis

![Historical income statements, ratios and reconciliation checks](./02-historical-analysis.png)

| Income statement item | 2023A | 2024A | 2025A |
|---|---:|---:|---:|
| Revenue | 5,210.00 | 5,435.00 | 5,710.00 |
| Cost of goods sold | 3,345.00 | 3,350.00 | 3,551.00 |
| Gross profit | 1,865.00 | 2,085.00 | 2,159.00 |
| SG&A expense | 850.00 | 870.00 | 900.00 |
| R&D expense | 400.00 | 420.00 | 400.00 |
| Operating income as shown | 1,250.00 | 1,290.00 | 1,300.00 |
| Other expense | 50.00 | 50.00 | 50.00 |
| Pre-tax income as shown | 1,200.00 | 1,240.00 | 1,250.00 |
| Income tax as shown | 228.00 | 186.00 | 147.00 |
| Net income as shown | 973.00 | 1,054.00 | 1,103.00 |
| Revenue growth | N/A | 4.32% | 5.06% |

Historical revenue rises from 5,210 to 5,710, and the COGS-to-revenue ratio falls from 64.20% in 2023 to 62.19% in 2025.

### Historical Reconciliation

The workbook deliberately preserves the classroom source figures, including subtotals that do not reconcile. The following checks compare the source-reported subtotals with the arithmetic of their displayed components.

| Reconciliation | 2023A | 2024A | 2025A |
|---|---:|---:|---:|
| Operating income as shown | 1,250.00 | 1,290.00 | 1,300.00 |
| Calculated gross profit − SG&A − R&D | 615.00 | 795.00 | 859.00 |
| Difference | 635.00 | 495.00 | 441.00 |
| Net income difference vs. shown pre-tax income less tax | 1.00 | 0.00 | 0.00 |

Gross profit reconciles for all three historical years. Reported pre-tax income also reconciles against reported operating income less other expense. The 2023 reported net income exceeds its displayed pre-tax income less tax by 1.00.

> **Comparability note:** Forecast operating income is calculated from the listed expense components, rather than from the inconsistent historical operating income. Directly comparing reported historical net income or operating income with forecast values could be misleading without reconciling the historical data first.

## Scenario Assumptions

![Best, Base and Worst growth assumptions with shared expense drivers](./03-scenario-assumptions.png)

The Case ID in the Project worksheet selects the active scenario:

| Case ID | Scenario | Growth assumption |
|:---:|---|---|
| 1 | Best | Base growth + 2 percentage points |
| 2 | Base | Rolling two-year average |
| 3 | Worst | Base growth − 2 percentage points |

The adjustment is editable in the Assumptions sheet. The default saved case is **Base**.

| Driver | 2026E | 2027E | 2028E | 2029E | 2030E |
|---|---:|---:|---:|---:|---:|
| Best revenue growth | 6.69% | 6.87% | 6.78% | 6.83% | 6.81% |
| Base revenue growth | 4.69% | 4.87% | 4.78% | 4.83% | 4.81% |
| Worst revenue growth | 2.69% | 2.87% | 2.78% | 2.83% | 2.81% |
| COGS / revenue | 62.68% | 62.17% | 62.34% | 62.40% | 62.30% |
| SG&A / revenue | 16.03% | 15.93% | 15.91% | 15.96% | 15.93% |
| R&D / revenue | 7.47% | 7.40% | 7.29% | 7.39% | 7.36% |

Other expense is fixed at **50.00 per year** and the forecast tax rate at **30%** by default. Expense ratios, other expense and tax assumptions are shared across scenarios. The scenario selector changes revenue growth only.

Base growth uses the two preceding growth rates, incorporating prior forecasts as the model moves forward. Expense-to-revenue ratios use rolling three-year averages, also incorporating previous modeled ratios when needed. Full-precision rates are used in calculations; the table shows rounded values.

## Forecast Methodology

| Financial metric | Model logic |
|---|---|
| Revenue | Prior-year revenue × (1 + active growth rate) |
| COGS | Revenue × COGS-to-revenue ratio |
| Gross profit | Revenue − COGS |
| SG&A expense | Revenue × SG&A-to-revenue ratio |
| R&D expense | Revenue × R&D-to-revenue ratio |
| Operating income | Gross profit − SG&A − R&D |
| Pre-tax income | Operating income − other expense |
| Income tax | Pre-tax income × forecast tax rate |
| Net income | Pre-tax income − tax |
| Gross margin | Gross profit / revenue |
| Operating margin | Operating income / revenue |
| Net margin | Net income / revenue |

The 2026 forecast starts from 2025 historical revenue; subsequent years compound from the previous forecast year.

### Representative Excel Formulas

```excel
=CHOOSE($B$7,B11,B12,B13)
=AVERAGE(Historical!C17:D17)
=Historical!D6*(1+Assumptions!B10)
=B6*Assumptions!B15
=B6-B7
=B8-SUM(B9:B10)
=B11-B12
=B13*Assumptions!B20
=B13-B14
```

These examples come from the Assumptions and Forecast worksheets. The workbook uses cross-sheet references so forecast results and variance reporting update when input assumptions change and Excel recalculates.

## Five-Year P&L Forecast

![Five-year Base-case formula-driven income statement, 2026–2030](./04-five-year-pl-forecast.png)

### Base-Case Projected Income Statement

| Metric | 2026E | 2027E | 2028E | 2029E | 2030E |
|---|---:|---:|---:|---:|---:|
| Revenue | 5,977.75 | 6,269.14 | 6,568.92 | 6,886.08 | 7,216.96 |
| COGS | 3,746.66 | 3,897.39 | 4,095.36 | 4,296.66 | 4,496.37 |
| Gross profit | 2,231.09 | 2,371.75 | 2,473.56 | 2,589.42 | 2,720.58 |
| SG&A | 958.11 | 998.82 | 1,044.94 | 1,098.74 | 1,149.80 |
| R&D | 446.55 | 463.98 | 479.02 | 508.73 | 531.19 |
| Operating income | 826.43 | 908.95 | 949.60 | 981.95 | 1,039.59 |
| Other expense | 50.00 | 50.00 | 50.00 | 50.00 | 50.00 |
| Pre-tax income | 776.43 | 858.95 | 899.60 | 931.95 | 989.59 |
| Income tax | 232.93 | 257.68 | 269.88 | 279.59 | 296.88 |
| Net income | 543.50 | 601.26 | 629.72 | 652.37 | 692.72 |
| Gross margin | 37.32% | 37.83% | 37.66% | 37.60% | 37.70% |
| Operating margin | 13.83% | 14.50% | 14.46% | 14.26% | 14.40% |
| Net margin | 9.09% | 9.59% | 9.59% | 9.47% | 9.60% |

Base-case revenue grows at approximately **4.80% CAGR** from 2025 to 2030. Forecast net margin improves by approximately 0.51 percentage points from 2026 to 2030, though it does not increase monotonically across all years.

Numbers are rounded for presentation, so displayed subtotals may differ slightly from the sum of rounded components.

## Scenario Comparison

The following 2030 outcomes were calculated using the workbook's full-precision scenario growth rates and common cost drivers.

| Scenario | Revenue | Operating income | Net income | Net margin |
|---|---:|---:|---:|---:|
| Best | 7,932.42 | 1,142.65 | 764.86 | 9.64% |
| Base | 7,216.96 | 1,039.59 | 692.72 | 9.60% |
| Worst | 6,554.08 | 944.11 | 625.87 | 9.55% |

The Best growth assumption generates higher modeled earnings than Base or Worst. Because expense ratios and taxes remain unchanged across scenarios, the comparison isolates the effect of growth assumptions rather than a complete multi-driver stress test.

These are conditional forecasts, not probabilities or guaranteed outcomes.

## Actual vs. Forecast Variance

![2026 actual versus Base-case forecast showing unfavorable revenue, COGS and gross profit variances](./05-actual-vs-forecast-variance.png)

### Available 2026 Classroom Actuals

| Metric | Base forecast | Actual | Actual − forecast | Variance % | P&L impact |
|---|---:|---:|---:|---:|---|
| Revenue | 5,977.75 | 5,800.00 | -177.75 | -2.97% | Unfavorable |
| COGS | 3,746.66 | 3,800.00 | +53.34 | +1.42% | Unfavorable |
| Gross profit | 2,231.09 | 2,000.00 | -231.09 | -10.36% | Unfavorable |
| Other expense | 50.00 | 50.00 | 0.00 | 0.00% | On plan |
| Gross margin | 37.32% | 34.48% | -2.84 pp | — | Unfavorable |

Absolute variance is actual minus forecast. Percentage variance divides that difference by the absolute forecast value when a valid nonzero forecast is available. Expense increases are classified as unfavorable; revenue and profit increases are classified as favorable.

Gross margin differences are measured in **percentage points**, not relative percentage changes.

### Gross Profit Variance Bridge

| Driver | Gross profit impact |
|---|---:|
| Revenue below forecast | -177.75 |
| COGS above forecast | -53.34 |
| Total gross profit variance | **-231.09** |

The workbook's bridge reconciliation difference is zero. The arithmetic explains the gross profit shortfall, but does not identify its underlying operational causes.

Actual SG&A, R&D and income tax were not supplied. Consequently, actual operating income, pre-tax income and net income cannot yet be determined. The workbook reports these results as unavailable instead of treating the missing expenses as zero.

## Business Insights and Recommendations

| Finding | Recommended next step |
|---|---|
| Actual revenue is 2.97% below the Base forecast | Investigate demand, sales volume and pricing drivers; collect segment-level data before attributing causes. |
| Actual COGS exceeds forecast by 1.42% | Review procurement costs, product mix and unit economics. |
| Actual gross profit is 10.36% below forecast | Reassess revenue and cost assumptions together, monitoring gross margin as well as revenue. |
| 2030 projected net income ranges from 625.87 to 764.86 | Use the scenario range for planning; test expense and tax risks separately if needed. |
| Historical operating income does not reconcile | Validate historical expense and profit data before drawing historical-to-forecast profitability conclusions. |
| Actual operating expenses and taxes are missing | Collect the missing actuals before assessing final profitability and net income variance. |

## Data Quality and Model Limitations

- **Source:** Data Analyst Batch 2625, Class 23 recording (8 July 2026), as documented in the workbook. The case uses classroom USD units.
- Historical financial subtotals are preserved as presented in the source. Three operating income values and the 2023 net income do not fully reconcile with their displayed components.
- Forecast figures use component-based formulas. Historical-to-forecast comparisons of reported earnings require reconciliation first.
- Actual 2026 revenue, COGS and other expense are supplied; gross profit is calculated. Actual operating expenses and taxes are missing.
- Only three years of historical data are available. Rolling averages are simple planning assumptions, not a validated statistical forecast.
- Best and Worst modify revenue growth only; cost ratios and tax assumptions remain shared.
- The simplified tax calculation applies the selected rate directly to pre-tax income, without modeling tax-loss carryforwards or other tax rules.
- This is an income statement model, not a complete balance sheet, cash flow statement, valuation or three-statement financial model.
- Screenshots are static snapshots of the saved Base case. Changing workbook inputs does not update repository images.
- Figures in this README reflect the provided workbook and separately calculated scenario outputs. No live business performance or investment return is implied.

## How to Use the Workbook

1. Open or download [PL_Forecast_Solved.xlsx](./PL_Forecast_Solved.xlsx).
2. Open the workbook in Microsoft Excel and save a separate working copy if testing inputs.
3. In the Project worksheet, change cell B6 to 1 (Best), 2 (Base), or 3 (Worst).
4. Review editable assumptions, including the growth adjustment in Assumptions!B8, other expense in Assumptions!B22 and tax rate in Assumptions!B23.
5. Review the Forecast worksheet for year-by-year revenue, costs, profitability and margins.
6. In the Variance worksheet, enter missing actual expense and tax figures only when known; review the resulting variances.
7. Recalculate the workbook after changing assumptions.

## Skills Demonstrated

- Excel financial modeling and cross-sheet references
- Dynamic scenario selection with CHOOSE and data validation
- Rolling averages and financial ratio analysis
- Formula-based income statement forecasting
- Conditional calculations and missing-data handling
- Actual-versus-forecast variance and profit bridge analysis
- Financial reconciliation and transparent reporting
- FP&A-oriented decision support

## Author

**Junaed Bogdadi** · [GitHub Profile](https://github.com/junaed-bogdadi)

*Excel Financial Modeling | Data Analytics | Business Decision Support*
