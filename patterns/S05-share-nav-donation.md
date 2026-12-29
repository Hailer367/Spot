# S05 — Share / NAV / Receipt Rate & Donation

**Core pattern:** A value-moving consumer trusts a vault share price, receipt-token conversion
rate, strategy NAV, or rebasing-token exchange rate that is computed from live balances,
`totalAssets`/`totalSupply`, raw token balances, cached price state, or a strategy valuation
that ultimately reads pool state. An attacker moves that rate by direct transfer/donation,
forced balance change, sync/refresh, or by combining a donated balance with a spot quote. The
distorted rate then drives share mint/redeem, collateral value, liquidation, or rebase
balance growth.

**Evidence shapes:** `EV-01`, `EV-06`, `EV-07`, `EV-08`, `EV-10`. See
[`../SOURCES.md`](../SOURCES.md).

---

## Mechanism

The common abstraction is a **conversion rate**:

```
rate = backing_value / unit_supply
```

or a **share price**:

```
assets_per_share = managed_assets / share_total_supply
shares_minted    = deposit_amount / assets_per_share
assets_redeemed  = shares_burned * assets_per_share
```

If `backing_value` or `managed_assets` is derived from a live balance or a live-quoted strategy
holding, an outside attacker can change the numerator without changing the denominator. If
`unit_supply` is derived from a cached price or a rebasing factor, the attacker may change the
factor and immediately change every holder's displayed balance.

There are five high-value variants:

1. **Vault NAV wrapping a strategy quote** (`EV-01`). The vault reports
   `cash + strategy.investedUnderlyingBalance()`. The strategy computes
   `investedUnderlyingBalance()` from a live one-coin pool quote (or another pool-state read)
   applied to its LP/gauge balance. A pool skew moves the strategy NAV and therefore the vault
   share price. Deposit mints shares at the distorted price; withdraw burns shares at the
   current price. Direction matters: a *lower* reported NAV mints more shares for a deposit;
   a *higher* reported NAV makes a redeem or collateral valuation richer.

2. **Receipt conversion rate from live balances** (`EV-06`). A receipt token exposes a
   conversion function such as `convert*(1e18)` or `exchangeRate()` that is derived from live
   token balances in the receipt contract (or a sub-account). The oracle/feed multiplies that
   rate by an external asset price:
   ```
   receiptPrice = receipt.convertToUnderlying(1 unit) * underlyingPrice
   ```
   Anyone can transfer the underlying asset directly to the receipt contract, inflating the
   rate. The feed has no snapshot cap or sanity bound in the vulnerable shape. A lending market
   accepts the receipt as collateral; the attacker can also build a leveraged or liquidatable
   position around the receipt and profit from liquidation/seizure when the rate moves.

3. **Cached / ratcheted rebasing price** (`EV-07`). An elastic/receipt token converts nominal
   balances to displayed balances using a stored price:
   ```
   displayed_balance = nominal_balance * cachedPrice / scale
   ```
   A permissionless refresh function reads a live oracle/NAV and updates the cache, often only
   upward (a ratchet). The live NAV itself is `Σ strategy.totalHoldings() / supply`, and a
   strategy `totalHoldings()` can include:
   - raw token balances (`token.balanceOf(strategy)`) that anyone can donate to;
   - reward balances valued through a router/DEX route quote (`getAmountsOut`);
   - LP holdings valued via a virtual price or pool quote.
   Donate cheap tokens to the strategy and push the route quote, refresh the cache, and the
   attacker's own displayed balance (if held before refresh) increases; sell the inflated
   balance into a pool. The cached price may remain inflated after the manipulation is
   unwound.

