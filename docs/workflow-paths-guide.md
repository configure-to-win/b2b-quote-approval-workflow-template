[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Workflow paths guide

Use **Workflow paths** to translate approval requirements into explicit steps and routing.

Each row represents one workflow step.

The worksheet supports up to 100 workflow-step rows.

## Column structure

| Field | Purpose |
| --- | --- |
| Path ID | Stable identifier for the workflow path |
| Path name | Human-readable path name |
| Path purpose | Commercial reason the path exists |
| Step number | Intended sequence within the path |
| Step name | Human-readable step label |
| Step type | Manual approval, automatic check, stop, return or release behaviour |
| Approval group ID | Responsible group for a manual approval step |
| Execution mode | Sequential, Parallel or Not applicable |
| Parallel branch ID | Identifier for an independent branch in parallel routing |
| Required? | Whether the step must complete according to the path design |
| Decision options | Outcomes available at the step |
| SLA override hours | Optional path-step time expectation |
| On approve | Next behaviour after approval |
| On reject | Next behaviour after rejection |
| On change requested | Next behaviour after a requested revision |
| Reapproval behaviour | Behaviour after a material change |
| Next step | Intended next workflow step or state |
| Active? | Whether the row is part of the current design |
| Notes | Additional implementation context |
| Configuration check | Formula-driven workbook check |

## Path ID

Use a stable path identifier.

Examples:

```text
PATH-STANDARD-REVIEW
PATH-COMMERCIAL
PATH-TERMS
```

The names are examples only.

A rule should reference the Path ID rather than relying on an inconsistent free-text path description.

## Path name and purpose

The **Path name** identifies the route.

The **Path purpose** explains why it exists.

Example:

```text
Path name:
Commercial exception review

Path purpose:
Route independent pricing and payment-term exceptions to the responsible groups before release.
```

The purpose is useful when several routes contain similar steps.

## Step number

Use Step number to show intended sequence.

For parallel branches, several steps can belong to the same logical stage while using separate branch identifiers.

Do not assume that numeric order alone is sufficient to describe a parallel completion condition.

## Step type

Controlled values include:

- Manual approval
- Automatic check
- Automatic stop
- Return for revision
- Release

### Manual approval

Requires a responsible Approval group ID.

### Automatic check

Represents a system-controlled evaluation or verification.

The workbook does not execute the check.

### Automatic stop

Represents a controlled blocking outcome.

### Return for revision

Represents a controlled transition back to quote modification.

### Release

Represents the point at which the required workflow conditions allow the approved quote state to proceed to customer-facing output.

## Approval group ID

For a Manual approval step, reference the group defined in **Approval groups**.

Do not duplicate the entire group definition in the path.

This separates:

- workflow structure;
- decision ownership.

A change to the responsible group can then be governed independently of the path design.

## Execution mode

Controlled values include:

- Sequential
- Parallel
- Not applicable

### Sequential

Use when the current step depends on completion of a prior step.

### Parallel

Use when the current step belongs to an independent branch that can execute concurrently with another branch.

### Not applicable

Use for steps where sequential/parallel behaviour is not meaningful, such as a standalone automatic stop.

## Parallel branch ID

Assign a stable identifier to each branch.

Example:

```text
BRANCH-PRICING
BRANCH-TERMS
```

A branch ID should make it possible to identify:

- which steps belong together;
- which branches are independent;
- what must complete before the workflow can continue.

## Required?

Use:

- Yes
- No

A required branch must satisfy the configured completion condition before the path can complete.

An optional step should have a clearly documented reason.

Do not use optional approval steps as an informal substitute for unclear authority rules.

## Decision options

Document the outcomes available at a step.

Examples can include:

```text
Approve | Reject | Change requested
```

or:

```text
Pass | Stop
```

Use terminology consistent with the target implementation.

## SLA override hours

Use a step-specific value when the path needs a different SLA from the group default.

The workbook does not recommend the number of hours.

Document whether the target system measures:

- calendar hours;
- business hours;
- business days;
- another controlled service calendar.

## On approve

Document what happens after an approval.

Examples:

- continue to next sequential step;
- mark branch complete;
- evaluate completion gate;
- release.

## On reject

Document the rejection state explicitly.

Possible organisational behaviours include:

- stop the path;
- return to sales;
- close the quote;
- allow a new revision.

The workbook does not impose one behaviour.

## On change requested

Document:

- who owns the change;
- where the quote returns;
- whether the current step remains pending;
- whether a new revision is created;
- which rules are re-evaluated afterward.

Avoid treating a requested change as an approval.

## Reapproval behaviour

Controlled examples include:

- No reapproval
- Re-evaluate affected rules
- Restart this path
- Restart complete approval workflow
- Return to specified step
- Organisation-specific

Select the behaviour that reflects policy.

A material change does not automatically require the complete workflow to restart if only one decision is affected.

## Next step

Document the next intended workflow state.

Where several outcomes have different next states, use the outcome columns as the primary source of behaviour and use **Next step** for the normal forward route.

## Configuration check

The workbook can identify:

- missing Path ID;
- missing Step number;
- manual approval without a group;
- parallel step without a branch ID;
- missing approve behaviour where required;
- Ready;
- Inactive.

The check validates documentation completeness.

## Single-level approval

Use a single-level path when one responsible group can make the complete decision.

```text
Trigger
   ↓
Approval group
   ↓
Release
```

Document:

- group;
- available outcomes;
- SLA where required;
- return behaviour;
- reapproval behaviour.

## Sequential multi-level approval

Use sequential routing when a later decision depends on an earlier decision or authority level.

```text
Trigger
   ↓
Approval level 1
   ↓
Approval level 2
   ↓
Release
```

For every level, confirm:

- why the step is required;
- whether the second step receives the first decision context;
- whether rejection stops the remaining path;
- what happens after a requested change.

Do not assume that more approval levels create better control.

## Parallel approval

Use parallel routing when the questions are independent.

```text
                 ┌→ Pricing branch ────┐
Trigger ─────────┤                     ├→ Completion gate → Release
                 └→ Terms branch ──────┘
```

Define:

- branch IDs;
- required branches;
- completion rule;
- rejection behaviour;
- return-for-revision behaviour;
- effect of a quote revision.

### Parallel completion

Possible implementation patterns include:

```text
All required branches approved
```

or another explicitly governed condition.

The workbook does not prescribe the condition.

## Mixed routing

Some workflows combine sequential and parallel behaviour.

Example:

```text
Trigger
   ↓
Initial commercial review
   ↓
   ├→ Pricing branch ─────┐
   └→ Terms branch ───────┤
                          ↓
                   Final authority
                          ↓
                        Release
```

Use mixed routing only when the dependencies are clear.

Complexity should reflect the business decision, not the desire to reproduce an existing email chain.

## Automatic stop

An automatic stop can occur before or inside a path.

Document:

- condition;
- stop state;
- whether revision is permitted;
- whether the stop can be overridden;
- if override exists, the authority and evidence required.

Do not create an undocumented manual override outside the workflow design.

## Return for revision

A return state should answer:

1. Who owns the revision?
2. Which quote fields can change?
3. Is a new revision created?
4. Which rules are re-evaluated?
5. Which prior decisions remain valid?
6. Which prior decisions become superseded?
7. Where does the workflow resume?

## Release gate

The release gate should refer to the current quote revision.

Before release, confirm that:

- required paths are complete;
- required branches are complete;
- unresolved change requests do not remain;
- the applicable decision state belongs to the released revision.

## Recommended path-design procedure

1. Identify the triggered commercial question.
2. Decide whether a path is required.
3. Identify the responsible group.
4. Determine sequential dependencies.
5. Identify independent parallel decisions.
6. Define required and optional branches.
7. Define decision options.
8. Define approve behaviour.
9. Define reject behaviour.
10. Define return-for-revision behaviour.
11. Define reapproval behaviour.
12. Define the release condition.
13. Add SLA and escalation context where required.
14. Test representative scenarios.

## Common workflow-path mistakes

### Routing by title instead of decision scope

A job title alone does not explain why that role has authority over the commercial question.

### Making every approval sequential

Independent decisions can create unnecessary waiting when forced into sequence.

### Missing branch completion logic

Parallel routing requires an explicit rule for when the workflow may continue.

### Preserving approval after any quote change

An earlier decision may no longer apply when the underlying commercial state changes.

### Restarting everything after every change

The opposite problem also creates unnecessary work.

Re-evaluate the affected rules according to materiality and policy.

### Recording only the final status

Preserve the rule, path, reviewer and revision context needed to explain the decision.

## Related documentation

- [Methodology](methodology.md)
- [Approval rules guide](approval-rules-guide.md)
- [Definitions](definitions.md)
- [Testing guide](testing-guide.md)
- [Worked example](worked-example.md)
- [Limitations](limitations.md)
