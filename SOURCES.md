# SOURCES — Provenance and Evidence-ID Catalog

> **Provenance-only file.** This document intentionally contains incident names, dates, loss
> amounts, repository paths, and source mappings. Do **not** copy these identifiers into
> operational audit notes, findings, or cards. Operational guidance in
> [`AGENTS.md`](AGENTS.md), [`BOUNDARIES.md`](BOUNDARIES.md), [`CHECKLIST.md`](CHECKLIST.md),
> [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md), and [`patterns/`](patterns/README.md) refers to
> evidence only as `EV-01`–`EV-10` plus the round-2 live-screening IDs `EV-14`–`EV-20`.
> (`EV-11`–`EV-13` are local IDs in the prior round report and are intentionally not repeated
> here.)

---

## 1. Dataset snapshot

**Source:** DefiLlama `/hacks` dataset (the JSON snapshot stored locally for this analysis as
`/tmp/opencode/hacks.json`). **Snapshot date:** 2026-12-26.

**Shape:** top-level JSON array of **1,449** incident records. Fields used: `name`, `date` (Unix
seconds, UTC), `amount` (USD), `classification`, `technique`, `targetType`, `chain`, `url`,
`source`, `defillamaId` (string IDs in the source data).

### Filter counts (snapshot)

| Filter | Records | USD amount |
|---|---:|---:|
| All incidents | 1,449 | — |
| `classification == "Oracle Manipulation"` | 168 | $900,426,440.45 |
| `technique == "Spot Price Manipulation"` | 139 | $840,442,340.45 |
| Spot-labelled **and** `targetType == "DeFi Protocol"` | 114 | $826,577,364.45 |

All 139 `Spot Price Manipulation` records also carry `classification == "Oracle Manipulation"`.

**Spot-labelled target types:**

| `targetType` | Records | USD amount |
|---|---:|---:|
| DeFi Protocol | 114 | $826,577,364.45 |
| Token | 21 | $6,937,476.00 |
| Liquidity Pool | 2 | $1,600,500.00 |
| NFTfi | 1 | $5,000,000.00 |
| Other | 1 | $327,000.00 |

**Important terminology:** in this dataset, spot manipulation is identified by
`technique == "Spot Price Manipulation"`, not by `classification` (which is
`"Oracle Manipulation"` for all 139 spot-labelled entries).

---

## 2. Selection and evidence-ID method

The playbook is grounded in source-verified protocols selected from the 139 spot-labelled
DefiLlama records, prioritizing DeFi Protocol targets and mechanisms with a value-moving consumer.

Screening rules:

1. Start from the 139 `Spot Price Manipulation` records.
2. Prefer `targetType == "DeFi Protocol"` (114 records / $826,577,364.45).
3. Require accessible, verifiable protocol source code or a verified deployed-source artifact and
   a traceable value-moving consumer/valuation path.
4. Exclude records whose DefiLlama classification is non-spot/protocol logic when the source
   evidence does not establish a spot/DEX-reserve valuation path.
5. Exclude protocols where the official repository lacks the deployed vulnerable oracle or
   implementation, or where only a reproduction flow is available without the underlying source.
6. Exclude mislabeled/non-target reproduction artifacts.

**Result:** **10 evidence IDs (`EV-01`–`EV-10`)**, representing **10 source-verified protocol
incident groups** and **12 individual DefiLlama records** (EV-05 and EV-10 each have two records).
That is **10/139 = 7.2%** of spot-labelled records (or 12/139 = 8.6% when counting individual
rows). The cards (`S01`–`S08`) are derived from this verified set, not from the full 139-record
population.

**Pinned repositories were cloned into `/tmp/opencode/src/`; reproduction artifacts reviewed were
in `/tmp/opencode/dhl_tests/` and the isolated `evm-hack-registry` projects. Reproduction artifacts
were used only to cross-check attack ordering; operational files do not quote them.**

---

## 3. Included evidence-ID catalog

### 3.1 DefiLlama record summary

All included records have `classification = Oracle Manipulation`,
`technique = Spot Price Manipulation`, and `targetType = DeFi Protocol`.

| EV | DefiLlama name | Date (UTC) | Chain | Amount (USD) | DefiLlama ID | Cards |
|---|---|---|---|---:|---|---|
| `EV-01` | Harvest Finance | 2020-10-26 | Ethereum | $24,000,000 | `"112"` | S03, S05, S08 |
| `EV-02` | Warp Protocol | 2020-12-18 | Ethereum | $7,800,000 | `"601"` | S01, S02, S07, S08 |
| `EV-03` | Bunny | 2021-05-19 | BSC | $45,000,000 | `"254"` | S01, S02, S07, S08 |
| `EV-04` | Indexed Finance | 2021-10-14 | Ethereum | $16,000,000 | `"188"` | S06, S08 |
| `EV-05` | Inverse Finance Frontier | 2022-04-02 | Ethereum | $15,600,000 | `"338"` | S01, S02, S03, S07, S08 |
| `EV-05` | Inverse Finance Frontier | 2022-06-16 | Ethereum | $5,800,000 | `"338"` | same evidence group |
| `EV-06` | 0vix | 2023-04-28 | Polygon | $2,000,000 | `"1614"` | S05, S08 |
| `EV-07` | Zunami Protocol | 2023-08-13 | Ethereum | $2,100,000 | `"1201"` | S01, S03, S05, S07, S08 |
| `EV-08` | Lodestar V0 | 2022-12-10 | Arbitrum | $6,900,000 | `"2339"` | S05, S08 (S01 boundary) |
| `EV-09` | Gamma | 2024-01-04 | Arbitrum | $4,500,000 | `"355"` | S04, S08 |
| `EV-10` | UwU Lend | 2024-06-10 | Ethereum | $20,000,000 | `"2111"` | S01 (boundary), S02, S03, S05, S08 |
| `EV-10` | UwU Lend | 2024-06-13 | Ethereum | $3,700,000 | `"2111"` | same evidence group |

### 3.2 Pinned repositories and verified source mappings

#### EV-01 — Harvest Finance

