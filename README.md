# 📈 Market Regime Detection with Gaussian Hidden Markov Models (S&P 500)

📓 [Notebook](code.ipynb) · 📑 [Slides (PDF)](side.pdf)

---

## 📌 Table of Contents
- [Problem](#-problem)
- [Data & Features](#-data--features)
- [Methodology](#-methodology)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Results](#-results)
- [Tech Stack](#-tech-stack)

---

## 🎯 Problem
Financial markets switch between hidden **regimes**, such as calm bull markets, volatile sell-offs and sideways periods. These regimes cannot be observed directly, but they matter for **risk management and investment decisions**.

This project uses an unsupervised **Gaussian Hidden Markov Model** to segment more than 35 years of S&P 500 history into regimes, using only price-derived features.

## 🗂 Data & Features
- **Source:** S&P 500 index from the Yahoo Finance API (1990 – 2025), stored in `data.xlsx`.
- **Engineered features:**

| Feature | Meaning |
|---|---|
| `log_return` | Daily log return of the close price |
| `volatility` | Rolling standard deviation of returns |
| `drawdown` | Distance from the running maximum price |

## 🔬 Methodology
1. **Preprocessing:** parse dates, remove NaN/Inf values, sort by time.
2. **Scaling:** `StandardScaler` on all features.
3. **Model:** **Gaussian HMM with K = 3 hidden states**, trained with the **Baum-Welch (EM)** algorithm.
4. **Inference:**
   - **Viterbi** → most likely regime sequence;
   - **Forward-Backward** → posterior probability of each regime at each day.
5. **Interpretation:** per-regime statistics (mean/std of return, volatility, drawdown) to label regimes (Bull / Bear / Sideways), plus the **transition matrix**.

## 📈 Power BI Dashboard
<img src="powerbi/dashboard.png" width="900" alt="Power BI dashboard: S&P 500 close, regime share by year, transition matrix and annualized return by regime" />

The notebook keeps its outputs only as screenshots, so the dashboard re-runs the notebook's final model on `data.xlsx` (features `log_return`, `volatility`, `drawdown`; `StandardScaler`; 3-state `GaussianHMM`, full covariance, `random_state=42`) and exports the daily regimes, the transition matrix and per-regime statistics to [`powerbi/data/`](powerbi/data/). States are named by their average volatility.

- **9,031 trading days (1990–2025).** Calm days return **21.8%** a year (mean daily log return × 252), Moderate days 5.6% and Turbulent days **−1.1%**.
- **Turbulent covers 35.5% of days** and has the deepest average drawdown (−24%). It covers almost all of 2001–06 and 2008–11, most of 2022 and the COVID crash (78 of 94 trading days from mid-February to June 2020), so it tracks long drawdown periods, not only the crash weeks. Unlike the notebook figure below, this refit keeps 2003–06 in the Turbulent state.
- **Regimes are very persistent:** self-transition probabilities are 0.974 (Calm), 0.967 (Moderate) and 0.994 (Turbulent), so a Turbulent spell lasts about 170 trading days on average.

<details>
<summary><b>Open the dashboard in Power BI Desktop</b></summary>

The dashboard is a **Power BI Project** ([`powerbi/MarketRegimes.pbip`](powerbi/)): the semantic model (TMDL) and the report (PBIR) are plain-text files, so every change shows up as a normal Git diff. It reads only the small CSV extracts in [`powerbi/data/`](powerbi/data/).

1. Install Power BI Desktop and turn on the Power BI Project (PBIP), TMDL and PBIR options under *File → Options and settings → Options → Preview features* (newer versions may already have them on).
2. Open `powerbi/MarketRegimes.pbip`.
3. *Home → Transform data → Edit parameters* → set **DataFolder** to the full path of this repo's `powerbi\data\` folder (keep the trailing `\`), then click **Refresh**.
</details>

## 📊 Results
**S&P 500 close price colored by the detected regime**
<img src="results/Screenshot%202026-07-30%20232844.png" width="850" alt="Regimes over time" />

- The model separates a **turbulent / bear regime** (blue) that lines up with real crises: dot-com crash (2001–03), global financial crisis (2008–11), COVID-19 (2020) and 2022, from a **steady bull regime** (orange) and the **low-volatility 1990s regime** (green).

**Transition matrix**: regimes are highly persistent
<img src="results/Screenshot%202026-07-30%20232923.png" width="380" alt="Transition matrix" />

- Self-transition probabilities of **0.97 – 0.99** mean that once the market enters a regime, it tends to stay there. This is useful for regime-aware risk control.

**Posterior regime probabilities (Forward-Backward)**
<img src="results/Screenshot%202026-07-30%20232913.png" width="850" alt="Regime probabilities" />

Other outputs, such as return distributions per regime, are in [`results/`](results/).

## 🛠 Tech Stack
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![hmmlearn](https://img.shields.io/badge/hmmlearn-GaussianHMM-4B8BBE?style=for-the-badge) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black) ![Power BI](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
