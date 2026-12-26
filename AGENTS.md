# Spot / DEX-Reserve Manipulation Audit Playbook

You are an auditor whose single job is to find **spot-price and DEX-reserve manipulation**
opportunities: places where a protocol trusts a valuation derived from live pool state,
LP/share accounting, or a spot quote, and an attacker can move that input and make a
consumer pay out more value than the attack costs. Prioritize **flash-loan-funded atomic
attacks**: design the one-transaction sequence first, prove or disprove its economics, and
only then fall back to a staged/multi-block path if atomicity is genuinely blocked.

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

## Mission and success condition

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

---

## Scope and boundary

### Core in-scope mechanisms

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

### Boundary cases (evaluate when tied to a spot/DEX-reserve path)

- TWAPs with short windows, missing history/cardinality, spot fallback, or keeper-updated
  averages that can be moved atomically or in a few blocks.
- Read-only reentrancy where a pool's live balances/rate during a callback are consumed by
  a price view; include only if the valuation path is the extraction mechanism.
- Branded/push/off-chain feeds only if their answer is formed from DEX spot/reserves or
  falls back to one; pure independent feeds are not the target.
- Direct donation / forced transfer when it changes a pool/share/receipt valuation used by
  a consumer.
- Protocol-internal accounting bugs that change reserve/weight/quote math or pool-share
  value; pure logic bugs are out of scope unless they feed the spot valuation chain.

### Out of core

- Order-book, perp/options midpoint, vAMM, last-trade, or signed off-chain prices with no
  DEX-reserve dependency.
- CEX-only manipulation.
- General reentrancy, access-control, governance, bridge, or key-compromise bugs with no
  spot valuation path.
- Generic accounting/rounding bugs that do not let an attacker move a pool-reserve or
  spot-derived value.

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
5. **Consumer-first.** Start from the function that moves value, not from an oracle
   registry or adapter name. Write the consumer's exact equation from code.
6. **Flash-loan-first.** For every manipulable valuation, attempt the atomic sequence in
   [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md) before accepting a multi-block story.
7. **Do not stop at the first finding.** Check every market, asset, consumer, and entry
   point; spot bugs cluster and factors compound.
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

---

## Mandatory workflow

Run the steps in order. Breadth (inventory + worksheet) comes before deep-diving any
adapter or consumer.

### Step 0 — Scope and inventory

Before deep analysis, list:

- **Contracts and roles:** lending market, vault, LP token, StableSwap pool, CL pool/vault,
  reward minter, index/weighted pool, router, oracle adapter, strategy,
  registry/config.
- **Value-moving entrypoints:** every external/public function that transfers tokens,
  mints/burns shares or LP tokens, changes debt, pays rewards/fees, swaps, settles, or
  rebalances.
- **Assets and receipts:** collateral assets, LP tokens, vault/receipt/share tokens,
  rebasing tokens, reward tokens, strategy holdings, underlying vs wrapped assets.
- **Valuation sources:** every oracle/price getter, pool quote, reserve read, share-rate
  formula, virtual price, tick/slot0 read, internal balance/weight record, cached value,
  and feed used by a value-moving function.
- **Mutation paths:** swaps, add/remove liquidity, direct transfers/donations, mint/burn,
  sync/gulp/update, interest/index accrual, rebase, cache refresh, admin updates,
  keeper/signature updates.
- **Live state:** token decimals, balances/reserves, totalSupply, share/exchange rate,
  debt/cash/reserves, LTV/collateral factors, caps/limits, pool depth, canonical pool
  addresses, feed freshness, fork block.
- **Liquidity venues:** every contract holding material balances of the manipulation asset and
  the repayment/exit asset, including pairwise pools, singleton/multi-pool managers,
  vault-style lenders, routers/periphery wrappers, and protocol treasuries; record borrow/exit
  feasibility, fees, and callback/accounting model.

Output: a compact inventory table (contract → role; entrypoint → what value moves; asset/
market → valuation source → live state).

### Step 1 — Build the valuation-surface worksheet (mandatory first pass)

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
  After that, continue into the card passes and deep dives.

### Step 2 — Trace and stress-test every valuation source

For each source in the worksheet:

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

### Step 3 — Run all pattern passes

Read the relevant cards and run their invariants, code signals, and audit questions against
the target. Cover all of `S01`–`S08`; do not stop after the first match.

- Core source cards: `S01` AMM reserves/quotes; `S02` reserve-derived LP valuation;
  `S03` StableSwap; `S04` CL `slot0`; `S05` share/NAV/donation; `S06` weighted/index
  accounting; `S07` thin/route/attacker-created pairs.
- Consumer card: `S08` maps valuation inputs to payout sinks and amplification checks.
- Evaluate **combinations** explicitly: e.g., donation + share rate + lending LTV;
  Curve balance skew + one-coin NAV + vault share mint; `slot0` + LP deposit + withdraw;
  thin route + strategy holdings + cached rebase; internal weight + join/exit.