- **Repository:** `https://github.com/harvest-finance/harvest.git`
- **Pinned commit:** `14420a4444c6aaa7bf0d2303a5888feb812a0521`
- **Source files / functions verified:**
  - `contracts/Vault.sol`: `underlyingBalanceWithInvestment()` combines vault idle balance with
    strategy invested balance; `getPricePerFullShare()` derives share price from that value and
    share supply; `deposit()`/`depositFor()`/`withdraw()`/`withdrawAll()` are the share
    mint/redeem consumers.
  - `contracts/strategies/curve/CRVStrategy3Pool.sol`: `investedUnderlyingBalance()` returns
    gauge balance plus idle underlying.
  - `contracts/strategies/curve/PriceConvertor.sol`: `yCrvToUnderlying()` calls
    `calc_withdraw_one_coin` on the StableSwap zap.
  - `contracts/strategies/curve/CRVStrategyStable.sol`: `depositArbCheck()` compares the current
    `yCrv` quote against `curvePriceCheckpoint` with `arbTolerance = 3`; checkpoint/update paths
    are in the same file and derived strategies.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/HarvestFinance_exp.sol` (ordering
  cross-check only).
- **Cards:** `S03`, `S05`, `S08`.
- **Caveats:** repository HEAD includes an arbitration-tolerance/checkpoint check; verify whether
  the deployed vault/strategy at the incident fork contained that check and its exact parameters.
  Do not assume repository HEAD equals the exploited bytecode.

#### EV-02 — Warp Protocol

- **Repository:** `https://github.com/warpfinance/Warp-Contracts.git`
- **Pinned commit:** `05b553b8cf692e382e83d9ae31f5db8d6c4050bb`
- **Source files / functions verified:**
  - `contracts/UniswapLPOracleFactory.sol`: oracle instance creation and LP-token/oracle tracking
    (`LPAssetTracker`, `instanceTracker`).
  - `contracts/UniswapLPOracleInstance.sol`: factory pair lookup, nonzero-reserve require,
    cumulative-price seeding, `PERIOD = 1 hours`, `update()`, `consult()`, `viewPrice()`; LP
    value combines external token prices with live pair reserves and LP supply.
  - `contracts/WarpControl.sol`: `getPriceOfCollateral()`/`viewPriceOfCollateral()` and
    `borrowSC()` paths read `Oracle.getUnderlyingPrice(lpToken/asset)` for collateral/borrow
    limits.
  - `contracts/WarpVaultLP.sol` and `contracts/WarpVaultSC.sol`: collateral/borrow vault flows
    consuming the same oracle price paths (`withdrawCollateral`, borrow-balance functions, etc.).
- **Reproduction artifact reviewed:** source-only; no isolated reproduction in the DHL test set.
- **Cards:** `S01`, `S02`, `S07`, `S08`.
- **Caveats:** the oracle instance seeds its cumulative baseline on first use and uses a fixed
  one-hour window; deployed factory registration, pair token mapping, and instance configuration
  must be verified on the fork. Repository HEAD is not a per-incident fork snapshot.

#### EV-03 — Bunny

- **Repository:** `https://github.com/PancakeBunny-finance/Bunny.git`
- **Pinned commit:** `0e3aeaecbc8493668abb4801af0f3c3ad3b9a829`
- **Source files / functions verified:**
  - `contracts/dashboard/calculator/PriceCalculatorBSC.sol`: `valueOfAsset()`,
    `unsafeValueOfAsset()`, `_getPairPrice()`, `priceOfBNB()`, `priceOfBunny()`. Includes:
    symbol-hash `Cake-LP` branch; `pairTokens` defaults to WBNB; `factory.getPair`; a
    `balanceOf(pair) == 0` guard; reserve-ratio asset valuation; and the `sqrtK` geometric LP
    formula.
  - `contracts/bunny/BunnyMinterV2.sol`: `amountBunnyToMint()` uses
    `priceOfBNB()/priceOfBunny()`; `amountBunnyToMintForBunnyBNB()`; `mintForV2()` values
    `_performanceFee` via `valueOfAsset(asset, _performanceFee)`.
  - Consumers across vault/pot/dashboard contracts call the price calculator (as verified in
    repository call sites).
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/PancakeBunny_exp.sol`.
- **Cards:** `S01`, `S02`, `S07`, `S08`.
- **Caveats:** the exact deployed BUNNY price-feed/calculator configuration remains unverified in
  source; do not claim direct pair-reserve BUNNY pricing without a fork check. The hardcoded
  symbol-hash LP branch and default wrapped-native quote token branch are source-verified.

#### EV-04 — Indexed Finance

- **Repository:** `https://github.com/Indexed-finance/indexed-core.git`
- **Pinned commits:**
  - fixed HEAD: `b4aad96493041e15cd74c792d36bf957b3013ddb` (`Merge pull request #70 from
    indexed-finance/remove-vuln`)
  - vulnerable commit: `b27ae27bf9a6d6473d084881471f652ec70e4a0c`
