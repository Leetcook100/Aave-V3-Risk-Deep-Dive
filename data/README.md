# Data Vault: Exported CSV Audit Artifacts

This directory stores the **13 CSV exports** corresponding 1-to-1 with `sql_scripts/00_*.sql` through `12_*.sql` for the **Aave V3 Ethereum USDT reserve** forensic audit (**December 24, 2025, 09:19:18 UTC / 17:19:18 HKT**).

---

## Dataset Inventory

### Phase 0: Incident Block Discovery & Initial Borrow Sample
* **[`00_incident_block_discovery.csv`](./00_incident_block_discovery.csv)** *(1 row)* — Maps `2025-12-24 09:19:18 UTC` to **Block `#24081538`**. *Formatting note: Excel truncated seconds (`24/12/2025 9:19`).*
* **[`04_initial_debtor_discovery.csv`](./04_initial_debtor_discovery.csv)** *(100 rows)* — Sample of raw USDT `Pool_evt_Borrow` events within ~24 hours prior to Block `#24081538`. *Formatting note: Large integers (`amount`, `borrowRate`) contain Excel scientific-notation rounding.*

### Phase 1: On-Chain DEX WBTC Microstructure (Flipside `ez_dex_swaps`)
* **[`01_raw_dex_trades.csv`](./01_raw_dex_trades.csv)** *(50 rows)* — Transaction-level WBTC swaps across `uniswap-v2`, `uniswap-v3`, and `sushiswap` (all 50 exported rows executed on **`uniswap-v3`**; **no Curve data**). Spans Blocks **`#24081463`–`#24081533`** (`09:04:23–09:18:23 UTC`); does **not** reach `#24081538` or `#24081542` due to `LIMIT 50`.
* **[`02_block_aggregation.csv`](./02_block_aggregation.csv)** *(100 rows)* — Block-level WBTC swap summary (12-second Ethereum PoS slot cadence) descending from Block **`#24081688`** (`09:49:35 UTC`). `TOTAL_VOLUME_USD` sums both swap legs (`AMOUNT_IN_USD + AMOUNT_OUT_USD`, double-counting notional volume).
* **[`03_deviation_audit.csv`](./03_deviation_audit.csv)** *(59 active WBTC-swap blocks)* — Block-level summary spanning **`#24081438`–`#24081586`** (`08:59:23–09:29:11 UTC`). Key records:
  * **Peak negative deviation — Block `#24081542`** (`09:20:11 UTC`): `SWAP_COUNT = 3`, `MIN_PRICE = $85,858.59`, `AVG_PRICE = $86,562.74`, `MAX_PRICE = $86,920.66`, `PRICE_RANGE = $1,062.07`, `TOTAL_VOLUME_USD = $34,614.41` (two-leg sum), `VOLATILITY_FLAG = HIGH_VOLATILITY`, `MIN_PRICE_DEVIATION_PCT = -1.19` (vs. hardcoded **`$86,896`**; equivalent to **`-1.21%`** vs. `$86,908`).
  * **Dust outlier — Block `#24081451`** (`09:01:59 UTC`): `SWAP_COUNT = 1`, `TOTAL_VOLUME_USD = $0.10`, printing `$92,592.59` (`+6.56%`).
  * *Does **not** contain an Aave/Chainlink oracle price column.*

### Phase 2: Exploratory Top-10 Gross Flow Tables *(Not Net Balances)*
* **[`05_whale_exposure_mapping.csv`](./05_whale_exposure_mapping.csv)** *(33 rows, 10 addresses)* — Cumulative lifetime **gross** `Supply` (no withdrawals subtracted) paired with 24-hour **gross** USDT `Borrow` (no repayments subtracted). Includes inflated gross figures (e.g., `Whale #4` `13.22M WETH` cumulative deposits) and the `USDe`/`weETH` mislabeling bug.
* **[`06_final_whale_solvency_parameters.csv`](./06_final_whale_solvency_parameters.csv)** *(33 rows, 10 addresses)* — Same gross dataset as `05_` with hardcoded `liquidation_threshold` values appended. Key quantity column is named **`collateral_amount`** (not `collateral_amount_adjusted`).

### Phase 3: Systemic USDT Concentration & Aggregate Collateral
* **[`07_systemic_concentration_audit (limit 50).csv`](./07_systemic_concentration_audit%20(limit%2050).csv)** *(1 summary row)* — Cumulative net principal USDT debt proxy (`evt_block_number <= 24081538`):
  * `global_usdt_debt`: **`4272024802`** (`$4.27B`)
  * `whales_50_debt`: **`2732147115`** (`$2.73B`)
  * `top_50_ratio_percentage`: **`63.95`** (`High Concentration`)
  * *(Note: There is no separate un-suffixed `07_systemic_concentration_audit.csv` file in this directory.)*
