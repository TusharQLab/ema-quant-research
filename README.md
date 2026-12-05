# EMA Quant Research

**An empirical study of Exponential Moving Average (EMA) behaviour across ~500 NSE-listed stocks using statistical analysis, event studies and out-of-sample validation.**

This project investigates whether EMA-based price conditions contain persistent information about subsequent stock performance. It examines price-to-EMA distance, trend structure, EMA slope, pullbacks, reclaim behaviour, extensions, crossovers and multi-timeframe relationships across daily and weekly data.

Rather than assuming that conventional technical-analysis signals work, the objective was to test their historical behaviour, measure the strength and consistency of observed relationships, and evaluate whether findings survive out-of-sample validation.

**Research report:** [Read the full research report (PDF)](report/EMA_Research_Report.pdf) · [View HTML report](report/EMA_Research_Report.html)

**Research notebook:** [Ema_Research.ipynb](Ema_Research.ipynb)

---

## Key Research Findings

The strongest finding was not an EMA crossover. It was the persistent association between price weakness below medium- and long-term EMAs and subsequent relative underperformance.

| Research area | Key finding |
|---|---|
| EMA distance | 114 of 136 Grade A/B EMA-distance bins showed negative excess returns in the TEST period |
| Daily EMA50 | Price between 0% and 10% below EMA50 showed approximately -0.52 percentage points of 20-session TEST excess return |
| Weekly EMA20 | Price below the weekly EMA20 showed approximately -0.62 percentage points of 4-week TEST excess return |
| Pullback depth | Shallow daily EMA20 breakdowns had a 67.7% probability of reclaiming the EMA within five sessions, versus 48.7% for the 2–5% breakdown category |
| Trend structure | Negative EMA slopes and persistent closes below medium-term EMAs were consistently associated with weaker relative performance |
| Trend extensions | The probability of an up-leg ending within the reached distance bin increased to 65.6% for daily EMA50 extensions of 20–30% |
| EMA crossovers | Most crossover findings were weak or unstable out of sample |
| Machine learning | More complex models did not demonstrate consistent improvement over simpler models |

*Important: Excess returns represent relative performance against a reference population, not the absolute return of a stock or a simulated trade. EMA reclaim probabilities are not trading win rates. These findings establish historical associations, not a profitable trading strategy.*

### What can you practically do with these findings?

The research suggests several practical applications that can be converted into stock-screening conditions, watchlists and further trading experiments.

**1. Identify stocks with deteriorating trends**

Rather than looking only for death crosses, examine the actual relationship between price and longer-term EMAs.

A practical screening approach:

- Calculate daily EMA50, EMA100 and EMA200.
- Calculate the percentage distance between closing price and each EMA.
- Identify stocks trading below EMA100 or EMA200.
- Check whether EMA50 and EMA100 slopes are negative.
- Flag stocks with multiple consecutive closes below EMA50.

**How to use it:** Build a daily watchlist of stocks showing structural weakness. For a long-only strategy, these conditions can be tested as exclusion filters instead of automatically shorting the stocks.

The daily EMA100 distance condition between approximately -8% and -2% is particularly worth investigating.

**2. Find shallow pullbacks instead of chasing breakouts**

The EMA20 reclaim experiment provides a practical way to classify pullbacks.

A research-based screening workflow:

1. Identify stocks with a reasonably healthy underlying EMA50/100 structure.
2. Detect the first daily close below EMA20.
3. Calculate how far the closing price is below EMA20.
4. Separate shallow pullbacks (0–2%) from deeper breakdowns.
5. Monitor whether price closes back above EMA20 within five sessions.

**What the research found:** The shallow EMA20 breakdown category had a 67.7% five-session reclaim probability in TEST, compared with 48.7% for the 2–5% breakdown category.

**How to use it:** Add shallow pullback stocks to a watchlist, wait for a confirmed EMA20 reclaim, and investigate a next-session-open entry. Test the complete entry, stop-loss and exit rules independently before treating it as a trading system.

**3. Avoid chasing excessively extended stocks**

A stock trading substantially above its EMA is not necessarily a good fresh entry.

For daily EMA50, the research reported the following conditional up-leg termination probabilities:

| Distance above EMA50 | TEST probability |
|---|---:|
| 0–2% | 9.0% |
| 2–5% | 18.9% |
| 5–8% | 23.1% |
| 8–12% | 34.2% |
| 12–15% | 29.4% |
| 15–20% | 42.6% |
| 20–30% | 65.6% |

**How to use it:** Add EMA-distance columns to a momentum scanner. Separate stocks that are near their EMA from those that are already substantially extended.