- **Source files / functions verified:**
  - Vulnerable `contracts/MarketCapSqrtController.sol`:
    - `_estimatePoolValue()` returns `uint144`, calls `pool.extrapolatePoolValueFromToken()`,
      then applies a short-TWAP conversion (`computeAverageEthForTokens()`).
    - `updateMinimumBalance(pool, tokenAddress)` is permissionless, requires `!record.ready`,
      computes pool value, and sets `minimumBalance = computeAverageTokensForEth(poolValue) / 100`.
    - `setMinimumBalance(token, minimumBalance)` is controller-only with no lock/delay in the
      vulnerable version.
  - Vulnerable `contracts/balancer/IndexPool.sol`:
    - `extrapolatePoolValueFromToken()` selects the first token with `ready && desiredDenorm > 0`
      and returns `bmul(record.balance, bdiv(_totalWeight, record.denorm))`.
    - `gulp(token)` for an unready token sets `ready`, computes
      `newDenorm = MIN_WEIGHT + MIN_WEIGHT * (additionalBalance / minimumBalance)` with no cap,
      and stores actual `token.balanceOf(pool)`.
    - `_updateInputToken()` uses the same uncapped weight transition.
    - Single-sided join / proportional exit paths (`joinswapExternAmountIn`, `joinswapPoolAmountOut`,
      `exitswapPoolAmountIn`, `exitswapExternAmountOut`, `exitPool`) use recorded balances and
      weights.
  - `contracts/balancer/BConst.sol` constants (fixed HEAD): `MIN_WEIGHT = BONE/4`,
    `MIN_BAL_UPDATE_DELAY = 6 hours`, `MAX_IN_RATIO = BONE/2`, `MAX_OUT_RATIO = BONE/3 + 1`,
    `EXIT_FEE = 5e15`.
  - Fixed HEAD changes:
    - `_estimatePoolValue()` returns `uint256` and sums TWAP values of each bound token's
      `IERC20(tokens[i]).balanceOf(pool)`.
    - `gulp()` and `_updateInputToken()` cap `newDenorm` at `2 * MIN_WEIGHT`.
    - `setMinimumBalance()` adds `_lock_` and `require(now - record.lastDenormUpdate >=
      MIN_BAL_UPDATE_DELAY)`, updating `lastDenormUpdate`.
    - `_bind()` initializes `lastDenormUpdate: uint40(now)` instead of `0`.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/IndexedFinance_exp.sol`.
- **Cards:** `S06`, `S08`.
- **Caveats:** exact vulnerable behavior was verified at commit `b27ae27...`; current HEAD is the
  hardened version. Deployed controller/pool bindings, token ordering, and `minimumBalance` state
  must be verified at the incident fork.

#### EV-05 — Inverse Finance Frontier

- **Repository:** `https://github.com/InverseFinance/anchor.git`
- **Pinned commit:** `9c3239cd1b8c5c9e7e480a29f371ce1d01f16f4d`
- **Source files / functions verified:**
  - `contracts/LpFeed.sol`: geometric reserve/supply LP price formula (`sqrt(r0*r1) * sqrt(p0*p1) *
    2 / LP supply` shape) using pair reserves and total supply.
  - `contracts/CurveFeed.sol`: `latestAnswer()` returns the Curve pool's
    `get_virtual_price()`.
  - `contracts/InvFeed.sol`: `latestAnswer()` calls
    `keep3rV2Feed.current(inv, 1e18, weth) * ethFeed.latestAnswer() / 10**ethFeed.decimals()`.
  - `contracts/Oracle.sol`: `getUnderlyingPrice()` resolves owner-configured feeds/fixed prices.
  - `contracts/Comptroller.sol` (and historical `ComptrollerG*` variants): borrow/LTV/liquidation
    consumers of oracle prices.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/InverseFinance_exp.sol`.
- **Cards:** `S01`, `S02`, `S03`, `S07`, `S08`.
- **Caveats:** two DefiLlama records share ID `"338"` and the same protocol/source family.
  The repository contains multiple feed variants and historical comptroller contracts; the exact
  asset-to-feed assignment, fixed prices, and deployed oracle configuration differ by incident and
  must be verified on the relevant fork.

#### EV-06 — 0vix

- **Primary verified-source/artifact repository:**
  `https://github.com/sanbir/evm-hack-registry.git`
  - pinned commit: `e048181652cc063a47d25e2222ea9da3d1b9cf5c`
  - path: `2023-04-0vix_exp/`
- **Official protocol repository:** `https://github.com/0Vix/0vix-contracts.git`
  - pinned commit: `59a6b2a7f94c3038c92fbc14ffee2c7c582e3af2`
- **Source files / functions verified:**
  - Official `oracles/vGHSTOracle.sol`: `latestRoundData()` staticcalls
    `convertVGHST(1 ether)` and multiplies the returned rate by the GHST feed answer (unpatched
    base; compare patch below).
  - Official `comptroller/Comptroller.sol`: borrow/LTV/liquidation price consumers.
  - Registry `2023-04-0vix_exp/sources/Unitroller_8849f1/contracts_PriceOracle.sol` and
    `contracts_ComptrollerStorage.sol`: verified deployed oracle/comptroller interface and
    liquidation-incentive storage.
  - Registry `2023-04-0vix_exp/patch/fix.diff` and
    `patch/src/contracts/oracles/vGHSTOracle.sol`: fixed oracle adds `_capRate(rate)` with
    `SNAPSHOT_RATIO = 1036711978692472868`,
    `SNAPSHOT_TIMESTAMP = 1679037442`, `MAX_YEARLY_GROWTH_BPS = 500`, capping the reported rate at
    the deployment snapshot plus a yearly maximum growth bound.
- **Reproduction artifact reviewed:** `2023-04-0vix_exp/` isolated Foundry project and
  `/tmp/opencode/dhl_tests/0vix_exp.sol`.
- **Cards:** `S05`, `S08`.
- **Caveats:** divergence exists between the deployed pre-fix oracle trace/artifacts, the official
  repository's unpatched oracle base, and the patched oracle in the registry. The fixed rate-cap
  mechanism is verified from the patch, not claimed as present in the vulnerable deployment.
  Verify the deployed oracle/implementation and comptroller configuration on the fork.

#### EV-07 — Zunami Protocol

- **Primary verified-source/artifact repository:**
  `https://github.com/sanbir/evm-hack-registry.git`
  - pinned commit: `e048181652cc063a47d25e2222ea9da3d1b9cf5c`
  - path: `2023-08-Zunami_exp/`
- **Official repository (later/different codebase):**
  `https://github.com/ZunamiProtocol/ZunamiProtocolV2.git`
  - pinned commit: `6fd77a4efcc4d41a30640923a0fa28861eece89f`
