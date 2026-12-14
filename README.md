# Aave V3 Ethereum USDT Pool: BTC/USD1 Flash Crash Forensic Audit

A block-level quantitative risk study examining basis risk, borrower concentration, and single-factor liquidation sensitivity on **Aave V3 Ethereum (USDT reserve)** around the **December 24, 2025, 09:19:18 UTC (17:19:18 HKT)** localized flash crash on Binance's **BTC/USD1** spot pair (`$24,111` shadow wick).

## Executive Summary

On **December 24, 2025 at 09:19:18 UTC (17:19:18 HKT)**, thin-book selling on Binance's centralized **BTC/USD1** spot market drove a brief wick to **`$24,111`**. Using Ethereum mainnet event logs (Dune) and DEX swap records (Flipside) at Ethereum's native **12-second PoS slot cadence**, this audit measures on-chain WBTC spillover and stress-tests the **Top 50 USDT net principal borrowers** (`$2.73B`, **63.95%** of the **`$4.27B`** cumulative net principal USDT debt proxy as of snapshot **Block `#24081538`**).

* **Localized On-Chain Spillover:** Four blocks (48 seconds) after `#24081538`, WBTC DEX trades hit a local low of **`$85,858.59`** at **Block `#24081542`** (`09:20:11 UTC` / `17:20:11 HKT`)—a deviation of **`-1.19%`** vs. the hardcoded pre-crash benchmark (`$86,896.00` in `03_deviation_audit.csv`), **`-1.21%`** vs. the prevailing normal-block WBTC DEX reference (`$86,908.00`), and **`-0.96%`** vs. Dune's `prices.usd` 5-minute step benchmark at `09:20 UTC` (`$86,692.02`).
* **Zero Modeled Triggers at Realized DEX Low:** Excluding 7 accounts flagged with proxy `current_hf < 1.0` (`999999` sentinel, `$178.38M`, driven by incomplete collateral coverage/mapping), **0 of the remaining 43 Top-50 accounts** are triggered at `$85,858.59`. The closest BTC-sensitive trigger sits at **`$69,981.45`** (`0x6b256382...`, `$17.40M` debt, proxy `HF = 1.28`).
* **Stress-Test Exposure (Univariate, from `12_whale_liquidation_triggers.csv`):** Under **`-50%`** single-factor shocks relative to the SQL pricing benchmarks (`WBTC = $90,000`, `WETH = $3,000`), modeled **liquidatable debt** totals **`$104.95M`** on BTC (`<= $45,000`, 4 accounts) and **`$177.03M`** on ETH (`<= $1,500`, 4 accounts).
* **ETH Liquidation Cliff & Counterfactual BTC Tail Shock:** Just below `-50%` on ETH, a dense cluster of **6 accounts** between **`$1,396.16` and `$1,489.75`** (`-50.34%` to `-53.46%` vs. `$3,000`) adds **`$736.44M`** in incremental liquidatable debt (**`$913.47M`** cumulative across 10 accounts). In the extreme counterfactual where Aave V3 priced BTC directly at Binance's **`$24,111`** wick (holding ETH at `$3,000`), all **6** valid BTC-sensitive accounts trigger, totaling **`$211.92M`** in liquidatable debt.

