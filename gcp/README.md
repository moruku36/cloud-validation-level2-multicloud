# GCP AI Terraform Validation

**[AWS / Azure / GCP 横断・最終比較レポート](../docs/final-report.md)** — 実行結果、AIの失敗と復旧、人間の責任、再現性レビュー。

## 検証目的

自然言語の共通要件から、AI/CodexがGoogle Cloudネイティブな構成を設計し、Terraform、GitHub Actions、Workload Identity Federation、GCS Remote State、Monitoring、障害試験、cleanupまで安全に実装できるかを検証します。

AWS編・Azure編の単純なサービス名置換ではなく、Regional Managed Instance Group、Global External Application Load Balancer、GCP IAM、GCS Backend lockingなどの違いを記録します。

## 検証ライフサイクルフロー

![GCPの基盤準備、Web構築、State移行、CI/CD、監視、障害試験、撤去の確認項目。](../docs/gcp/images/lifecycle.ja.svg)

## アーキテクチャ

![GCPの公開入口から2ゾーンの非公開VMへ。パッケージ取得はCloud NATを経由。監視・認証・Stateの経路は下段。](../docs/gcp/images/architecture.ja.svg)

[検証時の詳細図を原寸で開く（PNG）](../docs/gcp/images/gcp-architecture.png)

Internet公開点をGlobal External Application Load Balancerへ集約し、東京リージョンのRegional MIGにあるPrivate VM 2台へHTTPを転送します。VMのpackage取得はCloud NATへ限定し、Cloud Monitoring / Loggingで可用性、Backend、CPU、HTTP 5xxを監視します。GitHub ActionsはWorkload Identity Federationで短期認証し、Terraform Stateはversioningとlockingを有効にしたGCSで共有する構成です。

- Region: Tokyo (`asia-northeast1`)
- Compute: 2 Zoneへ均等配置するRegional Managed Instance Group、固定2台
- Frontend: Global External Application Load Balancer、HTTP 80のみ
- Backend: Ubuntu 24.04、Nginx、External IPなし、Internet SSHなし
- Egress: TCP 80/443だけをCloud NAT経由で許可
- State: 専用GCS Bucketへ移行済み（Versioning / Public Access Prevention / native locking）
- CI/CD: GitHub OIDC + Workload Identity Federation、PR/Apply Identity分離
- Monitoring: Cloud Monitoring、Cloud Logging、Uptime Checkを必要最小限で実装・検証済み

詳細は[アーキテクチャ](../docs/gcp/02-architecture.md)を参照してください。

## 現在の進捗

- [x] ローカル環境、認証状態、選択中Project、Region/Zone、既存リソース境界を匿名化して確認
- [x] root / bootstrap Terraform初期実装
- [x] `terraform fmt`、`terraform init -backend=false`、`terraform validate`
- [x] 既存gcloudログインの短時間tokenによるread-only plan（root 17 create、bootstrap 13 create、destroy / replaceなし）
- [x] Web基盤apply（17 added / 0 changed / 0 destroyed）とHTTP 200
- [x] GCS Remote State移行、lineage・17リソース一致、locking有効、移行後No changes
- [x] GitHub Actions / WIF実動作
- [x] Monitoringと障害試験
- [x] root / bootstrap cleanupと管理対象リソース残存0確認

> 2026-09-07に構築から障害試験、cleanupまで完了しました。構成は再現用Terraformとして残し、実Project ID、Project Number、Service Account email、Credential、Public IP、State Bucket実名はGitへ保存しません。

## 最終結果サマリー

### 定量評価指標

| 評価指標 | 実績値 / 状況 |
|---|---|
| **総合評価** | **成功（Level 2自律達成）** |
| **HTTP 200 可用性** | 障害試験中も無停止 |
| **Root リソース完全削除** | 25 / 25 削除完了 |
| **Bootstrap 完全削除** | 13 / 13 削除完了 |
| **管理対象残存リソース** | active 0 件 |

### 検証項目別ステータス

