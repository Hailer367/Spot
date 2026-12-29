# S09 — Protocol Logic, Code & Invariant Abuse

**Core pattern:** The attacker abuses a protocol's own entrypoints, state transitions,
accounting, arithmetic, callbacks, authorization/initialization/proxy behavior, token
integration, or economic assumptions to move, mint, burn, lock, dilute, or misprice protocol or
user value. This track does **not** require an external valuation consumer: the vulnerable
protocol path can itself be the value-moving sink.

**Evidence shapes:** Cross-protocol synthesis. Pair with `S03`/`S05`/`S08` when a
valuation/share formula is part of the broken invariant, and with `S01`–`S07` when the bug
amplifies or enables a reserve/spot manipulation.

---

## Mechanism

Logic/code exploits usually come from a mismatch between what the code **assumes** and what
an attacker can make true. The assumption may be about accounting identity, call order,
authorization, initialization, token behavior, arithmetic bounds, uniqueness, or economic
incentives.

High-yield families:

1. **Accounting / invariant violation**
   - Internal balances diverge from actual token balances or supply.
   - Shares, debt, rewards, fees, or indexes are updated twice, not at all, or in the wrong
     order.
   - A deposit/mint/withdraw/claim path trusts a stale cache, a caller-supplied amount, or a
     value read before a state update.
   - Rounding/truncation is repeated in a loop or across calls until value leaks.
2. **State-ordering / callback / reentrancy**
   - State is not finalized before an external call or token transfer.
   - A callback reenters a different function that shares the same state but not the same
     guard.
   - A read-only or view function consumes transient state during a callback and the result is
     later trusted by a value-moving path.
   - A protocol assumes a token/native/swap/flash callback cannot run at a particular point.
3. **Arithmetic and boundary conditions**
   - Zero, one, max, min, empty, single-sided, duplicate-asset, or first-depositor/first-init
     cases bypass a check or produce an unintended share/asset amount.
   - Decimals/precision/unit conversions are mixed; multiplication/division order truncates in
     the attacker's favor.
   - Signed/unsigned casts, overflow/underflow (in unchecked or old compiler code), and
     precision loss around thresholds.
4. **Authorization, initialization, and proxy/upgrade logic**
   - Missing/incorrect `msg.sender`, role, owner, or allowance check; `tx.origin`
     authentication; unprotected initializer or implementation; uninitialized proxy storage.
   - Arbitrary external call / delegatecall / target selection; storage collision; upgrade
     function callable by the wrong role; signature/nonce/permit replay.
5. **Token integration and composability**
   - Assumes all tokens return `bool`, have 18 decimals, are not fee-on-transfer/rebasing,
     cannot be upgraded/paused/blacklisted, or cannot callback.
   - Uses `balanceOf` deltas incorrectly, treats a zero/duplicate asset as valid, or lets an
     arbitrary token address enter accounting.
6. **State-machine, limit, and economic logic**
   - Alternate entrypoint bypasses a cap, cooldown, epoch, pause, whitelist, or max-in/out
     check.
   - Correct-looking code creates an arbitrage/extraction cycle, double-counts rewards/fees, or
     lets one account consume value reserved for another.
   - Access control on one function is complete, but a helper/secondary path can reach the same
     state.

---

## Code signals

- State variables updated after external calls; missing `nonReentrant` or a guard shared only
  on some functions; callbacks/token hooks (`onTokenTransfer`, ERC777, `receive`, swap/flash
  callbacks); `call{value:...}`, `delegatecall`, arbitrary target calls.
- Balance/accounting reads: `balanceOf(address(this))`, `totalSupply`, `totalAssets`,
  `balances(i)`, `internalBalance`, `debt`, `shares`, `rewardPerToken`, indexes, checkpoints.
- Arithmetic around divisions, decimal scaling, share/asset conversion, fee/reward formulas,
  min/max clamps, unchecked blocks, casts (`uint128`, `int256`, `uint8`), `mulDiv`.