4. **Pooled-backing receipt with a basket/AUM leg** (`EV-08`). A receipt token's price is
   composed of a share exchange rate and an underlying basket price:
   ```
   exchangeRate = receipt.totalAssets() / receipt.totalSupply()
   basketPrice  = basketManager.getAum() / basketToken.totalSupply()
   receiptPrice = exchangeRate * basketPrice
   ```
   `receipt.totalAssets()` is backed by real assets in the receipt contract and can be
   increased by transferring the basket asset to the receipt contract (or calling a
   donation/deposit helper that does not mint shares to the donor). A lending oracle consumes
   `receiptPrice` without a cap or donation adjustment. The attacker pre-positions receipt
   shares, donates basket assets, uses the inflated value as collateral to borrow available
   liquidity, and evaluates whether the donation is partly recovered through the shares or
   whether the borrow exceeds the unrecovered cost. If the basket price leg itself depends on
   DEX reserves, also evaluate `S01`/`S02`.

5. **One-sided pool balance LP formula** (`EV-10`). An LP price getter computes:
   ```
   lpPrice = token.balanceOf(pool) * 2 * externalPrice / pool.totalSupply()
   ```
   It reads only one token balance, assumes a balanced pool, and uses raw `balanceOf` rather
   than internal accounting. A direct transfer to the pool moves the price immediately; the
   factor of two means the mark can exceed the actual value of the attacker's pro-rata claim.
   This overlaps `S02`; classify both when the LP price is consumed by lending or share
   minting.

A direct transfer to a **vault/receipt/strategy** that values `token.balanceOf(address(this))`
is the simplest atomic manipulation: no swap, no slippage, and often partially recoverable by
redeeming shares. A transfer to a **StableSwap/AMM pool** is different: many pools use internal
balances and ignore donations; verify the exact balance read path before assuming S05 instead of
`S01`/`S03`/`S06`.

---

## Valuation equations seen in source

### 1. Vault share price from cash plus strategy quote (`EV-01`)

```solidity
managedAssets = underlying.balanceOf(vault) + strategy.investedUnderlyingBalance();
pricePerShare = managedAssets * UNIT / shareToken.totalSupply();

// Strategy:
investedUnderlyingBalance = gauge.balanceOf(strategy)
    + quote.calc_withdraw_one_coin(lpBalance, coinIndex); // live pool quote

sharesMinted = depositAmount * UNIT / pricePerShare; // deposit
assetsOut    = sharesBurned * pricePerShare / UNIT;  // withdraw
```

### 2. Receipt conversion rate × external price (`EV-06`)

```solidity
(uint256 rate) = receipt.staticcall(abi.encodeWithSignature("convertToUnderlying(uint256)", 1 ether));
price = rate * chainlinkPrice / 10 ** receiptDecimals;
```

The vulnerable source converts a fixed input through live receipt balances and multiplies by
the external feed. The fixed source adds a rate-cap helper using a deployment snapshot and a
maximum yearly growth bound.

### 3. Strategy total holdings feeding a rebasing cache (`EV-07`)

```solidity
// Strategy holdings
lpValue       = gaugeBalance * pool.get_virtual_price() / PRICE_DENOMINATOR;
rewardValue   = router.getAmountsOut(reward.balanceOf(strategy), rewardPath)[last];
totalHoldings = stableBalances + lpValue + rewardValue;

// Vault/Pool
assetPrice   = totalHoldings / tokenSupply;
cachedPrice  = max(cachedPrice, assetPrice()); // permissionless upward-only refresh
displayedBal = nominalBal * cachedPrice / SCALE;
```

Note that `totalHoldings()` includes `reward.balanceOf(strategy)` in the `amountIn` passed to
the route quote. The donation and the quote manipulation compound multiplicatively.

### 4. Receipt exchange rate × basket price (`EV-08`)

```solidity
exchangeRate = receipt.totalAssets() * 1e18 / receipt.totalSupply();
basketPrice  = basketManager.getAum(false) / basketToken.totalSupply() * 1e6;
receiptPrice = exchangeRate * basketPrice / 1e18;
```

`receipt.totalAssets()` is an asset balance or managed-asset view on the receipt contract; a
donation helper can raise it without minting receipt shares.

### 5. One-sided LP valuation (`EV-10`)

```solidity
price = token.balanceOf(pool) * 2 * externalPrice / pool.totalSupply();
```

---

## Code signals

