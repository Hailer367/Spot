# S03 — StableSwap / Curve-Style Pool Valuation

**Core pattern:** A consumer values an LP token, strategy holding, receipt, or collateral using
StableSwap-style pool state: internal `balances`, a swap quote (`get_dy`), a one-coin
withdrawal quote (`calc_withdraw_one_coin`), `get_virtual_price`, or `lp_price`. Some of
these functions are invariant-based and relatively resistant to a simple swap; others move
directly with pool imbalance, LP supply, donations, or wrapped strategy accounting. The attack
is to move the **specific quote the consumer trusts** and monetize the misvaluation through a
value-moving path.

**Evidence shapes:** `EV-01`, `EV-05`, `EV-07`, `EV-10`. See
[`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

StableSwap pools hold several coins with internal accounting (`balances(i)`) and a pool LP
token. Common valuation reads are not equivalent:

| Read | What it measures | Typical manipulation sensitivity |
|---|---|---|
| `get_virtual_price()` | Invariant value per LP token, usually monotonic from fees | Less sensitive to ordinary swaps, but check donations, admin balances, read-only reentrancy, base-pool/meta-pool composition, rate oracles, and wrappers |
| `lp_price()` | LP price exposed by a metapool or wrapper | May depend on base pool virtual price, pool balances, rate providers, or LP supply; verify its actual formula |
| `calc_withdraw_one_coin(lpAmount, i)` | Simulated one-sided exit into coin `i` | Moves with pool imbalance, fees, and exit size; a skewed pool makes the quote diverge from fair value |
| `get_dy(i, j, dx)` | Simulated swap output | Directly depends on live balances and swap size; same family as an AMM route quote |
| `balances(i)` | Internal balance of coin `i` | Moves with swaps/liquidity changes; donations only count if the pool or a wrapper reads actual token balance or syncs accounting |

Two wrappers are especially common:

1. **Vault/strategy NAV wrapper.** A strategy holds gauge/staked LP tokens and reports its
   underlying value as `calc_withdraw_one_coin(lpBalance, i)` (or `lpBalance * virtualPrice
   / scale`). The vault then converts that NAV into share price and mints/burns shares at that
   price. Skewing the pool changes the strategy's reported underlying value even though the
   strategy's actual LP claim did not change.
2. **Lending/fair-price wrapper.** An oracle reads `balances(0/1)`, combines them with
   external prices to compute a fair LP price, and compares it with `lp_price()` (sometimes
   switching at a deviation threshold). The balance-derived fair price is movable through
   pool imbalance; the threshold controls whether and when the manipulated leg wins.

A direct donation to a StableSwap pool is **not automatically** counted: many pools use
internal `balances` rather than `token.balanceOf(pool)`. Verify the exact read path. Direct
donations to a **strategy or vault wrapper** that later values raw token balances are a
different, often easier, path (see [S05](S05-share-nav-donation.md)).

---

## Valuation equations seen in source

1. **One-coin exit quote feeding vault share price** (`EV-01`):

   ```solidity
   // Strategy reports invested underlying via a one-coin StableSwap quote.
   invested = quote.calc_withdraw_one_coin(gaugeBalance, coinIndex) + idleUnderlying;

   // Vault share price and mint/burn use that reported balance.
   pricePerShare = underlyingUnit * (vaultCash + invested) / shareTotalSupply;
   sharesMinted  = depositAmount * underlyingUnit / pricePerShare;
   assetsOut     = sharesBurned * pricePerShare / underlyingUnit;
   ```

   Code signals: `calc_withdraw_one_coin`, `investedUnderlyingBalance`,
   `getPricePerFullShare`, `underlyingBalanceWithInvestment`, `_deposit`, `withdraw`.

2. **Direct virtual-price feed** (`EV-05`):

   ```solidity
   function latestAnswer() public view returns (uint256) {
       return pool.get_virtual_price();
   }
   ```

   A feed may return `get_virtual_price()` directly or feed it into an LP/receipt price. Check
   whether the pool is canonical, whether its virtual price can be transiently distorted, and
   whether an outer vault or lending market multiplies it by another manipulable factor.

3. **Balance-derived fair LP price compared with `lp_price()`** (`EV-10`):

   ```solidity
   K = balance0 * balance1;
   P = price0 / price1;
   fp0 = sqrt(K / P);
   fp1 = sqrt(K * P);
   fairPrice = (fp0 * price0 + fp1 * price1) / lpToken.totalSupply();
   marketLpPrice = pool.lp_price() * price0 / scale;

   // Use fairPrice only when it deviates from marketLpPrice by >= threshold (e.g. 5%).
   price = abs(fairPrice - marketLpPrice) >= threshold
       ? fairPrice
       : marketLpPrice;
   ```

   Both branches must be examined: the pool-balance branch moves with pool imbalance, and the
   `lp_price()` branch may itself depend on manipulable base-pool state.

4. **Virtual price inside strategy holdings** (`EV-07`):

   ```solidity
   lpValue = gaugeBalance * pool.get_virtual_price() / LP_PRICE_DENOMINATOR;
   totalHoldings = lpValue + stableBalances + rewardBalancesValuedByRouteQuote;
   assetPrice = totalHoldings / tokenSupply; // then cached/rebase consumer
   ```

   Here the virtual-price term may be only one component. Reward-token balances and route
   quotes are separate S01/S05/S07 vectors and can dominate the valuation.

---

## Code signals

- `balances(uint256)`, `balances(int128)`, `get_dy(...)`, `calc_withdraw_one_coin(...)`,
  `get_virtual_price()`, `lp_price()`, `price_oracle()`, `get_p()`, `A()`, `fee()`.
- `calc_withdraw_one_coin(gauge.balanceOf(strategy), index)` used inside
  `investedUnderlyingBalance`, `totalHoldings`, `convertToAssets`, `latestAnswer`, or
  `getPrice`.
- `get_virtual_price()` returned directly from a price feed or multiplied by a token price
  and used in lending collateral, vault share price, or reward calculations.
- `balances(0)` / `balances(1)` arithmetic with external prices and `totalSupply`.
- Metapool/base-pool nesting (`pool.lp_price()`, base pool virtual price, `rates`,
  `stored_rates`, `price_scale`) and rate providers.
- Read-only calls made during liquidity removal/callback windows that consume pool state.
- Deposit guards or checkpoints (tolerance checks, price checkpoints, snapshot timestamps,
  deviation thresholds) — check direction, threshold, freshness, and whether every entry/exit
  path is covered.
- Any consumer that reads the value: vault mint/redeem, lending oracle/LTV/liquidation, reward
  minter, strategy rebalance, stablecoin rebase, index join/exit.

Pair with [S05](S05-share-nav-donation.md) when a vault/strategy wraps the quote, [S07](S07-thin-pairs-and-route-quotes.md)
when the quote or reward route is shallow, and [S08](S08-valuation-consumers.md) for the
payout path.

---

## Invariant to test

> For every StableSwap-derived value consumed by a value-moving function, changing pool
> balances, LP supply, or the relevant quote within one transaction must not let the attacker
> extract more value than the manipulation cost, swap/withdraw fees, slippage, flash fee, and
> any locked or unrecovered position.

Also test the **non-reactive** case: if the consumer uses `get_virtual_price()`, verify whether
the pool's virtual price actually changes under the proposed manipulation at the fork block;
do not assume every StableSwap function is equally manipulable.

---

## Audit questions

1. Which exact StableSwap function is consumed: `calc_withdraw_one_coin`, `get_dy`,
   `balances`, `get_virtual_price`, or `lp_price`? Write its formula from the pool/consumer
   source at the pinned fork block.
2. For `calc_withdraw_one_coin`: what coin index, LP amount, and pool imbalance does the
   strategy pass? Does it value the entire gauge balance at a one-sided exit quote that would
   itself move the pool if executed?
3. For `get_virtual_price()` / `lp_price()`: is the LP token canonical and deep? Does the pool
   use an external rate provider, base pool, or admin balance? Can a donation, read-only
   reentrancy, or base-pool manipulation move it? Is the wrapper multiplying it by another
   spot-derived leg?
4. For balance-derived fair price: does it read internal `balances` or `token.balanceOf`? How
   are decimals/orientation handled? What is the deviation threshold, and can the attacker
   push the fair leg across it and back within one transaction?
5. Does the consumer have a deposit arb/tolerance check, price checkpoint, or snapshot?
   What is the tolerance, when is the checkpoint updated, which functions call it, and can the
   attacker stay inside the tolerance or trigger the consumer before the checkpoint refreshes?
6. Direction: is the consumer short or long the vault/LP value? For share mint, lower NAV
   mints more shares; for collateral, higher NAV increases borrow power; for rebase, upward
   ratchet increases balances. Check whether the attack needs to push the quote down or up.
7. What caps, liquidity limits, lockups, fees, or depositor whitelists constrain the consumer?
   Are they applied to every path, or only deposit/redeem/borrow?
8. Can the manipulation be unwound atomically? If not, what is the minimum holding period and
   can the attacker profit across blocks with realistic cost and risk?

---

## Flash-loan attack sequence

### Route A — skew a one-coin exit quote, mint underpriced vault shares, restore and redeem

1. Pin the fork; record pool balances/coins, quote values for the strategy's LP amount, vault
   share price, total supply, deposit guard/tolerance, and available flash liquidity.
2. Flash-borrow the pool stablecoin(s); swap heavily into one side to skew `calc_withdraw_one_coin`
   for the target coin (direction chosen so the reported NAV moves the way the consumer needs).
3. Deposit underlying into the vault while share price is distorted; if the vault checks a
   checkpoint, verify whether the move stays within tolerance or whether the check can be
   bypassed by another entry path. The minted share count is larger when reported NAV is low.
4. Reverse the pool skew (or use a second pool/route) to restore the quote and vault NAV.
5. Redeem/withdraw the shares at restored value; realize assets; repay flash loan and all
   fees.
6. Assert final profit after pool swap fees, withdrawal fees, flash fee, gas, and any residual
   LP/donation cost.

### Route B — move a balance-derived LP oracle, trigger lending, unwind

1. Flash-borrow the pool coins; skew `balances` so the fair-price branch of the LP oracle moves
   above/below `lp_price()` and crosses its deviation threshold in the desired direction.
2. Use the mispriced LP token as collateral or trigger liquidation/borrow at the distorted
   value; account for collateral caps, LTV, available liquidity, and any share of supply the
   attacker must acquire.
3. Reverse the pool skew, withdraw/repay where possible, and repay flash loans.
4. If the attacker cannot unwind without reversing the oracle, model the net bad debt and
   locked collateral explicitly.

### Route C — virtual-price or strategy-NAV wrapper

1. Identify whether `get_virtual_price` / `lp_price` moves under donation, base-pool skew,
   read-only reentrancy, or rate-provider manipulation on the target fork.
2. If it does, manipulate that specific state, trigger the consumer, unwind, and repay.
3. If it does **not** move under a spot swap, record that result and pivot to the wrapper's
   other factors (e.g., a one-coin quote or a route-priced reward token).

---

## Economics

Let `Q` be the StableSwap-derived value consumed and `E(Q)` be the attacker's extractable
value. The attack must satisfy:

```text
profit = E(Q_manipulated) − E(Q_honest)
       + recoverable_position_value
       − flash_principal_and_fee
       − pool_swap_fees_and_slippage
       − liquidity/withdrawal_fees
       − unrecoverable_donation_or_locked_collateral
       − gas
       > 0
```

Compute the quote change at the fork block, not just the spot reserve ratio: StableSwap
`calc_withdraw_one_coin` and `get_dy` are nonlinear and include fees, amplification, and
balance skew. For a single-coin quote, measure `ΔQ` for the exact LP amount the strategy
values. For vault shares, translate into the actual change in shares minted/redeemed:

```text
shares_minted = deposit * unit / pricePerShare
redemption_value = shares * pricePerShare_restored / unit
```

Then compare against the round-trip swap cost of moving and restoring the pool. If the guard
allows repeated small manipulations, model per-cycle profit and number of cycles bounded by
gas, block limits, caps, and state changes; do not assume the first cycle is the only one.

For a `get_virtual_price`-based feed, first prove the virtual price is movable at all. If the
virtual price only accrues fees, do not claim swap manipulation; look for a wrapper or
read-only reentrancy path that makes the transient value wrong.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function investedUnderlyingBalance() public view returns (uint256) {
    uint256 lp = gauge.balanceOf(address(this));
    // One-sided exit quote of the entire holdings moves with pool imbalance.
    return stablePool.calc_withdraw_one_coin(lp, coinIndex)
        + underlying.balanceOf(address(this));
}

function getPricePerFullShare() public view returns (uint256) {
    return unit * (underlying.balanceOf(address(this)) + strategy.investedUnderlyingBalance())
        / totalSupply();
}
```

Also vulnerable-shaped: raw `balances(0)/balances(1)` + `lp_price()` switching with a small
deviation threshold, with no liquidity/oracle/time check.

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Use only after validating the chosen source on the fork.
function investedUnderlyingBalance() public view returns (uint256) {
    uint256 lp = gauge.balanceOf(address(this));
    // Use a manipulation-resistant valuation appropriate to the LP's realizable claim,
    // or internal accounting that does not reprice on every pool imbalance.
    uint256 fair = robustLpPrice(lp); // e.g. TWAP/oracle with liquidity checks
    require(fair > 0 && fair <= maxLpPrice, "bounds");
    return fair + underlying.balanceOf(address(this));
}
```

Additional mitigations: snapshot/checkpoint share price with a meaningful update delay and
tolerance; restrict deposits/redeems when quote deviation exceeds a bound; cap share supply,
deposit size, and lending LTV; verify pool identity/canonical registry; require sufficient
liquidity and guard against read-only reentrancy; and do not use a one-sided exit quote for
the full holdings without modeling its own price impact.

---

## False positives / kill criteria

- **Virtual price is invariant-only under the proposed move:** a plain swap changes pool
  imbalance but not `get_virtual_price`; record that test and pivot to wrappers.
- **One-coin quote is used only for display or slippage hints:** for this valuation card a
  value-moving consumer must trust it. If the pool's own accounting/entrypoints have a direct
  logic or invariant flaw, evaluate it under
  [`S09`](S09-logic-code-and-invariant-abuse.md).
- **The quote change is too small relative to cost:** `calc_withdraw_one_coin` may move only
  slightly for the strategy's LP amount, or the pool depth may make the round trip expensive.
- **Deposit guard covers all paths:** a checkpoint/tolerance may prevent profitable mint/redeem
  even if the quote is movable; check other consumers or whether tolerance is wide enough.
- **No reversible position:** if manipulating the pool requires an unrecoverable donation or
  locks collateral with no consumer amplification, reject or model net loss.
- **Asset/oracle already handles the relevant risk:** independent rate providers, canonical
  pool checks, and adequate liquidity can make the proposed manipulation cost exceed payout.

---

## Boundary notes

- **Read-only reentrancy:** a pool's `get_virtual_price` or quote may be transiently wrong
  during a liquidity removal callback while the attacker holds ETH/tokens. Include under `S03`
  when a consumer reads the pool state during that callback and value moves through that path;
  also check [`S09`](S09-logic-code-and-invariant-abuse.md) when a value-moving protocol
  entrypoint itself trusts transient state during the callback.
- **Metapools/base pools:** a metapool `lp_price()` can inherit base-pool virtual price or
  rates; trace one level down rather than stopping at the outer pool.
- **Donation to pool vs wrapper:** verify whether `balances()` is internal accounting or raw
  token balance. Donations to a strategy/vault wrapper are covered by
  [S05](S05-share-nav-donation.md).
- **Short TWAP or keeper checkpoint:** a checkpoint updated by a keeper or after a minimum
  interval is only a partial guard; test whether current state enters the average and whether
  the attacker can move the quote within tolerance.
