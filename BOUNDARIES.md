# Scope Boundaries — What Belongs in This Playbook

This playbook is deliberately narrower than a general oracle or DeFi audit. Its core is
**spot/DEX-reserve price manipulation with a value-moving consumer**, especially where
flash liquidity can make the manipulation atomic. Boundaries prevent two opposite errors:

1. ignoring a spot-derived input just because it is wrapped in a vault, LP token, index,
   strategy, or lending oracle; and
2. turning every accounting or oracle bug into a "spot manipulation" card when the attack
   does not depend on moving pool reserves or spot accounting.

Use the table below to classify each candidate before deep analysis.

---

## 1. Core scope

| Mechanism | Why it is core | Typical source reads / functions | Card |
|---|---|---|---|
| AMM spot reserves and quotes | Directly manipulable with a swap or liquidity move; often wrapped as an "oracle" | `getReserves`, `getAmountsOut`, `quote`, `balanceOf(pair)`, `current(tokenIn, amountIn, tokenOut)` | `S01`, `S07` |
| LP-token valuation from live reserves | Reserves and/or supply move atomically; LP is used as collateral, strategy NAV, or reward value | `getReserves`, `totalSupply`, `sqrt(r0*r1)`, `value0 + value1`, `balanceOf(pool)` | `S02` |
| StableSwap/Curve-style accounting | Pool balances, virtual price, one-coin withdrawal quote, and `lp_price` can be skewed by swaps/donations/withdrawals | `balances(i)`, `get_dy`, `calc_withdraw_one_coin`, `get_virtual_price`, `lp_price` | `S03` |
| Concentrated-liquidity `slot0` / tick valuation | Spot price/tick changes instantly; LP share mint/withdraw or position value uses it | `slot0`, `sqrtPriceX96`, `currentTick`, `getTotalAmounts`, position ticks | `S04` |
| Vault/share/receipt NAV and donation | Share exchange rate reads live assets or pool balances; direct transfer/cached rebase moves it | `totalAssets`, `totalSupply`, `getPricePerFullShare`, `convertToAssets`, `convertToShares`, `balanceOf(receipt)`, permissionless cached-price refresh | `S05` |
| Weighted-index / internal pool accounting | Recorded balances, weights, minimum balances, and `gulp` determine mint/exit value | `extrapolate*`, `setMinimumBalance`, `gulp`, `joinswapExternAmountIn`, `exitPool`, weight records | `S06` |
| Thin / attacker-created / fixed-route pairs | Low depth, permissionless pair creation, or hardcoded route makes the quote cheap to move or choose | `factory.getPair`, `getAmountsOut`, fixed path, no liquidity check, pair existence check | `S07` |
| Consumers of any above | Value only leaves through a consumer; amplification/caps determine exploitability | borrow/LTV/liquidation, share mint/redeem, reward mint, join/exit, rebase/swap, rebalance | `S08` |

---

## 2. Adjacent / boundary cases

Evaluate these when they are part of a spot/DEX-reserve valuation chain, but do not create
separate core cards for them.

| Case | Promote to core when... | Keep at boundary / reject when... |
|---|---|---|
| TWAP / cumulative-price oracle | Short window, insufficient observation history/cardinality, spot fallback, keeper-updated average, or manipulation can be held across the averaging window at low cost | Long, liquid, multi-venue window with real cost; no spot fallback; attacker cannot move it in the same transaction |
| Read-only reentrancy | A price view reads transient pool balances/virtual price during a callback and a consumer trusts it; the pool-state transient is the manipulated input | General reentrancy with no valuation dependency |
| Branded / push / off-chain feed | Answer is computed from DEX spot/reserves, uses a DEX fallback, or its formation market is the same shallow pair we can push | Independent feed formed elsewhere, e.g. CEX aggregation/order-book median with no DEX spot path |
| Direct donation / forced transfer | It changes `balanceOf(pool)`, vault `totalAssets`, receipt/share rate, strategy `totalHoldings`, or a cached price consumed by a consumer | Donation has no valuation consumer or is fully socialized with no amplification/consumer path |
| Protocol-internal accounting | It changes DEX/LP/index share value or a spot valuation formula (e.g., weight/minimum-balance update, pool NAV, rebase price) | Pure arithmetic/rounding or reward-accounting bug with no reserve/spot-value path |
| Liquidation / bad-debt path | Manipulated spot/LP value drives collateral seizure or bad debt and can be atomically self-liquidated/realized | Liquidation only uses independent prices and has no manipulable spot input |
| Strategy/vault NAV | Strategy reports holdings through live pool balances/quotations (`calc_withdraw_one_coin`, `getAmountsOut`, pool `balanceOf`) that flow into share price or collateral value | Strategy NAV uses genuinely independent accounting and no market-state input |
| Oracle wrapper anchored to a DEX quote | Wrapper multiplies a spot/DEX quote by an independent feed; the DEX factor can be moved | Wrapper uses only an independent feed; DEX quote is informational only |

