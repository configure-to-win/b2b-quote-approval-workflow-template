[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Limitations

The B2B Quote Approval Workflow Template is a practical workflow-design, documentation and implementation-testing tool.

The following boundaries should be considered before using the workbook as part of a production approval implementation.

## The workbook does not execute approvals

The workbook does not:

- route live quotes;
- create approval tasks;
- send approval emails;
- send reminders;
- perform escalation;
- enforce a release gate;
- update CPQ, CRM or ERP records;
- make approval decisions.

It documents intended behaviour.

Execution must be configured separately in the target system.

## No industry benchmark or target

The workbook does not provide:

- an industry-standard approval time;
- a recommended approval SLA;
- a target first-pass approval rate;
- a recommended number of approval steps;
- a recommended auto-approval rate;
- a target discount;
- a target margin;
- a recommended floor price;
- a universal approval threshold.

Appropriate policy depends on the organisation’s products, customers, risk, authority, quote complexity and commercial model.

## No delegated-authority policy

The workbook can document:

- approval groups;
- decision scope;
- roles;
- substitutes;
- escalation.

It does not determine who is legally or organisationally authorised to approve a commercial decision.

Delegated authority must be established by the organisation.

## Rules remain user-defined policy

A formula or validation check can confirm that a rule record is complete.

It cannot confirm that:

- the threshold is appropriate;
- the operator is commercially correct;
- the selected margin measure is appropriate;
- the rule complies with internal policy;
- the rule is legally sufficient.

The user owns the policy.

## Configuration checks are not an audit

The **Workflow overview** and row-level configuration checks can identify missing mappings or review items.

They are not:

- an audit opinion;
- a certification;
- a control attestation;
- proof of production readiness;
- proof of policy compliance.

A `Ready` result means the documented workbook fields satisfy the workbook’s configured completeness logic.

## Design status is not a maturity score

The workbook can show:

- Not configured
- Configuration gaps remain
- Ready for scenario testing
- Test failures remain
- Ready for implementation review

These statuses describe documentation and test readiness.

They do not compare the organisation with peers.

## A passing test does not validate policy quality

A test scenario can return **Pass** when observed behaviour matches expected behaviour.

That does not prove that:

- the expected workflow is efficient;
- the threshold is appropriate;
- the reviewer has valid authority;
- the SLA is realistic;
- the outcome is commercially desirable;
- the workflow meets legal requirements.

Testing validates implementation against the documented expectation.

## Exact-match testing has limits

The workbook is designed for practical spreadsheet comparison.

Complex workflow behaviour can require:

- system event logs;
- API responses;
- workflow history;
- automated test tooling;
- data reconciliation;
- more detailed assertions.

Exact text comparison can treat differently ordered but semantically equivalent values as different.

Use a controlled representation.

## No automatic source-data validation

The workbook does not connect to source systems.

It cannot automatically verify:

- quote values;
- customer data;
- cost values;
- margin calculations;
- floor prices;
- discount values;
- policy versions;
- reviewer identities.

The user remains responsible for accurate inputs.

## No currency conversion

The workbook can document currency context for rules and examples.

It does not perform currency conversion.

When one rule covers several currencies, define:

- currency-specific values;
- an external conversion process;
- another governed approach.

Do not assume that one monetary threshold has the same meaning across currencies.

## No calculation engine for commercial measures

The template can reference measures such as:

- margin;
- discount;
- deal value;
- incentive-adjusted profitability.

It does not define every upstream pricing calculation.

The authoritative calculation must be documented and implemented in the appropriate commercial system.

## Reapproval requires organisational materiality rules

The workbook supports:

- change conditions;
- reapproval indicators;
- path restart behaviour.

It does not decide which quote changes are material.

A minor administrative edit and a major pricing change should not automatically be treated identically unless policy requires it.

## Reapproval may not require complete restart

The workbook allows different reapproval behaviours.

It does not assume that every material change requires:

- every approval to restart;
- every reviewer to decide again;
- every completed branch to be discarded.

Define which rules and decisions are affected.

## Earlier approvals require revision context

An approval associated only with a Quote ID can be ambiguous after revisions.

The workbook encourages revision-level decision context, but it cannot enforce how the target system identifies revisions.

The implementation must ensure that the released quote is associated with the applicable decision state.

## Sequential and parallel routing require explicit implementation logic

The workbook can document:

- Sequential
- Parallel
- Parallel branch IDs
- Required steps

It does not execute branch synchronisation.

The target system must implement:

- branch activation;
- completion conditions;
- rejection behaviour;
- change behaviour;
- cancellation;
- timeout handling.

## SLA fields do not guarantee faster approvals

Documenting:

- SLA;
- reminder;
- substitute;
- escalation

does not guarantee a reduction in approval time.

Delays can also result from:

- incomplete decision context;
- unclear ownership;
- unavailable data;
- inappropriate rule coverage;
- unnecessary approval requirements;
- unresolved commercial questions.

Measure actual approval performance separately.

## The workbook does not send notifications

Reminder and escalation values are requirements fields.

They do not create:

- email;
- Slack messages;
- Teams notifications;
- workflow tasks;
- calendar reminders.

Notification implementation is outside workbook scope.

## Role names are not identity management

The workbook can document a primary role or reviewer role.

It does not manage:

- user accounts;
- authentication;
- permissions;
- absence;
- role membership;
- approval delegation;
- segregation of duties.

Implement these controls in the appropriate system.

## Decision rationale is not legal evidence by itself

The workbook can document the requirement to retain rationale.

Whether a decision record satisfies:

- legal;
- audit;
- regulatory;
- contractual;
- records-management

requirements depends on the organisation and jurisdiction.

Seek appropriate professional advice where required.

## No automatic CPQ, CRM or ERP integration

The workbook does not include:

- API connectors;
- database mappings;
- webhooks;
- workflow configuration;
- integration code.

Use it as a requirements input for technical implementation.

## Worked example boundary

The worked example is fictional.

Its:

- €80,000 quote value;
- 18% discount;
- 21% front-end margin;
- floor-price deviation;
- 60-day payment terms;
- groups;
- paths;
- decisions

are not:

- customer data;
- benchmark data;
- recommended thresholds;
- policy advice;
- standard industry practice.

## Public-repository data boundary

Do not add confidential data to a public copy of the workbook.

Remove or replace:

- customer names;
- quote values;
- employee names;
- private pricing;
- proprietary margins;
- internal authority levels;
- confidential policy thresholds;
- credentials;
- personal data.

Use fictional or approved non-sensitive examples in public repositories.

## User responsibility

The user remains responsible for:

- workflow scope;
- commercial rules;
- threshold selection;
- delegated authority;
- approval groups;
- path design;
- rule precedence;
- reapproval policy;
- SLA and escalation policy;
- source-data accuracy;
- implementation;
- security;
- testing;
- access control;
- decision evidence;
- legal and policy compliance;
- interpretation of results.

For design guidance, see [Methodology](methodology.md). For implementation validation, see [Testing guide](testing-guide.md).
