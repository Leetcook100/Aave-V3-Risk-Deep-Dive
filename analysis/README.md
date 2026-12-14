# Analysis Notebooks: Visualization & Stress-Testing Suite

This directory contains **11 Jupyter Notebooks** (**7 active** in `./` and **4 archived** in [`./archive/`](./archive/)) built on top of the CSV exports in [`../data/`](../data/). Because the codebase evolved from exploratory drafts to the Top-50 net-position trigger audit (`12_whale_liquidation_triggers.csv`), each notebook below is explicitly labeled by its **current usability status**.

> **Path Prerequisite:** All active notebooks currently call `pd.read_csv('<filename>.csv')` without a `../data/` prefix. To run them without editing source cells, launch Jupyter with the working directory set to `data/` (or update each `read_csv` path to `../data/<filename>.csv`).

---

## Notebook Catalog & Status

### 1. On-Chain DEX Deviation & Reference Price Comparison *(Active — Minor Label Caveats)*
* **[`The_Silent_Oracle_Proof.ipynb`](./The_Silent_Oracle_Proof.ipynb)** — Plots `03_deviation_audit.csv` alongside `09_oracle_market_benchmarking.csv` and anchors **Block `#24081542`** (`$85,858.59`). *Caveats: Labels Dune `prices.usd` as `"Chainlink Oracle Reference"`, plots `AVG_PRICE` (`$86,562.74`) while pointing the annotation to `MIN_PRICE` (`$85,858.59`), and does not filter the `#24081451` dust swap (`$0.10`).*
* **[`Market_Reality_&_Basis_Risk.ipynb`](./Market_Reality_&_Basis_Risk.ipynb)** — Uses backward `merge_asof` to compute block-level `Basis_Risk_Pct` between `03_deviation_audit.csv` (`MIN_PRICE`) and `09_oracle_market_benchmarking.csv` (`WBTC`), reaching **`-0.96%`** at Block `#24081542` (`$85,858.59` vs. `$86,692.02`). *Caveat: `09_` is a 5-minute step `prices.usd` proxy, not a live oracle feed.*
* **[`Market_Stress_Timeline___Price_Deviation_Audit.ipynb`](./Market_Stress_Timeline___Price_Deviation_Audit.ipynb)** — Plots intra-block `PRICE_RANGE` and `MIN_PRICE_DEVIATION_PCT` (`-1.19%` at `#24081542`) from `03_deviation_audit.csv`. *Caveats: Reference line is the hardcoded **`$86,896`** benchmark from `03_.sql` (not an oracle feed); the y-axis lower/upper zoom clips the `+6.56%` dust spike at `#24081451`.*
* **[`Volume_Profile___Slippage_Sensitivity.ipynb`](./Volume_Profile___Slippage_Sensitivity.ipynb)** — Plots an **unweighted swap-count histogram** (`01_raw_dex_trades.csv`, relative to the hardcoded `$86,908` normal-block reference) and a block-level min–max band (`02_block_aggregation.csv`). *Caveats: `01_.csv` ends at Block `#24081533` (pre-shock) and contains 50 rows (saved stdout reflects an earlier 47-row export); histogram measures trade count rather than USD volume.*

### 2. Concentration & Top-50 Liquidation Modeling *(Active — Modeling Caveats)*
* **[`Systemic_Concentration.ipynb`](./Systemic_Concentration.ipynb)** — Reads `07_systemic_concentration_audit (limit 50).csv` (**`$4,272,024,802`** total USDT net principal proxy; **`$2,732,147,115`** Top 50 = **`63.95%`**) and plots `08_aggregate_collateral_composition.csv` on a log scale. *Caveats: The `weETH` bar (`$1.838T`) is invalid due to the `USDe` (`0x4c9edd58...`) contract mislabeling bug documented in `data/README.md`; saved stdout contains a seaborn `FutureWarning`.*
* **[`Liquidation_Waterfall.ipynb`](./Liquidation_Waterfall.ipynb)** — Loads all 50 accounts from `12_whale_liquidation_triggers.csv` and sweeps uniform collateral drops from `0%` to `80%` (`future_hf = current_hf * (1 - drop_ratio)`). Saved stdout identifies a single-percentage-point step of **`$323.77M`** at **`-52.0%`** (Rows with `HF = 2.06, 2.06, 2.08`: `$267.00M + $24.35M + $32.42M`). *Caveats: (1) Scales total `current_hf` uniformly, implicitly haircutting stablecoin collateral alongside volatile assets; (2) `current_hf > 0` retains 3 flagged rows with `0 < HF < 1.0` (`$67.92M`) at `0%` drop while excluding 4 rows with `HF = 0` (`$110.45M`); (3) stdout labels liquidatable debt as `"Potential Bad Debt"`; (4) exports `04_liquidation_waterfall_results.csv`.*

### 3. Illustrative / Synthetic Position Example *(Non-Empirical)*
* **[`Price_Divergence___Health_Factor_Audit.ipynb`](./Price_Divergence___Health_Factor_Audit.ipynb)** — Simulates a **hypothetical** `$50M` USDT loan backed by WBTC (`TARGET_HF = 1.25`, `LT = 0.83`, `ORACLE_PRICE_BASE = $86,908`) against `01_` and `02_`. Useful as an explanatory illustration of spot vs. indexed Health Factor, not a real borrower profile.

