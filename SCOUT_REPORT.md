# Spot / DEX-Reserve Manipulation Scouting Report

## 0. Decision

**Selected protocol: Inverse Finance FiRM (Ethereum).**

**Selected valuation chain:** the `reUSD / USD` `ChainlinkCurveWindDownFeed` → `CurveLPPessimisticFeed` → `CurveLPYearnV2Feed` → FiRM `Oracle` → FiRM market liquidation.

**Confirmation status:** **Confirmed staged manipulation with an executed local-fork liquidation path on the yvLP market.** The same feed and oracle also price the direct LP market; its extraction is quantified by state-based computation but was not executed locally because a third-party reward-vault leg reverts inside the local fork environment.

**Cards:** `S03` (Curve StableSwap EMA/price-oracle valuation), `S05` (Yearn receipt conversion), `S08` (liquidation consumer); `S02` as the dependent LP-feed layer.

**Why this protocol:** FiRM prices two identified active reUSD-collateral markets through a Curve StableSwap EMA that can be driven to a hard `2e18` cap by a `~0.9M reUSD` swap. The `866s` EMA requires a `~34 minute` hold to cross the feed's `1.9e18` wind-down trigger, after which a permissionless activation locks a roughly 47% lower feed price. The market's liquidation path consumes that price without checking the feed's stale `updatedAt` flag. The resulting liquidation extracts collateral worth far more than the manipulation cost.

**Headline fork result (pinned block `26,724,810`, baseline reUSD feed `$0.992229`):**

- Manipulation: `925,000 reUSD` swapped in chunks to the pool's `2e18` spot cap; `2,040s` EMA climb; round-trip swap cost **`625.755 reUSD`**.
- Trigger: `EMA = 1.90568044e18`; wind-down activation locks `startPrice = 0.52347771e18` and pays the caller `20 DOLA`.
- Liquidation: repay **`745,311.4005 DOLA`**, seize **`1,053,615.2183 yvLP`**.
- Real exit: unwrap yvLP → remove Curve LP → redeem sDOLA; final deltas are **`+584,002.0038 reUSD`** and **`+165,223.8502 DOLA`**, giving **`744,687.7297` DOLA-equivalent net profit** at the baseline reUSD mark, after swap cost and after the 20 DOLA activation reward (pre-gas).
- Separate direct-LP market exposure at the same trigger (computed, not included in the executed total): `703,015.42 DOLA` repay, `1,295,230.27 LP` seized, `1,399,158.92` baseline value, `696,143.50` extraction before manipulation cost.

This is **not a same-transaction flash-loan attack**: the `1.9e18` EMA trigger cannot be reached in one block. It is a staged/two-phase attack: hold the reUSD position for about 34 minutes, then execute activation, unwind, liquidation, and exit atomically at the trigger.

---

## 1. DefiLlama scouting funnel

Evidence: `[EV-13]`.

| Stage | Data / filter | Result |
|---|---|---:|
| Protocol universe | DefiLlama protocol list | 9,360 protocols |
| Historical pattern baseline | DefiLlama hack records; `Spot Price Manipulation` technique | 1,453 records; **139** spot-price-manipulation records |
| Working candidate set | EVM chains, TVL above `$300k`, lending / CDP / yield / vault / stablecoin / DEX consumer patterns | **419** candidates |
| Yield-market inventory | DefiLlama yield pools; reUSD-symbol pools | 18,952 yield pools; **53** reUSD-symbol pools |
| Selected protocol | Inverse Finance FiRM | TVL **`$13.20M`**, 2 audits, Ethereum, 25 FiRM yield markets |
| Selected markets | FiRM `YVCURVE-REUSD-SDOLA-F` and `REUSDSDOLA` | market TVL **`$1.48M`** and **`$1.40M`** |

The hack-history pass was used only for pattern selection: reserve/EMA quote → LP/receipt valuation → lending liquidation or value-moving consumer. No historical incident names, dates, transaction hashes, attacker addresses, or historical loss amounts are included in this operational report.

Other candidates reviewed and parked during the broad screen included Harvest CLVault, 40 Acres PharaohSwapper, infiniFi, Superform, Cap, Monolith, Yield Basis, AirPuff, Alpaca V2, 3F/grunt, Exactly, and Curvance. They were not advanced to the same executed proof because their live valuation paths did not show a comparable manipulable-reserve-to-consumer-chain under the available fork state.

Selection advantage of the FiRM chain:

1. Each valuation step is transparent and on-chain: pool EMA → pessimistic LP feed → Yearn share conversion → oracle → liquidation.
2. The manipulated input has a **hard cap** (`2e18`) and a **single permissionless activation** (`startWindDown`) that locks the low price.
3. The consumer moves real collateral (`yvLP` / `LP`) against DOLA debt, not a speculative reward token.
4. Live exit liquidity exists through Yearn withdrawal, Curve proportional LP removal, and sDOLA redemption.

