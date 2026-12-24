# Prediction Market Politics order flow

The [machine-readable flow](../flow.json) includes the data sources, account inputs and venue outputs for the [procedure](../STRATEGY.md).

```mermaid
flowchart TD
    n0["Reconcile fills and settlements"]
    n1["Keep politics contracts only"]
    n2{"Complete data within 5 minutes?"}
    n3{"Can either direction cost less than $1?"}
    n4{"Same real-world outcome on both venues?"}
    n5["Match whole payout units"]
    n6{"Positive net margin at both limits?"}
    n7["Submit Polymarket limit buy"]
    n8["Submit opposite Kalshi limit buy"]
    n9{"Equal confirmed fills above zero?"}
    n10["Cancel residuals and recheck fills"]
    n11["Reconcile both settlements"]
    n12["Record orders, fills and remaining exposure"]
    n13["Record the failed check"]
    n0 --> n1
    n1 --> n2
    n2 -->|yes| n3
    n2 -->|fail closed| n13
    n3 -->|yes| n4
    n3 -->|no gap| n13
    n4 -->|equivalent| n5
    n4 -->|definitions conflict| n13
    n5 --> n6
    n6 -->|yes| n7
    n6 -->|yes| n8
    n6 -->|rejected| n13
    n7 --> n9
    n8 --> n9
    n11 --> n12
    n9 -->|yes| n11
    n9 -->|no| n10
    n10 --> n12
```
