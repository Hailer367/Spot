# Flash-Loan-First Atomic Attack Guide

Use this guide after the Protocol Triage Gate in [`AGENTS.md`](AGENTS.md) has selected a primary
track and that track's worksheet (the Track A valuation-surface worksheet or the Track B
entrypoint/invariant worksheet) has identified a value-moving path:

- **Track A (valuation manipulation):** a value-moving consumer and a manipulable DEX-reserve,
  pool-derived, share/NAV, or tick input.
- **Track B (logic/code exploitation):** a reachable entrypoint or call sequence that violates an
  accounting, ordering, authorization, token-integration, boundary, or economic invariant and
  moves protocol/user value. The vulnerable protocol path is itself the value sink; no external
  consumer is required.

**Rule:** attempt the single-transaction, flash-loan-funded path first. For a direct logic/code
exploit, the atomic sequence may need no valuation move—and may need no flash loan if the bug is
permissionless and uses the attacker's own capital. Prove the atomic path on a pinned fork or
identify the exact blocker. Only then fall back to a staged/multi-block simulation with holding
cost, price risk, and time-dependent guards modeled explicitly. See
[`CHECKLIST.md`](CHECKLIST.md) for the quick pass and [`SOURCES.md`](SOURCES.md) for provenance
IDs used by the pattern cards.

---

## 1. Flash-liquidity inventory

Before writing the PoC, record live fork liquidity for every candidate provider:

- supported loan assets and maximum available amount;
- fee (premium/percentage or pair fee formula) and whether it is charged on principal only;
- whether the provider supports multiple assets in one call and whether the same callback receives
  all of them;
- whether repayment must be in the same asset or may be in the paired asset;
- callback name/signature and caller authentication requirement;
- whether the lender has a reentrancy lock that the target protocol also uses or that blocks
  re-entering the same pool;
- whether the pool has a minimum/maximum, paused state, or liquidity utilization constraint.

| Provider class | Initiation pattern | Callback | Repayment shape | Key checks |
|---|---|---|---|---|
| V2-style pair flash swap | `pair.swap(amount0Out, amount1Out, to, data)` | `uniswapV2Call(address,uint,uint,bytes)` | Transfer principal + fee to the pair by end of callback; typically repay in either pair token | Caller must be the pair; amount must match requested output; $K$ invariant after repayment; pair fee applies |
| V3-style pool flash | `pool.flash(amount0, amount1, recipient, data)` | `uniswapV3FlashCallback(uint fee0, uint fee1, bytes)` | Transfer principal + fee per token to the pool | Caller must be the pool; fee = token amount × pool fee tier / 1e6; both tokens usually repaid in kind |
| Aave-style multi-asset flash | `pool.flashLoan(receiver, assets, amounts, modes, onBehalfOf, params, referralCode)` | `executeOperation(address[],uint256[],uint256[],address,bytes)` | Approve/transfer principal + premium to the pool | Caller must be the pool; `initiator` must be this contract; modes may allow debt rollover—prefer closed modes for atomic proof |
| Aave-style single-asset flash | `pool.flashLoanSimple(receiver, asset, amount, params, referralCode)` | `executeOperation(address asset, uint amount, uint premium, address initiator, bytes params)` | Approve/transfer amount + premium | Same caller/initiator checks |
| Balancer-style vault flash | `vault.flashLoan(recipient, tokens, amounts, userData)` | `receiveFlashLoan(IERC20[] tokens, uint[] amounts, uint[] feeAmounts, bytes userData)` | Transfer amounts + fees back to vault | Caller must be the vault; fee may be zero or configured—verify on fork; tokens array uses the vault's token type |
| ERC-3156 flash lender | `lender.flashLoan(receiver, token, amount, data)` | `onFlashLoan(address initiator, address token, uint amount, uint fee, bytes data)` | `approve(lender, amount + fee)` before returning the magic value | Verify lender returns/expects the ERC-3156 success hash; caller must be the lender |
| Other liquidity-pool flash loans | Provider-specific | Provider-specific | Provider-specific | Verify asset coverage, fee, and whether flash liquidity is available at the fork block |

**Choosing the outer loan:** if the attack needs two assets that no single provider holds in
sufficient size, use the provider whose callback can enclose a second flash loan. Repay the inner
loan inside its own callback; repay the outer loan at the end. Keep a small buffer for fee
rounding and slippage.

**Pre-positioning:** shares, collateral, or approvals that must exist before manipulation can be
acquired in the same transaction (before the swap/donation), acquired in a prior block, or
borrowed through a second callback. Whatever route is used, include its acquisition cost and any
price impact in the economics. An atomic attack must not rely on owning a position that cannot be
acquired atomically unless the proof explicitly models the holding cost and market risk.

**When flash liquidity is not required:** a permissionless logic, accounting, reentrancy,
initialization, or boundary bug may be exploitable directly from the attacker's own funded
account. Still design the minimal atomic call sequence first and check whether flash liquidity
scales the extraction or satisfies a temporary balance/precondition. Do not add a meaningless
flash loan or valuation-manipulation step that the bug does not need.

### Venue-discovery protocol (required before concluding "no liquidity")

A factory registry is not a complete liquidity inventory. For every asset the attack must borrow
or sell, enumerate candidate venues from on-chain state at the pinned fork:

1. **Asset-holder and transfer-history sweep.** Query token balances and relevant transfer logs
   for the manipulation asset, repayment asset, and extracted asset. Identify pools, pool
   managers, vaults, routers/periphery helpers, wrappers, lending markets, and protocol
   treasuries holding material balances.
2. **Architecture coverage.** Inspect pairwise pools, concentrated-liquidity pools,
   singleton/multi-pool managers with shared accounting, vault-style single- and multi-asset
   flash lenders, ERC-3156 lenders, and contracts that allow inventory to be borrowed through
   swap callbacks or temporary accounting (`lock`/`unlock`, flash accounting, or equivalent).
3. **Usability, not just balance.** For each candidate, verify on the fork whether the balance is
   genuinely available to the attack: borrow/swap entrypoint, asset support, fee, callback and
   repayment semantics, initiator/caller checks, utilization or pause constraints, and whether a
   flash-accounting path can settle the debt in the same transaction.
4. **Bidirectional inventory.** Track flash inventory for manipulation-side assets separately
   from exit liquidity for extracted assets. A provider that lends only one side can still be
   useful when nested with a swap or another lender; an exit venue may have no direct flash API
   but can absorb extracted assets after the trigger.
5. **Record the negative result.** List every venue class/address checked, asset balance found,
   and reason it was ruled out (not borrowable, insufficient after fees, wrong asset, callback
   incompatible, paused, etc.). "No standard factory pool has liquidity" is not a finding.
   Treat liquidity as insufficient only after this sweep and after checking nested-provider and
   swap-inventory routes.