---

## 2. Contract and market inventory

All addresses and live values were read from Ethereum fork state at block **`26,724,810`** (`[EV-07]`).

| Contract | Address | Role |
|---|---|---|
| `ChainlinkCurveWindDownFeed` | `0xF2687C32c03c1B4a52015a029C58f99DC851eFC0` | `reUSD / USD` feed; reads `price_oracle(0)`; permissionless wind-down activation |
| `CRVUSD / USD` base feed | `0xEA1c1b6858286cE2d94a618e69542dD1dD1E69DE` | 18-decimal base USD feed (`0.99758124e18`) |
| Curve reUSD/scrvUSD pool | `0xc522A6606BBA746d7960404F22a3DB936B6F4F50` | EMA source; coins `[reUSD, scrvUSD]`; `ma_exp_time = 866`; spot cap `2e18` |
| FiRM `Oracle` | `0xaBe146CF570FD27ddD985895ce9B138a7110cce8` | Normalizes feeds and applies two-day-low pessimism; no timestamp rejection |
| `CurveLPPessimisticFeed` | `0xcfe284F74e323f8038a74EE62ed7a144A782F2F4` | `reusdsdola / USD`: `min(coin feeds) × LP get_virtual_price()` |
| `CurveLPYearnV2Feed` | `0x5Ba83ae12dfF394F76A793A2F6C3Fc58bd316580` | `yvCurve-reUSD-sDOLA-f / USD`: LP feed × Yearn free-funds conversion |
| FiRM yvLP market (`YVMKT`) | `0x1fD4985cdd57bDb1eD646B10B7952fCD58946916` | Collateral `yvLP`; debt asset DOLA; CF 8500; incentive 500; liquidation factor 10000; fee 0 |
| FiRM direct-LP market (`MKT`) | `0xf9287c29Cb888F4834B7D2757a833D509e7f9D9A` | Collateral `LP`; debt asset DOLA; same CF/incentive/factor/fee |
| `BorrowController` | `0x01ECA33e20a4c379Bd8A5361f896A7dd2bAE4ce8` | Staleness threshold `86,460s`; daily borrow limit `250,000 DOLA`; staleness checked only inside `borrowAllowed` |
| `Yearn V2` yvLP vault | `0x7c439Df9ADE8831180EA4D546c1E910D4Ba71a86` | `token = LP`; 1,059,674.44 yvLP; 1,381,243.73 LP total assets; withdraw works |
| Curve reUSD/sDOLA LP | `0x48d670D189B4b48757992D36897bCa6E3f889040` | LP token; 2,771,963.93 LP supply; balances `1,180,176.89 reUSD / 1,276,824.10 sDOLA` |
| `sDOLA` | `0xb45ad160634c528Cc3D2926d9807104FA3157305` | ERC-4626 DOLA savings receipt; 17.21M DOLA assets; redemption works |
| `reUSD` | `0x57aB1E0003F623289CD798B1824Be09a793e4Bec` | Feed target asset / manipulated pool coin 0 |
| `scrvUSD` | `0x0655977FEb2f289A4aB78af67BAB0d17aAb84367` | Pool coin 1; received by the manipulation swap |
| `DOLA` | `0x865377367054516e17014CcdED1e7d814EDC9ce4` | Debt and quote asset |
| RWG recovery role | `0xE3eD95e130ad9E15643f5A5f232a3daE980784cd` | `stopWindDown()` caller; can cancel an active wind-down |

### Live state at the pinned fork block

- `reUSD / USD` feed baseline: `0.992229265935908588`, `updatedAt = 1,798,336,619` (fresh); base `CRVUSD/USD = 0.99758124e18`.
- Curve EMA pool: `price_oracle(0) = 1.005393888537487578`; `last_price(0) = 1.005393419731103337`; `ma_exp_time = 866`; `A() = 200`; balances `2,089,062.96 reUSD / 817,581.81 scrvUSD`; pool supply `2.92085M LP`.
- Direct LP feed: `1.080239516063211795`; yvLP feed: `1.407849591078572105`.
- `YVMKT` borrower: debt `976,684.000 DOLA`; escrow `1,054,669.888140977230005675 yvLP`; baseline credit limit `1,262,094.085 DOLA`.
- `MKT`: total debt `1,138,286.173747 DOLA`; active escrow `1,296,526.798271 LP`; its four active borrower accounts fully account for `totalDebt`.
- `BorrowController`: `isPriceStale(YVMKT)` is `false` at baseline; `borrowPaused` is `false` on YVMKT at the fork block.
- `YVMKT` DOLA balance `1,513,316 DOLA`; `MKT` DOLA balance `1,351,713.83 DOLA`.

---

## 3. Valuation-surface worksheet

### 3.1 `reUSD / USD` feed

