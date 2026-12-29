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
  the current tick during deposit share calculation;
- a consumer uses the distorted `slot0` quote to **deploy protocol-owned or treasury-held
  tokens** into an LP position, swap, buy, or rebalance. The attacker's own minted position may
  be locked or irrelevant; the payout is the protocol-owned asset now sitting in the pool/vault
  at a price the attacker can trade against after restoring or reversing the price.

Note that `slot0` also changes during ordinary swaps, and the pool's actual token reserves
change with the swap. The attack requires the consumer's use of `slot0` to misprice value
relative to the realizable pool position after restoration—not merely that `slot0` is readable.

**Receipt lock vs value lock:** a lock, vesting schedule, or cooldown on the attacker's minted
LP/NFT or shares only blocks redeeming that receipt. It does not make the attack non-atomic if
the consumer spent protocol-owned assets or deposited inventory into the pool/vault at the
distorted quote and the attacker can acquire that value by reversing the price move or trading
against the resulting pool/vault state. Test the path while abandoning the receipt and value the
receipt at zero or its realizable residual.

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
   one block? What swap fees/slippage are incurred? Do not stop at the first initialized
   liquidity wall; simulate cost and extractable value across initialized ranges and gaps until
   a real cap binds or marginal profit turns negative.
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
11. When the consumer reads distorted `slot0`, which protocol-owned or third-party assets does
    it spend, deposit, or move, and where do they land? If the attacker's minted NFT/shares are
    locked, can those protocol-originated assets be acquired by reversing the swap or trading in
    another market without redeeming the receipt? Trace all token balance deltas across
    protocol, pool/vault, other users, and attacker.
12. What is the pool and exit-market state **after** the consumer trigger? Does the trigger add
    or remove inventory that becomes the attacker's exit liquidity? Record the post-trigger
    balances and price impact rather than bounding extraction by pre-attack pool depth.

---

## Flash-loan attack sequence

### Route A — internal vault share mispricing

1. Pin the fork; record pool `slot0`, tick, liquidity by range, vault `totalSupply`,
   `getTotalAmounts`, deposit caps/access path, token balances, venue inventory for both pool
   tokens (flash and exit), and post-trigger balances expected from the consumer call.
2. Flash-borrow the pool token(s) needed for the swap and deposit.
3. Swap in the concentrated-liquidity pool to move `slot0`/tick to a price where the vault's
   deposit formula undervalues the deposit relative to the vault's real position value (or
   otherwise mints excess shares). Account for liquidity crossing and fees; sweep target ticks
   across initialized ranges and gaps, not only up to the first liquidity wall.
4. Call the public deposit path (direct or via proxy) with the appropriate token mix; verify
   that `inMin`/caps do not block the chosen size. Record token deltas across protocol,
   pool/vault, other users, and attacker—including any protocol-owned assets the consumer
   spends or deposits at the distorted quote.
5. Reverse the price move (or swap in the other direction) to restore the pool valuation. If
   the consumer deposited protocol-owned assets into the pool, acquire that post-trigger
   inventory as part of the reverse trade.
6. Redeem/withdraw the newly minted shares only if they are unlocked and that path is better.
   Otherwise abandon a locked receipt and realize value through the reverse swap/pool/market;
   repay the flash loan plus all swap/withdraw fees.
7. If repeated cycles are profitable, test how many fit within gas/block limits and caps;
   assert final profit and no residual vault shares/debt. For staged cycles, model external
   arbitrage/fair-price restoration and a single attacker under global restrictions.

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

### Route D — protocol-owned asset deployment with a locked/irrelevant receipt

1. Identify whether the consumer reads `slot0` to spend, deposit, swap, or mint LP using
   protocol-owned or treasury-held tokens at the attacker-influenced quote.
2. Flash-borrow the asset(s) needed to move `slot0` to the quote where the consumer transfers
   too many protocol assets or accepts too little attacker value; trigger the consumer and
   record every token delta across protocol, pool/vault, and attacker.
3. Do not require withdrawing/claiming the minted receipt. Reverse the swap or trade in the
   post-trigger pool/market to acquire the protocol-originated assets, then unwind and repay.
4. Value any locked receipt at zero or its realizable residual and include that cost. Measure
   post-trigger exit liquidity and sweep target ticks across initialized ranges until a real
   cap binds or marginal profit turns negative.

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
       + value_of_protocol_assets_acquired_from_pool_or_market
       + recovered_collateral
       + residual_value_of_locked_receipt
       − attacker_deposit_and_fees
       − flash_principal_and_fee
       − swap_fees_and_price_impact_on_both_legs
       − vault_withdraw_fees
       − gas
       > 0
```

If the minted position/shares are locked or the consumer spends protocol-owned assets, do not
require `withdraw`/`redeem` to realize value. Replace `realized_withdraw_value` with the
realizable value of protocol-originated assets acquired from the post-trigger pool/vault/market
plus any direct payout; value the abandoned locked receipt at zero or its realizable residual.

For concentrated liquidity, moving price across ticks can be cheap or expensive depending on
liquidity distribution. Do not linearize: simulate the exact pool swap on the fork, including
fee tier, tick crossing, and the vault's totalSupply/position state after `zeroBurn`. The first
initialized liquidity boundary changes marginal cost; it is not a hard ceiling. Measure exit
liquidity after the consumer trigger, since the consumer may itself add inventory to the pool.
If the attack relies on restoring the price, include both legs' fees and the price impact of
the attacker's own unwind. Sweep flash size, deposit amount, and target tick across initialized
ranges; find the profitable range and break-even point.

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
  can reduce profit below cost. A lock/cooldown on the attacker's minted receipt alone is not a
  kill criterion if protocol-owned assets were deployed at the distorted quote and can be
  acquired through a reverse swap or post-trigger market; only treat it as blocking when every
  realization path requires the locked receipt.
- **Share price is not consumed:** for this valuation card, an internal deposit/withdraw path
  with no profitable round trip and no external consumer is not a finding. If deposit/withdraw
  itself has a logic, accounting, rounding, or callback bug that moves value, evaluate it under
  [`S09`](S09-logic-code-and-invariant-abuse.md).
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
