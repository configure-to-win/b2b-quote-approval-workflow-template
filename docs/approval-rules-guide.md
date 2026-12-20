[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Approval rules guide

Use **Approval rules** to document the commercial conditions that can trigger additional review or another controlled workflow action.

The worksheet supports up to 100 rule records.

The workbook documents the user’s rule. It does not recommend the threshold.

## Column structure

| Field | Purpose |
| --- | --- |
| Rule ID | Stable identifier used to reference the rule from paths, tests and decision evidence |
| Rule name | Human-readable rule name |
| Rule category | Controlled grouping for the commercial question |
| Scope | Level at which the rule is evaluated |
| Field or measure | Source value or calculated measure evaluated |
| Operator | Comparison used by the rule |
| Threshold / value 1 | First user-defined comparison value |
| Threshold / value 2 | Second value where the operator requires it |
| Unit / currency | Interpretation of the entered value |
| Action if triggered | Workflow outcome when the rule evaluates as triggered |
| Approval path ID | Workflow path used for manual approval or another mapped route |
| Priority | User-defined precedence or evaluation context |
| Change condition / reapproval trigger | Material change that can invalidate or re-open the rule |
| Reapproval if changed? | Whether the documented change can require another approval decision |
| Rule owner | Business owner responsible for the rule |
| Policy version | Version of the applicable commercial policy |
| Effective from | Start of intended applicability |
| Effective to | End of intended applicability where relevant |
| Active? | Whether the rule is intended to apply |
| Notes | Additional context |
| Configuration check | Formula-driven workbook check |

## Rule ID

Use a stable identifier.

Example:

```text
APR-001
APR-002
APR-003
```

The specific prefix is a documentation convention only.

Once a rule is used in implementation evidence or test scenarios, avoid renumbering it merely because the display order changes.

## Rule name

Use a short name that states the commercial question.

Examples:

```text
Floor-price deviation
Non-standard payment terms
Discount outside delegated authority
Margin below configured threshold
```

These are generic examples, not prescribed rules.

## Rule category

Controlled values include:

- Deal value
- Discount
- Margin
- Floor price
- Terms
- Rebate or incentive
- Risk or policy
- Other

Choose the category that best represents the decision.

Do not create a separate category for every threshold or customer-specific value.

## Scope

Controlled values can include:

- Quote
- Quote line
- Customer
- Contract / terms
- Other

### Quote-level scope

Use when one aggregate quote condition is evaluated.

Examples can include:

- total quote value;
- total discount;
- total margin;
- payment terms.

### Quote-line scope

Use when one or more individual quote lines must be evaluated.

Examples can include:

- quoted price below line floor;
- product-specific discount;
- line margin.

If several lines trigger the same quote-level approval requirement, define whether the target system should create:

- one consolidated approval;
- one approval per line;
- another governed behaviour.

The workbook does not impose this aggregation rule.

## Field or measure

State what is evaluated.

Examples:

```text
Quote total
Discount %
Front-end margin %
Quoted unit price
Payment terms days
Expected incentive-adjusted margin
```

Use terminology consistent with the source system and commercial policy.

Where a measure is calculated, document the calculation logic outside the rule record if necessary.

## Operator

Supported values include:

```text
>
>=
<
<=
=
<>
Between
Contains
Is true
Is false
Other
```

Choose the operator that matches the actual policy.

### Boundary behaviour

Be explicit about equality.

For example:

```text
Discount > threshold
```

and:

```text
Discount >= threshold
```

do not mean the same thing.

Test the boundary value.

## Threshold / value 1 and value 2

Enter the organisation’s own value.

Examples can be:

- an amount;
- a percentage;
- a number of days;
- a policy label;
- a Boolean state;
- a floor value sourced from another system.

For `Between`, use both values.

The workbook does not provide:

- recommended discount thresholds;
- recommended margin thresholds;
- standard approval values;
- standard payment-term thresholds.

## Unit / currency

Use this field to preserve interpretation.

Examples:

```text
%
EUR
USD
days
Boolean
policy value
```

If a monetary rule applies across currencies, document the conversion or currency-specific policy in the implementation design.

The workbook does not perform currency conversion.

## Action if triggered

Controlled values include:

- Manual approval
- Automatic stop
- Return for revision
- Warning only

### Manual approval

Use when the rule requires human authority or judgement.

A manual approval should normally have an **Approval path ID**.

### Automatic stop

Use only where policy explicitly supports preventing progress without a manual approval decision.

### Return for revision

Use where the current quote state must change before it can continue.

### Warning only

Use for a condition that remains visible without creating a blocking workflow state.

## Approval path ID

Connect the triggered rule to the intended path.

Example:

```text
PATH-COMMERCIAL
```

Do not use free-text path names inconsistently when a stable Path ID exists.

When several rules can select the same path, reuse the same stable Path ID where the route is genuinely identical.

## Priority

Priority can support rule precedence.

Examples of precedence questions include:

- Does an Automatic stop override a Manual approval?
- Do two manual rules combine into one path?
- Are two independent paths started in parallel?
- Does one high-priority rule replace lower-priority routes?

The workbook records Priority but does not define the organisation’s precedence model.

Document that model in implementation notes and test it.

## Change condition / reapproval trigger

Document the material change that can affect the rule after an earlier decision.

Examples can include:

```text
Quoted price changes
Discount changes
Quantity changes
Cost changes
Payment terms change
Floor-price source changes
Expected incentive changes
Product mix changes
```

Do not write only:

```text
If quote changes
```

when the organisation needs a more precise materiality rule.

## Reapproval if changed?

Controlled values include:

- Yes
- No
- Not determined

### Yes

Use when the documented material change can require another decision.

### No

Use when the rule remains valid despite the documented change condition.

### Not determined

Use during design when policy ownership has not resolved the question.

Do not treat `Not determined` as implementation-ready.

## Rule owner

Record the business owner responsible for:

- policy interpretation;
- threshold approval;
- version changes;
- exception design.

The owner is not necessarily the reviewer for every triggered quote.

## Policy version

Use a stable version reference.

Examples:

```text
PRICING-2026-01
TERMS-2026-02
AUTHORITY-2026-01
```

These are formatting examples only.

Policy versions help explain a change in exception rates after policy changes.

## Effective dates

Use **Effective from** and **Effective to** where time-bound applicability matters.

Avoid silently overwriting historical policy values if prior decisions must remain explainable.

## Active?

Use:

- Yes
- No

Inactive rules can remain documented for history without being treated as current configuration.

## Configuration check

The workbook can flag conditions such as:

- Missing rule ID
- Missing approval path
- Missing policy version
- Missing reapproval condition
- Ready
- Inactive

The checks validate documentation completeness, not policy appropriateness.

## Recommended rule-design procedure

1. Define the quote population.
2. Identify the commercial question.
3. Select the rule scope.
4. Identify the authoritative field or measure.
5. Select the exact operator.
6. Document the user-owned value.
7. Select the triggered action.
8. Connect manual approval to a path.
9. Define precedence when several rules can trigger.
10. Define material changes and reapproval.
11. Assign rule ownership.
12. version the policy.
13. Test trigger and boundary scenarios.

## Rule-testing checklist

For every important rule, test:

- just below the boundary;
- exactly at the boundary;
- just above the boundary;
- missing value where relevant;
- wrong currency or unit where relevant;
- multiple simultaneous exceptions;
- a quote revision after approval;
- an inactive rule;
- a future or expired policy version where the system supports effective dating.

## Common rule-design mistakes

### Embedding authority only in the rule name

A label such as `VP approval` does not explain the commercial condition or policy version.

### Using an ambiguous measure

`Margin` is insufficient when the organisation has several margin definitions.

Document the selected measure.

### Omitting the policy version

A threshold can change while the rule name remains the same.

Preserve version context.

### Treating every change as reapproval

Reapproval should follow materiality and policy, not an undifferentiated edit event.

### Treating no trigger as an approval

When the default path is automatic, distinguish:

- no exception found;
- an explicit approval decision.

This matters for approval-rate and audit interpretation.

## Related documentation

- [Definitions](definitions.md)
- [Methodology](methodology.md)
- [Workflow paths guide](workflow-paths-guide.md)
- [Testing guide](testing-guide.md)
- [Limitations](limitations.md)