- `totalAssets()`, `totalSupply()`, `getPricePerFullShare()`, `pricePerShare()`,
  `convertToAssets()`, `convertToShares()`, `previewDeposit()`, `previewWithdraw()`,
  `exchangeRate()`, `convert*(uint256)`.
- `underlyingBalanceWithInvestment()` / `investedUnderlyingBalance()` /
  `totalHoldings()` / `managedAssets()` returning a value derived from:
  - `balanceOf(vault|strategy|receipt)`;
  - `getReserves`, `calc_withdraw_one_coin`, `get_virtual_price`, `getAmountsOut`, `slot0`;
  - a stored/cached NAV or rate.
- `token.balanceOf(address(this))` in a share-price/NAV/holdings function, especially where
  no internal-accounting counter exists.
- Permissionless `cache*` / `sync*` / `update*` / `poke*` function writing a price or
  exchange-rate storage variable; monotonic `max`/`if (cached < current)` update logic.
- `totalAssets` computed as `asset.balanceOf(this)` or `asset.balanceOf(strategy)` with no
  adjustment for unsolicited transfers.
- A rebasing/elastic token whose `balanceOf` and `totalSupply` are scaled by a stored cached
  price (conversion helpers applying the cached rate).
- A lending/liquidation oracle calling the receipt/rate getter, or an `AggregatorV3`-style
  feed whose `latestRoundData` multiplies a live receipt rate by a Chainlink answer.
- A one-sided pool-balance LP formula (`balanceOf(pool) * 2 * price / supply`) consumed by a
  collateral quote or reward calculation.
- Caps/snapshots: a maximum rate or exchange-rate snapshot (rate-cap helper, snapshot ratio,
  `maxRate`, `maxPrice`), a donor exclusion, internal accounting for deposits/rewards, or a
  share lockup on collateral.

---

## Invariant to test

> A direct transfer, forced balance change, or refresh/cache call within one transaction must
> not let an attacker increase the value of their shares, receipt, or collateral by more than
> the cost of the transfer plus fees, slippage, and any unrecovered donation or locked
> position.

Also test the inverse direction for share minting: pushing the share price *down* must not let
a depositor mint shares worth more than the deposit after the manipulation is unwound, after
accounting for the effect of the deposit itself on total assets and total supply.

---

## Audit questions

1. What is the exact consumer equation? Is the receipt/vault/share used as collateral, minted
   and redeemed, counted in a strategy NAV, or used to scale a rebasing balance?
2. Does the share/NAV/receipt rate read:
   - `token.balanceOf(address(this|strategy|pool))`,
   - ledger/internal accounting,
   - `totalAssets()`/`totalSupply()`,
   - a strategy `totalHoldings()`/`investedUnderlyingBalance()`?
   Trace each term to its lowest-level source and mark whether an outsider can move it.
3. Can anyone transfer the underlying asset directly to the vault, strategy, receipt, or pool
   and have the next read count it? Is there a `sync`/`gulp`/refresh needed, and is it
   permissionless?
4. Is the cached price refresh permissionless? Does it update up only, down only, both, or
   require a keeper? Is there a heartbeat/staleness check? Can the cache be updated in the
   same transaction as the donation/manipulation?
5. Is the conversion rate capped or snapshotted? What is the snap period, maximum growth,
   and does the cap cover all pathways (including liquidation and borrow, not just deposit)?
6. For a vault whose strategy NAV uses a pool quote, what is the quote type and can a swap
   move it? Does `S03`/`S02`/`S04` apply as a co-card?
7. For a pooled receipt whose price includes an AUM/basket leg, is that leg itself independent
   of DEX reserves? Does it include an admin/minimized AUM or a spot value? Is the basket
   priced from live reserves (`S01`/`S02`) or an independent feed?
8. What fraction of the receipt/share supply can the attacker acquire or mint before the
   donation? How much of the donation is socialized to other holders versus recoverable by the
   attacker?
9. Is the receipt/share accepted as collateral? What LTV, collateral factor, supply cap, borrow
   cap, liquidation threshold, lockup/cooldown, and available cash constrain extraction? Does
   the lending market have a price cap or sanity check on the feed?
