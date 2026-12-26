# S04 — Concentrated-Liquidity `slot0` & Tick Valuation

**Core pattern:** A concentrated-liquidity vault, position manager, or oracle
values deposits/withdrawals, LP shares, or collateral using the pool's immediate `slot0`
(`sqrtPriceX96` and current tick) rather than a manipulation-resistant price or fair
proportional claim. A flash swap moves the pool price/tick; the vault mints too many shares
for a deposit (or overvalues existing shares as collateral), then the attacker restores the
price, redeems the shares for real assets, and repays the flash loan.

**Evidence shapes:** `EV-09`. See [`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

A concentrated-liquidity pool represents its instantaneous price as `sqrtPriceX96` and a
current tick. Positions hold liquidity over tick ranges, and the token amounts represented by
a given liquidity position depend on the current price/tick.

A typical vulnerable vault flow:

```text
deposit0, deposit1
  -> read pool.slot0().sqrtPriceX96
  -> price = sqrtPriceX96^2 * 1e36 / 2^192
  -> value deposit in token1 = deposit1 + deposit0 * price
  -> pool0, pool1 = getTotalAmounts()   // also values ranged positions at slot0
  -> poolValue = pool0 * price + pool1
  -> shares = depositValue * totalSupply / poolValue
```

When `withdraw(shares)` burns a pro-rata fraction of liquidity/positions and unused balances,
the withdrawal side returns the real underlying composition. That asymmetry is the opening:
share minting depends on the instantaneous `slot0` valuation, while redemption is
proportional to actual pool assets. Moving `slot0` relative to the vault's actual position
composition changes how many shares a deposit receives; after the price is restored, those
shares redeem for more than the deposit cost.

The same pattern appears when:

- an external LP-share price feed reads `slot0`/tick and is used as lending collateral;
- a position manager values an LP position with `slot0` for a payout or liquidation;
- a vault's `getTotalAmounts` / `_amountsForLiquidity` recomputes ranged position amounts at
  the current tick during deposit share calculation.

Note that `slot0` also changes during ordinary swaps, and the pool's actual token reserves
change with the swap. The attack requires the **vault's share mint formula** to misprice the
deposit relative to the realizable pool position after restoration—not merely that `slot0`
is readable.

---

## Valuation equations seen in source

```solidity
// Direct spot price conversion from the pool's current sqrt price.
(uint160 sqrtPrice, , , , , , ) = pool.slot0();
uint256 price = FullMath.mulDiv(
    uint256(sqrtPrice) * uint256(sqrtPrice),
    PRECISION,
    2 ** (96 * 2)
);

// Deposit shares (when existing totalSupply is non-zero).
uint256 depositValue = deposit1 + deposit0 * price / PRECISION;
(uint256 pool0, uint256 pool1) = getTotalAmounts();
uint256 poolValue = pool0 * price / PRECISION + pool1;
uint256 shares = depositValue * totalSupply / poolValue;

// Position amounts used in getTotalAmounts also read slot0.
// _amountsForLiquidity() -> LiquidityAmounts.getAmountsForLiquidity(
//     sqrtPriceX96, sqrtRatioAtTick(tickLower), sqrtRatioAtTick(tickUpper), liquidity)

// Withdrawal burns liquidity pro-rata and transfers unused balances pro-rata.
uint128 liqToBurn = positionLiquidity * shares / totalSupply;
```

Code signals: `slot0()`, `sqrtPriceX96`, `currentTick()`, tick-to-sqrt-ratio conversion,
liquidity-to-amount conversion, `getTotalAmounts`, range-position helpers (`getBasePosition`,
`getLimitPosition`), `deposit`, `withdraw`, `zeroBurn`, `rebalance`, deposit-proxy/clearance
wrapper, whitelist gate.

---

## Code signals

- `slot0()` read in the same function that computes `deposit` shares, `getTotalAmounts`, or an
  external LP valuation feed.
- Arithmetic of the form `sqrtPrice * sqrtPrice * 1e36 / 2^192` or `X96` price conversion
  without a TWAP/oracle check.
- Liquidity-to-amount conversion using current `slot0` inside `getTotalAmounts`.
- `deposit` calculates `shares = depositValue * totalSupply / poolValue` using the same
  spot-derived `price` in both numerator and denominator, while `withdraw` burns position
  liquidity pro-rata without `slot0`.
- A public/whitelisted proxy that lets arbitrary users call `deposit`/`withdraw` even if the
  vault itself has an access check.
- Slippage parameters (`inMin`, `outMin`, `amountMin`, `priceLimit`) applied only to minting
  liquidity or swap execution, not to the **share count**.
- Deposit caps (`deposit0Max`, `deposit1Max`, `maxTotalSupply`), cooldowns, rebalance timers,
  or pause flags; determine whether they actually bind the exploit size.
- `directDeposit` vs proxy paths, fee/zeroBurn ordering, and token0/token1 decimal handling.
- Position ranges (`baseLower/baseUpper`, `limitLower/limitUpper`), tick spacing, fee tiers,
  and pool liquidity distribution around the manipulated price.
- External consumer reading the vault share price from `slot0`/positions for borrow,
  liquidation, or reward payout.

---

## Invariant to test

> For any deposit/withdraw round trip at unchanged external prices and holdings, an attacker
> must not be able to mint more shares than the fair proportional claim by moving `slot0`
> and restoring it. Equivalently, the share-mint value must use a valuation that cannot be
> transiently changed to increase the attacker's pro-rata ownership of the pool's realizable
> assets beyond fees, slippage, and gas.

Also test the external-consumer variant: the value of LP shares used as collateral or for
liquidation must not change enough under a same-transaction `slot0` move to create
extractable borrowing or seizure value.

---

## Audit questions

1. Which exact path lets an attacker deposit/withdraw or use the vault's share price? Is the
   vault's `deposit`/`withdraw` callable directly, through a proxy/clearance contract, or only
   by a whitelisted address? If whitelisted, does the proxy expose the same operation?
2. Does deposit share calculation use immediate `slot0`, `currentTick`, or `getTotalAmounts`
   that internally uses `slot0`? Write the exact equation and identify every use of the
   current price.
3. Does withdrawal use a `slot0`-derived value or a pro-rata liquidity/unused-balance burn?
   If pro-rata, the asymmetry between spot-priced mint and proportional redeem is the key.
4. What are the active tick ranges and fee tier? How much liquidity must be crossed to move
   `slot0` by the required amount? Is the pool shallow, and can a flash swap move it within
   one block? What swap fees/slippage are incurred?
5. Are `deposit0Max`, `deposit1Max`, max supply, per-user caps, cooldowns, or pause controls
   active? Do they cap the extracted value below the manipulation cost?
6. Are `inMin`/`outMin` checks actually protecting share issuance, or only liquidity minting?
   Can the attacker pass zeros or choose a skewed deposit ratio to bypass them?
7. Does `zeroBurn`/fee collection or `rebalance` materially change balances before the share
   calculation? Are fees/rewards excluded or included in a way that can be amplified?
8. Are there decimals/scaling errors in the X96 price or token ordering that let a smaller
   price move create a larger share mispricing?
9. Is the vault share/LP token accepted elsewhere as collateral or reward value using the
   same `slot0`/position valuation? Check all consumers, not just internal deposit/withdraw.
10. Can the attacker repeat deposit/withdraw cycles in the same transaction? Each cycle may
    extract a smaller spread; fees, gas, and state changes (totalSupply, liquidity) determine
    the profitable range.

---

## Flash-loan attack sequence

### Route A — internal vault share mispricing

1. Pin the fork; record pool `slot0`, tick, liquidity by range, vault `totalSupply`,
   `getTotalAmounts`, deposit caps/access path, token balances, and flash sources.
2. Flash-borrow the pool token(s) needed for the swap and deposit.
3. Swap in the concentrated-liquidity pool to move `slot0`/tick to a price where the vault's
   deposit formula undervalues the deposit relative to the vault's real position value (or
   otherwise mints excess shares). Account for liquidity crossing and fees.
4. Call the public deposit path (direct or via proxy) with the appropriate token mix; verify
   that `inMin`/caps do not block the chosen size.
5. Reverse the price move (or swap in the other direction) to restore the pool valuation.
6. Redeem/withdraw the newly minted shares for the pro-rata underlying assets; realize assets
   and repay the flash loan plus all swap/withdraw fees.
7. If repeated cycles are profitable, test how many fit within gas/block limits and caps;
   assert final profit and no residual vault shares/debt.

### Route B — external collateral/oracle consumer

1. Acquire or mint vault shares at the honest price (or use existing shares).
2. Move `slot0`/tick so an external price feed that values the shares or the underlying pool
   reports a higher value.
3. Borrow against the inflated collateral, or trigger a liquidation/reward path that uses the
   manipulated value.
4. Restore the price if possible, repay flash liquidity, and evaluate bad debt/locked
   collateral using realizable prices.

### Route C — direct deposit at skewed price with no restore

1. If the vault's own `getTotalAmounts` / accounting is such that a one-way price move leaves
   the attacker's shares worth more in realizable assets, simulate deposit, withdraw, and
   actual token deltas without assuming a restore.
2. Model residual position risk and token composition honestly; do not mark LP shares at the
   manipulated `slot0` price.

---

## Economics

Let the vault hold realizable value `V` and supply `S`; the attacker deposits value `D` at a
spot-derived price. If the manipulation causes the mint to use an inflated denominator or
deflated deposit value, the attacker receives `s` shares that later redeem for `s / (S + s)`
of the restored pool value. The incremental gain is:

```text
gain = shares_received * restored_value_per_share
     − deposit_cost
     − unwind_cost
```

The full condition is:

```text
profit = realized_withdraw_value
       + value_of_any_borrow_or_liquidation_extraction
       + recovered_collateral
       − flash_principal_and_fee
       − swap_fees_and_price_impact_on_both_legs
       − vault_withdraw_fees
       − gas
       > 0
```

For concentrated liquidity, moving price across ticks can be cheap or expensive depending on
liquidity distribution. Do not linearize: simulate the exact pool swap on the fork, including
fee tier, tick crossing, and the vault's totalSupply/position state after `zeroBurn`. If the
attack relies on restoring the price, include both legs' fees and the price impact of the
attacker's own unwind. Sweep flash size, deposit amount, and target tick; find the profitable
range and break-even point.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function deposit(uint256 deposit0, uint256 deposit1) external returns (uint256 shares) {
    (uint160 sqrtPrice, , , , , , ) = pool.slot0();
    uint256 price = uint256(sqrtPrice) * uint256(sqrtPrice) * 1e36 / 2 ** 192;
    (uint256 pool0, uint256 pool1) = getTotalAmounts(); // also uses slot0

    uint256 depositValue = deposit1 + deposit0 * price / 1e36;
    uint256 poolValue = pool1 + pool0 * price / 1e36;
    shares = depositValue * totalSupply() / poolValue; // immediate spot price
}
```

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Validate the chosen oracle and bounds on the fork.
function deposit(uint256 deposit0, uint256 deposit1) external returns (uint256 shares) {
    require(!paused);
    uint256 fairPrice = robustTwapOrOraclePrice(); // TWAP with history/cardinality or independent oracle
    require(fairPrice >= minPrice && fairPrice <= maxPrice, "price bounds");
    uint256 spotPrice = currentSlot0Price();
    require(_absDiff(spotPrice, fairPrice) * SCALE / fairPrice <= maxDeviation, "spot deviation");

    (uint256 pool0, uint256 pool1) = getTotalAmounts(); // or internal NAV
    uint256 depositValue = deposit1 + deposit0 * fairPrice / SCALE;
    uint256 poolValue = pool1 + pool0 * fairPrice / SCALE;
    shares = depositValue * totalSupply() / poolValue;
    require(shares <= maxSharesPerDeposit, "cap");
}
```

Additional mitigations: enforce proportional deposits or charge a deposit fee; use a
manipulation-resistant NAV for share issuance and external LP collateral; cap deposit size,
total supply, and per-block share issuance; add a short lock/cooldown for shares used as
collateral; pause risky deposits during abnormal price/tick movement; and ensure `inMin` /
slippage checks cover the **share count**, not only pool mint parameters.

---

## False positives / kill criteria

- **Deposit/withdraw not permissionless:** if only a trusted keeper can deposit and no public
  proxy exposes it, an outside attacker cannot execute the round trip. Check all entry paths
  and upgrade/whitelist state at the fork.
- **Manipulation cost exceeds extraction:** pool depth/tick liquidity may make moving `slot0`
  expensive relative to the vault's deposit size or caps; simulate the exact swap and cap.
- **No asymmetry or no excess shares:** if `getTotalAmounts` and deposit pricing both use the
  same spot price with no position-composition mismatch, verify the actual share math; do not
  assume `slot0` alone is exploitable.
- **Caps/cooldowns bind:** max deposit, max supply, deposit token caps, or withdrawal delays
  can reduce profit below cost or prevent same-transaction realization.
- **Share price is not consumed:** an internal deposit/withdraw path with no profitable round
  trip and no external consumer is not a finding.
- **Spot deviation guard blocks the move:** a meaningful TWAP/deviation check may make the
  required price move revert or cost more than extraction.

---

## Boundary notes

- **Concentrated-liquidity pool variants:** the field may be `slot0` + `sqrtPriceX96` or a
  `globalState` / `price` equivalent. Match the actual pool interface and tick math.
- **TWAP observations:** a concentrated-liquidity pool with a long, well-populated TWAP is a
  boundary if the consumer uses that TWAP rather than `slot0`; check cardinality, observation
  history, and spot fallback.
- **Read-only reentrancy / callbacks:** if a vault or oracle reads positions during a pool
  swap/mint/burn callback, include only when the transient valuation is the extraction path.
- **Fee/reward accounting:** pending fees or protocol fee recipients may change the economics;
  verify whether `zeroBurn` transfers fees before share calculation and whether fee growth can
  be captured by a transient depositor.