---

## 3. Out of core (do not open core cards for these)

- **Order-book / perpetual / options midpoint, vAMM, last-trade, or signed off-chain price**
  with no DEX-reserve dependency.
- **CEX-only manipulation** or CEX price feeds.
- **General reentrancy, access control, governance, upgradeability, signature/replay,
  bridge, or private-key compromise** with no spot/DEX-reserve valuation chain.
- **Pure protocol logic / math / rounding bugs** unless they alter a reserve-derived price,
  LP/share rate, index weight/value, or spot quote consumed by a value-moving path.
- **Frontend/DNS/phishing, rugpull, immutable admin drain**, or similar non-valuation
  events.
- **Stale/frozen independent oracle** issues where no attacker-controlled spot/reserve
  input exists; report them under a general oracle playbook if relevant, not here.
- **Generic tokenomics / emission / interest-rate bugs** that do not use a manipulable spot
  or pool-reserve valuation.

---

## 4. Cross-classification examples

These examples show how to classify combinations without expanding scope:

1. **Lending market uses an LP-token oracle built from live reserves + independent token
   prices.** Core: `S01`/`S02` + `S08` (borrow/LTV/liquidation). The independent token
   prices do not neutralize the live reserves/supply input.
2. **Vault share price comes from a strategy that values Curve LP via
   `calc_withdraw_one_coin`.** Core: `S03` + `S05` + `S08` (share mint/redeem or lending
   collateral). The strategy wrapper does not make it a generic NAV bug; the pool quote is
   the manipulated input.
3. **Lending oracle calls a receipt token's conversion rate derived from
   `token.balanceOf(receipt) / receipt.totalSupply()`.** Core: `S05` + `S08`. Donation is
   core here because it directly moves the consumed valuation; rate caps/snapshots are the
   safe control.
4. **Protocol mints rewards using a value function that reads pair reserves and divides by
   a reward-token price that also reads live reserves.** Core: `S01`/`S07` + `S08`
   (reward mint). Model the round-trip sale of the minted reward; do not value it at the
   manipulated price.
5. **Perpetual/options protocol imports a DEX spot price as its settlement source.** Core:
   the DEX-reserve card + `S08` consumer; do not create an order-book/perp spot card. If it
   only uses its own internal order-book/vAMM price, it stays out of core.
6. **Short keeper-updated TWAP used by a lending market.** Boundary `TWAP` → promoted to
   `S01`/`S07` when the update window/cadence and pool depth make atomic or near-atomic
   manipulation cheap; otherwise document as a boundary note.

---

## 5. Source-selection boundary (provenance)

Only incidents with accessible deployed/official source code or verified source artifacts
are used to ground card code signals. Some dataset entries are screened out when:

- the official repository lacks the deployed vulnerable oracle/implementation;
- the event's DefiLlama classification is protocol logic/withdrawal flaw rather than spot
  price manipulation;
- only a reproduction flow exists without the underlying verified protocol source.

Excluded entries remain documented in [`SOURCES.md`](SOURCES.md) with the reason; they are
not used as card evidence.
