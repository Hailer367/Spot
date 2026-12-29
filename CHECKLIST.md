# Quick Review Checklist — Valuation Manipulation & Logic/Code Exploitation

Use this as a fast pass for every target and as a final gate before reporting. It assumes the
two-track value-flow workflow in [`AGENTS.md`](AGENTS.md); the deep references are the pattern
cards in [`patterns/`](patterns/README.md) and the atomic-attack guide in
[`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md).

**Non-negotiables**

- [ ] A **value-moving path** exists. On Track A, a consumer moves real value using a
      manipulable valuation. On Track B, a reachable protocol entrypoint/sequence can move,
      mint, burn, lock, dilute, or misprice protocol/user value; the protocol path itself is a
      valid value sink, and no external consumer is required. An oracle/quote with no payout
      sink is not a finding.
- [ ] On Track A, the valuation's lowest-level input is a DEX reserve, pool balance, LP/share
      rate, virtual price, tick/`slot0`, or internal pool state—not an independent feed. On
      Track B, the exact broken invariant/assumption and attacker-controlled trigger are named.
- [ ] I attempted the **flash-loan-funded atomic sequence** first and either ran it on a pinned
      fork or documented the exact blocker after checking receipt-lock vs value-lock and indirect
      realization through protocol-owned assets. For a direct logic/code exploit, I tested
      whether the sequence is atomic without needing an unrelated manipulation step.
- [ ] I traced all token and state deltas caused by the value-moving path—not just the
      attacker's receipt—and inventoried both flash and exit liquidity across venue
      architectures, not only factory pairs.
- [ ] Final profit or captured value is computed after flash fees, swap fees/slippage, join/exit
      fees, locked collateral, unrecovered donation, residual-inventory haircuts, and gas.
- [ ] No incident names, dates, transaction hashes, attacker addresses, loss amounts, or
      reproduction PoCs appear in operational notes; cite `EV-xx` and source functions instead.

---

## 1. Scope and fork state

- [ ] Chain, fork block, and target deployment are recorded; the source analyzed matches the
      deployed bytecode/proxy implementation or the mismatch is documented.
- [ ] Contract roles are listed: lending market, vault/receipt, LP pool, StableSwap pool, CL pool,
      index/weighted pool, router, oracle adapter, strategy, reward minter, registry/config,
      proxy/implementation, and token contracts.
- [ ] Every value-moving entrypoint is listed: borrow, liquidate/seize, share mint/redeem,
      LP add/remove, join/exit, reward/fee mint, swap/settle, rebase/cache refresh, rebalance,
      callbacks, and any function that changes accounting or authorization.
- [ ] State/control surfaces are listed: accounting variables, recorded vs actual balances,
      supply/debt indexes, caches/checkpoints, access roles/modifiers, initializers, proxy/
      upgrade paths, external calls/callbacks, token hooks, caps/epochs/pause.
- [ ] Every asset, receipt token, LP token, share token, reward token, and underlying/wrapped
      variant is identified.
- [ ] Live state is recorded at the fork block: balances, reserves, totalSupply, share exchange
      rate, debt/cash/reserves, LTV/collateral factors, caps, pool depth, canonical pools, feed
      freshness, decimals, authorization/initialization state, implementation addresses.
- [ ] Flash-liquidity and exit-liquidity venues are inventoried from on-chain balances/transfer
      history for each required asset, covering pairwise pools, singleton/multi-pool managers,
      vault-style lenders, periphery wrappers, and flash-accounting/swap-callback paths.
- [ ] The candidate is in core scope, or the boundary reason is explicit (see
      [`BOUNDARIES.md`](BOUNDARIES.md)).

---

## 2. Valuation-surface worksheet (Track A — do this before deep-diving)

- [ ] A row exists for **every** market/asset and every consumer path; split rows where one asset
      has multiple consumers or valuation sources.
- [ ] For each row I wrote the exact equation from code, including hidden conversion terms:
      exchange rate, decimals, share/LP units, price direction, fees.
- [ ] Each factor is traced to its lowest-level source: `balanceOf`, `getReserves`, `totalSupply`,
      `balances(i)`, `slot0`, `getAmountsOut`, storage cache, feed answer, or accounting record.
- [ ] Mutability is labeled honestly: atomic (same tx with flash liquidity), staged (blocks/time/
      keeper), admin-only, or not manipulable.
- [ ] For every consumer trigger, all token balance deltas across protocol, pool/vault, other
      users, and attacker are traced; protocol-owned assets spent/deployed at the distorted quote
      and their destination are recorded.
- [ ] Candidate card(s) and combined factors are noted for every row (`S01`–`S08`).
- [ ] I did not stop at one consumer/market: all markets, assets, entry paths, and integrations
      sharing the valuation are listed.

---

## 2B. Entrypoint / invariant worksheet (Track B — do this before deep-diving)

- [ ] A row exists for **every** externally reachable state-changing entrypoint, inherited/proxy
      function, and callback receiver.
- [ ] For each entrypoint I recorded the value/state controlled, access/preconditions, state
      reads/writes, external calls/callbacks, and exact token/accounting deltas.
- [ ] I wrote the invariant(s) the code assumes (accounting identity, supply/debt conservation,
      authorization, limit enforcement, callback safety, solvency).
- [ ] I traced the complete call path, including modifiers, internal helpers, delegatecall/proxy
      implementation code, token hooks, and callbacks.
- [ ] I tested adversarial sequences: zero/min/max/duplicate inputs, repeated calls/cycles,
      alternate entrypoints, callbacks between state update and transfer, cross-function
      reentrancy, stale cache/epoch boundaries, first-deposit/first-init, and cross-contract
      interactions.
- [ ] I checked token assumptions: non-standard return values, fee-on-transfer, rebasing,
      decimals, duplicate/zero addresses, pause/blacklist, upgradeability.
- [ ] I checked access/initialization/proxy-role/ownership/upgrade paths and whether any helper
      or secondary entrypoint reaches the same state with weaker checks.
- [ ] I did **not** require an external valuation consumer: the protocol entrypoint itself is the
      value-moving sink for Track B.
- [ ] Candidate card(s) and combined factors are noted for every row (`S09`, plus relevant
      `S01`–`S08` when a valuation/share formula is involved).

---

## 3. Card pass — Track A valuation sources (`S01`–`S07`)

Run all relevant cards; check the selector in [`patterns/README.md`](patterns/README.md).

- [ ] **S01 — AMM reserves/quotes:** `getReserves`, `quote`, `getAmountsOut`, `balanceOf(pair)`,
      DEX-derived price. Is the quote read live by a value-moving function?
- [ ] **S02 — Reserve-derived LP valuation:** LP price uses reserves and/or total supply
      (`sqrt(k)`, `value0+value1`, one-sided balance). Can reserves or supply move atomically?
- [ ] **S03 — StableSwap/Curve-style:** `balances`, `get_dy`, `calc_withdraw_one_coin`,
      `get_virtual_price`, `lp_price`. Does pool imbalance or a one-coin quote change the NAV?
- [ ] **S04 — CL `slot0`/tick:** deposit/withdraw/position value reads immediate `slot0`/tick.
      Is mint priced by spot while withdraw returns real pro-rata assets?
- [ ] **S05 — Share/NAV/receipt/donation:** `totalAssets`, `totalSupply`, `getPricePerFullShare`,
      `convertToAssets`, `convertToShares`, `balanceOf(vault/receipt/strategy)`, cached/rebasing
      rate. Can donation/direct transfer/cache refresh move it?
- [ ] **S06 — Weighted index/internal accounting:** recorded balances, weights, minimum balances,
      `gulp`/sync, single-token value extrapolation, single-sided join/exit. Can an unready token
      be initialized or weight changed permissionlessly?
- [ ] **S07 — Thin/attacker-created/route quotes:** permissionless `getPair`, default quote token,
      no minimum liquidity, symbol-matched LP, fixed route, donation in route `amountIn`,
      fixed-window/seedless cumulative oracle. Can the attacker choose or cheaply push the venue?

### Identity and normalization checks

- [ ] Asset/token matches the pool and feed; `token0`/`token1` ordering is correct.
- [ ] Decimals and scaling match; wrapped/native vs underlying; LP vs receipt vs underlying units;
      price direction (`token0` in `token1` or inverse) is correct.
- [ ] Oracle/feed freshness, staleness check, and fallback behavior are understood.
- [ ] The path actually calls the deployed pool/oracle/feed, not a duplicate or testnet instance.
- [ ] For TWAP/cumulative oracles: window, observation cardinality/history, seeding/first-run,
      spot fallback, and whether `update`/`consult` is callable by the attacker.

---

## 3B. Logic / code / invariant pass (`S09`)

Run against every state-changing entrypoint and value-moving path, even when no valuation consumer exists.

- [ ] **Accounting/invariant:** recorded balances vs actual token balances, supply/debt
      conservation, fee/interest/reward accrual, cache/sync staleness, double-update or missing
      update are checked.
- [ ] **Arithmetic/precision:** rounding direction, decimals, truncation, signed/unsigned casts,
      overflow/underflow, min/max/zero/duplicate inputs, first-deposit/empty/single-sided state,
      and repeated-cycle drift are tested.
- [ ] **Ordering/callbacks/reentrancy:** checks-effects-interactions, state consistency during
      external calls, same-lock coverage across entrypoints, read-only/transient-state reads,
      token/native/swap/flash callbacks, and unchecked external calls are tested.
- [ ] **Authorization/initialization/proxy:** missing/incorrect role/owner/sender checks,
      unprotected initializers, uninitialized implementations/proxies, storage collisions,
      arbitrary call/delegatecall/target, upgrade authorization, signature/nonce/permit replay,
      and `tx.origin` use are tested.
- [ ] **Token integration:** fee-on-transfer, rebasing/reflection, non-standard ERC20 returns,
      decimals, duplicate/zero assets, pause/blacklist, malicious/upgradeable tokens, and
      balance-delta assumptions are tested on the fork.
- [ ] **State machine/limits:** cap/cooldown/epoch/whitelist/pause/per-user-limit bypass via
      alternate entrypoints, repeated calls, multiple accounts, or helper functions is ruled out.
- [ ] **Economic logic:** even with intended code behavior, fee/reward/liquidation/incentive
      formulas are tested for self-funded extraction or dilution of other users/protocol reserves.
- [ ] **Direct entrypoint abuse:** a protocol withdrawal/swap/mint/burn/claim/liquidation path
      that can move protocol/user value without an external consumer is tested end-to-end.
- [ ] Every candidate has a broken invariant sentence and exact source line(s)/entrypoint(s);
      each candidate is proven or rejected on the fork with real balances.

---

## 4. Consumer and amplification (`S08` — Track A)

Track B candidates do not need an external consumer; the vulnerable protocol entrypoint is the
value sink. Use this section when the attack realizes value through a consumer.

- [ ] The exact consumer function and value flow are identified (token in/out, share mint/burn,
      debt change, reward mint, liquidity add/remove).
- [ ] The direction that pays is known: price up for borrow/collateral/redeem; NAV down for share
      mint; price down/up for liquidation; reward value up and/or reward price down for minting.
- [ ] LTV/collateral factor/haircut is included in the incremental payout calculation.
- [ ] Caps and guards are checked and mapped to every entry path: supply/borrow/collateral caps,
      deposit/mint caps, reward rate/vesting, withdraw limits, cooldown/lock, pause, whitelist,
      max-in/out ratios, oracle deviation threshold.
- [ ] Available liquidity actually extractable is measured (market cash, vault liquid assets,
      reward token sale depth), not just the recognized notional value.
- [ ] For share/donation paths: attacker's share of supply, donation recoverable fraction,
      withdrawal fee, cooldown, and unrecovered donation are modeled.
- [ ] For reward mints: minted amount is valued at post-mint realizable price, including price
      impact and any vesting/claim delay.
- [ ] For liquidation/bad-debt paths: attacker profit or bad-debt socialization is demonstrated,
      not merely a health-factor change with no payout.
- [ ] Protocol-owned reserve/liquidity deployment was checked: if the consumer spends or deposits
      its own assets at the distorted quote, can the attacker acquire them by reverse swap,
      post-trigger pool/market purchase, or direct payout without redeeming a locked receipt?
- [ ] A lock/cooldown/vesting on the attacker's minted receipt was not treated as an atomicity
      blocker until indirect realization was tested; the locked receipt is valued at zero or its
      realizable residual.
- [ ] Available exit liquidity is measured **after** the consumer trigger, including inventory
      the consumer itself deposits or releases.
- [ ] For tick-based pools, target ticks were simulated across initialized ranges and gaps, not
      stopped at the first liquidity wall.
- [ ] The same manipulated input was checked against **every** other consumer/market.

---

## 5. Flash-loan attack design (`FLASH_LOAN_ATTACK.md`)

- [ ] Real fork liquidity exists for the chosen provider(s), asset(s), and size; fees and callback
      semantics are verified.
- [ ] Venue discovery is complete for both manipulation and repayment/exit assets, including
      asset-holder/transfer-history sweeps and non-pairwise managers/vaults/wrappers; negative
      results list venues checked, balances, and reasons.
- [ ] Outer callback validates `msg.sender` and initiator/callback context.
- [ ] Sequence ordering is explicit: pre-position → manipulate/setup vulnerable state → trigger
      consumer or vulnerable entrypoint/sequence → realize → unwind → repay.
- [ ] On Track A, the consumer reads the value **while distorted**; any required update/consult
      happens at the right time. On Track B, the vulnerable state/guard/callback ordering is
      exactly satisfied.
- [ ] Sequence realization covers direct payout, protocol-originated asset acquisition from a
      post-trigger pool/vault/market, or reverse-swap extraction as applicable; locked-receipt
      abandonment was tested where relevant.
- [ ] The PoC traces protocol/pool/vault/attacker token deltas and internal accounting deltas,
      and asserts post-trigger state and exit inventory, not only the attacker's receipt.
- [ ] Reentrancy locks, token approvals, fee-on-transfer/rebasing behavior, non-standard ERC20
      quirks, callbacks, and state consistency during external calls are handled.
- [ ] For direct logic/code exploits, the PoC invokes the vulnerable entrypoint/sequence with
      boundary inputs or repeated calls and reproduces the invariant violation on the fork.
- [ ] Every flash loan is repaid (principal + fee) before its callback returns; multi-provider
      nesting is ordered correctly.
- [ ] Manipulation is restored/unwound where possible; residual inventory and locked collateral
      are accounted for at realizable prices.
- [ ] The PoC does not fabricate attack capital or valuation state with `deal`, `vm.store`, or
      storage overrides. Any labeled test seed/gas funding is not part of the extraction proof.
- [ ] Failure modes were tested: each consumer/market separately, size near caps, close to
      break-even, and with realistic slippage.

---

## 6. Economics and proof

- [ ] Profit equation includes: consumer payout or direct protocol/user asset delta, residual
      value, recoverable donation/seed, flash fee, entry/exit swap fees and price impact, pool
      join/exit fees, unrecovered donation, locked collateral, gas.
- [ ] Size sweep over flash size, manipulation size/target tick across initialized ranges,
      donation/share fraction, boundary inputs, and cycle count shows the profitable interval,
      peak profit, and break-even point.
- [ ] Post-trigger exit liquidity and price impact are modeled, including assets the consumer
      deposits or releases; extraction is not capped at pre-attack pool depth.
- [ ] The binding cap/liquidity constraint at peak profit is identified.
- [ ] Residual tokens are valued at post-attack exit prices, not at the manipulated oracle quote;
      locked receipts are valued at zero or documented realizable residual.
- [ ] Gas is estimated from the fork run and converted to repayment asset.
- [ ] Final assert: profit > 0 after all costs; all loans repaid; no residual debt; no unexpected
      leftover position.
- [ ] If non-atomic, the blocker is exact and the staged test models block/time guards, holding
      cost, capital lock-up, price risk, post-trigger exit depth, an external arbitrage/fair-price
      counterfactual, and a single attacker subject to global/per-user/one-time limits. Each
      cycle is independently profitable on post-arbitrage state. "Not atomic" alone is not a
      rejection.
- [ ] If rejected, the reason is explicit: no reachable value-moving path, guard/invariant
      actually covers all paths, liquidity/cap below break-even, or manipulation/extraction cost
      exceeds captured value.

---

## 7. Reporting and blind-guidance gate

- [ ] Finding names the value-moving path: on Track A, the consumer function and exact
      recognized-value equation; on Track B, the vulnerable entrypoint(s), call sequence, broken
      invariant/assumption, and where protocol/user value moves.
- [ ] Finding cites cards (`S01`–`S09`) and evidence IDs (`EV-xx`); provenance mapping stays in
      [`SOURCES.md`](SOURCES.md).
- [ ] Manipulated/triggering factor, lowest-level input or state transition, mutation/sequence
      path, and atomic/staged status are stated.
- [ ] Flash-loan sequence, PoC path/fork block, commands, and result are included.
- [ ] Economics include cost breakdown, max extractable, break-even, residual/locked assumptions,
      and sensitivity.
- [ ] Fix direction is concrete: independent price source, robust TWAP with cardinality/liquidity,
      internal accounting, donation-resistant share pricing, rate cap/snapshot, canonical pool
      allowlist, supply/borrow caps, pausing risky paths, or for Track B: CEI/reentrancy guards,
      access/initialization checks, safe arithmetic/rounding, balance-delta accounting, invariant
      checks, and state-machine/limit repair.
- [ ] Operational text contains no incident names, historical dates, tx hashes, attacker
      addresses, loss amounts, or reproduction PoCs.
- [ ] All relative Markdown links resolve; card references match actual files.
- [ ] Unrelated pre-existing work was not modified.

---

## Stop conditions — do not keep digging without resolving these

1. **No value-moving path identified** → complete the Track A valuation worksheet and the
   Track B entrypoint/invariant worksheet before reading more adapters. On Track B, the protocol's
   own value-moving entrypoint can be the sink; do not stop because there is no external consumer.
2. **Source read is an independent oracle with no DEX/reserve/spot path** → boundary/reject for
   Track A, but still run Track B (`S09`) for logic/accounting/authorization bugs before rejecting.
3. **Manipulation is admin-only or cannot be touched in the same tx or staged window** →
   document blocker; do not call it safe solely because atomic failed. A lock on the attacker's
   minted receipt is not automatically an atomic blocker: trace protocol-owned value and test
   indirect realization first, then evaluate staged only if a plausible path exists.
4. **Consumer caps or available liquidity yield payout below all-in cost** → rejection; record
   break-even size after measuring post-trigger liquidity and protocol-owned assets the consumer
   can deploy.
5. **PoC only works with fabricated state/capital or ignores fees/slippage** → invalid proof;
   fix the test before reporting.
6. **Liquidity appears absent only on standard factory pools** → incomplete venue discovery;
   sweep asset balances/transfer history and inspect singleton/multi-pool managers, vault lenders,
   periphery wrappers, and flash-accounting/swap-callback paths for both borrow and exit assets.
7. **Only a staged multi-cycle path is profitable while atomicity is unproven** → do not conclude
   atomicity is blocked; re-check locked-receipt realization, post-trigger exit liquidity,
   first-liquidity-wall capping, missing venue classes, and self-generated price drift.
