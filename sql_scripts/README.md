# SQL Scripts: On-Chain Extraction & Risk Modeling Pipeline

This directory contains the **13 SQL scripts** (`00_` through `12_`) used to anchor the **December 24, 2025, 09:19:18 UTC (17:19:18 HKT)** event window, inspect Ethereum mainnet DEX WBTC swaps, measure **Aave V3 Ethereum USDT reserve** concentration, and solve analytic single-factor liquidation trigger prices.

> **Platform Split:** Scripts `01_`–`03_` target **Flipside** (`ethereum.defi.ez_dex_swaps`). All other scripts (`00_`, `04_`–`12_`) target **Dune SQL** (`ethereum.blocks`, `aave_v3_ethereum.*`, `prices.usd`, `chainlink.price_feeds`).

---

## Script Catalog

### Phase 0: Incident Block Anchor & Initial Borrow Scan
* **[`00_incident_block_discovery.sql`](./00_incident_block_discovery.sql)** *(Dune)* — Returns the first Ethereum block with `time >= TIMESTAMP '2025-12-24 09:19:18'` (`17:19:18 HKT`), yielding **Block `#24081538`** (protocol-state snapshot cutoff used in `04_`–`08_`, `10_`, and `12_`).
* **[`04_initial_debtor_discovery.sql`](./04_initial_debtor_discovery.sql)** *(Dune)* — Exploratory sample (`LIMIT 100`) of raw `Pool_evt_Borrow` events for USDT over the ~24-hour window preceding the shock (`24081538 - 7200` to `24081538`, assuming 12-second slots).

### Phase 1: High-Frequency DEX WBTC Microstructure (12s Slot Resolution)
* **[`01_raw_dex_trades.sql`](./01_raw_dex_trades.sql)** *(Flipside)* — Pulls up to 50 recent WBTC swaps across `uniswap-v2`, `uniswap-v3`, and `sushiswap` within `[24081338, 24081538]` ordered descending. *Note: Because `BLOCK_NUMBER <= 24081538` with `LIMIT 50`, the exported CSV ends at Block `#24081533` (`09:18:23 UTC`) and does not include `#24081538` or `#24081542`.*
* **[`02_block_aggregation.sql`](./02_block_aggregation.sql)** *(Flipside)* — Aggregates WBTC swaps per block over `[24081388, 24081688]` (`LIMIT 100`, descending) with min/avg/max price, standard deviation, two-leg USD volume (`AMOUNT_IN_USD + AMOUNT_OUT_USD`), and intra-block volatility flags. *(Contains a legacy inline comment referencing `~$98k` BTC.)*
* **[`03_deviation_audit.sql`](./03_deviation_audit.sql)** *(Flipside)* — Focused block-level aggregation over `[24081438, 24081588]` (59 active WBTC-swap blocks in the export) computing `min_price_deviation_pct` against a hardcoded pre-crash reference of **`$86,896`**. Identifies **Block `#24081542`** (`09:20:11 UTC`) with `MIN_PRICE = $85,858.59` (**`-1.19%`** vs. `$86,896`; `-1.21%` vs. the `$86,908` normal-block DEX reference constant).

### Phase 2: Exploratory Top-10 Gross Flow Profiling
* **[`05_whale_exposure_mapping.sql`](./05_whale_exposure_mapping.sql)** *(Dune)* — Identifies the Top 10 wallets by **24-hour gross USDT `Pool_evt_Borrow`** (`[24081538 - 7200, 24081538]`, **not** netted for repayments) and joins them to **cumulative lifetime gross `Pool_evt_Supply`** (`<= 24081538`, **not** netted for withdrawals or liquidations).
* **[`06_final_whale_solvency_parameters.sql`](./06_final_whale_solvency_parameters.sql)** *(Dune)* — Adds hardcoded Liquidation Thresholds (`WETH = 0.825`, `WBTC = 0.75`, `wstETH = 0.81`, labeled `weETH = 0.80`, `Other = 0.75`) onto the same **gross** 24h-borrow / lifetime-supply Top-10 table from `05_`. *Do not treat outputs as net outstanding balances.*

### Phase 3: Systemic USDT Concentration & Aggregate Collateral
* **[`07_systemic_concentration_audit.sql`](./07_systemic_concentration_audit.sql)** *(Dune)* — Computes cumulative **net principal USDT debt proxy** (`Borrow - Repay - LiquidationCall`, `evt_block_number <= 24081538`, `HAVING SUM(net_change) > 0`) for all wallets and evaluates the Top-50 share: **`$2,732,147,115 / $4,272,024,802 = 63.95%`** (`High Concentration`).
* **[`08_aggregate_collateral_composition.sql`](./08_aggregate_collateral_composition.sql)** *(Dune — **Syntax Corrupted in Export**)* — Aggregates net principal collateral (`Supply - Withdraw - LiquidationCall`) held by active USDT borrowers grouped by asset category. **Warning:** The committed file is missing SQL comment delimiters (`/* */`, `--`) and `/`, `*`, `<`, `>` operators (turning `<= 24081538` into `= 24081538` and breaking scaling expressions) and must be restored before re-running. Also affected by the `USDe`/`weETH` address swap below.