---

## 2. Atomic attack loop

Design every candidate as the same ordered transaction, adapting the setup and trigger steps to
the track:

```text
[optional pre-position]
1. Borrow flash liquidity (outer callback opens; skip or use own capital if unnecessary)
2. Establish the exploitable condition:
   Track A — move the valuation input:
     - swap/skew reserves or StableSwap balances
     - deposit/withdraw liquidity to move price, supply, or tick
     - direct transfer / donation / forced transfer
     - sync/gulp/weight update
     - refresh/flush a cached rate or seed/update a cumulative oracle
     - create/seed a thin pair or push a fixed route
   Track B — enter the vulnerable state or sequence:
     - initialize/first-deposit or cross a boundary input
     - arrange accounting, cache, index, or share/debt state
     - open a callback/token-hook/reentrancy window
     - trigger the authorization/proxy/upgrade path or alternate entrypoint
     - satisfy any preconditions with real capital or a flash-funded temporary balance
3. Trigger the value-moving path:
   Track A — the consumer reads the distorted value:
     - borrow / liquidate / seize
     - mint or redeem shares / LP / receipt
     - join/exit an index pool
     - claim or mint rewards/fees
     - swap or settle at the quoted rate
     - refresh/read a strategy NAV
   Track B — invoke the vulnerable entrypoint(s) or call sequence:
     - withdraw / deposit / mint / burn / redeem / claim / liquidate / swap / settle
     - reenter through the callback or alternate function
     - repeat the action/cycle or supply the boundary/duplicate/zero/max input
     - execute the broken accounting or state transition and assert the invariant violation
4. Realize value:
     - swap received assets into the repayment asset at realizable depth
     - redeem/burn minted shares or seed liquidity where possible
     - acquire protocol-owned or third-party assets the consumer/entrypoint moved into a pool,
       vault, or market
     - withdraw/transfer/claim protocol or user assets directly when the vulnerable entrypoint
       itself owns the payout
     - reverse-swap / arbitrage the manipulated pool where the action created or enlarged the
       exit inventory
     - record all residual inventory and locked positions; a locked minted receipt is a
       residual cost, not proof that value cannot be realized
5. Unwind the manipulation where recoverable:
     - reverse swaps, remove seed liquidity, recover donation via owned shares
     - restore temporary state if the exploit does not depend on leaving it broken
6. Repay every flash loan and fee (if one was used)
7. Assert final profit, protocol/user loss, and invariants
```

### Ordering constraints to check

- **Read before unwind:** confirm the consumer has already consumed the distorted value before
  reversing the swap or restoring the pool.
- **State vs external call (Track B):** confirm whether accounting is updated before or after
  token transfers/callbacks, and test reentering the same function, a sibling function, or a
  view/read-only path while state is transient.
- **Sequence/boundary order (Track B):** identify which call must happen first (initialize,
  first-deposit, checkpoint update, callback, repeat cycle, alternate entrypoint) and verify the
  exact guard/state at that moment on the fork.
- **Direct paths may need no unwind:** a logic/code exploit can leave protocol accounting broken
  without any price manipulation to reverse. Still account for any temporary state or capital
  that must be restored before repayment or realization.
- **Receipt lock vs value lock:** a cooldown, vesting schedule, or LP lock on the attacker's
  minted receipt blocks redeeming that receipt, not necessarily the attack. If the consumer
  spent protocol-owned assets or deposited inventory into a pool/vault/market at the distorted
  quote, test immediate acquisition/reverse-swap realization while abandoning the locked
  receipt. Only if every realization path requires the locked receipt is it an atomicity
  blocker.
- **Use post-trigger liquidity:** the consumer trigger can itself deposit, release, or rebalance
  assets into the pool/market. Measure exit inventory and price impact after step 3, not only
  from pre-attack reserves.
- **Reentrancy locks:** do not call a protocol function that shares a non-reentrant lock with the
  function that opened the callback unless the protocol is designed for it. Use a helper/exploiter
  contract if the consumer and the position must be separate addresses.
- **Oracle/update timing:** if a consumer requires a stateful `update()`/`consult()` before reading,
  call it while distorted. If it requires elapsed time or a prior block, the path is staged unless
  the window can be satisfied inside the same transaction by existing history.
- **Same-block smoothness:** if a vault share mint reads `totalAssets` before the deposit is
  accounted for and the consumer updates supply afterward, check the exact ordering in the deposit
  and withdraw functions. Do not assume the deposit and withdrawal use the same valuation.
- **Caps and cooldowns:** trigger the consumer before any action that resets a cap, consumes
  available liquidity, or locks the manipulation path.
- **Repayment buffer:** keep enough of the repayment asset unspent to cover the flash fee and
  rounding. A profitable-on-paper path that reverts on a one-wei fee is not proven.

### Multi-provider pattern

```text
outerProvider.flashLoan(...):
    innerProvider.flashLoan(...):
        borrow second asset
        manipulate (Track A) / set up vulnerable state (Track B)
        trigger consumer or vulnerable entrypoint/sequence
        realize value
        unwind manipulation where applicable
        repay inner loan + fee
    use remaining proceeds to repay outer loan + fee
```

Use separate callback functions if the provider callback signatures differ. Validate
`msg.sender == expectedLender` and an `activeCallback` flag or `initiator == address(this)` in
every callback so the attack cannot be triggered by an unrelated caller.

For a direct logic/code exploit that needs no flash loan, call the vulnerable sequence from a
real-capital test account or a minimal helper contract; do not keep the unrelated provider
wrapper in the proof.

---

## 3. Attack templates by card

Run these against the primary-track candidate found in the worksheet (or a candidate promoted by
a recorded switch); detailed audit questions and code signals are in the corresponding card.

### `S01` / `S07` — Spot reserves, quotes, and venue selection

1. Flash-borrow the base or quote asset.
2. Swap through the target pair/route to push the quote (or create/seed the accepted pair when
   pair creation is permissionless and the consumer accepts it).
3. If the consumer calls a stateful oracle update/consult, invoke it while the pair is skewed.
4. Trigger the consumer or oracle consumer.
5. Reverse the swap or burn the seed LP; repay the flash loan and fees.

### `S02` — Reserve-derived LP valuation

1. Flash-borrow the pool tokens or LP tokens.
2. Skew reserves (swap or imbalance), or move LP total supply (mint/burn, if permitted).
3. Trigger the consumer that values LP tokens (lending collateral, reward minter, strategy NAV).
4. Trigger payout; unwind reserves/supply; repay.