Deployed feed equation (`ChainlinkCurveWindDownFeed.latestRoundData`, `[EV-01]`):

- Before activation:

  `reUSD_USD = CRVUSD_USD × 1e18 / price_oracle(0)`

  `price_oracle(0)` is the Curve pool's rate-normalized state price, sampled as an exponential moving average with `ma_exp_time = 866s` and a hard per-spot cap of `2e18`.

- Trigger test (`canStartWindDown`):

  `windDownStartPrice == 0 && price_oracle(0) >= 1.9e18`

- Activation (`startWindDown`): permissionless; records `windDownStartPrice = current feed price`; records `windDownStartedAt`; transfers the feed's entire DOLA balance (`20 DOLA` at the fork) to the caller.

- After activation, for `elapsed < 86400s`:

  `price = 100 + (windDownStartPrice - 100) × (86400 - elapsed) / 86400`

  with zero timestamps; at or after `86400s`, the price is the raw terminal value `100`.

- `updatedAt` handling:
  - when `price_oracle(0) >= 1.9e18`, `latestRoundData()` forces `updatedAt = 0`;
  - when a wind-down is active, it returns `updatedAt = 0`;
  - the stale timestamp does **not** stop `Oracle.getPrice()` or `Market.liquidate()`.

### 3.2 Dependent LP and yvLP feeds

| Market / asset | Consumer and value moved | Recognized-value equation from code | Receipt/share conversion | Lowest-level source | Mutation path | Live baseline | Candidate cards |
|---|---|---|---|---|---|---|---|
| Direct LP market (`MKT`) | `Market.liquidate` seizes LP collateral and removes DOLA debt | `creditLimit = escrow.balance × oracle.getPrice(LP, 8500)/1e18 × 8500/10000`; liquidation uses `price = oracle.getPrice(LP, 8500)`; `reward = repaidDebt × 1e18 / price × 1.05` | None beyond Curve LP token | `CurveLPPessimisticFeed`: `min(reUSD feed, DOLA feed) × LP.get_virtual_price()/1e18`; then Oracle two-day-low formula (`[EV-02]`) | Swap moves spot atomically, but the 866s EMA needs a staged ~34-minute hold to cross the trigger | LP feed `1.080239516`; 4 active borrowers; debt `1,138,286.17 DOLA`; escrow `1,296,526.80 LP` | `S03`, `S08` |
| yvLP market (`YVMKT`) | `Market.liquidate` seizes yvLP collateral and removes DOLA debt | `creditLimit = escrow.balance × oracle.getPrice(yvLP, 8500)/1e18 × 8500/10000`; `price = oracle.getPrice(yvLP, 8500)`; `reward = repaidDebt × 1e18 / price × 1.05` | `CurveLPYearnV2Feed`: `LP_USD × YearnVaultV2Helper.collateralToAsset(yvLP, 1e18)/1e18`, where conversion uses `(totalAssets - releasedLockedProfit)/totalSupply` (`[EV-03]`) | Same reUSD feed → LP feed → yvLP conversion | Same pool manipulation; Yearn conversion is time-dependent, so exit amount changes slightly with block time | yvLP feed `1.407849591`; borrower debt `976,684 DOLA`; escrow `1,054,669.888 yvLP`; baseline credit `1,262,094.085 DOLA` | `S03`, `S05`, `S08` |
| Borrow power (both markets) | `Market.borrow` / `getCreditLimit` | Same credit-limit equation; `borrowAllowed` calls `BorrowController.isPriceStale` | Same | Same oracle | Attacker can lower price, but borrow is blocked when `updatedAt = 0`; borrowing is not the extraction path | At trigger, `isPriceStale = true`; borrow path blocked | `S05`, `S08` |

### 3.3 Exact Oracle behavior

Deployed `Oracle.getPrice` (`[EV-04]`) returns the normalized feed price unless the two-day-low damper would lower it:

- `normalizedPrice = feed.latestRoundData().answer` scaled by feed/token decimals.
- Calls update `dailyLows[token][day]` whenever the current `normalizedPrice` is below the recorded low; the first observation initializes it.
- If `normalizedPrice × collateralFactorBps / 10000 > twoDayLow`, the returned price is capped at `twoDayLow × 10000 / collateralFactorBps`.
- Otherwise, the current `normalizedPrice` is returned.

Consequences:

1. The damper is **asymmetric**. It protects against a sudden *upward* price spike increasing borrowing power, but a **downward** manipulation immediately becomes the new low and passes through to `getPrice`.
2. `BorrowController.isPriceStale` only checks `updatedAt` inside `borrowAllowed`. `Market.liquidate` calls `oracle.getPrice(...)` and never calls `isPriceStale` (`[EV-05]`, `[EV-06]`).
3. Therefore the same `updatedAt = 0` condition that locks borrowing does not lock liquidation; it only removes the competitor path that relies on fresh-price borrowing.

### 3.4 Market liquidate path

