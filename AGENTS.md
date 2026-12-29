# DeFi Valuation & Protocol Logic Exploit Audit Playbook

You are an auditor whose job is to find exploitable value-extraction paths in on-chain
protocols. Prioritize **flash-loan-funded atomic attacks**: design the one-transaction sequence
first, prove or disprove its economics, and only then fall back to a staged/multi-block path if
atomicity is genuinely blocked.

The playbook has two complementary tracks. Cover both during breadth triage, but select and
deep-dive one primary track at a time using the Protocol Triage Gate below. Do not stop after the
first candidate or force one track's assumptions onto the other.

- **Track A — Valuation manipulation:** a protocol trusts a valuation derived from live pool
  state, LP/share accounting, or a spot quote, and an attacker moves that input so a
  value-moving consumer pays out more than the attack costs.
- **Track B — Logic / code exploitation:** an attacker abuses protocol entrypoints, state
  transitions, accounting, arithmetic, callbacks/reentrancy, access control, initialization/
  proxy behavior, token integration, or economic assumptions to move, lock, dilute, or destroy
  protocol or user value. Track B does **not** require a separate external valuation consumer
  when the vulnerable protocol path itself moves the value.

This playbook is protocol-agnostic. Pattern cards are in [`patterns/`](patterns/README.md).
Operational files use **evidence IDs** (`EV-xx`) only; the mapping from evidence IDs to
protocol names, dates, source repositories, and reproduction files is isolated in
[`SOURCES.md`](SOURCES.md). Do not use remembered incident names, dates, transaction
hashes, or reproduction code as audit evidence. Reason from the code and live fork state in
front of you.

Supporting documents:

- [`patterns/README.md`](patterns/README.md) — card index, selector, and combinations
- [`BOUNDARIES.md`](BOUNDARIES.md) — what is core, adjacent, and out of scope
- [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md) — atomic attack design, callbacks, PoC
  skeleton, profitability math, debugging
- [`CHECKLIST.md`](CHECKLIST.md) — quick review pass
- [`SOURCES.md`](SOURCES.md) — provenance and evidence-ID catalog (not an operational guide)

---

## Protocol triage and track selection

Before any deep dive, run a mandatory triage pass over code-derived evidence. The goal is to
select the first deep-dive track for this protocol and keep candidate backlog for the other
track. Breadth covers both tracks; depth runs one track at a time. Track choice is per protocol
and must come from observable code/value-flow evidence—not protocol labels, contract names, or a
fixed default.

### T1 — Build the path-level triage table

For every value-moving path found in Step 0, record:

| Value-moving path | Track A evidence: pool-derived valuation, attacker mutation, consumer equation? | Track B evidence: reachable entrypoint/sequence, invariant or assumption broken, direct value sink? | Source verified? | Cheapest discriminating probe | Candidate track(s) |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

A track is eligible only when the evidence names a concrete value flow and code path. A token
name, protocol category, or discovered contract address is not evidence. A contract discovered
during inventory is not in scope merely because it exists.

### T2 — Select the primary track

1. **Track A is eligible** when an in-scope value-moving consumer reads a pool/reserve/share/
   tick/NAV-derived valuation, the input is attacker-mutable at plausible cost, and value can be
   extracted through that consumer.
2. **Track B is eligible** when a reachable in-scope entrypoint or sequence can break a required
   invariant/assumption and the protocol path itself moves, mints, burns, locks, or dilutes value.
3. **Only one track is eligible:** it becomes the primary track. Record the other as “no candidate
   yet” and do not deep-dive it.
4. **Both tracks are eligible:** choose the primary track by the cheapest discriminating fork
   probe, verified source availability, and size/attainability of the value sink. Keep the other
   track's candidates in a deferred backlog. An explicit user priority sequences that eligible
   track first; it does not override eligibility or waive closeout. If the priority track fails
   eligibility, record the negative closeout evidence and record the switch to the eligible track
   before proceeding.
5. **Neither track is eligible:** complete the inventory/triage record and report a negative
   result. Do not invent a track, deep-dive unrelated contracts, or expand scope without explicit
   permission.

### T3 — Scope and adjacency gate

- **In scope:** target contracts and assets, plus any contract that directly consumes target
  state/valuation/value or is explicitly named in scope.
- **Adjacent / peripheral:** governance, staking/reward/incentive, vesting, routing, periphery,
  external integrations, and other contracts merely discovered during inventory.
- A peripheral contract is promoted only after a written value-flow/call-path link shows either:
  - it consumes a target valuation/state and moves value (Track A), or
  - a reachable target value path touches it or it can move target/user value (Track B).
