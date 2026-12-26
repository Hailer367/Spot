# Quick Review Checklist — Spot / DEX-Reserve Manipulation

Use this as a fast pass for every target and as a final gate before reporting. It assumes the
consumer-first workflow in [`AGENTS.md`](AGENTS.md); the deep references are the pattern cards in
[`patterns/`](patterns/README.md) and the atomic-attack guide in
[`FLASH_LOAN_ATTACK.md`](FLASH_LOAN_ATTACK.md).

**Non-negotiables**

- [ ] A **consumer** moves real value using the valuation. An oracle/quote with no payout sink is
      not a finding.
- [ ] The valuation's lowest-level input is a DEX reserve, pool balance, LP/share rate, virtual
      price, tick/`slot0`, or internal pool state—not an independent feed.
- [ ] I attempted the **flash-loan-funded atomic sequence** first and either ran it on a pinned
      fork or documented the exact blocker after checking receipt-lock vs value-lock and indirect
      realization through protocol-owned assets.
- [ ] I traced all token deltas caused by the consumer—not just the attacker's receipt—and
      inventoried both flash and exit liquidity across venue architectures, not only factory
      pairs.
- [ ] Final profit is computed after flash fees, swap fees/slippage, join/exit fees, locked
      collateral, unrecovered donation, residual-inventory haircuts, and gas.
- [ ] No incident names, dates, transaction hashes, attacker addresses, loss amounts, or
      reproduction PoCs appear in operational notes; cite `EV-xx` and source functions instead.

---

## 1. Scope and fork state

- [ ] Chain, fork block, and target deployment are recorded; the source analyzed matches the
      deployed bytecode/proxy implementation or the mismatch is documented.
- [ ] Contract roles are listed: lending market, vault/receipt, LP pool, StableSwap pool, CL pool,
      index/weighted pool, router, oracle adapter, strategy, reward minter, registry/config.
- [ ] Every value-moving entrypoint is listed: borrow, liquidate/seize, share mint/redeem,
      LP add/remove, join/exit, reward/fee mint, swap/settle, rebase/cache refresh, rebalance.
- [ ] Every asset, receipt token, LP token, share token, reward token, and underlying/wrapped
      variant is identified.
- [ ] Live state is recorded at the fork block: balances, reserves, totalSupply, share exchange
      rate, debt/cash/reserves, LTV/collateral factors, caps, pool depth, canonical pools, feed
      freshness, decimals.
- [ ] Flash-liquidity and exit-liquidity venues are inventoried from on-chain balances/transfer
      history for each required asset, covering pairwise pools, singleton/multi-pool managers,
      vault-style lenders, periphery wrappers, and flash-accounting/swap-callback paths.
- [ ] The candidate is in core scope, or the boundary reason is explicit (see
      [`BOUNDARIES.md`](BOUNDARIES.md)).

---

## 2. Valuation-surface worksheet (do this before deep-diving)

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

## 3. Card pass — source valuation (`S01`–`S07`)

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

## 4. Consumer and amplification (`S08`)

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
- [ ] Sequence ordering is explicit: pre-position → manipulate → trigger consumer → realize →
      unwind → repay.
- [ ] The consumer reads the value **while distorted**; any required update/consult happens at the
      right time.
- [ ] Sequence realization covers direct payout, protocol-originated asset acquisition from a
      post-trigger pool/vault/market, or reverse-swap extraction as applicable; locked-receipt
      abandonment was tested where relevant.
- [ ] The PoC traces protocol/pool/vault/attacker token deltas and asserts post-trigger state and
      exit inventory, not only the attacker's receipt.
- [ ] Reentrancy locks, token approvals, fee-on-transfer/rebasing behavior, and non-standard ERC20
      quirks are handled.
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

- [ ] Profit equation includes: consumer payout, residual value, recoverable donation/seed,
      flash fee, entry/exit swap fees and price impact, pool join/exit fees, unrecovered donation,
      locked collateral, gas.
- [ ] Size sweep over flash size, manipulation size/target tick across initialized ranges,
      donation/share fraction, and cycle count shows the profitable interval, peak profit, and
      break-even point.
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
- [ ] If rejected, the reason is explicit: no consumer, guard covers all paths, liquidity/cap
      below break-even, or manipulation cost exceeds extraction.

---

## 7. Reporting and blind-guidance gate

- [ ] Finding names the consumer function and exact recognized-value equation.
- [ ] Finding cites cards (`S0x`) and evidence IDs (`EV-xx`); provenance mapping stays in
      [`SOURCES.md`](SOURCES.md).
- [ ] Manipulated factor, lowest-level input, mutation path, and atomic/staged status are stated.
- [ ] Flash-loan sequence, PoC path/fork block, commands, and result are included.
- [ ] Economics include cost breakdown, max extractable, break-even, residual/locked assumptions,
      and sensitivity.
- [ ] Fix direction is concrete: independent price source, robust TWAP with cardinality/liquidity,
      internal accounting, donation-resistant share pricing, rate cap/snapshot, canonical pool
      allowlist, supply/borrow caps, or pausing risky paths.
- [ ] Operational text contains no incident names, historical dates, tx hashes, attacker
      addresses, loss amounts, or reproduction PoCs.
- [ ] All relative Markdown links resolve; card references match actual files.
- [ ] Unrelated pre-existing work was not modified.

---

## Stop conditions — do not keep digging without resolving these

1. **No value-moving consumer identified** → complete the worksheet before reading more adapters.
2. **Source read is an independent oracle with no DEX/reserve/spot path** → boundary/reject.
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