Deployed `Market.liquidate` (`[EV-06]`):

1. `require(repaidDebt <= debt * liquidationFactorBps / 10000)` — factor `10000` (100%).
2. `require(getCreditLimitInternal(user) < debt)` — credit limit now uses the depressed oracle price.
3. `price = oracle.getPrice(collateral, collateralFactorBps)`.
4. `liquidatorReward = repaidDebt * 1e18 / price * (10000 + liquidationIncentiveBps) / 10000`; incentive `500` (5%).
5. Pulls `repaidDebt` DOLA from the liquidator; pays `liquidatorReward` collateral from the borrower's escrow; optional liquidation fee is zero (`liquidationFeeBps = 0`).

No freshness check, no price-deviation check, and no wind-down pause guard exist in `liquidate`.

---

## 4. Manipulation design and atomicity assessment

### 4.1 Curve spot push

The target Curve pool uses `price_oracle(0)` with `ma_exp_time = 866` and updates `last_price(0)` to `min(spot_price, 2e18)` on swaps (`[EV-07]`). The `2e18` cap is important: it limits the maximum EMA value to `2.0`, but that is still enough to halve the feed.

Local fork probe (`[EV-08]`):

| Action at same timestamp | `last_price(0)` | `ema_price(0)` | `price_oracle(0)` |
|---|---:|---:|---:|
| Baseline | `1.0053934197` | `1.0055698897` | `1.0053938885` |
| After 1 × 100k reUSD swap | `1.0072288721` | `1.0053938885` | `1.0053938885` |
| After 5 × 100k | `1.0303482511` | `1.0053938885` | `1.0053938885` |
| After 9 × 100k | `1.8528994357` | `1.0053938885` | `1.0053938885` |
| After 10 × 100k | **`2.0000000000`** | `1.0053938885` | `1.0053938885` |

At the same block timestamp, `price_oracle(0)` does not move because the EMA view has no elapsed time from the stored `ma_last_time`; the first swap simply updates `last_price` and `ma_last_time`. **No same-transaction flash-loan sequence can trigger `startWindDown()`.**

### 4.2 Staged EMA climb

After the reUSD swap pushes `last_price(0) = 2e18`, the view EMA follows approximately:

`EMA(Δt) = 2e18 - (2e18 - EMA_0) × exp(-Δt / 866)`

with `EMA_0 ≈ 1.0053938885e18`. Solving `EMA = 1.9e18` gives about `1,990s`; the local fork's 60-second stepping finds the first trigger at `2,040s` (`34 minutes`). During this interval the attacker holds the `scrvUSD` received from the swap. No protocol keeper is required: `canStartWindDown()` is public and the attacker can call `startWindDown()` itself.

### 4.3 Trigger transaction (atomic execution phase)

At the first block where `price_oracle(0) >= 1.9e18`:

1. Call `startWindDown()` on the feed. This is permissionless; it locks `startPrice = 0.5234777138e18` and transfers `20 DOLA` to the caller.
2. Swap all `scrvUSD` back to `reUSD`. Because the feed has locked its start price, the unwind cannot undo the low valuation observed by the market. The round-trip swap cost is `625.755 reUSD` for the 925k case (`711.160 reUSD` for the 1M case).
3. Call `YVMKT.liquidate(borrower, maxRepay)` using the locked low oracle price. At the pinned fork, the call succeeds and seizes `1,053,615.2183 yvLP`.
4. Unwrap the yvLP through Yearn, remove the LP pro-rata from the reUSD/sDOLA Curve pool, and redeem sDOLA for DOLA. All steps execute against live forked contracts.

RWG can call `stopWindDown()` to cancel an active wind-down, but **not** after the trigger transaction has already liquidated and exited in the same block. Waiting `+1h` or `+13h` after activation increases the theoretical extraction (`1h` and `13h` cases below), but also gives RWG and competing liquidators time to react. The reliable path is immediate activation + unwind + liquidation + exit.

### 4.4 Flash-loan verdict

- **Same-transaction atomic flash loan:** **blocked** by the 34-minute EMA climb. A single-block flash loan cannot create the required `price_oracle(0) >= 1.9e18` state.
- **Staged/long-lived capital:** required for the ~925k reUSD swap leg. The attacker must hold the scrvUSD/reUSD position across roughly 34 minutes.
- **Trigger transaction:** the DOLA repayment leg (`~745k DOLA`) is recovered from sDOLA redemption in the same transaction; it can be pre-funded or, in production, potentially supplied by same-block DOLA liquidity if available. DOLA flash availability at size was not proven in this pass and is not relied upon for the local proof.
- **Local proof funding:** the fork harness uses `deal` to give the test actor `40,000,000 reUSD` and `3,000,000 DOLA` as labeled test scaffolding; the attack path itself uses only the `925k reUSD` swap and the `~745k DOLA` liquidation transfer, leaving the larger balances as unused test inventory. No protocol pool/oracle state is forged. The swap, EMA accrual, activation, unwind, liquidation, Yearn withdrawal, Curve removal, and sDOLA redemption all execute against live fork state. Sourcing `925k reUSD` across blocks at real scale is a capital-cost question, not a code guard.

