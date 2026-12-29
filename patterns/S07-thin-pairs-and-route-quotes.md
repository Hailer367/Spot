# S07 — Thin / Attacker-Created Pairs & Route Quotes

**Core pattern:** A valuation reads a price or output from a pair/route that is shallow,
permissionlessly creatable, not the canonical venue, or selected by a fixed/default path. The
attacker either pushes an existing thin pair, creates a new pair and seeds it at an extreme
price, or routes a valuation through a fixed path with little liquidity. The distorted quote is
then consumed by a lending oracle, vault/strategy NAV, reward minter, or share-price calculation.

**Evidence shapes:** `EV-02`, `EV-03`, `EV-05`, `EV-07`. See
[`../SOURCES.md`](../SOURCES.md).

This card is a multiplier on [S01](S01-amm-reserves-and-quotes.md),
[S02](S02-reserve-derived-lp-valuation.md), [S03](S03-curve-stableswap-valuation.md),
[S04](S04-concentrated-liquidity-slot0.md), and [S05](S05-share-nav-donation.md): the source
read may be an ordinary reserve/LP/route quote, but **which pool forms the quote** is the weak
point.

---

## Mechanism

A quote depends not only on the formula but on the venue selected:

```text
priceOrValue = quote(venue, amount)
```

Five venue-selection failures appear in source:

1. **Default / implicit pair tokens.** An asset with no explicitly configured quote token
   defaults to the wrapped native token, and the code looks up `factory.getPair(asset,
   defaultQuote)` without checking whether that pair is canonical, deep, or even exists.
2. **No minimum liquidity / depth check.** The value function checks only that the input token's
   balance in the pair is nonzero (or does not check at all). Tiny pools still produce a quote,
   and a shallow pool is cheap to push with a flash swap or direct transfer.
3. **Symbol/name-based LP detection.** The code treats any asset whose symbol hash matches a
   known LP symbol as an AMM pair and values it from its reserves, without verifying that the
   LP address is a canonical pair for the underlying assets or that the reserves are meaningful.
4. **Fixed route / external quote adapter.** A feed or strategy calls a DEX quote adapter
   (`current(tokenIn, amountIn, tokenOut)`, `router.getAmountsOut(amountIn, path)`) on a
   configured or hard-coded path. The path may contain a shallow intermediate pair, or the
   amount passed may include directly donated tokens.
5. **Fixed-window/seedless cumulative oracle.** A pair oracle seeds its cumulative baseline at
   deployment or first use with no minimum observation history/cardinality, and may combine a
   short fixed window with live reserve amounts in the consumer. A freshly seeded/short-window
   oracle is a thin-venue risk even if it looks "TWAP-based" in the adapter.

The attack is not "trade on a thin pair for profit." It is: **make the thin/selected venue
report an extreme value, then make a consumer pay out against that value.**

---

## Valuation equations and code shapes seen in source

### 1. Factory pair lookup with default quote token (`EV-03`)

```solidity
address quoteToken = pairTokens[asset] == address(0) ? wrappedNative : pairTokens[asset];
address pair = factory.getPair(asset, quoteToken);
if (IERC20(asset).balanceOf(pair) == 0) return (0, 0);

(uint reserve0, uint reserve1,) = IPair(pair).getReserves();
// reserve-ratio value of asset in quoteToken
valueInQuote = amount * (token0 == quoteToken ? reserve0 : reserve1)
                      / (token0 == quoteToken ? reserve1 : reserve0);
```

Failure mode: `pairTokens[asset]` is unset for long-tail assets, and `getPair` can point to a
shallow or newly created pair. Only a nonzero input-token balance is checked; there is no
minimum reserve, canonical pair allowlist, or price sanity bound.

LP branch (symbol-hash detection + geometric reserve formula):

```solidity
if (keccak256(bytes(IPair(asset).symbol())) == LP_SYMBOL_HASH) {
    (r0, r1,) = IPair(asset).getReserves();
    sqrtK = sqrt(r0 * r1) / IPair(asset).totalSupply();
    fairPrice = sqrtK * 2 * sqrt(price0) * sqrt(price1);
    value = fairPrice * amount;
}
```

