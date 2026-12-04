# Academic Performance & Time Intelligence Dashboard (Power BI)

An interactive Power BI analytical report built for an educational institution to track grade trends over time, identify typical performance ranges (median and percentiles), forecast upcoming months, evaluate subject share percentages, and analyze Year-to-Date (YTD) and Month-over-Month (MoM%) dynamics.

**Tools:** Microsoft Power BI Desktop, DAX

---

## Project Goal
Provide leadership with a cohesive, interactive reporting solution to answer core academic performance questions:
- How does the average grade evolve over time, and is there a clear trend?
- What values represent typical performance (median and percentiles)?
- What can be expected in the coming months (forecasting with confidence intervals)?
- How are grades distributed across subjects in percentage terms (`%GT Total Grades`)?
- How does the average grade accumulate over time (YTD)?
- How does the average grade change month over month (`MoM%`)?

## Tools & Capabilities
- **Power BI Analytics Pane:** reference lines, constant thresholds, trend lines, percentiles/median, and time-series forecasting with confidence intervals.
- **Calculations & DAX:** *Show value as* transformations, Quick Measures via *Modeling*, custom DAX measures, YTD accumulation (`YTD_Auto` vs. manual DAX implementation), and Month-over-Month (`MoM%`) variance.
- **Report Design & UX:** unified visual styling across pages, top navigation buttons preserving filter context, slicers (`grade_type`, `academic_year`, `department_hi...`), and dedicated detail views (`Academic Performance Overview`, `Class Performance`, `Class Details`, `MoM%_AG_Details`, `Analytics & Time Intelligence`).

---

## Dashboard Structure & Key Visuals

| Page / Section | Focus & Analytical Purpose |
|---|---|
| **Navigation & Slicers** | Top page-navigation buttons (`Academic Performance Overview`, `Class Performance`, `Class Details`, `Analytics & Time Intelligence`) and left-hand filters (`grade_type`, `academic_year`, `department_hi...`) |
| **Average Grade (Trend, Percentiles & Forecast)** | Tracks `Average Grade` across dates with reference markers (`75 Percentile`, `Mediana`, `25 Percentile`, passing threshold constant line) and forward forecast band |
| **Average Grade in Date & YTD** | Compares monthly `Average Grade` fluctuations against cumulative YTD trajectory (`YTD_Auto` / `YTD_Manual`) |
| **%GT Total Grades by Subject** | Ranks subjects (e.g., *English Language*, *Art*, *Geography*, *Music*, *Civics*, *Environmental Science*, *Mathematics*) by percentage share of total grades |
| **Average Grade & MoM%** | Monitors monthly performance alongside Month-over-Month percentage changes (`Average Grade MoM%`) |

![Analytics & Time Intelligence](https://raw.githubusercontent.com/sk2324/Dashboard_Power_BI_Desktop/main/Analytics%20%26%20Time%20Intelligence.PNG)

*Analytics & Time Intelligence page (`academic_year = 2025-2026`): grade distribution markers, forecast range, YTD progression, subject share (`%GT`), and `MoM%` tracking*

---

## Analytical & Technical Highlights
- **Distribution & Forecasting:** combined built-in analytics lines and forecasting to distinguish typical score ranges from short-term fluctuations and projected trajectories.
- **Time Intelligence & DAX Comparison:** built and compared Quick Measures and manual DAX logic for cumulative (`YTD`) and period-over-period (`MoM%`) grade analysis.
- **Cohesive Multi-Page UX:** standardized layout, typography, color hierarchy, and page-navigation buttons across report tabs for intuitive exploration by stakeholders.

## What I Practiced
- Using the Power BI **Analytics** pane (percentiles, median, constant lines, trends, and forecasts)
- Applying *Show value as* options and **Quick Measures** from the *Modeling* menu
- Building **YTD** and **Month-over-Month (`MoM%`)** time-intelligence calculations and comparing Quick Measures with manual DAX
- Designing a consistent multi-page report structure with navigation buttons and filter context

## What I Did
1. Configured interactive filters and multi-page navigation across the academic performance report
2. Added statistical reference lines, percentiles/median, and forecast visuals to evaluate grade trends and expectations
3. Created YTD and MoM% measures (including comparison between Quick Measures and manual DAX) and subject-level `%GT` breakdowns
4. Standardized visual styling and verified navigation and filtering behavior across pages

---

## Author
- **Author:** Oleksandr Kosenko — [GitHub](https://github.com/sk2324)