- **Source files / functions verified (registry deployed artifacts):**
  - `sources/UZD_b40b66/contracts_PricableAsset.sol`:
    - `cacheAssetPrice()` is permissionless; it sets `_blockCached = block.number` and updates
      `_assetPriceCached` only when `_assetPriceCached < currentAssetPrice` (monotonic upward
      ratchet).
    - `_cacheAssetPriceByBlock()` enforces
      `block.number >= _blockCached + assetPriceCacheDuration()` before calling
      `cacheAssetPrice()`.
    - `_resetPriceCache()` resets both cached fields.
  - `sources/UZD_b40b66/contracts_ElasticERC20.sol`: conversions/balance and supply views use the
    cached price (`convert*WithCaching` / `_convert*Cached` helpers and `assetPriceCached()`).
  - `sources/MIMCurveStakeDao_9848ED/contracts_strategies_stakedao_CurveStakeDaoStratBase.sol`:
    `totalHoldings()` adds gauge LP balance × `get_virtual_price()`, raw stable balances, and
    SDT/CRV/extra reward balances valued via `router.getAmountsOut(amountIn, exchangePath)[last]`.
  - `sources/MIMCurveStakeDao_9848ED/contracts_strategies_stakedao_CurveStakeDaoExtraStratBase.sol`:
    `totalHoldings()` additionally includes raw `extraToken.balanceOf(address(this))` in the route
    `amountIn`.
  - `sources/UZD_b40b66/contracts_UZD.sol` and `contracts_ZunamiElasticRigidVault.sol`: token and
    vault consumers of the cached price.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/Zunami_exp.sol`.
- **Cards:** `S01`, `S03`, `S05`, `S07`, `S08`.
- **Caveats:** the official `zunami-v2` HEAD is a later/different codebase; the deployed source
  set is verified from the registry artifacts. Deployed strategy addresses, token/path
  configuration, cache/price parameters, and rebase state must be verified at the fork.

#### EV-08 — Lodestar V0

- **Primary verified-source/artifact repository:**
  `https://github.com/sanbir/evm-hack-registry.git`
  - pinned commit: `e048181652cc063a47d25e2222ea9da3d1b9cf5c`
  - path: `2022-12-Lodestar_exp/`
- **Official protocol repository:** `https://github.com/Lodestar-Finance/lodestar-protocol.git`
  - pinned commit: `f62e743da12da115333ddedb25721cb9bde7f7d2`
- **Source files / functions verified:**
  - Registry `sources/PlvGlpToken_5326E7/contracts_plvGLP_PlvGlpToken.sol`: ERC-4626 receipt
    vault with `totalAssets()` inherited as `asset.balanceOf(this)`,
    `convertToAssets`/`convertToShares`, operator-gated `deposit`/`redeem`/`withdraw`/`mint`
    through `vaultParams`, and `supplyCap = 1_000_000 ether`.
  - Official `contracts/Oracle/PriceOracleProxyETH.sol`: `getUnderlyingPrice(CToken)` routes the
    receipt cToken (`lplvGLPAddress`) to `getPlvGLPPrice()`, composing the receipt price with the
    ETH/USD Chainlink answer; `_setGlpOracle` owner setter and sequencer/aggregator helpers also
    verified.
  - Official `contracts/Oracle/Interfaces/PlvGLPOracleInterface.sol`: receipt price interface.
- **Reproduction artifact reviewed:** `2022-12-Lodestar_exp/` isolated project and
  `/tmp/opencode/dhl_tests/Lodestar_exp.sol`.
- **Cards:** `S05`, `S08` (`S01` boundary).
- **Caveats:** the `GlpDepositor.donate` implementation is **absent** from the cloned official
  repository; the donation path/fork behavior is evidenced only by the isolated reproduction and
  deployment artifacts. Verify deployed receipt vault implementation, donation helper, oracle
  wiring, supply cap, and market configuration on the fork.

#### EV-09 — Gamma

- **Repository:** `https://github.com/GammaStrategies/hypervisor.git`
- **Pinned commit:** `b4d90b3160873304684bd2c38ea4412cabda5021`
- **Source files / functions verified:**
  - `contracts/Hypervisor.sol`: `deposit()` reads `pool.slot0()` and `totalSupply()`;
    `getTotalAmounts()`/`_amountsForLiquidity()` use `slot0`/tick math; `withdraw()` burns
    pro-rata positions and returns pro-rata unused token balances.
  - `contracts/UniProxy.sol`: `deposit()` proxies deposits through
    `clearance.clearDeposit(...)`.
  - `contracts/ClearingV2.sol`: `depositDelta = 10_010`, `priceThreshold = 10_000`,
    `clearDeposit()`, and `checkPriceChange()` reading `IHypervisor(pos).pool().slot0()`; owner
    setters/overrides for position thresholds and TWAP override.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/Gamma_exp.sol`.
- **Cards:** `S04`, `S08`.
- **Caveats:** deployed Hypervisor/UniProxy/Clearing instances, position configuration, and
  owner-set thresholds/overrides are not guaranteed to match repository HEAD and must be verified
  on the fork. The source set shows both price-check and deposit-ratio guards; test them against
  the exact candidate size/path.

#### EV-10 — UwU Lend

- **Repository:** `https://github.com/UwU-Lend/uwu-contracts.git`
- **Pinned commit:** `7bf701cb48f9d3e090805d21dcce880175c6c7f7` (licenses available history is
  minimal; tip commit message `add deviation`)
- **Source files / functions verified:**
  - `misc/CurveFairPriceGetter.sol`: `getPrice()` computes `K = balance0 * balance1`,
    `P = price0 / price1`, `fp0 = sqrt(K / P)`, `fp1 = sqrt(K * P)`, constructs the fair price
    from external aggregator answers and `crvLpToken.totalSupply()`, compares it against
    `crvLpContract.lp_price()`, and switches to the fair price when deviation is at least 5%.
  - `misc/UwUETHLPPriceGetter.sol`: `getPrice()` = `token.balanceOf(pool) * 2 * aggregatorAnswer
    / pool.totalSupply()`.
  - `fallback-oracle/FallbackOracle.sol`: `getAssetPrice(address)` delegates to
    `assetPriceGetters`.
  - `aave-protocol-v2/misc/AaveOracle.sol`: `getAssetPrice(address)` oracle entry point.
  - `aave-protocol-v2/protocol/lendingpool/LendingPool.sol` and
    `LendingPoolCollateralManager.sol`: borrow/liquidation consumers of oracle prices.
  - `misc/utils/HomoraMath.sol`: square-root math used by the LP getter.