---

## 5. Fork proof and results

Fork block: **`26,724,810`** (Ethereum mainnet state; local fork only). Compiler: `solc 0.8.20`, Foundry with `--via-ir`.

### 5.1 Baseline and trigger proof (`[EV-08]`)

Local suite `L1Current` — **4/4 tests pass**:

- Baseline:
  - feed price `0.992229265935908588`
  - `price_oracle(0)` `1.005393888537487578`
  - yvLP baseline mark `1.407849591078572105`
  - borrower debt `976,684 DOLA`, escrow `1,054,669.888140977230005675 yvLP`
  - baseline credit limit `1,262,094.085130834450275880 DOLA` — healthy
- After push to `last_price(0) = 2e18`:
  - same-block `price_oracle(0)` stays `1.005393888537487578`
  - `canStartWindDown = false`
- After `2,040s`:
  - `EMA = 1.905680439901614478e18`
  - pre-activation feed price `0.523477713845613395e18`
  - pre-activation `updatedAt = 0`
  - credit limit falls to `665,856.281261161833568379 DOLA`
  - borrower is liquidatable (`creditLimit < debt`)
  - `BorrowController.isPriceStale(YVMKT) = true`
- Activation:
  - `startPrice = 0.523477713845613395e18`
  - caller receives `20 DOLA`
- Dislocation and round-trip unwind (1,000,000 reUSD case):
  - pushing `1,000,000 reUSD` returns `780,633.800851461576688806 scrvUSD`
  - swapping back at the trigger leaves a round-trip net cost of **`711.159607337671169382 reUSD`**
- Liquidation at activation (`0h` decay):
  - oracle price used by liquidation **`0.742754050062319691e18`**
  - repaid **`745,311.400537703833876538 DOLA`**
  - seized **`1,053,615.218252836252775667 yvLP`**
  - value at undisturbed baseline oracle price `1,483,331.754171416018618355`
  - oracle-mark liquidation gain before manipulation cost `738,020.353633712184741817`
  - oracle-mark net after `711.1596 reUSD` manipulation cost `737,309.194026374513572435`
  - residual debt `231,372.599462296166123462 DOLA`

### 5.2 End-to-end path with real exits (`[EV-09]`)

`FullPath` uses the smaller-but-sufficient `925,000 reUSD` push and executes the full sequence at the trigger:

- Baseline reUSD feed price: `0.992229265935908588`
- Baseline yvLP mark: `1.407849591078572105`
- reUSD swapped: `925,000` → `757,626.004909598656778271 scrvUSD`
- `last_price(0)` after push: `2.0e18`
- Wait to trigger: **`2,040s`**
- EMA at trigger: `1.905680439901614478e18`
- `startPrice`: `0.523477713845613395e18`
- Activation reward: `20 DOLA`
- Net manipulation cost: `625.754971254000481390 reUSD`
- Oracle price used in liquidation: `0.742754050062319691e18`
- DOLA repaid: `745,311.400537703833876538`
- yvLP seized: `1,053,615.218252836252775667`
- Residual borrower debt: `231,372.599462296166123462 DOLA`
- Yearn withdrawal: `1,373,156.066694537408494895 LP` (at the post-climb timestamp)
- Curve LP removal: `584,627.758741880439990602 reUSD` + `632,504.176253985521670605 sDOLA`
- sDOLA redemption: `910,515.250690217691381916 DOLA`
- Final reUSD delta: **`+584,002.003770626439509212`** (LP exit minus manipulation cost)
- Final DOLA delta: **`+165,223.850152513857505378`** (sDOLA redemption + 20 reward − repayment)
- Marked at the baseline reUSD feed price: **`744,687.729658942248907308` DOLA-equivalent net profit** (pre-gas)

Standalone exit verification at the fork block (`ExitLiquidity`, `[EV-10]`) uses the exact seized amount and starts from fork state without the prior warps:

- `1,053,615.218252836252775667 yvLP` → `1,373,150.798609200936745356 LP`
- remove liquidity → `584,625.515829368291020212 reUSD` + `632,501.749664570815325807 sDOLA`
- sDOLA redeem → `910,508.522574848159185390 DOLA`
- nominal exit value `1,495,134.038404216450205602` (before marking reUSD at `$0.992229` and before repayment/cost)
- marked exit value `1,490,591.07`; net after the 925k swap cost, liquidation repayment, and activation reward `≈744,679` DOLA-equivalent (pre-gas)

### 5.3 Break-even and size sensitivity (`[EV-11]`)