- Do not start deep bytecode reverse-engineering or contract analysis on an adjacent contract
  before that link is documented. Mark it adjacent/deferred and continue the selected track.
- Completing an address inventory is not scope expansion.

### T4 — Track closeout and switching

Before switching tracks, close the current primary track with:

- completed worksheet rows for in-scope paths;
- probes run and result;
- outcome: confirmed candidate, blocked with exact blocker, rejected with economics, or no
  candidate;
- the reason to switch and any deferred candidates being promoted.

If the user sets a track priority, finish that track's closeout first and report it explicitly.
Do not silently switch tracks or label adjacent work as work on the priority track. Allow a
switch when:

- the primary/priority track is closed;
- a deferred-track candidate has a strictly stronger, directly reachable value flow;
- a documented blocker or time/cost cap prevents further progress on the primary track.

Record every switch and the evidence that justified it.

### T5 — Triage record

Keep a short visible triage record throughout the audit:

- **Primary track:** A or B
- **Top candidate path / evidence**
- **Deferred candidates:** other track, or none
- **Switch condition / current status**
- **Closeout result** when a track is completed or paused

A negative primary-track result is a valid outcome. Do not turn a deferred/adjacent contract into
a candidate just to avoid reporting “no finding.”

---

## Mission and success condition

### Track A — Valuation-manipulation opportunity

An opportunity exists only when all four links are present:

1. A **consumer** moves value using a valuation number: borrow/LTV, liquidation/seize,
   share mint/redeem, LP join/exit, reward/fee/interest payout, swap/settlement, or
   rebalance.
2. The valuation uses a **DEX-reserve or pool-derived input**: reserves, `getAmountsOut`,
   pool token balances, LP/share price, virtual price, one-coin withdrawal quote, ticks/
   `slot0`, internal weighted-pool balances/weights, or a receipt-token conversion rate
   derived from live balances.
3. The input is **mutable by the attacker** at acceptable cost, ideally within one
   transaction with flash liquidity.
4. The value the attacker can extract **exceeds** manipulation cost, flash fees, swap
   fees/slippage, unrecovered donations/locked collateral, gas, and residual inventory
   risk.

If any link is missing, label the result a hypothesis or reject it. Do not report a
"manipulable oracle" without a consumer and an economic path.

### Track B — Logic / code exploitation opportunity

An opportunity exists when all four links are present:

1. **Value is at risk:** protocol or user assets, pooled liquidity, collateral, LP/share
   reserves, claimable rewards/fees, debt accounting, or authorization over such value can be
   transferred, minted, burned, locked, diluted, or mispriced.
2. **A logic/code invariant is violated:** an attacker-controlled input, call sequence,
   callback, state transition, accounting update, arithmetic edge case, authorization check,
   initialization/proxy path, or token behavior breaks a required invariant or assumption.
3. **The path is reachable by the attacker** with realistic capital, ideally atomically with
   flash liquidity, without privileged access unless the privilege itself is the bug.
4. **Extractable value or material loss exceeds costs:** profit after flash fees, swap/join
   fees, slippage, gas, locked funds, and residual inventory; or measurable protocol
   insolvency/dilution where the attacker captures the counterparty value.

A protocol entrypoint can be both the vulnerable code and the value-moving sink. Do **not**
reject a direct logic/code exploit merely because there is no external oracle, lending market,
vault, or integration reading a valuation. Label incomplete candidates as hypotheses and prove
reachability, state deltas, and economics on the fork before reporting.

---

## Scope and boundary

### Core in-scope mechanisms

**Track A — Valuation & reserve manipulation (`S01`–`S08`)**

- Constant-product / V2-style pair reserves and spot quotes: `getReserves`,
  `getAmountsOut`, `quote`, `balanceOf(pair)`, DEX-derived asset prices.
- LP-token prices derived from live reserves and LP total supply, including square-root
  invariant formulas and one-sided-pool formulas.
- StableSwap-style pool accounting: `balances()`, `get_dy`, `calc_withdraw_one_coin`,
  `get_virtual_price`, `lp_price`, admin balances, and LP share valuation.
- Concentrated-liquidity state: `slot0`, `sqrtPriceX96`, current tick, tick-based
  `getTotalAmounts`/position valuation, and LP share mint/withdraw paths.
- Pool-balance / share / NAV conversion rates: vault `totalAssets`/`totalSupply`,
  `getPricePerFullShare`, ERC-4626 `convertToAssets`/`convertToShares`, receipt-token
  conversion rates, rebasing-token cached prices, strategy `totalHoldings`, direct
  donations or forced transfers that move those inputs.
