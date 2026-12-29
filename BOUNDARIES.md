# Scope Boundaries — What Belongs in This Playbook

This playbook covers two complementary classes of on-chain value-extraction bugs:

1. **Valuation/reserve manipulation (Track A):** a protocol trusts a valuation derived from
   live pool state, LP/share accounting, or a spot quote, and an attacker moves that input so a
   value-moving consumer pays out more than the attack costs. Flash liquidity often makes the
   manipulation atomic.
2. **Protocol logic/code exploitation (Track B):** an attacker abuses protocol entrypoints,
   state transitions, accounting, arithmetic, callbacks/reentrancy, access control,
   initialization/proxy behavior, token integration, or economic assumptions to move, lock,
   dilute, or destroy protocol/user value. Track B does **not** require a separate external
   valuation consumer when the vulnerable protocol path itself moves value.

Boundaries prevent two opposite errors:

1. ignoring a manipulable input just because it is wrapped in a vault, LP token, index,
   strategy, or lending oracle; and
2. rejecting a direct protocol exploit merely because no external oracle or consumer reads a
   valuation.

Use the table below to classify each candidate before deep analysis.

---

## 0. Track selection and adjacency gate

Track selection is a protocol-specific, evidence-driven decision made after breadth inventory.
Run the mandatory Protocol Triage Gate in [`AGENTS.md`](AGENTS.md): screen both tracks, build the
path-level triage table, and deep-dive one primary track at a time. Eligibility requires a
concrete value flow and code path—not a protocol category, contract name, or discovered address.
Keep other-track candidates in a deferred backlog and close out the primary track before switching.

Scope is limited to target contracts and assets plus any contract with a documented direct link to
target state/valuation/value or an explicit scope inclusion. Governance, staking/reward/incentive,
vesting, routing, periphery, and external-integration contracts found during inventory are
**adjacent** until a written value-flow or call-path link shows either:

- they consume a target valuation/state and move value (Track A), or
- a reachable target value path touches them or they can move target/user value (Track B).

Mark adjacent contracts deferred and do not deep-analyze or reverse-engineer their bytecode before
that link is recorded. Inventory completeness is not scope expansion, and a negative
primary-track result is a valid outcome rather than a reason to expand into adjacent contracts.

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
| Consumers of any above | Valuation track payouts leave through a consumer; amplification/caps determine exploitability | borrow/LTV/liquidation, share mint/redeem, reward mint, join/exit, rebase/swap, rebalance | `S08` |
| Protocol logic, accounting & invariant abuse | An attacker-controlled entrypoint or sequence breaks an invariant, state transition, arithmetic/boundary condition, callback/reentrancy assumption, authorization/initialization/proxy check, or token/economic assumption and moves, locks, dilutes, or misprices protocol/user value | deposits/withdrawals, swap/liquidity add/remove, mint/burn/redeem, claim, liquidation, settlement, callbacks, accounting sync, access/init/proxy functions, token hooks | `S09` |

---

## 2. Boundary mechanism cases

Evaluate these when they are part of a value-extraction path; use the relevant card and promote
to core when the attacker can reach material value. (Contract-level adjacency is gated separately
in section 0.)

