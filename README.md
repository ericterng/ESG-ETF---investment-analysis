# ESG ETF Investment Analysis

Award-recognized FinTech course project comparing ESG and non-ESG ETFs with financial machine learning, technical indicators, backtesting, and statistical testing.

This project received a NT$2,000 project award from the Securities and Futures Institute (SFI, 證券暨期貨市場發展基金會).

## Project Overview

The main research question is whether ESG ETFs show stronger risk control or risk-adjusted performance than comparable non-ESG benchmarks across the U.S. and Taiwan markets.

The core analysis uses:

- Daily ETF price data from `yfinance`
- Technical indicators such as RSI, MACD, Bollinger Band position, moving-average distance, volatility, and maximum drawdown
- Lagged return and risk features
- Triple-barrier-style classification labels for next-day movement
- Model comparison across Random Forest, Ridge, and Linear models
- Backtesting metrics including Sharpe ratio and Buy & Hold comparison
- Statistical tests for return and volatility differences

## Example Results

![Taiwan Sharpe Ratio Comparison](figures/taiwan_sharpe_comparison.png)

![Feature Importance](figures/feature_importance.png)

## Repository Contents

| File | Description |
| --- | --- |
| `esg_etf_analysis.ipynb` | Main reproducible notebook for the ESG vs non-ESG ETF model comparison |
| `docs/final-presentation.pdf` | Final presentation deck exported as a GitHub-friendly PDF |
| `docs/final-presentation-group5.pptx` | Final presentation deck |
| `docs/model-framework.pdf` | Model 1 research framework and findings |
| `figures/` | Exported result figures used in this README |
| `requirements.txt` | Python dependencies |

Internal notes, proposal drafts, raw recordings, and older experimental notebooks are intentionally excluded from the public GitHub version to keep the portfolio project focused.

## Main Notebook

Open `esg_etf_analysis.ipynb` to reproduce the main workflow:

1. Download ETF and market data.
2. Engineer technical, risk, macro, and lagged features.
3. Build triple-barrier classification labels.
4. Train and compare machine learning models.
5. Evaluate model-driven trading performance against Buy & Hold.
6. Compare ESG and non-ESG ETFs in U.S. and Taiwan markets.
7. Inspect Random Forest feature importance.

## ETFs Compared

| Market | ESG ETF | Non-ESG Benchmark |
| --- | --- | --- |
| United States | `ESGU` | `SPY` |
| Taiwan | `00878.TW` | `0050.TW` |

## Key Takeaways

- The project demonstrates an end-to-end financial machine learning workflow: data acquisition, feature engineering, model training, backtesting, and statistical interpretation.
- ESG performance is market-dependent. In the current notebook outputs, Taiwan ESG analysis shows stronger model-based risk-adjusted results than the non-ESG benchmark, while the U.S. comparison is less conclusive.
- Feature importance suggests that lagged returns, Bollinger Band position, RSI, MACD, and VIX-related signals are useful for explaining model decisions.
- The analysis highlights the difference between prediction accuracy and investment performance: a model can have modest classification accuracy while still producing useful risk-adjusted trading signals.

## Environment

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook esg_etf_analysis.ipynb
```

## CV Summary

Suggested CV bullet:

> Built an award-recognized ESG ETF investment analysis project using Python, `yfinance`, scikit-learn, technical indicators, triple-barrier classification, and backtesting to compare ESG and non-ESG ETFs across U.S. and Taiwan markets; received a NT$2,000 project award from the Securities and Futures Institute.

## Notes

- This repository is for academic and portfolio demonstration purposes only.
- Results are not financial advice.
- Large raw video files are excluded from GitHub by `.gitignore`.
- Documents containing student IDs or internal discussion notes should be kept private or redacted before publishing.