* **[`08_aggregate_collateral_composition.csv`](./08_aggregate_collateral_composition.csv)** *(6 asset-category rows — **Data Integrity Warning**)* — Net principal collateral proxy for active USDT borrowers. **Do not cite the `weETH` row (`612,689,067.5` tokens / `1.83807E+12` USD):** the underlying SQL mislabeled **Ethena USDe** (`0x4c9edd5852cd905f086c759e8383e09bff1e68b3`, `~$1`) as `weETH` and multiplied by `$3,000` (`~$612.69M` at `$1`), while genuine `weETH` (`0xcd5fe23c...`) was binned into `Other/Minor Assets` at `$1`.

### Phase 4: Reference Prices & Oracle Event Exports
* **[`09_oracle_market_benchmarking.csv`](./09_oracle_market_benchmarking.csv)** *(63 rows: 21 minutes × 3 assets)* — Dune `prices.usd` (`blockchain = 'ethereum'`) for `WBTC`, `WETH`, and `USDC` over `09:10–09:30 UTC`. **Granularity note:** Values update **every 5 minutes** and repeat across intermediate minutes:
  * `09:10–09:14 UTC`: WBTC `$86,705.86` | WETH `$2,927.67` | USDC `$1.000282`
  * `09:15–09:19 UTC`: WBTC `$86,683.71` | WETH `$2,928.33` | USDC `$1.000247`
  * `09:20–09:24 UTC`: WBTC `$86,692.02` | WETH `$2,928.75` | USDC `$1.000224`
  * `09:25–09:29 UTC`: WBTC `$86,674.28` | WETH `$2,926.27` | USDC `$1.000306`
  * `09:30 UTC`: WBTC `$86,667.99` | WETH `$2,924.70` | USDC `$1.000300`
* **[`10_chainlink_oracle_staleness_audit.csv`](./10_chainlink_oracle_staleness_audit.csv)** *(0 data rows)* — Contains `No results from query.` (queried **`ETH/USD`** only at Block `#24081538`). **Inconclusive on its own**; cannot separately confirm oracle liveness or `BTC/USD` behavior.
* **[`11_oracle_event_density_audit.csv`](./11_oracle_event_density_audit.csv)** *(0 data rows)* — Contains `No results from query.` (queried **`ETH/USD`** only over `09:15–09:25 UTC`). **Inconclusive on its own**; requires bounding `AnswerUpdated` queries before and after the window.

### Phase 5: Top-50 Analytic Liquidation Triggers *(Core Stress-Test Dataset)*
* **[`12_whale_liquidation_triggers.csv`](./12_whale_liquidation_triggers.csv)** *(50 rows; sum of `outstanding_debt_usdt` = **`$2,732,147,114.87`**)* — Per-account analytic ETH and BTC liquidation trigger prices at `HF = 1.0` (SQL calibration: `WBTC = $90,000`, `WETH/wstETH = $3,000`, `other = $1`; `LT`: `WETH = 0.825`, `wstETH = 0.81`, `WBTC = 0.75`, `other = 0.75`).
  * `0` denotes either an asset below the 1% collateral-contribution dust filter or zero required price (`GREATEST(0, ...)`).
  * `999999` is a sentinel flagging **7 accounts** (`$178,375,587.15` total debt) with proxy `current_hf < 1.0` (`4` at `HF = 0`, `3` at `0.01`, `0.08`, `0.74`), driven by omitted/unmapped collateral (and 8-decimal tokens mis-scaled by `1e18`).
  * **8 accounts** (`$525,386,259.40` total debt) display `current_hf` between `1,065.22` and `4,873.14` (with ETH triggers of `$0.14–$2.29` or `0`) due to the `USDe`/`weETH` 3,000× mispricing bug.
  * The **6 BTC-sensitive accounts** (`$211,917,577.91`, triggers `$24,139.36–$69,981.45`) and **10 ETH cliff/shock accounts** (`$913,473,830.53`, triggers `$1,396.16–$2,307.71`) all carry normal proxy Health Factors (`1.28–2.15`).

---

## Data Hygiene & Encoding Notes

* **Timestamps:** All timestamps are **UTC** (`2025-12-24 09:19:18 UTC` = `17:19:18 HKT`). Exports saved through Excel (`00_`, `04_`, `09_`) use `DD/MM/YYYY H:MM` format with truncated seconds (`dayfirst=True` required in `pandas`).
* **Encoding:** Dune CSV exports (`00_`, `04_`–`12_`) include a UTF-8 BOM (`\ufeff`); standard `pandas.read_csv()` handles this automatically.
* **LT Baseline Difference:** The SQL trigger file (`12_`) applies `WBTC LT = 0.75`, `WETH LT = 0.825`, `wstETH LT = 0.81`, and `Other = 0.75`—not `0.83` for WBTC.
* **Verification:** All block heights, contract addresses, and transaction hashes can be checked directly on [Etherscan](https://etherscan.io).