10. Is there a rebase/elastic balance consumer (AMM pool, lending, rewards, bridge) that
    trusts displayed `balanceOf`? Does the manipulated cached price persist after the
    manipulation unwinds, and can it be reset by an admin or another call?
11. Can the attacker donate once and trigger multiple reads/consumers or repeat the cycle in
    the same transaction? Measure per-cycle profit and state changes to `totalSupply`,
    `totalAssets`, and cached price.
12. Does the protocol use `balanceOf` on a token with fee-on-transfer, rebasing, ERC-777
    hooks, or blacklist behavior that changes the accounting unexpectedly?

---

## Flash-loan attack sequence

### Route A — vault share price via strategy NAV

1. Pin the fork; record vault cash, strategy gauge/LP balance, the one-coin quote (or other
   pool-derived NAV), share supply, share price, deposit/withdraw rules, strategy guards,
   caps, and flash liquidity.
2. Flash-borrow the pool coin(s) used to skew the quote; execute the swap that moves the
   strategy's reported NAV in the direction that underprices the vault share or overstates
   collateral.
3. Deposit underlying (or acquire shares from another holder/market) at the distorted share
   price. If a deposit guard/tolerance exists, verify whether the move stays inside it or
   whether another entry path omits the guard.
4. Reverse the pool skew to restore NAV (or use a second venue/route to realize the restored
   value). Redeem/withdraw shares or use them as collateral before restoring if the consumer
   requires the temporary price.
5. Realize extracted assets, repay flash principal and fees, include swap fees/slippage,
   withdrawal fees, and any locked shares; assert final profit and no residual debt.

### Route B — receipt exchange-rate donation

1. Acquire the receipt token (mint/stake/buy) before the donation; record total supply,
   attacker share balance, `totalAssets`, conversion rate, lending LTV/caps/liquidity.
2. Flash-borrow the backing asset; transfer it directly to the receipt contract, or call the
   protocol's donation/deposit-for-others helper that increases `totalAssets` without minting
   shares to the attacker.
3. Trigger the consumer: borrow against inflated receipt collateral, redeem/mint at the
   distorted rate, or use the inflated rate in a liquidation/leverage path. If the protocol
   allows entering a market after donation, compare both orders.
4. If shares are not locked, redeem a portion to recover the attacker's pro-rata donation
   share; calculate the unrecovered cost `(1 - f) * donation` where `f` is the attacker's
   share fraction. Repay flash loans and fees.
5. Assert profit after unrecovered donation, flash fee, slippage, and any bad debt carried.

### Route C — cached rebasing price + donated reward/route quote

1. Pre-position the elastic/receipt token (hold it or mint it at the honest cached price)
   before refreshing the cache; record nominal balance, cached price, refresh interval, and
   any pool exit liquidity.
2. Donate reward tokens to the strategy (or another contract whose raw balance enters
   `totalHoldings()`), and/or move a fixed-route pool to inflate the token's route quote.
   Check whether the route quote is evaluated on `balanceOf(strategy)` plus claimable rewards.
3. Call the permissionless cache/refresh function so the cached price ratchets upward;
   confirm `displayed balance = nominal * new cached price` increases accordingly.
4. Unwind the route manipulation where possible, sell the inflated token into its exit pools,
   and repay flash liquidity. Account for the fact that the cached price may remain elevated
   and that later sellers/depositors may be harmed; evaluate whether the protocol can reset it.
5. If the cache can only be refreshed by a keeper, test whether the attacker can position
   before the next update and whether a staged/backrun path is feasible; document the blocker
   for the atomic attempt.

### Route D — one-sided pool balance / LP donation

1. Acquire LP shares or a collateral position that benefits from a higher LP price; record
   live `balanceOf(pool)`, `totalSupply`, oracle price, consumer LTV/caps.
