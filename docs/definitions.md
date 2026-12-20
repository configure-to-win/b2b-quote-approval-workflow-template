[Back to README](../README.md) · [Open the Excel workbook](../template/b2b-quote-approval-workflow-template.xlsx) · [Use the online B2B Quote Approval Workflow Planner](https://configuretowin.com/resources/quote-approval-workflow-template)

# Definitions

Use these definitions consistently across approval rules, approval groups, workflow paths, test scenarios and implementation documentation.

## Core workflow terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Quote approval workflow** | The controlled sequence used to evaluate quote conditions, determine an action, route required decisions and preserve the resulting state before the quote proceeds. | Define the quote population and revision policy before applying the workflow. |
| **Quote population** | The set of quotes and quote states to which the documented workflow applies. | Define quote type, status, region, business unit, revision treatment and other relevant scope. |
| **Default outcome** | The result used when no documented rule produces another action. | Examples in the workbook include Proceed automatically, Manual review, Stop and Not yet defined. |
| **Approval rule** | A controlled statement that evaluates a commercial condition and defines the action to take when the condition is met. | Preserve a stable Rule ID and policy version. |
| **Approval trigger** | The commercial condition that causes a rule to produce its configured action. | The workbook documents the user’s condition; it does not recommend the value. |
| **Triggered action** | The workflow action associated with a triggered rule. | Supported values include Manual approval, Automatic stop, Return for revision and Warning only. |
| **Approval path** | The controlled set of workflow steps used after a rule selects that route. | One path can contain manual, automatic, sequential or parallel steps. |
| **Approval step** | One unit of workflow behaviour within an approval path. | Document its type, owner where applicable, execution mode, exits and next state. |
| **Approval group** | A role or group responsible for a defined decision scope. | Prefer durable decision ownership over an undocumented individual dependency. |
| **Decision authority** | The delegated authority required to make a particular commercial decision. | The workbook documents authority; it does not determine it. |
| **Decision context** | The quote, commercial values, rule outcome and related information needed to make the requested decision. | Define what each reviewer needs before implementation. |
| **Decision rationale** | The recorded reason or explanation associated with an approval, rejection or requested change. | Preserve rationale where governance requires explainability. |
| **Release gate** | A workflow state that prevents release until the required decision conditions have been satisfied. | Define which approvals, checks or states are required before release. |

## Rule terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Rule category** | A grouping used to organise similar commercial rules. | Categories include Deal value, Discount, Margin, Floor price, Terms, Rebate or incentive, Risk or policy and Other. |
| **Scope** | The level at which the rule is evaluated. | Examples include Quote, Quote line, Customer and Contract/terms. |
| **Field or measure** | The source value or calculated commercial measure evaluated by the rule. | Document the authoritative source and calculation separately during implementation. |
| **Operator** | The comparison used by the rule. | Examples include `>`, `>=`, `<`, `<=`, `=`, `<>`, Between, Contains, Is true and Is false. |
| **Threshold / value** | The user-defined value against which the field or measure is evaluated. | The workbook does not provide a recommended threshold. |
| **Priority** | A user-defined value used to support rule-order or precedence decisions. | The workbook does not impose a universal precedence model. |
| **Policy version** | The version of the commercial policy or rule set applicable to the evaluation. | Preserve it with the decision when trend or audit analysis requires it. |
| **Effective from** | The date from which the rule version is intended to apply. | Use together with Active? and, where relevant, Effective to. |
| **Effective to** | The date after which the rule version is no longer intended to apply. | Leave blank when the active version has no planned end date. |

## Routing terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Manual approval** | A workflow action that requires a person or authorised group to make the documented decision. | Connect the rule or step to an approval group. |
| **Automatic check** | A non-manual workflow step that evaluates or confirms a configured condition. | The workbook documents the intended step but does not execute it. |
| **Automatic stop** | A controlled outcome that prevents the quote from proceeding without a manual approval step. | Use only when the organisation’s policy explicitly supports the outcome. |
| **Return for revision** | A workflow state that sends the quote back for a controlled change before it can continue. | Define ownership, re-evaluation and next-step behaviour. |
| **Release** | The workflow step or state that permits the approved quote state to become customer-facing. | Release only the intended quote revision. |
| **Sequential approval** | Approval routing in which one required step begins after a prior dependency is complete. | Use where decision dependency or authority requires order. |
| **Parallel approval** | Approval routing in which independent required decisions can be active at the same time. | Define branch IDs and a completion rule. |
| **Parallel branch** | One independent route within a parallel approval structure. | Use a stable Parallel branch ID. |
| **Required step** | A step that must satisfy its configured outcome before the path can complete. | Define how optional and required branches interact. |
| **Next step** | The workflow state or step reached after the current outcome. | Avoid ambiguous free-text states in final implementation specifications where possible. |

## Decision-outcome terms

| Term | Definition |
| --- | --- |
| **Approve** | A decision allowing the reviewed commercial state to proceed according to the configured path. |
| **Reject** | A decision that the reviewed commercial state is not accepted under the documented workflow. |
| **Change requested** | A decision requiring a modification before the quote can continue. |
| **Warning** | A visible condition that does not by itself block the documented path. |
| **Superseded decision** | A prior decision retained as history but no longer sufficient for the current quote state. |

## Change-control terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Quote revision** | A distinguishable version of a quote after one or more changes. | Define how revisions are identified and linked. |
| **Material change** | A change that can affect an applicable rule, commercial measure, decision or approval validity. | The organisation defines materiality. |
| **Change condition / reapproval trigger** | The documented change that causes re-evaluation or another approval requirement. | Examples can involve price, cost, quantity, terms or another governed field. |
| **Reapproval** | A new approval requirement created because the current quote state is not covered by the earlier decision. | Recalculate affected measures before re-evaluating rules. |
| **Re-evaluate affected rules** | Re-run the rules whose inputs or applicability changed. | Do not automatically restart unrelated approvals unless policy requires it. |
| **Restart path** | Begin a defined workflow path again after the documented change. | Specify whether the same path or complete workflow restarts. |

## SLA and operating terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Approval SLA** | A user-defined time expectation for completing an approval decision. | The workbook does not provide a benchmark duration. |
| **Reminder** | A configured prompt intended to alert the responsible reviewer or group that a decision remains pending. | Document the intended timing. |
| **Substitute reviewer** | An alternative authorised role or reviewer permitted to act when the primary reviewer is unavailable. | Substitution must remain consistent with delegated authority. |
| **Escalation** | A defined response when an approval meets an overdue or other escalation condition. | Document the escalation group and timing where required. |
| **Pending approval** | A required decision that has been requested but not yet resolved. | Preserve request timestamp and current owner in the target implementation where needed. |
| **Approval turnaround time** | Elapsed time between approval submission/request and the required approval decision. | Define calendar versus business-time treatment when measuring performance. |

## Testing terms

| Term | Definition | Guidance |
| --- | --- | --- |
| **Test scenario** | A controlled set of quote conditions used to validate expected workflow behaviour. | Use fictional or approved non-sensitive test data. |
| **Expected result** | The rules, action, path, groups, sequence and reapproval behaviour documented before the implementation test. | Define expected behaviour before recording the observed result. |
| **Observed result** | The workflow behaviour actually produced by the target implementation. | Record exactly what occurred. |
| **Not tested** | The scenario has not yet produced sufficient observed data for comparison. | Do not treat it as Pass. |
| **Pass** | The observed result matches the documented expected result according to the workbook comparison. | Pass validates implementation behaviour, not commercial-policy quality. |
| **Fail** | One or more observed values differ from the documented expectation. | Investigate whether the implementation or the documented expectation requires correction. |
| **User-acceptance testing** | Structured validation that the implemented workflow behaves as expected for representative business scenarios. | Include standard, exception, revision and reapproval cases. |

## Configuration-status terms

| Term | Definition |
| --- | --- |
| **Ready** | The row contains the required workbook mappings for its configured state. |
| **Review item** | A field or design choice is absent or unresolved but may be optional under the organisation’s policy. |
| **Missing mapping** | A required relationship, such as a manual rule without a path, has not been documented. |
| **Inactive** | The configured rule, group or step is not currently intended to apply. |
| **Not configured** | The workbook does not yet contain sufficient workflow configuration. |
| **Configuration gaps remain** | One or more required configuration relationships remain unresolved. |
| **Ready for scenario testing** | The workbook is sufficiently mapped to begin formal scenario testing according to its checks. |
| **Test failures remain** | One or more executed scenarios do not match the documented expectation. |
| **Ready for implementation review** | Required configuration and scenario checks are complete according to the workbook logic. |

These statuses describe workbook completeness. They are not certification or audit results.

## Scope terms

| Term | Definition |
| --- | --- |
| **Commercial policy** | The organisation’s governed rules, thresholds, authority and decision requirements. |
| **Delegated authority** | The authority granted by the organisation to make a specific decision. |
| **Workflow implementation** | The technical configuration used to execute the documented workflow in CPQ, CRM or another system. |
| **Decision trace** | The evidence required to explain which quote state, rule, policy, reviewer and decision applied. |
| **Industry benchmark** | An external comparison value derived from a reference population. This workbook does not provide one. |

## Related documentation

- [Methodology](methodology.md)
- [Approval rules guide](approval-rules-guide.md)
- [Workflow paths guide](workflow-paths-guide.md)
- [Testing guide](testing-guide.md)
- [Worked example](worked-example.md)
- [Limitations](limitations.md)
