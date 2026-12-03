# ATM Intelligence: Demand Forecasting with Data Mining

Data Mining project for **FinTrust Bank Ltd.** (a case-study scenario, not a real bank), which manages 3,000+ ATMs. Some ATMs run out of cash on high-demand days while others sit overfilled. This project uses data mining to understand ATM cash demand and to support data-driven refill decisions.

## Contents
| File | Stage |
|---|---|
| [`FA2_ATM_Insights_Planner.ipynb`](FA2_ATM_Insights_Planner.ipynb) | **FA-2 main script**: Stage 3 EDA · Stage 4 K-Means clustering of ATMs · Stage 5 anomaly detection (Z-score, IQR, Isolation Forest, LOF) · Stage 6 interactive planner |
| [`FA1_ATM_Preprocessing.ipynb`](FA1_ATM_Preprocessing.ipynb) | FA-1: Stage 1 project scope · Stage 2 preprocessing (missing values, dates, encoding, normalisation, logic checks) |
| `data/atm_cash_management_dataset.csv` | Raw dataset (5,658 records, 50 ATMs, 2022–2023) |
| `outputs/` | `atm_clusters.csv`, `anomalies.csv`, `cash_load_plan.csv` produced by the FA-2 script |
| `figures/` | Charts used in the FA-1 storyboard |

## How to run
**Google Colab (no setup needed):** [Open FA-2 in Colab](https://colab.research.google.com/github/kavin-beep/atm-demand-forecasting/blob/main/FA2_ATM_Insights_Planner.ipynb), then `Runtime → Run all`. The notebook downloads the dataset from this repo automatically (with a CDN mirror as backup), and the planner dropdowns are live in Colab.
FA-1: [Open in Colab](https://colab.research.google.com/github/kavin-beep/atm-demand-forecasting/blob/main/FA1_ATM_Preprocessing.ipynb)

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook FA2_ATM_Insights_Planner.ipynb
```
All random steps use `RANDOM_STATE = 42`, so results are reproducible. The notebooks are committed with their outputs, so results can be read on GitHub without running anything.

## Key findings
- Today's withdrawals predict next-day demand strongly (**r = 0.90**), while the cash already loaded has **no relationship** with it (r ≈ 0). That mismatch is the root cause of the stock-outs and overfills.
- **Special events raise next-day demand by 16%** (p < 0.001). Weekends, salary days, weather and competitor ATMs change demand by less than 3%.
- **3 ATM clusters:** High-Demand (24 ATMs, stable), Event-Sensitive (11 ATMs, +24% after events), Cash-Stress Prone (15 ATMs, about 2× the stress rate).
- **80 confirmed anomalies** (at least 2 of 4 methods agree): 36 spikes (cash-out risk) and 44 drops (overstock risk).
- The planner recommends a **P90-based cash load per ATM**, with an optional event uplift.