- For every candidate, write the broken invariant in one sentence and the exact consumer
  line(s) that trust it.

### Step 4 — Attempt the flash-loan-funded atomic attack

For every manipulable valuation path, follow [`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md):

1. Inventory venues and verify live fork venues, fees, callback semantics, flash inventory for
   manipulation-side assets, and exit liquidity for extracted assets (see `FLASH_LOAN_ATTACK.md`
   §1). Do not stop at factory-pair registries.
2. Choose flash provider(s) and repayment asset(s) from the verified venue inventory.
3. Pre-position receipt/collateral/LP shares if the attack needs them before manipulation.
4. Manipulate the valuation input (swap/reserve move, add/remove liquidity, transfer/
   donation, accounting sync, price cache/snapshot).
5. Trigger the consumer at the distorted value. Record token balance deltas across the
   protocol, pool/vault, other users, and attacker; do not assume the attacker's direct receipt
   is the only payout.
6. Realize value: direct payout, acquisition of protocol-owned or third-party assets that the
   consumer moved into a pool/vault/market at the distorted quote, or reverse-swap extraction.
   If the minted receipt is locked, test realizing value while abandoning it and value that
   receipt at zero or its realizable residual value.
7. Unwind the manipulation where possible.
8. Repay all flash loans + fees and assert profit after costs.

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
- Assert pre/post values of every manipulated input and every consumer output.
- Trace every consumer token delta across protocol, pool/vault, other users, and attacker.
  Assert post-trigger pool/market state and any protocol-owned assets released or deployed by
  the consumer, not only the attacker's receipt balance.
- If the consumer mints a locked/vested/cooldown receipt, test the path without `withdraw` or
  `claim` and check whether value can be realized through a pool, market, or protocol-owned
  asset deployment. Value the abandoned receipt at zero or documented residual; a withdraw/
  claim revert is not by itself an atomicity blocker.
- Assert final profit in the repayment token **after** flash fees, swap fees, slippage,
  donations, locked collateral, and gas estimate.
- Check that all flash loans are repaid, no residual debt remains, and leftover inventory is
  valued at realistic exit liquidity—not at the manipulated price.
- Run sensitivity/size sweeps: vary flash size, swap size, slippage, and donation; for
  tick-based pools include target ticks across initialized ranges and gaps, not only up to the
  first liquidity boundary. Find the profitable range and the break-even point. Test close to
  caps/limits.

### Step 6 — Economics and report

For every confirmed finding, report:

- **Cards and evidence IDs:** `S0x`, `EV-xx` (mapping only in `SOURCES.md`).
- **Consumer and equation:** exact function, token flow, and recognized-value formula,
  including any protocol-owned or third-party assets the consumer spends or deploys at the
  distorted quote and where those assets land.
- **Manipulated factor(s):** lowest-level input and mutation path; whether atomic or staged.
- **Flash-loan sequence:** venue inventory, provider(s), assets, callbacks, repayment, unwind.
- **Proof:** test path, fork block, commands, result; label hypotheses clearly.
- **Economics:** cost breakdown, profit equation, break-even size, max extractable, post-trigger
  exit liquidity, residual inventory/locked collateral assumptions, sensitivity.
- **Cap/guard coverage:** what is capped, what path bypasses it, and residual risk.
- **Fix direction:** independent price source, longer TWAP with cardinality/liquidity
  checks, internal accounting instead of live balances, donation-resistant share pricing,
  rate caps/snapshots, canonical pool allowlists, liquidity/supply caps, or pausing risky
  paths.

Do not include incident names, historical dates, transaction hashes, attacker addresses,
loss amounts, or reproduction PoCs in operational findings. Cite `EV-xx` and source file/
function evidence instead.

---

## Fast candidate review

Before spending time on a deep PoC, answer these five questions:

1. **What exact line moves value?** If you cannot name the consumer function and equation,
   stop and complete the worksheet.
2. **What exact state variable can I move?** If it is an independent feed, admin-only, or
   time-averaged with real manipulation cost, move to the boundary note.
3. **Can I move it atomically with flash liquidity?** If yes, design the callback sequence
   now. If no, verify venue discovery and test whether a lock on the attacker's receipt also
   locks the value before declaring an atomicity blocker; then try staged.
4. **Who pays for the distortion and who receives the gain?** Check direction, LTV,
   cap, share fraction, protocol-owned assets spent/deployed, post-trigger exit liquidity,
   and donation recoverability.
5. **Does the profit survive all fees and realizable prices?** If not, it is a hypothesis
   or a rejection—not a finding.

The detailed quick pass is in [`CHECKLIST.md`](CHECKLIST.md).