Failure mode: any contract can deploy a token with the matching symbol and arbitrary reserves;
or a canonical LP's reserves can be skewed/donated to move `sqrtK` and the marked value.

### 2. Factory pair oracle with live reserves + fixed window (`EV-02`)

```solidity
pair = UniswapV2Library.pairFor(factory, tokenA, tokenB);
(token0, token1) = (pair.token0(), pair.token1());
(price0CumulativeLast, price1CumulativeLast) = pair cumulative prices;
(reserve0, reserve1, timestampLast) = pair.getReserves();
require(reserve0 != 0 && reserve1 != 0);
firstRun = true; update();

function update() public {
    (cum0, cum1, ts) = currentCumulativePrices(pair);
    elapsed = ts - timestampLast;
    if (elapsed >= PERIOD || firstRun) {   // fixed window, no cardinality/history
        average0 = (cum0 - price0CumulativeLast) / elapsed;
        average1 = (cum1 - price1CumulativeLast) / elapsed;
        ...
    }
}

function getUnderlyingPrice(lp) public returns (uint) {
    (rA, rB) = getReserves(factory, tokenA, tokenB);   // live reserves
    valueA = oracleA.consult(tokenA, rA);              // TWAP price × live reserve
    valueB = oracleB.consult(tokenB, rB);
    return (valueA + valueB) * 10**lpDecimals / lp.totalSupply();
}
```

Failure modes to test separately:

- The pair may be shallow; pushing reserves changes the live `rA`/`rB` input to LP value.
- The fixed-window oracle is seeded from a single-period/current reserve state with no
  observation array or minimum history; verify what the first `consult`/`update` returns and
  whether an attacker can influence the interval or trigger an update at the right time.
- `consult` is state-changing (calls `update`) and may be called by the consumer; check whether
  its first-run/short-window behavior can be captured in the same transaction as a price move.
- The LP oracle registration path may accept or map arbitrary LP tokens or token pairs without
  checking factory provenance/liquidity; verify owner/config controls and whether they can be
  bypassed.

### 3. DEX quote adapter multiplied by an external feed (`EV-05`)

```solidity
function latestAnswer() public view returns (uint) {
    (uint tokenEth, ) = quoteAdapter.current(token, 1e18, wrappedNative);
    return tokenEth * ethUsdFeed.latestAnswer() / 10**ethFeed.decimals();
}
```

Failure mode: `current` is a DEX quote (or keeper-pushed pair quote) that can be pushed in a
shallow token/wrapped-native pair; the external ETH/USD feed does not neutralize the token leg.
Check the adapter's pair selection, freshness, and whether it enforces depth/venue identity.

### 4. Fixed route for reward/strategy holdings (`EV-07`)

```solidity
function totalHoldings() public view returns (uint256) {
    uint256 rewardAmount = gauge.claimable_reward(address(this), reward)
                         + reward.balanceOf(address(this)); // can be donated
    uint256 rewardValue = router.getAmountsOut(rewardAmount, fixedPath)[last];
    return lpValue + stableBalances + rewardValue;
}
```

Failure mode: the strategy's reported NAV uses a router quote along a fixed path. If any pair on
that path is shallow, the attacker can donate reward tokens to the strategy, push the route,
inflate reported holdings, and trigger the vault's cached/rebase/share-price consumer. The
donation and quote manipulation compound because `amountIn` includes the donated balance.

---

## Code signals

- `factory.getPair(tokenA, tokenB)`, `pairFor`, pair-token mappings that **default** to a
  wrapped-native or arbitrary quote token.
- Only a `balanceOf(pair) != 0` or `totalSupply() > 0` guard; no minimum reserve/liquidity,
  no canonical pair allowlist, no check that the pair was created by the expected factory.
- LP-token detection via `keccak256(symbol/name)` or string comparison, then reserve reads.
- `router.getAmountsOut(amountIn, path)` / `quote(...)` inside a `view` value function,
  especially with `amountIn` including `balanceOf(this)` or claimable rewards.
