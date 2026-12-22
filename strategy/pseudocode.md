# Prediction Market Politics: pseudocode

The decision loop from [`STRATEGY.md`](../STRATEGY.md), written so it can be traced line by line. It describes the logic. It is not an executable program.

```
every scan:
    left  = polymarket contracts in the politics category
    right = kalshi contracts in the politics category

    for (a, b) in candidate_pairs(left, right):          # matched by meaning, not by title
        if data_age(a) > 5 minutes or data_age(b) > 5 minutes: continue
        if missing(a) or missing(b): continue

        verdict = ai_review(a.rules, b.rules)             # reads both settlement texts in full
        if verdict != EQUIVALENT: continue                # ambiguous counts as not equivalent
        if already_holding(same question): continue

        for (yes_venue, no_venue) in [(a, b), (b, a)]:
            size      = min(owner_limit(), depth(yes_venue.yes), depth(no_venue.no))
            yes_price = fill_price(yes_venue.yes_asks, size)      # dollars per $1.00 payout
            no_price  = fill_price(no_venue.no_asks,  size)
            fees      = fee(yes_venue, size) + fee(no_venue, size)

            cost = yes_price + no_price + fees
            if cost >= 1.00: continue

            place_together(buy YES on yes_venue at size,
                           buy NO  on no_venue  at size)          # both or neither
            hold_to_settlement()
            return

    report("no qualifying pair", examined, reasons)
```
