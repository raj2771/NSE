**QMantis-NSE — Forward-Test Audit Ledger**

Daily pre-market predictions, regime-gating telemetry, and post-close settled validations for the frozen **QMantis quantum-inspired equity analytics engine** across the NSE Core 18 universe.

**Purpose & Verification Protocol**
This repository serves as an append-only, Git-timestamped forward-testing ledger designed to guarantee zero hindsight bias and full audit transparency for institutional evaluators. Every trading session follows a strict two-commit protocol:

1. **Pre-Market Freeze Commit (Before 9:15 AM IST / NSE Open)**:
   * `YYYY-MM-DD_nse_frozen.csv` *(and matching `.TXT` summary, if generated)* — Locked QMantis Step 1 regime gates, Step 2 directional calls, and portfolio Macro Kill-Switch state.
   * `NSE_Classical_Benchmark_YYYY-MM-DD.csv` — Point-in-time pre-market classical ML, Causal 2-State HMM, volatility-percentile, and naive base-rate baselines.
   * The Git commit timestamp verifies that all model states, regime gates, and signals were generated strictly using `t-1` settled daily OHLC data.

2. **Post-Close Validation Commit (After 4:00 PM IST Settlement)**:
   * `YYYY-MM-DD_nse_frozen_validated.csv` — Appends official session Open/High/Low/Close bars, intraday range, volatility surprise ratio, stop-loss triggers, and net PnL against that morning's frozen predictions.
   * (Optional) Updated `NSE_Classical_Benchmark_YYYY-MM-DD.csv` with settled post-close benchmark PnL columns populated.

**Immutability Policy**: Pre-market `*_nse_frozen.csv` files are never edited, overwritten, or amended after the market open. All post-close grading and validation metrics are logged exclusively in separate `*_validated.csv` files.

**Frozen Evaluation Specification**
* Universe (18 NSE Tickers): "RELIANCE.NS", "HDFCBANK.NS", "ICICIBANK.NS", "INFY.NS", "TCS.NS", "SBIN.NS", "BHARTIARTL.NS", "LT.NS", "ITC.NS", "AXISBANK.NS", "BAJFINANCE.NS", "M&M.NS", "SUNPHARMA.NS", "NIFTYBEES.NS", "BANKBEES.NS", "MID150BEES.NS", "GOLDBEES.NS", "TATASTEEL.NS".
* Regime & Execution Rules: Strict `t-1` 80/20 walk-forward split; Step 1 `HARD VETO` when OOS Brier MSE `>= 0.25`; Step 2 directional gate at `>= 54.0%` (`LONG`) / `<= 46.0%` (`SHORT`); portfolio-level Macro Kill-Switch active when universe Hard Vetoes `> 50%`.
* Simulated Grading Basis: Open-to-Close execution with a fixed `1.00%` intraday stop-loss and `10 bps` (`0.10%`) round-trip friction per active trade.
* Offline Classical Benchmark Suite: Standard L2 Logistic Regression (`C=1.0`, ungated & fair-gated), Strongly Regularized Logistic Regression (`C=0.05`, fair-gated), Shallow Gradient Boosting (`max_depth=2`, ungated & fair-gated), Causal 2-State Gaussian HMM (forward-only filtering), Trailing 1Y 80th-Percentile ATR Volatility Brake, and Naive Historical Base-Rate / Brier Skill Score (BSS).

---
Update 1-Dec 2026 START
* **Universe (18 NSE Tickers):** `RELIANCE.NS`, `HDFCBANK.NS`, `ICICIBANK.NS`, `INFY.NS`, `TCS.NS`, `SBIN.NS`, `BHARTIARTL.NS`, `LT.NS`, `ITC.NS`, `AXISBANK.NS`, `BAJFINANCE.NS`, `M&M.NS`, `SUNPHARMA.NS`, `NIFTYBEES.NS`, `BANKBEES.NS`, `NTPC.NS`, `GOLDBEES.NS`, `TATASTEEL.NS`.
* **Universe Hygiene Log (`2026-12-02`):** Prior to the Day 3 pre-market freeze, `MID150BEES.NS` was permanently replaced with `NTPC.NS` across both QMantis Prediction and `nse_classical.py` due to sparse Yahoo Finance historical OHLC bars that caused classical benchmark skips (`17/18` rows on Days 1–2) and an anomalous OOS Brier MSE artifact (`0.0729`). Zero live PnL was affected: `MID150BEES.NS` was `HARD VETO` (`0` trades, `0.00%` PnL) on `2026-11-30` and `2026-12-01`.
Update 1-Dec 2026 END

*Disclaimer: QMantis Consulting LLP is a B2B quantitative software and analytics provider—not a registered investment adviser, broker-dealer, or commodity trading advisor. All files in this repository represent automated mathematical research outputs and simulated performance telemetry provided strictly for institutional software evaluation.*

