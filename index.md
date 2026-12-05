# XU YITING — Data Science Portfolio

I study data science through reproducible analysis and visual communication. My CISC7204 semester project investigates Macao's tourism and hotel accommodation recovery. I contributed to the analysis notebook and developed the visitor-mix narrative, then designed and integrated the team's presentation materials.

## Technical skills

- Python, pandas and NumPy for data cleaning, aggregation and statistical summaries
- Matplotlib for comparison charts, monthly profiles and visual explanations
- Jupyter notebooks for documenting analytical steps and outputs
- Interpretation of correlations, regression estimates and confidence intervals
- GitHub project organization, reproduction instructions and GitHub Pages

## Macao tourism and hotel accommodation recovery

**CISC7204 · Class D · Team 05 · Semester project completed**

### Research questions

1. How far did visitor arrivals and hotel occupancy recover?
2. Which months gained a larger share of annual visits?
3. How closely did monthly visitor arrivals and hotel occupancy move together?

### Data and approach

The study uses 108 months of aggregate data published by Macao's Statistics and Census Service (DSEC), from January 2017 through December 2025. The baseline, disruption and recovery periods each contain 36 months. We check that same-day and overnight trips reconcile with total arrivals, compare matching calendar months across periods, and examine 2025 against 2019 as a separate endpoint. Monthly-share profiles give each year equal weight. The hotel analysis includes period-specific correlations and regression sensitivity checks.

