[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Workbook guide

This guide explains how to use the eight worksheets in the **B2B Quote Approval Workflow Template**.

The workbook is intended for workflow design, documentation and implementation testing. It does not execute live approvals or prescribe commercial policy.

## Choose the appropriate worksheet

| Need | Worksheet | What you enter | What the worksheet returns |
| --- | --- | --- | --- |
| Establish workflow context and review completeness | **Workflow overview** | Workflow name, owner, population, policy/version reference, default outcome, implementation system, effective date and notes | Configuration counts, configuration checks and a design status |
| Document commercial triggers | **Approval rules** | Rule condition, operator, value, action, path, reapproval behaviour and governance context | Rule-level configuration checks |
| Define decision authority | **Approval groups** | Group scope, roles, authority, substitute, SLA, reminder, escalation and owner | Group-level configuration checks |
| Design the approval route | **Workflow paths** | Path, step, group, execution mode, branch, decision behaviour and next state | Path-level configuration checks |
| Validate implementation behaviour | **Test scenarios** | Expected and observed rules, actions, paths, groups, sequence and reapproval | Not tested, Pass or Fail |
| Govern implementation | **Implementation checklist** | Owner, status, evidence and notes for predefined implementation checks | Implementation status by check |
| Apply consistent terminology | **Definitions** | No operational input | Canonical terminology, methodology, limitations, validation lists and workbook information |
| Review a fictional end-to-end example | **Worked example** | No input required | Example rules, groups, parallel routing, revision, reapproval, scenarios and decision log |

## Worksheet 1: Workflow overview

Use **Workflow overview** as the starting point and summary page.

### Workflow context

Document:

- Workflow name
- Workflow owner
- Quote population
- Policy / version reference
- Default outcome when no rule is triggered
- Intended implementation system
- Effective date
- Notes

The quote population should state what the workflow applies to.

Examples of scope decisions include:

- quote types;
- business units;
- regions;
- customer groups;
- currencies;
- quote revisions;
- draft versus released states;
- product or service categories.

Do not assume that every quote in the organisation follows one identical approval policy.

### Default outcome

The workbook supports:

- Proceed automatically
- Manual review
- Stop
- Not yet defined

The selected value describes the intended result when no documented rule provides another outcome.

It is not an approval recommendation.

### Configuration summary

The overview summarises:

- Active approval rules
- Rules requiring manual approval
- Automatic-stop rules
- Approval groups
- Workflow paths
- Manual approval steps
- Parallel branches
- Reapproval rules
- Test scenarios

Use the summary to confirm that the workbook contains the expected amount of configuration before implementation review.

### Configuration checks

The overview can highlight:

- manual rules without a workflow path;
- manual steps without an approval group;
- active groups without a primary role;
- groups without a substitute;
- active paths without an SLA definition;
- active rules without a policy version;
- reapproval rules without a documented change condition;
- scenarios not yet executed;
- failed scenarios.

Not every item has the same severity.

A substitute, SLA or escalation path can be optional under the organisation’s policy. Treat these as explicit review items unless the organisation has defined them as mandatory.

### Design status

Possible results are:

- Not configured
- Configuration gaps remain
- Ready for scenario testing
- Test failures remain
- Ready for implementation review

The status indicates workbook completeness according to its configuration checks. It is not a certification or maturity score.

## Worksheet 2: Approval rules

Use **Approval rules** to document the conditions that can trigger review or another controlled action.

The worksheet provides capacity for up to 100 rules.

### Rule identification

Use:

- Rule ID
- Rule name
- Rule category

Create stable Rule IDs so test scenarios, workflow paths and decision evidence can refer to the same rule.

Avoid renumbering published or implemented rules merely because their display order changes.

### Rule evaluation

Document:

- Scope
- Field or measure
- Operator
- Threshold / value 1
- Threshold / value 2
- Unit / currency

The workbook does not calculate a universal commercial threshold.

The entered value belongs to the user’s policy.

### Triggered action

Supported values include:

- Manual approval
- Automatic stop
- Return for revision
- Warning only

For a manual approval, connect the rule to an Approval path ID.

### Change control

Document:

- Change condition / reapproval trigger
- Reapproval if changed?

Use this area to state which material changes invalidate or require re-evaluation of an earlier decision.

### Governance

Document:

- Rule owner
- Policy version
- Effective from
- Effective to
- Active?
- Notes

Rule version and effective dates help distinguish a genuine performance change from a policy change.

See [Approval rules guide](approval-rules-guide.md).

## Worksheet 3: Approval groups

Use **Approval groups** to document who is responsible for a commercial decision.

The worksheet provides capacity for up to 50 groups.

For each group, document:

- Group ID
- Group name
- Decision scope
- Primary role
- Authority description
- Primary reviewer or role
- Substitute reviewer or role
- Escalation group
- Default SLA hours
- Reminder after hours
- Escalation after hours
- Business owner
- Active?
- Notes

### Role-based design

Where practical, document durable roles or groups rather than relying only on named individuals.

For example:

```text
Pricing review
Finance / commercial terms review
Deal desk
Commercial management
```

These are examples of role types, not prescribed approval groups.

### SLA values

Enter the organisation’s own SLA values where required.

The workbook does not provide an industry-standard approval time.

## Worksheet 4: Workflow paths

Use **Workflow paths** to map the steps executed after a rule selects a route.

The worksheet provides capacity for up to 100 workflow-step rows.

Each row can document:

- Path ID
- Path name
- Path purpose
- Step number
- Step name
- Step type
- Approval group ID
- Execution mode
- Parallel branch ID
- Required?
- Decision options
- SLA override hours
- On approve
- On reject
- On change requested
- Reapproval behaviour
- Next step
- Active?
- Notes

### Step types

Supported step types include:

- Manual approval
- Automatic check
- Automatic stop
- Return for revision
- Release

### Execution modes

Supported execution modes include:

- Sequential
- Parallel
- Not applicable

Use **Parallel branch ID** when independent branches belong to the same parallel decision group.

See [Workflow paths guide](workflow-paths-guide.md).

## Worksheet 5: Test scenarios

Use **Test scenarios** as a workflow and user-acceptance test matrix.

The worksheet provides capacity for up to 50 scenarios.

### Expected behaviour

Document:

- Expected triggered rule IDs
- Expected action
- Expected path ID
- Expected approval groups
- Expected sequence
- Expected reapproval?

### Observed behaviour

After testing the implementation, record:

- Observed triggered rule IDs
- Observed action
- Observed path ID
- Observed approval groups
- Observed sequence
- Observed reapproval?

### Test result

The worksheet can return:

- Not tested
- Pass
- Fail

A passing test means the observed behaviour matches the documented expectation.

It does not validate whether the underlying threshold, authority or commercial policy is correct.

See [Testing guide](testing-guide.md).

## Worksheet 6: Implementation checklist

Use the checklist to track practical implementation readiness.

The predefined checks cover areas including:

- scope;
- revision and supersession policy;
- rule ownership;
- threshold ownership;
- policy versioning;
- rule precedence;
- approval-group ownership;
- substitute authority;
- sequential and parallel routing;
- completion conditions;
- rejection and return behaviour;
- reapproval;
- SLA and escalation;
- decision context;
- decision rationale;
- decision evidence;
- workflow testing;
- access control;
- reporting ownership;
- version history.

Controlled status values include:

- Not started
- In progress
- Blocked
- Ready for validation
- Complete
- Not applicable

Use **Evidence** and **Notes** to preserve implementation context rather than relying on status alone.

## Worksheet 7: Definitions

Use **Definitions** as the canonical terminology and methodology reference.

The worksheet covers:

- core workflow terms;
- rule terms;
- routing terms;
- SLA and escalation terms;
- testing terms;
- implementation methodology;
- workbook limitations;
- official Configure to WIN resources;
- workbook metadata;
- validation lists used by other worksheets.

See [Definitions](definitions.md).

## Worksheet 8: Worked example

The fictional worked example demonstrates:

- two approval triggers;
- two responsible approval groups;
- parallel routing;
- a completion gate;
- a material quote change;
- re-evaluation;
- reapproval;
- expected-versus-observed testing;
- a decision log.

The illustrative commercial inputs are not recommended thresholds or benchmark values.

See [Worked example](worked-example.md).

## Recommended operating sequence

1. Define the quote population.
2. Define the default outcome.
3. Document approval rules.
4. Assign rule ownership and policy versions.
5. Define approval groups.
6. Build workflow paths.
7. Separate sequential from parallel dependencies.
8. Define every approve, reject and return outcome.
9. Document reapproval conditions.
10. Define SLA, reminder and escalation where required.
11. Create representative test scenarios.
12. Execute tests in the target implementation.
13. Resolve failed scenarios.
14. Complete the implementation checklist.
15. Review the Workflow overview before implementation sign-off.

## Related documentation

- [Methodology](methodology.md)
- [Definitions](definitions.md)
- [Approval rules guide](approval-rules-guide.md)
- [Workflow paths guide](workflow-paths-guide.md)
- [Testing guide](testing-guide.md)
- [Worked example](worked-example.md)
- [Limitations](limitations.md)