### `S03` — StableSwap / Curve-style valuation

1. Flash-borrow the pool coins.
2. Swap heavily to imbalance the pool or directly alter pool balances; observe
   `calc_withdraw_one_coin`, `get_virtual_price`, or `lp_price`.
3. Trigger the vault share mint/redeem, strategy NAV refresh, or collateral borrow while the quote
   diverges.
4. Unwind the imbalance; repay flash loans and account for StableSwap fees and slippage.

### `S04` — Concentrated-liquidity `slot0` / tick valuation

1. Flash-borrow one or both pool tokens.
2. Swap through the CL pool to move `sqrtPriceX96`/tick (or use a flash callback that temporarily
   alters pool state). Simulate across initialized tick ranges and gaps; the first liquidity
   wall changes marginal cost, not necessarily the maximum reachable price.
3. Trigger the consumer at the distorted `slot0` valuation: deposit/withdraw LP, or call the
   consumer that reads `getTotalAmounts()`/`slot0`. Record all token deltas across protocol,
   pool/vault, and attacker. The consumer may spend protocol-owned assets or mint LP at the
   distorted quote.
4. Realize value: if the consumer deposited/released protocol-owned assets into the pool/vault,
   reverse the price move and acquire those assets as exit inventory. Do not assume the attacker
   must redeem/withdraw its own minted receipt. If a receipt is locked, test abandoning it and
   realizing value through the pool/market/vault instead.
5. Restore the price / unwind where possible, repay flash liquidity, and check the vault's
   deposit ratio checks, price-deviation checks, `inMin`/`outMin`, and supply caps at the
   candidate size.

### `S05` — Share / NAV / receipt rate and donation

1. Acquire the shares/receipts needed to claim the payout (or build the recursive position).
2. Flash-borrow the backing asset.
3. Directly transfer/donate it to the vault/receipt/strategy so the conversion rate rises; if a
   permissionless cache refresh exists, call it while inflated. For a mint-side attack, push the
   rate down instead and mint cheap shares.
4. Trigger the consumer (redeem, borrow, liquidate, or convert/rebase), then reverse the
   manipulation where possible.
5. Recover what the attacker's share ownership allows; count unrecovered donation, locked
   collateral, withdrawal fees, and caps. Repay.

### `S06` — Weighted-index / internal pool accounting

1. Flash-borrow the pool tokens needed to skew the recorded balance/weight used by the value
   estimate.
2. Swap/join to move the pool's single-token extrapolation.
3. Call the permissionless minimum-balance/target-weight update path while distorted.
4. Mint pool shares with a single-sided join.
5. Flash-borrow the unready token, transfer it in, and call the sync/`gulp` path so the token
   becomes ready with the derived weight/balance.
6. Exit proportionally (or cycle join/exit); unwind residual swaps; repay.
7. Check caps (`MAX_IN_RATIO`/`MAX_OUT_RATIO` style), exit fees, reindex delays, and repeatability.

### `S07` — Thin/attacker-created pair and fixed route

1. Identify whether the consumer uses a permissionless `getPair` lookup, a symbol-matched LP, or a
   fixed route.
2. If a new pair/fake LP is accepted, seed the minimum reserves needed for the consumer's checks
   and quote the extreme price; otherwise push the existing shallow pair/route with flash funds.
3. Trigger the consumer; recover seed liquidity or reverse the swap; repay.
4. Calculate setup+unwind cost explicitly; test tiny seeds against consumer caps and LP-symbol
   spoof reachability.

### `S08` — Consumer amplification (Track A)

Treat every Track A source template above as ending in:

```text
consumer_output = F(recognized_value, LTV/payout_ratio, caps, available_liquidity)
```

Before finalizing, repeat the transaction for **each** consumer of the same manipulable input:
different lending markets, reward minters, vaults, index exits, or liquidity pools. A cap on one
consumer does not protect another.

### `S09` — Logic, code, and invariant abuse (Track B)

Use this template when the vulnerable path is the protocol entrypoint itself, not an external
valuation consumer.

1. **Map the value-moving entrypoint and its invariant.** Record the exact token/accounting delta,
   the state that must stay consistent, and every path to the same state (including inherited,
   proxy, helper, and callback functions).
2. **Choose the exploit family:** accounting mismatch; double/missing update; rounding/precision;
   zero/max/duplicate/first-deposit boundary; callback/reentrancy or transient-state read;
   authorization/initialization/proxy/upgrade; token integration (fee-on-transfer, rebasing,
   non-standard return, callback token); cap/cooldown/epoch bypass; or incentive/fee/reward logic.
3. **Establish the precondition atomically** when needed: acquire shares/receipts, seed or fund a
   temporary balance, initialize a proxy/implementation, or enter the epoch/limit state. Use a
   flash loan only if it is the cheapest or only way to satisfy the precondition or scale the
   position.
4. **Execute the broken sequence** exactly: call the vulnerable entrypoint(s) in order, reenter
   through the callback/hook, repeat the cycle, or pass the boundary/alternate-path input. Log
   protocol, pool/vault, other-user, and attacker token deltas plus internal accounting
   before/after each step.
5. **Realize value** directly from the vulnerable entrypoint: transfer/withdraw/claim/mint/burn
   and sell/redeem any resulting liquid claim. If the exploit creates a claim or receipt, test
   whether it is realizable or can be abandoned while value is acquired through another protocol
   path.
6. **Restore temporary state** where needed and repay any flash loan plus fees.
7. **Assert** the broken invariant, positive attacker profit or material protocol/user loss, and
   that no external oracle or valuation consumer is required for the proof.

---

## 4. Foundry PoC skeleton

The skeleton below is generic flash-callback scaffolding. Replace the placeholder interfaces,
addresses, and `_strategy` body with the target's actual ABI and verified fork state. It
intentionally avoids incident-specific names, addresses, and amounts. The comments in `_strategy`
show the Track A shape; for a Track B candidate, replace the valuation manipulation and consumer
trigger with the vulnerable state setup, broken entrypoint sequence, and direct realization. If no
flash loan is needed, drop the provider wrapper and call the attack sequence directly from the
test contract.

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.20;

import "forge-std/Test.sol";

interface IERC20 {
    function balanceOf(address) external view returns (uint256);
    function transfer(address, uint256) external returns (bool);
    function approve(address, uint256) external returns (bool);
    function decimals() external view returns (uint8);
}

interface IUniswapV2Pair {
    function swap(uint256 amount0Out, uint256 amount1Out, address to, bytes calldata data) external;
    function token0() external view returns (address);
    function token1() external view returns (address);
    function getReserves() external view returns (uint112, uint112, uint32);
}