DSEC permits reproduction of statistical data with source attribution. The project repository records the source workbooks, editions and selected cells. [Data sources and permissions](https://github.com/mc651041xuyiting/macao-tourism-recovery#data-and-permission).

### RQ1 — Recovery levels and visitor composition

**Annual arrivals exceeded 2019 by 2025, with growth concentrated in same-day trips.** Total visitor trips rose from 39,406,181 to 40,069,360, a net increase of 663,179 (+1.68%). Same-day trips increased by 2,751,461, which offset a decline of 2,088,282 overnight trips. The same-day share rose from 52.72% to 58.71%, a change of 5.99 percentage points. This shift in visitor mix explains how total arrivals could recover while overnight visits remained below their earlier level.

| Measure | 2019 | 2025 | Change |
| --- | ---: | ---: | ---: |
| Total visitor trips | 39,406,181 | 40,069,360 | +1.68% |
| Same-day visitor trips | 20,773,482 | 23,524,943 | +13.25% |
| Overnight visitor trips | 18,632,699 | 16,544,417 | −11.21% |
| Hotel guest registrations | 14,102,425 | 14,559,875 | +3.24% |
| Same-day share of all visitor trips | 52.72% | 58.71% | +5.99 percentage points |
| Official annual room occupancy | 90.8% | 89.4% | −1.4 percentage points |

The period comparison gives additional context. Average annual arrivals in 2023–2025 remained 4.28% below the 2017–2019 average. Overnight trips were 13.91% lower, while same-day trips were 5.53% higher. Recovery accelerated within 2023–2025, so the 2025 endpoint and the three-year averages answer different questions. The 2025 arrival total exceeded the 2017–2019 annual average by 11.49%. These percentages use the stated baseline for each comparison. [Annual endpoints](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/12_endpoint_2025_vs_2019_annual.csv), [visitor composition](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/02_annual_counts_and_composition.csv), and [period averages](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/03_period_scale_summary.csv).

![Annual changes in visitor and guest counts alongside official annual occupancy](images/09_endpoint_annual_2025_vs_2019.png)

![Yearly recovery and changes in the composition of visitor trips](images/05_yearly_recovery_and_composition.png)

**The annual gain was concentrated in particular months.** October–December 2025 contributed 1,195,015 additional trips relative to the same months of 2019, exceeding the net full-year increase. Declines in other months offset part of this gain. Removing August from both years leaves an increase of only 67,261 trips. This comparison shows how strongly the full-year result depends on the monthly distribution. [Monthly endpoint differences](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/13_endpoint_2025_vs_2019_monthly.csv).

### RQ2 — Changes in monthly visitor patterns

**August gained the largest share of annual arrivals.** We first calculated each month's share of its own year's arrivals, then averaged those shares across the three years in each period. This gives each year equal weight. August's share rose from 9.16% in 2017–2019 to 10.80% in 2023–2025, an increase of 1.64 percentage points. August remained the peak month for total arrivals, while the lowest-share month changed from September to January.

The difference between the highest and lowest monthly shares widened from 1.90 to 3.39 percentage points for total arrivals. Same-day visits showed the largest August share gain among visitor types, at 2.12 percentage points. The recovery-period visitor profile was therefore more concentrated around its summer peak. These are changes in the distribution within a year. The annual totals above establish the scale of recovery. [Equal-year monthly shares](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/05_equal_year_monthly_share_profiles.csv) and [monthly profile summaries](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/06_monthly_profile_summary.csv).

![Monthly shares of annual visits, comparing equal-year profiles across baseline and recovery periods](images/04_monthly_share_profiles.png)

### RQ3 — Visitor arrivals and hotel occupancy

**Busier visitor months generally coincided with fuller hotels, with the strongest association during recovery.** Using 36 monthly observations in each period, the Pearson correlation between arrivals and occupancy was 0.715 in 2017–2019, 0.770 in 2020–2022, and 0.913 in 2023–2025. Official annual occupancy nevertheless remained below its 2019 level in 2025. Hotel registrations, visitor trips and the occupancy rate describe different aspects of hotel demand and use. [Period-specific associations](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/15_arrivals_occupancy_three_periods.csv).

![Monthly visitor arrivals and occupancy in the baseline, disruption and recovery periods](images/12_arrivals_occupancy_three_periods.png)

**The adjusted overnight-trip estimate is uncertain within recovery.** In the recovery-only model controlling for calendar month and same-day trips, an additional 100,000 overnight trips was associated with an estimated 0.91 percentage-point increase in occupancy. Its 95% confidence interval ranged from −0.33 to +2.15 percentage points, crossing zero. The full-period model with period and month controls gave an estimate of +5.02 percentage points, with a 95% interval of +2.76 to +7.29. These estimates use HAC standard errors with six lags. Their sensitivity to the sample and controls limits how confidently we can describe the relationship within recovery. [Regression specifications](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/18_occupancy_regression.csv) and [sensitivity estimates](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/tables/19_rq3_sensitivity.csv).

Together, the results show a recovery led by same-day visits, a larger summer share of annual trips, and a hotel occupancy rate that had yet to reach its 2019 level. The association analysis describes co-movement. The missing comparable monthly counts of available and occupied room nights prevent us from separating how supply and room use contributed to the occupancy gap.


### My contribution and learning

I contributed directly to the analysis notebook and used visitor-mix data to explain the recovery. I led the November slide design and production and helped present the findings to the class. For the final presentation, I integrated the team's text, data and figures and completed the slide design. This work taught me to choose charts that reveal the changes hidden by a single total.

### Limitations and next improvements

Visitor arrivals count trips, and a traveller can make repeated trips. Hotel guest registrations include residents. The statistical relationships rely on aggregate observations, and results vary with the sample and controls. Comparable monthly room-night supply and use remain a data gap. I would next obtain those measures, extend the series with comparable data, and strengthen the explanation of uncertainty in the visualizations.

### Explore and reproduce the project

- [Project README, code and data](https://github.com/mc651041xuyiting/macao-tourism-recovery)
- [Executed analysis notebook](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/Macao_Tourism_Recovery_Aligned.ipynb)
- [Final research report](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/documents/cisc7204-Class_D-Team_05-FinalReport.pdf)
- [Final presentation](https://github.com/mc651041xuyiting/macao-tourism-recovery/blob/main/cisc7204-Class_D-Team_05-FinalPPT.pptx)
- [Reproduction instructions](https://github.com/mc651041xuyiting/macao-tourism-recovery#reproduce-the-figures-and-tables)
- [Peer feedback and corresponding improvement](https://github.com/mc651041xuyiting/data-science-portfolio/blob/main/semester-project-review.md)

## Earlier project

### Hong Kong AQHI Analysis (January 2026)
**Research Question:** How does air quality vary across different monitoring stations in Hong Kong?
**Status:** Completed

**Visualization & Findings:**
![Daily Trend](https://raw.githubusercontent.com/mc651041xuyiting/data-science-project/main/fig2_daily_trend.png)

*The time-series chart illustrates the daily mean AQHI across all monitoring stations in January 2026. The data reveals a clear pattern of fluctuations, with a prominent peak reaching nearly 6.0 around January 13th. A secondary period of elevated pollution is visible in late January. Notably, the air quality significantly improved during the last few days of the month, dropping to the lowest levels (below 3.0).*

![Station Boxplot](https://raw.githubusercontent.com/mc651041xuyiting/data-science-project/main/fig1_station_boxplot.png)

*The horizontal boxplot compares the AQHI distribution across 18 different monitoring stations. It clearly demonstrates that urban and roadside stations—such as Mong Kok, Central, and Causeway Bay—have notably higher median AQHI levels compared to other districts. Furthermore, these stations exhibit several extreme outlier values (reaching up to 10), indicating that residents in busy commercial areas are consistently exposed to higher health risks than those in general areas.*

[Link to the Project Repository](https://github.com/mc651041xuyiting/data-science-project)


#### Limitations & Future Work
*Based on peer feedback, I realized it is important to state the limitations clearly on the portfolio page.*
- The analysis currently only covers one month (January 2026).
- Weather conditions were not included in this model.
- Future work will include automating the pipeline to fetch multi-year data.