`Sensitivity2` sweeps swap size at the same fork block. Values below are oracle-mark net profits (not the actual LP exit mark used in `FullPath`), which makes them conservative relative to the executed exit.

| reUSD push | `last_price(0)` after push | Wait to trigger | Manipulation net cost | Oracle-mark net profit | Result |
|---:|---:|---:|---:|---:|---|
| `900,000` | `1.852899` | — | — | — | below trigger; no wind-down |
| `904,000` | `1.899057` | — | — | — | just below trigger; no wind-down |
| `904,500` | `1.905063` | `4,500s` | `602.642 reUSD` | `735,216.14` | triggers; profitable |
| `905,000` | `1.911110` | `3,840s` | `603.971 reUSD` | `735,327.26` | triggers; profitable |
| `910,000` | `1.973888` | `2,280s` | `610.772 reUSD` | `736,859.13` | triggers; profitable |
| `925,000` | `2.000000` | `2,040s` | `625.755 reUSD` | `737,394.60` | cap reached; efficient |
| `1,000,000` | `2.000000` | `2,040s` | `711.160 reUSD` | `737,309.19` | cap reached; slightly higher cost |
| `1,500,000` | `2.000000` | `2,040s` | `1,165.053 reUSD` | `736,855.30` | cap reached; higher cost, no extra price move |

The executed `925k` `FullPath` exit marks at `744,687.73` DOLA-equivalent, versus `737,394.60` on the conservative oracle-mark basis above.

Key thresholds:

- **Minimum trigger tested:** `904,500 reUSD` (with a long `4,500s` climb); `904,000 reUSD` leaves the spot price just below the `1.9e18` trigger.
- **Efficient size:** around `925,000 reUSD`, where the spot price reaches the `2e18` cap and the earliest trigger is `2,040s`.
- **Break-even:** not close. Manipulation cost is sub-`1,200 reUSD` across the tested range, while the liquidation margin is above `735,000` on the conservative oracle mark. Increasing swap size beyond the cap only increases cost.

### 5.4 Post-activation decay sensitivity (`[EV-08]`)

The executed path at activation is the reliable case. If no one stops the wind-down and the attacker waits, the linear decay lowers the oracle price further and increases nominal extraction, but exposes the attacker to RWG cancellation and competing liquidations:

| Liquidation timing | Feed price | Oracle liquidation price | DOLA repaid | Residual debt | Oracle-mark net profit incl. `711.16 reUSD` cost |
|---|---:|---:|---:|---:|---:|
| At activation (`0h`) | `0.5234777e18` | `0.7427541e18` | `745,311.40` | `231,372.60` | `737,309.19` |
| `+1h` | `0.5016661e18` | `0.7118135e18` | `714,264.32` | `262,419.68` | `768,356.28` |
| `+13h` | `0.2399273e18` | `0.3404758e18` | `341,648.07` | `635,035.93` | `1,140,972.53` |

These decay cases are not relied on for the recommendation; immediate trigger-block execution is the robust path.

### 5.5 Direct LP market projection (`[EV-12]`)

At the same trigger, the direct LP market has identical collateral valuation exposure:

- baseline LP price `1.080239516063211795`
- trigger LP price `0.569911162719041147` (`newBorrowingPower = 0.4844`; no upward/low ceiling interference)
- total debt `1,138,286.173747 DOLA`
- active escrow `1,296,526.798271 LP`
- computed maximum repay: `703,015.419052 DOLA`
- computed seized LP: `1,295,230.271473 LP`
- baseline exit value of seized LP: `1,399,158.921646` (using the baseline LP mark)
- computed extraction before manipulation cost: `696,143.502595`
- computed residual debt: `435,270.754696`

Execution caveat: calling `MKT.liquidate()` on the local fork reverts inside the borrower escrow → StakeDAO `RewardVault.withdraw` → `CurveStrategy.withdraw` with `NotActivated`. This reverts even for small withdrawals on a plain fork and is a third-party local-fork execution artifact; an identical `eth_call` at the same block succeeds, and the Yearn-escrow yvLP market executes cleanly on the same fork. The direct-LP figures above are therefore **computed from live on-chain balances and the Market's own formulas**, not executed, and are **not included** in the proven `744,687.73` total. In production, the shared feed and Oracle mean the direct-LP market is an additional same-valuation consumer that should be reviewed with the yvLP finding.

---

## 6. Liquidity and venue inventory