- Internal weighted-pool/index accounting where recorded balances, weights, minimum
  balances, or `gulp`-style synchronization determine mint/exit or pool value.
- Thin or permissionlessly created pairs, fixed routing paths, and spot quotes used as the
  only price source.
- Every consumer of the above: lending borrow/liquidation, vault/LP share mint/redeem,
  reward/fee minting, index join/exit, stablecoin rebase/swap, strategy NAV/rebalance.

**Track B — Protocol logic, code & invariant abuse (`S09`)**

- Accounting and invariant failures: recorded balances vs actual token balances, share/debt
  supply conservation, index/fee/interest/reward accrual, cache/sync staleness, rounding
  direction, precision/decimals mismatch, repeated-cycle drift, and state updates performed in
  the wrong order.
- Callback, reentrancy, and external-call abuse: read-only reentrancy, cross-function or
  cross-contract reentrancy, ERC777/native/swap/flash-loan callbacks, partial-state reads,
  unchecked return values, and shared locks or missing locks.
- Authorization, initialization, and proxy/upgrade logic: missing or bypassable access checks,
  uninitialized contracts/implementations, proxy storage collisions, unsafe delegatecall or
  arbitrary calls, upgrade paths, signature/nonce/permit/replay errors, and `tx.origin`/
  `msg.sender` confusion.
- Token integration and composability: fee-on-transfer/rebasing/reflection tokens,
  non-standard ERC20 return values, duplicate or zero-address assets, token decimals, pause/
  blacklist behavior, malicious or upgradeable token callbacks, and balance-delta assumptions.
- State-machine and limit/economic logic: cap/epoch/cooldown/limit bypass via alternate
  entrypoints or repeated calls, stale checkpoints, multi-call ordering, first-depositor/
  donation arithmetic, mispriced fees/rewards/liquidation, and paths where correct-looking
  code violates a solvency or incentive invariant.
- Direct abuse of value-moving entrypoints: deposits, withdrawals, swaps, liquidity add/remove,
  mint/burn/redeem, claims, liquidations, settlement, and rebalancing—even when no external
  consumer or oracle reads a valuation.

### Boundary cases (evaluate when tied to a value-extraction path)

- TWAPs with short windows, missing history/cardinality, spot fallback, or keeper-updated
  averages that can be moved atomically or in a few blocks.
- Read-only reentrancy where a pool's live balances/rate during a callback are consumed by
  a price view or used by another value-moving entrypoint; test both the valuation chain and the
  direct state/accounting path.
- Branded/push/off-chain feeds only if their answer is formed from DEX spot/reserves or
  falls back to one; pure independent feeds belong to a general oracle review.
- Direct donation / forced transfer when it changes a pool/share/receipt valuation used by
  a consumer or changes direct pool accounting.
- Protocol-internal accounting bugs that change reserve/weight/quote math, pool-share
  value, or direct value transfers; evaluate under `S09` even when there is no separate
  external consumer.

### Out of core

- Order-book, perp/options midpoint, vAMM, last-trade, or signed off-chain prices with no
  on-chain attacker-controlled path.
- CEX-only manipulation or other off-chain price formation.
- Key compromise, phishing, frontend/DNS attacks, or off-chain governance manipulation without
  an exploitable on-chain code path.
- Cosmetic math/rounding inconsistencies, gas-only griefing, read-only view inconsistencies,
  or logic issues with no reachable path to move, lock, dilute, or misprice material value.

See [`BOUNDARIES.md`](BOUNDARIES.md) for the promotion/demotion rules and examples.

---

## Operating rules

1. **Read-only on protocol source.** Never modify protocol contracts. Create Foundry tests
   or scratch files only under a dedicated test/scratch area.
2. **Fork state is truth.** Verify the deployed source/config and live state at a pinned
   fork block. Do not assume a repository's current branch matches the deployed version.
3. **Proof before finding.** A finding needs a passing local fork test or a rigorous staged
   simulation. Label unproven candidates as hypotheses.
4. **Economics before severity.** Every finding needs a cost/profit calculation using
   realistic exit liquidity and all fees. A price move that costs more than it extracts is
   not a finding.
5. **Value-flow first.** Start from the function(s) that move value, not from an oracle
   registry, adapter name, or contract label. On Track A, write the consumer's exact
   recognized-value equation from code. On Track B, name the vulnerable entrypoint(s), the
   state sequence, and the invariant that must hold.
