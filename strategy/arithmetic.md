# Prediction Market Politics calculations

Work in USD. A winning unit pays $1. Convert a price expressed in cents by dividing once by 100. A probability of 0.58 is already $0.58 per unit.

```text
pair budget = min(0.05 × A, remaining account limits)
leg cost(q) = q × marginal ask rounded up to tick + maximum leg fee(q)
C(q)        = YES cost(q) + NO cost(q) + any separate settlement fees
margin(q)   = q × $1 − C(q)
```

Use the largest common whole quantity with a positive margin, C within budget and each leg funded locally. Walk both books again when the size changes. The marginal limit bounds the debit even if every unit fills at the worst accepted price.

## Auto sizing

For each selected execution venue start with current spendable funds. Cash already excludes committed money. When the basis is equity, deduct uncovered exposure once. Verify the balance is live, at most 180 seconds old and covers existing reserves. In Paper use the simulated account.

```text
local[i] = floor(100 × 0.90 × net_spendable_USD[i]) / 100
A        = sum(local[i]) over distinct selected venues
A        = min(A, unused_strategy_cap_USD) when a cap exists
```

A percentage cap uses current account equity less commitments against that cap. Apply a manual notional ceiling separately to each leg after sizing. A zero cap stops new entries. Each venue must fund its own debit and fees.

With $195 and $5 spendable, the two local limits are $175.50 and $4.50. A is $180 and the pair budget is $9. A $0.39 YES and $0.56 NO plus $0.01 per leg per unit cost $0.97 together. Nine pairs cost $8.73, but nine NO units cost $5.13 on the smaller venue. Buy seven pairs if depth and minimums permit. The two debits are $2.80 and $3.99, leaving a projected $0.21.

## Worked example

With A = $1,000 and depth for 50 pairs, the budget is $50.00.

| Cash flow | Calculation | USD |
| --- | --- | ---: |
| YES | 50 × $0.58 | $29.00 |
| NO | 50 × $0.38 | $19.00 |
| Total fees | Hypothetical | $1.00 |
| Total debit | Both legs plus fees | $49.00 |
| Projected payout | 50 × $1 | $50.00 |
| Projected margin | $50.00 − $49.00 | $1.00 |

If fees reach $2.00, the spread disappears. Recheck smaller lots. If 50 YES and 42 NO fill, only 42 pairs are matched. Cancel remaining orders, confirm final counts and price the missing eight NO units before any repair.

These examples use hypothetical inputs. See the [order procedure](../STRATEGY.md) and [Kalshi’s contract overview](https://help.kalshi.com/en/articles/13823766-what-are-prediction-markets) and [Polymarket order documentation](https://docs.polymarket.com/trading/place-orders).
