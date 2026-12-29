# S02 — Reserve-Derived LP Valuation

**Core pattern:** An LP token, pool share, or strategy position is valued from live pair
reserves and LP total supply (often via `sqrt(r0 * r1)` or `reserve0 * price0 + reserve1 *
price1`). The attacker changes reserves or supply—by swapping, adding/removing liquidity,
or donating tokens to the pair—so the LP price used as collateral, NAV, or reward value
moves. The distorted LP value is consumed by a lending market, share redemptor, strategy, or
reward minter.

**Evidence shapes:** `EV-02`, `EV-03`, `EV-05`, `EV-10`. See
[`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

A constant-product LP token represents a pro-rata claim on pair reserves. There are two
common valuation forms:

```
value-based:  lpPrice = (reserve0 * price0 + reserve1 * price1) / lpTotalSupply
geometric:    lpPrice = 2 * sqrt(reserve0 * reserve1) * sqrt(price0 * price1) / lpTotalSupply
```

Both read **live reserves** (and often `totalSupply`) as valuation inputs. Even when
`price0`/`price1` are robust TWAPs or independent feeds, the reserve and supply terms are
not automatically robust:

- A direct token transfer to the pair increases reserves without minting LP tokens; a
  `sync`-style call (or any path that reads `balanceOf(pair)`) makes the inflated reserves
  visible.
- Adding/removing unbalanced liquidity changes reserve composition and supply; the
  resulting `value/supply` can deviate from the attacker's cost to mint/burn.
- A one-sided-pool formula such as `2 * token.balanceOf(pool) * price / totalSupply` only
  reads one balance; a direct donation or accounting mismatch moves it directly.
- If the LP token is accepted as collateral or counted in a strategy NAV, the inflated
  price can increase borrow power, reward payout, or share redemption value.

The key distinction: **a TWAP on the underlying asset prices does not make a live-reserve
LP price safe.** The manipulable factor is the reserves/supply leg, not only the asset
price leg.

---

## Valuation equations seen in source

1. **Live-reserve sum with TWAP/consult asset legs** (`EV-02`):

   ```
   pair = factory.getPair(tokenA, tokenB)
   (reserveA, reserveB) = pair.getReserves()
   priceAssetA = oracleA.consult(tokenA, reserveA)
   priceAssetB = oracleB.consult(tokenB, reserveB)
   lpPrice = (priceAssetA + priceAssetB) * 10**lpDecimals / lpToken.totalSupply()
   ```

   Code signals: LP-oracle factory/instance `getUnderlyingPrice`, `consult`, and LP price
   calculation helpers.

2. **Geometric reserve/supply formula** (`EV-05`):

   ```
   sqrtR = sqrt(reserve0 * reserve1)
   sqrtP = sqrt(price0 * price1)
   lpPrice = 2 * sqrtR * sqrtP / lpToken.totalSupply()
   ```

   Code signals: a feed view (`latestAnswer()`) reading `pair.getReserves()` and
   `pair.totalSupply()`.

3. **Reward/asset value function** (`EV-03`):

   ```
   sqrtK = sqrt(reserve0 * reserve1) / totalSupply
   fairPrice = sqrtK * 2 * sqrt(token0Price) * sqrt(token1Price)
   value = fairPrice * amount / 1e18
   ```

   Also contains an `unsafeValueOfAsset`-style branch that values LP linearly from the
   wrapped-native-side reserve:

   ```
   valueInNative = amount * reserveWrappedNative * 2 / totalSupply
   ```

   and a non-LP branch using `reserve * amount / reserveOther`. Both read live reserves.

4. **One-sided pool balance formula** (`EV-10`):

   ```
   lpPrice = token.balanceOf(pool) * 2 * externalPrice / pool.totalSupply()
   ```
   Code signals: a pool-balance LP price getter using one side's `balanceOf` and LP
   `totalSupply`.

---

## Code signals

- `getReserves()` / `getReserves()` tuple unpacking in a price getter or share-price
  function.
- `pair.totalSupply()` or `pool.totalSupply()` combined with reserve/balance reads.
- `sqrt`, full-precision `mulDiv`, and square-root invariant formulas used to compute LP
  price.
- `token.balanceOf(pool)` or `IERC20(lp).balanceOf(...)` in a current-price formula.
- LP-token detection by symbol/name or explicit LP asset registry, followed by reserve
  reads.
- LP price consumed by `getUnderlyingPrice`, `latestAnswer`, `getPrice`, `valueOfAsset`,
  collateral LTV, strategy `investedUnderlyingBalance`/`totalHoldings`, or reward
  calculation.
- Absence of: canonical-pool check, minimum liquidity, supply cap, reserve sanity bounds,
  donated-balance exclusion, or check that `totalSupply > 0`.

---

## Invariant to test

> LP price must equal a defensible, non-inflatable value of the LP's realizable claim, and
> moving reserves/supply within one transaction must not let the attacker extract more
> value from the consumer than the manipulation plus fees/slippage cost.

Test all three mutation routes independently:

1. **Direct donation** to the pair/pool (if the formula reads `balanceOf` or syncs reserves).
2. **Unbalanced liquidity mint/burn** (changes reserves and total supply).
3. **Underlying price leg** if it is spot/TWAP-short or thin (`S01`/`S07`).

---

## Audit questions

1. Is the LP token used as collateral, counted in a vault/strategy NAV, or used to mint
   rewards? What is the consumer equation and maximum extractable amount?
2. Does the LP price read live reserves and/or `totalSupply`? Is the reserve read from
   `getReserves()` (stale until sync) or `balanceOf(pair)` (immediately reflects donation)?
3. Does the formula use both reserves or only one side? Is there a `2 *` factor or a
   one-sided balance assumption? What happens if the pool is single-sided or imbalanced?
4. Are the underlying asset prices independent, TWAP, or spot? Even if robust, can the
   reserve leg be donated/skewed?
5. Is the pair canonical/allowed and deep? Can an attacker create a new pair for the same
   LP asset or choose a route? (See `S07`.)
6. What liquidity/supply caps, collateral caps, or LTV haircuts apply? Does a cap constrain
   only mint/deposit but not reserve donation or a second consumer?
7. Can the attacker acquire LP shares before manipulation (mint or buy), use them as
   collateral/redeem, and recover part/all of the manipulation cost? What fraction of LP
   supply can they hold transiently?
8. Is there a check that `totalSupply > 0`, reserves are nonzero, and the resulting price is
   within sane bounds?

---

## Flash-loan attack sequence

### Route A — donation to inflate LP value

1. Pin fork; record reserves, LP total supply, consumer LTV/caps/liquidity.
2. Flash-borrow the pair token (or acquire LP shares first if needed).
3. **Pre-position** LP shares if the consumer requires LP collateral/receipt: mint/buy LP
   before the donation (or use existing LP).
4. **Donate** tokens directly to the pair/pool (and call any `sync`/`skim`-style function
   the valuation path requires so reserves reflect the transfer).
5. **Trigger consumer:** borrow against inflated LP collateral, redeem/mint shares, or claim
   reward whose value uses the LP price.
6. **Realize:** sell/borrow assets; if possible, redeem/burn LP shares to recover the
   donation share (only if not locked as collateral and still profitable).
7. **Unwind/repay:** repay flash loans and fees; value any locked LP or leftover tokens at
   realizable prices; assert profit.

### Route B — unbalanced liquidity / supply change

1. Flash-borrow both pair tokens (or one side + swap).
2. Add/remove liquidity so the reserves/supply ratio used by the LP oracle moves in the
   profitable direction; account for mint/burn fees and invariant changes.
3. Trigger the consumer while the LP price is distorted.
4. Remove liquidity / reverse the skew as allowed; realize profit; repay flash loans.

### Route C — manipulate the asset leg inside the LP price

1. Borrow the token or the LP; move the underlying pair price (see `S01`) where the asset
   price leg comes from a live pool.
2. Trigger the LP-priced consumer; unwind and repay.

---

## Economics

For a sum-of-reserves LP price:

```
lpPrice = (r0 * p0 + r1 * p1) / S
```

If the attacker donates `D` units of token0 with external price `p0`, supply unchanged:

```
ΔlpPrice = D * p0 / S
value gain on attacker's s LP shares = (s / S) * D * p0   (marked at external price)
```

If those shares are collateral with effective LTV `L` and the attacker can borrow without
repaying (bad debt), incremental borrow power is approximately:

```
Δborrow = L * (s / S) * D * p0
```

Donation cost is `D * p0`, but the donation may be partially recoverable by redeeming the
attacker's LP share after the borrow/locked period. The attack is economically plausible
only when the consumer values the LP above realizable value, the attacker controls a large
enough share / amplification factor, or the donation is recoverable and leaves bad debt:

```
net = extracted_borrow_or_reward
      + recoverable_donation_or_collateral_value
      − flash_fee − swap/LP fees − slippage
      − unrecovered_donation − locked_collateral_cost − gas
      > 0
```

For geometric formulas, donation changes the reserve product:

```
new lpPrice / old lpPrice = sqrt((r0 + D0) * (r1 + D1) / (r0 * r1))
```

For unbalanced liquidity, simulate the exact mint/burn math and fee growth at the fork
block; do not approximate with a linear price change. For the one-sided formula, the
sensitivity is simply `ΔlpPrice = 2 * p * D / S`.

Always compute the **consumer's actual payout delta** (LTV × collateral delta, or reward
mint delta, or share redemption delta), not just the oracle price delta.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not a reproduction of deployed code.
function lpPrice(address lp) public view returns (uint256) {
    (uint256 r0, uint256 r1,) = IPair(lp).getReserves();
    (uint256 p0, uint256 p1) = assetPrices(); // may be robust/TWAP
    return (r0 * p0 + r1 * p1) * 1e18 / IPair(lp).totalSupply();
}
```

Problems: live reserves, no donation resistance, no canonical/liquidity bound, no supply
check; the reserve term is manipulable even if `p0/p1` are robust.

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Choose the mechanism that matches the LP's actual
// realizable exit value and attacker cost model.
function lpPrice(address lp) public view returns (uint256) {
    require(allowedLp[lp], "lp");
    require(totalSupply(lp) > minSupply, "supply");
    require(liquidity(lp) >= minLiquidity, "liquidity");
    uint256 nav = protocolInternalNav(lp); // donation-resistant accounting
    uint256 price = nav * 1e18 / totalSupply(lp);
    require(price <= maxPrice, "cap");
    return price;
}
```

Other mitigations: use internal accounting that does not count unsolicited token balances,
snapshot/rate caps around share prices, cap LTV/liquidity per LP, require minimum pool
depth/canonical factory, and model share price with manipulation-resistant exit value.

---

## False positives / kill criteria

- **LP price is informational only:** no consumer, collateral, reward, or redemption uses it.
  For this valuation card that is a rejection; a direct logic/accounting exploit in the LP
  mint/burn/redeem or pool entrypoint is still covered by
  [`S09`](S09-logic-code-and-invariant-abuse.md).
- **Donation is unrecoverable and consumer cap is low:** `L * (s/S) < 1` and no bad-debt
  or accounting amplification; quantify and reject.
- **Supply concentrated such that attacker cannot acquire LP shares** or LP is locked/
  non-transferable and cannot be minted atomically; check live state.
- **Formula already ignores live balances** and uses internal accounting with supply caps,
  or balances only independent token prices with no reserve/supply term; re-check the
  actual source.
- **Manipulation cost > maximum extractable:** check deep pool depth, lockups, LTV,
  supply caps, and realizable exit prices.

---

## Boundary notes

- A 1-hour TWAP on `price0/price1` is not sufficient if `reserve0/reserve1` remain live;
  classify as S02 + S01/boundary, not "safe TWAP".
- For a one-sided pool balance formula (`EV-10`), the manipulation is a direct donation or
  balance accounting mismatch; see [S05](S05-share-nav-donation.md).
- If the LP is valued by a strategy using `calc_withdraw_one_coin`, see [S03](S03-curve-stableswap-valuation.md)
  and [S05](S05-share-nav-donation.md); the quote and donation paths combine.
- For thin/attacker-created pairs, see [S07](S07-thin-pairs-and-route-quotes.md).
