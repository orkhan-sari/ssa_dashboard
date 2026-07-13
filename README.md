# Sub-Saharan Africa: Food Security, Poverty & Growth Dashboard

An interactive Excel dashboard exploring the relationship between economic growth, food security, and poverty across Sub-Saharan African countries (2000–2024), built to demonstrate data cleaning, data modeling, and dashboard design skills in Excel.

![Dashboard Preview](assets/dashboard_preview.png)
*(Screenshot of the dashboard — replace with your own image)*

---

## 📌 Project Overview

This project combines three publicly available datasets — **FAOSTAT** food security indicators and **World Bank World Development Indicators (WDI)**, and ** World Bank Poverty and Inequality** indicators — into a single, clean, analysis-ready dataset for Sub-Saharan African countries. The result is an interactive Excel dashboard that lets a user select a country via a slicer and compare GDP, food security, and poverty trends over time.

The project was built to showcase practical Excel skills relevant to data analyst roles: data cleaning, merging multi-source data, Pivot Tables, Power Query and dashboard/report design.

---

## 🎯 Objectives

- Combine three real-world, publicly available datasets
- Build pivot tables to summarize and explore the merged data
- Design an interactive dashboard with country slicers to compare development and food security trends over time

---

## 🗂️ Data Sources

| Source | Content | Link |
|---|---|---|
| FAOSTAT | Suite of Food Security Indicators | [fao.org/faostat](https://www.fao.org/faostat) |
| World Bank WDI | GDP (constant 2015 US$) | [databank.worldbank.org](https://databank.worldbank.org) |
| World Bank Poverty and Inequality | poverty headcount ratio, poverty gap, poverty severity, and GINI index | [pip.worldbank.org](https://pip.worldbank.org/) |

**Scope:** Sub-Saharan African countries, 2000–2024

---

## 🧹 Data Cleaning Process

Raw data from all three sources required cleaning before they could be merged and analyzed. Key steps included:

- Standardizing country names to enable joining across sources
- Reshaping data between wide and long formats
- Handling missing values and inconsistent year coverage
- Removing duplicate records
- Converting the cleaned dataset into a structured Excel Table mainly using Power Query for use in pivot tables

A full record of issues found and actions taken is documented in the workbook's `issues found and actions taken` sheet.

---

## 📊 Workbook Structure

| Tab | Description |
|---|---|
| `raw_WB` | Original, unedited World Bank GDP export |
| `raw_FAO` | Original, unedited FAOSTAT export |
| `raw_pip_WB` | Original, unedited World Bank PIP export |
| `merge_fs_poverty` | Merged, tidy dataset |
| `query_` | respective query tables
| `Cleaned_Data` | Merged, tidy dataset (Country, ISO3, Year, Indicator, Value) |
| `issues found - actions taken` | Summary of main issues and actions |
| `Dashboard` | Interactive dashboard with slicers and charts |

---

## 📈 Dashboard Features

- **Country slicer** — filter all charts and KPIs by selected country
- **Trend chart** — food security indicator over time
- **Poverty chart** — poverty headcount ratio over time
- **GDP chart** — GDP over time

---

## 🛠️ Skills Demonstrated

- Data cleaning
- Data merging (Power Query)
- Pivot tables and pivot charts
- Slicers and interactive dashboard design
- Excel Tables and structured references
- Conditional formatting

---

## 📁 Repository Contents

```
├── SSA_Dashboard.xlsx        # Main Excel workbook
├── README.md                  # Project documentation
└── assets/
    └── dashboard_preview.png  # Dashboard screenshot
```

---

## 🚀 How to Use

1. Download `SSA_Dashboard.xlsx`
2. Open in Excel
3. Go to the `Dashboard` tab
4. Use the country slicer to explore indicators by country

---