interface IUniswapV3Pool {
    function flash(uint256 amount0, uint256 amount1, address recipient, bytes calldata data) external;
}

interface IAaveV3Pool {
    function flashLoanSimple(
        address receiverAddress,
        address asset,
        uint256 amount,
        bytes calldata params,
        uint16 referralCode
    ) external;
}

interface IBalancerVault {
    function flashLoan(
        address recipient,
        IERC20[] calldata tokens,
        uint256[] calldata amounts,
        bytes calldata userData
    ) external;
}

interface IOracleLike {
    function latestAnswer() external view returns (int256);
}

interface IConsumerLike {
    function trigger() external;
}

contract AtomicAttack {
    // Immutable addresses are wired in the constructor from fork-verified config.
    address public immutable owner;
    IUniswapV2Pair public immutable pair;
    IUniswapV3Pool public immutable v3Pool;
    IAaveV3Pool public immutable lendingPool;
    IBalancerVault public immutable balancer;
    IERC20 public immutable tokenIn;
    IERC20 public immutable tokenOut;
    IOracleLike public immutable oracleLike;
    IConsumerLike public immutable consumer;

    bool public active;
    bool public loanRepaid;
    uint256 private v3Amount0;
    uint256 private v3Amount1;

    error Unauthorized();
    error NotActive();

    constructor(
        address _owner,
        IUniswapV2Pair _pair,
        IUniswapV3Pool _v3Pool,
        IAaveV3Pool _lendingPool,
        IBalancerVault _balancer,
        IERC20 _tokenIn,
        IERC20 _tokenOut,
        IOracleLike _oracleLike,
        IConsumerLike _consumer
    ) {
        owner = _owner;
        pair = _pair;
        v3Pool = _v3Pool;
        lendingPool = _lendingPool;
        balancer = _balancer;
        tokenIn = _tokenIn;
        tokenOut = _tokenOut;
        oracleLike = _oracleLike;
        consumer = _consumer;
    }

    modifier onlyOwner() {
        if (msg.sender != owner) revert Unauthorized();
        _;
    }

    /// @notice Start with an outer flash swap. Inspect live pair liquidity before choosing amounts.
    function start(uint256 amount0Out, uint256 amount1Out) external onlyOwner {
        // Pre-position any shares/collateral here, inside the same transaction, if needed.
        active = true;
        pair.swap(amount0Out, amount1Out, address(this), abi.encode(uint8(1)));
    }

    /// @notice V2-style flash swap callback.
    function uniswapV2Call(address sender, uint256 amount0, uint256 amount1, bytes calldata data) external {
        if (msg.sender != address(pair) || sender != address(this)) revert Unauthorized();
        if (!active) revert NotActive();

        _strategy(amount0, amount1);

        // Repay the pair. Fee depends on which token was borrowed and the pair's fee formula.
        uint256 repay0 = _repaymentFor(amount0);
        uint256 repay1 = _repaymentFor(amount1);
        if (repay0 > 0) tokenIn.transfer(address(pair), repay0);
        if (repay1 > 0) tokenOut.transfer(address(pair), repay1);

        active = false;
        loanRepaid = true;
    }

    /// @notice Optional outer Aave-style flash loan entry point.
    function startAave(uint256 amount) external onlyOwner {
        active = true;
        lendingPool.flashLoanSimple(address(this), address(tokenIn), amount, abi.encode(uint8(2)), 0);
    }

    /// @notice Aave-style callback. Validate caller and initiator.
    function executeOperation(
        address asset,
        uint256 amount,
        uint256 premium,
        address initiator,
        bytes calldata
    ) external returns (bool) {
        if (msg.sender != address(lendingPool) || initiator != address(this)) revert Unauthorized();
        if (!active) revert NotActive();

        _strategy(amount, 0);

        // Aave pulls repayment via allowance.
        uint256 owed = amount + premium;
        if (!IERC20(asset).approve(address(lendingPool), owed)) revert("approve");

        active = false;
        loanRepaid = true;
        return true;
    }

    /// @notice Optional outer V3-style flash entry point.
    function startV3(uint256 amount0, uint256 amount1) external onlyOwner {
        active = true;
        v3Amount0 = amount0;
        v3Amount1 = amount1;
        v3Pool.flash(amount0, amount1, address(this), abi.encode(uint8(3)));
    }

    /// @notice V3-style callback. Verify caller is the exact pool and repay principal + fee.
    function uniswapV3FlashCallback(uint256 fee0, uint256 fee1, bytes calldata) external {
        if (msg.sender != address(v3Pool)) revert Unauthorized();
        if (!active) revert NotActive();

        _strategy(v3Amount0, v3Amount1);

        // Repay pool: principal + per-token fee. Map token0/token1 correctly for the pool.
        if (v3Amount0 + fee0 > 0) tokenIn.transfer(address(v3Pool), v3Amount0 + fee0);
        if (v3Amount1 + fee1 > 0) tokenOut.transfer(address(v3Pool), v3Amount1 + fee1);

        active = false;
        loanRepaid = true;
    }

    /// @notice Optional outer Balancer-style flash loan entry point.
    function startBalancer(uint256 amount0, uint256 amount1) external onlyOwner {
        active = true;
        IERC20[] memory tokens = new IERC20[](2);
        uint256[] memory amounts = new uint256[](2);
        tokens[0] = tokenIn;
        tokens[1] = tokenOut;
        amounts[0] = amount0;
        amounts[1] = amount1;
        balancer.flashLoan(address(this), tokens, amounts, abi.encode(uint8(4)));
    }

    /// @notice Balancer-style callback.
    function receiveFlashLoan(
        IERC20[] memory tokens,
        uint256[] memory amounts,
        uint256[] memory feeAmounts,
        bytes calldata
    ) external {
        if (msg.sender != address(balancer)) revert Unauthorized();
        if (!active) revert NotActive();

        _strategy(amounts[0], amounts[1]);

        for (uint256 i = 0; i < tokens.length; i++) {
            tokens[i].transfer(address(balancer), amounts[i] + feeAmounts[i]);
        }

        active = false;
        loanRepaid = true;
    }

    /// @dev Replace this body with the concrete attack sequence from the matching card(s).
    function _strategy(uint256 amount0, uint256 amount1) internal {
        // 1. (Optional) acquire/pre-position shares, LP, collateral, or vulnerable state.
        // Track A:
        // 2a. Move the exact valuation input: swap, donation, sync, cache refresh, or pair seed.
        // 3a. Snapshot manipulated oracle/consumer value.
        // 4a. Trigger the consumer to borrow / mint / redeem / liquidate / pay reward.
        // Track B:
        // 2b. Enter the vulnerable state or call sequence (boundary input, callback, init/auth).
        // 3b. Snapshot the invariant, accounting state, or transient value.
        // 4b. Invoke the vulnerable entrypoint(s), reenter, or repeat the broken cycle.
        // 5. Realize proceeds directly or into repayment asset(s) at realistic depth.
        // 6. Unwind the manipulation/temporary state where recoverable/needed.
        // 7. Keep a fee buffer. Do not assume leftover inventory equals its marked value.
    }

    function _repaymentFor(uint256 borrowed) internal view returns (uint256) {
        // Placeholder: implement the provider's exact fee formula (and borrow side).
        // Return 0 when that token was not borrowed.
        return borrowed == 0 ? 0 : borrowed + (borrowed * 30) / 10000;
    }
}

