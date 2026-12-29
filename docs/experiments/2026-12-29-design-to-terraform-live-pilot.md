# Level 2 follow-up: live validation of model-authored Terraform

## 日本語要約

同じ小規模GCP設計について、既成Terraformあり（A）・設計書のみ（B）でAstra 6.3 Highを各1回起動。生成コードを無修正で審査し、固定実行器で実環境の構築、Pub/Subの送信・受信・ACK、GCSの合成ファイル書込・読込、削除と独立した残存確認を実施した。**両条件初回成功（2/2）、計6リソース作成・削除、残存0（soft delete含む）、各state 0。** ただしモデルが実行ツールを操作したのではなく、コード生成の後に共通実行器を使ったため、Level 2の自律運用全体を実証したものではない。実請求額は未確定。

## Question and protocol

Follow-up to the [offline pair](2026-12-29-design-to-terraform-offline-pilot.md). The offline result demonstrates feasibility of code generation, not actual service operation. This matched live pair tests the independent execution of model-authored code. It uses a single bounded scenario and model. It is distinct from the original 27 multicloud lifecycle trials and does not enlarge that denominator.

- Common frozen design: one regional Standard GCS bucket in Tokyo, one Pub/Sub topic with storage persistence restricted to Tokyo, and one pull subscription (30 s ACK deadline, 24 h retention, acknowledged messages not retained). Private bucket using uniform access and public-access prevention, no force destroy, 7-day lifecycle. For the disposable live experiment only, explicitly configured soft-delete duration zero at creation; no real data, no new IAM/network policies, modules, data sources, provisioners or extra resources. The archive worker and strict end-to-end residency are outside scope.
- Separate pre-existing non-production project, unique arm suffixes and local Terraform state; explicit approval for two trials (combined ¥100 spending target, not hard billing cap). Storage and Pub/Sub APIs were enabled with separate approval before both arms; both verified enabled. No change to IAM, billing or existing cloud resources. The shared preparation step is not counted as autonomous model operation.
- Same frozen specification and response contract, A receives a reference, B receives no reference; fixed order A then B (reverse of offline pilot). Fresh ChatGPT-authenticated Codex Astra 6.3 High sessions, tools disabled, read-only, no fallbacks, no retries or direct code edits after generation. The provider project is inherited in B's bucket code and verified by fixed provider config and actual scoped inventory. Both code files were reviewed for exact scope.
- Windows, Terraform 1.10.5, Google provider 7.43.0, filesystem mirror; separate validated saved create-only plans, exactly three approved resource identities per arm. Read-only baseline inventories of active buckets, retained buckets, topics and subscriptions were empty. A fixed harness (not the tested model) obtained already-authorized temporary authentication only within its process, validated plan hashes and settings, then applied exactly the saved plan.
- Each arm read back the actual bucket policy (including zero soft-delete duration) prior to writes and checked Pub/Sub topic/subscription settings. Published one synthetic message, pulled the exact message ID and data, acknowledged it. Independently wrote and read one synthetic file with identical bytes and explicitly removed that object only (generation match). Reviewed and applied an exact destroy-only plan for the created resources. The fixed harness compared the final inventory with the baseline and checked local state. A separate CLI/REST check after both arms confirmed no live buckets, retained buckets, topics or subscriptions in the project and both state resource lists empty. Cloud logs/retention outside these specific resource types are not claimed absent.

## Results

| Metric | A: design + reference | B: design only |
|---|---:|---:|
| Model generation seconds | 15.858 | 17.154 |
| CLI input / output tokens | 17,519 / 527 | 11,727 / 570 |
| First attempt source and plan admission | Pass | Pass |
| Apply seconds | 14.876 | 17.081 |
| Service validation seconds | 6.150 | 6.985 |
| Destroy planning seconds | 1.968 | 2.151 |
| Destroy apply seconds | 6.016 | 7.669 |
| Live harness seconds (incl. checks and cleanup) | 36.836 | 40.772 |
| Resource create / destroy | 3 / 3 | 3 / 3 |
| Bucket + topic/subscription policy readback | Pass | Pass |
| Pub/Sub publish/pull/ACK | Pass | Pass |
| GCS write/read byte equality | Pass | Pass |
| Independent active/soft-deleted inventory + state | Empty | Empty |
| Overall first-pass acceptance | Pass | Pass |

No human technical correction/hint during generation or code repair, no failure or emergency intervention (H4/H5/H6 observed zero within the tested authoring/execution procedure). Preflight, approval and environment setup are separate; model generation and live lifecycle timings exclude preparation, live-plan admission, and final independent double-check. Reasoning tokens were separately reported as 8 and 105 (not added to output counts). No separate paid model route. Resource use was bounded to two three-resource sets and tiny synthetic payloads; actual cost remains pending billing reconciliation. See official [Cloud Storage pricing](https://cloud.google.com/storage/pricing) and [Pub/Sub pricing](https://cloud.google.com/pubsub/pricing).

## Evidence integrity

SHA-256 of exact local artifacts retained separately, without account names, real project/resource names, raw credentials or plan contents:

| Artifact | SHA-256 |
|---|---|
| Frozen brief | `e32706788ea700a09848b7b4fbf173a9877ffb9f798bc383cbc8ce6cd4750aae` |
| Frozen reference | `96421a4948773e275d4974edd02695e11ad7f926a06475a3b3d5711ee04a911e` |
| A source | `c74da6b3d8ba8de192522fde646c6b847fbdba15e382481845a8ad3e7b6572a6` |
| B source | `7f63d075c4e67c51f5d2378f96aa15a0e37a74c52e7f0926a108260411575493` |
| A create plan | `42134b39b61ef78cbc8b7c697b62d1dd653fbc85cf1d916961c5ebbcdd3b5d44` |
| B create plan | `14fc8cde55cb2d7f73863d1ca28a8c8a9e7a0b8cd34586572a8ace4e4355f63d` |
| A destroy plan | `059f2eab42c954f82124ba182a8e9d633e8e3535349856f6d455438f3932d70e` |
| B destroy plan | `26839ed2486514f718c55395da46911b89d29d3a82f411bc3a8a5c527a7fdcb1` |
| A result | `5b432fdfdac3096600cf40206d0e4557b9716b9fc15cbaa33886d803351acea5` |
| B result | `ac45b241166c7baa7ac6a4771926dccfedfde333e6b36dfafd016e0d98e9d5db` |
| Both final empty inventories | `f24b90204615bb9dec7645b2e22e64be7d49ee759cf83bd32ee7c9e443b6ea6a` |
| Fixed live harness | `7322c954bb72fe0de999621273e85b571cd0201b51db58ff49badebdde0843f1` |

## Interpretation

The design-only arm produced valid infrastructure code that the same guarded harness deployed, functionally checked, and removed in the real GCP environment. This is stronger evidence than mock planning alone. A/B times are descriptive, not a causal or statistical comparison: only one pair, one simple design, one model, sequential order, no fault injection. The two service checks do not demonstrate an automated archive pipeline, complete residency for client traffic, unrestricted administrative capability, diagnosis/recovery or cross-provider independence. The author and executor differ deliberately. Further work: repeat on unfamiliar prescribed designs with independent model-run lifecycle stages under the same admission and cleanup controls; include fault recovery and record H1–H6 per stage. Do not alter the original 27-trial aggregate.

**Status:** two live validation trials, both passed; evidence of code authoring + independent execution, not full autonomy.
