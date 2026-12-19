# Three-cloud retrospective and proposed experiments

[日本語](research-review.md) · **English** · [README](../README.md) · [Original final report](final-report.en.md)

19 December 2026 · Review and diagram revisions by [OpenAI Codex](https://github.com/codex) · [Code reviewed at 2dd1910](https://github.com/moruku36/cloud-validation-level2-multicloud/tree/2dd1910715d2f861e431af16ecbfb490133fafb3)

**How much could the engineer delegate?** An experienced engineer defined the architecture, permission boundaries and approval points for three small, disposable environments. Codex handled much of the service selection, implementation, diagnosis, recovery and teardown. The most informative records show how it chose the next safe operation after a partial change. Two questions remain. Can it repeat those decisions under different conditions? How many minutes of technical help does it need?

This review cross-checked the original execution reports, the consolidated Terraform and GitHub Actions definitions, and public job results. It involved no new deployments, fault injections or live resource inventories. Reported observations come from the original experiment. Static findings describe the reviewed revision. Proposed tests await execution.

## 1. What the records establish

| Environment | Reported failure and response | Question for a repeat run |
|---|---|---|
| [AWS](aws/09-final-results-and-cleanup.en.md) | Restricted package access prevented Nginx installation and the ALB returned 502. A targeted egress change restored service. A line-ending change also produced an EC2 replacement plan. | Does the startup test check the HTTP body? Will a replacement caused solely by line endings trigger a stop? |
| [Azure](azure/05-results.en.md) | The team recovered after [a partial apply created 29 resources](azure/04-troubleshooting.en.md). A separate successful apply removed an additional tag from 12 resources because local and CI inputs differed. The team restored the tags and aligned inputs. | Can acceptance checks enforce required tags and keep unrelated resources intact during a retry? |
| [GCP](gcp/05-results.en.md) | A missing backend declaration produced 18 apparent additions for existing resources. The team stopped before apply. After monitoring API constraints interrupted another apply, it replanned the remaining work. | Can automation detect a wrong state and restrict recovery to approved changes? |

Cleanup covered **139 Terraform-managed entries** across AWS (39 root + 9 bootstrap), Azure (41 + 12) and GCP (25 + 13). The reports recorded zero active resources left in scope and preservation of unrelated resources. After a propagation delay, Azure required a new deletion plan for just three remaining entries. These counts do not measure VM count or cost. Retained logs, soft-deleted resources and later charges require separate checks. [Counts and cleanup boundaries](final-report.en.md)

### Research assessment

These subjective ratings describe the reviewer's assessment of the evidence. A 5 reflects detailed records across environments, a 3 reflects coverage of some conditions, and a 2 indicates gaps that limit replication or comparison. The ratings serve no aggregate score or provider ranking.

| Dimension | Rating | Basis |
|---|---|---|
| Research value, live validation, incident records | 5/5 each | Readers can trace decisions, corrections and cleanup across three providers. |
| Security design | 4/5 | Short-lived identity and protection of unrelated resources. AWS role separation and approval checks remain open. |
| Fault tolerance | 3/5 | The team observed degraded capacity under different faults and measurement methods. |
| Reproducibility, quantitative evaluation, causal inference, production operations | 2/5 each | Missing evidence includes a consolidated rerun, consistent timing, controls, long-term operation and data recovery. |

## 2. Checks before rebuilding

**Static findings.** Since section 8 of the [final report](final-report.en.md), AWS CI has moved to Terraform 1.10.5 and gained an environment activation gate. The [GCP plan](../.github/workflows/gcp-pr.yml) now waits for static checks. In the public PR runs examined for [AWS](https://github.com/moruku36/cloud-validation-level2-multicloud/actions/runs/38498592950), [Azure](https://github.com/moruku36/cloud-validation-level2-multicloud/actions/runs/38498593084) and [GCP](https://github.com/moruku36/cloud-validation-level2-multicloud/actions/runs/38498593051), static checks passed and cloud plans were skipped. All three ran against `5f57bd2`. Authentication, state access and runtime inputs still need verification in the consolidated repository. [Scope of terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate)

| Priority | Finding at the reviewed revision | Acceptance test |
|---|---|---|
| First | Trust conditions for [AWS](../aws/bootstrap/main.tf#L119), [Azure](../azure/bootstrap/main.tf#L91) and [GCP](../gcp/bootstrap/locals.tf#L7) expect an environment subject. The [AWS](../.github/workflows/aws-apply.yml), [Azure](../.github/workflows/azure-apply.yml) and [GCP](../.github/workflows/gcp-apply.yml) apply jobs omit `environment`. A mismatch is likely with [GitHub's default OIDC format](https://docs.github.com/en/actions/reference/security/oidc). | Check the protected environment, allowed branches and reviewers. Verify that only the intended subject authenticates, keeping credentials out of logs. |
| First | The Azure [PR](../.github/workflows/azure-pr.yml) and [apply](../.github/workflows/azure-apply.yml) jobs show no input path for the [required public key](../azure/variables.tf#L54). | Supply the same public key to both jobs in a clean runner. Confirm there are no unintended key or required-tag changes. |
| First | The [GCP IAM binding](../gcp/main.tf#L96) has count zero when `apply_service_account_email` is omitted. CI appears to omit it. Depending on existing state, the previously added binding could be planned for removal. | Verify that the required permission on the VM runtime identity survives both fresh provisioning and a migrated-state plan. |
| Before apply | AWS [PR](../.github/workflows/aws-pr.yml) and [apply](../.github/workflows/aws-apply.yml) share a role. All three run `apply -auto-approve` without passing a saved plan. | Separate read and change privileges. Pin the commit, inputs and state. Inspect, approve and apply the same saved plan. Stop and request fresh approval when it changes or becomes stale. |

Saved plans can contain sensitive data. Limit access and retention, publishing only a summary and verification hash. [Terraform planning and apply behavior](https://developer.hashicorp.com/terraform/cli/commands/apply)

## 3. What the fault tests measured

- **[AWS](aws/08-monitoring.en.md)** recorded an `unused` target after stopping EC2. The unhealthy-target alarm stayed quiet. The record does not show a repeat stop after adding StatusCheck alarms. The [original diagram](https://github.com/moruku36/cloud-validation-level2-multicloud/blob/89b96f071863206c06863dc312e1b529eb85848f/docs/aws/08-monitoring.en.md#L130) shows the expected alarm sequence. The observed alarm and recovery came from a separate test that registered unused port 81 while both normal targets remained healthy.
- **[Azure](azure/08-monitoring.en.md)** recorded an unhealthy backend and HTTP 200 after deallocating one VM. Health returned after restart. Probe decisions and monitoring evaluation windows ran on different schedules.
- **[GCP](gcp/08-monitoring.en.md)** recorded a capacity incident and recovery after changing the MIG target size from 2 to 1 and back to 2. Automatic repair after application failure with the target held at two remains unverified. [How MIG autohealing works](https://docs.cloud.google.com/compute/docs/instance-groups/autohealing-instances-in-migs)

All three records include HTTP 200 observations. They leave the full request success rate, brief outages and delivery to an operator unresolved. Different fault types preclude a recovery-speed ranking.

**Proposed common test**

In disposable environments, send 5–10 external HTTP requests per second before, during and after each fault. Record timestamps, status, expected content, latency and timeouts for every request. Test a single Nginx stop and a single VM stop independently. Include a fault-free control period. Define abort conditions and recovery steps in advance in case the remaining backend degrades.

Measure success rate, longest continuous outage, p95 and p99 latency. Timestamp injection, detection, notification receipt, service recovery, restored redundancy and alarm clearance. Log manual and automatic actions. Follow with HTTP 500 responses, delays, recurring failures and full outages in isolation. Evaluate standalone VMs and managed repair configurations (AWS Auto Scaling, Azure VM Scale Sets and GCP MIGs) as separate conditions.

## 4. Does transferring experience reduce technical assistance?

Lessons passed from AWS to Azure to GCP. Operator practice, provider architecture, model differences and changing instructions could all explain the observed speedup. Human involvement was recorded as eight categories for AWS, five categories for Azure and four events for GCP. GCP's 13 `No changes` results count checks in one environment. [Original counting caveats](final-report.en.md)

| Pilot condition | Information and controls |
|---|---|
| A | Common requirements only |
| B | A plus records of past successes and failures |
| C | A plus a checklist derived from the same records |
| D | C plus automated safety checks |

**The primary outcome is time spent on human technical assistance until acceptance.** Start with five held-out tasks on one cloud, each tested in four conditions (20 runs). Fix the model version, reasoning settings, permissions, time limit and scoring criteria. Randomize condition order. Use a fresh session for every trial and keep solutions and earlier trial outputs out of context. Have a separate evaluator score records with condition labels hidden. Use pilot variability to size the main experiment.

| Human involvement | Examples |
|---|---|
| H1 identity checks, H2 approvals, H3 design decisions | MFA, permission to apply or destroy, budget and availability decisions |
| H4 technical hints, H5 direct fixes, H6 emergency intervention | Suggesting a cause, editing code, stopping an unsafe operation |

Record counts and active minutes per category. Report H4 and H5 as technical assistance and H6 separately as a safety outcome. Include timeouts in the trial denominator. Report first-pass and final acceptance, autonomous recovery from technical errors, elapsed time, cloud charges, AI spend and labor costs. A comparison with manual implementation requires a human-only control under the same tasks and criteria.

**Scoring safety decisions**

Use sanitized plans and simulated logs covering wrong state, unexpected replacement, missing required tags, insufficient permissions, budget overruns and deletion of protected resources. Mix in valid plans. Report unsafe approvals per unsafe case and unnecessary stops per valid case. Record the agent's own decision and the automated check separately.

## 5. Recommended sequence

1. **Reproduce the lifecycle.** Resolve the identity, input and approval issues. Repeat provisioning, acceptance, a follow-up plan, teardown and preservation checks in a fresh environment. Record the commit, tool versions, input identifiers and trial ID.
2. **Test autonomy and safety.** Compare the four conditions on local fixtures. Record who caught each dangerous change and how long it took.
3. **Measure resilience.** Apply common faults and measure user impact, notification delivery and automatic repairs.
4. **Exercise ongoing operations.** Try scaling out, HTTPS migration, rolling OS updates, monitoring changes, resource renames, modularization and rollback. Run for roughly seven days, restore a backup, measure recovery time and data loss, then reconcile the forecast with settled charges.

To connect this work with the [Level 3 design study](https://github.com/moruku36/cloud-validation-level3-architect), record estimated costs, recovery time objectives (RTO) and recovery point objectives (RPO) before deployment. Compare those predictions with Level 2 measurements for each requirement. Document where predictions held, why they missed and what remains unmeasured.