### Phase 4: Benchmark Pricing & Oracle Event Queries
* **[`09_oracle_market_benchmarking.sql`](./09_oracle_market_benchmarking.sql)** *(Dune)* — Retrieves `prices.usd` (`blockchain = 'ethereum'`) for `WETH`, `WBTC`, and `USDC` from `2025-12-24 09:10:00` to `09:30:00 UTC`. Used as an external reference proxy (values update in 5-minute steps forward-filled to 1-minute rows; not Binance 1-minute spot or Chainlink logs).
* **[`10_chainlink_oracle_staleness_audit.sql`](./10_chainlink_oracle_staleness_audit.sql)** *(Dune — **Limitations Apply**)* — Queries `chainlink.price_feeds` at exact `block_number = 24081538` for **`ETH/USD`** (omits `blockchain = 'ethereum'` and does **not** query `BTC/USD`). Returned **0 rows**.
* **[`11_oracle_event_density_audit.sql`](./11_oracle_event_density_audit.sql)** *(Dune — **Limitations Apply**)* — Queries `chainlink.price_feeds` (`blockchain = 'ethereum'`) for **`ETH/USD`** over `09:15:00–09:25:00 UTC` (does **not** query `BTC/USD`). Returned **0 rows**. *Empty results alone cannot prove oracle liveness or non-staleness.*

### Phase 5: Top-50 Analytic Liquidation Triggers
* **[`12_whale_liquidation_triggers.sql`](./12_whale_liquidation_triggers.sql)** *(Dune — **Core Model Script**)* — Computes cumulative net principal USDT debt (`HAVING SUM(net_change) > 1000`, `LIMIT 50`) and net principal collateral (`Supply - Withdraw - LiquidationCall`, `evt_block_number <= 24081538`), then solves univariate `eth_liquidation_price` and `btc_liquidation_price` at `HF = 1.0`. Includes a **1% dust filter** (returns `0` if an asset bucket contributes `< 1%` of debt capacity) and a **sentinel flag `999999`** when proxy `current_hf < 1.0`.

---

## Technical Parameters Actually Used in SQL

| Parameter | Implementation in SQL | Notes |
| :--- | :--- | :--- |
| **Snapshot Cutoff Block** | `evt_block_number <= 24081538` | Used in `05_`–`08_`, `12_` (`04_` uses `24081538 - 7200` to `24081538`) |
| **Slot Cadence** | 12 seconds (Ethereum PoS) | Inline headers referencing `15s` in `01_.sql` are legacy comments |
| **Decimal Scaling** | `WBTC = 8`, `USDT/USDC = 6`, `ELSE = 18` | Any unlisted 6- or 8-decimal collateral (e.g., `cbBTC`) is mis-scaled by `1e18` |
| **Hardcoded Valuation Prices** | `03_`: WBTC ref **`$86,896`**<br>`05_/06_/08_/12_`: WBTC **`$90,000`**, WETH/wstETH/`0x4c9e...` **`$3,000`**, `ELSE = $1` | `$86,908` is **not** in any SQL file; it is used only as a notebook reference constant |
| **Hardcoded LTs (`06_`, `12_`)** | `WETH = 0.825`, `wstETH = 0.81`, `0x4c9e... = 0.80`, `WBTC = 0.75`, `ELSE = 0.75` | Does not include E-Mode thresholds or dynamic governance updates |
| **Netting Scope** | Net principal flow (`07_`, `08_`, `12_`) vs. gross flow (`05_`, `06_`) | Omits compound interest accrual (`variableBorrowIndex` / `liquidityIndex`) and `aToken` transfers |

---

## Critical Known SQL Issues (Pending v2 Re-Run)

1. **Contract-Address Swap (`05_`, `06_`, `08_`, `12_.sql`):** `0x4c9edd5852cd905f086c759e8383e09bff1e68b3` is **Ethena USDe** (`~$1`), **not** ether.fi `weETH` (`0xcd5fe23c85820f7b72d0926fc9b05b43e359b7ee`). Pricing it at `$3,000` inflates `08_.csv` (`$1.838T`) and 8 rows in `12_.csv` (`current_hf > 1,000`), while real `weETH` drops into the `$1` bucket.
2. **DEX Price & Volume Proxies (`01_`–`03_.sql`):** `AMOUNT_IN_USD / AMOUNT_IN` relies on Flipside's USD valuation columns rather than raw stablecoin/WBTC swap leg ratios, and `AMOUNT_IN_USD + AMOUNT_OUT_USD` double-counts notional volume.
3. **Syntax Damage (`08_aggregate_collateral_composition.sql`):** Restore stripped operators (`/`, `*`, `<`, `>`) and comment syntax before executing.
4. **Oracle Feed Coverage (`10_`, `11_.sql`):** Switch/add `base = 'BTC'` and retrieve the latest round `<= #24081538` and earliest round `>= #24081542` to verify freshness against Chainlink's heartbeat.
5. **Missing Realized Liquidation Query:** Add a `Pool_evt_LiquidationCall` query spanning Blocks `#24081538–#24081542` to provide direct log-level verification alongside the modeled trigger output.
