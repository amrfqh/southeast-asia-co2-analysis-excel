# Southeast Asia CO₂ Emissions Analysis (1990–2024)

## Project Overview

This project examines annual carbon dioxide (CO₂) emissions in four Southeast Asian countries: Indonesia, Malaysia, Singapore, and Thailand, covering the period from 1990 to 2024.

The analysis uses Microsoft Excel and Microsoft Power BI to clean, organise, analyse, and visualise emissions data. Excel was used for data preparation, descriptive statistics, year-on-year calculations, and trend analysis, while Power BI was used to develop an interactive dashboard for exploring emissions patterns and comparing countries.

The project aims to explore how emissions patterns differ across the selected countries and provide a comparative overview of their historical emissions.

## Research Objectives

- Examine annual CO₂ emissions trends from 1990 to 2024.
- Compare cumulative emissions across the four selected countries.
- Identify the largest annual increases and decreases in emissions.
- Analyse year-on-year (YoY) absolute and percentage changes.
- Explore differences in emissions patterns between countries.

## Countries and Study Period

| Country | Country Code |
|---|---|
| Indonesia | IDN |
| Malaysia | MYS |
| Singapore | SGP |
| Thailand | THA |

**Study period:** 1990–2024

**Observations:** 140 country-year records.

## Dataset

The project uses a global annual CO₂ emissions dataset, from which observations for the four selected countries were extracted.

The original dataset was provided in CSV format and processed using Microsoft Excel.

The cleaned dataset contains:
- Country name
- Three-letter country code
- Year
- Annual CO₂ emissions

See [DATA_SOURCE.md](DATA_SOURCE.md) for dataset attribution and source information.

## Methodology

### 1. Data Cleaning and Preparation

- Imported the original global dataset into Microsoft Excel.
- Filtered the observations to include Indonesia, Malaysia, Singapore, and Thailand.
- Restricted the study period to 1990–2024.
- Checked the completeness of country-year observations.
- Checked for duplicate records and missing emissions values.

The final cleaned dataset contains 140 observations, with 35 annual records for each country.

### 2. Descriptive Statistical Analysis

Calculated descriptive statistics to compare emissions across the selected countries, including:
- Total emissions
- Average annual emissions
- Maximum emissions
- Minimum emissions

### 3. Year-on-Year Analysis

Calculated annual absolute and percentage changes to examine fluctuations in emissions.

**Absolute change:**

YoY Change = Current Year's Emissions − Previous Year's Emissions

**Percentage change:**

YoY Change (%) = (Absolute Change / Previous Year's Emissions) × 100

### 4. Trend Analysis

Identified:
- Largest annual emissions increase
- Largest annual emissions decrease
- Year of largest increase
- Year of largest decrease
- Highest year-on-year percentage increase
- Lowest year-on-year percentage change

### 5. Data Visualisation

Created four charts to communicate the findings:

1. Annual CO₂ Emissions Trends (1990–2024)
  <img width="2181" height="1617" alt="annual co2 emission" src="https://github.com/user-attachments/assets/06f981d9-4232-4b6a-a415-decf885625f8" />
2. Cumulative CO₂ Emissions by Country
   <img width="2195" height="1251" alt="cumulative co2 emission" src="https://github.com/user-attachments/assets/14317e64-43b5-4d56-9023-c4c7bbae04ab" />
3. Largest Annual Increases and Decreases
 <img width="1934" height="1274" alt="largest annual increase and decrease" src="https://github.com/user-attachments/assets/9c233e23-29b2-4938-81d7-8aa59df2181c" />
4. Highest and Lowest Year-on-Year Percentage Changes
<img width="2085" height="1375" alt="YoY(%)" src="https://github.com/user-attachments/assets/f0017109-ea7d-49a2-88e0-64756c71a5c9" />

## Power BI Dashboard

An interactive Power BI dashboard was developed to complement the Excel analysis and provide a visual overview of CO₂ emissions across the four selected countries.

**Dashboard highlights:**
- Annual CO₂ emissions trends by country.
- Comparison of emissions across the selected countries.
- Year-on-year changes in emissions.
- Visual exploration of historical emissions patterns.

**Dashboard Files:**

- [View Power BI Dashboard (PDF)](04_Power_BI/Southeast_Asia_CO2_Emissions_Dashboard.pdf)
- [Download Power BI Report (.pbix)](04_Power_BI/Southeast_Asia_CO2_Emissions_Dashboard.pbix)

The PDF version provides a static view of the dashboard, while the PBIX file contains the Power BI report.

## Key Findings

- Indonesia recorded the highest annual CO₂ emissions among the four selected countries throughout the study period.
- Emissions generally increased across the selected countries between 1990 and 2024, although the rate and pattern of growth varied.
- Indonesia recorded the largest absolute annual emissions increase among the four countries.
- Singapore experienced the largest absolute annual emissions decrease.
- Year-on-year percentage changes revealed differences in the relative magnitude of annual emissions fluctuations.

These findings describe historical emissions patterns and do not establish the causes of observed changes.

## Limitations

- The analysis covers only four Southeast Asian countries and does not represent the entire region.
- The study period is limited to 1990–2024.
- The analysis focuses on national emissions totals rather than per-capita emissions or emissions intensity.
- The study is descriptive and does not establish causal relationships.
- Findings depend on the definitions, coverage, and revisions of the original dataset.

## Tools and Technologies ##

- **Microsoft Excel** — Data cleaning, data organisation, descriptive statistics, year-on-year calculations, trend analysis, and chart creation.
- **Microsoft Power BI** — Dashboard development and interactive data visualisation.
- **CSV** — Dataset storage and processing.
- **GitHub** — Project documentation, version control, and portfolio presentation.

## Repository Structure

```text
southeast-asia-co2-analysis-excel/
│
├── data/
│   └── clean_co2_data.csv
│
├── analysis/
│   └── Southeast_Asia_CO2_Emissions_Analysis.xlsx
│
├── charts/
│   ├── annual_emissions_trends.png
│   ├── cumulative_emissions.png
│   ├── largest_annual_changes.png
│   └── highest_lowest_yoy.png
│
├── 04_Power_BI/
│   ├── README.md
│   ├── Southeast_Asia_CO2_Emissions_Dashboard.pdf
│   └── Southeast_Asia_CO2_Emissions_Dashboard.pbix
│
├── DATA_SOURCE.md
└── README.md
```

## Conclusion

This project provides a comparative analysis of historical CO₂ emissions across Indonesia, Malaysia, Singapore, and Thailand from 1990 to 2024.

Through data cleaning, descriptive statistics, year-on-year calculations, trend analysis, and data visualisation, the project demonstrates the application of Microsoft Excel and Power BI in exploring environmental datasets and identifying patterns in national emissions.

The combination of spreadsheet-based analysis and interactive dashboard development provides complementary approaches to examining and communicating historical emissions trends.

---

**Project Category:** Data Analysis | Environmental Data | Exploratory Data Analysis

**Tools:** Microsoft Excel, Microsoft Power BI, GitHub
