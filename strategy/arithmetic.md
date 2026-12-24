# Prediction Market Politics calculations

Work in USD. A winning unit pays $1. Convert a price expressed in cents by dividing once by 100. A probability of 0.58 is already $0.58 per unit.

```text
pair budget = min(0.05 × unused allocation, remaining account limits)
leg cost(q) = q × marginal ask rounded up to tick + maximum leg fee(q)
C(q)        = YES cost(q) + NO cost(q) + any separate settlement fees
margin(q)   = q × $1 − C(q)
```

Use the largest common whole quantity with a positive margin, C within budget and each leg funded locally. Walk both books again when the size changes. The marginal limit bounds the debit even if every unit fills at the worst accepted price.

## Worked example

With $1,000 unused and depth for 50 pairs, the budget is $50.00.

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