### 4. Archived / Deprecated v1 Drafts *(Moved to `./archive/` — Do Not Cite in Results)*
* **[`archive/Liquidation_Waterfall_Simulation.ipynb`](./archive/Liquidation_Waterfall_Simulation.ipynb)** — **Broken legacy v1.** Targets `06_final_whale_solvency_parameters.csv` (gross flows, 10 wallets). Raises `KeyError: 'collateral_amount_adjusted'` (actual column is `collateral_amount`), omits USD price multiplication (`amount * price_effect * lt`), collapses 5 distinct addresses labeled `'Top 10 Borrower'` into one group via `groupby('whale_nickname')`, and hardcodes the cliff annotation at `-25%`.
* **[`archive/Whale_Solvency_Trajectory.ipynb`](./archive/Whale_Solvency_Trajectory.ipynb)** — **Broken legacy v1.** Same `KeyError: 'collateral_amount_adjusted'`, gross-flow input (`06_`), and `'Top 10 Borrower'` grouping collision as above.
* **[`archive/Whale_LTV_Tracker.ipynb`](./archive/Whale_LTV_Tracker.ipynb)** — **Synthetic hardcoded draft.** Does not read any CSV; hardcodes a hypothetical V-shaped ETH path dipping to **`$2,411`** (actual WETH in `09_.csv` remained between **`$2,924.70` and `$2,928.75`**), mixes net debt (`12_`) with gross deposits (`06_`), mismatches whale nicknames (`#1/#4/#5`) vs. `05_`/`06_`, and uses estimated WETH balances for two wallets.
* **[`archive/Price_Sweep_(abandoned).ipynb`](./archive/Price_Sweep_(abandoned).ipynb)** — **Abandoned v1 scratchpad.** Superseded by `12_whale_liquidation_triggers.sql` and `Liquidation_Waterfall.ipynb`.

---

## Verified Data Dependency Mapping

| Analytical Target | Actual CSV in `../data/` | Verified Key Metric |
| :--- | :--- | :--- |
| **On-Chain DEX Deviation** | `03_deviation_audit.csv` | Block `#24081542` low `$85,858.59` (`-1.19%` vs. `$86,896`; `-1.21%` vs. `$86,908`) |
| **External Reference Proxy** | `09_oracle_market_benchmarking.csv` | `prices.usd` 5-min steps (`09:20 UTC`: WBTC `$86,692.02`, basis `-0.96%`; WETH `$2,928.75`) |
| **USDT Pool Concentration** | `07_systemic_concentration_audit (limit 50).csv` | Top 50 = **`63.95%`** (`$2.73B / $4.27B` net principal proxy) |
| **Collateral Breakdown** | `08_aggregate_collateral_composition.csv` | Unusable `weETH` row (`$1.838T`) pending `USDe` fix |
| **Liquidation Triggers (Top 50)** | `12_whale_liquidation_triggers.csv` | 43 valid rows + 7 flagged `999999` (`$178.38M`); nearest BTC trigger **`$69,981.45`** |

---

## Reproducing the Root README Univariate Stress Table

None of the legacy notebooks above directly prints the **single-factor** BTC/ETH summary table reported in the root `README.md`. To reproduce those exact figures from `data/12_whale_liquidation_triggers.csv` (run from the repository root):

```python
import pandas as pd

df = pd.read_csv("data/12_whale_liquidation_triggers.csv")
flagged = df[df["current_hf"] < 1.0]          # 7 rows, sentinel 999999 ($178.38M)
valid = df[df["current_hf"] >= 1.0]           # 43 rows

btc_valid = valid[valid["btc_liquidation_price"] > 0]
eth_valid = valid[valid["eth_liquidation_price"] > 0]

print(f"Top 50 total debt:       ${df['outstanding_debt_usdt'].sum():,.2f}")
print(f"Flagged HF < 1.0 ({len(flagged)}):    ${flagged['outstanding_debt_usdt'].sum():,.2f}")
print(f"Nearest BTC trigger:     ${btc_valid['btc_liquidation_price'].max():,.2f}")
print(f"BTC <= $85,858.59:       ${btc_valid.loc[btc_valid['btc_liquidation_price'] >= 85858.59, 'outstanding_debt_usdt'].sum():,.2f}")
print(f"BTC -50% ($45,000):      ${btc_valid.loc[btc_valid['btc_liquidation_price'] >= 45000, 'outstanding_debt_usdt'].sum():,.2f}")
print(f"BTC @ $24,111 (wick):    ${btc_valid.loc[btc_valid['btc_liquidation_price'] >= 24111, 'outstanding_debt_usdt'].sum():,.2f}")
print(f"ETH -50% ($1,500):       ${eth_valid.loc[eth_valid['eth_liquidation_price'] >= 1500, 'outstanding_debt_usdt'].sum():,.2f}")
print(f"ETH cliff $1,396-$1,490: ${eth_valid.loc[eth_valid['eth_liquidation_price'].between(1396, 1490), 'outstanding_debt_usdt'].sum():,.2f}")
print(f"ETH <= $1,396.16 (cum.): ${eth_valid.loc[eth_valid['eth_liquidation_price'] >= 1396.16, 'outstanding_debt_usdt'].sum():,.2f}")
```

**Environment:** Python 3.9+ with `pandas`, `numpy`, `matplotlib`, and `seaborn`. All protocol-state rows reflect snapshot **Block `#24081538`** (`2025-12-24 09:19:18 UTC` anchor); DEX deviation metrics reflect peak **Block `#24081542`** (`09:20:11 UTC`).
