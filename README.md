# Student EDA and Duka Board Report

**Name:** Stanley Wanyoike Ngugi | **Cohort:** 1 Mill Devs Cohort 2026

## Summary
**Engagement 1, County education office:** exploratory data analysis of 1,200 learners (generator seed 55) to show a County Director of Education which learners are most at risk and which factors go with better results. The analysis follows five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses) and ends with Findings, Recommendations and Limitations.

**Engagement 2, Duka Electronics board:** a one-page visual report and a live Looker Studio dashboard that tell the first-half 2026 sales story (1,000 orders, generator seed 2026) and recommend where to focus in the second half.

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Regenerate the data: `python generate_data.py` (creates `student_performance.csv` and `duka_sales.csv`; the raw CSVs are not committed).
3. Run each notebook top to bottom, or open it in Colab (each notebook clones this repo and regenerates its data in the first cell, so you can use Runtime -> Run all):
   - [Student EDA in Colab](https://colab.research.google.com/github/SWNgugi/plp-da-a4-student-eda-and-board-report/blob/main/student_eda.ipynb)
   - [Board report in Colab](https://colab.research.google.com/github/SWNgugi/plp-da-a4-student-eda-and-board-report/blob/main/board_report.ipynb)
4. The Looker Studio dashboard link and screenshots are in [dashboard.md](dashboard.md).

## Repository contents
- `student_eda.ipynb`: Engagement 1 EDA notebook
- `board_report.ipynb`: Engagement 2 storyboard, charts, chart makeover and one-page report
- `figures/`: EDA charts, plus `before.png` and `after.png` from the chart makeover
- `reports/duka_board_report.png`: the one-page board report
- `dashboard.md` and `screenshots/`: Looker Studio dashboard link and screenshots
- `generate_data.py`: both data generators (seed 55 and seed 2026)

## Five key EDA insights
1. **Study time is the strongest factor.** Study hours correlate r = 0.70 with average score; each extra hour goes with 2.12 more points (R-squared 0.50), and mean scores rise from 65.4 in the lowest study quartile to 81.0 in the highest.
2. **Attendance matters too.** Learners attending below 70% average 66.7 against 75.2 at 85% or more, and 24.2% of low attenders are At Risk versus 2.4% of high attenders.
3. **Public-school learners are far more likely to be At Risk.** Private learners score 5.55 points higher (95% CI 4.49 to 6.60) and only 1.5% are At Risk against 10.9% in public schools; the gap persists in every attendance and study group.
4. **Gender and county are weak signals.** Female and male averages differ by 0.19 points, county averages by at most 2.1 points, and At Risk shares range only from 6.4% to 9.2% (Nairobi is highest at 9.2%).
5. **Risk is concentrated and easy to screen for.** 99 learners (8.2%) are At Risk. Flagging learners with attendance below 70% or in the lowest study quartile (468 learners, 39.0% of all) captures 86 of the 99 (86.9%). These are associations, not proof of cause.

## Board report
![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary
Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Two things carry the business: laptops bring in 58% of revenue, and the Nairobi branch earns 36%, almost twice as much as Mombasa in second place. Revenue peaked in April at KES 13.5 million, then fell 19% to KES 10.9 million in June. Laptops explain 94% of that drop: laptop revenue went from KES 8.1 million to KES 5.7 million, while all other products together barely changed (KES 5.4 million to KES 5.2 million). Online orders are worth as much as in-store orders, about KES 71,000 each, and already make up 32% of orders. Our advice is simple: protect what works. We recommend three priorities for the second half. First, protect laptop stock and promote laptops in slower months. Second, keep Nairobi well served. Third, grow online sales, which carry no penalty on order value.

## Where to find each deliverable
- `student_eda.ipynb` has one heading per EDA step: Structure (Task 1), Univariate (Tasks 2 and 3, including `average_score` and `performance_band`), Bivariate (Tasks 4 and 5, correlation matrix and group comparisons), Multivariate (Task 6, pivot tables), Hypotheses (Task 7, trend line), then Findings, Recommendations and Limitations.
- `figures/` holds `hist_study_hours.png`, `corr_heatmap.png`, `bar_at_risk_by_county.png`, `box_score_by_school_type.png`, `scatter_trend_study_hours.png`, plus `before.png` and `after.png` from the chart makeover.
- `board_report.ipynb` has the storyboard (audience, decision, Big Idea, SCR) first, then the chart code, the makeover and the one-page report, which is saved as `reports/duka_board_report.png`.

## Task 6 and Task 7 results
- **Pivot tables (school-type gap):** the Private minus Public gap in average score is 6.20, 6.35 and 4.72 points across the attendance bands (below 70%, 70-85%, 85% and above), and 5.69, 7.80, 5.00 and 3.59 points across the four study-hour quartiles. It is positive in all seven groups.
- **Trend line (np.polyfit):** average_score = 61.26 + 2.12 x study_hours, with R-squared 0.50. On average, one more study hour goes with 2.12 more points. Limitation: this is an association from one snapshot, not proof that extra study hours raise an individual learner's score, and the line is least reliable above about 12 hours, where only 29 learners are observed.

## Recommendations
1. **Target the programme by attendance and study habits, not by county or gender.** Screen for attendance below 70% or fewer than 3 study hours (the lowest quartile, up to 2.9 hours). This reaches 86.9% of At Risk learners with 39.0% of the learner population, and the 50 learners in both groups are 60% At Risk.
2. **Prioritise public schools within that group.** 94 of the 99 At Risk learners are in public schools, and the 337 flagged public-school learners contain 81.8% of all At Risk learners (an At Risk rate of 24.0%). Pilot with a comparison group so the effect can be measured before scaling.

## Limitations
These results are associations from a single snapshot of 1,200 learners, not proof of cause and effect: home support, motivation and prior attainment are not recorded. The school-type gap may reflect which families choose private schools rather than what the schools do. Study hours have no stated unit or period, the straight-line fit explains only half of the variation (R-squared 0.50), and a few scores are capped at 100. Some subgroups are small (for example, 61 private learners with attendance below 70%), and county differences are small enough to be explained by chance.