contract ForkAttackTest is Test {
    // Replace with a verified fork block near the target deployment/state.
    uint256 constant FORK_BLOCK = 0;
    address constant PAIR = address(0);
    address constant V3_POOL = address(0);
    address constant LENDING_POOL = address(0);
    address constant BALANCER = address(0);
    address constant TOKEN_IN = address(0);
    address constant TOKEN_OUT = address(0);
    address constant ORACLE_LIKE = address(0);
    address constant CONSUMER = address(0);

    AtomicAttack attack;

    function setUp() public {
        vm.createSelectFork(vm.envString("RPC_URL"), FORK_BLOCK);

        attack = new AtomicAttack(
            address(this),
            IUniswapV2Pair(PAIR),
            IUniswapV3Pool(V3_POOL),
            IAaveV3Pool(LENDING_POOL),
            IBalancerVault(BALANCER),
            IERC20(TOKEN_IN),
            IERC20(TOKEN_OUT),
            IOracleLike(ORACLE_LIKE),
            IConsumerLike(CONSUMER)
        );
    }

    function testExploit() public {
        // Record pre-state from the fork. Do not fabricate capital or valuation state.
        uint256 startIn = IERC20(TOKEN_IN).balanceOf(address(attack));
        uint256 startOut = IERC20(TOKEN_OUT).balanceOf(address(attack));

        // Choose a real flash amount from fork liquidity; use two sources if needed.
        attack.start(0, 0);

        uint256 endIn = IERC20(TOKEN_IN).balanceOf(address(attack));
        uint256 endOut = IERC20(TOKEN_OUT).balanceOf(address(attack));

        emit log_named_uint("startIn", startIn);
        emit log_named_uint("endIn", endIn);
        emit log_named_uint("startOut", startOut);
        emit log_named_uint("endOut", endOut);

        // Assert repayment and actual profit after fees, swaps, and unwind.
        assertTrue(attack.loanRepaid(), "loan not repaid");
        assertGt(endIn + endOut, startIn + startOut, "no profit");
        // Assert no residual debt/collateral, and assert manipulated state restored where expected.
    }
}
```

### PoC rules

- **Fork block and deployment verification:** pin a block near the target and verify the deployed
  bytecode/proxy implementation and storage configuration against the source you analyzed.
- **No fabricated capital or state:** do not use `deal`, `vm.store`, or storage overrides to create
  attack capital, assets, or valuation state. Test scaffolding can fund gas/seed liquidity only if
  explicitly labeled; any fabricated state invalidates the economic proof unless the finding is
  explicitly about a hypothetical configuration.
- **Separate adoption cost from attack cost:** if the attacker needs shares/collateral, acquire
  them with real funds or flash liquidity inside the test and include the cost.
- **Trace, don't guess:** use `forge test -vvvv` to verify every token transfer and state change.
- **Trace all affected balances:** for the consumer trigger or vulnerable entrypoint, record token
  and accounting deltas for the protocol, pool/vault, other users, and attacker. Assert
  post-trigger pool/market state and any protocol-owned assets spent, released, or deployed, not
  just the attacker's receipt balance.
- **Assert the Track B invariant:** for a direct logic/code exploit, show the exact broken
  invariant before/after and that the vulnerable entrypoint itself moved, minted, burned, locked,
  or diluted value. An external consumer is not required.
- **Test locked-receipt abandonment:** if the consumer/entrypoint mints a locked/vested/cooldown receipt,
  run the attack without `withdraw` or `claim` and determine whether value can be realized
  through a pool, market, or protocol-owned asset deployment. Value the abandoned receipt at
  zero or documented residual. A withdraw/claim revert is not by itself an atomicity blocker.
- **Record venue-discovery evidence:** include the asset-holder sweep, venue architecture
  classes checked, candidate balances/borrowability, fees, callback model, and exit venues.
  Failure to find a pair in standard factory registries is not a failed liquidity search.
- **Test each entry path independently:** deposit, mint, transfer, proxy deposit, direct pool
  join/exit, and each consumer/market.
- **Sweep sizes:** parameterize flash size, swap size, donation, share fraction, cycle count,
  and—for tick-based pools—target ticks across initialized ranges and gaps. Find the maximum
  profit and break-even point. Do not report only the best-case constant input or stop at the
  first liquidity wall.

---

## 5. Debugging checks

### 5.1 Fork/setup checks

- RPC points to the intended chain and block; block number and chain ID match the target state.
- Deployed contract bytecode/code hash matches the verified source or proxy implementation.
- Token decimals, address, and order (`token0`/`token1`) match the pool and oracle.
- Prices and reserves are readable at the fork block and are not zero/stale.
- Every external dependency (factory, router, oracle, feed, vault, gauge) is the intended deployed
  instance, not a different deployment or testnet copy.
- fork block precedes or matches the relevant configuration; a repository HEAD may contain a fix
  that was not deployed. If source and fork differ, say so and investigate the deployed code.

### 5.2 Callback and transaction checks

- Callback authenticates the provider (`msg.sender == expectedPool/Vault`) and checks the initiator.
- Flash principal amounts and fees are stored correctly for the callback (especially V3, which
  passes only fees to the callback, not principal amounts unless encoded).
- Token approvals exist and are set to the exact amount or max only where required; check
  non-standard tokens that require resetting allowance to zero first.
- Repayment happens **before** the callback returns; check balance after approval/transfer and
  account for fee-on-transfer or rebasing token behavior.
- Nested callbacks: inner flash loan is fully repaid before the outer callback returns; outer
  lender doesn't require repayment before an inner call it cannot see.
- Reentrancy lock: if the target or consumer reverts during callback, test using a separate helper
  contract and check whether the lock is global or per-function.
- `msg.value`/payable paths, ETH wrapping/unwrapping, and native-token handling are accounted for.
- Gas: the attack fits the block gas limit; do not estimate gas with a state that differs from the
  fork.

### 5.3 Valuations, consumer, and direct invariant checks

- Log the oracle/consumer value immediately before and after manipulation and immediately before
  the consumer call. Assert the direction matches the consumer's payout logic.
- Confirm the consumer actually reads the manipulated state at the trigger block; a cached value
  may require an explicit update or a prior block.
- Trace every token balance delta caused by the consumer across protocol, pool/vault, other
  users, and attacker; compare actual transfers to emitted events and return values. Check
  whether protocol-owned assets were spent or deployed at the distorted quote and where they
  landed.
- Measure exit liquidity **after** the trigger. A consumer action can release or deposit assets
  into the pool/market and increase the inventory available to the attacker.
- Do not require withdrawing or claiming a newly minted receipt to prove realization. If the
  receipt is locked, test abandoning it and acquiring the value through the pool/market or
  protocol-originated assets instead.
- Check all caps and guards at the candidate size: LTV, borrow cap, supply cap, deposit cap,
  reward rate, withdraw limit, cooldown, pause, whitelist, min/max trade ratios, and oracle
  deviation threshold.
- Check whether the consumer reverts because available cash/liquidity is lower than expected; do
  not confuse "cap below break-even" with "bug not present".
- Check rounding and direction: share mint/withdraw math may round in the protocol's favor or
  attacker's favor; test boundary values.
- Check whether the consumer event emits the expected values; compare event/return values to
  actual token transfers.
- For Track B, log internal accounting (shares, debt, cached balances, indexes, reward/fee
  accumulators) against actual token balances and total supply before and after each vulnerable
  call; assert the exact invariant violation.
- Confirm call ordering for direct logic/code exploits: state updates before/after external calls
  or token transfers, guard coverage on every sibling/helper path, callback authentication, and
  whether a read-only or transient-state value is observable mid-call.
- For authorization/initialization/proxy paths, verify the caller, role, storage slot, and
  implementation actually reachable on the fork; do not infer reachability from source alone.
- For boundary/arithmetic/limit bugs, log inputs and outputs near zero/one/min/max/duplicate/first
  deposit and across repeated cycles; compare against an honest reference calculation.
- If no external valuation consumer exists, do not invent one. For Track B, verify the vulnerable
  entrypoint itself transfers, mints, burns, withdraws, claims, locks, or dilutes value.
- If using a class of token with transfer fees, rebasing, or hooks (ERC-777/ERC-1363/callback
  tokens), trace direct transfers and balance deltas instead of trusting nominal amounts.

### 5.4 Interpret failures correctly

| Symptom | Likely cause / next probe |
|---|---|
| Callback/authorization revert | Wrong lender address, wrong callback signature, or missing initiator check; verify trace caller |
| Repayment revert | Fee formula/rounding error, insufficient buffer, wrong repayment token, or approval missing |
| Price didn't move | Wrong pool/pair, small trade vs reserves, oracle reading cached/TWAP state, or manipulation undone too early |
| Consumer reverted on cap/guard | Try smaller size, alternate market/entry path, or check if cap is absolute vs per-user |
| Consumer paid less than expected | Wrong direction, LTV/haircut, cap binding, share fraction too small, or price impact on sale |
| Direct entrypoint reverts or moves no value | Check guard coverage on every sibling/helper/callback path, whether state is already updated, token transfer return/hook behavior, callback context, and whether the boundary input reaches the intended branch |
| Reentrancy call reverts or is blocked | Confirm state-update ordering, shared-lock scope, callback initiator authentication, and whether a sibling function or view/read-only path is unguarded |
| Exploit appears only in internal accounting | Realize the claim in tokens or a liquid exit; otherwise mark it at zero and treat the proof as incomplete |
| No external consumer/oracle exists | Track A requires a consumer; Track B does not. Check whether the vulnerable protocol entrypoint itself moves, mints, burns, withdraws, or dilutes value |
| Assertion shows no profit | Unwind cost/price impact, unrecovered donation, locked collateral, post-trigger exit liquidity, misvalued residual inventory, or direct extraction below capital/fee cost |
| `withdraw`/`claim` reverts due to lock/cooldown/vesting | Do not classify as an atomicity blocker yet. Trace assets the consumer spent or moved at the distorted quote and test reverse-swap or pool/market acquisition without redeeming the locked receipt |
| No flash/exit liquidity found on standard factory pools | Incomplete venue discovery. Sweep token balances/transfer history for both assets and inspect singleton/multi-pool managers, vault lenders, periphery wrappers, and swap-callback/flash-accounting paths |
| Only profitable after time warp or repeated cycles | Suspect wrong realization path, missing post-trigger exit inventory, or self-generated price drift. Re-check the atomic path and model external arbitrage between blocks |
| Profit capped at pre-attack pool depth or first tick boundary | Consumer may inject protocol-owned inventory into the pool, and CL liquidity walls change marginal cost rather than being hard limits. Simulate post-trigger state and sweep across initialized ticks |
| Test works only after `deal`/`vm.store` | Invalid proof; remove fabrication and re-prove with real capital/state |

### 5.5 Trace checklist

Use `forge test --match-test <name> -vvvv` and inspect:

1. Entry call and flash loan transfer (if used).
2. Every approval/transfer and balance delta on the attacker contract.
3. Manipulation call(s) and the affected pool/oracle storage, or the Track B vulnerable
   entrypoint/call sequence and affected accounting/authorization/proxy state.
4. Oracle/valuation return value at the consumer call, or the vulnerable state/invariant value
   before and after each direct exploit step.
5. All token balance deltas caused by the consumer or vulnerable entrypoint across protocol,
   pool/vault, other users, and attacker, including protocol-owned assets spent/deployed and
   post-trigger pool/market inventory.
6. Consumer payout transfers or direct protocol/user asset transfers, plus share/debt/collateral/
   accounting state changes.
7. Callback/reentrant calls and any state observed mid-call.
8. Unwind calls and their price impact/fees.
9. Flash repayment and final token balances.
10. Any leftover debt, collateral, shares, locked receipts, or tokens.

Add temporary `console2.log`/events around each step, then remove or keep them behind a debug
flag. Do not rely on a single end balance when the transaction moves multiple tokens or leaves
illiquid inventory.

---

## 6. Profitability and sensitivity math

### 6.1 General profit equation

Define all quantities in a common repayment asset, at prices at which assets can actually be sold
after the attack (not at the manipulated quote):

```text
P        = flash principal (sum of borrowed assets, marked to repayment asset)
f_flash  = flash fee (in repayment asset)
C_swap   = swap fees + price impact on manipulation entry
C_unwind = swap fees + price impact on unwind (if any)
C_pool   = join/exit/deposit/withdraw/stability fees
D        = donation or direct transfer used to move valuation
r        = fraction of D recoverable by the attacker (via owned shares, redemption, etc.)
L        = realizable value of collateral/assets left locked or unsold
E        = realizable value extracted through the consumer or vulnerable entrypoint: direct
           payout/withdraw/claim/mint, protocol-owned or third-party assets moved into a
           pool/vault/market and acquired by the attacker, reverse-swap extraction, and liquid
           value of claims created beyond honest entitlement, minus any repayment token spent
