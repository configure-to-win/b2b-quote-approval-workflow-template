# B2B Quote Approval Workflow Template — Excel

Define when a B2B quote needs internal review, who should make the decision and what should happen when the quote changes.

Use the online planner to scope your workflow. In Excel, document approval rules, reviewer groups, sequential or parallel routing, reapproval conditions, service levels, escalation and test scenarios.

## Get the tool

- [Download the B2B quote approval workflow template for Excel](https://github.com/configure-to-win/b2b-quote-approval-workflow-template/releases/latest)
- [Preview the Excel workflow template on GitHub](template/b2b-quote-approval-workflow-template.xlsx)
- [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)
- [Read the B2B quote approval workflow design guide](https://configuretowin.com/resources/quote-approval-workflow)
- [Read the workflow design and testing methodology](docs/methodology.md)

## What this workbook documents

The workbook turns quote-approval design into a structured set of rules, responsibilities, workflow paths and test cases.

It helps teams document:

- **Approval rules** — the commercial condition, operator, value or threshold, triggered action, policy version and reapproval behaviour.
- **Approval groups** — the decision scope, responsible role, substitute, SLA, reminder, escalation and business ownership.
- **Workflow paths** — the individual approval steps, sequential or parallel execution, decision outcomes, return-for-revision behaviour and next workflow state.
- **Reapproval** — which quote changes require recalculation, rule re-evaluation or another approval decision.
- **Workflow testing** — expected triggers, routes, groups, decisions and reapproval behaviour compared with the observed implementation result.
- **Implementation governance** — ownership, policy, decision evidence, access, testing and version-control requirements.
- **Decision trace requirements** — the quote state, rule version, reviewer, timing, rationale and superseded decision context that should remain explainable.

The workbook does not execute live approvals or prescribe commercial thresholds. It documents and tests the organisation’s own governed workflow design.

## Workbook contents

| Sheet | Purpose |
| --- | --- |
| **Workflow overview** | Captures workflow context, summarises the configured rules, groups, paths and tests, and highlights configuration gaps before implementation review. |
| **Approval rules** | Documents up to 100 commercial approval rules, including rule category, scope, measure, operator, values, triggered action, approval path, policy version and reapproval behaviour. |
| **Approval groups** | Documents up to 50 approval groups, their decision scope, authority, roles, substitutes, SLA, reminders, escalation and ownership. |
| **Workflow paths** | Maps up to 100 workflow steps across single-level, sequential, parallel or mixed approval paths. |
| **Test scenarios** | Records up to 50 expected-versus-observed workflow scenarios and returns Not tested, Pass or Fail based on the documented comparison. |
| **Implementation checklist** | Provides a practical implementation and governance checklist covering scope, rules, groups, routing, change control, SLA, decision context, auditability and testing. |
| **Definitions** | Provides controlled terminology, implementation methodology, limitations, workbook information, validation lists and official Configure to WIN resources. |
| **Worked example** | Demonstrates a fictional quote with two independent approval questions, parallel routing, revision, reapproval, test scenarios and a decision-log example. |

## How to use the workbook

### Option 1: Design a new quote approval workflow

Use the workbook before automation when you need to translate policy into explicit workflow requirements.

1. Define the quote population and workflow context.
2. Document each approval trigger in **Approval rules**.
3. Define the responsible decision groups in **Approval groups**.
4. Map the required routing in **Workflow paths**.
5. Define reapproval and change-control behaviour.
6. Add representative scenarios in **Test scenarios**.
7. Complete the **Implementation checklist**.
8. Review the configuration summary and gaps in **Workflow overview**.

The purpose is to make the intended decision process explicit before it becomes production logic.

### Option 2: Document an existing approval process

Use the workbook when quote approvals already exist in email, spreadsheets, CRM, CPQ or another workflow system.

For each existing rule and path:

- identify the commercial condition;
- identify the current decision authority;
- document the routing sequence;
- identify parallel decisions;
- record SLA, reminder and escalation expectations;
- document what happens when the quote changes;
- record the evidence that should remain available after the decision.

This can expose unclear ownership, undocumented policy versions and workflow behaviour that depends on informal knowledge.

### Option 3: Support implementation and user-acceptance testing

Use **Test scenarios** to document expected behaviour before executing the same scenario in the target system.

For each scenario, record:

- the quote conditions;
- expected triggered rule IDs;
- expected action;
- expected workflow path;
- expected approval groups;
- expected sequence;
- expected reapproval behaviour;
- observed results from the implementation.

The worksheet compares expected and observed values.

A **Pass** means the observed implementation matches the documented expectation. It does not prove that the underlying commercial policy is appropriate.

## Workflow design sequence

The workbook follows six connected design decisions.

### 1. Define the approval trigger

A trigger identifies the commercial condition that can require additional review or another controlled action.

Examples of rule categories include:

- deal value;
- discount;
- margin;
- floor price;
- non-standard terms;
- rebate or incentive dependence;
- commercial risk or another policy exception.

The workbook does not provide the value or threshold. The user documents the organisation’s own rule.

### 2. Choose the triggered action

A triggered rule can document outcomes such as:

- Manual approval
- Automatic stop
- Return for revision
- Warning only

A normal quote that does not trigger an exception can follow the default outcome defined in **Workflow overview**.

### 3. Assign decision authority

Manual approval should identify the responsible approval group and the decision scope assigned to that group.

The workbook can document:

- primary role;
- authority description;
- primary reviewer or role;
- substitute reviewer or role;
- escalation group;
- business owner.

It does not determine delegated authority for the organisation.

### 4. Structure the approval route

The **Workflow paths** worksheet supports:

- one manual approval step;
- several sequential approval levels;
- independent parallel approval branches;
- mixed or conditional paths;
- automatic checks;
- automatic stops;
- return for revision;
- release steps.

The path documents intended routing. It does not execute it.

### 5. Define change control and reapproval

An approval applies to a defined commercial state.

A material change to price, quantity, cost, discount, product mix, currency, terms, floor-price position, incentive assumptions or another governed input can alter the conditions that supported an earlier decision.

The workbook therefore allows rules and paths to document:

- the change condition;
- whether reapproval is required;
- which rules must be re-evaluated;
- whether a path restarts;
- whether a prior decision becomes superseded.

The organisation remains responsible for deciding which changes are material.

### 6. Test expected behaviour

A workflow design is not complete merely because rules and groups have been documented.

Representative scenarios should confirm:

```text
Quote conditions
→ Expected rule
→ Expected action
→ Expected route
→ Expected groups
→ Expected decision state
→ Expected reapproval behaviour
```

The observed implementation can then be compared with that expectation.

See [Testing guide](docs/testing-guide.md).

## Approval-rule structure

The **Approval rules** worksheet contains the following fields.

| Field group | Fields |
| --- | --- |
| Identification | Rule ID, Rule name, Rule category |
| Evaluation | Scope, Field or measure, Operator, Threshold/value 1, Threshold/value 2, Unit/currency |
| Workflow action | Action if triggered, Approval path ID, Priority |
| Change control | Change condition/reapproval trigger, Reapproval if changed? |
| Governance | Rule owner, Policy version, Effective from, Effective to, Active? |
| Documentation | Notes, Configuration check |

See [Approval rules guide](docs/approval-rules-guide.md).

## Approval-group structure

The **Approval groups** worksheet documents:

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
- Active status
- Notes
- Configuration check

SLA values are user-defined. The workbook does not provide a recommended approval time.

## Workflow-path structure

Each row in **Workflow paths** represents one workflow step.

Important fields include:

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
- SLA override
- On approve
- On reject
- On change requested
- Reapproval behaviour
- Next step
- Active?
- Notes
- Configuration check

See [Workflow paths guide](docs/workflow-paths-guide.md).

## Sequential and parallel routing

### Sequential approval

Use sequential routing when one decision must be completed before the next step can begin.

```text
Trigger
   ↓
Approval group 1
   ↓
Approval group 2
   ↓
Release gate
```

The sequence may reflect dependent decisions or increasing authority.

A longer sequence is not automatically better or worse. The organisation should document why each step is required.

### Parallel approval

Use parallel routing when independent commercial questions can be reviewed at the same time.

```text
                 ┌→ Pricing review ────┐
Trigger ─────────┤                     ├→ Completion gate → Release
                 └→ Terms review ──────┘
```

The workflow design should define:

- branch identifiers;
- whether each branch is required;
- the completion condition;
- how rejection or change requests affect the other branch;
- what happens after a material quote change.

Parallel routing can reduce unnecessary sequencing, but it does not remove the need for clear authority or completion logic.

## Approval SLA, reminders and escalation

The workbook can document operating controls for pending decisions.

### Approval SLA

A user-defined time expectation for completing the decision.

### Reminder

A point at which the responsible reviewer or group should be reminded that a decision remains pending.

### Substitute reviewer

An alternative role or reviewer that can act when the organisation’s authority policy permits it.

### Escalation

A defined response when the pending approval exceeds the selected condition or time.

These controls are documentation fields. The workbook does not send notifications or escalate live approvals.

## Workflow overview checks

The **Workflow overview** summarises configuration and highlights conditions requiring attention.

Examples include:

- manual rules without an approval path;
- manual approval steps without an approval group;
- active groups without a primary role;
- groups without a substitute;
- active paths without an SLA definition;
- active rules without a policy version;
- reapproval rules without a documented change condition;
- scenarios not yet executed;
- failed test scenarios.

Not every review item is a hard error.

For example, an organisation can intentionally operate without a substitute reviewer or step-specific SLA. The workbook highlights such fields so that the choice is explicit.

## Design status

The **Workflow overview** can return one of the following statuses:

- **Not configured**
- **Configuration gaps remain**
- **Ready for scenario testing**
- **Test failures remain**
- **Ready for implementation review**

The status describes workbook completeness according to the configured checks. It is not:

- a maturity score;
- an audit opinion;
- a certification;
- proof that the commercial policy is appropriate;
- proof that implementation is ready for production.

## Worked example

The workbook includes a fictional complex-equipment quote.

The example uses:

| Input | Illustrative condition |
| --- | --- |
| Quote value | €80,000 |
| Discount | 18% |
| Front-end margin | 21% |
| Floor-price status | One quote line below the applicable floor |
| Payment terms | 60 days instead of standard terms |
| Vendor incentive | Expected incentive included in the deal economics |

The example documents two independent questions:

1. a floor-price deviation requiring pricing review;
2. non-standard payment terms requiring finance or commercial review.

The example demonstrates:

- two approval rules;
- two approval groups;
- parallel routing;
- a completion gate;
- a requested quote change;
- recalculation and re-evaluation;
- a new approval state;
- workflow test scenarios;
- a fictional decision log.

The values, groups, paths and decisions are illustrative only. They are not customer data, benchmarks, recommended thresholds or a universal approval policy.

See [Worked example](docs/worked-example.md).

## From approval matrix to configurable quote rules

In the worked example, a quote line below its floor price needs Pricing review, while non-standard payment terms raise a separate approval question. The workbook captures those decisions, the responsible groups and the expected test results.

In Configure to WIN, commercial teams can use their own calculation models and quote data to configure the rules behind internal quote approval:

- **Calculate the commercial outcome.** Build [custom pricing calculations](https://configuretowin.com/custom-cpq-pricing-calculations) for measures such as expected margin or floor-price deviation.
- **See which conditions match.** Use [configurable quote validation rules](https://configuretowin.com/configurable-cpq-quote-validation-rules) to identify affected quote lines and inspect the outcome of each matched rule.
- **Route exceptions for review.** Use [configurable quote approval rules](https://configuretowin.com/configurable-cpq-quote-approval-rules) to define which exceptions require manual review and which approval groups should decide.

## Recommended operating sequence

For consistent workflow design:

1. **Define the quote population.** State which quotes, revisions and commercial states are in scope.
2. **Document rules before routes.** Identify the commercial question before deciding who receives the task.
3. **Assign authority to the decision.** Route based on decision responsibility rather than title alone.
4. **Separate sequential from parallel dependencies.** Do not add sequence where decisions are independent.
5. **Define every exit.** Document approve, reject, return and stop behaviour.
6. **Define material change.** State which changes require recalculation, re-evaluation or reapproval.
7. **Version policy.** Preserve the rule or policy version that supported the decision.
8. **Document pending-control behaviour.** Record SLA, reminders, substitutes and escalation where required.
9. **Test representative scenarios.** Include standard, exception, rejection, revision and reapproval cases.
10. **Preserve decision evidence.** Define the quote version, rule, reviewer, timing and rationale required for traceability.

## Limitations and disclaimer

This workbook is a practical workflow-design, documentation and implementation-testing tool. It does **not** provide:

- live quote approval execution;
- an industry benchmark;
- a recommended approval time;
- a recommended discount or margin threshold;
- delegated-authority policy;
- an approval decision;
- automatic CPQ, CRM or ERP integration;
- proof that a commercial policy is appropriate;
- legal, financial, pricing or commercial advice.

The user remains responsible for the approval policy, thresholds, authority, implementation, source data, testing and interpretation.

See [Limitations](docs/limitations.md).

## License

This repository is licensed under the terms described in [LICENSE.md](LICENSE.md).

When reusing or adapting the workbook or documentation, follow the attribution and modification requirements stated in that file.

## About Configure to WIN

[Configure to WIN](https://configuretowin.com/) provides configurable CPQ for B2B teams with complex pricing calculations and approval requirements.

Explore [configurable CPQ for complex B2B pricing](https://configuretowin.com/custom-cpq-software-for-complex-pricing) to see how your own calculation models can drive quote validation and approval rules.
