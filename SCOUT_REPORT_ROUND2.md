# Spot / DEX-Reserve Manipulation Audit — Round 2

## 0. Decision

**No new currently profitable live finding is confirmed at the pinned current fork block `26,731,940`.**

The strongest verified mechanism in this round is the **Arrakis V1 G-UNI share-pricing path** (`EV-14`, `EV-15`, `EV-16`):

- `mint()` prices new shares from `getUnderlyingBalances()`, which reads the live Uniswap V3 `slot0` sqrt price, while `burn()` redeems shares against pro-rata Uniswap V3 position liquidity. The valuation is therefore directly mutable by a Uniswap V3 swap.
- The mechanism was proven end-to-end at the earlier pinned fork block **`25,817,965`** using a real **Morpho Blue flash loan of 1,800 WETH** and no `deal`/storage overrides: the transaction repaid the flash loan and ended with **`+2.941350352900037140 WETH`** (`EV-16`).
- At the current pinned fork block **`26,731,940`**, the same sequence is negative on the original WETH/ENS vault (best sweep result approximately **`-0.6087586 WETH`** before gas), and a fresh inventory of **105 Arrakis V1 vault addresses** plus focused sweeps of selected material in-range pools produced **no positive row even before gas or flash-loan fees** (`EV-15`).

Accordingly, this document is an **explicit boundary/hypothesis report**, not a claim of a current live exploit:

1. The Arrakis V1 price-input vulnerability is **mechanically verified** with a passing local-fork proof at a pinned state.
2. The current fork state does **not** establish positive extraction for the tested vaults and sizes in prefunded sweeps.
3. The unresolved hypothesis is that a currently funded G-UNI vault whose position is in range, deep enough to pay the round-trip swap cost, and narrow enough to skew cheaply crosses break-even. No such current vault was proven in this round.

Cards exercised: `S04` (CL `slot0` valuation), `S05` (share mint/redeem valuation), and `S08` (consumer amplification). `S03`/`S06` were considered at the boundary but no new candidate was promoted to a proof in this round.

---

## 1. Evidence and scope

All state was read from Ethereum mainnet fork state; no mainnet transaction was sent.

| Evidence ID | What it supports |
|---|---|
| `EV-14` | Verified deployed Arrakis V1 `GUniPool` / `ArrakisVaultV1` source and exact share equations |
| `EV-15` | Current-block Arrakis V1 vault inventory, live valuation/tick state, and prefunded parameter sweeps at block `26,731,940` |
| `EV-16` | Pinned-fork Morpho-flash-loan reproduction at block `25,817,965` with positive post-repayment result |
| `EV-17` | Verified Gamma V4 `MultiPositionManager` source, exact share-equation review, and live state |
| `EV-18` | Gamma `UniProxyV2` / `ClearingV3` permissionless deposit path and live unpaused state |
| `EV-19` | Gamma V4 static share-math review; no positive manipulation proof claimed |
| `EV-20` | Morpho Blue flash-loan contract interface used by the Arrakis proof |

Operational addresses and fork blocks are recorded in the inventory below. Provenance, repositories, fork artifacts, and reproduction-file mapping are isolated in `SOURCES.md` under the round-2 evidence section.

---

## 2. Contract and entrypoint inventory

### 2.1 Arrakis V1 G-UNI vaults

| Contract / role | Address / selector | Value-moving entrypoint | Valuation source |
|---|---|---|---|
| Arrakis V1 implementation | `0xd68b055f...` (`EV-14`) | `mint(uint256,address)`, `burn(uint256,address)` | `getUnderlyingBalances()` → Uniswap V3 `pool.slot0()` |
| WETH/ENS G-UNI vault (proof vault) | `0x7c687f775A3b73BBAb0E15832F24caaB5D53bDDe` | `mint`, `burn` | Uniswap V3 pool `0xb9C4a5522a2f8bA9E2fF7063Df8C02ed443337A3` |
| WETH/ENS pool | `0xb9C4a5522a2f8bA9E2fF7063Df8C02ed443337A3` | `swap` | `slot0().sqrtPriceX96`, current tick |
| Morpho Blue | `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb` | `flashLoan(address,uint256,bytes)` | Supplies repayment liquidity (`EV-20`) |

### 2.2 Gamma V4 MultiPositionManager (screened candidate)

