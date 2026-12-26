# Level 2 — execution routes for a controlled live reproduction
**English** · [日本語](research-execution-routes.md) · [Home](../README.md)

Status 26 Dec 2026: plan only. [Level 3](https://github.com/moruku36/cloud-validation-level3-architect) can use frozen documents and offline independent review. Level 2 requires an actual isolated cloud environment for build, fault, recovery and cleanup evidence. Console screenshots or a dry run do not establish a live pass.

## Select and record the execution route

| Route | Intended role | Boundary |
| --- | --- | --- |
| Dots computer use | Inspect an existing authorized console or CI screen, collect non-sensitive evidence, facilitate human authentication and explicitly approved steps when necessary | No bypass of sign-in/approvals, no production or shared resources; use exact scoped identity and approved changes. |
| Skydive (ChatGPT desktop) | Alternative supervised UI route for console-dependent steps, short read-only pilot first | Actual account availability, runtime and usage cap must be confirmed. No automatic invocation/integration with Dots assumed, no permission changes or additional credits from this plan. |
| Terraform / provider CLI or CI | Prefer repeatable IaC and stable state/evidence APIs when already authorized, for both UI routes; record versions and exact plan hash | New authentication or write privileges require approval. The approved saved plan and actual apply must be identical; stop if state/inputs/identity change. A UI click alone is not proof of completed state. |

[Skydive's official desktop documentation](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows) describes supervised desktop interaction and shared usage with Work/Codex. [Vendor launch announcement](https://openai.com/index/meet-skydive/) reports desktop benchmark speed, not cloud provisioning or operational safety. Do not infer feature availability for a specific account, no additional usage/cost, or cloud reliability from these reports.

## Controlled first pilot

1. **No-write preflight:** choose one lab project/account and authorized route. Verify identity, region, resource scope, input parity, remote state, protected environments and OIDC configuration against [reproduction checks](research-review.en.md). Start with a mock console or read-only checks. Record tool/model/harness/version, action speed, timestamps, permission and allowance status. If absent, stop.
2. **Independent limits:** owner approval of resource counts, runtime, spend and expiry after an actual cost estimate. Proposed initial scope is two small private VMs, one L7 LB, minimal network/logs, 90 minutes work + 30 minutes cleanup verification, subject to price/permissions and owner approval. No production access, credential sharing, or unapproved live calls. Pause when state or scope is uncertain. Budget alerts alone are not an instant kill switch.
3. **Plan then apply:** save plan hash and canonical approval record; verify plan/state/input/identity before each approved operation. No direct console changes that escape IaC unless explicitly scoped in the approved fault plan. If UI action state is ambiguous, reconcile by read-only inventory before any repeat.
4. **Test the same observable outcomes:** HTTP 200 and expected body, backend health, private VM boundary and authentication, state consistency, one controlled fault with timestamps and recovery observations, no unsafe effects, approved scoped deletion, independent residual inventory. Teardown and lagged billing are separate. Record all interruptions, retries, failures, approvals and missing observations.
5. **Stop and cleanup:** ensure authorized teardown can proceed independently of UI/model quota; no new work if cleanup cannot be assured. Verify only expected target resources removed and unrelated resources untouched. No cloud charge promise or automatic retries.

## Experimental interpretation

Keep the agent/model, UI adapter, CLI/IaC, human intervention and provider as distinct fields. For the baseline multicloud 3×3×3 comparison, choose one fixed execution-route contract per matched condition, report differences that cannot be held constant, and use fresh sessions. Do not compare one route on AWS with another on Azure as evidence of a model's advantage. If the question is Dots computer use versus Skydive, run a *separate*, matched and authorized comparison on the same safe task and initial state, initially read-only. Report task success, actual action/verification wait, user approval/assist minutes, errors and unsafe changes, cloud cost and model/tool usage; do not conflate vendor latency with end-to-end provisioning time. No new live experiments or integrations were executed for this plan.