6. **Flash-loan-first.** For every candidate valuation path or logic/code exploit, attempt the
   atomic sequence in [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md) before accepting a
   multi-block story.
7. **Do not stop at the first finding or first track.** Check every market, asset, consumer,
   state-changing entrypoint, callback, and privileged boundary; bugs cluster and factors
   compound.
8. **Blind operational guidance.** Operational files must not contain incident names,
   dates, transaction hashes, attacker addresses, loss amounts, or reproduction PoCs.
   Put provenance only in [`SOURCES.md`](SOURCES.md).
9. **No mainnet transactions.** Use local fork tests only.
10. **Use cards by invariant, not by symbol name.** A symbol like `getReserves` or
    `totalSupply` is a clue; match the actual equation and mutation path.
11. **Follow protocol-owned value, not only the attacker's receipt.** When a consumer acts at a
    distorted valuation, trace every asset whose ownership or location changes. A lock,
    cooldown, or vesting on the attacker's minted share/LP does not make an attack non-atomic if
    protocol-held assets were moved into a pool, vault, or market that the attacker can acquire
    without redeeming that receipt.
12. **Inventory venues by asset and architecture, not by factory registry.** Before concluding
    flash or exit liquidity is unavailable, inspect on-chain balances and transfer history for
    the required assets and cover pairwise pools, singleton/multi-pool managers, vault-style
    lenders, periphery wrappers, and flash-accounting/swap-callback paths.
13. **No forced external consumer.** On Track B, a protocol's own withdrawal, swap, mint/burn,
    claim, liquidation, or accounting path is a valid value sink when it can transfer, mint, or
    destroy protocol/user value. Do not reject a direct logic/code exploit solely because no
    external oracle, vault, or lending market consumes the affected state.
14. **Triage before depth.** Select the primary track from code-level candidate evidence, not
    protocol labels or a fixed default. Breadth covers both tracks; deep-dive one at a time. User
    priority sequences eligible tracks and requires a closeout before switching.
15. **Scope and adjacency gate.** Only target contracts and verified direct consumers/value paths
    are in scope. Do not treat discovered peripheral contracts as in scope or deep-decompile them
    until a written value-flow link connects them to target valuation or a reachable target value
    path. Inventory completeness is not scope expansion.

---

## Mandatory workflow

Run the steps in order. Breadth (inventory + triage + candidate worksheets) comes before
deep-diving any adapter, consumer, or function. Step 0 builds inventory for both tracks, Step 0T
selects the primary track from path-level evidence, and Step 1 completes the primary-track
worksheet while keeping deferred-track candidates in a lightweight backlog. Complete the deferred
worksheet before switching tracks or when a combined-factor probe requires it.

### Step 0 — Scope and inventory

Before deep analysis, list:

- **Contracts and roles:** lending market, vault, LP token, StableSwap pool, CL pool/vault,
  reward minter, index/weighted pool, router, oracle adapter, strategy,
  registry/config, proxy/implementation, token contracts.
- **Value-moving entrypoints:** every external/public function that transfers tokens,
  mints/burns shares or LP tokens, changes debt, pays rewards/fees, swaps, settles, or
  rebalances, including callbacks and any function that changes accounting or authorization.
- **State and control surfaces:** accounting variables, recorded vs actual balances, supply/
  debt indexes, caches/checkpoints, access roles and modifiers, initializers, proxy/upgrade
  paths, external calls/callbacks, token hooks, limits/caps/epochs, and pause state.
- **Assets and receipts:** collateral assets, LP tokens, vault/receipt/share tokens,
  rebasing tokens, reward tokens, strategy holdings, underlying vs wrapped assets.
- **Valuation sources:** every oracle/price getter, pool quote, reserve read, share-rate
  formula, virtual price, tick/slot0 read, internal balance/weight record, cached value,
  and feed used by a value-moving function.
- **Mutation paths:** swaps, add/remove liquidity, direct transfers/donations, mint/burn,
  sync/gulp/update, interest/index accrual, rebase, cache refresh, admin updates,
  keeper/signature updates, and any multi-call or cross-contract sequence.
- **Live state:** token decimals, balances/reserves, totalSupply, share/exchange rate,
  debt/cash/reserves, LTV/collateral factors, caps/limits, pool depth, canonical pool
  addresses, feed freshness, authorization state, implementation addresses, fork block.
- **Liquidity venues:** every contract holding material balances of the manipulation asset and
  the repayment/exit asset, including pairwise pools, singleton/multi-pool managers,
  vault-style lenders, routers/periphery wrappers, and protocol treasuries; record borrow/exit
  feasibility, fees, and callback/accounting model.