This can help identify stocks where waiting for consolidation or a pullback may be preferable to chasing an entry.

These probabilities describe where an up-leg ended, conditional on reaching a distance bin. They do not predict an immediate reversal.

**4. Track trend quality, not just EMA crossovers**

A more informative trend-monitoring dashboard can include:

- Price above or below EMA50, EMA100 and EMA200.
- EMA20, EMA50 and EMA100 slopes.
- EMA20/50 and EMA50/100 separation.
- Consecutive closes above or below each EMA.
- ADX as a separate measure of trend strength.
- Stock performance relative to NIFTY50.

**How to use it:** Rank stocks by trend structure and identify those where price, EMA alignment and slope are deteriorating together.

The report's results suggest that these features deserve more attention than standalone crossover signals.

**5. Investigate potential trend continuation opportunities**

The study also identified positive out-of-sample associations for persistent trends:

- 31–61 consecutive daily closes above EMA20: +1.119 pp TEST excess.
- 61–101 consecutive closes above EMA20: +1.991 pp TEST excess.
- Persistent positive EMA20 slope: +1.138 pp TEST excess.

These are Grade B findings.

**How to use it:** Build a trend-persistence watchlist that identifies stocks maintaining positive EMA structure over multiple sessions. Investigate whether the conditions combine effectively with pullback entries rather than buying simply because a stock has been rising for a long time.

---

## Practical Implementation: Turning Research into a Stock Scanner

One way to use this research is to convert the tested variables into a daily stock scanner.

The following is a proposed implementation workflow based on the research findings. It is not a separately validated strategy.

### Step 1: Calculate the important EMA features

For every stock, calculate:

| Feature | Calculation or classification |
|---|---|
| EMA20 distance | (Close / EMA20 - 1) × 100 |
| EMA50 distance | (Close / EMA50 - 1) × 100 |
| EMA100 distance | (Close / EMA100 - 1) × 100 |
| EMA200 distance | (Close / EMA200 - 1) × 100 |
| EMA slope | Percentage change in EMA over a specified lookback |
| EMA alignment | Bullish or bearish arrangement of selected EMAs |
| Consecutive closes | Number of sessions above or below an EMA |
| Pullback depth | Percentage decline below EMA after first breakdown |
| Reclaim status | Whether price closed back above the EMA |
| ATR-normalised distance | EMA distance expressed in ATR units |

Use the same EMA calculation, lookbacks and event definitions as the original research when reproducing its results.

### Step 2: Create three practical scanner categories

**A. Trend deterioration watchlist**

Find stocks where:

- Close is below EMA100.
- EMA100 slope is negative.
- EMA50 slope is negative.
- Price has repeatedly closed below EMA50.
- Weekly EMA structure is also recorded.

Purpose: Identify structurally weak stocks and avoid assuming every decline is a buying opportunity.

**B. Shallow pullback watchlist**

Find stocks where:

- Underlying EMA50/100 structure is healthy.
- The first close below EMA20 has occurred.
- Breakdown depth is between 0% and -2%.
- Price has not yet reclaimed EMA20.

Monitor these stocks for a recovery close above EMA20.

Purpose: Identify potential pullback-recovery candidates without entering simply because price touches an EMA.

**C. Trend continuation watchlist**

Find stocks where:

- EMA20 and longer-term EMA structure are rising.
- Price is maintaining its position above important EMAs.
- EMA slope is positive.
- The trend has persisted across multiple sessions.
- EMA extension is monitored to avoid unnecessarily chasing an extended move.

Purpose: Identify persistent trends and investigate continuation entries after suitable consolidations.

### Step 3: Add confirmation variables

The report identifies several useful variables that deserve further testing:

- ADX for trend strength.
- Relative strength versus NIFTY50.
- Relative volume compared with the 20-session average.
- ATR for volatility-normalised pullback depth.
- NIFTY50 market regime.
- Sector-relative performance.

These additional variables were not all validated as independent trading edges in the original report. Treat them as separate filters and compare their incremental contribution.

### Step 4: Validate the complete trading rules

For any candidate setup, define:

1. Exact stock-selection conditions.
2. Exact signal candle.
3. Entry at the next session's open.
4. A predefined stop-loss method.
5. Exit conditions.
6. Position-sizing rules.
7. Brokerage, taxes, spread and slippage.

Then evaluate win rate, average win, average loss, expectancy, profit factor, maximum drawdown, CAGR, Sharpe ratio and turnover.

A scanner identifies conditions worth investigating. Only a complete portfolio-level backtest can establish whether those conditions translate into a potentially tradable edge.

