# Testing an opening range breakout on MES futures

Can a simple, widely taught day-trading rule make money once costs are included? I tested it on Micro E-mini S&P 500 (MES) 5-minute bars, May 2019 to December 2026.

**Short answer: no.** The rule made $2,495 before costs over 1,508 trades ($1.65 a trade). At $3.74 a trade it lost $3,145.

![Total P&L before and after costs](chart1_costs.png)

## Results

| | Value |
|---|---|
| Annualized Sharpe, before costs | 0.38 |
| Annualized Sharpe, after costs | -0.47 |
| Annualized Sharpe, holding one contract | 0.60 |
| Break-even cost per trade | $1.65 |
| 95% bootstrap range, average trade after costs | -$5.06 to +$1.02 |

![After costs, by year](chart2_years.png)

![Bootstrap of the average trade](chart3_bootstrap.png)

## What is in this repository

| Notebook | What it does |
|---|---|
| `day16_sharpe` | Volatility and Sharpe ratio against buy and hold |
| `day17_drawdown` | Drawdown and time under water |
| `day18_ruin` | Risk of ruin simulation |
| `day19_regression` | Alpha and beta against the market |
| `day20_breakeven` | Cost break-even |
| `day22_lookahead` | How look-ahead bias inflates results |
| `day23_traintest` | Train/test and walk-forward |
| `day24_rebuild` | Rebuild of the backtest from price bars, matching all 1,508 trades |
| `day27_sql` | Querying the trades with SQL |
| `day28_charts` | The charts above |

## Data

The price data comes from Databento and is **not included**. The notebooks read local CSV files, so they will not run without your own copy of the data.

## Limitations

- The news-day calendar I used has some wrong dates. An independent review found 18 wrong labels. Adding the skipped days back changes the total after costs from -$3,145 to -$2,725.
- Each day's contract was chosen by full-day volume, which is not known at the open.
- Fills are inferred from 5-minute candles, so real fills can differ.
- These results cover one rule on one market.

## Use of AI

I built this while learning Python. AI assistants (Claude and Claude Code) helped write and explain the code. A second model was used to check the backtest independently.
