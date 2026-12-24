# Prediction Market Politics decision loop

This is a trace of [STRATEGY.md](../STRATEGY.md). Apply the run and venue limits before each submission.

```text
reconcile_prior_orders_fills_and_positions()
handle_recovery_and_exits_first()
A = unused_allocation_after_exposure_and_reservations()
require current_account_limits_and_authorized_route()
reject_stale_or_incomplete_candidates()

for each question in the politics category:
    for each pair across venues with fresh_books(max_age = 5 minutes):
        for yes, no in both_opposite_orientations(pair):
            if usd_ask(yes) + usd_ask(no) >= 1: continue
            if not mutually_exclusive_and_exhaustive(pair.rules): continue
            if exposed_or_pending(pair.canonical_question): continue
            for q in common_whole_sizes_descending(yes, no):
                cy, cn = worst_costs_at_tick_limits_including_fees(q)
                total = cy + cn + settlement_fees_once(q)
                if cy > yes.cash or cn > no.cash: continue
                if total > min(0.05 * A, remaining_limits) or total >= q: continue
                keep(pair, q, margin = q - total, limits)
                break

if no candidates: return rejection_reasons()
choose highest_margin_then_earliest_settlement_then_ids()
recheck_and_reserve_both(max_book_age = 30 seconds)
submit_parallel_limit_buys(yes, no, same_q)
cancel_residuals_and_confirm_late_fills()
if confirmed_yes != confirmed_no:
    reprice_and_attempt_missing_units_once_within_original_budget()
    if still_unmatched: freeze_entries_and_report_exposure()
track_all_fills_through_both_settlement_ledgers()

record_confirmed_quantities_costs_and_remaining_exposure()
```

Every submission uses a stable intent and distinct keys for separate actions. On timeout, reconcile before retrying. Cancel unfilled entry quantities by 30 seconds, sooner if conditions fail, and check late fills before releasing funds.