---

## Research Highlights

### 1. Price-to-EMA distance and relative performance

The study examined fixed-width, decile and ATR-normalised EMA-distance conditions.

The negative relationship between price weakness below medium- and long-term EMAs appeared across IS, VAL and TEST periods. It also survived an analysis using the first observations of pullback episodes to reduce the influence of overlapping events.

Selected TEST findings:

| EMA condition | TEST excess return |
|---|---:|
| Daily EMA200, approximately 5.66–11.58% below | -1.115 pp |
| Daily EMA150, approximately 5–8% below | -1.099 pp |
| Daily EMA100, 2–5% below | -0.950 pp |
| Weekly EMA40, 4–10% below | -1.143 pp |
| Weekly EMA50, 4–10% below | -1.105 pp |

These results suggest that medium- and long-term EMA distance can provide useful information for evaluating trend quality and identifying structurally weak stocks.

### 2. Pullback depth and EMA reclaim behaviour

The research examined the probability of reclaiming an EMA within five trading sessions after the first close below it during an uptrend.

For daily EMA20:

| Breakdown depth | TEST reclaim probability | Median reclaim time |
|---|---:|---:|
| 0% to -2% | 67.7% | 2 days |
| -2% to -5% | 48.7% | 5 days |

The recovery probability deteriorated as breakdown depth increased.

This provides a foundation for investigating shallow-pullback and EMA-reclaim entry hypotheses, although reclaiming an EMA does not necessarily produce a profitable trade.

### 3. Trend extension and exhaustion

The research examined how the maximum extension above an EMA related to the termination of an upward price leg.

For daily EMA50, the reported probability of the up-leg ending within the reached distance bin increased from 9.0% in the 0–2% bin to 65.6% in the 20–30% bin.

This is conditional on the price reaching the relevant distance threshold. It is not the probability of an immediate market reversal.

The research also examined price correction versus EMA catch-up, showing that an extended price structure does not necessarily require a substantial price decline to converge toward its EMA.

### 4. Trend structure versus conventional crossovers

Negative EMA slopes, EMA separation, trend persistence and consecutive closes below EMAs provided more consistent evidence than most standalone crossover conditions.

The daily EMA20/50 death cross showed a borderline negative TEST excess of -0.565 pp (p = 0.050), while most other crossover findings were weaker or unstable.

The results support investigating EMA distance, slope, alignment and persistence rather than relying exclusively on crossover signals.

### 5. Machine learning and feature importance

The study evaluated linear ridge regression, ridge models with interactions and gradient boosting.

Out-of-sample results did not show a consistent advantage from adding model complexity.

Important features identified included:

- EMA stacking and alignment
- ADX
- EMA spread
- EMA50 slope and slower EMA slopes
- Relative-strength slope
- Market regime

The predictive information was modest, with reported test rank ICs generally in the low 0.02–0.08 range. Model-level hit rates should not be confused with actual trading win rates.

---

## Research Design & Methodology

The research followed a chronological validation framework to reduce look-ahead and selection bias.

### Data and universe

- Approximately 500 NSE-listed stocks.
- Daily and weekly OHLCV observations.
- Historical price data downloaded through Yahoo Finance using `yfinance`.
- Weekly data constructed from daily observations.
- Raw market data is not stored in this repository.

### Chronological data splits

| Dataset | Period | Purpose |
|---|---|---|
| IS | 2007–2016 | Initial research and threshold selection |
| VAL | 2017–2020 | Validation |
| TEST | 2021 onward | Out-of-sample evaluation |

Research thresholds were fixed using IS rather than optimised on the final TEST period.

### Event-study methodology

- Signals evaluated at completed candle closes.
- Entries referenced to the next session's open.
- No look-ahead in event timing.
- Daily and weekly EMA feature engineering.
- Overlapping event observations explicitly considered.
- First-event and episode-start robustness checks.

### Statistical validation

The analysis incorporated:

- Stock- and quarter-clustered bootstrap procedures.
- Newey-West standard errors.
- Benjamini-Hochberg false discovery rate correction.
- Walk-forward sign-persistence analysis.
- Confidence intervals and p-values.
- Cost-sensitivity analysis.
- Robustness checks across historical periods and market conditions.

These procedures help assess the strength and stability of observed relationships, but do not eliminate every source of bias or multiple-testing risk.

---

## Experimental Coverage

The research investigated multiple families of EMA-related conditions.

