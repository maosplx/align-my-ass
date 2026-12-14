# Unattended execution

A configured workflow should reach the intended outcome without supervision except where the end user chose review or an applicable rule requires it.

## Let the rule do its job

A manager schedules reminders for all overdue invoices. The product agent selects newly overdue invoices, renders the configured template and delivers reminders. Check payment status before sending so paid invoices drop out automatically. A reminder rule alone does not cover charging a late fee.

Use the configured handling for missing addresses. If one address remains ambiguous, hold that reminder and continue independent deliveries. Group unresolved cases for review.

## Preserve continuity

- Keep delegated steps within the original grant. Delegation alone neither expands scope nor requires another approval.
- Follow the chosen background behavior when a view closes. A change of visible account need not interrupt a job that can still operate under its original grant.
- Reconnect after an outage. Before resuming or retrying, recheck the grant and each pending item’s eligibility under the current timing and catch-up rules. Skip expired or superseded work. Stop affected work on revocation.
- Reconcile uncertain deliveries before resubmitting. Distinguish completed, pending and failed items so completed effects aren’t repeated.

Where feasible, make status, Stop and recovery available without requiring the end user to monitor progress. Explain which completed effects remain after Stop.