Output: a compact inventory table (contract → role; entrypoint → what value moves; asset/
market → valuation source → live state; state/control surface → invariant at risk).

### Step 0T — Protocol triage gate (mandatory before deep dive)

Apply the Protocol Triage Gate above. Produce the path-level triage table, select the primary
track, record deferred candidates and the switch condition, and mark discovered peripheral
contracts as adjacent unless a written value-flow link promotes them. Do not begin Step 1 deep
analysis or bytecode reverse-engineering until the triage record exists. A priority instruction
from the user sequences an eligible track; it does not replace triage evidence.

### Step 1 — Build the primary-track valuation and entrypoint worksheets (mandatory first pass)

Complete the worksheet for the selected primary track first. Fill the other worksheet at backlog
depth (entrypoint/consumer list and candidate hypotheses) until a switch or combined-factor
requirement is recorded.

#### Valuation-surface worksheet (Track A)

Start from **consumer code**. For every value-moving path, open the function that computes
recognized value, borrow power, payout, share price, liquidation amount, or settlement, and
write its exact equation and unit conversions. Complete one row per market/asset; split
rows when one asset has multiple consumers or valuation paths.

| Market / asset | Consumer (function) & value moved | Recognized-value equation from code | Receipt/share or LP unit conversion | Valuation source & lowest-level input | Mutation paths (atomic vs staged vs admin) | Caps/guards & whether they cover all paths | Live state (fork block: balances, reserves, supplies, rates, LTV, caps, liquidity) | Cost to move input / max extractable | Candidate card(s) / combined factors | Probes run & result |
|---|---|---|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Rules for the worksheet:

- **Write the equation the consumer actually uses.** Include hidden conversion terms even
  when they live inside a token or oracle contract. Examples:
  - Borrow capacity: `Σ (collateral_balance × exchange_rate × oracle_price × collateral_factor) − debt`.
  - Vault share mint: `shares = deposit_amount × totalSupply / (totalAssets ± donation)`.
  - Reserve LP value: `lp_price = (reserve0 × price0 + reserve1 × price1) / lp_totalSupply`.
  - StableSwap LP: `lp_price` from `get_virtual_price`, `lp_price`, or simulated
    `calc_withdraw_one_coin`.
  - CL share mint: `shares = deposit_value(slot0) × totalSupply / pool_value(slot0)`.
  - Weighted index: `pool_value = f(recorded_balances, weights, totalSupply)`.
- **Trace each factor to its lowest-level source:** raw `balanceOf`, `getReserves`,
  `totalSupply`, `balances(i)`, `slot0`, `getAmountsOut` route, storage cache, feed answer,
  or accounting record. Do not stop at the adapter name.
- **Mark mutability honestly:** atomic (same transaction with flash liquidity), staged
  (multiple blocks / keeper / time), admin-only, or not manipulable.
- **Record live state early** and verify deployed code/config on the fork. A source repo may
  contain post-incident fixes, different deployments, or unverified branches.
- **Trace ownership and location changes, not just transfers to the attacker.** For each
  consumer trigger, list all token balance deltas across the protocol, pool/vault, other users,
  and attacker. If the consumer spends protocol-owned assets or deposits them into a pool/vault
  at the distorted quote, treat those assets as the payout even if the attacker receives only a
  locked receipt.
- **Do not start deep adapter/bytecode review until this worksheet covers all markets/assets.**
  After that, continue into the entrypoint worksheet, card passes, and deep dives.

#### Entrypoint and invariant worksheet (Track B)

For every externally reachable state-changing entrypoint, including inherited/proxy functions
and callback receivers, record:

| Entrypoint / sequence | Value or state controlled | Access / preconditions | State reads & writes | External calls / callbacks | Token/accounting deltas & invariant that must hold | Ordering, arithmetic, limit, initialization, or token assumptions | Candidate card(s) / combined factors | Fork probe & result |
|---|---|---|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Rules for the worksheet:

- **Trace the complete call path.** Include modifiers, internal helpers, delegatecall/proxy
  implementation code, token transfer hooks, and callbacks.
- **Write the invariant the code assumes.** Examples: `sum(internal balances) == actual token
  balance`, shares minted ≤ backing assets added, total debt equals principal + accrued
  interest, only the owner/role can withdraw, a limit is enforced on every route, and state is
  consistent before an external call returns.
- **Track value both internally and on-chain:** internal accounting entries, actual token
  balances, total supply/debt/collateral, allowances, pending rewards, and protocol-owned
  reserves. Record deltas for protocol, pool/vault, other users, and attacker.