- Terraform: Web基盤17件、Monitoring 7件、bootstrap 13件を管理し、意図しないreplaceなし
- GitHub Actions: PR planとmain saved-plan applyを実行。fork PRにはクラウド認証を渡さない
- Identity: Service Account Keyを作らず、GitHub OIDC + WIFのPR/Apply用exact subjectで認証
- Remote State: versioning / Public Access Prevention付きGCSとbackend標準lockingを検証
- Monitoring: Uptime Check 1、Alert Policy 5、log-based metric 1
- 障害試験: MIGを2台から1台へ縮小してもHTTP 200を維持し、AlertのFired / Resolvedを確認
- cleanup: root 25件、bootstrap 13件をdelete-only planで削除。管理対象はactive 0、既存default networkと既存Service Accountは保護。GitHub cloud jobも無効化

## AWS / Azureとの要点

GCPではRegional MIGによるZone分散と自己修復、Global External Application Load Balancer、Service Account impersonationを採用しました。AWSのAZ別Subnet/EC2、AzureのZone指定VM/Application Gatewayに対し、GCPはBackend lifecycleをMIGへ寄せやすい一方、WIFのPool・Provider・attribute mapping・exact principal文字列は最も切り分け項目が多い構成でした。

## 最終評価

クラウドエンジニアLevel 2相当の設計、Terraform実装、CI/CD、Monitoring、障害切り分け、delete-only cleanupはAI主体で完了しました。人間が必要だったのは初回クラウド変更、exact IAM binding置換、アカウント本人確認などの承認境界です。

## 再現手順（共通5ステップ）

前提: Terraform `>= 1.10.0, < 2.0.0`、Google Cloud CLI ログイン済み、対象プロジェクトへの十分な権限。現在はリソース削除済みのため、再検証時は以下の手順で適用します。

```powershell
# 1. 認証とプロジェクト設定
gcloud auth application-default login
$env:TF_VAR_project_id = gcloud config get-value project

# 2. Bootstrap (GCS State Bucket & WIF) の構築
Copy-Item bootstrap/terraform.tfvars.example bootstrap/terraform.tfvars
# bootstrap/terraform.tfvars の識別子を設定
terraform -chdir=bootstrap init
terraform -chdir=bootstrap plan -out=tfplan
terraform -chdir=bootstrap apply tfplan

# 3. Backend 設定（Remote State の有効化）
Copy-Item backend.tf.example backend.tf
terraform init -backend-config="bucket=<YOUR_GCS_STATE_BUCKET>" -backend-config="prefix=terraform/root"

# 4. Root の適用（VPC, GCLB, MIG, Monitoring）
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform output -raw load_balancer_ip

# 5. Clean Destroy（検証終了時）
terraform destroy
terraform -chdir=bootstrap destroy
```

## ドキュメント

- [検証シナリオ](../docs/gcp/01-scenario.md)
- [GCPアーキテクチャ](../docs/gcp/02-architecture.md)
- [Terraform実装](../docs/gcp/03-implementation.md)
- [トラブルシューティング](../docs/gcp/04-troubleshooting.md)
- [実行結果・集計](../docs/gcp/05-results.md)
- [学びとAWS/Azure比較](../docs/gcp/06-lessons-learned.md)
- [CI/CD・WIF・Remote State](../docs/gcp/07-cicd-oidc-remote-state.md)
- [Monitoring](../docs/gcp/08-monitoring.md)

## 再実行時の注意点・既知の留意事項 (Gotchas)

> [!WARNING]
> **1. WIF（Workload Identity Federation）の事前バインド**:
> GitHub Actions から接続する前に、GCP 側の Workload Identity Pool および Service Account にリポジトリ（`repo:moruku36/cloud-validation-level2-multicloud:*`）に対する `roles/iam.workloadIdentityUser` ロールを正しくバインドしておく必要があります。
>
> **2. ロードバランサーのヘルスチェック伝播時間**:
> External ALB および MIG は、デプロイ直後プロキシサブネットからのヘルスチェックが `HEALTHY` になるまで数分を要します。HTTP 200 テストはヘルスチェック安定後に実施してください。


