# SupeRR Selector – Season 2
## Data-Driven Player Scouting: Pressure Performance Analysis

**Prepared by: Padmapriya V**

---

## 1. Project Overview

SupeRR Selector Season 2 is a cricket analytics challenge focused on identifying batters and bowlers who maintain strong performance in demanding match situations.

The objective of this project was to compare each player's performance in model-defined pressure situations with their own non-pressure baseline, then create a shortlist of 10 batters and 10 bowlers.

The analysis uses a rule-based pressure model and a weighted player index. The index is a comparative scouting score; it is not a win probability, a forecast of future performance, or a direct measurement of a player's temperament.

## 2. Dataset and Scope

The analysis covers the 2022–2026 period and includes:

- IPL seasons and competitions explicitly labelled T20I.
- 853 match records in scope.
- 837 match records with ball-by-ball coverage.
- 193,988 deliveries analysed from innings 1 and 2.
- 16 in-scope match records without ball-by-ball data.

Other T20 competitions and Super Over innings were excluded from the analysis.

Player IDs were used as identity keys when joining records. Player names are display labels.

## 3. Tools and Workflow

The project workflow used Python-based data analysis and an interactive HTML dashboard to present the findings.

The analysis journey can be summarised as:

1. Load and inspect the supplied cricket datasets.
2. Understand match, innings, player and ball-by-ball fields.
3. Prepare the analysis population for the 2022–2026 IPL and T20I scope.
4. Apply cricket-specific delivery and dismissal handling.
5. Label deliveries as pressure or non-pressure using the match state before the delivery.
6. Calculate batter and bowler performance measures in both situations.
7. Standardise measures within format and calculate weighted player indices.
8. Apply eligibility and sample-size reliability adjustments.
9. Test shortlist sensitivity under an alternative pressure threshold.
10. Present the final 20 players and their profiles in the dashboard.

## 4. Data Preparation and Cricket-Specific Handling

The analysis applied the following data rules:

- Only innings 1 and 2 were included.
- Super Over innings were excluded.
- Wides and Overstep deliveries were excluded from legal-ball denominators.
- Byes and leg-byes were excluded from bowler-charged runs.
- Bowler-credited wickets included Caught, Bowled, LBW, Stumped and Hit Wicket.
- Run Outs were not counted as bowler-credited wickets.
- Sixteen in-scope match records did not have ball-by-ball coverage and therefore could not contribute delivery-level observations.

The dashboard also flags that non-standard extras coding can affect comparability. These data-handling rules are important because the same delivery can affect batter runs, bowler runs conceded, legal-ball counts and wicket totals differently.

## 5. How Pressure Was Defined

A delivery was labelled using the match state immediately before it was bowled. This avoids using the outcome of the delivery itself to decide whether that same delivery was under pressure.

### Second innings

A delivery was considered pressure-related if at least one of these conditions applied:

- Required run rate was at least 1.25 times the format median (IPL: 9.30 runs per over; T20I: 8.45 runs per over).
- At least 6 wickets had been lost with 60 or fewer balls remaining.
- 30 or fewer balls remained and the required run rate was at least the format median.

### First innings

Because there is no target to chase in the first innings, pressure was estimated using proxy conditions:

- 5 or more wickets lost, 72 balls remaining and 8 overs elapsed.
- 7 or more wickets lost and 90 balls remaining.
- Run rate at least 1.25 times the format median, with 3 or more wickets lost after 8 overs.

These thresholds are analytical design choices, not a universal definition of pressure in cricket. First-innings pressure is an inferred proxy and is less direct than pressure during a chase.

## 6. Batter Analysis

The batter model compared pressure performance with each batter's non-pressure baseline across four dimensions:

| Measure | Weight | Preferred direction |
|---|---:|---|
| Strike rate | +0.45 | Higher |
| Boundary-ball rate | +0.25 | Higher |
| Dot-ball rate | −0.20 | Lower |
| Dismissal rate | −0.10 | Lower |

The model used pressure and baseline values for each measure. The measures were standardised within format before being combined into the weighted batter index.

### Batter eligibility and reliability

For each format, the eligibility requirements were:

- At least 100 pressure balls.
- At least 150 baseline balls.
- At least 8 pressure innings.

Smaller pressure samples were discounted using the reliability multiplier:

`Reliability multiplier = pressure balls / (pressure balls + 100)`

This is a heuristic sample-size adjustment, not a fitted empirical-Bayes estimate.

### Final Top 10 Batters

The following order is the dashboard's model-index ranking.

| Rank | Batter | Format | Model Index |
|---:|---|---|---:|
| 1 | Shashank Singh | T20 | 1.152 |
| 2 | Reeza Hendricks | T20I | 1.027 |
| 3 | Mohammad Nabi | T20I | 0.799 |
| 4 | David Miller | T20 | 0.770 |
| 5 | Fakhar Zaman | T20I | 0.704 |
| 6 | Dasun Shanaka | T20I | 0.662 |
| 7 | Jaker Ali Anik | T20I | 0.660 |
| 8 | Mark Chapman | T20I | 0.581 |
| 9 | Sanju Samson | T20 | 0.555 |
| 10 | Babar Azam | T20I | 0.517 |

### Selected batter insights

- Shashank Singh ranked first with a model index of 1.152. His pressure strike rate was 179.3 compared with a baseline of 123.6.
- Reeza Hendricks ranked second with an index of 1.027 and a pressure strike rate of 179.4 compared with 127.6 at baseline.
- Fakhar Zaman recorded the largest strike-rate change among the listed batters (+56.9), from 123.6 to 180.5. His pressure sample was 118 balls.
- Sanju Samson recorded the highest pressure strike rate in the shortlist at 190.2, compared with a baseline of 147.5.
- The model does not rank players on strike rate alone; boundary frequency, dot-ball frequency and dismissal rate also contribute.