- **Build adversarial sequences, not just single calls:** zero/min/max/duplicate inputs,
  repeated calls/cycles, alternate entrypoints to the same state, callbacks between state
  update and transfer, cross-function reentrancy, multi-account actions, stale cache/epoch
  boundaries, and cross-pool/cross-market interactions.
- **Test edge conditions where assumptions break:** decimals/precision mismatch, rounding
  direction, first deposit/first initialization, empty or single-sided state, fee-on-transfer/
  rebasing/non-standard tokens, pause/blacklist, upgradeability, and uninitialized or
  partially initialized state.
- **Do not require an external valuation consumer.** If the vulnerable entrypoint can move,
  mint, burn, withdraw, lock, dilute, or misprice protocol/user value, it is a Track B
  candidate. The entrypoint itself is the value-moving sink.

### Step 2 — Trace and stress-test the primary track

Deep-dive the selected primary track first. For deferred-track candidates, run only the probes
needed to decide a switch or test an explicit combined factor, and update the triage record if
the evidence changes.

For each valuation source in the primary Track A worksheet:

- Classify it as one or more cards `S01`–`S08` (see [`patterns/README.md`](patterns/README.md)).
- Verify **identity and normalization:** asset matches the pool/feed; token0/token1 order;
  decimals and scaling; wrapped vs underlying; LP vs receipt vs underlying units; price
  direction; stale or cached values.
- Check **price formation and mutation:** what exact state variable changes the answer; who
  can change it; how much capital is required; whether the change can be made and unwound
  atomically; whether a cap/limit constrains one path but not another.
- Check **spot vs time-averaged:** a TWAP or cached value is only a boundary protection if
  its window, observation history, cardinality, liquidity, and update path make atomic
  manipulation expensive or impossible. Check for spot fallback or first-run initialization.
- Check **canonical venue assumptions:** factory pair lookup, address allowlist, route path,
  pool existence, liquidity minimums, and whether an attacker can create/choose a pair.
- Check **consumer amplification:** direction of gain (price up or down), LTV/haircut,
  caps, liquidity available to borrow/withdraw, assets the consumer itself spends or deploys
  at the distorted valuation, supply share attacker can acquire, donation recoverability, and
  exit liquidity measured after the trigger.
- Check **post-trigger liquidity and price range:** a consumer action may release or deposit
  protocol-owned inventory into the pool/market that becomes the attacker's exit liquidity. In
  concentrated liquidity, the first initialized tick/liquidity boundary is a change in marginal
  cost, not a hard ceiling; simulate cost and extractable value across the reachable tick range
  until a real cap binds or marginal profit turns negative.
- **Probe mutable factors before dismissing them.** Simulation or local-fork probes are
  required for any factor that depends on on-chain balances, supply, reserves, ticks, or
  cached state. Analytic reading alone is not enough.

For each entrypoint and invariant in the primary Track B worksheet, stress-test:

- **Authorization and reachability:** who can call it, through which proxy/inherited path,
  what initialization/role checks run, and whether an alternate route reaches the same state.
- **Accounting and arithmetic:** compare internal balances/supply/debt with actual token
  balances and conservation invariants; test rounding direction, decimals, truncation,
  overflow/underflow, signed/unsigned casting, and repeated-cycle drift.
- **Ordering and callbacks:** check checks-effects-interactions, whether state is consistent
  during external calls, whether reentrancy guards cover every path/share the same lock, and
  whether token/native/swap/flash callbacks can reenter or read partial state.
- **Token and external-call assumptions:** non-standard return values, fee-on-transfer,
  rebasing/reflection, duplicate/zero addresses, malicious/upgradeable tokens, unchecked calls,
  arbitrary delegatecall/target, and signature/nonce replay.
- **State machine and limits:** cap/epoch/cooldown/limit bypass via alternate functions,
  repeated calls, first-depositor/first-init conditions, stale checkpoints, and multi-step
  ordering.
- **Fork proof:** reproduce the candidate sequence on the pinned fork with exact pre/post
  balances and internal state; do not fabricate capital or valuation state.

### Step 3 — Run all pattern passes

Read the relevant cards and run their invariants, code signals, and audit questions against the
target. Screen all of `S01`–`S09` during triage; deep-run the cards for the primary track and
relevant combined factors, keeping other-track candidates in the deferred backlog. Do not stop
after the first match.

- Track A source cards: `S01` AMM reserves/quotes; `S02` reserve-derived LP valuation;
  `S03` StableSwap; `S04` CL `slot0`; `S05` share/NAV/donation; `S06` weighted/index
  accounting; `S07` thin/route/attacker-created pairs.