- **Reproduction artifact reviewed:** `/tmp/opencode/dhl_tests/UwuLend_First_exp.sol` for the
  first record; no separate reproduction file was included for the second record
  (`2024-06-13`).
- **Cards:** `S01` (boundary), `S02`, `S03`, `S05`, `S08`.
- **Caveats:** repository history is minimal; deployed getters, fallback-oracle registry, external
  aggregator configuration, LP pool identity, and live deviation threshold must be fork-verified
  before asserting exploitability. The 5% deviation branch means the `lp_price()` and fair-price
  paths both need assessment.

### 3.3 Round-2 live-screening evidence catalog (`EV-14`–`EV-20`)

These seven IDs document the round-2 live screening of spot-derived share-pricing surfaces at
Ethereum mainnet fork block `26,731,940` and the pinned-fork Arrakis reproduction at block
`25,817,965`. They are not DefiLlama incident records, so they are excluded from the 10-record
dataset-coverage percentages in §4. No confirmed currently profitable live finding is claimed.

#### EV-14 — Arrakis V1 / G-UNI deployed source verification

- **Verification method:** Sourcify v2 exact-match metadata for the deployed implementations
  (verified 2024-08-08), plus EIP-1967 implementation-slot reads at fork block `26,731,940`.
- **ArrakisVaultV1 implementation:** `0xd68b055fb444D136e3aC4df023f4C42334F06395` —
  Sourcify `exact_match`, verifiedAt `2024-08-08T14:37:19Z`; local source at
  `/tmp/opencode/src_arrakis/0xd68b055fb444d136e3ac4df023f4c42334f06395/contracts/ArrakisVaultV1.sol`
  (Solidity `0.8.4`). Functions reviewed: `mint`, `burn`, `getUnderlyingBalances`, `_mint`,
  `_burn`, `_withdraw`, `_applyFees`, `_subtractAdminFees`.
- **GUniPool implementation:** `0xb542d5Cb34ef265fB87c170181127332f7797369` —
  Sourcify `exact_match`, verifiedAt `2024-08-08T14:35:05Z`; local source at
  `/tmp/opencode/src_arrakis/0xb542d5cb34ef265fb87c170181127332f7797369/contracts/GUniPool.sol`
  (Solidity `0.8.4`). Same `mint`/`burn` share equations; exposes no `restrictedMintToggle()`.
- **Proxy-to-implementation mappings at block `26,731,940`:** EIP-1967 implementation slot
  `0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bbc`:
  - `0x7c687f775A3b73BBAb0E15832F24caaB5D53bDDe` → `0xd68b055fb444D136e3aC4df023f4C42334F06395`
    (proxy source verified `2024-11-21T01:42:34Z`).
  - `0x50379f632ca68d36e50cfbc8f78fe16bd1499d1e` → `0xb542d5Cb34ef265fB87c170181127332f7797369`
    (proxy source verified `2026-02-20T05:48:49Z`).
  - `0xAbDDAfB225e10B90D798bB8A886238Fb835e2053` → `0xb542d5Cb34ef265fB87c170181127332f7797369`
    (proxy source verified `2025-04-10T07:33:34Z`).
  - `0x0D2A2Df39436b5c5f986552869124bA29b7Df1AC` → `0xaf4edbd58d651ea1775cd0ecd1c29444c24f1e4c`
    (implementation source **not verified**; Sourcify v2 returned no match).
- **Reproduction artifacts:** `/tmp/opencode/arrakis_poc/test/ArrakisRefLatest.t.sol`,
  `ArrakisSweep.t.sol`, `CurrentRestore.t.sol`, `StableFocus.t.sol`, `Stable2Sweep.t.sol`,
  `StableSweep.t.sol`, `StableSweep2.t.sol`, `IcethSweep.t.sol`, `EuraSweep.t.sol`.
- **Cards:** `S04`, `S05`, `S08`.
- **Caveats:** the `GUniPool` verification applies to the two DAI/USDC vaults that resolve to
  implementation `0xb542...`; the icETH/WETH implementation remains source-unverified even though
  proxy ABI getters are readable. The verified source establishes the share-pricing equations,
  not current profitability.

#### EV-15 — Current-block Arrakis vault inventory and negative sweeps

- **Fork block / RPC:** Ethereum mainnet block `26,731,940`, read via local fork provider
  `http://localhost:4000/main/evm/1` (read-only; no mainnet transactions).
- **Artifacts:**
  - Candidate vault list `/tmp/opencode/arrakis_v1_pools.json` (105 Arrakis V1 vault addresses).
  - Scanner `/tmp/opencode/scan_arrakis.py`; raw output `/tmp/opencode/arrakis_scan.json`.
  - Focused sweep harnesses under `/tmp/opencode/arrakis_poc/test/`:
    `ArrakisSweep.t.sol`, `CurrentRestore.t.sol`, `StableFocus.t.sol`, `Stable2Sweep.t.sol`,
    `StableSweep.t.sol`, `StableSweep2.t.sol`, `IcethSweep.t.sol`, `EuraSweep.t.sol`.
- **Observed inventory at block `26,731,940`:**
  - 105 candidate vaults with readable token/pool metadata.
  - 52 vaults with non-zero total supply.
  - 27 vaults whose current pool tick lies inclusively within `[lowerTick, upperTick]`; 25 of
    those had non-zero position liquidity and non-zero pool liquidity (two sat at a range
    boundary with `poolLiquidity == 0`).
  - `restrictedMintToggle()` among active 25: `100` ×13, `0` ×7, `1000` ×1, unreadable ×4; no
    `11111` observed. Among all 52 non-zero-supply vaults: `100` ×26, `0` ×10, `1000` ×1,
    unreadable ×15.
