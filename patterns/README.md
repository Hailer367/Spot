# Pattern Cards — Spot / DEX-Reserve Manipulation

Eight protocol-agnostic cards. Each card defines the mechanism, code signals, invariant,
valuation equation, audit questions, flash-loan sequence, economics, safe/vulnerable
patterns, and false positives. They are grounded in real source evidence referenced by
`EV-xx`; the evidence-to-protocol mapping lives only in [`../SOURCES.md`](../SOURCES.md).

| ID | Card | Core question | Primary evidence |
|---|---|---|---|
| [S01](S01-amm-reserves-and-quotes.md) | AMM Reserves & Spot Quotes | Does a consumer trust a price/quote read directly from pair reserves or a DEX route? | `EV-02`, `EV-03`, `EV-05`, `EV-07`, `EV-10` (`EV-08` boundary) |
| [S02](S02-reserve-derived-lp-valuation.md) | Reserve-Derived LP Valuation | Is an LP token priced from live reserves and total supply, so reserve/supply changes move collateral or NAV? | `EV-02`, `EV-03`, `EV-05`, `EV-10` |
| [S03](S03-curve-stableswap-valuation.md) | StableSwap / Curve-Style Pool Valuation | Do `balances`, `get_dy`, `calc_withdraw_one_coin`, `get_virtual_price`, or `lp_price` set value? | `EV-01`, `EV-05`, `EV-07`, `EV-10` |
| [S04](S04-concentrated-liquidity-slot0.md) | Concentrated-Liquidity `slot0` & Tick Valuation | Does LP deposit/withdraw or position valuation use immediate `slot0`/tick state? | `EV-09` |
| [S05](S05-share-nav-donation.md) | Share / NAV / Receipt Rate & Donation | Does a vault, receipt, strategy, or rebasing conversion rate read live balances/supply or cached NAV? | `EV-01`, `EV-06`, `EV-07`, `EV-08`, `EV-10` |
| [S06](S06-weighted-index-accounting.md) | Weighted-Index / Internal Pool Accounting | Can recorded balances, weights, minimum balances, or `gulp`-style sync distort pool mint/exit? | `EV-04` |
| [S07](S07-thin-pairs-and-route-quotes.md) | Thin / Attacker-Created Pairs & Route Quotes | Is the quote formed in a shallow, creatable, or hardcoded route that can be pushed or chosen? | `EV-02`, `EV-03`, `EV-05`, `EV-07` |
| [S08](S08-valuation-consumers.md) | Valuation Consumers & Amplification | Which function pays out on the distorted valuation, and what caps/haircuts/liquidity limit extraction? | `EV-01`–`EV-10` |

## How to use these cards

1. Read [`../AGENTS.md`](../AGENTS.md) and complete the consumer-first valuation-surface
   worksheet for every market/asset before deep-diving an adapter.
2. Use the selector below to pick candidate cards; read only the relevant cards first.
3. For each candidate, write the exact consumer equation from code, identify the lowest-level
   manipulable input, and test the invariant against source and live fork state.
4. For every manipulable input, attempt the flash-loan sequence in
   [`../FLASH_LOAN_ATTACK.md`](../FLASH_LOAN_ATTACK.md) and complete the profitability math.
5. Evaluate combinations; do not reject a factor just because it is not profitable alone.

## Fast selector

| What you see in code | Start with | Add when... |
|---|---|---|
| `getReserves`, `getAmountsOut`, `quote`, `balanceOf(pair)`, DEX-derived token price | **S01** | **S07** if shallow/creatable/fixed-route; **S08** for the payout path |
| LP price = `f(reserve0, reserve1, totalSupply)`, `sqrt(k)`, `value0 + value1` | **S02** | **S01/S03** for the underlying leg prices; **S07** for thin pool; **S08** for collateral/reward sink |
| `balances(i)`, `get_dy`, `calc_withdraw_one_coin`, `get_virtual_price`, `lp_price` | **S03** | **S05** if a vault/strategy NAV wraps it; **S08** for mint/redeem/borrow |
| `slot0`, `sqrtPriceX96`, `currentTick`, `getTotalAmounts`, tick-range LP value | **S04** | **S05** for LP share mint/withdraw; **S07** for thin CL pool; **S08** for consumer |
| `totalAssets`, `totalSupply`, `getPricePerFullShare`, `convertToAssets`, `convertToShares`, `balanceOf(vault/pool/receipt)`, permissionless cached-price refresh | **S05** | **S03/S04** for the NAV source; **S08** for collateral/redeem/rebase sink |
| balance/weight records, minimum balance, `gulp`, join/exit pool, `extrapolate*` | **S06** | **S01/S02** for any DEX leg; **S08** for mint/exit consumer |
| permissionless pair creation, hardcoded swap path, low liquidity, no min-liquidity check, keeper-pushed DEX quote | **S07** | **S01/S02/S03/S04/S05** depending on the source; **S08** consumer |
| borrow/liquidation, share mint/redeem, reward/fee mint, join/exit, rebase/swap, rebalance | **S08** | relevant source card(s) for every valuation input |

## Combinations that commonly matter

- **S02 + S08:** reserve-derived LP price used as lending collateral or reward value.
- **S03 + S05 + S08:** StableSwap LP quote feeds strategy NAV, which feeds vault share price,
  which is used as collateral or redeemed.
- **S04 + S08:** `slot0`-valued LP mint/withdraw; repeated deposit/withdraw against skewed
  price; LP shares used as collateral.
- **S05 + S07 + S08:** donation to strategy/receipt plus DEX route quote, cached/rebase price,
  then sell/redeem/borrow at inflated value.
- **S06 + S08:** internal pool value/weight manipulation followed by pool share mint and
  exit.
- **S01/S07 + S08:** spot quote moves collateral price in a lending market, or reward-token
  price in a minter; check liquidation/bad-debt and round-trip sale costs.

## Flash-loan relevance

- **Highest atomic relevance:** S01, S02, S03, S04, S05, S06, S07 as source mechanisms;
  S08 determines whether the distorted value can be monetized in the same transaction.
- **S05** includes donation/NAV shocks: atomic if a donation/cache update can be made and
  recovered/amplified within one transaction or if a lending consumer accepts the inflated
  value; otherwise evaluate staged.
- **Boundary:** long TWAPs, multi-block keeper updates, or cooldowns may block an atomic
  path—document the blocker and try a staged simulation rather than calling the code safe.
- **Reject only with economics:** a manipulable input with no profitable consumer, cost
  greater than extraction, or a guard that covers all payout paths is not a finding.
