# S01 — AMM Reserves & Spot Quotes

**Core pattern:** A value-moving consumer uses a price, quote, or asset value derived from
live constant-product pair reserves, a DEX router quote, or a DEX-derived feed. The attacker
moves the reserve ratio/quote with a swap or liquidity change, triggers the consumer at the
distorted value, and unwinds.

**Evidence shapes:** `EV-02`, `EV-03`, `EV-05`, `EV-07`, `EV-08` (boundary), `EV-10`
(boundary). See [`../SOURCES.md`](../SOURCES.md) for the evidence mapping.

---

## Mechanism

The pool reserves `(r0, r1)` define instantaneous relative prices and buy/sell quotes:

```
spot price of token0 in token1 ≈ r1 / r0
amountOut = fee_adjusted(rIn, rOut, amountIn)   // router.getAmountsOut / pair quote
```

A consumer that converts a token balance or collateral amount to value using this quote
trusts a number that any trader can move within one transaction. The attack is not the
swap profit itself; it is the **consumer payout** (borrow, redeem, reward mint, liquidation,
swap check, NAV) that uses the distorted quote.

The same failure appears when the DEX quote is wrapped:

- an LP-token price reads live `getReserves()` and `totalSupply()` while asset prices may be
  independent/TWAP (`EV-02`);
- an asset value function uses the pair reserve ratio directly (`EV-03`);
- a feed calls a DEX/kiosk-style `current(tokenIn, amountIn, tokenOut)` and multiplies by
  another feed (`EV-05`);
- a strategy values a donated token balance through `router.getAmountsOut(amountIn, path)`
  (`EV-07`).

---

## Valuation equations seen in source

1. **Reserve-ratio conversion:**
   ```
   value = reserve_out * amountIn / reserve_in
   ```
   (orientation depends on `token0`/`token1`; check branches for reversed ordering).

2. **Router route quote:**
   ```
   value = router.getAmountsOut(amountIn, path)[path.length - 1]
   ```
   No TWAP, no liquidity bound; `amountIn` can include directly donated tokens.

3. **DEX-derived feed wrapper:**
   ```
   feedPrice = current(tokenIn, 1e18, tokenOut) * externalFeedPrice / feedScale
   ```
   The `current` quote is the manipulable leg; the external feed does not neutralize it.

4. **Reserve leg inside LP value:**
   ```
   lpValue = f(getReserves(), externalPrices, totalSupply)
   ```
   See [S02](S02-reserve-derived-lp-valuation.md); the reserve read is also an S01 input.

---

## Code signals

Look for any consumer or oracle path containing:

- `getReserves()`, `token0()`, `token1()`, `totalSupply()` of a pair;
- `getAmountsOut`, `getAmountIn`, `quote`, `getAmountOut`, `swapExactTokensForTokens`
  used in a **view/valuation** path;
- `current(tokenIn, amountIn, tokenOut)` or `latestAnswer()` wrapping a DEX quote;
- `factory.getPair(...)`, `pairFor(...)`, configured route arrays, or pair-token mappings;
- value functions that branch on symbol-based LP-token detection (e.g., matching an LP
  symbol string) and read reserves;
- `reserve0`, `reserve1` arithmetic in share price, collateral value, reward calculation,
  or strategy `totalHoldings`;
- missing liquidity/depth checks, missing TWAP or cumulative-price checks, or no sanity
  bounds on the resulting price.

Pair with [S07](S07-thin-pairs-and-route-quotes.md) when the pair is shallow, creatable, or
the route is fixed; pair with [S08](S08-valuation-consumers.md) for the payout function.

---

## Invariant to test

> The consumer's valuation input cannot be changed enough, within one transaction (or at
> acceptable multi-block cost), to make the attacker's extractable value exceed the
> manipulation cost, fees, slippage, and unrecoverable residual inventory.

A safe integration either:

- uses a price formed outside the manipulable pool with sufficient depth/time, or
- makes the manipulation expensive relative to the consumer's payout, or
- caps/snapshots the valuation and checks liquidity/identity so the attacker cannot move it
  through a cheap or attacker-chosen pair.

---

## Audit questions

1. Which exact function moves value, and what is its recognized-value formula? Write it from
   code, not from the oracle's name.
2. Does the valuation read `getReserves`, `getAmountsOut`, a pair balance, or a DEX-derived
   feed? Is there any independent leg, and does it dominate the manipulable leg?
3. Which pool/pair is used? Is it canonical/allowed, or can the attacker create/choose a
   pair through a permissionless factory or arbitrary path?
4. What is the pool's live depth at the fork block? How much capital moves the quote by the
   needed percentage? Does a flash swap or flash loan provide it?
5. Is the quote used directly as a price, or combined with a time average? If time-averaged,
   check window, cardinality/history, spot fallback, update cadence, and whether the current
   block's price can enter the average.
