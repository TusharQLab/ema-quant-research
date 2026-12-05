# EMA Quant Research

**A quantitative event-study investigation of Exponential Moving Average (EMA) behaviour across ~500 NSE stocks, examining trend structure, price-to-EMA relationships, pullback dynamics, extension behaviour and out-of-sample statistical persistence.**

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/ema-quant-research/blob/main/Ema_Research.ipynb)
![Python](https://img.shields.io/badge/Python-Quantitative%20Research-blue)
![Market](https://img.shields.io/badge/Market-NSE%20India-orange)
![Analysis](https://img.shields.io/badge/Analysis-Event%20Study-green)
![Validation](https://img.shields.io/badge/Validation-Out%20of%20Sample-purple)

---

## Overview

**EMA Quant Research** is an empirical quantitative research project designed to investigate how price behaves around Exponential Moving Averages across approximately 500 NSE-listed stocks.

The study evaluates whether EMA-related conditions contain measurable information about subsequent stock performance, rather than assuming that conventional technical-analysis patterns provide reliable trading signals.

The research covers daily and weekly market data, examining multiple dimensions of EMA behaviour:

- Price distance from medium- and long-term EMAs.
- EMA slope, alignment and separation.
- Consecutive closes above and below EMAs.
- Pullback depth and EMA reclaim probabilities.
- Trend persistence and extension behaviour.
- EMA support, touches and breakdown events.
- Golden crosses, death crosses and retests.
- Daily and weekly trend relationships.
- Machine-learning-based predictive experiments.

The objective is to distinguish historically persistent relationships from patterns that weaken or fail when evaluated on unseen data.

**Research report:** [Full PDF Report](report/EMA_Research_Report.pdf) | [HTML Report](report/EMA_Research_Report.html)

**Research notebook:** [Ema_Research.ipynb](Ema_Research.ipynb)

---

## Key Research Findings

The most important discovery was not an EMA crossover.

The strongest and most repeatable relationship was the association between price weakness below medium- and long-term EMAs and subsequent relative underperformance.

### Research summary

| Research category | Key observation | Evidence |
|---|---|---|
| EMA Distance | Price below medium- and long-term EMAs was associated with weaker subsequent relative returns | Grade A |
| EMA Slope | Negative EMA slopes consistently showed weaker relative performance | Grade A |
| Pullback Depth | Shallow breakdowns had higher EMA reclaim probabilities than deeper breakdowns | Grade A |
| Trend Extension | Greater EMA extensions were associated with higher conditional up-leg termination probabilities | Grade A |
| Trend Persistence | Persistent positive EMA structure showed positive out-of-sample associations | Grade B |
| EMA Support | Selected EMA touch and breakdown-history conditions showed positive associations | Grade A |
| EMA Crossovers | Most crossover findings were weak or unstable out of sample | Mostly C |
| Daily + Weekly Agreement | Limited independent predictive improvement demonstrated | Mostly C |
| Machine Learning | Greater model complexity did not produce consistent out-of-sample improvements | Exploratory |

*Grades reflect the research report's evidence classifications. They do not represent guaranteed trading reliability.*

### 1. EMA Distance & Relative Performance

The research examined fixed-width, decile and ATR-normalised price-distance conditions across multiple EMA periods.

One of the strongest results was the consistency of negative excess returns when stocks traded below medium- and long-term EMAs.

- 114 of 136 Grade A/B EMA-distance bins showed negative TEST excess returns.
- The negative relationship appeared across IS, VAL and TEST.
- It remained visible in analysis using first observations of pullback episodes.

**Selected out-of-sample results (2021 onward):**

| EMA condition | TEST sample | TEST excess return |
|---|---:|---:|
| Daily EMA200, approximately -11.58% to -5.66% | 63,779 | -1.115 pp |
| Daily EMA150, -8% to -5% | 43,450 | -1.099 pp |
| Daily EMA100, -5% to -2% | 65,066 | -0.950 pp |
| Weekly EMA40, -10% to -4% | 15,973 | -1.143 pp |
| Weekly EMA50, -10% to -4% | 14,226 | -1.105 pp |

**Practical application:** Calculate the percentage distance between closing price and EMA50, EMA100, EMA150 and EMA200. Use these values to identify structurally weak stocks and investigate whether excluding them improves long-only stock selection.

### 2. Pullback Depth & EMA Reclaim Behaviour

The study examined the probability of price reclaiming an EMA within five trading sessions following its first close below that EMA during an uptrend.

**Daily EMA20 — TEST period:**

| Breakdown depth | Reclaim probability | Median reclaim time |
|---|---:|---:|
| 0% to -2% | 67.7% | 2 days |
| -2% to -5% | 48.7% | 5 days |

The probability of reclaiming the EMA deteriorated as breakdown depth increased.

**Practical application:** Build a shallow-pullback watchlist by identifying stocks that close 0–2% below EMA20 after an established uptrend. Monitor whether they reclaim EMA20 within five sessions.

A potential next experiment is to evaluate next-open entries after a confirmed reclaim, with independently tested stop-loss and exit rules.

*Reclaim probability is not the probability of a profitable trade.*

### 3. EMA Extension & Trend Exhaustion

The research investigated the relationship between price extension above an EMA and the probability of an ongoing upward leg ending within the reached distance bin.

**Daily EMA50 — TEST period:**

| Distance above EMA50 | Conditional up-leg termination probability |
|---|---:|
| 0–2% | 9.0% |
| 2–5% | 18.9% |
| 5–8% | 23.1% |
| 8–12% | 34.2% |
| 12–15% | 29.4% |
| 15–20% | 42.6% |
| 20–30% | 65.6% |

The broad relationship indicates that greater extensions were increasingly associated with the end of an upward leg.

**Practical application:** Add EMA-distance classifications to a momentum scanner. Distinguish stocks trading near their EMA from substantially extended stocks.

Use this as an entry-timing and risk-monitoring variable rather than an automatic reversal or short signal.

### 4. EMA Slope & Trend Structure

Negative EMA slopes were consistently associated with weaker subsequent relative performance.

Selected TEST results:

| Timeframe | EMA condition | TEST excess |
|---|---|---:|
| Daily | Negative EMA100 slope bin | -0.966 pp |
| Daily | Negative EMA20 slope bin | -0.924 pp |
| Daily | Negative EMA50 slope bin | -0.907 pp |
| Weekly | Negative EMA10 slope bin | -0.936 pp |
| Weekly | Negative EMA50 slope bin | -0.920 pp |

The research also found negative associations for persistent closes below selected medium-term EMAs.

**Practical application:** Track EMA direction, EMA alignment and consecutive closes above or below important averages. These features can form a trend-quality classification system instead of relying exclusively on crossover events.

### 5. Trend Persistence & Continuation

Some positive out-of-sample relationships appeared when an upward EMA structure persisted across multiple sessions.

| Condition | TEST sample | TEST excess |
|---|---:|---:|
| 31–61 consecutive closes above EMA20 | 29,537 | +1.119 pp |
| 61–101 consecutive closes above EMA20 | 3,707 | +1.991 pp |
| Persistent positive EMA20 slope | 47,434 | +1.138 pp |

These were Grade B findings.

**Practical application:** Identify stocks maintaining positive EMA structure over multiple sessions and investigate whether pullbacks within those established trends offer better entry conditions than simply buying a fresh crossover.

### 6. EMA Crossovers & Multi-Timeframe Analysis

Despite their widespread use, most standalone crossover conditions did not produce strong and stable out-of-sample results.

The daily EMA20/50 death cross recorded:

- TEST observations: 5,806.
- TEST excess: -0.565 pp.
- p-value: 0.050.
- Grade: A, borderline.

Most other crossover conditions showed weaker or unstable findings.

The research also did not establish meaningful independent out-of-sample improvement from automatically combining daily and weekly EMA confirmation.

**Practical application:** Prioritise distance, slope, alignment and persistence as research features. Use weekly EMA conditions as separate context variables rather than assuming that daily/weekly agreement necessarily improves every trading setup.

---

## Key Practical Applications

The results can be translated into several research-screening workflows.

These are proposed implementations based on the historical findings, not independently validated trading strategies.

### 1. Trend Deterioration Scanner

**Objective:** Identify stocks exhibiting deteriorating medium- and long-term price structure.

Suggested screening variables:

- Closing price relative to EMA50, EMA100 and EMA200.
- Percentage distance below each EMA.
- Daily EMA50 and EMA100 slope.
- Consecutive closes below EMA50.
- Weekly EMA10/20 structure.

**Potential use:** Create a daily watchlist of structurally weak stocks and investigate these conditions as long-side exclusion filters.

### 2. Shallow EMA20 Pullback Scanner

**Objective:** Identify potential recovery setups within established upward trends.

Suggested workflow:

1. Identify stocks with healthy EMA50/100 structure.
2. Detect the first daily close below EMA20.
3. Calculate breakdown depth.
4. Classify shallow and deep pullbacks.
5. Monitor EMA reclaim within five sessions.
6. Evaluate next-session-open entry after confirmation.

**Potential use:** Investigate whether shallow pullback and reclaim behaviour can generate positive portfolio expectancy when combined with appropriate risk management.

### 3. EMA Extension Monitor

**Objective:** Identify stocks that may be extended relative to their medium-term trend.

Suggested variables:

- Daily EMA20 distance.
- Daily EMA50 distance.
- Weekly EMA10/20 distance.
- ATR-normalised EMA distance.
- Distance classification by percentage range.

**Potential use:** Identify potentially late entries and investigate whether waiting for consolidation or EMA catch-up improves entry quality.

### 4. Trend Quality Dashboard

**Objective:** Evaluate the broader structure of each stock.

Suggested variables:

| Feature | Purpose |
|---|---|
| EMA20/50/100/200 | Price and trend alignment |
| EMA slopes | Direction of underlying trend |
| EMA separation | Distance between trend averages |
| Consecutive closes | Trend persistence |
| ADX | Independent trend-strength measurement |
| Relative strength | Stock performance against NIFTY50 |
| ATR | Volatility and normalised distance |
| Market regime | Broader market context |

This framework can be extended with sector-relative strength and volume analysis in future experiments.

---

## Research Methodology

The project follows a chronological event-study framework to evaluate EMA relationships without relying solely on in-sample performance.

### 1. Market Data Collection

- Approximately 500 NSE-listed stocks.
- Historical daily OHLCV data.
- Weekly observations constructed from daily data.
- Yahoo Finance market data using `yfinance`.
- Split-adjusted price data.
- Raw market data is not included in the repository.

### 2. Chronological Validation

The research uses three separate chronological periods:

| Dataset | Period | Research purpose |
|---|---|---|
| IS | 2007–2016 | Initial research and threshold selection |
| VAL | 2017–2020 | Validation |
| TEST | 2021 onward | Out-of-sample evaluation |

Thresholds were fixed using IS rather than tuned on the hidden TEST period.

### 3. Event Construction

- Signals evaluated at completed candle closes.
- Entries referenced to the next session's open.
- No look-ahead in event timing.
- Daily and weekly feature construction.
- Overlapping events explicitly considered.
- Episode-start robustness evaluation.

### 4. Statistical Inference

The analysis incorporated:

| Method | Purpose |
|---|---|
| Clustered bootstrap | Account for stock and quarter clustering |
| Newey-West errors | Adjust inference for serial correlation and heteroskedasticity |
| Benjamini-Hochberg FDR | Control false discovery rates within individual studies |
| Confidence intervals | Quantify uncertainty around estimated effects |
| p-values | Evaluate evidence against zero-effect hypotheses |
| Walk-forward analysis | Examine persistence across historical periods |
| Cost sensitivity | Evaluate selected findings under hypothetical transaction costs |

---

## Experimental Coverage

The research examined multiple EMA-related hypotheses and feature families.

| Experiment | Research focus |
|---|---|
| EMA Distance | Price distance from daily and weekly EMAs |
| EMA Slope | Trend direction and slope magnitude |
| EMA Stacking | Bullish and bearish EMA arrangements |
| EMA Spread | Separation between short- and long-term EMAs |
| Consecutive Closes | Persistence above and below EMAs |
| Pullback Events | First close below EMA and breakdown depth |
| EMA Reclaim | Recovery probability and reclaim time |
| EMA Support | EMA touch history and breakdown frequency |
| Trend Persistence | Duration of trend and slope persistence |
| Extension Analysis | Price extension and up-leg termination |
| Crossovers | Golden crosses, death crosses and retests |
| Multi-Timeframe | Daily and weekly EMA combinations |
| Opening Gaps | Gap magnitude and distance from previous EMA |
| Machine Learning | Ridge regression, interaction models and gradient boosting |
| Exceptional Rallies | Characteristics of the top 1% of 60-session forward returns |
| Cost Sensitivity | Hypothetical transaction-cost scenarios |

---

## Output & Research Report

The project contains the complete research notebook and final reports.

| File | Description |
|---|---|
| `Ema_Research.ipynb` | Main research notebook containing the analytical workflow |
| `EMA_Research_Report.pdf` | Complete 20-page research report |
| `EMA_Research_Report.html` | HTML version of the research report |

The report presents the research findings, statistical results, experiment comparisons, out-of-sample evaluation, robustness analysis and limitations.

**[Open PDF Research Report](report/EMA_Research_Report.pdf)**

**[Open HTML Research Report](report/EMA_Research_Report.html)**

---

## Repository Structure

```text
ema-quant-research/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── Ema_Research.ipynb
│
└── report/
    ├── EMA_Research_Report.pdf
    └── EMA_Research_Report.html
```

---

## Getting Started

There are two ways to explore and run the research notebook.

### Option 1: Google Colab (Recommended)

No local Python installation is required.

**Step 1. Open the notebook**

[![Open in Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TusharQLab/ema-quant-research/blob/main/Ema_Research.ipynb)

**Step 2. Install dependencies**

Execute the notebook's dependency installation instructions, or install the packages listed in `requirements.txt`.

**Step 3. Execute the notebook**

Run the notebook cells in their intended order.

**Step 4. Review the results**

Explore the calculated EMA features, experimental outputs, statistical evaluations and generated research results.

### Option 2: Run Locally

**Prerequisites**

- Python environment.
- Internet connection for historical data retrieval.
- Jupyter Notebook.

**Step 1. Clone the repository**

```bash
git clone https://github.com/TusharQLab/ema-quant-research.git
```

**Step 2. Navigate to the project**

```bash
cd ema-quant-research
```

**Step 3. Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5. Open the research notebook**

```text
Ema_Research.ipynb
```

Execute the notebook cells in their intended order.

*Note: Historical market data is downloaded through Yahoo Finance. Data availability and vendor revisions may affect the results when the notebook is executed again.*

---

## Limitations & Research Considerations

The findings should be interpreted in light of the following limitations.

### 1. Survivorship Bias

The historical research universe uses current supplied constituents retrospectively rather than complete point-in-time historical constituents.

This can exclude companies that were delisted or removed from the universe in earlier periods.

### 2. Dividend Adjustment

The research uses split-adjusted prices but does not incorporate dividend-adjusted total returns.

### 3. Sector Information

Historical sector classifications and sector-relative strength were not incorporated into the original analysis.

### 4. Transaction Costs

The research examined hypothetical round-trip cost assumptions of 0%, 0.3% and 0.6%.

This is not a complete execution-cost model. Brokerage, taxes, bid-ask spreads, slippage, market impact and short-selling costs require further evaluation.

### 5. Overlapping Observations

Event observations can overlap. Raw sample counts should not be interpreted as equivalent numbers of independent trades.

### 6. Multiple Testing

Benjamini-Hochberg FDR correction was applied within individual studies, not across the entire research project.

### 7. No Complete Portfolio Validation

The project does not establish a profitable strategy with verified portfolio CAGR, Sharpe ratio, drawdown, profit factor, trade expectancy or risk-adjusted net returns.

Statistical significance and historical persistence do not guarantee future performance.

---

## Future Research Directions

Several extensions could strengthen the research and help evaluate whether the identified relationships translate into implementable trading systems.

| Priority | Research direction | Objective |
|---|---|---|
| 1 | EMA20 Pullback + Reclaim | Test complete entry and exit rules |
| 2 | EMA100/150 Weakness Filter | Evaluate long-side stock-selection improvements |
| 3 | EMA + Relative Strength | Test market-relative and sector-relative performance |
| 4 | EMA + Relative Volume | Investigate participation during pullback and recovery |
| 5 | EMA + ADX + ATR | Study trend strength and volatility-normalised conditions |
| 6 | Market Regime Analysis | Compare behaviour across trending, sideways and volatile markets |
| 7 | Weekly EMA Separation | Investigate promising weekly momentum conditions |
| 8 | EMA Extension Management | Evaluate entry timing and exit improvements |
| 9 | Portfolio-Level Backtesting | Measure expectancy, CAGR, drawdown and risk-adjusted returns |

The next research stage is to move from historical event associations toward complete portfolio-level validation under realistic trading costs and execution assumptions.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Research and analytical workflow |
| Pandas | Data processing and manipulation |
| NumPy | Numerical computations |
| DuckDB | Analytical data processing |
| Parquet / PyArrow | Columnar data storage |
| Statsmodels | Statistical inference and Newey-West analysis |
| SciPy | Statistical computations |
| Scikit-learn | Machine-learning experiments |
| Matplotlib | Research visualisation |
| yfinance | Historical market data |
| Google Colab / Jupyter | Research environment |

---

## Contributing

Suggestions, discussions, methodological improvements and research extensions are welcome.

If contributing:

1. Fork the repository.
2. Create a branch for your changes.
3. Make your improvements.
4. Submit a Pull Request describing the changes.

Please preserve the integrity of the research methodology and distinguish newly proposed hypotheses from findings already validated in the original report.

---

## Author

**Tushar | TusharQLab**

GitHub: [@TusharQLab](https://github.com/TusharQLab)

This is an independent quantitative research project developed with AI-assisted coding. Research design, statistical evaluation, interpretation and validation decisions were undertaken by the author.

---

*Built for empirical market research, systematic analysis and evidence-based investigation of technical-market behaviour.*

**Disclaimer:** This repository is intended for educational and quantitative research purposes only. It does not provide investment recommendations or establish a profitable trading strategy.