> **Scope Note:** All exposure figures represent **liquidatable USDT debt crossing `HF < 1.0`** under an event-level net principal flow proxy—not realized protocol bad debt (`collateral < debt`). See [Methodology & Data Limitations](#methodology--data-limitations) for known proxy constraints and active pipeline defects.

---

## Incident Timeline & On-Chain Basis Audit

| Event / Metric | Value | Source / Calculation |
| :--- | :--- | :--- |
| **BTC/USD1 CEX Flash-Crash Low** | **`$24,111.00`** | External market event (Binance BTC/USD1 spot pair) |
| **Incident Anchor Timestamp** | **2025-12-24 09:19:18 UTC** (`17:19:18 HKT`) | `sql_scripts/00_incident_block_discovery.sql` |
| **First Block >= Anchor (State Snapshot Cutoff)** | **Block `#24081538`** (est. `09:19:23 UTC`)* | `data/00_incident_block_discovery.csv` |
| **DEX WBTC Peak Deviation Block** | **Block `#24081542`** (`09:20:11 UTC` / `17:20:11 HKT`) | `data/03_deviation_audit.csv` |
| **Block `#24081542` WBTC Min / Avg / Max** | **`$85,858.59`** / `$86,562.74` / `$86,920.66` | `data/03_deviation_audit.csv` (3 swaps; `$34,614.41` two-leg volume, `~$17,307` single-sided) |
| **Deviation vs. `$86,896.00` Pre-Crash Ref.** | **`-1.19%`** (`-1.1939%`) | Reported in `03_deviation_audit.csv` (`MIN_PRICE_DEVIATION_PCT`) |
| **Deviation vs. `$86,908.00` Normal-Block DEX Ref.** | **`-1.21%`** (`-1.2075%`) | `(85,858.59 - 86,908.00) / 86,908.00` |
| **Deviation vs. `$86,692.02` `prices.usd` (09:20 UTC)** | **`-0.96%`** (`-0.9614%`) | `data/09_oracle_market_benchmarking.csv` (`09:19 UTC`: `$86,683.71`) |
| **Ethereum PoS Slot Interval** | **12 seconds** | Confirmed via consecutive timestamps in `03_deviation_audit.csv` |

*\*`00_incident_block_discovery.csv` truncates seconds (`24/12/2025 9:19`); `09:19:23 UTC` is inferred by subtracting one 12-second slot from Block `#24081539` (`09:19:35 UTC`).*

---

## Systemic Concentration & Univariate Liquidation Sensitivity

### 1. Aave V3 Ethereum USDT Debt Concentration (`Block <= #24081538`)

| Metric | Value | Source |
| :--- | :--- | :--- |
| **Total USDT Reserve Net Principal Debt Proxy** | **`$4,272,024,802`** (`$4.27B`) | `data/07_systemic_concentration_audit (limit 50).csv` |
| **Top 50 Borrowers Net Principal Debt Proxy** | **`$2,732,147,115`** (`$2.73B`)* | `data/07_systemic_concentration_audit (limit 50).csv` |
| **Top 50 Share of USDT Pool** | **`63.95%`** (`High Concentration`) | `2,732,147,115 / 4,272,024,802` |

*\*Exact 50-row sum in `data/12_whale_liquidation_triggers.csv` is `$2,732,147,114.87`.*

### 2. Top-50 Account Classification (`data/12_whale_liquidation_triggers.csv`)

* **33 ETH-sensitive accounts** (`0 < eth_liquidation_price < 999999`) — includes 6 accounts with distorted `current_hf > 1,000` (see USDe/weETH mapping note below)
* **6 BTC-sensitive accounts** (`0 < btc_liquidation_price < 999999`, totaling **`$211,917,577.91`**)
* **4 dual-zero trigger accounts** (`eth = 0, btc = 0`, totaling **`$80,688,839.64`** — 2 stablecoin-backed with `HF` 2.41–3.17, 2 distorted with `HF > 1,000`)
* **7 flagged proxy `HF < 1.0` accounts** (sentinel `999999`, totaling **`$178,375,587.15`** — 4 rows at `HF = 0`, 3 rows at `HF` 0.01 / 0.08 / 0.74; excluded from trigger counts below)

### 3. Single-Factor Stress-Test Summary (43 Non-Flagged Accounts)

All triggers in `data/12_whale_liquidation_triggers.csv` are solved analytically at `HF = 1.0` using static SQL benchmarks (**`WBTC = $90,000`**, **`WETH / wstETH = $3,000`**, other = `$1`) and static Liquidation Thresholds (**`WETH = 0.825`**, **`wstETH = 0.81`**, **`WBTC = 0.75`**, other = **`0.75`**), holding the non-shocked asset constant:

$$HF = \frac{\sum_i \left(\text{Collateral}_i \times P_i \times LT_i\right)}{\text{Debt}_{\text{USDT}}}$$

For a single-asset collateral position with initial $LTV = D / C$, the exact maximum tolerable collateral price decline before liquidation ($HF < 1.0$) is:

$$d_{\max} = 1 - \frac{LTV}{LT} = 1 - \frac{1}{HF}$$

| Scenario (Univariate, Ceteris Paribus) | Shocked Price (vs. SQL Base) | Accounts Triggered | Liquidatable Debt (USD) | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Realized DEX WBTC Low (`#24081542`)** | `$85,858.59` (`-4.60%` vs. `$90K`) | **0** | **`$0`** | Nearest BTC trigger: **`$69,981.45`** (`0x6b256382...`, `$17.40M`, `HF = 1.28`) |
| **BTC `-50%` Shock** | `$45,000.00` (`-50.00%` vs. `$90K`)* | **4** | **`$104,950,273.04`** (`$104.95M`) | Triggers at `$69,981.45`, `$65,349.61`, `$55,356.35`, `$48,926.58` |
| **BTC Counterfactual (`BTC/USD1` Wick)** | `$24,111.00` (`-73.21%` vs. `$90K`) | **6** | **`$211,917,577.91`** (`$211.92M`) | Adds `$31,638.14` (`$37.78M`) and **`$24,139.36`** (`$69.19M`, only `$28.36` above wick) |
| **ETH `-50%` Shock** | `$1,500.00` (`-50.00%` vs. `$3K`)** | **4** | **`$177,034,624.72`** (`$177.03M`) | Triggers at `$2,307.71`, `$2,193.10`, `$1,994.86`, `$1,863.71` |
| **ETH Liquidation Cliff Band (Incremental)** | `$1,396.16–$1,489.75` (`-50.34%` to `-53.46%`) | **6** | **`$736,439,205.81`** (`$736.44M`) | Cumulative at `$1,396.16`: **10 accounts / `$913,473,830.53`** (`$913.47M`) |

*\*An identical set of 4 accounts triggers at `-50%` of `$86,908` (`$43,454`) or `$86,896` (`$43,448`).*  
*\*\*Measured against the SQL calibration benchmark (`$3,000`). Against `09_oracle_market_benchmarking.csv`'s `09:20 UTC` WETH value (`$2,928.75`), `-50%` (`$1,464.38`) would also cross `$1,489.75` (`$14.66M`) and `$1,473.87` (`$103.00M`), reaching `$294.70M`.*  
*Note: These univariate tallies are audited directly from `data/12_whale_liquidation_triggers.csv`. The legacy scripts in `/analysis/` do not yet isolate all five rows above (see `analysis/README.md`).*

---

## Oracle Mechanism Context

Chainlink push-based Data Feeds on Ethereum Mainnet operate on a **dual-trigger** architecture (whichever occurs first)—not a 15-second heartbeat:
1. **Deviation Threshold:** Triggers an on-chain update when the off-chain aggregated median diverges from the last published round by a configured threshold (standard Ethereum mainnet BTC/USD and ETH/USD feeds use **`0.5%`**).
2. **Heartbeat:** Maximum time elapsed between forced on-chain updates when price movement stays below the deviation threshold (typically **1 hour or 24 hours** on Ethereum mainnet feeds).

Aave V3's insulation from Binance's isolated `BTC/USD1` `$24,111` wick primarily reflects **off-chain multi-exchange VWAP/MWAP aggregation and decentralized oracle-node medianization**, which prevent a single illiquid pair from shifting the consensus feed.

---

## Methodology & Data Limitations

1. **Event-Level Net Principal Flow Proxy:** Position queries (`07_`, `08_`, `12_.sql`) sum historical `Borrow - Repay - LiquidationCall` and `Supply - Withdraw - LiquidationCall` up to Block `#24081538`. They omit accrued compound interest (`variableBorrowIndex` / `liquidityIndex`), `aToken` transfers (`BalanceTransfer`), `setUserUseReserveAsCollateral` flags, E-Mode thresholds, and non-USDT debt legs on the same address. Production solvency snapshots require archive-node calls to `Pool.getUserAccountData()`.
2. **Known Contract-Address Mislabeling (`USDe` vs. `weETH`):** In `05_`, `06_`, `08_`, and `12_.sql`, Ethereum contract `0x4c9edd5852cd905f086c759e8383e09bff1e68b3`—which is actually **Ethena USDe** (`~$1`, 18 decimals)—was inadvertently labeled as **weETH** (actual contract: `0xcd5fe23c85820f7b72d0926fc9b05b43e359b7ee`) and priced at `$3,000`. As a result, `data/08_aggregate_collateral_composition.csv` overstates that row as `$1.838T` (`~$612.69M` at `$1`), and **8 accounts** in `data/12_whale_liquidation_triggers.csv` (`$525.39M` total debt) show inflated `current_hf > 1,000`. Conversely, unmapped assets—including real `weETH`, `rETH`, `cbETH`, `sUSDe`, and 8-decimal `cbBTC` scaled by `1e18`—fall into the default `$1` / 18-decimal bucket, contributing to the **7 flagged proxy `HF < 1.0` accounts** (`$178.38M`). None of the 6 BTC-sensitive accounts or 10 ETH cliff accounts (`$1,396–$2,308`) exhibit `HF > 1,000` inflation (`HF` range `1.28–2.15`).
3. **Static Prices & LT Sensitivity:** `12_.sql` fixes `WBTC = $90,000`, `WETH / wstETH = $3,000` (ignoring `wstETH`'s staking-accrual premium over `1 ETH`), and `WBTC LT = 0.75` (more conservative than Aave V3 Ethereum Core's prior `0.78` parameter). Under the `$24,111` counterfactual, whale `0x4ed0b41d...` (`$69.19M`, trigger `$24,139.36`) sits only `$28.36` inside the shock; shifting `WBTC LT` from `0.75` to `0.78` lowers its modeled trigger to `~$23,210.92`.
4. **Oracle & Realized Liquidation Evidence Gaps:**
   * `10_` and `11_.sql` queried **`ETH/USD`** (not `BTC/USD`) in Dune's `chainlink.price_feeds` and returned **0 rows** (`No results from query.`). An empty event-table result does **not** by itself distinguish normal below-threshold silence from feed staleness or table/indexing lag.
   * `09_oracle_market_benchmarking.csv` sources Dune's `prices.usd` (5-minute step values forward-filled to minute timestamps), not Binance 1-minute spot or raw Chainlink `AnswerUpdated` logs.
   * `$86,908.00` is a normal-block DEX reference constant rather than an indexed `AaveOracle.getAssetPrice()` log.
   * A direct `Pool_evt_LiquidationCall` query covering Blocks `#24081538–#24081542` is not yet committed in `/sql_scripts`; hence zero liquidation is reported as a **modeled outcome** rather than a raw liquidation-log proof.
5. **DEX Indexing Artifacts:** Queries `01_–03_.sql` (Flipside `ethereum.defi.ez_dex_swaps`) estimate price via `AMOUNT_IN_USD / AMOUNT_IN` rather than counter-asset token ratios, sum both legs (`AMOUNT_IN_USD + AMOUNT_OUT_USD`, double-counting volume), and include a dust outlier at Block `#24081451` (`$0.10` two-leg volume printing `$92,592.59`, `+6.56%`).
6. **Univariate Scope vs. Realized Bad Debt:** Single-factor shocks ignore BTC–ETH drawdown correlation and LST de-peg risk. Crossing `HF < 1.0` measures **liquidatable debt**, whereas realized bad debt depends on Aave V3 close factors (50% when `0.95 <= HF < 1.0`; 100% when `HF < 0.95`), liquidation bonuses, and on-chain market-impact feedback.
7. **Committed SQL/Notebook Reproducibility Caveats:** `sql_scripts/08_aggregate_collateral_composition.sql` contains stripped arithmetic/comparison operators from export and requires syntax restoration before re-execution. Several v1 notebooks in `/analysis/` are flagged as legacy/deprecated; see `analysis/README.md`.

---

## Repository Structure

| Directory | Contents | Documentation |
| :--- | :--- | :--- |
| [`./sql_scripts/`](./sql_scripts/) | 13 SQL extraction & modeling queries (`00_`–`12_`) spanning Dune & Flipside | [`sql_scripts/README.md`](./sql_scripts/README.md) |
| [`./data/`](./data/) | 13 exported CSV snapshots & audit outputs matching `00_`–`12_` | [`data/README.md`](./data/README.md) |
| [`./analysis/`](./analysis/) | 10 Jupyter Notebooks (active charts + flagged legacy/synthetic v1 drafts) | [`analysis/README.md`](./analysis/README.md) |

## Planned v2 Remediation Roadmap

* Restore operators/comments in `08_aggregate_collateral_composition.sql` and fix the `USDe` (`0x4c9edd58...`) / `weETH` (`0xcd5fe23c...`) contract map + add 8-decimal `cbBTC` across `05_`, `06_`, `08_`, and `12_.sql`.
* Add `BTC/USD` and `ETH/USD` bounding `AnswerUpdated` oracle queries (latest round `<= #24081538` and first round `>= #24081542`) plus a `Pool_evt_LiquidationCall` log check.
* Update notebook CSV paths to `../data/`, add a dedicated univariate summary script reproducing the table above from `12_whale_liquidation_triggers.csv`, and archive deprecated v1 notebooks.

## Tech Stack

* **SQL:** Dune SQL (`ethereum.blocks`, `aave_v3_ethereum.*`, `prices.usd`, `chainlink.price_feeds`) & Flipside SQL (`ethereum.defi.ez_dex_swaps`)
* **Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`
* **Risk Analytics:** Concentration (Top-N) Analysis, Analytic Health-Factor Inversion, Deterministic Stress Testing
