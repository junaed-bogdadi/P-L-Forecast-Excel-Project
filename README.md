<h1 align="center">Scenario-Based P&L Forecasting in Excel</h1>

<h3 align="center">
Financial Modeling | FP&A | Scenario Planning | Variance Analysis
</h3>

<p align="center">
A dynamic, formula-driven financial forecasting model developed
in Microsoft Excel to evaluate business performance, project
future profitability, and support financial decision-making.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel">
  <img src="https://img.shields.io/badge/Financial%20Modeling-142D41?style=for-the-badge" alt="Financial Modeling">
  <img src="https://img.shields.io/badge/FP%26A-0078D4?style=for-the-badge" alt="FP&A">
  <img src="https://img.shields.io/badge/Scenario%20Analysis-059669?style=for-the-badge" alt="Scenario Analysis">
</p>

<p align="center">
  <a href="./PL_Forecast_Solved.xlsx"><strong>View Excel Workbook</strong></a>
  &nbsp; | &nbsp;
  <a href="#financial-forecast-results"><strong>Financial Results</strong></a>
  &nbsp; | &nbsp;
  <a href="#key-business-insights"><strong>Business Insights</strong></a>
</p>

---

## Executive Summary

This project demonstrates an end-to-end Financial Planning
and Analysis (FP&A) workflow using Microsoft Excel.

The model transforms three years of historical financial
data into a five-year Profit and Loss (P&L) forecast,
incorporating dynamic scenario planning, revenue growth
assumptions, expense projections, profitability analysis,
and actual-versus-forecast variance reporting.

### Project at a Glance

<div align="center">

| Historical Period | Forecast Horizon | Growth Scenarios | Worksheets |
|:---:|:---:|:---:|:---:|
| **2023–2025** | **2026–2030** | **3** | **5** |

</div>

### Key Financial Results — Base Case

| Financial Metric | 2026 Forecast | 2030 Forecast |
|:---|---:|---:|
| Revenue | 5,977.75 | **7,216.96** |
| Gross Profit | 2,231.09 | **2,720.58** |
| Operating Income | 826.43 | **1,039.59** |
| Net Income | 543.50 | **692.72** |
| Net Profit Margin | 9.09% | **9.60%** |

*All monetary figures are expressed in classroom USD units.*

> The Base Case projects approximately 20.73% revenue
> growth and 27.45% net income growth between 2026 and 2030.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Workbook Architecture](#workbook-architecture)
- [Tools and Technologies](#tools-and-technologies)
- [Analytical Workflow](#analytical-workflow)
- [Historical Financial Analysis](#historical-financial-analysis)
- [Scenario-Based Forecasting](#scenario-based-forecasting)
- [Financial Forecasting Methodology](#financial-forecasting-methodology)
- [Financial Forecast Results](#financial-forecast-results)
- [Variance Analysis](#variance-analysis)
- [Key Business Insights](#key-business-insights)
- [Business Recommendations](#business-recommendations)
- [Data Quality and Limitations](#data-quality-and-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Author](#project-author)

---

## Project Overview

| Project Information | Description |
|:---|:---|
| Project Type | Financial Planning and Analysis |
| Primary Tool | Microsoft Excel |
| Model Type | Dynamic P&L Forecasting |
| Business Case | Sample Inc. |
| Historical Data | 2023–2025 |
| Forecast Period | 2026–2030 |
| Scenario Types | Best, Base and Worst |
| Analysis Type | Forecasting and Variance Analysis |
| Currency | Classroom USD Units |
| Data Source | Educational Classroom Case |

The model provides a structured framework for forecasting
future financial performance using historical data and
scenario-driven financial assumptions.

---

## Business Problem

Financial decision-makers need to understand how changes
in revenue growth, operating expenses, and profitability
may affect future business performance.

This project addresses the following questions:

- What is the expected revenue over the next five years?
- How will operating expenses affect profitability?
- How will different growth scenarios change financial outcomes?
- What is the projected gross profit and net income?
- Why did actual financial performance differ from forecasts?
- Which financial assumptions require closer monitoring?

---

## Project Objectives

- Analyze historical financial performance.
- Identify revenue growth and expense trends.
- Develop a five-year income statement forecast.
- Build dynamic Best, Base, and Worst growth scenarios.
- Forecast revenue, COGS, SG&A, and R&D expenses.
- Calculate gross profit, operating income, and net income.
- Evaluate financial margins and profitability.
- Compare actual performance against forecasted results.
- Identify favorable and unfavorable financial variances.
- Provide actionable financial insights.

---

## Project Summary

<p align="center">
  <img src="./01-project-summary.png" alt="P&L Forecast Project Summary" width="100%">
</p>

The project summary consolidates important financial
indicators, the selected growth scenario, five-year
projections, and 2026 actual-versus-forecast performance.

---

## Workbook Architecture

The Excel workbook consists of five connected worksheets.

| Worksheet | Analytical Purpose |
|:---|:---|
| Project | Executive summary and dynamic scenario selection |
| Historical | Historical income statements and financial ratios |
| Assumptions | Revenue growth scenarios and expense drivers |
| Forecast | Five-year projected income statement |
| Variance | Actual-versus-forecast performance evaluation |

### Model Data Flow

```mermaid
flowchart TD
    A[Historical Financial Data] --> B[Forecast Assumptions]
    S[Scenario Selector] --> B
    B --> C[Five-Year P&L Forecast]
    C --> D[Project Summary]
    C --> E[Variance Analysis]
    F[2026 Actual Results] --> E
    E --> G[Business Insights]
```

---

## Tools and Technologies

| Tool / Technique | Application |
|:---|:---|
| Microsoft Excel | Financial modeling and analysis |
| AVERAGE | Rolling historical averages |
| CHOOSE | Dynamic scenario selection |
| IF | Conditional financial calculations |
| AND | Conditional validation |
| ISNUMBER | Availability checks for actual data |
| ABS | Variance calculations |
| Data Validation | Scenario selection |
| Cross-Sheet References | Connected financial model |
| Financial Ratios | Profitability and expense analysis |
| Variance Analysis | Forecast performance evaluation |
| What-If Scenario Modeling | Evaluation of growth assumptions |

---

## Analytical Workflow

### Step 1 — Historical Data Analysis

Reviewed three years of historical income statements
and calculated revenue growth and expense ratios.

### Step 2 — Assumption Development

Established financial forecasting assumptions using
rolling averages and historical expense-to-revenue ratios.

### Step 3 — Scenario Modeling

Developed adjustable Best, Base, and Worst revenue
growth scenarios using a dynamic scenario selector.

### Step 4 — Financial Forecasting

Projected revenue, operating expenses, gross profit,
operating income, taxes, and net income.

### Step 5 — Variance Analysis

Compared available 2026 actual results against
the selected financial forecast.

### Step 6 — Financial Reporting

Consolidated financial projections, performance indicators,
and business insights into an executive-level summary
