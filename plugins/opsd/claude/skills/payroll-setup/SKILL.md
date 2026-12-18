---
name: payroll-setup
description: Find PAYE schemes, guide scheme setup in the Opsd web app, create or find pay schedules, and read or replace practice HMRC reporting details.
---

Use the Opsd connection selected by the user or established in the conversation.
Lookups require `api:read`. Creating a pay schedule and replacing practice
reporting details require `api:write`. Reporting replacement also requires
practice admin membership.

For business payroll setup, use the selected business. If it is unclear, use
the [business discovery skill](../businesses/SKILL.md) to resolve it, including
practice clients. A known business ID can go directly to the business tools.

- Call `list_paye_schemes` with `business_id` to inspect schemes. Results include
  each scheme's Opsd ID, name, employer type, tax-year settings, rollover
  generation and `web_url`. The result also includes `add_scheme_url` for that
  business, even when the scheme list is empty.
- Call `list_pay_schedules` with the same `business_id` to inspect schedules.
  Each schedule has its own ID, name, frequency and `paye_scheme_id`. To show
  schedules for one scheme, filter the returned records by that scheme's ID.
  The tool lists the whole business; it has no scheme-filter argument.

Use returned IDs to link schedules to schemes. Names may be repeated across
schemes, so a schedule name alone need not identify the intended schedule.
Match the user's requested scheme and schedule within the selected business.
If several candidates fit, show their names and Opsd IDs and ask which to use.
If the user needs to check HMRC references, share each matching scheme's
`web_url` so they can compare them privately. They can choose
**Copy reference for your AI assistant** on the correct scheme to share
the Opsd business and scheme IDs.

Report null tax-year settings as unconfigured; do not fill them from today's
date. Employment Allowance is the recorded choice, not evidence of eligibility
or an accepted HMRC submission. A schedule's frequency does not specify a pay
date. These listings do not establish that payroll is ready to submit.

## Add or change a PAYE scheme

For limited companies and sole traders, the user creates and manages schemes
in the Opsd web app. Never ask for, repeat or send employer PAYE references,
Accounts Office references or Unique Taxpayer References (UTRs) through chat
or tools. The scheme list omits these values, so it cannot establish whether
a company or personal UTR is saved.

1. If the user needs a new scheme, check for an existing match in the selected
   business when Read is available. Share `add_scheme_url` from that business's
   results. Without Read, direct them to **PAYE schemes** and **Add PAYE scheme**.
2. Ask the user to choose the employer type, enter the HMRC references and any
   applicable UTR privately, and record their Employment Allowance decision.
   Saving a scheme records an existing registration in Opsd. It does not
   register the employer or send a claim to HMRC.
3. Once they have saved the scheme, use `list_paye_schemes` again to find its
   ID. With Write alone, ask them to choose **Copy reference for your AI assistant**
   on the scheme page and paste the copied Opsd link into chat. Use the
   business and scheme IDs in the link without opening it. Check that the
   business matches the selected business before creating the schedule.
   Confirm ambiguous matches before continuing.

For an existing scheme, including a UTR received later, share that scheme's
`web_url` or direct the user to the scheme under **PAYE schemes**. The web app
shows which fields can still be edited and whether deletion is available.
A link opens a page. It does not change the scheme.

## Create a pay schedule

When requested, call `create_pay_schedule` with `business_id`, `paye_scheme_id`,
`name` and `frequency`. The scheme must belong to the selected business.
Only `monthly` is supported. Ask before substituting it for another frequency.
A schedule groups employments and leaves pay dates and payroll runs unchanged.
Report the new schedule's ID. If creation fails, keep the saved scheme ID.

Schedule names are not unique: repeating a successful creation call creates
another schedule. After a timeout, connection failure or internal error with an
uncertain outcome, do not automatically retry creation. Use the relevant listing
when Read permission is available to help check what happened; a matching name
alone is not proof of success. Explain unresolved uncertainty and ask before
another attempt. A clear validation rejection can be corrected before retrying.

## Practice reporting details

For a practice's HMRC agent reporting identity, call `get_practice_hmrc_reporting`
with `practice_id`. Resolve a practice name with `list_practices` when needed.
Both practice admins and members can read these details. When starting from a
practice client, use its owning practice ID, not the client's business ID.

The reporting name is separate from the practice's display name. Report the
stored name, address and contact details as returned; null optional fields mean
not recorded. These are current saved reporting details, not Government Gateway
credentials, proof of HMRC acceptance, or a record of what a past submission
contained. Do not request HMRC credentials for these lookups.

To update a practice's reporting details, read the
[reporting replacement guide](references/reporting-replacement.md) before calling
`replace_practice_hmrc_reporting`. It replaces the complete identity; omitted
optional fields are cleared.

A successful empty list means no schemes or schedules were returned for that
business. If a lookup fails or its tool is unavailable, explain which part
could not be checked and keep any partial results labelled. A not-found error
can mean the business or practice is missing or inaccessible. For insufficient
scope, explain whether the operation needs Read or Write and ask the user to
reconnect with the missing permission. For authentication failure, ask them to
reconnect the same Opsd connection.
