# Prediction Market Politics: the arithmetic

## One of them must pay

If the two contracts are equivalent, exactly one of Yes and No is true at settlement. Owning Yes on one venue and No on the other pays $1.00 per contract pair, whatever happens.

```
cost   = ask_yes(venue 1) + ask_no(venue 2)        dollars per $1.00 of payout
fees   = fee(venue 1) + fee(venue 2)
margin = 1.00 − cost − fees
open only if margin > 0
```

## Put both venues in the same units

```
Kalshi      quotes cents         62    →  $0.62
Polymarket  quotes probability   0.62  →  $0.62
```

## Price at your size, not at the top of the book

```
fill_price(size) = total paid walking the asks to fill `size` contracts ÷ size
```

A gap that exists for the first 50 contracts can be gone by the 500th. The margin is computed at the size you will trade.

## Return on the capital tied up

The position ties up `cost + fees` until settlement.

```
return      = margin ÷ (cost + fees)
annualised  = return × 365 ÷ days_to_settlement
```

## Worked example

These numbers illustrate the arithmetic. They are not a record of any trade.

| | Venue 1 | Venue 2 |
| --- | --- | --- |
| Side bought | Yes | No |
| Fill price at 400 contracts | $0.58 | $0.38 |
| Fees per contract | $0.01 | $0.01 |

```
cost   = 0.58 + 0.38 = 0.96
fees   = 0.01 + 0.01 = 0.02
margin = 1.00 − 0.96 − 0.02 = 0.02 per contract pair
```

On 400 contract pairs the position costs $392.00 and pays $400.00 at settlement, a margin of $8.00, or 2.04%. Settling in 30 days, that annualises to 24.83%. The same $8.00 settling in 300 days annualises to 2.48%, and the capital is locked the whole time.

The arithmetic is exact. The risk is entirely in the word "equivalent".