| Venue / asset | Live state at fork block | Use and feasibility |
|---|---|---|
| Curve reUSD/scrvUSD EMA pool `0xc522...` | TVL about `$2.99M`; balances `2,089,062.96 reUSD / 817,581.81 scrvUSD`; supply `2,920,850.91`; `ma_exp_time = 866`; spot cap `2e18` | Manipulation venue; `925k` reUSD reaches the cap; reverse swap recovers most capital; net cost `625.75 reUSD` |
| Curve reUSD/sDOLA LP pool `0x48d670...` | TVL about `$2.99M`; balances `1,180,176.89 reUSD / 1,276,824.10 sDOLA`; supply `2,771,963.93 LP`; virtual price `1.08869951` | Exit venue; removing `1,373,150.80 LP` (`~49.5%` of supply) returns pro-rata assets without an AMM swap |
| Yearn yvLP vault `0x7c439D...` | `1,059,674.44 yvLP` supply; `1,381,243.73 LP` total assets; `pricePerShare = 1.3032754`; locked profit `224.40 LP`; withdraw works | Converts `1,053,615.22 yvLP` into `1,373,150.80 LP`; share conversion uses free funds and is not donation-locked in the tested path |
| `sDOLA` `0xb45ad...` | `totalAssets = 17,211,480.15 DOLA`; `totalSupply = 11,956,276.12 sDOLA`; `convertToAssets(1e18) = 1.43953518` | Redeems `632,501.75 sDOLA` into `910,508.52 DOLA`; balances are held via the savings venue and redemption works |
| `sreUSD` vault | `totalAssets ≈ 20.88M reUSD`; `totalSupply ≈ 20.12M`; `convertToAssets(1e18) ≈ 1.03809`; holds about `20.884M reUSD` | Inventory venue for reUSD; no same-block flash facility relied upon in this proof |
| Other reUSD Curve pools | `REUSD-SFRXUSD ≈ $1.77M`; `REUSD-FXUSD ≈ $0.48M`; `REUSD-SUSDE ≈ $2.26M` but a different token (not the target `reUSD` address) | Not interchangeable with the target feed input; do not count as manipulation or exit venues for this path |
| DOLA cash in markets | `YVMKT` `1,513,316 DOLA`; `MKT` `1,351,713.83 DOLA` | Market cash depth; liquidation requires liquidator DOLA transfer, not borrowing market cash |
| RWG / recovery role | `RWG = 0xE3eD95...`; `stopWindDown()` is RWG-only | Can reset an active wind-down before the attacker executes; immediate trigger-block execution is required |

Liquidity conclusion:

- The manipulation pool is deep enough to accept the required reUSD swap without an external flash source, but the attacker must still supply the reUSD capital.
- Exit is not dependent on a single AMM pair: Yearn withdrawal → Curve proportional removal → sDOLA redemption is verified against live state.
- The execution transaction needs ~`745k DOLA` upstream; the same transaction's sDOLA redemption returns ~`910k DOLA`, so the DOLA leg is internally repaid if prefunded or supplied by a same-block lender. A same-block DOLA flash venue at that exact size was not verified and is not assumed.

---

## 7. Residual risk, blockers, and limitations

1. **No same-block atomic flash loan.** The `1.9e18` EMA cannot be reached at a constant timestamp; `ma_exp_time = 866` and the `2e18` spot cap mathematically require a multi-block hold (`~2,040s` at the cap). This is a genuine staged attack, not a single-transaction flash-loan exploit.
2. **Staged capital.** The local harness deals initial reUSD and DOLA balances. It proves the live protocol path and economics, not the attacker's external cost of holding `~925k reUSD` for 34 minutes. Sourcing that capital is the remaining operational hurdle.
3. **RWG rescue.** `stopWindDown()` is explicitly designed as an RWG recovery path. If the attacker activates and does not execute liquidation in the same block/transaction, RWG can cancel the wind-down and the low-price window closes. The recommended path executes activation, unwind, liquidation, and exit together.
4. **Competition / block ordering.** Once the EMA is public, any keeper or liquidator can trigger the same liquidation; the attacker's edge requires winning the trigger block and supplying the DOLA repayment. This affects capture, not the existence of the flawed valuation path.
5. **Direct-LP market execution artifact.** The `NotActivated` revert is a third-party fork artifact, not a protocol pause or permission check. The direct-LP projection is therefore not counted as executed proof; it is presented separately so the two market exposures are not conflated.
6. **Oracle pessimism is not a down-side guard.** The two-day-low logic can dampen high prices but returns the new low when the manipulated feed falls. It does not prevent this attack.
7. **No price floor / circuit breaker in the feed.** `startWindDown()` accepts any feed price at or above the `100` raw terminal floor; at the trigger the price is already roughly half the baseline. The feed's comments acknowledge permissionless activation and RWG recovery; the vulnerability is not an unintended access-control bug, but the economic combination of a manipulable pool EMA, a permissionless wind-down switch, and a liquidation consumer that ignores the stale timestamp.
8. **Profit is pre-gas.** The local-fork profit figures exclude mainnet gas. The path is roughly ten chunks plus the trigger/exit calls, so gas is small relative to the `>735k` DOLA liquidation margin but is not part of the reported net amount.

---

## 8. Fix direction