- Access modifiers, `initialize`, `owner`, `role`, `tx.origin`, `ecrecover`, `permit`,
  nonces/deadlines, `selfdestruct`, proxy implementation/storage slots, upgrade functions.
- Entrypoint pairs that write the same state: deposit/withdraw, add/remove liquidity,
  borrow/repay/liquidate, mint/burn/redeem, stake/unstake/claim, swap/settle, sync/gulp.
- Branch conditions with `<=`/`<`, `==`, first-time flags, `totalSupply == 0`,
  `msg.value`, `amount == type(uint256).max`, duplicate array entries, zero-address checks.
- Token assumptions: `transfer`/`transferFrom` return handling, `safeTransfer`, fee-on-transfer,
  rebasing/reflection, decimals, pause/blacklist/upgradeability.

---

## Invariant to test

> For every state-changing entrypoint and reachable sequence, an attacker-controlled input or
> call order must not be able to move, mint, burn, withdraw, lock, dilute, or misprice material
> protocol/user value beyond what the intended operation allows. Before and after the
> sequence, accounting state must remain consistent with actual assets and total supply/debt.

Write concrete protocol-specific invariants, for example:

- `sum(internal balances) <= actual token balance` and no single user can claim another
  user's share.
- `shares_minted * assets_per_share <= assets_deposited` after fees/rounding.
- Debt/collateral accounting equals user positions and cannot be reduced/duplicated by a
  second entrypoint.
- A cap/cooldown/role check cannot be bypassed by a helper function, alternate asset path,
  reentrant call, or repeated call.
- State reads during a callback cannot value an asset or position using partial accounting.

Probe the invariant on the fork with real balances and real token behavior; do not rely only on
reading the source.

---

## Audit questions

1. **Value-moving entrypoints:** list every external/public function that can transfer, mint,
   burn, withdraw, claim, swap, liquidate, or alter accounting. For each one, what is the
   exact asset/state delta for the caller and the protocol?
2. **Reachability and guards:** what access/role/initialization/modifier checks protect it?
   Is there another function, inherited implementation, proxy path, callback, or public helper
   that reaches the same state with weaker checks?
3. **State ordering:** when an external call or token transfer occurs, is state fully updated?
   Can a callback reenter this function, a sibling function, or a view function whose result is
   consumed before the callback returns?
4. **Accounting identity:** does the code trust internal balances, actual `balanceOf`, cached
   totals, or caller-supplied amounts? Where can those diverge? Is the invariant restored
   after every path?
5. **Arithmetic and boundaries:** test zero, one, max/min, empty/single-sided, first-deposit,
   duplicate token, decimals mismatch, and repeated-cycle cases. Which direction does rounding
   favor? Can a small discrepancy be amplified?
6. **Token behavior:** what if the token charges a fee, rebases, returns no bool, has fewer/
   more decimals, is upgradeable/pausable/blacklisted, or calls back? Does the protocol measure
   actual received amount or trust the requested amount?
7. **State machine / limits:** can caps, cooldowns, epochs, whitelists, pauses, or per-user
   limits be bypassed through another route, multiple accounts, or repeated calls? Are limits
   enforced on every path that reaches the same value?
8. **Economic logic:** even if the code behaves as written, can the attacker exploit a fee,
   reward, liquidation, price-free accounting, or incentive formula to take more value than
   they contributed?
9. **Proof:** can the exact state sequence be executed atomically (or staged) on the pinned
   fork with positive attacker profit after all costs? If no external consumer exists, the
   vulnerable protocol entrypoint itself is the value sink.

---

## Flash-loan attack sequence

Logic/code exploits often do not need a price move, but flash liquidity can still be useful to
scale the position or satisfy a temporary balance/check:

1. **Borrow/acquire inputs** needed to satisfy the entrypoint's preconditions (or use the
   attacker's own funds if the bug is permissionless and atomic).
2. **Establish the vulnerable state:** initialize/first-deposit, set a checkpoint/limit,
   acquire a share/LP position, trigger a callback, or arrange internal balances/caches.