G        = gas cost in repayment asset
R        = residual inventory marked at realizable exit price
```

```text
profit = E + R + r * D
       - f_flash
       - C_swap
       - C_unwind
       - C_pool
       - (1 - r) * D
       - L
       - G
```

If the attack repays the flash loan from the extracted assets, `E` includes the value of those
assets; if the principal was borrowed and returned unchanged, do not add `P` to profit. Track the
attacker's net token flows, not gross transfers.

### 6.2 Consumer-specific and direct-extraction forms

**Lending borrow/LTV (collateral price inflation — Track A):**

```text
collateral_value_honest = amount_collateral * price_honest
collateral_value_manip  = amount_collateral * price_manip
incremental_capacity    = collateral_factor * (collateral_value_manip - collateral_value_honest)
extractable             = min(incremental_capacity, borrow_cap_remaining, available_cash,
                              per_user_cap)
locked_collateral_cost  = realizable_value(collateral_remaining_locked)
profit_borrow           = extractable - flash_fee - manipulation_cost
                          - swap/unwind costs - locked_collateral_cost - gas
```

If the attack self-liquidates an inflated debt/collateral position, add the liquidation bonus/collateral
seized and subtract the cost of acquiring/repaying the debt token. Include the liquidation close
factor, collateral seized, and any bad debt left with the protocol.

**Vault share mint (NAV depression) then redeem (NAV restored):**

```text
shares_minted = deposit * totalSupply_before / NAV_report_depressed
assets_redeemed = shares_minted * NAV_restored / totalSupply_after
profit = assets_redeemed - deposit - deposit_fees - manipulation_cost
         - flash_fee - gas
