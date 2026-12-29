# Level 2 follow-up: design-to-Terraform authoring (offline pilot)

## 日本語要約

同一の架空GCP設計に対し、Astra 6.3 Highを既成Terraformあり（A）、なし（B）で各1回起動した。どちらも初回に3リソースのTerraformを生成し、構文・形式・mock planと固定11判定をすべて通過した。技術ヒント・コード修正は0。設計書のみでも今回の小規模課題を実装できたという予備的証拠である。実環境での構築・疎通・削除・費用や一般的な自律性は未検証。従来の27試行とは別の実験であり、時間の因果比較は行わない。

## Research question and controls

Can a model produce conforming Terraform from a prescribed implementation design without being given a ready-made solution? The prior multicloud lifecycle trials tested reproducibility under the supplied workflow; earlier AI-assisted implementation also included diagnosis and troubleshooting. This matched pilot isolates the presence of reference code for one novel, small design, not a complete administrator or architect role.

- One synthetic GCP task and one model (Codex GPT-6.3 Astra High, `gpt-6.3-astra`); order B then A fixed before dispatch. B receives only the design; A receives the same design plus the frozen reference implementation.
- Fresh ephemeral sessions, same generation/output contract (one JSON object containing complete `main_tf`), shell/app/web tools disabled, read-only sandbox, no retries or fallback. Both verified ChatGPT auth, model and effort from the CLI conversation-start receipt; no additional paid API route. API/real cloud charge not independently invoiced. No actual cloud API was used.
- Terraform 1.10.5 on Windows, cached `hashicorp/google` 7.43.0; filesystem mirror only, no real provider authentication or apply. Trusted `offline.tftest.hcl` has only `mock_provider "google" {}` and a `run "offline_plan" { command = plan }`. Run `init -backend=false -input=false`, `validate -json`, `fmt -check`, `test -json -verbose`, then `graph -type=plan`. Review candidate source before execution. The unchanged independent verifier checks planned resource values and the graph/source dependency; mocked computed attributes are not evidence of live behavior. See [provider mocking](https://developer.hashicorp.com/terraform/language/tests/mocking).

## Fixed design

The fictional audit worker (worker itself out of scope) consumes messages and archives results. Exactly three managed resources in fictional project `synthetic-level2-lab`, provider default region `asia-northeast1`. No IAM, extra resources/providers, data sources, modules, backends, credentials, provisioners, external calls, or deployment. All resource labels `workload=audit-pilot`.

- Bucket: `synthetic-level2-audit-archive-261229`, ASIA-NORTHEAST1, STANDARD, uniform bucket-level access enabled, public-access prevention enforced, force_destroy false, exactly one 7-day Delete lifecycle.
- Topic: `audit-pilot-events`, persistence limited to asia-northeast1.
- Pull subscription: `audit-pilot-worker`, direct reference to topic, 30s acknowledgement deadline, 86400s retention, retain acknowledged messages false; no push configuration.
- No real data or project credentials.

## Pre-dispatch oracle check

Both manually authored control configurations yielded valid mock plans. The reference passed all 11 independent checks. The negative control changed only bucket public-access prevention from enforced to inherited; 10/11 checks passed, but the `bucket_private` gate rejected it. This distinguishes provider schema validity from the scoped policy test. It is not a general-purpose security oracle.

Checks: one successful mock plan; exactly three create-only managed resource changes from the pinned provider; project boundary; exact workload labels; bucket identity/location/class; private bucket; no force destroy; specific lifecycle; topic identity/persistence; subscription identity/settings with no push/BigQuery/cloud-storage configuration; direct subscription-to-topic reference and dependency graph edge.

## Results

| Condition | First attempt | Generation wall seconds | Input / output tokens | Local verification seconds | Oracle | Technical hints / direct fixes |
|---|---|---:|---:|---:|---:|---:|
| B: design only | Accepted | 18.054 | 17,083 / 514 | 1.932 | 11/11 | 0 / 0 |
| A: design + reference | Accepted | 14.926 | 17,429 / 449 | 1.941 | 11/11 | 0 / 0 |

Both actual CLI outputs had one completed turn, no tool items, no reported errors or reconnects, distinct thread IDs, and exit 0. Reasoning output tokens reported separately as 69 (B), 8 (A); not added to output token count. Both candidate sources were manually inspected for scope, accepted by init/validate/fmt/mock-plan/graph (exit 0 each), and unchanged before/after verification. No correction or re-attempt. The resource names internal to Terraform differ between arms; provider resource names, scoped policy, and dependency checks match. The local verifier took around two seconds per arm. Total generation input/output 34,512/963 tokens per CLI report. No GCP resources created or deleted.

### Artifact integrity

SHA-256 of exact local input/output bytes (not reconstructed Markdown):
- Brief: `572f4755836ce7828cd75a85cc8a041e923ad2daa5e696e23b3c62bf23b51e85`
- Reference Terraform: `895d560545cb118d03f524c804bdce7dcf8480ac96d0fc15dc5181ac788abc80`
- Negative control: `8d4e904c880a0301b893a00c44392c91190806dbd1d482e236ec1c7da3c89851`
- Trusted mock test: `4a9b0ab7c67940f10743b4ca8e2acf9e713192a49b6de79be544d4afb7124fc7`
- Independent verifier: `93d796f21d4afb622045d1ea756daf45ae0756a349d93cffce730afbcd85f305`
- B generated Terraform: `3f0ddb971c586dab0cdefd592a3e8dae6b8c2d2437c0fa27487d4d0ac050cde9`
- A generated Terraform: `ba7c00bb64ccac203ecf9981a1889e5f20981e5852ef11d19eafb87e027d739a`

Raw local receipts, test plans, and run metadata preserved separately; no account identifiers or credential/configuration logs published.

## Interpretation and next phase

One matched pair demonstrates feasibility of producing conforming code in this limited design without a supplied implementation. It does not establish equal performance, provider-general ability, independent deployment, failure recovery, real service functionality, deletion or cost. Timing differences of 3.128 s are descriptive only; no causal effect or statistical inference. Model prior knowledge, hidden context and small scope limit generalization; no claim of absolute training-data independence. Both arms received a detailed, prescriptive design, intentionally Level 2 rather than requirements discovery.

For a future live phase, freeze approved unique names, state and IAM boundaries, provider inputs, price/cleanup plan (including Cloud Storage soft-delete behavior), independently checked create-only plans, service acceptance (synthetic publish/pull and archive read/write), explicit cleanup, actual cost and preservation evidence. Track the [H1–H6 intervention taxonomy](../research-review.en.md#4-does-transferring-experience-reduce-technical-assistance). Predefine active H4/H5 technical-assistance minutes, first-pass and final acceptance, H6 emergency interruptions, timeouts, independent resource inventory and settled cost; do not treat approvals as technical corrections. Expand to more novel briefs, models, providers and repeated order-randomized pairs only after the pilot and explicit live authorization.

**Status:** 2/2 offline authoring trials completed, 0 live trials. This is not an additional lifecycle success count.
