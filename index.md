# XUYITING - Data Science Portfolio

Hello! I am a student learning data science. Welcome to my portfolio.

## Technical Skills
- Python (pandas, matplotlib)
- Data Cleaning & Analysis
- Data Visualization

## Project Showcase

### Macao tourism and hotel accommodation recovery

**Semester project · CISC7204 Class D · Team 05 · Completed**

Did Macao regain its 2019 visitor numbers by 2025? Looking only at total arrivals suggests a recovery. Breaking down the change by length of stay tells a different story.

![Annual changes in visitor trips and hotel guest registrations, with official occupancy in 2019 and 2025](images/09_endpoint_annual_2025_vs_2019.png)

Total arrivals grew by 1.68%. Same-day trips increased by 2,751,461 and overnight trips fell by 2,088,282, leaving a net gain of 663,179 trips. Official annual hotel occupancy reached 89.4% in 2025, compared with 90.8% in 2019.

![Recovery indices and the same-day share of Macao visitor trips by year](images/05_yearly_recovery_and_composition.png)

The annual counts show how a small increase in total arrivals can coexist with a substantial shift toward day visits.

| Visitor measure | 2019 | 2025 | Change |
| --- | ---: | ---: | ---: |
| Same-day trips | 20,773,482 | 23,524,943 | +2,751,461 trips |
| Overnight trips | 18,632,699 | 16,544,417 | −2,088,282 trips |
| All visitor trips | 39,406,181 | 40,069,360 | +663,179 trips |
| Same-day share of all trips | 52.72% | 58.71% | +5.99 percentage points |

Source: Macao Statistics and Census Service, Team 05 annual aggregation. [Download the annual figures](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/02_annual_counts_and_composition.csv).

**Method.** Our team compared 108 months of aggregate statistics from Macao's Statistics and Census Service. We compared matching calendar months across the baseline and recovery periods, then summed visitor trips for the two endpoint years.

**My contribution.** I contributed to the analysis notebook and used the visitor mix to explain the recovery. I led slide design and production for our November presentation and helped present the findings. For the final presentation, I brought the team's text, figures and data together.

**Limitation.** Each arrival counts a trip. Someone who enters Macao several times contributes several trips. These monthly totals cannot tell us why people chose day visits or how that choice affected hotel occupancy.

[Project code, data and reproduction instructions](https://github.com/mc651041xuyiting/macao-tourism-recovery)

### Hong Kong AQHI Analysis (January 2026)
**Research Question:** How does air quality vary across different monitoring stations in Hong Kong?
**Status:** Completed

**Visualization & Findings:**
![Daily Trend](https://raw.githubusercontent.com/mc651041xuyiting/data-science-project/main/fig2_daily_trend.png)

*The time-series chart illustrates the daily mean AQHI across all monitoring stations in January 2026. The data reveals a clear pattern of fluctuations, with a prominent peak reaching nearly 6.0 around January 13th. A secondary period of elevated pollution is visible in late January. Notably, the air quality significantly improved during the last few days of the month, dropping to the lowest levels (below 3.0).*

![Station Boxplot](https://raw.githubusercontent.com/mc651041xuyiting/data-science-project/main/fig1_station_boxplot.png)

*The horizontal boxplot compares the AQHI distribution across 18 different monitoring stations. It clearly demonstrates that urban and roadside stations—such as Mong Kok, Central, and Causeway Bay—have notably higher median AQHI levels compared to other districts. Furthermore, these stations exhibit several extreme outlier values (reaching up to 10), indicating that residents in busy commercial areas are consistently exposed to higher health risks than those in general areas.*

[Link to the Project Repository](https://github.com/mc651041xuyiting/data-science-project)


### Limitations & Future Work
*Based on peer feedback, I realized it is important to state the limitations clearly on the portfolio page.*
- The analysis currently only covers one month (January 2026).
- Weather conditions were not included in this model.
- Future work will include automating the pipeline to fetch multi-year data.