## 7. Bowler Analysis

The bowler model compared pressure performance with each bowler's non-pressure baseline across four dimensions:

| Measure | Weight | Preferred direction |
|---|---:|---|
| Economy rate | −0.35 | Lower |
| Credited wicket rate per 100 balls | +0.35 | Higher |
| Dot-ball rate | +0.20 | Higher |
| Boundary-ball rate | −0.10 | Lower |

The measures were standardised within format before being combined into the weighted bowler index.

### Bowler eligibility and reliability

The same per-format eligibility and reliability rules were applied:

- At least 100 pressure balls.
- At least 150 baseline balls.
- At least 8 pressure innings.
- Format contributions were weighted by pressure-ball volume, capped at 300 balls.
- Reliability multiplier = pressure balls / (pressure balls + 100).

The reliability adjustment is heuristic and should not be interpreted as a formal statistical confidence interval.

### Final Top 10 Bowlers

The following order is the dashboard's model-index ranking.

| Rank | Bowler | Format | Model Index |
|---:|---|---|---:|
| 1 | Umran Malik | T20 | 1.119 |
| 2 | Mohammad Nawaz | T20I | 1.018 |
| 3 | Mohit Sharma | T20 | 0.984 |
| 4 | Abrar Ahmed | T20I | 0.973 |
| 5 | Sunil Narine | T20 | 0.878 |
| 6 | Suyash Sharma | T20 | 0.844 |
| 7 | Rasikh Salam | T20 | 0.837 |
| 8 | Anshul Kamboj | T20 | 0.822 |
| 9 | Eshan Malinga | T20 | 0.683 |
| 10 | Jimmy Neesham | T20I | 0.673 |

### Selected bowler insights

- Umran Malik ranked first with a model index of 1.119. His pressure economy was 7.34 compared with 10.42 at baseline, and his credited wicket rate was 62.1 per 100 balls compared with 29.2.
- Mohammad Nawaz ranked second with an index of 1.018. His pressure economy was 5.78 compared with 7.55 at baseline.
- Mohit Sharma ranked third with an index of 0.984 and recorded 56.6 credited wickets per 100 pressure balls, compared with 23.7 at baseline.
- Sunil Narine ranked fifth and showed a pressure economy of 5.74 compared with 7.26 at baseline.
- The bowler index combines run prevention, wicket-taking, dot-ball creation and boundary prevention rather than relying on economy alone.

## 8. Robustness and Sensitivity Testing

The shortlist was tested by changing the second-innings required-run-rate multiplier while keeping the other pressure triggers fixed.

| Alternative threshold | Batter overlap with main Top 10 | Bowler overlap with main Top 10 |
|---|---:|---:|
| Lower threshold: 1.15× | 7 / 10 | 8 / 10 |
| Higher threshold: 1.35× | 8 / 10 | 8 / 10 |

The overlap results show that some names change when the pressure threshold changes. The shortlist should therefore be interpreted in the context of the stated model rules.

## 9. Interactive Dashboard

The interactive dashboard presents the analysis in a navigable format.

It includes:

- An overview of the dataset and project scope.
- Searchable and filterable batter and bowler rankings.
- Individual player profiles.
- Pressure-versus-baseline comparisons.
- The weighted model criteria.
- Eligibility and reliability-adjustment explanations.
- Sensitivity results and limitations.

Each player profile shows the model index, pressure and baseline sample information, and comparisons across the relevant performance measures.

## 10. Limitations and Responsible Interpretation

The results should be used as a shortlist for further scouting, not as an automatic auction decision.

Key limitations include:

- Pressure thresholds and metric weights are analytical design choices; alternative choices can change rankings.
- First-innings pressure is inferred because there is no target to chase.
- The reliability adjustment is heuristic; formal confidence intervals were not calculated in this model.
- The model does not adjust for opponent strength, venue, player role, match phase or batting/bowling position.
- Sixteen in-scope matches lack ball-by-ball data.
- Non-standard extras coding can affect comparability.
- The model index does not measure psychology, composure, leadership or probability of winning.
- Historical performance does not guarantee future performance or confirm a player's availability in an auction.

The final 20 names are evidence-based candidates under this defined pressure model. Role fit, recent form, opposition context and video evidence should be reviewed before any real-world selection decision.

## 11. Project Deliverables

The project materials can be organised as follows:

- **Analysis notebook:** the Python notebook used for data preparation and analysis.
- **Dashboard:** the interactive HTML dashboard containing rankings and individual player profiles.
- **Top 10 Batters CSV:** player rankings and batter performance metrics extracted from the dashboard.
- **Top 10 Bowlers CSV:** player rankings and bowler performance metrics extracted from the dashboard.
- **README:** this document describing the project journey, methodology, findings and limitations.

## 12. Final Summary

This project started with cricket match and ball-by-ball data and developed a rule-based method to compare player performance in pressure and non-pressure situations.

The analysis combined four performance dimensions for batters and four for bowlers, applied format-specific standardisation and sample-size reliability adjustments, and tested how the shortlist changed under alternative pressure thresholds.

The final outcome was a shortlist of 10 batters and 10 bowlers, supported by player-level comparisons and an interactive dashboard.

**The central idea of the project is simple: compare players with their own baseline, make the assumptions visible, and use the resulting evidence to support better scouting decisions.**
