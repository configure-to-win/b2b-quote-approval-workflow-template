[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Worked example

The workbook contains a fictional example that demonstrates approval rules, approval groups, parallel routing, a quote revision, reapproval, workflow testing and a decision-log structure.

The example is not customer data, benchmark data, commercial advice or a recommended approval policy.

## Quote context

| Input | Illustrative condition |
| --- | --- |
| Quote type | Complex equipment quote |
| Quote value | €80,000 |
| Discount | 18% |
| Front-end margin | 21% |
| Floor-price status | One quote line below the applicable floor |
| Payment terms | 60 days instead of standard terms |
| Vendor incentive | Expected incentive included in the deal economics |

The numeric values describe the fictional quote.

They are not the approval thresholds.

## Commercial questions

The fictional workflow needs to answer two independent questions.

### Pricing question

One quote line is below the applicable floor price.

The question is:

```text
Can the floor-price deviation be accepted for this quote state?
```

### Terms question

The payment terms differ from the fictional standard policy.

The question is:

```text
Can the non-standard payment terms be accepted for this quote state?
```

The example treats the questions as independent so that they can be reviewed in parallel.

This routing choice is illustrative only.

## Example approval rules

### APR-001 — Floor-price deviation

| Field | Illustrative value |
| --- | --- |
| Rule ID | APR-001 |
| Rule name | Floor-price deviation |
| Rule category | Floor price |
| Scope | Quote line |
| Field or measure | Quoted price versus applicable floor |
| Triggered action | Manual approval |
| Approval path ID | PATH-COMMERCIAL |
| Reapproval if changed? | Yes |
| Change condition | Quoted price, quantity, product or applicable floor changes |
| Rule owner | Pricing policy owner |
| Policy version | FP-2026-01 |
| Active? | Yes |

The workbook example does not disclose or prescribe the floor-price value.

### APR-002 — Non-standard payment terms

| Field | Illustrative value |
| --- | --- |
| Rule ID | APR-002 |
| Rule name | Non-standard payment terms |
| Rule category | Terms |
| Scope | Contract / terms |
| Field or measure | Payment terms |
| Triggered action | Manual approval |
| Approval path ID | PATH-COMMERCIAL |
| Reapproval if changed? | Yes |
| Change condition | Payment terms change |
| Rule owner | Commercial terms owner |
| Policy version | TERMS-2026-01 |
| Active? | Yes |

The example assumes that 60-day terms are outside the fictional standard policy.

It does not state that 60 days should require approval in another organisation.

## Example approval groups

### GRP-PRICING

| Field | Illustrative value |
| --- | --- |
| Group name | Pricing review |
| Decision scope | Floor-price and pricing exceptions |
| Primary role | Pricing authority |
| Primary reviewer or role | Pricing reviewer |
| Substitute reviewer or role | Alternate pricing reviewer |
| Business owner | Pricing policy owner |
| Active? | Yes |

### GRP-TERMS

| Field | Illustrative value |
| --- | --- |
| Group name | Finance / commercial terms review |
| Decision scope | Non-standard payment or commercial terms |
| Primary role | Commercial terms authority |
| Primary reviewer or role | Terms reviewer |
| Substitute reviewer or role | Alternate terms reviewer |
| Business owner | Commercial terms owner |
| Active? | Yes |

The roles are fictional.

They are not organisation-design recommendations.

## Example workflow path

The fictional path is:

```text
                 ┌→ Pricing review ────────────┐
Triggered rules ─┤                             ├→ Completion gate → Release
                 └→ Finance / terms review ────┘
```

Both branches are required.

The path demonstrates that two independent decisions do not need to wait for each other merely because they belong to the same quote.

## Step structure

| Step | Step type | Group | Mode | Branch | Required | Illustrative approve behaviour |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | Manual approval | GRP-PRICING | Parallel | BRANCH-PRICING | Yes | Mark pricing branch complete |
| 2 | Manual approval | GRP-TERMS | Parallel | BRANCH-TERMS | Yes | Mark terms branch complete |
| 3 | Automatic check | — | Sequential | — | Yes | Confirm all required branches complete |
| 4 | Release | — | Not applicable | — | Yes | Permit release of the current approved revision |

The workbook documents this structure.

It does not execute the branches.

## Initial approval state

Assume both reviewers approve revision 1.

The resulting state can be represented as:

```text
Quote Q-EXAMPLE
Revision 1

APR-001 → Pricing branch → Approved
APR-002 → Terms branch → Approved

All required branches complete
→ Revision 1 eligible for release
```

The decision applies to revision 1 and the commercial state reviewed.

## Requested pricing change

Before customer release, assume the quoted price changes.

The change affects the condition evaluated by APR-001.

The terms remain unchanged.

The example documents:

```text
Quoted price changes
→ Recalculate affected pricing measures
→ Re-evaluate APR-001
```

The organisation’s fictional change-control rule requires another pricing decision.

## Revision 2

A new quote revision is created.

```text
Quote Q-EXAMPLE
Revision 2
```

The earlier pricing decision remains in history but is no longer sufficient for the new pricing state.

The terms decision can remain valid in this fictional example because the payment terms did not change and the policy allows that decision to carry forward.

This is an illustrative policy choice.

Another organisation could require the complete workflow to restart.

## Reapproval state

The pricing branch is opened again for revision 2.

```text
Revision 2
→ APR-001 re-evaluated
→ Pricing review required
→ New pricing decision
```

After the new pricing decision is complete, the completion gate evaluates the current required decision state.

Only the applicable approved revision should be eligible for release.

## Example test scenarios

### TEST-001 — No exception

**Purpose**

Confirm that a quote satisfying the fictional policy does not create unnecessary manual approval.

**Expected result**

```text
Triggered rules: none
Action: Proceed automatically
Reapproval: Not applicable
```

### TEST-002 — Floor-price deviation only

**Purpose**

Confirm that APR-001 creates the pricing branch without creating an unrelated terms review.

**Expected result**

```text
Triggered rule: APR-001
Action: Manual approval
Path: PATH-COMMERCIAL
Group: GRP-PRICING
```

### TEST-003 — Non-standard terms only

**Purpose**

Confirm that APR-002 creates the terms branch.

**Expected result**

```text
Triggered rule: APR-002
Action: Manual approval
Path: PATH-COMMERCIAL
Group: GRP-TERMS
```

### TEST-004 — Two independent exceptions

**Purpose**

Confirm that APR-001 and APR-002 create both required branches in parallel.

**Expected result**

```text
Triggered rules: APR-001 | APR-002
Action: Manual approval
Path: PATH-COMMERCIAL
Groups: GRP-PRICING | GRP-TERMS
Sequence: Parallel branches → Completion gate → Release
```

### TEST-005 — Material price change after approval

**Purpose**

Confirm that the earlier pricing decision is not reused for the changed quote state.

**Expected result**

```text
Quote revision changes
APR-001 re-evaluates
Pricing reapproval required
Prior pricing decision retained as history
New decision associated with revision 2
```

The Worked example records matching observed results so these fictional scenarios show **Pass**.

## Example decision log

A decision log can preserve fields such as:

| Decision ID | Quote ID | Revision | Rule ID | Rule version | Path | Step | Group | Reviewer role | Decision | Reapproval | Superseded decision |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEC-001 | Q-EXAMPLE | 1 | APR-001 | FP-2026-01 | PATH-COMMERCIAL | Pricing review | GRP-PRICING | Pricing reviewer | Approved | Yes after material pricing change | — |
| DEC-002 | Q-EXAMPLE | 1 | APR-002 | TERMS-2026-01 | PATH-COMMERCIAL | Terms review | GRP-TERMS | Terms reviewer | Approved | No for the illustrated price-only change | — |
| DEC-003 | Q-EXAMPLE | 2 | APR-001 | FP-2026-01 | PATH-COMMERCIAL | Pricing review | GRP-PRICING | Pricing reviewer | Approved | Current decision | DEC-001 |

The workbook example can also include requested and decision timestamps, rationale and the released quote revision.

The values above demonstrate structure only.

## What the example demonstrates

The example shows that:

- commercial rules and workflow paths are separate concepts;
- several independent rules can trigger together;
- independent decisions can be documented as parallel branches;
- a completion gate can wait for all required branches;
- approval belongs to a defined quote state;
- a material change can require re-evaluation;
- a prior decision can be retained as history while becoming superseded;
- reapproval does not necessarily mean restarting every unrelated decision;
- expected-versus-observed scenarios can validate implementation behaviour;
- decision evidence should remain connected to the quote revision and policy version.

## Interpretation boundary

The example does not establish:

- a recommended floor price;
- an acceptable discount;
- a target margin;
- standard payment terms;
- a recommended approval SLA;
- a required organisation structure;
- a universal parallel-routing design;
- a legal or commercial policy;
- an industry benchmark.

For the workbook’s boundaries, see [Limitations](limitations.md).
