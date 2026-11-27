# S&P 500 Stock Price Analytics Pipeline (2014--2017)

## Project Overview

This project establishes an end-to-end data engineering, validation, and
analytics pipeline for historical daily prices and trading volumes of
S&P 500 constituent stocks from **2014 to 2017**, containing **497,472
records** across **505 unique symbols**.

The pipeline ingests the raw financial data, addresses data quality
anomalies, applies feature engineering, calculates financial performance
metrics, validates results through diagnostic tests, and presents
interactive analytical dashboards.

------------------------------------------------------------------------

## Pipeline Architecture & Workflow

### 1. Data Ingestion & Initial Profiling

-   **Ingestion:** Loaded historical daily stock price data from
    `S&P 500 Stock Prices 2014-2017.csv`.
-   **Profiling:** Analysed the `open`, `high`, `low`, `close`, and
    `volume` variables. Initial assessments identified missing price
    segments across multiple tickers.

### 2. Data Cleaning & Integrity Adjustments

-   **Imputation of Missing Prices:**
    -   Corrected missing values for `VRTX` (5/12/2015), `REGN`
        (6/9/2015), and `BHF` (7/26/2017) using dynamic, symbol-specific
        historical median prices.
    -   Applied exact historical price overwrites to target records for
        `WRK`, `DHR`, `ES`, `O`, `UA`, and `FTV`.
-   **Trading Volume Corrections:** Applied targeted volume updates for
    specific dates, including corrections to zero-volume reporting
    anomalies for `DHR`, `O`, `UA`, and `FTV`.
-   **Logical Anomaly Resolution:** Corrected a pricing mismatch where
    High was lower than Low for `AOS` on `5/19/2014`, updating the high
    price to `24.595` relative to a close of `24.445`.
-   **Chronological Ordering:** Converted text dates to datetime objects
    and sorted the dataset by `symbol` and then chronologically by
    `date`, ensuring monotonic ordering within each ticker.

### 3. Feature Engineering

Several attributes were engineered to support temporal, momentum, and
trading analysis.

-   **Time-Based Attributes:** Extracted `year`, `month`, and `quarter`
    from parsed dates.

-   **Intraday Price Dynamics:**

    -   `daily_price_change`: Close − Open
    -   `daily_trading_range`: High − Low

-   **Sequence-Dependent Metrics (Grouped by Ticker):**

    -   `daily_pct_return`: Daily percentage return:

    \[
    `\frac{\text{Close}_{t} - \text{Close}_{t-1}}{\text{Close}_{t-1}}`{=tex}
    `\times 100`{=tex} \]

    -   `close_10_sma` and `close_50_sma`: 10-day and 50-day Simple
        Moving Averages used to track short- and medium-term price
        momentum.

### 4. Focused Cohort Analysis

A focused analysis was performed on 10 major companies: `PCLN`, `AMZN`,
`GOOGL`, `GOOG`, `AZO`, `CMG`, `MTD`, `REGN`, `BLK`, and `EQIX`.

-   **Cumulative Performance:** Calculated cumulative return progress
    with starting values normalized to 0%.
-   **CAGR & Volatility:** Calculated annualized Compound Annual Growth
    Rates (CAGR) and annualized volatility, using daily standard
    deviation scaled by (`\sqrt{252}`{=tex}).
-   **Maximum Drawdowns:** Tracked peak-to-trough maximum downside risk.

### 5. Multi-Page Interactive Dashboard

Developed an interactive dashboard and exported it as a standalone HTML
file: `sp500_analytics_dashboard.html`.

1.  **Market Overview:** Active listing volumes and relative performance
    growth curves.
2.  **Price & Trends:** Candlestick price trends plotted against rolling
    moving averages.
3.  **Returns & Risk:** Intraday range distributions and annualized
    volatility benchmarks.
4.  **Volume Profiles:** Interactive heatmaps showing trading-volume
    spikes against daily price adjustments.

### 6. Pipeline Verification & Testing Suite

An automated validation script performs diagnostic assertions,
including:

-   **Mathematical Verification:** Validates `daily_pct_return`,
    `close_10_sma`, and `close_50_sma` against their underlying
    equations.
-   **Data Leakage Check:** Verifies that rolling indicators do not
    cross-contaminate data between adjacent stock symbols.
-   **Completeness:** Checks that no final null values remain in the
    primary price fields.

------------------------------------------------------------------------

## Generated Outputs & Artifacts

  -------------------------------------------------------------------------
  File                                  Description
  ------------------------------------- -----------------------------------
  `sp500_cleaned_engineered_data.csv`   Cleaned dataset containing the
                                        original columns alongside custom
                                        engineered metrics.

  `sp500_analytics_dashboard.html`      Standalone, interactive, multi-page
                                        Plotly dashboard for local browser
                                        viewing.
  -------------------------------------------------------------------------

## Running the Dashboard

Open `sp500_analytics_dashboard.html` in a modern web browser to explore
the interactive visualizations.

## Project Files

-   `sp500_cleaned_engineered_data.csv`
-   `sp500_analytics_dashboard.html`