3. **Execute the broken sequence:** call the vulnerable entrypoint(s) in the required order,
   reenter through the callback/token hook, supply the boundary input, or repeat the action.
   Record every protocol/pool/user/attacker token and state delta.
4. **Realize value:** withdraw/transfer/claim the extracted assets directly, redeem shares
   where needed, or acquire protocol-owned/third-party assets the protocol released. If a
   receipt is locked, test abandoning it and realizing value through another path or protocol
   asset.
5. **Unwind and restore** any temporary state where possible; account for residual inventory
   and locked funds.
6. **Repay** every flash loan and fee; assert final profit and that the protocol's accounting/
   solvency invariant is broken in the attacker's favor.

For a pure state-machine/arithmetic bug, a direct single-transaction call sequence may be
sufficient; do not force a manipulation step or external consumer that the bug does not need.

---

## Economics

```text
attacker_gain = direct asset transfer + value of shares/claims acquired
                + protocol/third-party assets realized
                - capital cost - flash fees - swap/join/exit fees
                - gas - unrecovered/locked inventory
```

For direct accounting/reentrancy bugs, profit may come from:

- withdrawing more tokens than deposited/minted;
- minting shares/LP/debt claims that can be redeemed or sold;
- avoiding a fee, repayment, or loss that another user bears;
- inflating a claim/reward/fee paid from protocol reserves;
- acquiring protocol-owned assets released by the vulnerable path.

Do not count a temporary accounting entry or screen balance as profit until it is realized in
tokens or a liquid claim at realistic exit liquidity.

---

## Safe vs vulnerable pattern

**Safer**

- State is updated before any external call; reentrancy guards cover every path that shares
  the same state (or CEI makes reentrancy harmless).
- Token amounts are measured from actual balance deltas; non-standard tokens and decimals are
  handled explicitly; zero/duplicate assets are rejected.
- Access/initialization is explicit on every entrypoint and implementation; proxies are
  initialized atomically and storage layout is verified.
- Arithmetic rounds in the protocol's favor, enforces bounds/precision, and checks invariants
  after every value-moving operation.
- Caps/limits/cooldowns are enforced on every route to the same state; no alternate helper can
  bypass them.
- The invariant is asserted in tests across edge inputs, repeated calls, callbacks, and
  adversarial token behavior.

**Vulnerable**

- A value-moving function trusts a caller-controlled or stale accounting value, updates state
  after a transfer, or shares state with an unguarded reentrant function.
- A limit/role/init check exists on one path but is missing on another path to the same state.
- The code assumes a token always behaves canonically or that a callback cannot occur.
- A rounding/fee/accounting edge case can be repeated or combined with another path to drain,
  mint, or misprice material value.
- A direct drain/withdraw/mint/claim path succeeds without any external valuation consumer.

---

## False positives / kill criteria

- The bug is unreachable to an attacker (privileged role/onlyOwner with no bypass) and does
  not create a user-facing loss.
- The accounting mismatch is cosmetic or fully self-limited with no material value movement.
- The edge case reverts under the actual token/compiler/runtime or only produces a dust amount
  smaller than gas and fees.
- A guard/reentrancy lock/initialization check actually covers every path to the state, or the
  proposed sequence cannot be executed on the pinned fork.
- The "profit" is only an unexercised internal accounting entry, a locked receipt with no
  realization path, or depends on fabricated balances/storage.

---

## Boundary notes

- **No forced external consumer:** the protocol's own withdrawal, swap, mint/burn, claim,
  liquidation, or accounting path is a valid value sink for `S09`.
- **Pair with valuation cards:** if the broken invariant changes a reserve/spot/LP/share
  valuation consumed by another path, also run the relevant `S01`–`S08` cards and include the
  valuation equation.
- **Pair with access/init bugs:** prove not only that the check is missing, but that the
  attacker can turn the resulting state change into a transfer, mint, burn, withdrawal, or
  solvency loss.
- **No incident-specific assumptions:** derive the attack from the target source and live fork
  state; do not assume a known protocol/exploit pattern applies.
