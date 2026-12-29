# S06 — Weighted-Index / Internal Pool Accounting

**Core pattern:** A weighted index or multi-asset pool values, mints, or redeems pool shares
using **internal recorded balances and weights** rather than a single DEX price. The attack
moves the internal accounting itself: single-sided swaps/joins skew recorded balances and
weights, a permissionless/minimum-balance update derives a new threshold from a distorted
pool-value estimate, and a sync/`gulp` step writes an inflated real balance and an uncapped
weight. The resulting shares redeem a disproportionate slice of the pool—even when the
external price oracle is a TWAP.

**Evidence shape:** `EV-04`. See [`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

A weighted pool stores one record per bound token:

```text
record = {
  bound:         bool,
  ready:         bool,          // initialized / minimum balance reached
  balance:       recorded balance used by join/exit/swap math
  denorm:        current denormalized weight
  desiredDenorm: target weight from the controller
}

totalWeight = Σ record.denorm
totalSupply = pool-share supply
minimumBalance[token] = threshold required for an unready token to become ready
```

Recorded balances can diverge from real token balances in three places:

1. **Joins, exits, and swaps update recorded balances** and may adjust weights.
2. **A sync/`gulp`-style function** reads `token.balanceOf(pool)` and writes it into
   `record.balance`; direct transfers are therefore counted once synced.
3. **An unready token becomes ready** when its real balance reaches the configured minimum.
   Its initial weight is derived from how far the real balance exceeds that minimum:

```text
weight = MIN_WEIGHT + MIN_WEIGHT * (realBalance - minimumBalance) / minimumBalance
record.balance = realBalance
totalWeight += weight
```

The critical vulnerability is not merely that weights can change—it is when **an
attacker-influenced value estimate sets the minimum balance**, and the transition formula
then produces an **uncapped weight** or a recorded balance that the share accounting
accepts.

A common coupling:

```text
// Pool-value estimate used to price the minimum balance of an unready token
(token, value) = pool.extrapolateValueFromFirstReadyToken()
poolValue      = oracle.price(token) * value
minimumBalance = tokensForValue(poolValue / MIN_WEIGHT_DENOM)   // token's TWAP price

// Permissionless (or low-friction) update path
updateMinimumBalance(pool, token)  ->  pool.setMinimumBalance(token, minimumBalance)

// Later sync when the token's real balance reaches that threshold
pool.gulp(token)  ->  ready = true; denorm = f(realBalance / minimumBalance)
```

If the single-token extrapolation is wrong because the first ready token's recorded balance
and weight were skewed, `poolValue` and the new `minimumBalance` are wrong too. The subsequent
weight formula inherits that error.

---

## Valuation equations and share accounting seen in source

### 1. Single-token pool value extrapolation (`EV-04`)

```solidity
// Vulnerable pool view: first token that is ready and has a desired weight > 0
for (i = 0; i < tokens.length; i++) {
    record = records[tokens[i]];
    if (record.ready && record.desiredDenorm > 0) {
        token = tokens[i];
        extrapolatedValue = bmul(
            record.balance,
            bdiv(totalWeight, record.denorm)
        );
        break;
    }
}

// Controller: estimate pool value in ETH using one token's TWAP
poolValue = oracle.ethValue(token, extrapolatedValue);
minimumBalance = oracle.tokensForEth(token, poolValue) / 100;
pool.setMinimumBalance(token, minimumBalance);
```

Problems in the vulnerable shape:

- `poolValue` is inferred from one token's recorded balance and current weight, not from the
  sum of all bound tokens' actual balances.
- The permissionless `updateMinimumBalance` call and the control-only `setMinimumBalance` have
  no lock, cooldown, or minimum interval in the vulnerable pool.
- Skewing the first ready token's recorded balance/weight moves `poolValue` arbitrarily.

### 2. Uncapped weight transition (`EV-04`)

```solidity
// Triggered when a transfer / join / swap pushes an unready token to >= minimumBalance
if (balance >= minimumBalance) {
    ready = true;
    additionalBalance = balance - minimumBalance;
    balRatio = additionalBalance / minimumBalance;
    newDenorm = MIN_WEIGHT + MIN_WEIGHT * balRatio;   // no upper cap in vulnerable code
    record.denorm = newDenorm;
    totalWeight += newDenorm;
    record.balance = balance;
}
```

Because `minimumBalance` was set from a distorted pool value, even a moderate real balance
can generate a very large `newDenorm` relative to the other weights. `totalWeight` grows, and
the newly ready token becomes a dominant share of the recorded pool.

### 3. Single-sided join and proportional exit

```text
joinswapExternAmountIn(tokenIn, amountIn):
    poolAmountOut = calcPoolOutGivenSingleIn(
        record.balance, record.denorm,
        totalSupply, totalWeight,
        amountIn, swapFee
    )
    update input record balance/weight
    mint poolAmountOut shares

exitPool(poolAmountIn):
    ratio = poolAmountIn * (1 - exitFee) / totalSupply
    for each ready token:
        amountOut = ratio * record.balance
        record.balance -= amountOut
        transfer amountOut to caller
```

The exit pays pro-rata against **recorded** balances. Once the newly ready token has an
inflated recorded balance (via the synced transfer) and/or an inflated weight, joining with a
cheap/underweighted token and exiting can withdraw a larger share of that token and the rest of
the basket.

### 4. Fixed behavior observed in source (safe-direction clues)

The hardened implementation changed three things:

1. Pool value is `Σ TWAP(balanceOf(pool, token_i))` across all bound tokens, not a single-token
   extrapolation.
2. The initial weight transition is capped (for example at `2 * MIN_WEIGHT`).
3. Minimum-balance updates are reentrancy-locked and rate-limited by a minimum delay; the
   last-update timestamp is initialized when a token is bound.

Those changes close the specific path, but the audit rule remains broader: **every recorded
balance, weight, minimum, and sync input must be bounded and must not be inferable from an
attacker-skewable single token.**

---

## Code signals

- Per-token record structs with `balance`, `denorm`, `desiredDenorm`, `ready`, `minimumBalance`,
  and `lastUpdate` fields.
- `gulp`, `sync`, `absorb`, `updateBalance`, or similar function writing
  `IERC20(token).balanceOf(pool)` into internal accounting.
- A public/permissionless controller/keeper function that recomputes a token's minimum balance,
  target weight, or reindex parameters and calls a control-only pool setter.
- Pool-value helpers that extrapolate the whole pool from one token:
  `balance * totalWeight / weight`, first-ready-token loops, or `extrapolate*`.
- Single-sided join/exit functions (`joinswapExternAmountIn`, `joinswapPoolAmountOut`,
  `exitswapPoolAmountIn`, `exitswapExternAmountOut`) using recorded balances and weights.
- Weight initialization on first deposit/swap using
  `minWeight + minWeight * (balance - minimum) / minimum` with no max-weight check.
- Variable/weighted invariant math (`calcOutGivenIn`, `calcPoolOutGivenSingleIn`,
  `getSpotPrice`) and `MAX_IN_RATIO`/`MAX_OUT_RATIO` style per-call limits that do not cap
  total weight, total balance, or aggregate join size.
- Rebalance/update paths that accept arrays of tokens/weights/minimum balances and write them
  in one transaction.
- Checks for `ready`, `desiredDenorm > 0`, or `totalWeight` that trust recorded values without
  comparing to live token balances or supply.

Pair with [S08](S08-valuation-consumers.md) for the share mint/exit or collateral consumer, and
with [S07](S07-thin-pairs-and-route-quotes.md) when the token used to estimate value or prices
is itself a shallow pair.

---

## Invariant to test

> No sequence of public swaps/joins/syncs, including one that pushes an unready token over its
> minimum or updates that minimum, may let the attacker acquire shares that redeem for more
> realizable value than the assets contributed, after fees.

Equivalently:

1. **Value consistency:** the pool's reported total value must not be derivable from one
   token's manipulable record when other tokens exist.
2. **Weight boundedness:** no single update/sync may set a token's weight or the total weight
   beyond a governance bound or above the intended index concentration.
3. **Minimum freshness:** no attacker can change the threshold used to initialize a token's
   weight in the same transaction/window as the sync that crosses it.
4. **Exit proportionality:** burning shares must return at most a fair pro-rata share of real
   balances deposited by all LPs, not a share of an artificially inflated record.

---

## Audit questions

1. What is the exact value function used for minimum balances, reindexing, or share pricing? Does
   it sum all bound tokens' actual balances and TWAP prices, or extrapolate from one token?
2. Which token is first in the loop, and can the attacker choose or cheaply skew that token's
   recorded balance and denorm via swaps? What is the cost of driving its weight toward the
   minimum or maximum?
3. Can an unready token be initialized by anyone? What is the exact threshold, how is it
   updated, and who can call the update?
4. Are there locks and delays on minimum-balance updates, binds, and syncs? Is there a
   `lastUpdate` initialized on bind? Can a bind followed immediately by an update bypass the
   delay?
5. Is the initial weight formula capped by a maximum weight? Can the attacker send a large
   balance to make `newDenorm` dwarf other weights while still crossing the minimum?
6. Does `gulp`/`sync` record `balanceOf(pool)` including unsolicited transfers? What happens if
   the token is unready versus ready? Does the sync also update `totalWeight`?
7. What are the swap fee, exit fee, per-call max-in/max-out ratios, and total-supply/weight
   bounds? Do they constrain repeated single-sided joins/exits or only one transaction leg?
8. Does the controller's reindex/reweigh function let the attacker pass arbitrary token arrays
   or rely on the same manipulable value estimate? Are new tokens' minimum balances derived
   from pre-manipulation or live state?
9. Which consumer extracts the misvalued shares: proportional exit, single-asset exit, lending
   collateral, reward value, or external vault NAV? What is the available liquidity in the
   target token?
10. Can the attacker repeat the cycle? After a first exit, record balances, totalSupply, and
    weights change—simulate whether a second join/exit increases extraction.

---

## Flash-loan attack sequence

1. **Pin the fork**; record every bound token's record (`balance`, `denorm`, `desiredDenorm`,
   `ready`), `totalWeight`, `totalSupply`, minimum balances, delayed-update timestamps, fees,
   max-in/out ratios, oracle TWAP settings, and target-token liquidity.
2. **Pre-position or borrow** the tokens needed to skew the pool. Multiple flash sources may be
   required because the attack spans several assets.
3. **Skew the first-ready-token accounting** by swapping borrowed tokens into the index pool
   (or out of it), moving the recorded balance/weight used by the extrapolation in the direction
   that inflates the pool-value estimate. Respect per-call max-in ratios; repeat within the
   same transaction if the path allows.
4. **Update the unready token's minimum balance** through the public controller path while the
   estimate is distorted. Record the before/after minimum and the exact price used.
5. **Mint pool shares** using the received/skewed token through single-sided joins or swaps,
   obtaining a claim on the pool before the new token is activated.
6. **Flash-borrow the unready token**, transfer it to the pool, and call the sync/`gulp`
   function so the pool marks it ready, records the full balance, and assigns the weight from
   the distorted threshold. Verify `totalWeight`, the new token's weight, and `totalSupply`.
7. **Exit proportionally** with the minted shares to receive a pro-rata slice of all ready
   token records, including the newly activated token. If the target token remains in the pool
   at a larger weight, test repeated single-sided join/exit cycles.
8. **Realize/unwind** residual inventory in deep markets, repay all flash loans and fees, and
   assert final profit in a common repayment asset. Value any residual pool shares or illiquid
   tokens at realizable post-attack prices, not manipulated recorded values.

---

## Economics

Let:

- `V_pre` = honest pool value before the attack,
- `V_est(d)` = pool-value estimate after a skew funded by amount `d`,
- `m(d)` = minimum balance set for the unready token from `V_est`,
- `B` = real unready-token balance transferred in before sync,
- `w(B, m)` = weight assigned by the transition formula,
- `S` = attacker's pool-share fraction after joins and before exit,
- `L` = realizable value of the pool's other assets,
- `F` = swap, join, exit, flash, and gas costs.

The attacker's extraction from exiting/pro-rata claims is approximately:

```text
extraction ≈ S * (L + value_of_activated_token_balance)
           + later cyclic_join_exit_gain(S, w, B)
```

The attack is viable only when:

```text
profit = extraction_realized
       + recovered_skew_position_value
       − flash_principal_and_fees
       − swap_fees_and_price_impact
       − join/exit_fees_and_slippage
       − cost_of_tokens_left_in_pool_or_locked
       − gas
       > 0
```

Important non-linearities:

- The extrapolated pool value scales with `record.balance * totalWeight / record.denorm`. Small
  weight reductions near the minimum weight can produce large leverage on the estimate.
- The minimum-balance update converts that estimate into a threshold; the weight formula then
  is linear in `B / m`. Small changes in `m` can produce large weight changes.
- Single-sided joins/exits use invariant math and fees; simulate exact `calc*` outputs, not a
  linear approximation. Sweep borrow size, number of swap chunks, token ordering, and number of
  join/exit cycles.
- If a guard rate-limits minimum updates, test whether a delayed/staged path (bind → wait →
  update with skewed estimate → wait → sync) is profitable after holding cost and price risk;
  do not dismiss it solely because it is non-atomic.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function estimatePoolValue(address firstReadyToken) public view returns (uint256) {
    Record memory r = records[firstReadyToken];
    // Infers total pool value from one recorded balance and weight.
    return r.balance * totalWeight / r.denorm * price(firstReadyToken);
}

function updateMinimumBalance(address token) external {
    uint256 poolValue = estimatePoolValue(firstReadyToken());
    uint256 minBal = poolValue / 100 / price(token);
    pool.setMinimumBalance(token, minBal); // no delay or lock
}

function sync(address token) external {
    uint256 bal = IERC20(token).balanceOf(address(this));
    if (!records[token].ready && bal >= minimumBalance[token]) {
        uint256 ratio = (bal - minimumBalance[token]) * 1e18 / minimumBalance[token];
        uint256 w = MIN_WEIGHT + MIN_WEIGHT * ratio / 1e18; // uncapped
        records[token].denorm = w;
        totalWeight += w;
        records[token].ready = true;
    }
    records[token].balance = bal;
}
```

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Validate bounds and economics on the fork.
function estimatePoolValue() public view returns (uint256 total) {
    address[] memory tokens = getBoundTokens();
    for (uint256 i = 0; i < tokens.length; i++) {
        uint256 bal = IERC20(tokens[i]).balanceOf(address(this));
        total += oracle.ethValue(tokens[i], bal); // sum of all live balances × TWAP
    }
}

function setMinimumBalance(address token, uint256 minBal) external onlyController nonReentrant {
    require(!records[token].ready, "ready");
    require(block.timestamp >= lastUpdate[token] + MIN_UPDATE_DELAY, "delay");
    lastUpdate[token] = block.timestamp;
    minimumBalance[token] = minBal;
}

function sync(address token) external nonReentrant {
    uint256 bal = IERC20(token).balanceOf(address(this));
    if (!records[token].ready && bal >= minimumBalance[token]) {
        uint256 w = ...; // compute weight
        if (w > 2 * MIN_WEIGHT) w = 2 * MIN_WEIGHT; // hard cap
        records[token].denorm = w;
        totalWeight += w;
        records[token].ready = true;
    }
    records[token].balance = bal;
}
```

Additional mitigations: initialize timestamps on bind, pause reindex/joins during abnormal
weights, cap totalWeight and per-token weight, require proportional joins for unready tokens,
and use share accounting that cannot be manipulated by a single-token value extrapolation.

---

## False positives / kill criteria

- **All pools use sum-of-all-balances TWAP valuation** and the value estimate cannot be moved by
  skewing one token's recorded balance or weight.
- **Minimum-balance updates are delayed and capped**, and the transition weight is bounded
  such that expected extraction is below manipulation costs.
- **Sync is permissioned or disabled** and direct transfers cannot enter recorded balances.
- **Pool is not value-moving:** a weighted index with no redeem/exit, collateral, or reward
  consumer does not produce extraction. Check whether `exitPool`/single-sided exits exist and
  are public.
- **Insufficient liquidity / supply:** if no attacker can acquire enough shares or borrow enough
  unready tokens to cross the minimum, model the maximum feasible balance and test whether the
  resulting weight/share gain still profits.
- **Fees and price impact exceed extraction** across all tested sizes; document break-even size.

---

## Boundary notes

- **External TWAP does not sanitize internal accounting.** The single-token extrapolation can
  be wrong even when the token's external TWAP price is robust; the bug is in the internal
  balance/weight/value-estimate combination.
- **Pool logic vs spot manipulation:** pure weight math with no market-state input is not this
  valuation card; if it can still move share value, mint/burn claims, bypass a limit, or otherwise
  transfer protocol/user value directly, evaluate it under
  [`S09`](S09-logic-code-and-invariant-abuse.md). Here `S06` is in scope because internal
  balances/weights directly set share redemption value and the value estimate is coupled to market
  pricing/TWAP.
- **Other weighted pools:** if a pool uses recorded balances but mints/burns exactly pro-rata
  against those records without a permissionless value estimate or uncapped weight change,
  evaluate whether a donation/sync or single-sided swap can still skew value before opening this
  card.
- **Cross-card combinations:** if the minimum balance or pool-value leg reads a shallow DEX
  pair, open [S07](S07-thin-pairs-and-route-quotes.md); if the share token is used as lending
  collateral or vault NAV, add [S08](S08-valuation-consumers.md) and
  [S05](S05-share-nav-donation.md).