6. Is the consumer long or short the manipulated price? For borrowing, check LTV/collateral
   factor; for redemption/reward, check direction and mint/burn formula.
7. What caps, supply limits, liquidity limits, or allowlists apply, and do they cover every
   path that reads the same input?
8. Can the manipulation be unwound before repaying the flash loan, and what is the cost of
   the round trip (fees + slippage + gas)?

---

## Flash-loan attack sequence

1. **Pin fork state** and record pair reserves, total supply, consumer oracle config, LTV/
   caps, and available flash liquidity.
2. **Borrow** the input token or the target asset via a V2/V3/Balancer/Aave-style flash
   facility.
3. **Push the pair** with a swap (or add/remove liquidity) so the quote moves in the
   direction that increases the consumer payout.
4. **Trigger the consumer** at the distorted quote: borrow, redeem shares, mint reward,
   liquidate, or execute the guarded swap.
5. **Realize value** in a deep venue or against protocol liquidity.
6. **Unwind** the pair move if possible; repay flash loan + fees; value any residual tokens
   at realizable prices.
7. **Assert** repayment and profit after all fees, plus no residual debt/locked collateral.

If a pool has a single-sided LP/quote path (`balanceOf(pool) * 2 * price / supply`), see
[S02](S02-reserve-derived-lp-valuation.md) and [S05](S05-share-nav-donation.md); direct
donation may replace the swap as the manipulation step.

---

## Economics

Let the manipulator move the consumed quote from `p0` to `p1` and let the consumer extract
`E(p1)` in value. Required condition:

```
profit = E(p1) − E(p0) + value_of_recovered_manipulation_position
         − flash_principal − flash_fee
         − swap_fees_and_slippage
         − donation_or_locked_cost
         − gas
         > 0
```

For a constant-product pool with fee-free approximation, moving spot price from `P0` to
`P1` changes reserves to:

```
x1 ≈ sqrt(k / P1),   y1 ≈ sqrt(k * P1),   where k = x0 * y0
required input ≈ |x1 − x0| (or |y1 − y0| depending on direction)
```

Fees increase required input and grow `k`; use the actual pool math/router quote at the fork
block. The key comparison is **marginal manipulation cost vs. marginal extraction**:
maximize profit over manipulation size `d`:

```
max_d [E(p(d)) − cost_to_move_and_unwind(d) − fees(d)]
```

Do not value recovered collateral or minted reward tokens at the manipulated price; use
the price at which you can actually sell/redeem them after the target state changes.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not a reproduction of any deployed code.
function valueOf(address asset, uint256 amount) public view returns (uint256) {
    (uint112 r0, uint112 r1,) = pair(asset).getReserves();
    // No canonical-pair check, no liquidity bound, no TWAP.
    return amount * (token0 == asset ? r1 : r0) / (token0 == asset ? r0 : r1);
}
```

**Safer shape (when a market price is truly required)**

```solidity
// Illustrative pseudocode. This is only safe if the chosen venue/window is
// actually deep and manipulation-resistant for the asset and size.
function valueOf(address asset, uint256 amount) public view returns (uint256) {
    require(allowedVenue[asset][venue], "venue");
    require(liquidity[asset] >= minLiquidity, "thin");
    uint256 twap = consultTwap(asset, TWAP_WINDOW);      // sufficient history/cardinality
    require(twap > 0 && twap <= maxPrice, "bounds");
    return amount * twap / priceScale;
}
```

Alternative safer designs: independent multi-source oracle, protocol-internal accounting
with donation-resistant share pricing, canonical pool allowlist plus minimum liquidity,
or caps/limits that make manipulation unprofitable.

---

## False positives / kill criteria

- **No value-moving consumer (for this valuation card):** a view quote that no contract trusts is
  informational. A direct logic/code exploit in the protocol entrypoint itself is covered by
  [`S09`](S09-logic-code-and-invariant-abuse.md).
- **Unprofitable depth:** moving the canonical pool enough to change payout costs more than
  the maximum extractable value (including fees and exit liquidity).
- **No atomic path and no staged path:** e.g., consumer uses a long TWAP with real
  observation history and no spot fallback; document as boundary, not core.
- **Access control / whitelist / pause** blocks the manipulation or consumer path—still
  check whether another path or market bypasses the guard.
- **Quote is only used for display, health-factor warnings, or slippage hints** while the
  actual settlement uses an independent price.

---

## Boundary notes

- A 1-hour TWAP wrapped around a live-reserve LP price is **not automatically safe**: the
  LP's reserve component may still be live (`EV-02`). Check which factor is averaged and
  which is spot.
- A DEX-derived feed multiplied by an independent feed (`EV-05`) remains manipulable on the
  DEX leg unless the DEX leg has its own robust formation/liquidity.
- A short keeper-updated TWAP (`EV-10`, e.g., a 10-second update period) may be predictably
  updatable; evaluate update cadence and whether current state can be captured before an
  update.
