# Submit a pay run

Share the run’s `web_url` from `get_payroll_run`, `list_payroll_runs` or
`create_payroll_run`. Use the URL returned by the connected server so the
operator opens the correct business and environment. If the URL is already
known, share it directly. With Read permission, you can look up the run.
If the business ID, run ID and web app origin are already known for this
environment, the page path is `/?business_id=<business-id>#payroll-runs/<run-id>`.
An operator can also open **Payroll runs** for the business and choose the payday.

When helping with a draft or reopened run, use its current `payment_date`,
`payday_has_passed` and `late_reporting_reason` when available. If the payday
has passed, mention it. If a reason is saved, tell the operator which one.
If it is blank, explain that they can supply a reason if one applies. Never
choose a reason based solely on the date. When the operator chooses a code,
save it with `set_payroll_run_late_reporting_reason`, Write permission and
the reviewed run version. Send an explicit null to clear it. A conflict
requires reviewing the current run before editing it again.

The link opens the current run. The operator can see the saved reason, review
each payment and choose **Submit to HMRC**. Surface any payroll warnings when
discussing preview figures. Government Gateway credentials belong only in the
Opsd confirmation dialog. Never request them in chat, pass them to tools or
enter them using browser automation.

Opserver checks the operator’s access, filing eligibility, run version and
the IRmark for the filing they reviewed. A changed filing needs a fresh
review. If the outcome is uncertain, check the same run and its submission
history before taking any further action. HMRC acceptance appears on the
pay run. See [retry guidance](retry.md) after a rejection or confirmed
non-transmission, or [receipt-check guidance](reconciliation.md) for an
unresolved attempt.