| Contract / role | Address / selector | Value-moving entrypoint | Valuation source |
|---|---|---|---|
| Gamma V4 vault (`MultiPositionManager`) | `0x6d8e84676cf2ed154ebadcb5078408b3c5bd3b9b` | `deposit`, `withdraw`, `zeroBurnAll` | Uniswap V4 `PoolManager.getSlot0` across base/limit positions |
| Uniswap V4 PoolManager | `0x000000000004444c5dc75cB358380D2e3dE08A90` | pool state / position accounting | `slot0`, position liquidity, fee growth |
| Gamma deposit proxy (`UniProxyV2`) | `0xb55C1D851765Ec4140357227A2cC27955eF2553c` (mapped in `EV-18`) | `deposit(deposit0,deposit1,to,pos,maxSlippage)` | calls manager `deposit()` |
| Gamma `ClearingV3` | `0xe911f479317027fc412671D7048a54c3d7878fC2` | `clearDeposit(to,pos)` | live `paused() == false`; no TWAP/ratio check |

---

## 3. Valuation-surface worksheet

| Market / asset | Consumer and value moved | Recognized-value equation from code | Receipt/LP conversion | Lowest-level input | Mutation paths | Live state / result | Cards |
|---|---|---|---|---|---|---|---|
| Arrakis V1 WETH/ENS G-UNI shares | `mint(mintAmount, receiver)` issues shares; `burn(burnAmount, receiver)` pays underlying tokens | `mint`: `amount0 = ceil(U0 * mintAmount / S)`, `amount1 = ceil(U1 * mintAmount / S)`, where `(U0,U1) = getUnderlyingBalances()`; `burn`: `liquidityBurned = floor(burnAmount * positionLiquidity / S)`, then pro-rata idle/fee balances | `S = totalSupply()`; vault share price is implicit in `(U0,U1)/S` | Uniswap V3 `pool.slot0().sqrtPriceX96`; `pool.positions(positionID)`; token balances; fee growth | Atomic Uni V3 swap skews tick, then permissionless `mint`; restore tick; `burn`; exit | Historical pinned block `25,817,965`: proof positive **`+2.941350... WETH`** after real 1,800 WETH Morpho flash loan. Current block `26,731,940`: original vault negative; no positive current row in tested pool/size sweep | `S04`, `S05`, `S08` |
| Arrakis V1 DAI/USDC, icETH/WETH, EURA/USDC and other live G-UNI shares | Same `mint` / `burn` equations | Same equations; weighted by each vault's live tick range and token decimals. DAI/USDC vaults use verified `GUniPool` implementation `0xb542d5c...` (`EV-14`) | `totalSupply()` per vault | Uniswap V3 `slot0` of each paired pool | Same atomic sequence; narrow ticks reduce skew cost but increase fee/range boundary effects | 105 addresses enumerated; 52 non-zero supply; 27 nominal inclusive in-range, of which 25 had non-zero position and pool liquidity. Selected material in-range vaults: DAI/USDC `0x50379f...` (~$453k underlying), DAI/USDC `0xAbDDAf...` (~$307k underlying), icETH/WETH `0x0D2A...` (`52.8013845958185585 icETH + 9.533762747160750672 WETH`), EURA/USDC `0xEDEC...` (`20,753.13 EURA + 7,112.69 USDC`). Focused current-block sweeps produced no positive row | `S04`, `S05`, `S08` |
| Gamma V4 wstETH/rETH vault shares | `deposit` mints shares; `withdraw` burns shares and pays pro-rata assets | `_calcSharesAndAmounts`: if both totals non-zero, `cross = min(amount0Desired*total1, amount1Desired*total0)`, `shares = floor(cross*S/(total0*total1))`; `_getTotalAmounts` sums live Uniswap V4 position amounts + contract idle balances + `(pendingFees - pendingFees/fee)` (live `fee = 5`, i.e. 80% retained) | `S = totalSupply()`; ratio-matched deposit | `PoolManager.getSlot0` / `getAmountsOf`, live position liquidity, `feeGrowthInside` | Spot skew can move `total0/total1`; deposit requires both tokens in current ratio and `_zeroBurnAll()` runs first | Live `getTotalAmounts()` = `10.020406755643067873 wstETH` + `718.263477408845194249 rETH`; idle balances non-zero (`0.690605042717855750 wstETH`, `0.362080739693632591 rETH`); manager `paused == false`; `UniProxyV2` (whitelisted caller) reachable by anyone through `ClearingV3` with `maxSlippage <= 10000`; no positive share-manipulation proof established; fee/idle residual hypothesis unproven | `S04`, `S05`, `S08` |