1. **Stop using a single Curve EMA as the sole collateral price.** For reUSD and the reUSD/sDOLA LP, use an independent price source or a multi-venue, liquidity-weighted price with sanity bounds; do not derive a lending price by inverting one pool's `price_oracle(0)`.
2. **Make downward manipulation expensive or slow.** Options include substantially longer EMA windows than `ma_exp_time = 866`, a sustained-trigger requirement (EMA above threshold for a minimum time across multiple blocks), a multi-pool median, and an explicit governance/guardian review before a wind-down price is allowed to drive liquidations.
3. **Enforce freshness/down-time semantics everywhere.** `Market.liquidate` (and every other value-consuming path) should check the feed timestamp/staleness or explicitly pause liquidations while `updatedAt = 0`; alternatively, the feed should not serve a liquidation-usable price when it flags itself stale.
4. **Add a price-deviation circuit breaker / lower bound.** A transition from `$0.99` to `$0.52` from an `866s` pool EMA should require additional validation before being used for collateral seizure. A minimum price floor or an independent DOLA/USD sanity check would limit the damage.
5. **Do not let a permissionless trigger combine with immediate liquidation.** If the wind-down mechanism must remain permissionless, separate activation from the lower price's use in liquidations with a timelock/challenge window, or restrict activation to a guardian/keeper with a delay.
6. **Protect the LP/Yearn conversion layer.** Even with a corrected reUSD feed, the `CurveLPPessimisticFeed` and `CurveLPYearnV2Feed` chain should use the same hardened price source and cap/guard `get_virtual_price`-based valuation changes. The Yearn free-funds conversion is not the root cause here, but it amplifies the collateral price move.
7. **Monitor and cap exposure.** The `BorrowController` daily limit and staleness guard do not protect the liquidation sink; add market-level pause/debt-cap controls that respond to oracle anomalies, and consider position-level liquidation caps during abnormal feed states.

---

## 9. Evidence key and conclusion

| Evidence | Local evidence used in this report |
|---|---|
| `[EV-01]` | Deployed `ChainlinkCurveWindDownFeed`: `latestRoundData`, `canStartWindDown`, `startWindDown`, `stopWindDown`, constants and timestamp behavior |
| `[EV-02]` | Deployed `CurveLPPessimisticFeed`: minimum of coin feeds multiplied by Curve `get_virtual_price()` |
| `[EV-03]` | Deployed `CurveLPYearnV2Feed` and `YearnVaultV2Helper`: LP feed multiplied by Yearn free-funds share conversion |
| `[EV-04]` | Deployed `Oracle`: normalized feed price, `dailyLows`, two-day-low formula, `getPrice`/`viewPrice` behavior |
| `[EV-05]` | Deployed `BorrowController`: `borrowAllowed`, `isPriceStale`, configured thresholds and limits |
| `[EV-06]` | Deployed `Market`: `getCreditLimitInternal`, `liquidate`, collateral factors, liquidation factor and incentive |
| `[EV-07]` | Pinned fork-block live state and Curve StableSwap source: `price_oracle`, `upkeep_oracles`, `_get_p`, `last_price`, `ma_exp_time`, balances, supplies, feeds, markets |
| `[EV-08]` | Local fork `L1Current` suite (4/4 pass): baseline, same-timestamp swap probe, EMA trigger, activation, immediate/+1h/+13h liquidation |
| `[EV-09]` | Local fork `FullPath` test: 925k staged path through real exits, final deltas and marked profit |
| `[EV-10]` | Local fork `ExitLiquidity` test: yvLP → Yearn withdrawal → LP removal → sDOLA redemption |
| `[EV-11]` | Local fork `Sensitivity2` test: swap-size sweep, trigger timing, costs and oracle-mark profit |
| `[EV-12]` | Local fork `MktComputed` test: direct-LP borrower accounting, computed trigger exposure, and third-party `NotActivated` revert observation |
| `[EV-13]` | DefiLlama protocol, hack-pattern, and yield datasets used for the scouting funnel |

Historical incident provenance is intentionally excluded from this operational report.

**Conclusion:** Inverse Finance FiRM is a high-confidence spot/DEX-reserve manipulation candidate. The reUSD `ChainlinkCurveWindDownFeed` can be pushed across its `1.9e18` EMA trigger by a `~904.5k-925k reUSD` staged swap, locking a `~47%` lower `reUSD/USD` price. Both FiRM reUSD markets inherit that price through the LP and yvLP feed chain, and `Market.liquidate` accepts the stale price without the `BorrowController` staleness guard. On the pinned local fork, the yvLP market path executes end-to-end and returns approximately **`744.7k` DOLA-equivalent net profit** after swap cost and liquidation repayment. The direct-LP path has comparable computed economics but remains unexecuted locally because of a third-party fork artifact. The main blocker to an atomic flash-loan version is the 34-minute EMA climb; the main execution risk is RWG's ability to stop a wind-down after activation.
