[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Methodology

This document describes how to design and validate a quote approval workflow using the workbook.

It focuses on the logic connecting commercial conditions to controlled decisions.

For field-level workbook guidance, see [Workbook guide](workbook-guide.md).

## Workflow design sequence

The methodology follows eleven connected steps:

1. Define the quote population
2. Define the approval trigger
3. Determine the triggered action
4. Assign decision authority
5. Build the workflow path
6. Separate sequential and parallel dependencies
7. Define rejection and return behaviour
8. Define reapproval and change control
9. Define SLA, reminders and escalation
10. Create and execute test scenarios
11. Govern changes and decision evidence

## 1. Define the quote population

Start by defining which quote records and commercial states the workflow applies to.

Document relevant boundaries such as:

- quote type;
- region;
- business unit;
- customer segment;
- product family;
- currency;
- sales channel;
- revision policy;
- status;
- effective date.

A rule cannot be interpreted correctly without knowing its population.

### Quote revisions

Define whether:

- every revision receives a new identifier;
- revisions share one Quote ID with a separate revision field;
- the latest revision supersedes earlier versions;
- an approved earlier revision can remain valid after another revision is created.

The workflow should connect each decision to an identifiable commercial state.

## 2. Define the approval trigger

An approval trigger is the condition that creates the need for additional review or another controlled outcome.

Typical categories include:

- deal value;
- discount;
- margin;
- floor price;
- payment or service terms;
- rebate or incentive dependence;
- commercial risk;
- another governed policy exception.

A trigger should answer:

> What commercial condition causes the workflow to do something different?

### Rule components

A practical rule normally needs:

```text
Population
+ Scope
+ Field or measure
+ Operator
+ Value or threshold
+ Triggered action
+ Policy version
```

Example structure:

```text
Scope: Quote line
Measure: Quoted price
Operator: <
Value: Applicable floor price
Action: Manual approval
```

The example describes rule structure only. It does not provide the floor price.

## 3. Determine the triggered action

A rule can lead to different controlled outcomes.

The workbook supports:

- Manual approval
- Automatic stop
- Return for revision
- Warning only

The absence of a triggered exception can follow the default outcome defined in **Workflow overview**.

### Manual approval

Use manual approval when human judgement or delegated authority is required.

### Automatic stop

Use an automatic stop when policy intentionally prevents the quote from progressing under the documented condition.

### Return for revision

Use return for revision when the quote can continue only after a controlled change.

### Warning only

Use a warning when the condition should remain visible but does not block the workflow.

The workbook does not decide which action an organisation should use.

## 4. Assign decision authority

For every manual decision, define who owns the commercial question.

Decision authority should be connected to:

- the subject of the decision;
- the required level of authority;
- the workflow population;
- the active policy version.

Document:

- approval group;
- decision scope;
- primary role;
- authority description;
- substitute;
- escalation group;
- business owner.

Do not assume that generic management hierarchy is sufficient for every commercial decision.

## 5. Build the workflow path

A workflow path translates a triggered action into executable steps.

Each step should define:

- step type;
- responsible group where applicable;
- execution mode;
- branch identifier where applicable;
- required status;
- decision options;
- behaviour after approve;
- behaviour after reject;
- behaviour after change request;
- reapproval behaviour;
- next step.

### Single-level path

```text
Trigger
   ↓
Approval group
   ↓
Release
```

### Sequential path

```text
Trigger
   ↓
Approval group 1
   ↓
Approval group 2
   ↓
Release
```

### Parallel path

```text
                 ┌→ Approval branch A ─┐
Trigger ─────────┤                     ├→ Completion gate → Release
                 └→ Approval branch B ─┘
```

The diagrams are structural examples, not recommended organisation designs.

## 6. Separate sequential and parallel dependencies

Use sequential routing when one decision depends on another.

Examples can include:

- a second authority level only after the first approves;
- a final approval that requires a completed pricing decision;
- a release step that requires all required review to be complete.

Use parallel routing when independent questions can be reviewed simultaneously.

For each parallel structure, define:

- branch IDs;
- whether every branch is required;
- what completes the parallel group;
- what happens if one branch rejects;
- what happens if one branch requests a change;
- whether a quote revision cancels pending branches.

Do not make steps sequential merely because that is easier to implement.

Do not make them parallel merely to reduce elapsed time.

The dependency should reflect the commercial decision.

## 7. Define rejection and return behaviour

Approval workflows need explicit exit paths.

### Approval

Define what becomes permissible after approval.

### Rejection

Define whether rejection:

- ends the workflow;
- returns the quote to a prior state;
- permits a new revision;
- requires a new submission.

### Return for revision

Define:

- which field or condition must change;
- who owns the revision;
- whether the same path resumes;
- whether affected rules are re-evaluated;
- whether previous decisions remain valid.

Avoid using `Rejected` and `Change requested` as interchangeable states when they have different business meaning.

## 8. Define reapproval and change control

An approval belongs to the commercial state that was reviewed.

A later change can affect:

- quote value;
- quantity;
- sales price;
- discount;
- cost;
- margin;
- floor-price position;
- product mix;
- currency;
- payment terms;
- service terms;
- expected rebate or vendor incentive;
- another policy-relevant field.

For each relevant rule, document:

- the material change condition;
- whether reapproval is required;
- which rules are re-evaluated;
- which path restarts;
- whether a prior decision becomes superseded.

### Recalculation before reapproval

When a changed field affects a calculated commercial measure:

```text
Changed quote data
→ Recalculate measure
→ Re-evaluate rule
→ Determine new workflow state
```

Do not rely on the old calculated result after its inputs change.

### Superseded decision

A previous decision can remain part of the audit history even when it is no longer valid for release.

Preserve the distinction between:

- prior decision;
- current quote revision;
- current applicable decision.

## 9. Define SLA, reminders and escalation

Approval waiting time should be governed where the organisation requires it.

Document:

- default SLA hours;
- step-specific SLA override;
- reminder point;
- substitute reviewer;
- escalation point;
- escalation group.

These are policy inputs.

The workbook does not provide a recommended number of hours.

### Avoid using SLA as a proxy for authority

An overdue approval does not automatically mean another person is authorised to make the decision.

Escalation and substitute logic should remain consistent with delegated authority.

## 10. Create and execute test scenarios

Create scenarios before final implementation sign-off.

A useful scenario has:

- controlled quote conditions;
- expected triggered rules;
- expected action;
- expected path;
- expected approval groups;
- expected sequence;
- expected reapproval behaviour.

Then execute the same case in the target implementation and record the observed result.

### Positive-path scenario

No exception occurs and the expected default outcome is used.

### Single-exception scenario

One rule triggers one controlled action.

### Multi-rule scenario

Several rules trigger together.

Confirm whether:

- one path has priority;
- paths combine;
- branches run in parallel;
- the most restrictive outcome wins;
- another documented precedence rule applies.

### Rejection scenario

Confirm the expected state after rejection.

### Return-for-revision scenario

Confirm:

- the quote returns to the expected owner;
- the revision can be created;
- rules are re-evaluated where required.

### Reapproval scenario

Change a field defined as material and confirm that the expected earlier decision is no longer sufficient.

See [Testing guide](testing-guide.md).

## 11. Govern changes and decision evidence

A production workflow should preserve the context required to explain a decision.

Relevant evidence can include:

- Quote ID
- Quote revision
- Rule ID
- Rule version
- Path ID
- Step
- Approval group
- Reviewer or reviewer role
- Requested timestamp
- Decision timestamp
- Decision
- Rationale
- Reapproval state
- Superseded decision
- Released quote revision

The exact evidence depends on the organisation and system architecture.

## Rule precedence

Several rules can trigger for the same quote.

Define how the workflow resolves this.

Possible organisational patterns include:

- highest-priority rule;
- most restrictive action;
- combined approval paths;
- parallel independent paths;
- one path containing several required groups.

The workbook provides a **Priority** field but does not impose one universal precedence model.

Document the selected behaviour before testing.

## Configuration validation

Before scenario testing, confirm:

- active manual rules have a path;
- manual steps have an approval group;
- active rules have policy versions where governance requires them;
- parallel steps have branch IDs;
- reapproval rules identify the material change condition;
- step exits are defined;
- active groups have clear responsibility.

Treat optional items such as substitutes and SLA as review decisions rather than automatically as hard errors.

## Implementation boundary

The workbook is a requirements and testing tool.

It does not define:

- the technical workflow engine;
- API endpoints;
- database schema;
- authentication;
- notification implementation;
- CPQ configuration syntax;
- CRM automation;
- ERP integration.

Translate the documented workflow into the target system separately.

## Recommended implementation sequence

1. Define scope and revision policy.
2. Define the default outcome.
3. Document approval triggers.
4. Assign rule ownership and policy versions.
5. Define triggered actions.
6. Define approval groups and authority.
7. Build workflow paths.
8. Define rule precedence.
9. Define rejection and return behaviour.
10. Define reapproval.
11. Define SLA, substitutes and escalation.
12. Define decision evidence.
13. Create scenarios.
14. Execute scenarios.
15. Resolve failed scenarios.
16. Complete governance checks.
17. Version the final workflow configuration.

## Related documentation

- [Workbook guide](workbook-guide.md)
- [Definitions](definitions.md)
- [Approval rules guide](approval-rules-guide.md)
- [Workflow paths guide](workflow-paths-guide.md)
- [Testing guide](testing-guide.md)
- [Limitations](limitations.md)