### 3.1 Exact Arrakis V1 equations

From `ArrakisVaultV1` (`EV-14`), with `S = totalSupply()` and current `sqrtRatioX96` from `pool.slot0()`:

```
amount0 = ceil(U0 * mintAmount / S)
amount1 = ceil(U1 * mintAmount / S)

U0, U1 = LiquidityAmounts.getAmountsForLiquidity(
    sqrtRatioX96, lowerTick, upperTick, positionLiquidity
) + pendingFees(net of admin fees) + idleTokenBalances
```

`getUnderlyingBalances()` calls `pool.slot0()` directly. No TWAP, cumulative tick, or signed quote is checked in `mint()`. For the verified `ArrakisVaultV1` implementation the only price guard is the manager-controlled `restrictedMintToggle`; when it is not `11111`, any caller can call `mint()`. The verified `GUniPool` implementation used by the two DAI/USDC vaults exposes no `restrictedMintToggle` getter and allows open `mint()`.

The broken invariant is:

> `share_mint_cost / shares_minted` must not depend on a same-transaction mutable Uniswap V3 spot price.

### 3.2 Exact Gamma V4 equations

From `MultiPositionManager` and `PoolManagerUtils` (`EV-17`):

```
total0, total1 = Σ positionAmounts(slot0) + contractBalances + (pendingFees - pendingFees / fee)
cross          = min(amount0Desired * total1, amount1Desired * total0)
shares         = floor(cross * totalSupply / (total0 * total1))
```

The deposit is ratio-matched after `_zeroBurnAll()`. This removes the simple unbalanced-deposit amplification present in naïve share vaults, even though the live `slot0` input is still consumed by `_getTotalAmounts()`.

---

## 4. Arrakis V1 proof at pinned fork state (`EV-16`)

### 4.1 Sequence

Pinned fork block: **`25,817,965`**. No `deal` or storage override was used; the only capital source was Morpho Blue flash liquidity.

1. Flash-borrow **1,800 WETH** from Morpho Blue.
2. Swap WETH into the WETH/ENS Uniswap V3 pool (`zeroForOne = true`) to push the live `slot0` tick down within the vault's range.
3. Call `GUniPool.mint(...)` while the spot-derived `getUnderlyingBalances()` understates the pro-rata cost of newly issued shares.
4. Swap ENS back into the pool to restore the price toward the fair tick; the vault's position is now valued at the restored composition.
5. Call `burn(...)` to redeem the newly minted shares for underlying assets.
6. Sell the remaining ENS inventory into WETH.
7. Repay the 1,800 WETH flash loan plus fee.

### 4.2 Observed result

From the pinned-fork run:

| Quantity | Result |
|---|---:|
| Morpho flash principal | `1,800 WETH` |
| Final WETH balance before loan pull | `1,802.941350352900037140 WETH` |
| Net WETH after repaying principal | `+2.941350352900037140 WETH` |
| State overrides | none |

The test path and command are mapped under `EV-16` in `SOURCES.md`. This establishes that the deployed Arrakis V1 code's share pricing is manipulable in one atomic transaction and can pay after real flash-loan repayment.

### 4.3 Why this does not establish a current live finding

At current fork block **`26,731,940`**, the same WETH/ENS vault has different live state:

- Tick range: `[32000, 60000]`
- Current tick: `63261` (outside the range)
- Underlying snapshot: `0.232760834814016574 WETH` / `10,188.032633301407897807 ENS`
- Total supply: `324.756647238033925914...` shares

Prefunded parameter sweeps at the current block remained negative, with the best tested sequence at **`-0.608758605478348414 WETH`** before gas. Replaying the historical parameters at the current block also returned negative (`-0.658363792130127769 WETH` in the prefunded harness). Because the vault is currently out of range, a skew-and-restore cycle does not reproduce the earlier favorable share mint/burn mismatch at the tested sizes.

### 4.4 Current-block G-UNI inventory and sweeps (`EV-15`)

A 105-address Arrakis V1 vault scan at block `26,731,940` found:

- `105` vault addresses with valid token/pool metadata.
- `52` vaults with non-zero total supply.
- `27` vaults whose current pool tick lies inclusively inside the vault's configured range; of these, `25` had non-zero position liquidity and non-zero pool liquidity (two sat at a range boundary with `poolLiquidity == 0`).

Selected material in-range vaults were tested with focused tick/mint sweeps:

| Vault | Pair | Pool fee | Current tick / range | Live underlying (block `26,731,940`) | Current-block sweep result |
|---|---|---:|---|---|---|
| `0x50379f632ca68d36e50cfbc8f78fe16bd1499d1e` | DAI/USDC | 100 | `-276325` / `[-276326,-276322]` | `235,290.73 DAI + 217,990.34 USDC` (≈$453.3k) | No positive row |
| `0xAbDDAfB225e10B90D798bB8A886238Fb835e2053` | DAI/USDC | 500 | `-276323` / `[-276330,-276310]` | `188,138.44 DAI + 119,337.15 USDC` (≈$307.5k) | No positive row |
| `0x0D2A2Df39436b5c5f986552869124bA29b7Df1AC` | icETH/WETH | 500 | `199` / `[-1800,200]` | `52.8013845958185585 icETH + 9.533762747160750672 WETH` | No positive row; best row was the no-mint skew/restore case at `-0.000002749022743634 WETH` |
| `0xEDECB43233549c51CC3268b5dE840239787AD56c` | EURA/USDC | 100 | `-275673` / `[-276320,-273470]` | `20,753.13 EURA + 7,112.69 USDC` (≈$29.3k at test marker `1 EURA = 1.067 USDC`) | No positive row; best row was the no-mint skew/restore case at `-0.013469 USDC` |

The two DAI/USDC vaults resolve via the EIP-1967 implementation slot to verified `GUniPool` implementation `0xb542d5cb34ef265fb87c170181127332f7797369` (`EV-14`), which uses the same `mint`/`burn` share equations; neither vault answers `restrictedMintToggle()` and both expose open `mint()`. The icETH/WETH vault resolves to implementation `0xaf4ed...`, which was not Sourcify-verified; its proxy reports `restrictedMintToggle = 100` and `arrakisFeeBPS = 250`. The EURA/USDC vault reports `restrictedMintToggle = 100`. Exploratory current-block tests used prefunded inventory for parameter search only and are not presented as final economic proofs. The remaining active in-range vaults were not individually deep-swept, so no blanket claim is made about their balances.

---

## 5. Gamma V4 screening (`EV-17`, `EV-18`, `EV-19`)

Gamma V4 was the second most concrete live spot-valuation surface examined:

- `UniProxyV2.deposit()` is callable by anyone and reaches `MultiPositionManager.deposit()` after `ClearingV3.clearDeposit()`. The manager itself enforces `msg.sender == whitelistedAddress` (the proxy). Live `ClearingV3.paused()` is `false`, and the V4 `ClearingV3` does not enforce a TWAP or deposit-ratio check (`EV-18`).
- `MultiPositionManager.deposit()` calls `_zeroBurnAll()` before computing `_getTotalAmounts()`, which reads each Uniswap V4 position through live `getSlot0` (`EV-17`).
- However, `_calcSharesAndAmounts()` ratio-matches the two deposit assets to the current total composition, and both wstETH and rETH idle balances remain non-zero. This prevents the one-sided `total0 == 0` / `total1 == 0` branches from being reached by spot skew alone.
- No positive current-block share-manipulation fork proof was produced in this round. Earlier exploratory probe notes were not preserved, so no probe result is asserted; the spot-valuation surface is reported only as a screened, unproven boundary (`EV-19`).

Residual hypothesis, **not proven**: an edge may exist in fee-growth/treasury accounting or idle-balance interaction across a deposit/withdraw boundary. Static review of `_zeroBurnAll`, `_closePair`, `_getTotalAmounts`, and `withdraw` found the fee and residual-balance accounting internally consistent: collected fees enter contract balances before `_getTotalAmounts`, treasury fees are excluded via ERC-6909 claims, and the withdrawal residual is pro-rata after principal transfer. No withdrawable accounting mismatch was demonstrated.

---

## 6. Cost / profit analysis and break-even

For Arrakis V1, an atomic attack's net economics are:

```
net = Δ_value_from_share_mispricing
      - uniswap_swap_fee_on_skew
      - uniswap_swap_fee_on_restore
      - price_impact / inventory_risk
      - flash_loan_fee
      - gas
```

The share-mispricing component scales with:

```
mintAmount / totalSupply * (fair value per share - fair value of manipulated mint cost per share)
```

The manipulation cost scales with pool depth and the distance from the current tick to the position's active range edge. Narrow ranges make the skew cheaper in price distance, but the position liquidity and fee tier determine the swap cost. At block `25,817,965` the first term exceeded the second and fee terms by about `2.94 WETH` on a `1,800 WETH` flash principal. At block `26,731,940` the vault is out of range and the tested cost terms exceed the gain on every tested pool/size.

Break-even sensitivity conditions for a current vault:

1. Vault position must be **in range** at the current tick, or the attacker must pay to bring it into range and restore it.
2. Vault supply and range width must make the skewed `getUnderlyingBalances()` materially understate the fair cost of new shares.
3. Pool depth must permit the skew and restore swaps within the vault's available exit inventory at a total fee/impact below the share mispricing gain.
4. Flash repayment must be available for the manipulation token; any residual inventory must be liquidated at a realistic post-restore price.

No tested current vault satisfied all four conditions with positive output in the prefunded sweeps; the remaining active vaults were not deep-swept and remain unproven.

---

## 7. Cap/guard coverage

| Path | Guard observed | Covers spot manipulation? |
|---|---|---|
| Arrakis V1 `mint` | `mintAmount > 0`; `nonReentrant`; `ArrakisVaultV1` blocks only when `restrictedMintToggle == 11111`; verified `GUniPool` implementation has open `mint()` and no toggle getter | **No**: active in-range readings were `0`, `100`, or `1000` (4 of 25 unreadable), never `11111`; no TWAP/price-deviation check |
| Arrakis V1 `burn` | `burnAmount > 0`; `nonReentrant` | Not a guard on the valuation input |
| Gamma V4 `deposit` | `nonReentrant`, `whenNotPaused`; manager requires `msg.sender == whitelistedAddress` (public `UniProxyV2`); `UniProxyV2` enforces `maxSlippage <= 10000`; `ClearingV3` only checks registered position and unpaused | Spot input is still live, but ratio-matched `cross` math neutralizes simple skew; `ClearingV3` has no TWAP check; no positive proof |
| Gamma V4 `withdraw` | `nonReentrant`, `whenNotPaused`, `outMin` | Calls `_zeroBurnAll` and burns pro-rata liquidity; no direct spot mint exploit shown |
| Morpho Blue flash loan | Atomic callback; repayment enforced by PoolManager/Morpho balance check | Not a defense; supplies the attack capital |

---

## 8. Fix direction

1. **Arrakis V1 / G-UNI-style share pricing:** price mint/burn from a manipulation-resistant oracle (TWAP or independent NAV source), or use an internal accounting snapshot updated only by the manager/keeper with a deviation bound. Restrict permissionless minting if the vault cannot obtain a safe price. A maximum mint/burn size per block and a price-deviation circuit breaker reduce the atomic blast radius.
2. **Gamma V4 / concentrated-liquidity vaults:** retain ratio matching and add a TWAP/spot-deviation check in `ClearingV3` or manager `deposit`; ensure idle balances and fee-growth state cannot create a one-sided branch; bound per-transaction share issuance and verify the `slot0` change across deposit.
3. **Operational monitoring:** alert when an open-mint G-UNI vault becomes in-range with high TVL relative to its paired pool liquidity, and when `restrictedMintToggle` is disabled on a vault with material assets.

---

## 9. Handoff status

| Item | Status |
|---|---|
| Arrakis V1 share-pricing vulnerability mechanism | **Confirmed at pinned block `25,817,965` with real Morpho flash loan** |
| Arrakis V1 current live extraction at block `26,731,940` | **Not confirmed; selected material vaults negative in prefunded sweeps before gas** |
| Gamma V4 permissionless deposit + live `slot0` valuation | **Verified surface; ratio-matched deposit and non-zero idle balances; no positive manipulation proof; residual hypothesis unproven** |
| New confirmed live high-confidence finding in this round | **None** |
| Mainnet transactions | None; local fork only |
