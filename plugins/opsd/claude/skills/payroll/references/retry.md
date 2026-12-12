# Retry a payroll submission

When the latest submission is rejected or confirmed not sent, share the same
pay run’s `web_url`. **Try again** is available on the pay run, subject to
Opserver’s filing and retry checks. Show the rejection or non-transmission
message and explain any wait reported by Opserver.

A retry uses the frozen figures and late-reporting reason. When
`payday_has_passed` is true, mention the payment date and any saved reason.
If a reason or the figures need changing, follow the [reopening guidance](reopening.md)
so the operator can review the amended filing.

The operator enters Government Gateway credentials directly in Opsd. A retry
after rejection gets a new transaction ID. After confirmed non-transmission,
the original sender ID retains the transaction ID and another authorised sender
gets a new one. Check the run and its history after an uncertain response.
Never suggest sending payroll again while HMRC receipt is uncertain.
