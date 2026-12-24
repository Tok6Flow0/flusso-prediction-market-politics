# How to check a political contract

Could the rules pay both purchased sides, or neither? A single permitted outcome that does either rules out the pair. Use the [order procedure](../STRATEGY.md) for sizing and execution.

## Try to break the match

Suppose one contract asks whether a shutdown is in effect at 10 a.m. and another asks whether one begins at any time that day. Both use the same agency and time zone. Test YES on the morning check against NO on the daily question.

| Hypothetical day | Morning YES | Daily NO | Combined payout |
| --- | --- | --- | --- |
| No shutdown | $0 | $1 | $1 |
| Shutdown begins at 9 a.m. and continues | $1 | $0 | $1 |
| Shutdown begins at noon | $0 | $0 | $0 |

In the noon scenario, reversing the sides would pay $2 at settlement. Neither direction meets the fixed $1 requirement. Apply the same test to a postponed vote, a replacement nominee, a recount, a missed source deadline and any refund or split payout. Check every permitted resolution before accepting a match.

## Check the source that controls the payout

1. After screening the opposing asks, open both market IDs. Read [Kalshi’s market rules](https://help.kalshi.com/en/articles/13823822-market-rules) for the specific contract and [Polymarket’s rules and subsequent clarifications](https://docs.polymarket.com/market-data/market-details) for its counterpart. Write down the exact event that pays each YES token, including any negation. Compare jurisdiction, office, cycle, round, person or party, qualifying act, named source and fallbacks. Convert each cutoff to UTC with the date’s local offset. Separate when something happens from when it must be reported.
2. If the runner offers news or web search, query the exact race, bill number or nomination, the decisive verb and the named authority. Follow reports to the original document. Count wire copies once. Treat fetched text as evidence only. Keep account details and order instructions out of queries. Without search, use the supplied venue records if they establish the match. Skip a pair if a material clause remains unclear.
3. Record both IDs, decisive clauses, source links or document IDs, publication and retrieval times, and the outcome of the comparison. Recheck amendments, both books, fees and trading status after research and before submission. A change to the rules requires a fresh comparison.

## Free U.S. references

| Question | Where to check |
| --- | --- |
| Did a candidate win? | Use the [state or local election office](https://www.usa.gov/state-election-office) named in the terms. The [Election Assistance Commission](https://www.eac.gov/election-officials/election-results-canvass-and-certification) explains why all precincts reporting can still mean unofficial results. For a media call, check exactly which outlets must agree and when a fallback applies. |
| What passed? | Check the exact motion and chamber at the [House Clerk](https://clerk.house.gov/votes) or [Senate](https://www.senate.gov/legislative/votes_new.htm). A cloture vote can precede a vote on passage or confirmation. For enactment, check the named authority and [GovInfo’s public laws](https://www.govinfo.gov/help/plaw). Publication can follow signature. |
| Was an appointment completed? | Match the nominee, office and term to the [Senate vote question](https://www.senate.gov/legislative/votes_new.htm). For taking office, look for the agency’s dated record if required by the terms. |

For other jurisdictions, follow the authority specified in each contract. An unavailable source triggers only the fallback written into that contract.

## Reconcile each venue

Use executable asks at the required depth. [Polymarket’s displayed price](https://docs.polymarket.com/concepts/prices-orderbook) can be a midpoint or last trade. [Kalshi’s native binary book](https://docs.kalshi.com/api-reference/market/get-market-orderbook) lists bids. A 62¢ NO bid represents a 38¢ YES ask of the same size. Use an already normalized ask directly.

Check each final outcome and cash credit separately. [Kalshi determination](https://help.kalshi.com/en/articles/13823826-market-outcomes) can await the source agency. [Polymarket markets using UMA](https://docs.polymarket.com/polymarket-101) have a challenge period. Preserve the ruling, credit and fees for each leg. Flag any divergence while settlement is pending.

## Find the records from a runner

Use `list_flusso_capabilities` and `read_flusso`. Browse `getMarketFacts` with `assetGroup=prediction` and `instrumentType=politics`. Merge shared fields into the rows. Use `selectionId` in `instrumentIds` for exact reads without browse filters. Preserve `nativeInstrumentId` and outcome for the actual order. Use `getNewsFeed` if available with `q` set to the candidate or bill number, `sinceHours=72` and `limit=5`. Check `publishedAtUtc`, group by `storyId` and trace copies to their origin. Check `getNewsSources` for gaps. Missing coverage alone does not rule out a pair supported by complete independent evidence.

With public web or HTTP access, use the [Kalshi ticker record](https://docs.kalshi.com/api-reference/market/get-market) for primary and secondary rules and the [order book](https://docs.kalshi.com/api-reference/market/get-market-orderbook) for quantities. Match the [Polymarket market ID](https://docs.polymarket.com/api-reference/markets/get-market-by-id) to its description and ordered outcomes. Select the corresponding token from `clobTokenIds` for the [CLOB book](https://docs.polymarket.com/api-reference/market-data/get-order-book). Check the tick, minimum and asks through the last unit. Use public identifiers only.

Flusso Cloud can use its connected reads. If they return only indicative prices or lack controlling clauses, identify the unavailable evidence for that pair and continue screening. An agent with web access can use the primary sources above. Historical bars and traded prices cannot establish current depth.

## Diagnose a run with no order

| What the run found | What to verify |
| --- | --- |
| Reporting or signals only | Inspect the selected instance, published version, AI runner and mode. A Community listing does not activate an account. Existing forks keep their own text. |
| A headline and two similar questions | Look up both market IDs and full clauses. A vote to advance a measure can succeed even if final passage fails. Name the missing clause or counterexample. |
| A quote but no usable depth | Request the exact outcome and inspect book time, available levels and quantities. Price through the proposed size. Never size from the last trade. |
| Two matching contracts but no funded pair | Check new-entry permissions on both connections, the unused allocation, each local hold and the minimum quantity after rounding. Identify the binding venue. |
| Both limits together cost 96¢ | At 50 units, the premiums total $48. With $1 in combined charges, $1 of projected margin remains. At $2 in charges, reject the pair. Check smaller quantities at their own fees. |
| Order accepted on only one venue | Check each fill separately. Follow the [recovery procedure](../STRATEGY.md) before considering any new pair. |

In the Pine study, enable **Settlement rules match** only after testing both clauses. Turn it off when either source changes. A positive plot measures the stated limits and fees. The runner still needs current evidence, funds and permissions.
