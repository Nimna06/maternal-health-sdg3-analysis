# Mapping the Path to Safer Motherhood: A Data Analytics Report on SDG 3 Health Indicators



# Overview

This project analyses three critical **UN Sustainable Development Goal 3 (SDG 3 —
Good Health and Well-Being)** indicators related to maternal and reproductive health
across 190+ countries using SQL Server and visualizes insights through an
interactive Power BI dashboard. The analysis focuses on maternal mortality trends,
skilled birth attendance, and family planning coverage to support sustainability and
policy decision-making.

---

# Dataset
| **Source** | [WHO Global Health Observatory (GHO)](https://www.who.int/data/gho) |

The project uses three WHO datasets providing country-level maternal and
reproductive health indicator data across three SDG 3 targets.

---


##  Tools & Technologies

- **Microsoft SQL Server** — Data ingestion, cleaning, and transformation
- **T-SQL** — Data wrangling and star schema design
- **Power BI Desktop** — Data modelling, DAX measures, and interactive dashboards
- **WHO Global Health Observatory (GHO)** — Data source

---

##  Project Components

### 1. SQL Analysis

SQL Server (T-SQL) was used for data cleaning, transformation, and integration.
Key tasks include:

- Cleaning and standardizing WHO GHO datasets
- Removing duplicates and handling missing values
- Creating a Countries dimension table with surrogate keys
- Adding foreign keys to each fact table using `Country_Name`
- Preparing a star schema model for Power BI

### 2.Power BI Dashboard

The Power BI `.pbix` file presents four interactive dashboards including:

- Current vs potential health indicator comparisons
- Maternal mortality trends over time
- CO₂ equivalent health burden by country and region
- Skilled birth attendance and family planning coverage analysis
- Geospatial distribution of all three SDG 3 indicators

### 3.Report

A detailed PDF report covering:

- Data preparation and SQL methodology
- Power BI modelling and DAX measures
- Results analysis, key findings, and recommendations

---

## Key Findings

- Global **Maternal Mortality Ratio has declined** significantly from 240+ (2000) to under 120 (2022)
-  **Sub-Saharan Africa and Southern Asia** carry the highest maternal mortality burden
-  **Strong negative correlation** exists between Skilled Birth Attendance / Family Planning and Maternal Mortality
-  **40 countries** still below 50% Skilled Birth Attendance despite global progress
-  **South Sudan** recorded the highest MMR (1,660); **Cook Islands** the lowest (0.11)

---

##  Recommendations

1. **Implement integrated health policy** — simultaneously invest in SBA facility quality and Family Planning access
2. **Target high-burden geographies** — prioritize resources to countries flagged by dashboard maps
3. **Invest in disaggregated data** — collect sub-national and demographic-level data to reach last-mile populations
4. **Adopt digital-first surveillance** — use real-time interactive dashboards for evidence-based policy decisions

---

##  Limitations

- EPC data may have **reporting lags**; latest policy effects may not be fully captured
- Analysis is based on **country-level averages**, masking sub-national inequalities
- Scatter plots show **correlation, not causation** — external factors such as income and female education also play a role
- Findings may not fully represent **post-2024 conditions**

---

##  Challenges

- Handling large multi-country datasets with inconsistent formats
- Cleaning corrupted and duplicate values across three separate indicator tables
- Designing clear and meaningful Power BI visualizations for global data
- Interpreting indicator relationships and disparities across diverse country contexts

---

##  Conclusion

This project demonstrates how **SQL Server** and **Power BI** can transform
large-scale public WHO health data into actionable insights. The findings highlight
significant opportunities to reduce maternal mortality and improve reproductive
health outcomes, supporting **sustainable development and evidence-based
policymaking** towards achieving SDG 3 by 2030.

---

## Author
Nimna Jayawardhana
BSc in Applied Data Science Communication (UG)

---

## License

This project is for **educational purposes only**.