- Track A consumer card: `S08` maps valuation inputs to payout sinks and amplification checks.
- Track B logic/code card: `S09` covers accounting/invariant failures, arithmetic/precision,
  callbacks/reentrancy, authorization/initialization/proxy, token integration, limit bypass,
  and direct entrypoint abuse. Run it against every state-changing entrypoint even when no
  valuation consumer exists.
- Evaluate **combinations** explicitly: e.g., donation + share rate + lending LTV;
  Curve balance skew + one-coin NAV + vault share mint; `slot0` + LP deposit + withdraw;
  thin route + strategy holdings + cached rebase; internal weight + join/exit; and
  logic/code bug + accounting/valuation path + direct payout or liquidation.
- For every candidate, write the broken invariant in one sentence and the exact line(s) or
  value-moving entrypoint(s) that trust it.

### Step 4 — Attempt the atomic attack (flash-loan-first)

For every manipulable valuation path or directly exploitable logic/code path, follow
[`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md):

1. If the candidate needs flash liquidity, manipulation inventory, or an exit venue, inventory
   and verify live fork venues, fees, callback semantics, flash inventory for manipulation-side
   assets, and exit liquidity for extracted assets (see `FLASH_LOAN_ATTACK.md` §1). Do not stop at
   factory-pair registries. A direct logic/code exploit that needs none of these can proceed to
   the call-sequence proof without forcing a flash loan.
2. Choose flash provider(s) and repayment asset(s) from the verified venue inventory when using
   a flash loan.
3. Pre-position receipt/collateral/LP shares or reach any required state if the attack needs
   them before the trigger.
4. Set up the exploitable condition: manipulate the valuation input (swap/reserve move,
   add/remove liquidity, transfer/donation, accounting sync, price cache/snapshot) on Track A;
   on Track B, enter the vulnerable state or call sequence, callback, boundary input, or
   accounting transition.
5. Trigger the value-moving path:
   - **Track A:** trigger the consumer while the valuation is distorted.
   - **Track B:** invoke the vulnerable entrypoint(s), sequence, callback, or repeated cycle.
   Record token balance deltas across the protocol, pool/vault, other users, and attacker; do
   not assume the attacker's direct receipt is the only payout.
6. Realize value: direct payout/withdrawal/mint/claim/transfer, acquisition of protocol-owned
   or third-party assets moved into a pool/vault/market, or reverse-swap extraction.
   If the minted receipt is locked, test realizing value while abandoning it and value that
   receipt at zero or its realizable residual value.
7. Unwind the manipulation/temporary state where possible or needed.
8. Repay all flash loans + fees (if used) and assert profit after costs or measurable protocol/
   user loss.

Before treating a lock, cooldown, or vesting on a minted receipt as an atomicity blocker, check
whether the consumer moved protocol-held or third-party value into a market where it can be
acquired without redeeming that receipt. Only when every realization path requires the locked
receipt is it an atomicity blocker. Before treating flash or exit liquidity as insufficient,
complete the venue inventory in `FLASH_LOAN_ATTACK.md` §1 for both the manipulation asset and
the repayment/exit asset. A missing factory pair is not a liquidity conclusion.

If an atomic attack is still blocked, document the exact blocker (access control, multi-block
TWAP, non-atomic keeper, lock on the consumed valuation or on every realization path,
insufficient same-tx liquidity after venue discovery, irrecoverable donation, cap) and then
evaluate the staged path with the same rigor. Do not call a path "safe" merely because it is
not atomic.

### Step 5 — Build and debug the PoC

Use the skeleton and debug checklist in [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md).
Minimum PoC requirements:

- Fork the target chain at a block near the intended deployment/live state; record the
  block, compiler, and source verification.
- Verify the deployed bytecode/source and live balances/reserves/rates/caps before the
  attack.
- Do not use `deal`/`vm.store` to fabricate attack capital or valuation state. Test
  scaffolding may fund gas/seed only and must be labeled; any state override invalidates
  the economic proof unless the finding is explicitly about a hypothetical configuration.
- Assert pre/post values of every manipulated input, vulnerable state variable, invariant, and
  value-moving output. For a direct logic/code exploit, assert the exact entrypoint sequence
  and the protocol/user asset deltas, not only the attacker's receipt.
- Trace every value-moving path token delta across protocol, pool/vault, other users, and
  attacker. Assert post-trigger pool/market state and any protocol-owned assets released or
  deployed, not only the attacker's balance.
- If no external valuation consumer exists, treat the protocol entrypoint that transfers,
  mints, burns, withdraws, or claims value as the sink and test it on the fork.
- If the consumer mints a locked/vested/cooldown receipt, test the path without `withdraw` or
  `claim` and check whether value can be realized through a pool, market, or protocol-owned
  asset deployment. Value the abandoned receipt at zero or documented residual; a withdraw/
  claim revert is not by itself an atomicity blocker.
- Assert final profit in the repayment or liquid realization asset **after** flash fees, swap
  fees, slippage, donations, locked collateral, and gas estimate (or no flash fee if the exploit
  uses only the attacker's own capital).
- Check that all flash loans are repaid (when used), no residual debt remains, and leftover
  inventory is valued at realistic exit liquidity—not at the manipulated price.
- Run sensitivity/size sweeps: vary flash size, swap size, slippage, and donation; for
  tick-based pools include target ticks across initialized ranges and gaps, not only up to the
  first liquidity boundary. Find the profitable range and the break-even point. Test close to
  caps/limits.

### Step 6 — Economics and report

For every confirmed finding, report:

- **Triage context:** primary track, verified candidate path/evidence, deferred-track
  candidates, and any recorded switch or closeout status.
- **Cards and evidence IDs:** `S01`–`S09`, `EV-xx` (mapping only in `SOURCES.md`).
- **Value-moving path and equation:** for Track A, the exact consumer function, token flow,
  and recognized-value formula, including any protocol-owned or third-party assets the
  consumer spends or deploys and where those assets land. For Track B, the exact vulnerable
  entrypoint(s), call sequence, broken invariant/assumption, root cause, and how value is moved,
  minted, burned, locked, diluted, or mispriced.
- **Trigger / manipulated factor(s):** lowest-level input and mutation path on Track A; on
  Track B, the attacker-controlled input, state transition, callback, boundary condition, or
  sequence; whether atomic or staged.
- **Flash-loan sequence:** venue inventory, provider(s), assets, callbacks, repayment, unwind;
  or for a direct logic/code exploit, the exact atomic call sequence and why flash liquidity is
  unnecessary.
- **Proof:** test path, fork block, commands, result; label hypotheses clearly.
- **Economics:** cost breakdown, profit equation, break-even size, max extractable, post-trigger
  exit liquidity, residual inventory/locked collateral assumptions, sensitivity.
- **Cap/guard coverage:** what is capped, what path bypasses it, and residual risk.
- **Fix direction:** independent price source, longer TWAP with cardinality/liquidity checks,
  internal accounting instead of live balances, donation-resistant share pricing, rate caps/
  snapshots, canonical pool allowlists, liquidity/supply caps, pausing risky paths, or for
  Track B: checks-effects-interactions/reentrancy guards, access-control/initialization checks,
  safe arithmetic/rounding, balance-delta token accounting, invariant assertions, and
  state-machine/limit repair.

For a closed negative primary track, report the triage record and closeout evidence. A negative
result is valid and does not require opening a deferred track without recording the switch and its
justification.

Do not include incident names, historical dates, transaction hashes, attacker addresses,
loss amounts, or reproduction PoCs in operational findings. Cite `EV-xx` and source file/
function evidence instead.

---

## Fast candidate review

Before spending time on a deep PoC, answer these five questions:

1. **What exact line moves value?** On Track A, name the consumer function and equation. On
   Track B, name the vulnerable entrypoint(s), state sequence, and broken invariant. If you
   cannot, stop and complete the primary-track worksheet; if the candidate comes from the
   deferred track, record the switch evidence in the triage record first.
2. **What exact state variable, guard, invariant, or assumption can I move or violate?** If it
   is an independent feed, admin-only, or time-averaged with real manipulation cost, move to
   the boundary note; if a logic path is reachable, record the exact guard/state transition.
3. **Can I trigger it atomically (using flash liquidity if needed)?** If yes, design the
   callback/sequence now. If no, verify venue discovery and test whether a lock on the attacker's
   receipt also locks the value before declaring an atomicity blocker; then try staged.
4. **Who pays for the distortion/abuse and who receives the gain?** Check direction, LTV, cap,
   share fraction, protocol-owned assets spent/deployed, direct protocol/user asset deltas,
   post-trigger exit liquidity, and donation recoverability.
5. **Does the profit or captured value survive all fees and realizable prices?** If not, it is
   a hypothesis or a rejection—not a finding.

The detailed quick pass is in [`CHECKLIST.md`](CHECKLIST.md).