- External DEX-quote adapters (`current(tokenIn, amountIn, tokenOut)`, price feeds built on a
  pair/route quote) consumed by lending oracles or vault NAV.
- Fixed-window cumulative-price code with no observation cardinality, `firstRun` seeding,
  `timeElapsed = blockTimestamp - blockTimestampLast`, division by elapsed time, or a stateful
  `update()` called during `consult`.
- Hard-coded path arrays or single configured intermediate token; no route-length/venue depth
  checks.
- A consumer that uses the quote directly as a price, collateral factor input, reward ratio, or
  share-price numerator (`EV-02`, `EV-03`, `EV-05`, `EV-07`).

---

## Invariant to test

> For every quoted asset and consumer, the venue forming the price must be canonical, have
> sufficient real depth, and be expensive to move relative to the consumer's payout. No attacker
> may create/select a pair, seed a synthetic LP, or push a fixed route so that the consumer
> values an asset materially above its realizable exit value.

Test each venue-selection failure independently:

1. **New pair creation:** can anyone call the factory to create `asset/quote` and seed it?
   Does the consumer look up the pair by factory or allowlist?
2. **Thin existing pair:** what is the pool depth at the fork block? What flash size moves the
   quote by the required percentage? What fees/slippage?
3. **Default quote token:** which assets lack an explicit pair token and therefore route through
   the default? Are those pairs deep/canonical?
4. **Fixed route:** list every hop in the configured path, its reserves/TVL, and the amount
   passed in. Can that amount be increased by donation or repeated claims?
5. **LP detection:** can an attacker deploy a contract with the matched symbol and chosen
   reserves and get it accepted as an LP? Does the consumer ever call arbitrary asset addresses
   supplied by the attacker?
6. **Oracle seeding/window:** what is the first value after deployment, how long until a full
   window elapses, and can the attacker trigger `update()` in the same transaction as a price
   move?

---

## Audit questions

1. Which exact venue/pair/route produces the quote? Is it looked up from a permissionless
   factory, hard-coded, configured by an admin, or derived from the asset address?
2. Is there a canonical pair allowlist or expected-factory check? If an asset has no configured
   pair token, does it silently fall back to a default quote asset?
3. What is the minimum liquidity/depth requirement? Does the code check only nonzero reserves,
   or does it require a meaningful minimum? Can the attacker create a pair with tiny reserves
   and have it accepted?
4. Can an attacker supply the asset/LP address to the consumer, or is it an allowlisted market?
   If arbitrary addresses are accepted, can the attacker deploy a fake LP/token with the
   expected symbol and reserves?
5. For LP-symbol branches: is the symbol string/hash trivially spoofable? Is the LP's factory,
   token0/token1, and reserve balance verified?
6. For fixed routes: what are all hops and their liquidity? Is the route configurable, and can
   it include a shallow intermediate token? Is `amountIn` derived from raw `balanceOf(strategy)`
   or claimable rewards that can be donated?
7. For DEX quote adapters: what pair does the adapter use? Does it require fresh updates,
   minimum liquidity, or multiple sources? Is the answer a TWAP with real history or a spot-like
   quote?
8. For cumulative oracles: what is the window, when was it seeded, is there an observation
   cardinality/history requirement, and can the consumer call `update()`? Does the consumer
   combine the oracle price with live reserves or other spot state?
9. What caps/LTV/haircuts apply to the consumer, and how much liquidity can actually be
   extracted at the inflated value? Does the attack need the asset to be borrowable/sellable in
   a deep venue after manipulation?
10. Can the attacker create the pair and trigger the consumer in the same transaction? If yes,
    the setup cost is only seed liquidity plus gas—test small seed sizes against consumer caps.

---

## Flash-loan attack sequence

### Route A — attacker-created pair / fake LP market

1. Pin fork; record the consumer's asset allowlist/registration path, factory, quote-token
   defaults, pair lookup, and any symbol/LP checks.
2. If the consumer trusts a permissionlessly creatable pair or a symbol-matched LP:
   deploy or create the pair (or fake LP contract with matching symbol) and seed minimal
   reserves at an extreme price. Use flash liquidity or a small seed; record exact cost.