2. Flash-borrow the token counted on the one side; transfer it directly to the pool (or call
   the pool's sync if required). The price formula moves as `2 * price * D / supply`.
3. Trigger the lending/reward/share consumer at the inflated LP price; borrow or redeem.
4. Recover the donation through LP redemption/share of pool assets if possible; repay flash
   loans and fees. Check whether the pool's withdrawal/burn math returns the donated token
   pro-rata or leaves it stranded/locked.

---

## Economics

Let `P` be the consumed share/NAV/receipt price, `A` the backing assets, and `S` the share or
receipt supply. Honest `P0 = A / S`. Suppose manipulation raises backing to `A + D` without
minting shares, so `P1 = (A + D) / S`.

If the attacker owns `s = f * S` shares:

```
mark-to-model gain on attacker's existing shares = f * D
donation cost                                     = D
recoverable donation share if shares can be burned = f * D
unrecovered donation cost                          = (1 - f) * D
```

For lending, if the inflated price is `P1` and effective LTV is `L`, the extra borrow capacity
on the attacker's shares is:

```
extra_borrow = L * f * D
```

The attack is viable only when combined extraction plus recoverable value exceeds the
unrecovered donation and all costs. The full net expression is:

```text
net = extractable_borrow_or_redeem_or_reward
    + recovered_donation_or_share_value
    - flash_principal_and_fee
    - swap_fees_and_slippage
    - unrecovered_donation
    - locked_collateral_or_share_cost
    - gas
    > 0
```

For vault share-price manipulation through a strategy quote, let `A0` be honest managed
assets, `S` existing shares, and `D` the attacker's deposit. At a distorted reported value
`A1`, shares minted `m = D * S / A1` (assuming the deposit is valued consistently). After
restoring NAV to `A0' = A0 + D` (or `A0` if the deposit is not reflected in the same way),
the attacker's redeemed value is:

```
redeem_value = m / (S + m) * A0'
```

Compare `redeem_value - D` with the round-trip pool manipulation cost (both legs' swap fees,
price impact, flash fee) and any vault withdrawal fee. If the attacker mints before a
downward NAV distortion and redeems after restoration, repeat cycles may be possible until
caps, supply, pool depth, or gas bind; sweep deposit size and target quote.

For a cached rebasing token:

```
balance_gain = nominal_balance * (cachedPrice_new - cachedPrice_old) / scale
```

The realizable gain is not `balance_gain` at par: sell the inflated balance into the actual
exit pool, include price impact and fees, and compare with the donation plus any remaining
manipulation cost. If the rebasing token is used as collateral or in a stable pool, check
whether its post-rebase price is accepted at the cached rate or immediately traded down.

For a one-sided LP formula, a donation `D` of the counted token with external price `p`:

```
ΔlpPrice = 2 * p * D / S
```

The consumer's payout change depends on the consumed amount and LTV/haircut. Compare the
payout delta with the actual donation cost, not with the oracle delta alone; the factor of
two can make the mark exceed realizable pool value and create bad debt.

---

## Safe vs vulnerable pattern

**Vulnerable shape**

```solidity
// Illustrative pseudocode, not deployed code.
function totalAssets() public view returns (uint256) {
    return asset.balanceOf(address(this)); // unsolicited transfers count
}

function convertToAssets(uint256 shares) public view returns (uint256) {
    return shares * totalAssets() / totalSupply();
}

function latestRoundData() external view returns (int256) {
    uint256 rate = receipt.convertToUnderlying(1 ether); // live balance rate
    return int256(rate * externalPrice / 1e18);          // no snapshot/cap
}
```

Also vulnerable-shaped: a vault share price that adds a strategy holding valued by
`calc_withdraw_one_coin` or `getAmountsOut`; a permissionless cache refresh that sets
`cachedPrice = currentPrice` upward with no time or source check; a holdings calculation that
adds raw `token.balanceOf(strategy)` and values it with a live route quote.

**Safer shape (conceptual)**

```solidity
// Illustrative pseudocode. Validate the chosen accounting and bounds on the fork.
uint256 internal accountedAssets; // updated only on deposits/withdrawals/reward realization

function totalAssets() public view returns (uint256) {
    return accountedAssets; // ignores unsolicited direct transfers
}

function latestRoundData() external view returns (int256) {
    uint256 rate = snapshotRate; // stored rate, or bounded live rate
    require(rate <= maxRate(), "rate cap");
    return int256(rate * externalPrice / 1e18);
}
```

Additional mitigations: use internal accounting and ignore unsolicited balances; require
reward collection + swap realization with slippage bounds before counting value; cap
conversion-rate growth against a snapshot and rate-of-change limit; use an independent
oracle/TWAP for strategy holdings rather than a one-sided exit quote or route quote; require
deposits/redeems to be proportional or charge a donation-resistant fee; lock or exclude
freshly minted shares from collateral; cap LTV/supply/borrow against receipt tokens and add
sanity bounds on feed answers; add a cooldown or separate withdrawal delay for vault NAV
manipulation paths; and expose a reset/governance path only after verifying the cache is not
permanently stuck.

---

## False positives / kill criteria

- **No value-moving consumer (for this valuation card):** a manipulable share price that is only
  displayed or used in an off-chain UI is not a finding here. If the vault/receipt entrypoint
  itself has an accounting, rounding, callback, or access bug that moves value, evaluate it under
  [`S09`](S09-logic-code-and-invariant-abuse.md).
- **Internal accounting ignores donations:** if `totalAssets` is storage-accounted and updates
  only on mint/burn/reward realization, a direct transfer does not move the rate; record the
  probe result and pivot to other legs.
- **Donation is fully socialized or unrecoverable:** if the attacker owns a tiny fraction `f`,
  cannot borrow meaningfully against the inflated value, and cannot redeem the donation back,
  `(1 - f) * D` makes the attack unprofitable; quantify it.
- **Rate cap/checkpoint blocks the move:** a snapshot cap with meaningful growth bounds can
  prevent the inflated rate from affecting collateral or rebase; verify whether the cap applies
  to every consumer and whether the attacker can manipulate within the allowed band.
- **Share mint/redeem is gated:** whitelist, deposit cap, lockup, cooldown, or non-transferable
  shares can block atomic acquisition/redemption; check whether a proxy, secondary market, or
  collateral path bypasses the gate.
- **Strategy quote does not move enough:** a `get_virtual_price`-based strategy may not move
  under a spot swap; measure the actual NAV delta and the round-trip cost before concluding.
- **Receipt cannot be acquired or borrowed against:** if the receipt is not listed as
  collateral or has no exit liquidity, even an inflated price may not be realizable.
- **External feed already caps or filters:** check the actual on-fork feed answer and whether
  the oracle wrapper enforces positivity, freshness, deviation bounds, or a maximum rate.

---

## Boundary notes

- **Donation to a pool vs wrapper:** verify whether the pool uses internal `balances(i)` or raw
  `balanceOf(pool)`. A direct donation to a StableSwap pool that tracks internal balances is
  **not** automatically S05; a donation to a strategy/vault wrapper or a one-sided pool-balance
  formula is.
- **Read-only reentrancy:** if the share rate is read during a pool callback while pool state
  or vault balances are transient, include when the consumer trusts the transient value; see
  `BOUNDARIES.md`.
- **Basket/AUM pricing:** a receipt whose price is `exchangeRate * AUM/supply` is S05 when the
  manipulated term is the receipt exchange rate; if the AUM leg itself uses DEX reserves,
  combine with `S01`/`S02`/`S03`. If the basket price is an independent off-chain feed with no
  DEX-reserve dependency, keep the AUM leg out of core and focus on the receipt donation.
- **Rebasing-token cached price:** the manipulated input may be a strategy's route quote
  (`S07`) or pool virtual price (`S03`); include those cards when tracing how the cache value
  is formed. A cached price that cannot be refreshed atomically (keeper-only, long delay) is a
  boundary/staged candidate, not an atomic finding unless another path sets it.
- **Deposit guard just below threshold:** a checkpoint/tolerance guard that allows a small
  deviation can still permit repeated small deposits/redeems; test the profitable band and
  whether caps or gas limit repetition.
