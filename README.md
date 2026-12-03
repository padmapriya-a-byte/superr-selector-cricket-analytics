<!-- SupeRR Selector Season 2 | Root-level project landing page | Author: Padmapriya V -->

<div align="center">

# 🏏 SupeRR Selector — Season 2

### Data-Driven Cricket Player Scouting Through Pressure Performance Analysis

**Turning ball-by-ball cricket data into explainable, evidence-based player shortlists.**

[![Python](https://img.shields.io/badge/Python-Analysis-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-7B2CBF)](https://super-rr-ranking.netlify.app)

[**Open Live Dashboard ↗**](https://super-rr-ranking.netlify.app) · [**View Analysis Notebook**](RR_Super_Selector/notebook/RR_SuperR_Selector_Analysis.ipynb) · [**Read Project Report**](RR_Super_Selector/report/SupeRR_Selector.pdf)

</div>

---

## 👋 Project at a glance

SupeRR Selector Season 2 is a cricket analytics project built to identify **10 batters and 10 bowlers** whose measured performance in model-defined pressure situations compares favourably with their own non-pressure baseline.

Rather than ranking players only by career runs, wickets or reputation, this project builds a consistent comparison using ball-by-ball data, cricket-specific data handling, format-aware standardisation and a weighted player index.

The work is presented through an interactive dashboard, a detailed PDF report, a Python notebook and downloadable CSV shortlists.

> **Important interpretation:** The model index is a comparative scouting score under the assumptions documented here. It is not a win probability, a forecast of future performance or a direct measurement of a player's temperament.

## 🧭 Explore the project

| Start here | What you will find |
|---|---|
| [Live interactive dashboard](https://super-rr-ranking.netlify.app) | Player rankings, profiles and pressure-versus-baseline insights |
| [Project report (PDF)](RR_Super_Selector/report/SupeRR_Selector.pdf) | Full methodology, findings, sensitivity checks and limitations |
| [Analysis notebook](RR_Super_Selector/notebook/RR_SuperR_Selector_Analysis.ipynb) | Python workflow and analytical steps |
| [Top 10 batters (CSV)](RR_Super_Selector/output/RR_Final_Top10_Batters.csv) | Final batter shortlist and model metrics |
| [Top 10 bowlers (CSV)](RR_Super_Selector/output/RR_Final_Top10_Bowlers.csv) | Final bowler shortlist and model metrics |
| [Detailed project README](RR_Super_Selector/SupeRR_Selector_README.md) | Extended technical documentation |

## 📊 Dataset and scope

The analysis covers the **2022–2026** period and includes IPL seasons and competitions explicitly labelled T20I.

| Dataset scope | Count |
|---|---:|
| In-scope match records | **853** |
| Matches with ball-by-ball coverage | **837** |
| Deliveries analysed (innings 1 and 2) | **193,988** |
| In-scope match records without ball-by-ball data | **16** |

Other T20 competitions and Super Over innings were excluded. The 16 in-scope matches without ball-by-ball coverage could not contribute delivery-level observations.

## 🔄 How the analysis works

The workflow starts with raw match and delivery records and ends with a model-ranked shortlist. Each stage is intended to be auditable and understandable.

```mermaid
flowchart TD
    A[Raw cricket datasets<br/>Ball-by-ball, matches, players, teams, competitions] --> B[Data inspection and preparation<br/>Join records, validate fields, define scope]
    B --> C[Cricket-specific handling<br/>Legal balls, extras, dismissals, Super Overs]
    C --> D[Match-state calculation<br/>Evaluate situation before each delivery]
    D --> E[Pressure / non-pressure labels]
    E --> F[Batter analysis<br/>Strike rate, boundaries, dots, dismissals]
    E --> G[Bowler analysis<br/>Economy, wickets, dots, boundaries]
    F --> H[Format-wise standardisation<br/>Weighted model index]
    G --> H
    H --> I[Eligibility and sample reliability adjustment]
    I --> J[Sensitivity checks]
    J --> K[Final Top 10 batters and Top 10 bowlers]
    K --> L[CSV outputs, PDF report and interactive dashboard]
```

### Pressure is defined from the match state

A delivery is classified using the situation **immediately before it is bowled**, so the delivery's own outcome does not determine its pressure label.

- **Second innings:** pressure triggers use required run rate relative to the format median, wickets lost and balls remaining.
- **First innings:** pressure is estimated with proxy triggers based on wickets lost, balls remaining, overs elapsed and run rate. This is less direct than a chase-based definition.

The detailed thresholds are documented in the [technical report](RR_Super_Selector/report/SupeRR_Selector.pdf) and [extended README](RR_Super_Selector/SupeRR_Selector_README.md).

## 🧮 What goes into the player indices?

The model compares each player's pressure performance with their own non-pressure baseline. Measures are standardised within format before being combined.

<details>
<summary><strong>🏏 Batter model — expand methodology</strong></summary>

| Metric | Weight | Preferred direction |
|---|---:|---|
| Strike rate | +0.45 | Higher |
| Boundary-ball rate | +0.25 | Higher |
| Dot-ball rate | −0.20 | Lower |
| Dismissal rate | −0.10 | Lower |

**Eligibility per format**
- At least 100 pressure balls.
- At least 150 baseline balls.
- At least 8 pressure innings.

**Reliability adjustment:** `pressure balls / (pressure balls + 100)`

This is a heuristic sample-size adjustment, not a fitted empirical-Bayes estimate.

</details>

<details>
<summary><strong>🎯 Bowler model — expand methodology</strong></summary>

| Metric | Weight | Preferred direction |
|---|---:|---|
| Economy rate | −0.35 | Lower |
| Credited wicket rate per 100 balls | +0.35 | Higher |
| Dot-ball rate | +0.20 | Higher |
| Boundary-ball rate | −0.10 | Lower |

**Eligibility per format**
- At least 100 pressure balls.
- At least 150 baseline balls.
- At least 8 pressure innings.
- Format contributions are weighted by pressure-ball volume, capped at 300 balls.

**Reliability adjustment:** `pressure balls / (pressure balls + 100)`

The reliability adjustment is heuristic and is not a formal confidence interval.

</details>

## 🏆 Final player shortlists

These are the final **model-index rankings** stored in the repository CSV files.

<details open>
<summary><strong>🏏 Top 10 batters</strong></summary>

| Rank | Player | Format | Model index |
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

[Download batter shortlist (CSV)](RR_Super_Selector/output/RR_Final_Top10_Batters.csv)

</details>

<details open>
<summary><strong>🎯 Top 10 bowlers</strong></summary>

| Rank | Player | Format | Model index |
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

[Download bowler shortlist (CSV)](RR_Super_Selector/output/RR_Final_Top10_Bowlers.csv)

</details>

## 🔍 Selected insights

- **Shashank Singh** ranked first among batters with a model index of **1.152**; his pressure strike rate was 179.3 versus a baseline of 123.6.
- **Reeza Hendricks** ranked second with an index of **1.027** and a pressure strike rate of 179.4 versus 127.6 at baseline.
- **Umran Malik** ranked first among bowlers with an index of **1.119**; his pressure economy was 7.34 versus 10.42 at baseline.
- **Mohammad Nawaz** ranked second among bowlers with an index of **1.018** and pressure economy of 5.78 versus 7.55 at baseline.

The player index combines multiple metrics; these examples should not be interpreted as rankings based on one statistic alone.

## 🧪 Sensitivity and robustness

The shortlist was tested by changing the second-innings required-run-rate multiplier while keeping the other pressure triggers fixed.

| Alternative pressure threshold | Batter overlap with main Top 10 | Bowler overlap with main Top 10 |
|---|---:|---:|
| Lower threshold: 1.15× | 7 / 10 | 8 / 10 |
| Higher threshold: 1.35× | 8 / 10 | 8 / 10 |

The overlap indicates that some names change when the pressure threshold changes. The shortlisted players should be interpreted in the context of the model rules.

## 🖥️ Dashboard and deliverables

<div align="center">

### Explore the interactive dashboard

[![Open dashboard](https://img.shields.io/badge/OPEN-LIVE%20DASHBOARD-6f42c1?style=for-the-badge)](https://super-rr-ranking.netlify.app)

**[Launch SupeRR Selector Dashboard ↗](https://super-rr-ranking.netlify.app)**

</div>

The dashboard provides an overview of the dataset, searchable and filterable player rankings, individual player profiles, pressure-versus-baseline comparisons, model criteria, eligibility/reliability explanations, sensitivity results and limitations.

| Deliverable | Repository file |
|---|---|
| Interactive dashboard (HTML) | [SupeRR_Selector_.html](RR_Super_Selector/report/SupeRR_Selector_.html) |
| Research report (PDF) | [SupeRR_Selector.pdf](RR_Super_Selector/report/SupeRR_Selector.pdf) |
| Python analysis | [RR_SuperR_Selector_Analysis.ipynb](RR_Super_Selector/notebook/RR_SuperR_Selector_Analysis.ipynb) |
| Batter output | [RR_Final_Top10_Batters.csv](RR_Super_Selector/output/RR_Final_Top10_Batters.csv) |
| Bowler output | [RR_Final_Top10_Bowlers.csv](RR_Super_Selector/output/RR_Final_Top10_Bowlers.csv) |

## 🚀 Reproducing the analysis

The notebook was developed in **Google Colab** and contains Colab/Google Drive-specific file paths. To reproduce it:

1. Open the [analysis notebook](RR_Super_Selector/notebook/RR_SuperR_Selector_Analysis.ipynb) in Google Colab.
2. Obtain the original data pack from an authorised source. The raw dataset is not required to view the dashboard or final CSV results.
3. Upload the data pack in Colab and update the ZIP and extracted-folder paths in the notebook to match the uploaded file names.
4. Run the notebook sections in sequence, ensuring that the required intermediate analysis files are available before running later sections.
5. Compare the generated final results with the committed CSV files in the `output/` folder.

**Environment:** Python, Pandas, NumPy and Jupyter/Google Colab. Some notebook sections also use Google Drive and Excel-writing support. The notebook's paths may need adjustment; it is not currently packaged as a one-click local setup.

## ⚠️ Limitations and responsible interpretation

- Pressure thresholds and metric weights are analytical design choices. Different choices can change rankings.
- First-innings pressure is inferred because there is no target to chase.
- The reliability adjustment is heuristic; it is not a formal confidence interval.
- The model does not adjust for opponent strength, venue, player role, match phase or batting/bowling position.
- Sixteen in-scope matches lack ball-by-ball data.
- Non-standard extras coding can affect comparability.
- The index does not measure psychology, composure or leadership, and it does not estimate win probability.
- Historical performance does not guarantee future performance or confirm player availability in an auction.

**Use the shortlist as a starting point for further scouting**, alongside role fit, recent form, opposition context and video evidence—not as an automatic auction decision.

## 📁 Repository structure

```text
superr-selector-cricket-analytics/
├── README.md  ← This landing page (repository root)
└── RR_Super_Selector/
    ├── data/
    │   └── 6af458274c1e8_data_pack.zip
    ├── notebook/
    │   └── RR_SuperR_Selector_Analysis.ipynb
    ├── output/
    │   ├── RR_Final_Top10_Batters.csv
    │   └── RR_Final_Top10_Bowlers.csv
    ├── report/
    │   ├── SupeRR_Selector_.html
    │   └── SupeRR_Selector.pdf
    └── SupeRR_Selector_README.md
```

## 👩‍💻 Author

<div align="center">

# **PADMAPRIYA V**

**AI & Data Science | Data Analytics | Python**

*Turning raw data into clear, evidence-based insights.*

[![GitHub](https://img.shields.io/badge/GitHub-padmapriya--a--byte-181717?logo=github)](https://github.com/padmapriya-a-byte)
[![Portfolio](https://img.shields.io/badge/Personal%20Portfolio-Visit-0A66C2)](https://padmapriya-ai-portfolio.vercel.app)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Padmapriya%20V-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/padmapriya-v-546393353)

</div>

---

<div align="center">

**SupeRR Selector — Season 2** · Built with Python, Pandas and cricket data.

</div>
