# Contributing to the B2B Quote Approval Workflow Template

Thank you for helping improve the **B2B Quote Approval Workflow Template**.

The repository is intended to remain a vendor-neutral practical resource for documenting and testing B2B quote approval workflows.

Contributions are welcome when they improve:

- workflow terminology;
- workbook usability;
- approval-rule guidance;
- routing guidance;
- reapproval and change-control guidance;
- SLA and escalation guidance;
- workflow testing;
- implementation checks;
- fictional worked examples;
- documentation clarity.

## Before contributing

Please review:

- [README](README.md)
- [Methodology](docs/methodology.md)
- [Definitions](docs/definitions.md)
- [Limitations](docs/limitations.md)

A proposed change should preserve the distinction between:

1. documenting a workflow;
2. testing expected versus observed implementation behaviour;
3. deciding whether the underlying commercial policy is appropriate.

The workbook supports the first two. It does not make the third decision for the user.

## Contribution principles

### Keep the content vendor-neutral

Do not make a workbook field, definition or methodology depend on a specific CPQ, CRM, ERP, workflow or approval product unless the reference is clearly labelled as an optional example.

### Do not introduce universal thresholds

Do not add statements such as:

- a 20% discount always requires approval;
- a particular margin should be accepted;
- an approval should always finish within a fixed number of hours;
- a certain deal value always requires executive review;
- a particular number of approval steps is best practice.

Commercial thresholds, authority and SLA policies are organisation-specific.

### Keep examples fictional

Examples must not contain:

- customer data;
- confidential deal data;
- personally identifiable information;
- vendor-confidential implementation data;
- unsupported benchmark data.

Fictional values must remain clearly labelled as illustrative.

### Preserve decision-state concepts

Changes should preserve the workbook’s distinction between:

- the quote state being evaluated;
- the rule and policy version;
- the triggered action;
- the workflow path;
- the reviewer or approval group;
- the decision;
- a later revision or reapproval state.

Do not collapse these into a single `Approved` flag when the underlying state matters for traceability.

### Distinguish optional review items from hard errors

A missing value is not always a configuration error.

For example:

- a substitute reviewer may be optional;
- an SLA may be deliberately undefined;
- a path may not require a manual group when the step is automatic.

Configuration checks should distinguish:

- missing required mapping;
- review item;
- ready state;
- inactive state.

## Ways to contribute

You can:

- report a workbook defect;
- propose a clearer definition;
- propose an additional fictional test scenario;
- improve an implementation check;
- identify an ambiguous routing field;
- propose a clearer reapproval rule;
- improve documentation;
- correct broken links or formatting;
- suggest a usability improvement to the Excel workbook.

## Reporting a workbook issue

When opening an issue, include:

```text
Workbook version:
Worksheet:
Field or formula:
Expected behaviour:
Observed behaviour:
Steps to reproduce:
Excel version or environment:
Additional context:
```

Do not attach confidential quote or customer data.

## Proposing a workflow-term change

Include:

```text
Current term:
Proposed term:
Proposed definition:
Why the existing definition is unclear:
Affected workbook sheets:
Affected documentation:
Example of intended use:
```

The proposed definition should remain vendor-neutral.

## Proposing a new rule category

The current rule categories are:

- Deal value
- Discount
- Margin
- Floor price
- Terms
- Rebate or incentive
- Risk or policy
- Other

A new category should be added only when it represents a materially different commercial question.

Include:

```text
Proposed category:
Business question:
Example condition:
Why an existing category is insufficient:
Expected workbook impact:
```

Do not add a new category merely to represent a different threshold value.

## Proposing a new test scenario

A useful scenario should test a distinct workflow behaviour.

Examples include:

- no exception;
- one manual approval;
- sequential approval;
- parallel approval;
- automatic stop;
- return for revision;
- rejection;
- material quote change;
- reapproval;
- substitute or escalation behaviour.

Use this structure:

```text
Scenario name:
Scenario purpose:
Quote conditions:
Expected triggered rules:
Expected action:
Expected path:
Expected groups:
Expected sequence:
Expected reapproval:
What the scenario validates:
```

## Pull request requirements

When a contribution changes workbook behaviour, update every affected item.

Depending on the change, this can include:

- `template/b2b-quote-approval-workflow-template.xlsx`
- `README.md`
- relevant files in `docs/`
- `CHANGELOG.md`

Do not update `CITATION.cff` for every content edit unless the repository version or citation metadata changes.

## Documentation style

Follow the established repository style.

- Use concise section headings.
- Explain purpose before field detail.
- Use tables for controlled terms and column guidance.
- Use fenced `text` blocks for simple workflow diagrams.
- Distinguish configuration behaviour from policy interpretation.
- State limitations near claims that could otherwise be interpreted as recommendations.
- Use British English spelling where practical.
- Refer to **Configure to WIN** as the publisher.

## Workbook compatibility

Avoid:

- VBA;
- macros;
- external data connections;
- proprietary add-ins;
- formulas that require a non-standard Excel extension.

Prefer standard spreadsheet functions and explicit validation lists.

If a change uses a newer Excel function, document the compatibility impact.

## Versioning

Changes that affect definitions, workbook structure or formulas should be recorded in `CHANGELOG.md`.

Existing terminology should not be changed casually because users may rely on it in implementation documentation.

Breaking changes to the workbook structure should use an appropriate version increment.

## License

By contributing, you agree that your contribution may be distributed under the repository licence in [LICENSE.md](LICENSE.md).

Do not submit material that you do not have the right to contribute.

## Questions

Open a GitHub issue for questions about workbook behaviour, terminology or contribution scope.

The official online resource is:

https://configuretowin.com/resources/quote-approval-workflow-template
