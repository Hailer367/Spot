# S08 — Valuation Consumers & Amplification

**Core pattern:** A distorted spot/DEX-reserve valuation is only a finding when a **consumer**
moves real value using it. This card maps the valuation input to the payout function and checks
the haircuts, caps, supply share, recoverability, and available liquidity that determine whether
the manipulation is profitable. For this valuation card, a manipulable input with no consumer, no
amplification, or extraction below cost is a hypothesis or rejection—not a finding. If no external
consumer exists but the protocol's own entrypoint/sequence moves, mints, burns, withdraws, or
dilutes value by violating an invariant, evaluate it under
[`S09`](S09-logic-code-and-invariant-abuse.md); the vulnerable protocol path is itself a valid
value sink.

**Evidence mapping:** `EV-01`–`EV-10`. See [`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

Every consumer has the shape:

```text
consumer_output = F(
    recognized_value(asset_or_share, amount),
    collateral_factor / LTV / payout_ratio,
    caps_and_limits,
    available_liquidity
)
```

The same distorted valuation can be amplified in different ways depending on the consumer:

| Consumer class | What value moves | Exact equation shape | Direction that pays attacker | Key limits / amplifiers |
|---|---|---|---|---|
| **Lending borrow / LTV** | Debt capacity or collateral value | `borrowPower = Σ(collateral × exchangeRate × oraclePrice × collateralFactor) − debt` | Inflate collateral price (or deflate debt asset price) | LTV/collateral factor, borrow cap, available cash, supply cap, liquidation threshold |
| **Liquidation / seize** | Seizable collateral or bad-debt creation | `repay = debt × closeFactor; seize = repay / (collateralPrice × liquidationIncentive)` or protocol loss when collateral is overvalued | Inflate collateral while borrowing; or move collateral price to trigger/block liquidation | Close factor, liquidation bonus, oracle freshness, available collateral, bad-debt socialization |
| **Vault / LP share mint** | Shares minted for a deposit | `shares = depositValue × totalSupply / totalAssets` | Depress reported NAV to mint more shares, then restore and redeem; or acquire protocol assets the consumer deploys at the distorted quote if the receipt is locked | Deposit cap, max supply, fees, lockups, share supply fraction |
| **Vault / receipt redeem** | Assets paid for shares | `assetsOut = shares × reporteNAV / totalSupply` | Inflate reported NAV or receipt conversion rate before redeeming/borrowing | Withdrawal liquidity, exit fees, cooldown, caps, donation recovery |
| **Protocol-owned reserve/liquidity deployment at distorted quote** | Protocol-held tokens spent, deposited, swapped, or used to mint LP at the consumer's quote | `protocol_assets_spent = f(recognized_value_or_quote, attacker_input, protocol_inventory); acquired_value = realizable_value(protocol_assets_now_in_pool_or_market)` | Distort quote so the consumer transfers too many protocol assets or accepts too little attacker value; realize by reverse swap, post-trigger pool/market acquisition, or direct payout even if the minted receipt is locked | Deposit minimums, protocol inventory, caps, treasury split, post-trigger pool depth, lock/vesting on receipt (does not block indirect realization) |
| **Reward / fee mint** | Reward tokens minted or performance fee paid | `reward = (profitValue × nativePrice) / rewardPrice × emissionFactor` | Inflate profit/asset value and/or deflate reward-token price in the same mint | Mint cap/rate, vesting, cooldown, sell liquidity, token price impact |
| **Index join/exit** | Pool shares or basket assets | `poolShares = f(recordedBalances, weights, totalSupply); exit = ratio × recordedBalance` | Inflate a recorded balance/weight, mint cheap shares, exit pro-rata | Join/exit fees, max in/out ratio, supply caps, available token balances |
| **Strategy NAV / rebalance** | Reported holdings or share price | `NAV = cash + Σ(LP balance × poolQuote) + Σ(reward balance × routeQuote)` | Inflate one NAV leg (pool quote, donated reward, route quote) then refresh/mint/redeem | Strategy caps, reward valuation frequency, cache/snapshot, withdrawal limits |
| **Rebase / swap conversion** | Displayed balance or conversion rate | `displayed = nominal × cachedPrice / scale; output = input × cachedPrice / scale` | Push live NAV × refresh cache, then sell/redeem inflated balance | Cache update frequency/direction, rate cap/snapshot, redemption liquidity, mint/burn fees |

The safest way to evaluate a candidate is to write the consumer's actual value movement in
units of the repayment asset, then trace each factor backward to the manipulable input.

**Value-flow rule:** do not follow only the attacker's receipt. For every consumer trigger, list
all token balance deltas across the protocol, pool/vault, other users, and attacker. If the
consumer spends protocol-owned assets or deposits inventory into a pool/vault/market at the
distorted quote, those assets are the payout even if the attacker receives only a locked
receipt. A lock, cooldown, or vesting on that receipt is not an atomicity blocker if the
protocol-originated value can be acquired immediately via reverse swap, post-trigger market
purchase, or another claim. Only if every realization path requires redeeming/claiming the
locked receipt is it a blocker.

---

## Consumer mapping by evidence shape

This table is a coverage checklist, not a claim that every row is exploitable on every
deployment. Verify source and fork state.

| Evidence | Manipulable input | Consumer shape observed / implied | Amplification and guard checks |
|---|---|---|---|
| `EV-01` | Strategy NAV from a one-coin StableSwap withdrawal quote (`calc_withdraw_one_coin`) feeding vault share price | Vault deposit mints shares at distorted NAV; withdraw redeems at current NAV; strategy NAV may also be used by other integrations | Deposit guard compares current quote with a stored checkpoint and a tolerance (source tolerance = 3%); check every deposit path, whether the skew can stay inside tolerance, wedge/exit fees, share supply. A *depressed* NAV mints more shares; restore and redeem. |
| `EV-02` | LP price = `(TWAP(tokenA, reserveA) + TWAP(tokenB, reserveB)) / lpSupply`; live reserves and a fixed-window cumulative oracle | Lending collateral value / borrowing power against LP tokens | Check canonical pair/registration, live reserve skew, oracle seeding/window, collateral factor, borrow cap, available cash; LP supply concentration and exit liquidity. |
| `EV-03` | Asset/LP value from pair reserves; reward token priced through the same value function | Reward mint / performance-fee payout: reward amount depends on profit value, denominator reward price also reads reserves | Check mint cap/rate/vesting, whether both numerator and denominator are manipulable, reward-token realizable sale price after mint, native-token price feed immutability, pair depth, symbol-spoofing/asset allowlist. |
| `EV-04` | Internal weighted-pool recorded balances, weights, minimum balance, and sync/`gulp` | Index share mint (`joinswap*`) and pro-rata exit (`exitPool`); possibly share token used elsewhere | Minimum-balance update permissionless/delay/lock, cap on initial weight, single-token value extrapolation, per-call max-in/out, exit fee, token liquidity, repeated cycles. |
| `EV-05` | Reserve-ratio/geometric LP feed, StableSwap virtual-price feed, and DEX quote adapter (`current(token,1e18,native) × ETH feed`) | Lending market oracle → borrow capacity, liquidation, bad debt | Check feed assignment per asset, collateral factors, borrow/supply caps, oracle staleness, available cash, pair liquidity, whether the LP/virtual-price/DEX leg is actually manipulable at the fork. |
| `EV-06` | Receipt conversion rate derived from live receipt backing balances; multiplied by independent external price | Lending collateral value, borrow, liquidation, bad debt | Rate cap/snapshot/growth bound, donation amount vs borrow capacity, LTV, borrow cap/liquidity, attacker share of receipt supply, whether donation is recoverable, liquidation cascade effects. |
| `EV-07` | Strategy `totalHoldings` = stable balances + gauge LP × virtual price + reward balances valued by fixed router path; plus raw token balance; permissionless upward-only cached price | Rebase/elastic token `balanceOf`/conversion; sell inflated token, redeem, or use as collateral; strategy NAV/share price | Cache refresh permissionless? interval? upward-only ratchet? donation recovery, route liquidity, cache price cap/snapshot, redemption/mint liquidity, token supply fraction, dependence on pool virtual price vs route quote. |
| `EV-08` | Receipt vault `totalAssets() = asset.balanceOf(receipt)` and `totalSupply`; multiplied by basket/underlying price in lending oracle | Lending collateral value for receipt shares; borrow, liquidation, bad debt; donation/deposit helper | Donation to receipt contract vs shares held, exchange-rate cap/snapshot, LTV/borrow cap/liquidity, supply cap, operator-gated deposit/redeem paths, whether donation is recoverable; deployed donation implementation unverified—fork-test exact flow. |
| `EV-09` | Concentrated-liquidity vault `slot0`/tick valuation in LP deposit and `getTotalAmounts`; external LP valuation consumers possible | Vault share mint (asymmetric with pro-rata withdraw); possibly external collateral/reward consumer | Deposit caps/max supply, public proxy vs whitelist, TWAP/deviation checks in proxy (`twapCheck`/`priceThreshold`), deposit ratio checks, `inMin/outMin`, tick liquidity depth, cycle repeatability. |
| `EV-10` | Balance-derived fair LP price (`balances(0/1)` × external prices) with `lp_price()` fallback/deviation threshold; one-sided LP getter `token.balanceOf(pool) × 2 × aggregator / supply` | Lending collateral oracle (fallback oracle registry) → borrow/liquidation | Deviation threshold (source 5%), whether balances are internal or raw `balanceOf`, pool depth, LTV/collateral factor, borrow cap/liquidity, token/coin decimals, pool identity, donation vs swap manipulation. |

---

## Amplification and cap checklist

For every candidate, compute and record:

### Direction and factor

1. **Which direction pays?** Does the attacker need the valuation up or down? State-exact:
   - borrow/collateral/redeem → higher value;
   - vault share mint → lower NAV per share (more shares per deposit);
   - liquidation of someone else → move collateral down or debt up;
   - rebase/cache → upward ratchet usually;
   - reward mint → higher profit value and/or lower reward price.
2. **What is the LTV / collateral factor / haircut?** Incremental borrow power is
   `Δborrow ≈ collateralFactor × ΔcollateralValue`, minus debt and any unpaid interest. A 50%
   LTV halves the extraction from a given inflation.
3. **How much of the share/collateral supply does the attacker control?** For share-price and
   donation paths, the gain scales with `s / S` (attacker shares / total supply). Compute the
   cost to acquire that share and whether it can be minted atomically.
4. **What is the reward/emission formula?** If a reward minter divides by the reward-token price
   read from the same pool, both sides can move. Model the actual amount minted and the
   realizable sale value after the mint's price impact.
5. **What is the consumer's supply/collateral cap?** Check per-market supply caps, borrow caps,
   collateral caps, max deposit, max total supply, per-user caps, and whether the cap applies
   to the exact entry path (deposit vs mint vs transfer vs proxy).
6. **What liquidity is actually available?** Borrow extraction is bounded by the market's cash
   and borrow cap, not by the inflated collateral value. Vault/redeem extraction is bounded by
   liquid assets (not illiquid strategy positions), withdrawal caps, and queued/locked funds.
   Reward extraction is bounded by mint rate and realizable reward-token liquidity. Include
   protocol-held assets the consumer itself spends or deploys at the distorted quote, and
   measure exit depth **after** the trigger—the consumer may deposit or release inventory that
   becomes the attacker's exit liquidity. Do not cap extraction at pre-attack pool depth alone.
7. **What fees/haircuts reduce the gain?** Include flash-loan fee, swap fee and price impact on
   both entry and unwind, pool deposit/withdraw fees, exit fee, reward vesting, performance fee,
   liquidation bonus, and protocol spread.
8. **Can the position be unwound or held?** Check lockups, cooldowns, vesting, withdrawal
   queues, collateral lock while debt is open, and whether the manipulation must persist across
   blocks. An atomic attack must realize value before repayment; if collateral remains locked,
   subtract its cost and value it at realizable prices. A locked/vested minted receipt does not
   block the attack when protocol-owned assets were moved into a pool/vault/market at the
   distorted quote and can be acquired without redeeming the receipt; test that path before
   treating the lock as a blocker.
9. **What is the bad-debt / socialization effect?** For lending paths, if inflated collateral
   lets the attacker borrow more than realizable collateral value, the excess is bad debt borne
   by lenders/protocol. Confirm the attack does not require repaying the inflated debt and that
   the attacker can exit with the borrowed assets.
10. **Is there a second consumer of the same input?** Spot bugs cluster: the same pool/LP/receipt
    may feed multiple markets, reward minters, vault NAVs, or liquidation engines. One path may
    have a cap while another does not.

### Recoverability and residual inventory

- **Direct donation** to a vault/receipt/pool: can the attacker recover part of it by
  redeeming/burning shares or withdrawing liquidity? Compute unrecovered cost
  `(1 − attacker_share) × donation` plus withdrawal fees/locks.
- **Reserve skew via swap:** can the attacker reverse the swap before repaying? Include both
  legs' fees and slippage, and note that reversing may restore the oracle before the consumer
  action is complete—order the steps so the consumer triggers while distorted.
- **Attacker-created pair:** can seed liquidity be withdrawn after the consumer payout? If the
  consumer accepted the pair/LP and the attacker can burn the fake LP and recover seed minus
  consumer loss, the effective cost is much lower than the headline "liquidity".
- **Locked receipt / protocol-originated asset:** if the consumer mints a locked share/LP using
  protocol-owned tokens or deposits protocol inventory at the distorted quote, value is realized
  by reversing the manipulation or acquiring those assets from the pool/vault/market. Treat the
  locked receipt as a residual cost (often zero), not an atomicity blocker. Measure exit depth
  after the trigger because the consumer may have added the inventory being acquired.
- **Leftover tokens:** value residual inventory at the price at which it can actually be sold
  after the attack, not at the distorted oracle price. If the attack mints a large amount of a
  thin token, include its post-mint price impact.

---

## Invariant to test

> For every consumer and every manipulable input, the maximum value the attacker can realize
> after all fees, caps, haircuts, locked collateral, and realizable exit prices must not exceed
> the attacker's total cost of creating and, if needed, unwinding the distortion.

For each row of the worksheet, write the specific broken invariant in one sentence:

```text
[Consumer] must never allow [attacker] to move [state variable] and receive more than
[cost], because [guard/cap] is supposed to bound it to [limit].
```

Then test the guard on **every** entry path, not only the most obvious one.

---

## Audit questions

1. What exact function pays out, and what is its equation in code? Which token leaves the
   protocol, and how much can it pay in one transaction?
2. What is the direction of the consumer's dependence on the manipulated input? Are you pushing
   the valuation up or down, and does that direction match the consumer payout?
3. What caps, LTVs, haircuts, supply limits, borrow limits, cooldowns, or whitelists exist?
   Are any of them bypassable via another consumer, proxy, market, or asset onboarding path?
4. How much value can actually leave? Compare inflated recognized value with available lending
   liquidity, vault liquid assets, reward mint limits, or exit/withdraw caps. Include
   protocol-held assets the consumer spends/deploys at the distorted quote and post-trigger exit
   liquidity, not just direct transfers and pre-attack balances.
5. Does the attacker need to hold shares/receipts/collateral before manipulation? What fraction
   of supply can they acquire, and at what cost? Can they mint/buy atomically?
6. For a donation-based path, how much of the donation is recoverable through redemption or
   pro-rata ownership? What is the net unrecovered cost?
7. For a lending/liquidation path, is there a liquidation cascade or bad-debt path? Can the
   attacker borrow against inflated collateral and leave bad debt, or self-liquidate to capture
   a bonus?
8. For a reward/fee path, model the mint's effect on reward price and liquidity. Can the reward
   be sold without collapsing its own price? Is there a vesting/claim delay?
9. For an index/vault share path, check exit fees, withdrawal queues, locked strategy positions,
   and whether share mint/redeem can be repeated in the same transaction. If minted shares are
   locked, check indirect realization through the pool/market or protocol-originated assets
   before treating the lock as a blocker.
10. Are there multiple consumers of the same oracle/LP/receipt? Check every market, vault,
    reward minter, and strategy; caps on one path do not protect another.
11. Does the consumer spend, deposit, swap, or deploy any protocol-owned or third-party assets
    at the distorted valuation? If so, where do those assets go, and can the attacker acquire
    them in the same transaction without redeeming/withdrawing any locked receipt? Trace all
    token balance deltas across protocol, pool/vault, other users, and attacker.
12. If realization depends on pool liquidity, what is the pool/market state **after** the
    consumer trigger? Does the trigger add or remove inventory? For tick-based pools, have you
    simulated target ticks across initialized ranges and gaps rather than stopping at the first
    liquidity wall?

---

## Flash-loan attack sequence (consumer-focused)

1. **Pin the fork state.** Record the consumer's recognized-value equation, every guard/cap,
   collateral factors, available cash/liquidity, share/receipt supply, attacker-relevant
   balances, and oracle configuration.
2. **Pre-position** any shares/receipts/collateral needed to claim the payout, or confirm the
   consumer path can mint them inside the attack.
3. **Manipulate the input** using the applicable source card (`S01`–`S07`): swap/donate/sync/
   skew/seed/update the pool or cache.
4. **Trigger the consumer at the distorted value** in the same transaction: borrow, mint or
   redeem shares, claim/mint reward, exit the pool, refresh the rebase cache, or liquidate.
   Record all token balance deltas across protocol, pool/vault, other users, and attacker,
   including protocol-owned assets spent or deployed at the distorted quote.
5. **Realize the payout** in a deep market or against available protocol liquidity. This may be
   a direct transfer, acquisition of protocol-originated assets from the post-trigger pool/vault/
   market, or reverse-swap extraction. If the minted receipt is locked, test abandoning it and
   realizing value another way; value the receipt at zero or realizable residual. If the payout
   itself is a thin token or share, include its post-trigger sale/redemption price impact.
6. **Unwind** the manipulation where possible (reverse swap, burn attacker shares, withdraw
   seed liquidity); repay flash principal and fees; account for locked collateral and
   unrecovered donations.
7. **Assert profit** in the repayment asset after all costs and verify no residual debt,
   uncollateralized position, or unaccounted inventory remains.
8. **Sweep** size, manipulation depth, target tick/price across initialized ranges, share
   fraction, and target cap; measure post-trigger exit liquidity and find the profitable
   interval and break-even point. Test each consumer/market independently.

---

## Economics (general form)

Let:

- `V_manip` = recognized value under manipulation,
- `V_honest` = recognized value without manipulation,
- `A(V)` = value the consumer pays out or transfers given recognized value `V`, including
  LTV/caps and protocol-owned assets spent or deposited into a pool/vault/market at the
  distorted quote,
- `C_move` = cost to move and unwind the input (fees, slippage, donation,
  locked collateral),
- `C_flash` = flash-loan fees and capital cost,
- `C_gas` = gas,
- `R` = recoverable residual position value (shares, seed liquidity, leftover tokens) valued at
  realizable prices.

Required condition:

```text
profit = A(V_manip) − A(V_honest) + R − C_move − C_flash − C_gas > 0
```

For lending specifically:

```text
incremental_borrow ≈ LTV × (V_manip − V_honest) × collateral_units / unit
max_realizable_borrow = min(incremental_borrow, available_cash, borrow_cap, supply_cap − borrowed)
locked_collateral_cost = realizable_value_of_collateral_left_locked
```

For share mint/redeem:

```text
shares_minted = deposit × totalSupply / NAV_report
redemption_value = shares_minted × NAV_restored / totalSupply
gain = redemption_value − deposit − fees − unwind_cost
```

For protocol-owned asset deployment at a distorted quote (including locked-receipt
realization):

```text
protocol_assets_spent = f(quote_manip, attacker_input, protocol_inventory, caps)
acquired_value = direct_payout
               + realizable_value(protocol_assets_acquired_from_post_trigger_pool_or_market)
abandoned_receipt = realizable_residual_value(locked_or_illiquid_receipt)  // often 0
profit = acquired_value + abandoned_receipt − attacker_input_cost
       − fees − manipulation/unwind_cost − flash_fee − gas
```

Do not require withdrawing/claiming the minted receipt if value was moved into a pool, vault,
or market that the attacker can acquire. Value exit inventory after the trigger and across the
full reachable price/tick range.

For reward mint:

```text
minted_reward = f(profit_value_manip, reward_price_manip) − f(profit_value_honest, reward_price_honest)
realizable_reward_value = minted_reward × post_mint_sale_price − price_impact
```

For index join/exit:

```text
shares_minted = calcPoolOutGivenSingleIn(... manipulated records/weights ...)
exit_value = Σ ratio × manipulated_record_balance
gain = exit_value − join_cost − fees − flash/swap costs
```

Do the arithmetic with live fork state and actual pool math; do not substitute linear
approximations for nonlinear invariant math where the trade is large relative to reserves.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function borrowAllowed(address market, address borrower, uint256 amount) external {
    uint256 price = oracle.getPrice(collateralAsset); // spot/reserve/receipt-derived
    uint256 collateralValue = collateral[borrower] * price;
    require(collateralValue * collateralFactor / 1e18 >= debt[borrower] + amount);
    transferBorrowAsset(borrower, amount); // no cap/liquidity check beyond available cash
}
```

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. The exact controls depend on the asset and venue.
function borrowAllowed(...) external {
    uint256 price = oracle.getPrice(collateralAsset);
    require(price > 0 && price <= maxPrice[collateralAsset], "bounds");
    uint256 collateralValue = collateral[borrower] * price;
    uint256 capacity = collateralValue * collateralFactor / 1e18;
    require(capacity >= debt[borrower] + amount, "ltv");
    require(amount <= borrowCap[market] - totalBorrows[market], "borrow cap");
    require(amount <= availableCash[market], "liquidity");
    require(!riskyCollateral[collateralAsset], "paused collateral");
    // optional: supply/borrow caps, per-user caps, circuit breaker on oracle deviation
}
```

Fix direction depends on the link that fails:

- Replace spot/reserve/receipt inputs with manipulation-resistant sources and enforce
  liquidity/venue identity;
- Use internal accounting or donation-resistant share pricing with snapshots/rate caps;
- Do not let a permissionless update derive critical thresholds from a single-token
  extrapolation;
- Add hard caps on deposit/mint/borrow/reward and pause risky paths when deviations exceed
  bounds;
- Verify all consumers of the same input share the same protection.

---

## False positives / kill criteria

- **No value-moving consumer:** the valuation is read-only or used only for display, warnings,
  or slippage hints.
- **Caps bind below cost:** inflated value yields incremental payout less than manipulation,
  fees, and unrecovered collateral/donation.
- **No realizable liquidity:** the consumer allows a larger number on paper, but no cash/reward
  supply/deep exit exists to convert it into value; demonstrate the actual retrievable amount
  from a post-trigger venue inventory, not only pre-attack pool reserves or factory-pair
  lookups.
- **Position lockup alone:** a lock/cooldown/vesting on the attacker's minted receipt is not a
  kill criterion when protocol-owned assets were deployed at the distorted quote and can be
  acquired through a reverse swap or post-trigger market. It is blocking only when every
  realization path requires redeeming/claiming the locked receipt.
- **Independent source / robust market:** the consumed input does not depend on a manipulable
  spot/reserve/receipt state, or the venue is too deep/history-rich for the attack size.
- **Attacker pays more than gained:** after all fees, locked collateral, unrecovered donation,
  and post-attack token price impact, `profit <= 0`.
- **Guard covers all paths:** a meaningful TWAP, snapshot/rate cap, whitelist, cooldown, or
  supply/borrow cap blocks the specific consumer size; re-check other paths/markets before
  closing.

---

## Boundary notes

- **Liquidation-only paths:** a manipulable collateral price matters only if it enables
  seizure/bad debt with realizable value or lets the attacker profit after liquidation
  incentive/costs. A price move that only affects a third party's health factor with no
  attacker payout or bad debt is a boundary case—report as risk only with a concrete path.
- **Reward price leg:** if the minted reward token is illiquid or has a mint cap/vesting, the
  nominal valuation can be large while realizable extraction is small; model the post-mint
  market and unlock schedule.
- **Cross-protocol combinations:** a vault share used as collateral in another protocol adds
  another LTV and liquidity source. Follow the share token to every consumer; one integration's
  cap does not protect another's.
- **Staged paths:** if atomic realization is blocked by a TWAP, lock on the consumed valuation,
  or lock on every realization path, document the blocker and test a multi-block path with
  holding cost, capital lock-up, price risk, post-trigger exit depth, and an external
  arbitrage/fair-price counterfactual. Model a single logical attacker under global/per-user/
  one-time limits; require each cycle to be independently profitable on post-arbitrage state
  rather than relying on price drift from the attacker's own prior sale. A passing staged test
  does not close the atomic branch. Do not label the code safe solely because it is non-atomic.
