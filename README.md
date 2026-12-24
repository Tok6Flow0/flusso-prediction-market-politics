<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Prediction Market Politics. Buy both sides of one political question across Polymarket and Kalshi when the two prices leave a gap.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

# Prediction Market Politics

An election desk calls a race on Tuesday. A recount changes the winner before certification. If you bought YES on the certified win and NO on the original call, both contracts can lose. This strategy looks for that kind of disagreement before it commits funds.

The test is simple to state. Exactly one purchased side must pay a dollar per unit under every permitted outcome. The [research guide](strategy/research.md) shows how to check both sets of rules against public records. Once they match, compare both directions at the quantity the account can fund. A cheap first contract can hide an unprofitable last one.

## Trading rules

| Step | Decision |
| --- | --- |
| **Scope** | Elections, nominations, appointments, legislation and political leadership. Filter by category before comparing markets. |
| **Screen** | Use fresh two-sided books. Compare both YES/NO orientations in USD, then read both settlement rules in full. |
| **Match** | Verify the election, office, candidate, jurisdiction and certification rule. Include cancellation, tie, dispute and timing rules. Exactly one leg must pay under every permitted outcome. |
| **Auto** | Keep 10% of spendable funds free on each selected venue. Sum the remaining amounts and apply any smaller unused allocation to get A. |
| **Size** | Use up to 5% of A for the complete pair. Match whole $1 payout units. Check both fees, local funding and actual depth. |
| **Entry** | Choose the feasible pair with the greatest positive net dollar margin at its limits. Exclude duplicates and recheck both books within 30 seconds. |
| **Orders** | Submit both limit buys together. Each venue fills independently. |
| **Mismatch** | Cancel unfilled orders, reconcile late fills and reprice the missing units once within the original limits. Flag any exposure that remains. |
| **Exit** | Hold matched units to settlement and reconcile both credits, including fees and disputes. |

## Run the procedure

1. Open [Prediction Market Politics in Flusso Community](https://flusso.stream/app/community?repo=Tok6Flow0%2Fflusso-prediction-market-politics) and fork version 2.2.0, or give your agent the full [STRATEGY.md](STRATEGY.md). Existing forks keep their saved versions.
2. Select the account, validate the strategy and choose Auto sizing. Kalshi and Polymarket must both accept buys and cancellations on the selected contracts. A single connected venue cannot complete this pair.
3. Choose the AI runner, cadence and risk limits. Enable the intended mode. In Live, an authorized runner submits qualifying orders. Paper uses simulated balances and fills. Smart Risk can restrict a run to paper or signals.
4. Check the first receipt for the budget, binding constraint, order state and confirmed fills. With both venues funded, the smaller local balance can still determine the number of pairs.

Auto uses the current account’s spendable funds when no strategy allocation is assigned. An explicit zero cap stops new entries. A failed balance or policy read is a blocker. [See the calculations](strategy/arithmetic.md) for a worked example.

## TradingView

Paste [indicator.pine](strategy/indicator.pine) into TradingView’s Pine Editor, save it and add it to the chart. In Settings → Inputs, replace every default Close source with the corresponding synchronized external plot. The source must return `na` for stale or missing observations.

Bind the two opposing marginal buy limits in dollars and combined fees in dollars for the full quantity. Enter the same whole quantity and confirm rule equivalence. Add a second instance for the reverse orientation. With 50 units at 0.58 and 0.38 and $1 in total fees, the plot reads $1.00. At $2 in fees there is no positive alert.

Enable **All external plots are mapped** last. Select the study’s alert condition and use Once Per Bar Close. Recreate alerts after input changes. This Pine v6 indicator calculates a screen from supplied plots. It has no exchange connection and cannot verify orders or settlements. See [TradingView’s source inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/).

## Files

| File | Purpose |
| --- | --- |
| [STRATEGY.md](STRATEGY.md) | Full order, recovery and exit procedure |
| [Research guide](strategy/research.md) | Source checks for election calls, legislation, appointments and disputes |
| [Rules](strategy/rules.md) | Entry and management checks |
| [Calculations](strategy/arithmetic.md) | Sizing formulas and worked examples |
| [Pseudocode](strategy/pseudocode.md) | Decision loop |
| [Flow chart](strategy/flow.md) and [flow.json](flow.json) | Human and machine-readable flows |
| [indicator.pine](strategy/indicator.pine) | Pine v6 study with setup and alert notes |
| [flusso.json](flusso.json) | Community manifest and file paths |

## Risks and evidence

Settlement rules can diverge after a dispute. Parallel buys can fill unevenly, leaving a directional position. On a buy-only route, the unmatched contract may tie up capital until resolution.

This is a **Prompt** listing. The [evidence directory](evidence/) has no verified trading record. All examples are illustrative. Trading can lose capital.

[MIT license](LICENSE)
