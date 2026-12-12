# Check whether HMRC received a pay run

Share the run’s `web_url` and explain the current submission state. In
`credentials_required`, the operator chooses **Enter credentials**. In
`reconciliation_paused`, they choose **Resume receipt check**. Opsd shows
the original Government Gateway user ID. The operator enters its password
directly in the web app. This resumes the lookup of the existing attempt
without sending payroll again.

For `needs_attention`, relay Opserver’s explanation and direct the operator
to **Contact support** on the run. For `polling_paused`, follow the
[polling recovery guidance](polling-recovery.md). Receipt and status checks
do not need a late-reporting warning. The operator can return to the same
page to see progress. With Read permission, use `get_payroll_run_history`
for the outcome of a particular attempt.
