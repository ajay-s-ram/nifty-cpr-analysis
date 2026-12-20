# NIFTY Daily Price Action & CPR Analysis

An exploratory quantitative study examining 5 years of daily **NIFTY 50 (`^NSEI`)** data (~Dec 2021 – Dec 2026) to test two Central Pivot Range (CPR) ideas:
1. Whether **CPR width** (Narrow / Average / Wide) predicts daily market regime (Trending / Moderate / Sideways).
2. Whether **opening position relative to CPR levels** (`BC` and `TC`) strongly influences close direction.

## Key Findings

### 1. Daily Range Baseline (1,234 trading days)
- **Range ≤ 1%:** 759 days (61.51%)
- **Range > 1%:** 475 days (38.49%)

### 2. CPR Width vs. Market Behaviour (Rolling 252-day quantiles)
Common trading intuition assumes *Narrow CPR → Trending* and *Wide CPR → Sideways*. In this dataset, **CPR width shows no meaningful positive lift over baseline**:

| CPR Category | Days | Expected Behaviour | Match % | Baseline % | Lift (pp) |
|---|---:|---|---:|---:|---:|
| Narrow | 213 | Trending | 10.80% | 13.34% | -2.54 |
| Average | 583 | Moderate | 49.06% | 48.57% | +0.48 |
| Wide | 186 | Sideways | 18.28% | 20.06% | -1.78 |

### 3. Next-Day Open vs. CPR Close Behaviour
Opening relative to CPR boundaries shows much stronger directional persistence:
- **Open > BC (803 days):** Closed above `BC` **72.60%** (583 days); probed below `BC` and reclaimed above on **23.41%** (188 days).
- **Open < TC (589 days):** Closed below `TC` **74.02%** (436 days); probed above `TC` and reclaimed below on **28.01%** (165 days).

## Repository Contents
- `notebooks/nifty_cpr_daily_analysis.ipynb` — Data download, CPR calculation, regime classification, and scenario tests.
- `requirements.txt` — Python dependencies.

## Quick Start
```bash
pip install -r requirements.txt