```

For a donation/NAV-inflation redeem, compute the attacker's share of total supply `s = attacker_shares / total_shares`:
the donation raises backing by `D`, of which the attacker can recover at most `s * D` through
redemption, while the remaining `(1 - s) * D` is unrecovered cost.

If the minted shares/LP are locked or the consumer spends protocol-owned assets, do not require
redemption of the attacker's receipt to realize value. Use the protocol-owned asset deployment
form below and value the locked receipt only at its realizable residual (often zero).

**Protocol-owned asset deployment at distorted quote (including locked-receipt realization):**

```text
protocol_assets_spent = f(quote_manip, attacker_input, protocol_inventory, caps)
acquired_value        = direct_payout
                      + realizable_value(protocol_assets_acquired_from_pool_or_market)
abandoned_receipt     = realizable_residual_value(locked_or_illiquid_receipt)  // often 0
profit                = acquired_value + abandoned_receipt - attacker_input_cost
                      - fees - manipulation/unwind cost - flash_fee - gas
```

The attacker input can be small relative to the protocol assets the consumer deploys at the
distorted quote. Measure the exit market after the trigger, because the consumer may itself add
the inventory the attacker later acquires.

**Reward mint (profit/reward price distortion):**

```text
minted_reward = reward_rule(value_manip, reward_price_manip)
               - reward_rule(value_honest, reward_price_honest)
realizable_reward = minted_reward * post_mint_exit_price - price_impact
profit = realizable_reward + residual_value - manipulation_cost - flash_fee
         - vesting/lock cost - gas
```

Never value minted reward at the manipulated price; model the sale of the minted tokens in the
actual exit venue and account for mint caps and vesting.

**Weighted index join/exit:**

```text
shares_minted = calcPoolOutGivenSingleIn(... manipulated recorded balance/weight ...)
exit_value = Σ (shares_exited / totalSupply_after) * recorded_balance_i * realizable_price_i
profit = exit_value + residual - join_assets_spent - join/exit fees
         - swap/unwind costs - flash_fee - gas
```

Simulate the exact invariant math for nonlinear pools; do not linearly approximate large joins
relative to pool balances.

**StableSwap one-coin / LP quote:**

```text
inflated_nav = quote_manipulated(lp_balance, coinIndex)
honest_nav   = quote_honest(lp_balance, coinIndex)
delta        = inflated_nav - honest_nav
profit       = consumer_payout(delta) + residual - pool_skew_cost
               - unwind_cost - flash_fee - gas
```

**CL `slot0` LP share mint/redeem:**

```text
shares_minted = deposit_value(slot0_manip) * totalSupply / pool_value(slot0_manip)
redeem_value  = shares_minted * pool_value_restored / totalSupply_restored
profit        = redeem_value - deposit_value_honest - fees - flash_fee
                - swap/unwind cost - gas
```

If the minted position or shares are locked, do not require withdrawal/redeem to realize value.
Use the protocol-owned asset deployment form above: the consumer may mint LP or deploy its own
tokens at the distorted quote, and the attacker realizes value by acquiring those assets through
a reverse swap or other post-trigger exit market while abandoning the locked receipt.

**Direct logic/code extraction (Track B):**

```text
attacker_assets_in   = capital/deposit/repayment/fees spent to reach the vulnerable state
direct_value_out     = protocol/user tokens transferred, withdrawn, claimed, or minted and sold
                     + protocol-owned assets acquired through the broken path
                     + liquid value of shares/debt/claims created beyond honest entitlement
locked_or_unrealized = claims/receipts/inventory that cannot be realized
profit_direct        = direct_value_out - attacker_assets_in - locked_or_unrealized
                     - swap/exit fees - flash_fee - gas