3. Acquire/position the asset or LP shares the consumer values (or mint those recognized by the
   consumer's checks).
4. Trigger the consumer at the inflated value: borrow, redeem/mint vault shares, pay reward, or
   withdraw strategy NAV.
5. If possible, unwind the synthetic pair and recover seed liquidity; repay flash loans and
   fees. Evaluate whether the consumer's payout exceeds seed + fees + locked collateral.
6. Test across seed sizes and check whether any minimum-liquidity or pair-verification guard
   reverts the path.

### Route B — push an existing shallow/fixed pair

1. Pin fork; identify the exact pair/route and its reserves for all hops. Check whether the
   consumer uses the pair directly or a feed/adapter built on it.
2. Flash-borrow the quote or base asset; swap through the shallow pool to move the price/quote
   in the profitable direction. If the consumer uses a fixed-window oracle, verify first whether
   the manipulation can affect the consumed average (seed, elapsed time, same-block update).
3. Trigger the consumer (lending borrow/liquidation, vault share mint/redeem, reward mint,
   strategy NAV/cache update).
4. Reverse the swap where possible; repay flash loans and pool fees. Value residual inventory
   and any locked collateral at post-unwind prices.
5. Assert net profit after all fees/slippage/gas and test sensitivity to pool depth and trade
   size.

### Route C — donate + fixed-route reward valuation

1. Pre-position the share/receipt/strategy exposure whose NAV will be reported.
2. Flash-borrow or buy the reward token; transfer it directly to the strategy if the holdings
   function counts `balanceOf(strategy)`.
3. Push the shallow pair(s) in the fixed exit route so `getAmountsOut(amountIn, path)` reports
   an inflated value.
4. Trigger the permissionless NAV/cache refresh or share-price consumer; use the inflated
   value to mint/redeem/borrow/sell.
5. Unwind the route, recover what remains of the donation through the strategy/receipt if
   possible, repay flash liquidity, and include unrecovered donation in the cost.

### Route D — seed/capture a new cumulative oracle

1. Identify a pair oracle whose cumulative baseline is seeded at deployment/first use, with no
   observation history or cardinality, and whose consumer combines it with live reserves.
2. Move the pair reserves before/while the oracle's first usable window is formed; trigger any
   permissionless `update()`/`consult()` so the stored average reflects the distorted state.
3. Trigger the consumer that reads the oracle and/or live reserves; unwind and repay.
4. If a long observation window prevents same-transaction capture, document the blocker and
   evaluate a staged path or pivot to the live-reserve factor.

---

## Economics

For a constant-product pair with reserves `(x, y)` and fee `f`, moving spot price from `P0` to
`P1` costs approximately:

```text
x1 = sqrt(k / P1), y1 = sqrt(k * P1), k = x0 * y0
required trade size ≈ |x1 - x0| or |y1 - y0|, adjusted for fee f
round-trip cost = swap fee + price impact on entry + price impact/fee on unwind
```

For an attacker-created pair, the setup cost is the seed liquidity plus gas, not a trade against
a deep pool:

```text
setup_cost = seed_token0_value + seed_token1_value (+ mint/burn fees)
quote_move = f(seed_reserves, seed_ratio)
```

The consumer's payout is capped by `LTV × collateral_value_delta`, available borrow/withdraw
liquidity, reward mint cap, or share supply fraction. The attack is viable only when:

```text
profit = consumer_extraction_at_distorted_quote
       + recoverable_seed_or_manipulation_position
       − setup/seed_cost
       − flash_principal_and_fee
       − swap_fees_slippage_route_fees
       − unrecovered_donation_or_locked_collateral
       − gas
       > 0
```

Do not assume the consumer accepts an arbitrarily large quote: check `maxPrice`, LTV, supply
caps, slippage bounds, and pair verification. Also test whether the pair's quote is valued at
the manipulated price or can be sold into a deeper canonical venue after the trigger—model
realizable liquidation explicitly.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function valueOf(address asset, uint256 amount) public view returns (uint256) {
    address quote = pairTokens[asset]; // may be unset
    address pair = factory.getPair(asset, quote); // arbitrary/shallow pair
    if (pair == address(0)) return 0;
    (uint r0, uint r1,) = IPair(pair).getReserves();
    require(IERC20(asset).balanceOf(pair) > 0); // no minimum depth
    return amount * quoteReserve / assetReserve;
}

function rewardValue(uint256 amount) public view returns (uint256) {
    // Fixed hard-coded route through an unknown pair.
    return router.getAmountsOut(amount, rewardToNativePath)[last];
}
```

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Choose only after verifying depth/oracle resistance on the fork.
function valueOf(address asset, uint256 amount) public view returns (uint256) {
    require(canonicalAsset[asset], "asset");
    address pair = canonicalPair[asset];
    require(pair != address(0) && factory.isPair(pair), "pair");
    require(pairFactory(pair) == expectedFactory, "factory");
    require(liquidity(pair) >= minLiquidity[asset], "thin");
    require(block.timestamp - lastGoodUpdate[asset] <= maxStaleness, "stale");
    uint256 price = robustMultiSourceOrTwap(asset); // sufficient history/cardinality
    require(price > 0 && price <= maxPrice[asset], "bounds");
    return amount * price / priceScale;
}
```

Additional mitigations: reject symbol/name-based LP detection and require explicit LP registry
verification; prohibit permissionless pair creation from feeding a consumer; require minimum
pool depth and canonical factory/pair; use routes with verified deep hops or independent price
sources; seed cumulative oracles only with a real observation history or require a multi-block
warmup; cap LTV, mint amounts, and strategy NAV changes; pause deposits/borrows when oracle
deviation exceeds a bound.

---

## False positives / kill criteria

- **Canonical, deep pair with identity checks:** the pair is from the expected factory,
  allowlisted, and deep enough that pushing it costs more than the maximum extraction.
- **Minimum liquidity enforced:** very small/created pairs revert or are ignored; verify whether
  the minimum is actually reachable by an attacker and whether the quote still moves within it.
- **Route is not attacker-controlled and all hops are deep:** fixed path does not imply
  vulnerability if every hop has real liquidity and the quote cannot be pushed profitably.
- **No value-moving consumer (for this valuation card):** a thin-pair quote used only for display
  or slippage hints is not a finding here. A direct logic/code exploit that does not need a
  consumer is covered by [`S09`](S09-logic-code-and-invariant-abuse.md).
- **Consumer rejects arbitrary assets/markets:** if only admin-allowlisted assets and pairs are
  accepted, an attacker cannot introduce a fake LP or new pair; still test the allowed pairs for
  depth/manipulation.
- **Oracle window/history makes atomic manipulation unprofitable:** verify actual cardinality,
  elapsed time, and live-reserve effects rather than assuming. Document as boundary only after
  testing.

---

## Boundary notes

- **TWAP on underlying price with live reserves in LP value:** `EV-02` shows that a fixed-window
  price average does not make the live reserve amount safe. Keep both the oracle/seed question
  and the reserve-skew question in the worksheet.
- **Symbol-based LP detection:** if an attacker cannot cause the consumer to call `valueOf` on
  an arbitrary address (asset list is admin-allowlisted), the symbol spoof path may not be
  reachable; check the market-asset onboarding path and whether anyone can add an asset/market.
- **Route quote with donation:** this is the intersection of S07 and
  [S05](S05-share-nav-donation.md). A route quote alone may be harmless; with a donated
  `balanceOf(strategy)` in `amountIn` and a NAV/cache consumer it becomes an atomic path.
- **External quote adapters:** if the adapter uses a robust, multi-venue, keeper-fresh quote
  with enforced liquidity, downgrade to a boundary and inspect its update/keeper assumptions
  before dismissing.
- **Cross-card combinations:** thin pair feeding an LP price (`S02`), a StableSwap quote
  (`S03`), CL pool (`S04`), or vault NAV (`S05`) all route through `S08` for payout and caps.