| Case | Promote to core when... | Keep at boundary / reject when... |
|---|---|---|
| TWAP / cumulative-price oracle | Short window, insufficient observation history/cardinality, spot fallback, keeper-updated average, or manipulation can be held across the averaging window at low cost | Long, liquid, multi-venue window with real cost; no spot fallback; attacker cannot move it in the same transaction |
| Read-only reentrancy | A price view reads transient pool balances/virtual price during a callback and a consumer trusts it, **or** a value-moving protocol entrypoint uses/handles transient state unsafely (`S09`) | Reentrancy/read-only inconsistency with no value-moving path and no material loss |
| Branded / push / off-chain feed | Answer is computed from DEX spot/reserves, uses a DEX fallback, or its formation market is the same shallow pair we can push | Independent feed formed elsewhere with no attacker-controlled on-chain input |
| Direct donation / forced transfer | It changes `balanceOf(pool)`, vault `totalAssets`, receipt/share rate, strategy `totalHoldings`, or a cached price consumed by a consumer, or changes direct pool accounting/share value (`S09`) | Donation has no value-moving path or is fully socialized with no extraction/dilution |
| Protocol-internal accounting | It changes DEX/LP/index share value, a spot valuation formula, direct payouts/supply/debt, or lets repeated calls extract value (`S09`) | Issue is purely cosmetic or cannot move, lock, dilute, or misprice material value |
| Liquidation / bad-debt path | Manipulated spot/LP value or faulty liquidation logic drives collateral seizure or bad debt and can be atomically self-liquidated/realized | Liquidation uses independent prices and has no manipulable input or logic/accounting defect, or produces no material value transfer |
| Strategy/vault NAV | Strategy reports holdings through live pool balances/quotations (`calc_withdraw_one_coin`, `getAmountsOut`, pool `balanceOf`) that flow into share price or collateral value | Strategy NAV uses genuinely independent accounting and no market-state input |
| Oracle wrapper anchored to a DEX quote | Wrapper multiplies a spot/DEX quote by an independent feed; the DEX factor can be moved | Wrapper uses only an independent feed; DEX quote is informational only |

---

## 3. Out of core (do not open core cards for these)

- **Order-book / perpetual / options midpoint, vAMM, last-trade, or signed off-chain price**
  with no attacker-controlled on-chain path.
- **CEX-only manipulation** or purely off-chain price formation.
- **Private-key compromise, frontend/DNS/phishing, or off-chain governance attacks** without
  an exploitable on-chain code path.
- **Cosmetic math/rounding inconsistencies, gas-only griefing, view-only inconsistencies, or
  unreachable logic bugs** that cannot move, lock, dilute, or misprice material value.
- **Immutable admin/owner drains or intended admin powers** that are not an authorization or
  initialization bug and require legitimate privileged keys.
- **Stale/frozen independent oracle issues** where no attacker-controlled on-chain input
  exists and no protocol logic/accounting path is broken; report under a general oracle review
  if relevant.
- **Generic tokenomics / emission / interest-rate complaints** with no reachable code path that
  transfers, mints, burns, locks, dilutes, or misprices material value.
- **Adjacent/peripheral contracts** without a written value-flow or reachable value-path link to
  the target; keep them deferred rather than opening an audit on them.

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
   only uses its own internal order-book/vAMM price, it stays out of core for Track A (but a
   separate logic/code flaw in settlement can still be `S09`).
6. **Short keeper-updated TWAP used by a lending market.** Boundary `TWAP` → promoted to
   `S01`/`S07` when the update window/cadence and pool depth make atomic or near-atomic
   manipulation cheap; otherwise document as a boundary note.
7. **Direct pool accounting/reentrancy/rounding/access-control flaw extracts pooled assets
   without any external valuation consumer.** Core: `S09`; the pool's own value-moving
   entrypoint is the sink. Pair with `S03`/`S05` only when a valuation/share formula is part of
   the broken invariant.
8. **Authorization or initialization bug lets an attacker change state that controls a
   withdraw/mint/claim path.** Core: `S09` + the relevant value-moving sink; prove the
   attacker can actually reach the asset transfer or supply/debt change.

---

## 5. Source-selection boundary (provenance)

Only incidents with accessible deployed/official source code or verified source artifacts
are used to ground card code signals. Some dataset entries are screened out when:

- the official repository lacks the deployed vulnerable oracle/implementation;
- the issue has no on-chain value-moving path, only a cosmetic or off-chain effect;
- only a reproduction flow exists without the underlying verified protocol source.

Excluded entries remain documented in [`SOURCES.md`](SOURCES.md) with the reason; they are
not used as card evidence.
