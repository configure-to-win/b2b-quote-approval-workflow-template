[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Testing guide

Use **Test scenarios** to validate that the implemented quote approval workflow behaves as documented.

The worksheet supports up to 50 scenarios.

A passing test confirms that the observed workflow behaviour matches the documented expectation. It does not prove that the commercial policy itself is appropriate.

## Why workflow testing matters

A workflow can look correct in a requirements document while producing unexpected behaviour after implementation.

Common causes include:

- incorrect rule operators;
- boundary-value errors;
- wrong precedence;
- missing group mapping;
- sequential steps configured as parallel;
- parallel steps configured as sequential;
- incorrect completion logic;
- missing reapproval after material change;
- earlier approvals remaining valid when they should be superseded;
- rejection returning to the wrong state;
- inactive or future rules being evaluated incorrectly.

Scenario testing makes the expected behaviour explicit before the result is observed.

## Test-scenario structure

| Field group | Fields |
| --- | --- |
| Scenario identification | Scenario ID, Scenario name, Scenario purpose |
| Test input | Quote conditions / input summary |
| Expected behaviour | Expected triggered rule IDs, Expected action, Expected path ID, Expected approval groups, Expected sequence, Expected reapproval? |
| Observed behaviour | Observed triggered rule IDs, Observed action, Observed path ID, Observed approval groups, Observed sequence, Observed reapproval? |
| Test administration | Test owner, Test date, Test result, Notes |

## Scenario ID

Use a stable identifier.

Example:

```text
TEST-001
TEST-002
```

A stable ID helps link defects, implementation notes and later regression tests.

## Scenario name

State the behaviour being tested.

Examples:

```text
No exception
Floor-price exception
Parallel pricing and terms review
Material change after approval
```

These are scenario types, not prescribed policy.

## Scenario purpose

Explain what the test proves about implementation behaviour.

Example:

```text
Confirm that independent floor-price and payment-term exceptions create two parallel required branches.
```

## Quote conditions / input summary

Record enough test data to reproduce the behaviour.

Include only non-sensitive or approved test information.

Useful context can include:

- quote value;
- discount;
- selected margin measure;
- floor-price state;
- payment terms;
- product mix;
- customer category;
- currency;
- quote revision;
- expected incentive condition.

Do not include real confidential quote data in a public workbook.

## Expected triggered rule IDs

List the rules that should evaluate as triggered.

Use the same stable IDs from **Approval rules**.

Example:

```text
APR-001 | APR-002
```

Keep ordering consistent if the workbook uses exact-match comparison.

## Expected action

Controlled values can include:

- Proceed automatically
- Manual approval
- Automatic stop
- Return for revision
- Warning only
- Other

Where several rules trigger different actions, document the expected resolved workflow behaviour and explain precedence in Notes.

## Expected path ID

Reference the intended path.

Example:

```text
PATH-COMMERCIAL
```

If several independent paths are expected, document the agreed representation consistently.

## Expected approval groups

Record the groups that should receive the decision.

Use the same identifiers or names consistently between expected and observed fields.

## Expected sequence

Represent the intended order clearly.

Examples:

```text
Pricing review → Release
```

```text
Pricing review + Terms review in parallel → Completion gate → Release
```

The workbook performs practical exact comparison rather than inferring semantic equivalence.

Use consistent wording.

## Expected reapproval?

Controlled values include:

- Yes
- No
- Not applicable

Use `Yes` when the scenario includes a material change that should require another decision.

## Observed fields

After executing the scenario in the target system, record what actually occurred.

Do not change the Expected fields merely to make the test pass.

If the expected design changes, update the requirement deliberately and record the change.

## Test result

The workbook returns:

### Not tested

Observed information is not yet sufficient for comparison.

### Pass

The relevant observed values match the documented expected values.

### Fail

One or more relevant observed values differ.

A failure can indicate:

- implementation defect;
- incorrect configuration;
- incomplete test observation;
- outdated expected behaviour;
- ambiguous requirement.

Investigate before deciding which side should change.

## Minimum scenario set

A practical implementation should consider at least the following scenario types.

### 1. No-exception scenario

Purpose:

Confirm the expected default outcome when no approval rule triggers.

Check:

- no unexpected approval is created;
- no inactive rule triggers;
- release behaviour is correct.

### 2. Single manual-approval scenario

Purpose:

Confirm one rule selects the intended path and group.

Check:

- correct rule;
- correct action;
- correct path;
- correct group;
- correct decision options.

### 3. Boundary scenario

Purpose:

Confirm exact operator behaviour.

Test values:

```text
just below threshold
exactly at threshold
just above threshold
```

This is especially important for:

```text
>
>=
<
<=
```

### 4. Multiple-rule scenario

Purpose:

Confirm rule precedence and route combination.

Check whether the design expects:

- one dominant rule;
- combined groups;
- parallel paths;
- an automatic stop overriding manual approval;
- another documented behaviour.

### 5. Sequential-routing scenario

Purpose:

Confirm later steps do not start before the required dependency is complete.

### 6. Parallel-routing scenario

Purpose:

Confirm independent branches start as intended and completion waits for the required branches.

### 7. Rejection scenario

Purpose:

Confirm rejection produces the intended state.

Check:

- remaining steps;
- quote status;
- revision permission;
- decision evidence.

### 8. Return-for-revision scenario

Purpose:

Confirm the quote returns to the expected owner/state and can be corrected.

### 9. Material-change scenario

Purpose:

Confirm a changed quote field causes the intended recalculation and rule re-evaluation.

### 10. Reapproval scenario

Purpose:

Confirm an earlier decision is not incorrectly reused for a materially changed quote state.

### 11. Inactive-rule scenario

Purpose:

Confirm inactive or expired policy records do not trigger where the target implementation supports effective dating.

### 12. Substitute or escalation scenario

Purpose:

Where applicable, confirm the expected reviewer or group transition without violating delegated authority.

## Reapproval test sequence

A strong reapproval scenario should contain two states.

### Initial state

```text
Quote revision 1
→ Rule evaluation
→ Approval
→ Approved decision state
```

### Changed state

```text
Material change
→ Quote revision 2
→ Recalculate affected measure
→ Re-evaluate affected rule
→ New approval state
```

Then confirm:

- revision 1 remains in history;
- its decision is not incorrectly applied to revision 2;
- the intended rules were re-evaluated;
- a new decision is created where required;
- the correct quote revision is released.

## Parallel-routing test sequence

For two required branches:

```text
Trigger
   ↓
Branch A starts
Branch B starts
   ↓
Branch A approves
Branch B remains pending
   ↓
Workflow does not release yet
   ↓
Branch B approves
   ↓
Completion gate satisfied
   ↓
Release
```

Also test:

- one branch rejects;
- one branch requests a change;
- quote changes while both branches are pending.

## Exact-match considerations

The worksheet can use exact comparison for practical robustness.

Therefore:

```text
Pricing | Finance
```

can differ from:

```text
Finance | Pricing
```

even if the same groups are present.

Choose one controlled representation and use it consistently.

For complex production UAT, supplement the workbook with system-specific test tooling where necessary.

## Test ownership

Assign a Test owner responsible for:

- executing or coordinating the scenario;
- capturing observed behaviour;
- preserving evidence;
- resolving discrepancies;
- confirming retest.

The test owner is not necessarily the commercial policy owner.

## Evidence

The workbook includes Notes but does not store screenshots or system logs as structured attachments.

For formal UAT, preserve external evidence such as:

- workflow history;
- screenshots;
- exported event data;
- test-system references;
- defect IDs.

Reference that evidence from Notes where needed.

## Regression testing

Re-run relevant scenarios after changes to:

- rule values;
- rule operators;
- policy version;
- path design;
- approval groups;
- sequence;
- parallel completion logic;
- reapproval behaviour;
- notification or escalation logic.

A previously passing workflow can fail after an unrelated configuration change.

## What a passing test does not prove

A Pass does not prove:

- the threshold is commercially appropriate;
- the approval group has valid delegated authority;
- the SLA is realistic;
- the workflow is efficient;
- the workflow satisfies legal requirements;
- the workflow improves margin;
- the workflow reduces cycle time.

Those are separate governance and performance questions.

## Recommended test procedure

1. Freeze the intended workbook version.
2. Confirm active rule and path versions.
3. Define expected behaviour before execution.
4. Use controlled test data.
5. Execute the scenario.
6. Record observed behaviour exactly.
7. Review Pass/Fail.
8. Investigate mismatches.
9. Correct implementation or requirement deliberately.
10. Retest.
11. Preserve evidence.
12. Record the final implementation version.

## Related documentation

- [Methodology](methodology.md)
- [Approval rules guide](approval-rules-guide.md)
- [Workflow paths guide](workflow-paths-guide.md)
- [Definitions](definitions.md)
- [Worked example](worked-example.md)
- [Limitations](limitations.md)