| Experiment | Research focus |
|---|---|
| EMA distance | Percentage and ATR-normalised price distance from EMAs |
| EMA slope | Direction and magnitude of EMA slope |
| EMA stacking | Bullish and bearish EMA alignment |
| EMA spread | Separation between short- and long-term EMAs |
| Consecutive closes | Persistence of price above or below an EMA |
| Pullback events | First close below EMA and breakdown depth |
| EMA reclaim | Recovery probability and time to reclaim |
| EMA support | Touch history and breakdown frequency |
| Trend persistence | Consecutive closes and slope persistence |
| Extension analysis | Maximum distance above EMA and up-leg exhaustion |
| Crossovers | Golden crosses, death crosses and retests |
| Multi-timeframe analysis | Daily and weekly EMA combinations |
| Opening gaps | Gap magnitude and distance from previous EMA |
| Machine learning | Ridge regression, interaction models and gradient boosting |
| Exceptional rallies | Characteristics of stocks in the top 1% of 60-session forward returns |
| Cost sensitivity | Hypothetical transaction-cost scenarios |

---

## Research Implications & Future Experiments

The findings suggest several directions for further investigation. These are research hypotheses, not validated trading systems.

**1. EMA pullback and reclaim**

Investigate shallow EMA20 pullbacks followed by a confirmed reclaim, conditional on healthy EMA50/100 structure.

**2. EMA weakness filtering**

Evaluate daily EMA100/150 distance, negative EMA slopes and persistent closes below EMAs as filters for long-only stock selection.

**3. EMA and relative strength**

Test whether pullback-reclaim behaviour improves when a stock is outperforming NIFTY50 and its sector.

**4. EMA and relative volume**

Investigate whether volume participation during breakdown and reclaim events provides independent information.

**5. EMA, ADX and market regime**

Compare EMA behaviour across trending, sideways, high-volatility and low-volatility market conditions.

**6. EMA extension and trade management**

Test whether entry restrictions and exit rules based on EMA distance improve portfolio-level outcomes.

The next stage is to move beyond individual event associations and evaluate complete portfolio strategies with realistic execution assumptions.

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

## Running the Research

The primary research workflow is contained in the Jupyter notebook.

**Option 1 — Google Colab**

1. Open `Ema_Research.ipynb` in GitHub.
2. Select Open in Colab.
3. Install the project dependencies.
4. Execute the notebook cells in their intended order.

**Option 2 — Local environment**

Clone the repository:

```bash
git clone https://github.com/TusharQLab/ema-quant-research.git
cd ema-quant-research
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter notebook Ema_Research.ipynb
```

Market data is downloaded through the notebook. Results may vary with data availability, vendor revisions and the date the notebook is executed.

---

## Limitations & Research Considerations

The results should be interpreted in the context of the following limitations:

- **Survivorship bias:** The historical universe uses current supplied constituents rather than complete point-in-time historical constituents.
- **Dividend adjustment:** Prices are split-adjusted but not dividend-adjusted total returns.
- **Sector information:** Historical sector classification and sector-relative strength were not incorporated into this study.
- **Transaction costs:** Cost sensitivity was evaluated using hypothetical round-trip assumptions of 0%, 0.3% and 0.6%. This is not a complete execution-cost model.
- **Overlapping observations:** Event observations may overlap, so raw sample counts should not be interpreted as independent trade counts.
- **Multiple testing:** FDR correction was applied within individual studies, not across the entire research project.
- **Portfolio validation:** The study does not establish a complete profitable strategy with verified portfolio CAGR, drawdown, Sharpe ratio, expectancy or risk-adjusted net returns.

Consequently, statistical significance and historical persistence should not be interpreted as proof of future profitability.

---

## Technology Stack

- **Python** — Research and analysis
- **Pandas & NumPy** — Data processing and numerical computation
- **DuckDB & Parquet** — Analytical storage and data handling
- **Statsmodels & SciPy** — Statistical analysis and inference
- **Scikit-learn** — Machine learning experiments
- **Matplotlib** — Research visualisation
- **yfinance** — Historical market data
- **Google Colab & Jupyter** — Research environment

---

## Project Status

**Completed:** Initial EMA event-study research, statistical analysis, robustness evaluation and final research report.

**Next stage:** Portfolio-level backtesting, stronger universe construction, sector-relative analysis, realistic transaction-cost modelling and independent validation of candidate trading systems.

## Author

**Tushar | TusharQLab**

This project was developed as an independent quantitative research exercise, with AI-assisted development. Research design, interpretation and validation decisions were undertaken by the author.

---

*This repository is intended for educational and quantitative research purposes. Historical statistical relationships are not investment recommendations or evidence of a profitable trading strategy.*