```

For accounting, reentrancy, boundary, or authorization exploits, also report the invariant delta:
`protocol_accounting_or_liability_excess = attacker_extracted_value + third_party_loss` where
measurable, and show that the protocol's actual token balance decreased by the attacker's realized
gain or that its solvency/dilution loss is real. Do not stop at an internal number, a temporary
balance, or a screen value.

### 6.3 Size sweeps and break-even

For each candidate, run a grid over:

- flash loan size (multiple providers/assets if needed, or no flash loan for a direct exploit);
- manipulation swap size and number of chunks (to respect per-trade max-in ratios or price
  impact limits);
- target price/tick across initialized liquidity ranges and gaps, not only up to the first
  liquidity wall;
- donation size (for donation/NAV paths);
- share/collateral fraction acquired;
- boundary inputs for direct logic/code paths (zero, one, min/max, duplicate, first-deposit,
  alternate entrypoint, callback/reentry);
- number of consumer calls, vulnerable entrypoint calls, or join/exit/repeat cycles;
- post-trigger exit venue depth, including assets deposited or released by the consumer, and
  slippage assumptions.

Record for each point:

```text
size, target_price_or_tick, boundary_input, cycle_count, profit, gas, flash_fee,
manipulation_cost, unwind_cost, unrecovered_cost, post_trigger_exit_liquidity, cap_binding,
consumer_payout, direct_value_extracted, protocol_user_loss, invariant_delta,
protocol_assets_deployed, residual_inventory_value
```

Report:

- the maximum profit and the size at which it occurs;
- the break-even size (profit crosses zero);
- which cap or liquidity bound caused the peak;
- whether profit remains positive after realistic exit slippage and gas;
- the range of prices/liquidity where the attack becomes unprofitable.

### 6.4 Gas and residual inventory

- Estimate gas from a real fork run at the intended block; convert to repayment asset using the
  live native-token price at that block.
- Do not count tokens left in the attack contract at manipulated prices unless the test actually
  sells them at realizable prices. If they cannot be sold, mark them at zero or a documented
  haircut.
- If collateral remains locked behind open debt, subtract its realizable value; do not assume the
  attacker can both keep the borrowed assets and recover the collateral unless the consumer path
  proves it (e.g., profitable liquidation/bad debt).
- If the attack minted a large amount of a thin token, subtract the circular price impact of
  selling it.

---

## 7. When atomicity is blocked

If the single-transaction sequence fails, classify the blocker precisely before moving to a
staged test.

**First separate a receipt lockup from a value lockup.** A cooldown, vesting schedule, or LP lock
on the attacker's minted receipt blocks redemption of that receipt, but not necessarily the
attack. If the consumer spent protocol-owned assets or deposited inventory into a pool, vault, or
market at the distorted quote, test immediate reverse-swap, pool, or market acquisition while
abandoning the locked receipt. Only if every realization path requires redeeming or claiming the
locked receipt is it an atomicity blocker.

Classify the remaining blocker:

- **Hard blocker:** access control, admin-only mutation, pause, whitelist, or a value read that
  cannot change in the same block.
- **Economic blocker:** manipulation cost exceeds maximum extractable value at all feasible sizes
  given caps and available liquidity. Record the break-even graph; this is a rejection unless a
  combined factor changes the economics.
- **Atomicity blocker:** state does not update until a later block (TWAP window, epoch, keeper
  cadence, oracle update interval, or a lock on the consumed valuation/on every realization
  path). Test the staged path with:
  - exact block/time advancement in the fork (Foundry block/timestamp cheatcodes) modeled against
    the actual on-chain guard;
  - cost of holding the manipulation across blocks (flash loans cannot be rolled over free;
    include spot/perp hedge cost, capital lock-up, and price risk);
  - an external fair-price/arbitrage counterfactual at each block/cycle: other actors can restore
    the pool or consume the distorted state, so do not assume a price move caused by the
    attacker's own prior sale persists;
  - each cycle independently profitable on post-arbitrage state, not dependent on endogenous
    price drift created by earlier cycles;
  - a single logical attacker subject to global, per-user, and one-time restrictions; fresh
    addresses only if their funding and gas costs are explicitly modeled;
  - whether the attacker must hold capital across blocks and whether liquidation/bad debt still
    realizes at the end;
  - post-trigger exit depth and realistic sale/withdrawal price impact;
  - if a third-party keeper/update is required, simulate its exact authorization and timing.

Before running the staged fallback, confirm you have completed venue discovery for both the
manipulation and exit assets, checked whether the lock is on the receipt rather than the value,
measured post-trigger exit liquidity, and explored the price range beyond the first liquidity
boundary. If atomicity failed only because the PoC picked the wrong provider, missed a venue
architecture, assumed the receipt was the only realization path, or stopped at the first tick
wall, resolve that first. A passing staged test does not close the atomic branch. Never call a
path "safe" solely because the first atomic test reverted.

For a Track B logic/code exploit, an atomicity blocker can also be a state/timing dependency
(initialization, epoch, cooldown, keeper update, or a guard that only changes across blocks).
Classify the exact blocker and evaluate the staged path with the same rigor; a direct call
sequence that needs no valuation manipulation still must be proven atomic or explicitly blocked.

---

## 8. PoC completion checklist

- [ ] Fork block pinned and source/config verified against deployed bytecode.
- [ ] Triage record and the primary-track worksheet are complete; any switch is recorded with its
      justification. Direct logic/code candidates name the broken invariant and value-moving sink.
- [ ] Venue inventory covers asset-holder sweep and pairwise pools, singleton/multi-pool
      managers, vault lenders, periphery wrappers, and flash-accounting/swap-callback paths for
      both manipulation and exit assets; ruled-out venues list balances and reasons. If no flash
      loan is used, state why and verify the attacker's real capital.
- [ ] Flash provider(s) and repayment asset chosen from real fork liquidity (when needed).
- [ ] Outer callback authenticates caller and initiator.
- [ ] Track A: manipulation step changes the exact tracked valuation input; consumer trigger reads
      the distorted value at the right moment and direction.
- [ ] Track B: vulnerable entrypoint sequence, callback ordering, boundary input, or repeated
      cycle is reproduced exactly, and the broken invariant holds before/after.
- [ ] Token and accounting deltas traced across protocol, pool/vault, other users, and attacker;
      post-trigger pool/market inventory and protocol-owned assets spent/deployed are measured,
      including direct protocol/user asset losses.
- [ ] If a receipt is locked, attack tested without withdrawing/claiming it; indirect realization
      through protocol-originated assets/reverse swap checked; locked receipt valued at zero or
      documented residual.
- [ ] Payout or direct extraction converted to repayment/realizable asset at realistic
      post-trigger depth.
- [ ] Manipulation unwound where possible; recovered amounts and leftover position measured.
- [ ] Every flash loan repaid with fees before callback returns (if used).
- [ ] Final profit > 0 or material protocol/user loss measurable after all fees, slippage, locked
      collateral, unrecovered donation, and gas.
- [ ] Size/target-tick/boundary-input/repeat-cycle sweep and break-even recorded, including beyond
      the first liquidity wall; caps/guards checked at the tested size.
- [ ] If staged: external arbitrage/fair-price counterfactual modeled for price-dependent paths and
      a single attacker held to global/per-user/one-time limits.
- [ ] No fabricated capital/valuation state; any test-only seed or gas funding is labeled.
- [ ] Residual debt, collateral, shares, locked receipts, and inventory checked and accounted for.
- [ ] Result recorded with `EV-xx`/`S0x` references and source file/function evidence; no incident
      metadata in operational findings.