- **Selected material vault readings at block `26,731,940`:**
  - `0x50379f...` DAI/USDC: `235,290.733293626274185843 DAI` +
    `217,990.339025 USDC`; tick `-276325`, range `[-276326, -276322]`, pool fee `100`.
  - `0xAbDDAf...` DAI/USDC: `188,138.436672027575911471 DAI` +
    `119,337.152836 USDC`; tick `-276323`, range `[-276330, -276310]`, pool fee `500`.
  - `0x0D2A...` icETH/WETH: `52.8013845958185585 icETH` +
    `9.533762747160750672 WETH`; tick `199`, range `[-1800, 200]`, pool fee `500`.
  - `0xEDEC...` EURA/USDC: `20,753.126099714601613489 EURA` +
    `7,112.689489 USDC`; tick `-275673`, range `[-276320, -273470]`, pool fee `100`.
  - Original WETH/ENS vault `0x7c687f...`: current tick `63261`, range `[32000, 60000]`
    (out of range), `getUnderlyingBalances()` = `0.232760834814016574 WETH` +
    `10,188.032633301407897807 ENS`, `totalSupply()` = `324.756647238033925914`.
- **Current-block sweep results (all negative; prefunded `deal` inventory used only for parameter
  search, not as an economic proof):**
  - `ArrakisSweepTest` WETH/ENS best row: `-608,758,605,478,348,414` wei
    (`-0.608758605478348414 WETH`) before gas.
  - `CurrentRestoreTest` replay of historical parameters at current block:
    `-658,363,792,130,127,769` wei (`-0.658363792130127769 WETH`) before gas.
  - `IcethSweepTest` icETH/WETH best row: `-2,749,022,743,634` wei
    (`-0.000002749022743634 WETH`) before gas, no positive row.
  - `EuraSweepTest` EURA/USDC best row: `-13,469` USDC units (`-0.013469 USDC` at the harness's
    `1 EURA = 1.067 USDC` marker), no positive row.
  - DAI/USDC focused sweeps (profit reported in USDC 6-decimal units, DAI marked 1:1; prefunded
    inventory, no positive row in any harness):
    - `StableFocusTest.testPool50379` (vault `0x50379f...`): `bestPos false`, best
      `-59,885,249` units (`-59.885249 USDC`), `bestK 0`, ticks `-276321` / `-276323`,
      gas `2,026,192,296`.
    - `StableFocusTest.testPoolAbddaf` (vault `0xAbDDAf...`): `bestPos false`, best
      `-268,257,447` units (`-268.257447 USDC`), `bestK 0`, ticks `-276309` / `-276315`,
      gas `1,644,776,339`.
    - `Stable2SweepTest.testBothDirections`: best `-133,001,905` units
      (`-133.001905 USDC`), `k = 0`, ticks `-276331` / `-276325`.
    - `StableSweep2Test.testBothDirections`: `positives 0`, best `-66,021,480` units
      (`-66.021480 USDC`), `bestK 0`, ticks `-276326` / `-276325`.
    - `StableSweepTest.testStableSweepCoarse`: completed with no `POS` log.
- **Commands:** from `/tmp/opencode/arrakis_poc`, using Foundry v1.11.0:
  `forge test --match-contract ArrakisRefLatestTest -vv`,
  `forge test --match-contract ArrakisSweepTest -vv`,
  `forge test --match-contract CurrentRestoreTest -vv`,
  `forge test --match-contract IcethSweepTest -vv`,
  `forge test --match-contract EuraSweepTest -vv`,
  and for the DAI/USDC harnesses with a raised block gas limit (the large prefunded sweeps exceed
  the default test gas ceiling):
  `forge test --match-contract StableFocusTest --block-gas-limit 100000000000 -vv`,
  `forge test --match-contract Stable2SweepTest --block-gas-limit 100000000000 -vv`,
  `forge test --match-contract StableSweepTest --block-gas-limit 100000000000 -vv`,
  `forge test --match-contract StableSweep2Test --block-gas-limit 100000000000 -vv`.
- **Cards:** `S04`, `S05`, `S08`.
- **Caveats:** prefunded sweep inventories do not include flash-loan fees or gas, so a negative
  row is a conservative rejection, not a full economic proof of safety. The scan does not
  establish that all unchecked/unreadable vaults are safe; it establishes no positive row among
  the tested material vaults.

#### EV-16 — Pinned-fork Arrakis reproduction with real Morpho flash loan

- **Fork block:** Ethereum mainnet `25,817,965`, local fork only; no mainnet transaction.
- **Reproduction file:** `/tmp/opencode/arrakis_poc/test/ArrakisRefLatest.t.sol`
  (`ArrakisRefLatestTest`). Command:
  `forge test --match-contract ArrakisRefLatestTest -vv` (Foundry v1.11.0, run from
  `/tmp/opencode/arrakis_poc`).
- **Proof state:** `[PASS] testRefLatest()` gas `3,040,693`.
- **Capital and result:** flash-borrowed `1,800 WETH` from Morpho Blue
  (`0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`); no `deal` or storage override for attack capital.
  Final WETH before loan pull: `1,802.941350352900037140 WETH`; net after repaying principal:
  `+2.941350352900037140 WETH`.
- **Pre-state:** WETH/ENS vault `0x7c687f775A3b73BBAb0E15832F24caaB5D53bDDe`, pool
  `0xb9C4a5522a2f8bA9E2fF7063Df8C02ed443337A3`, tick `60333`, range `[32000, 60000]`,
  `totalSupply` `324756647238033925914`.
- **Cards:** `S04`, `S05`, `S08`; interface provenance `EV-20`, source equations `EV-14`.

#### EV-17 — Gamma V4 MultiPositionManager source and live state

- **Deployed manager:** `0x6d8E84676cf2eD154eBADcb5078408B3C5Bd3B9b`; Sourcify v2 `exact_match`,
  verifiedAt `2026-11-03T22:33:21Z`.
- **Local verified source:** `/tmp/opencode/src_gamma_v4/src/MultiPositionManager.sol`
  (Solidity `0.8.26`). Functions reviewed: `deposit`, `withdraw`, `_zeroBurnAll`,
  `_getTotalAmounts`, `_calcSharesAndAmounts`, `_closePair`.
