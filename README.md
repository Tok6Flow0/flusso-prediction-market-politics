<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Prediction Market Politics. Buy both sides of one political question across Polymarket and Kalshi when the two prices leave a gap.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

This repository is the whole strategy: the prompt an AI follows, the rules behind it, the arithmetic, and the decision flow. Nothing is held back inside Flusso. Read it, run it with any agent, or fork it and change it.

| | |
| --- | --- |
| Tier | **Prompt.** A directive, with no trade record attached. [What the tiers mean](https://flusso.stream/how-it-works#community) |
| Market | Prediction markets |
| Reads and trades | Polymarket and Kalshi |
| Decision | AI judgment for contract equivalence, fixed arithmetic for price. |

## The idea

Polymarket and Kalshi often list the same real-world question. Each prices it on its own, so the two prices drift apart. If Yes costs 58 cents on one venue and No costs 38 cents on the other, both can be bought for 96 cents, and exactly one of them pays a dollar.

That only works if the two contracts really are the same question. Two listings can share a headline and still settle on different events. One market pays on the election-night call and the other on inauguration. One needs a plurality and the other a majority. One counts a runoff and the other does not.

So the price is the easy half. The strategy asks an AI to read both sets of settlement rules and decide whether one real-world outcome pays one contract and not the other in every case. Only then does it look at the gap. When it is unsure, it does not trade.

## The rules

| | |
| --- | --- |
| **Scope** | Elections, nominations, appointments, legislative outcomes, and leadership questions. |
| **Matches** | Contracts by meaning, never by title: the office, race, and jurisdiction; the candidate or entity; the threshold that decides the outcome; the authority that settles it; the timing window. |
| **Reconciles** | The settlement rules on both venues before price is considered. If one outcome could pay both contracts or neither, the pair is rejected. |
| **Enters when** | Yes on one venue plus No on the other, plus fees on both, costs less than the $1.00 that one of them must pay. |
| **Sizes** | From the owner's allocation and risk limits, capped by what both order books can fill at the quoted prices. |
| **Exits when** | The contracts settle. The position is built to be held, not traded. |
| **Stands down when** | Settlement definitions conflict or stay ambiguous, only one venue lists the question, a required field is missing, or market data is older than 5 minutes. |

The full directive is in [`STRATEGY.md`](STRATEGY.md). The same rules are written as [pseudocode](strategy/pseudocode.md), as [arithmetic with a worked example](strategy/arithmetic.md), and as a [flow chart](strategy/flow.md).

## Run it

**With any AI agent.** Give your agent the contents of [`STRATEGY.md`](STRATEGY.md) and access to live market data for the venues above. The prompt names every reading it needs and tells the agent to stop when one is missing.

**In Flusso.** Open [Community](https://flusso.stream/community), choose Prediction Market Politics, and fork it into the Strategy Builder. Your copy starts as a draft. It places no orders until you connect a venue and switch it on, and it trades inside the limits you set on your account.

**With your own AI connected to Flusso.** [Connect your agent](https://flusso.stream/mcp/connect) and ask it to run this strategy. It reads the same market data Flusso does and reports every run, including the ones where it does nothing.

## What is in this repository

| File | What it is |
| --- | --- |
| [`STRATEGY.md`](STRATEGY.md) | The prompt. Self-contained, written for an AI agent. |
| [`strategy/rules.md`](strategy/rules.md) | Every rule in one table. |
| [`strategy/pseudocode.md`](strategy/pseudocode.md) | The decision loop, line by line. |
| [`strategy/arithmetic.md`](strategy/arithmetic.md) | The formulas, with a worked example. |
| [`strategy/flow.md`](strategy/flow.md) | The decision as a flow chart. |
| [`flow.json`](flow.json) | The same flow chart as data, drawn by Flusso Community. |
| [`flusso.json`](flusso.json) | The manifest Flusso Community reads to list this repository. |
| [`evidence/`](evidence/) | Trade records. Empty for now. |

## Evidence

This repository is published at the **Prompt** tier. It contains no trade record, and nothing here is a claim about performance.

When a record is published it will appear in [`evidence/`](evidence/) as a CSV with a signed statement from Flusso beside it, so anyone can check that the file has not been edited since it was exported.

## Risks

- **Equivalence is a judgment.** The whole trade rests on two contracts settling on the same fact. An AI reads the rules and can be wrong. If the contracts diverge, both legs can lose.
- **Venues can settle differently in practice.** Even with matching rules, two venues can read the same event differently, dispute it, or settle on different days.
- **Politics changes the question.** A withdrawal, a death, a court ruling, or a delayed certification can resolve two similar contracts in opposite directions.
- **Capital is locked until settlement.** A small margin on a contract that settles months away is a poor use of money, and the position cannot be closed early without giving the margin back.
- **The gap is thin at size.** Order books on event contracts are shallow. The margin at 50 contracts is often gone at 500.

This is not investment advice. Trading can lose all of the money you put into it. You decide whether and how to use this strategy, and you are responsible for the orders your agent places.

## Publish your own

Any public repository with the topic `flusso-strategy` and a `flusso.json` at its root is listed in Flusso Community. [Read the publishing guide](https://flusso.stream/how-it-works#community).

## License

[MIT](LICENSE). Use it, change it, and publish what you build.
