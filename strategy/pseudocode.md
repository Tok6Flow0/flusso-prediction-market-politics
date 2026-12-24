# Prediction Market Politics decision loop

This is a trace of [STRATEGY.md](../STRATEGY.md). Apply the run and venue limits before each submission.

```text
reconcile_prior_orders_fills_and_positions()
handle_recovery_and_exits_first()
policy = read_current_policy_and_effective_allocation()
funds = simulated_balances_if_paper_else_getVenueFunds()
if blocked_mode_or_invalid_policy_or_zero_cap(): return exact_reason()

function budget(venues):
    require fresh_complete_funds_and_permissions(venues)
    local = floor_cents(0.90 * net_spendable_once_per_venue(funds, venues))
    A = sum_distinct(local)
    if allocation_assigned: A = min(A, unused_cap_after_exposure_and_orders())
    return A, local

require current_account_limits_and_authorized_route()
reject_stale_or_incomplete_candidates()

for each question in the politics category:
    for each pair across venues with fresh_snapshots(max_age = 5 minutes):
        leads = optional_news_by_title_once(pair, hours=72, limit=5)
        facts = verify_contracts_against_named_sources(pair, deduplicate(leads))
        if unresolved_conflict(facts) or missing_rules(facts): continue
        if different_cutoffs_or_certification_paths(facts): continue
        if not executable_books_after_research(pair, max_age=30 seconds): continue
        A, local = budget(pair.venues)
        for yes, no in both_opposite_orientations(pair):
            if usd_ask(yes) + usd_ask(no) >= 1: continue
            if not exactly_one_full_dollar_in_every_case(facts, yes, no): continue
            if exposed_or_pending(pair.canonical_question): continue
            for q in common_whole_sizes_descending(yes, no):
                cy, cn = worst_costs_at_tick_limits_including_fees(q)
                total = cy + cn + settlement_fees_once(q)
                if cy > local[yes.venue] or cn > local[no.venue]: continue
                if exceeds_manual_leg_cap_or_local_fees(q): continue
                if total > min(0.05 * A, remaining_limits) or total >= q: continue
                keep(pair, q, margin = q - total, limits)
                break

if no candidates: return rejection_reasons()
choose highest_margin_then_earliest_settlement_then_ids()
recheck_and_reserve_both(max_book_age = 30 seconds)
if live and missing_hold_receipt(): release_unused_holds_and_stop()
submit_parallel_limit_buys(yes, no, same_q)
cancel_residuals_and_confirm_late_fills()
if confirmed_yes != confirmed_no:
    reprice_and_attempt_missing_units_once_within_original_budget()
    if still_unmatched: freeze_entries_and_report_exposure()
track_all_fills_through_both_settlement_ledgers()

record_confirmed_quantities_costs_and_remaining_exposure()
```

Use one idempotency key per request, including one for a whole batch. Apply owner caps when set. Exclude a candidate with invalid funds and continue ranking others. On timeout, reconcile before retrying. Cancel unfilled entry quantities by 30 seconds, sooner if conditions fail, and check late fills before releasing funds.