- **Exact equations:**
  - `total0,total1 = Σ position amounts (live getSlot0) + contract idle balances +
    (pendingFees - pendingFees/fee)`; live `fee = 5`, so 80% of fees enter totals.
  - If both totals non-zero: `cross = min(amount0Desired*total1, amount1Desired*total0)`;
    `shares = floor(cross * totalSupply / (total0*total1))`; amounts round up.
- **Live state at block `26,731,940`:** `name = "Gamma wstETH/rETH peg"`,
  `symbol = "gwstETH-rETH-peg"`, `decimals = 18`, `totalSupply = 24371768509690`,
  `paused = false`, `fee = 5`, `basePositionsLength = 21`,
  `whitelistedAddress = 0xb55C1D851765Ec4140357227A2cC27955eF2553c`.
  `getTotalAmounts()` = `10.020406755643067873 wstETH` + `718.263477408845194249 rETH`
  (fees `0.083738418341017916 wstETH` + `0.112072864359662688 rETH`);
  idle balances = `0.690605042717855750 wstETH` + `0.362080739693632591 rETH`.
- **Cards:** `S04`, `S05`, `S08`.
- **Caveats:** deployed manager source is verified; no attacker-controlled one-sided deposit branch
  was shown because both totals and idle balances are non-zero and deposits are ratio-matched.

#### EV-18 — Gamma UniProxyV2 and ClearingV3 source/live path

- **UniProxyV2:** `0xb55C1D851765Ec4140357227A2cC27955eF2553c`; Sourcify `exact_match`, verifiedAt
  `2026-11-03T22:32:56Z`; local source
  `/tmp/opencode/src_gamma_v4_proxy/src/UniProxyV2.sol` (`0.8.26`).
  Live `clearance = 0xe911f479317027fc412671D7048a54c3d7878fC2`; public `deposit()` requires
  `maxSlippage <= 10,000`, calls `clearance.clearDeposit(to,pos)`, then calls manager `deposit`.
- **ClearingV3:** `0xe911f479317027fc412671D7048a54c3d7878fC2`; Sourcify `exact_match`, verifiedAt
  `2026-11-03T22:32:44Z`; local source `/tmp/opencode/src_gamma_v4_clear/src/ClearingV3.sol`
  (`0.8.26`). Live `paused = false`; `positions(manager)` version = `1`.
  `clearDeposit` only checks `onlyAddedPosition`, `!paused`, and `to != 0`; no TWAP or ratio check.
- **Cards:** `S04`, `S08`.
- **Caveats:** public reachability of `UniProxyV2.deposit` does not imply exploitability; manager
  enforces `msg.sender == whitelistedAddress` and ratio-matches deposits.

#### EV-19 — Gamma V4 screening summary (no positive proof)

- **Artifacts/sources reviewed:** the verified manager/proxy/clearing sources in `EV-17`/`EV-18`,
  plus live calls at block `26,731,940` (`getTotalAmounts`, idle `balanceOf`, `paused`, positions).
- **Result:** static review found ratio-matched deposit math, non-zero idle balances on both
  assets, and fee/residual accounting internally consistent across `_zeroBurnAll`, `_closePair`,
  `_getTotalAmounts`, and `withdraw`; no withdrawable accounting mismatch was demonstrated.
- **Not asserted:** earlier exploratory probe notes were not preserved; no positive current-block
  Gamma manipulation proof is claimed, and no test artifact is cited as a positive proof.
- **Cards:** `S04`, `S05`, `S08`.
- **Caveats:** absence of a proven path in this screening is not a proof of safety; the residual
  fee-growth/idle-balance interaction remains a hypothesis only.

#### EV-20 — Morpho Blue flash-loan interface used by EV-16

- **Contract:** `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb`.
- **Interface used:** `flashLoan(address token, uint256 assets, bytes calldata data)` with callback
  repayment in the same transaction; confirmed by the passing `ArrakisRefLatestTest` at block
  `25,817,965` (`EV-16`), which borrowed `1,800 WETH` and repaid principal plus fee.
- **Cards:** `S08` (capital source/callback context); not a valuation source.

---

## 4. Evidence-to-card coverage

These percentages describe how many of the **10 source-verified evidence IDs** ground each card.
They are **not** incident-frequency estimates for all 139 spot-labelled DefiLlama records.

| Card | Evidence IDs grounding the card | Coverage of 10 | Notes |
|---|---|---:|---|
| `S01` AMM reserves & spot quotes | EV-02, EV-03, EV-05, EV-07, EV-10 (EV-08 boundary) | 5/10 = 50% | Excludes boundary EV-08 from numerator |
| `S02` Reserve-derived LP valuation | EV-02, EV-03, EV-05, EV-10 | 4/10 = 40% | |
| `S03` StableSwap / Curve-style valuation | EV-01, EV-05, EV-07, EV-10 | 4/10 = 40% | |
| `S04` CL `slot0` / tick valuation | EV-09 | 1/10 = 10% | |
| `S05` Share / NAV / receipt / donation | EV-01, EV-06, EV-07, EV-08, EV-10 | 5/10 = 50% | |
| `S06` Weighted-index / internal pool accounting | EV-04 | 1/10 = 10% | |
| `S07` Thin / attacker-created pairs & route quotes | EV-02, EV-03, EV-05, EV-07 | 4/10 = 40% | |
| `S08` Valuation consumers & amplification | EV-01–EV-10 | 10/10 = 100% | Consumer/amplification lens applies to every evidence ID |

**Verified-set size:** 10 evidence IDs / 139 spot-labelled records = **7.2%**. Counting individual
DefiLlama rows (EV-05 and EV-10 each contribute two records): 12 / 139 = **8.6%**.

**Round-2 note:** `EV-14`–`EV-20` are live-screening/provenance IDs and do not alter the 10-record
grounding denominator above. They add deployed-source verification and fork-state evidence for
cards `S04`, `S05`, and `S08`; only `EV-16` is a positive-return reproduction (at pinned block
`25,817,965`, not at current block `26,731,940`).

---

## 5. Excluded and boundary DefiLlama records

The following records were screened out or left outside the core evidence set. They are documented
here so coverage gaps and selection decisions are auditable.

### 5.1 Non-spot or unrelated records for included protocols

| Protocol / name match | Date (UTC) | Chain | Amount (USD) | Classification / Technique | DefiLlama ID | Reason excluded |
|---|---|---|---:|---|---|---|
| Bunny | 2021-07-16 | BSC | $2,400,000 | Token & Share Accounting / Unbacked Mint | `"254"` | Non-spot classification; separate event from EV-03 |
| Indexed Finance | 2023-03-21 | Ethereum | $9,925 | Protocol Logic / Swap Logic Flaw | `"188"` | Non-spot protocol-logic event; separate from EV-04 |
| Gamma | 2021-12-21 | Ethereum | $4,500,000 | Token & Share Accounting / Arithmetic Error | `"355"` | Non-spot classification; separate from EV-09 |
| Gamma | 2021-12-21 | Ethereum | $8,200,000 | Reentrancy / Reentrancy | `"355"` | Non-spot classification; separate from EV-09 |
| Zunami Protocol | 2025-05-15 | Ethereum | $500,000 | Key Compromise / Private Key Compromised | `"1201"` | Non-spot key compromise; separate from EV-07 |
| ValueDefi | 2021-05-05 | BSC | $10,000,000 | Access Control / Improper Access Control | `"164"` | Non-spot classification |
| ValueDefi | 2021-05-07 | BSC | $11,000,000 | Token & Share Accounting / Arithmetic Error | `"164"` | Non-spot classification |
| Harvest Keeper | 2023-03-19 | Ethereum | $933,000 | Rugpull / Admin Drain | none (`null`) | Unrelated name match; non-spot admin drain |
| warp.green | 2026-08-23 | Chia, Ethereum | $93,000 | Bridge & Cross-Chain / Bridge Logic Flaw | none (`null`) | Unrelated name match; non-spot bridge flaw |

### 5.2 Spot-labelled or target-screened exclusions

| Protocol | Date (UTC) | Chain | Amount (USD) | Classification / Technique / Target | DefiLlama ID | Reason excluded |
|---|---|---|---:|---|---|---|
| ValueDefi | 2020-11-14 | Ethereum | $7,400,000 | Oracle Manipulation / Spot Price Manipulation / DeFi Protocol | `"164"` | Mislabeled/non-target reproduction: no verified deployed source mapping to a spot/DEX-reserve valuation path |
| Vee Finance | 2021-09-21 | Avalanche | $34,000,000 | Oracle Manipulation / Spot Price Manipulation / DeFi Protocol | `"619"` | Cloned official repo (`VeeFinance/veefinance-protocol` @ `48cb663660bca61c4def16df3c761cdf9eddc1f5`) lacks the deployed vulnerable oracle/source |
| Moola Market | 2022-10-18 | Celo | $8,400,000 | Oracle Manipulation / Spot Price Manipulation / DeFi Protocol | `"489"` | Cloned official repo (`moolamarket/moola` @ `83fc51e2eaddf27eb7755a9a25422e5992503426`) lacks the deployed vulnerable price oracle/source |
| Moola Market | 2026-12-04 | Celo | `null` | `null` / `null` / DeFi Protocol | `"489"` | Null loss/classification/technique; unknown/out of scope |
| Platypus Finance | 2023-02-16 | Avalanche | $8,500,000 | Protocol Logic / Unknown / DeFi Protocol | `"944"` | Non-spot protocol-logic/unknown classification |
| Platypus Finance | 2023-07-12 | Avalanche | $50,000 | Protocol Logic / Withdrawal Logic Flaw / DeFi Protocol | `"944"` | Non-spot protocol-logic classification |
| Platypus Finance | 2023-10-13 | Avalanche | $2,200,000 | Oracle Manipulation / Spot Price Manipulation / DeFi Protocol | none (`null`) | Spot-labelled, but no verified protocol source available for the spot path |
| Zircon Gamma | 2023-03-18 | BSC, Moonriver | $350,000 | Token & Share Accounting / Incorrect Share Accounting / DeFi Protocol | `"2143"` | Different protocol/share-accounting incident; non-spot classification |
| bZx (reproduction artifact only) | — | — | — | — | — | Mislabeled/non-target DHL test `/tmp/opencode/dhl_tests/bzx_exp.sol`; no matching spot-labelled DefiLlama snapshot record was included |

**Additional reproduction-artifact screening:** the DHL test set also contains files for other
non-target or unverified events (e.g., tests that could not be matched to a verified deployed
source path). Those files were not used for card grounding or operational guidance.

---

## 6. Source caveats summary

- **Repository HEAD vs deployed code:** Repositories are pinned to specific commits, but many are
  current reference snapshots rather than per-incident fork snapshots. Always verify deployed
  bytecode/proxy implementations and configuration on the actual fork block.
- **Fixed vs vulnerable artifacts:** EV-04 explicitly compares vulnerable commit `b27ae27...` with
  fixed HEAD `b4aad96...`; EV-06 uses a registry patch for the rate cap; EV-07's official
  repository is a later/different codebase and deployed artifacts come from the registry.
- **Missing implementation:** EV-08's receipt vault is verified from registry artifacts, but the
  donation/depositor implementation used in the event is absent from the official repository;
  fork tests must verify the actual donation path.
- **Config-dependent functions:** EV-02's fixed oracle window/seeding, EV-03's BUNNY price-feed
  configuration, EV-05's feed assignment/fixed prices, EV-06's oracle address/wiring, EV-07's
  strategy/path/cache setup, EV-09's owner-set thresholds/overrides, and EV-10's fallback-oracle
  registry/aggregators are configuration-sensitive and must be checked on the fork.
- **Source-only provenance:** EV-02 has no isolated reproduction in the DHL set; all other
  evidence groups have reproduction artifacts or registry projects used only to cross-check
  ordering.
- **Do not copy this file into operational findings:** use `EV-xx` references and generic
  mechanism/function descriptions in operational work; keep incident names/dates/amounts/source
  mappings here only.
