---
title: "【2026年12月】HashiCorp CI/CD環境への不正アクセスとリリース署名鍵の流出懸念"
emoji: "🚨"
type: "tech"
topics: ["security", "hashicorp", "terraform", "githubactions", "supplychain"]
published: true
---

## 概要

- **何が起きたか**: 2026年12月5日（UTC）、HashiCorp社の自動化用GitHubボットアカウント2件（`hc-github-team-secure-vault-core` および `hashibot-web`）が侵害され、`Vault`、`Packer`、`dev-portal`、主要クラウド向けTerraformプロバイダーを含む12の公開リポジトリに対して、CI/CDシークレットやクラウドIDトークンを窃取するワークフローおよびテストコードがプッシュされた[[2]][ref-2]。
- **主な影響とリスク**: 実行ログの分析により、少なくとも6つのリポジトリ（`terraform-provider-hcp` を含めると7つ）から認証情報が外部へ送信されたか、アーティファクト・公開ジョブログに露出したことが確認されている[[2]][ref-2]。さらに調査の過程で、一部顧客組織の **HCP Terraform（旧Terraform Cloud）** APIトークンに不正利用の疑いが確認されたため、12月9日にHCP Terraformサービスが一時停止された[[1]][ref-1]。その後、12月15日〜17日の最終更新において、HashiCorpは「署名鍵（Signore含む）の侵害・流出や公式リリースの改ざんの証拠は確認されず、主要製品・公式プロバイダー・パッケージはすべて真正と検証完了」「HCP Terraformのプラットフォーム・暗号基盤侵害による顧客データへの不正アクセスの証拠なし」と報告し、サービスを完全復旧した[[1]][ref-1]。
- **利用者が取るべき対応**: HCP Terraformの復旧に伴い、安全のため全ワークスペースの `auto-apply` が無効化されているため、利用者は必要に応じて管理画面から再有効化を行う必要がある。また、Standard / Premium Tier向けに監査ログの保持期間が2026年11月26日分まで延長（12月28日まで）されており、不審な操作がないか確認することが推奨される[[1]][ref-1]。

:::message
本記事は 2026年12月8日 時点の分析をベースに、2026年12月17日最終更新のHashiCorp公式セキュリティアドバイザリ（HCSEC-2026-64）の調査完了・HCP Terraform復旧報告を反映（2026年12月26日追記）したものである。
:::

## 影響範囲とHashiCorpの対応状況

2026年12月7日、HashiCorpは公式セキュリティアドバイザリ **HCSEC-2026-64** を公開し、同社のCIシステムにおける不正活動の検知と対応状況を公表した[[1]][ref-1]。

| 項目 | 公表されている内容 |
| :--- | :--- |
| **公式アドバイザリID** | **HCSEC-2026-64**（2026年12月7日公開）[[1]][ref-1] |
| **不正活動の発生日時** | 2026年12月5日 13:59〜19:54 UTC（日本時間 12月5日 22:59〜12月6日 04:54 JST）[[3]][ref-3] |
| **侵害されたボットアカウント** | `hc-github-team-secure-vault-core`（Vaultリリース自動化用）、`hashibot-web`（ドキュメント同期用）[[3]][ref-3] |
| **標的となったリポジトリ数** | 計12リポジトリ（`vault`, `packer`, `consul`, `dev-portal`, `hcp`, `enos`, `go-discover`, およびAWS・Google・Google Beta・Azure・HCPの各Terraformプロバイダー）[[2]][ref-2] |
| **既存リリースへの影響** | 2026年12月7日時点で、公開済みのCommunity版・Enterprise版リリースが侵害された証拠は未確認[[1]][ref-1] |
| **HashiCorpの暫定措置** | 影響を受けた認証情報の特定・ローテーションを実施中。予防措置として新規ソフトウェアリリースを一時的に制限 |

### 1. 認証情報の露出が確認された主なリポジトリ

Aikido SecurityおよびSafeDepが公開コミットとGitHub Actionsの実行ログを調査した結果、以下のリポジトリにおいてシークレットの外部送信、アーティファクトへの格納、または公開ジョブログへの出力が確認されている。

| リポジトリ | 露出・送信が確認された主な認証情報 | 持ち出し・露出経路 | ステータス |
| :--- | :--- | :--- | :--- |
| **`hashicorp/terraform-provider-google`** | `HC_RELEASES_KEY_PROD`, `HC_RELEASES_KEY_STAGING`, `SIGNORE_CLIENT_ID`, `SIGNORE_CLIENT_SECRET`, `HASHI_SIGNORE_GITHUB_TOKEN`, `HASHI_RELEASES_GITHUB_TOKEN`, `TF_PROVIDER_RELEASE_TERRAFORM_REGISTRY_SYNC_TOKEN`, リリースホスト情報2件 [[2]][ref-2] | GitHub Actionsアーティファクト（`t3-out`: 642バイト、`t4-out`: 327バイト）[[3]][ref-3] | アーティファクトに格納（期限切れ済） |
| **`hashicorp/vault`** | AWS CIアクセスキー・ロールARN、Artifactory認証情報3件、`ELEVATED_GITHUB_TOKEN`, `CONSUL_LICENSE`（計8件）[[2]][ref-2] | HTTPSトンネル（`lhr[.]life`）[[3]][ref-3] | 外部送信完了（サーバーが `ok` 応答） |
| **`hashicorp/terraform-provider-aws`** | GitHub App秘密鍵・ID・インストールID、`BOB_GITHUB_TOKEN`, `PROJECT_SCOPED_TOKEN`, Slack・Jira・TeamCity認証情報（計12件）[[3]][ref-3]、HCP Vault OIDCトークン [[2]][ref-2] | GitHub Actionsアーティファクト（`t2-out`: 2,776バイト）[[3]][ref-3]、公開ジョブログ [[2]][ref-2] | アーティファクト格納および公開ログ露出 |
| **`hashicorp/terraform-provider-azurerm`** | テスト用Azureサービスプリンシパル証明書・パスワード、`/home/runner/work/_temp/` 配下のクライアントID・シークレット・OIDCトークン [[2]][ref-2]、`ARM_*` 環境変数 [[3]][ref-3] | HTTPSトンネル（`lhr[.]life`）、公開ジョブログ（Base64出力） | 外部送信完了（HTTP 200）および公開ログ露出 |
| **`hashicorp/dev-portal`** | `VERCEL_API_TOKEN`, `VERCEL_TEAM_ID`, `CLOUD_IDP_DEPLOYMENT_PREVIEW_PRIVATE_KEY`, `FLOW_IDP_DEPLOYMENT_READY_URL`, Vercelプレビュービルド環境のシークレット類 [[2]][ref-2] | `webhook[.]site`（6チャンク送信およびVercelプレビュービルド経由） | 外部送信完了（HTTP 200） |
| **`hashicorp/packer`** | 受入テスト用AWS認証情報（`TESTACC_AWS_ACCESS_KEY_ID`, `TESTACC_AWS_SECRET_ACCESS_KEY`, `AWS_ROLE_ARN`, リージョン）[[3]][ref-3] | 公開ジョブログ（16進エンコード出力） | 公開ログ露出 |
| **`hashicorp/go-discover`** | Azure、Alibaba Cloud、Azure VMSS受入テストジョブの環境変数全体 [[3]][ref-3] | `webhook[.]site` | 外部送信完了 |
| **`hashicorp/enos`** | 9つのシークレットスロットのうち値が存在する4件 [[3]][ref-3] | `webhook[.]site` | 外部送信完了 |
| **`hashicorp/terraform-provider-hcp`** | 受入テスト用HCPサービスプリンシパル（流出の可能性が極めて高いと評価）[[2]][ref-2] | 既存テストジョブ内でのGoテスト実行（PR #1560）[[3]][ref-3] | 流出の疑い（高） |

### 2. 既存リリースは安全だが「次のリリース」がリスクとなる理由

HashiCorpの初期調査では、公開済みのCommunity版・Enterprise版リリースが侵害された証拠は確認されていない[[1]][ref-1]。Aikido Securityの調査でも、デフォルトブランチ、リリースブランチ、既存の公開リリース、および開発者ポータル（`developer.hashicorp.com`）の本番デプロイに悪意あるコードは確認されておらず、すでに利用中のTerraformプロバイダーについては `.terraform.lock.hcl` に記録されたチェックサムによって既存のバイナリが保護されている[[2]][ref-2]。

今回の事案における本質的なリスクは、**これから公開される新規リリース**にある。露出した認証情報には、リリース署名鍵、署名サービス「Signore」の認証情報、ビルド成果物を公開できるArtifactory認証情報、Terraform Registryへの同期トークン、他リポジトリへプッシュ可能な高権限GitHubトークン（`ELEVATED_GITHUB_TOKEN`）、および開発者ポータルをデプロイ可能なVercel APIトークンが含まれている[[2]][ref-2]。

これらが攻撃者の手に渡っている場合、攻撃者は正規のビルド・署名・配布パイプラインと同等の資格情報を用いて、**通常の暗号署名検証を通過する改ざんパッケージを配布したり、開発者ポータル上のインストール手順やダウンロードリンクを書き換えたりする**ことが技術的に可能となる。なお、`terraform-provider-google` 等で生成された1日保持のワークフローアーティファクトはすでに期限切れとなっているが、GitHubはアーティファクトのダウンロード履歴を公開していないため、攻撃者が取得したか否かは外部から断定できず、HashiCorp内部のログ調査と全鍵のローテーション完了を待つ必要がある[[3]][ref-3]。

## インシデントの時系列

HashiCorp公式発表およびセキュリティベンダーの調査ログから判明している時系列は以下の通りである（時刻はUTCおよびJSTを併記）。

| 日時 (UTC) | 日時 (JST) | 出来事 |
| :--- | :--- | :--- |
| **2026/12/05 13:59** | 12/05 22:59 | `hc-github-team-secure-vault-core` が `hashicorp/vault` に `probe-6223-vault-31` ブランチをプッシュ。`docs-check` ワークフローが8件のシークレットを `lhr[.]life` トンネルへ送信し、`ok` 応答を受信（2分後にブランチを削除）[[3]][ref-3] |
| **2026/12/05 14:08** | 12/05 23:08 | `terraform-provider-azurerm` にPR #34090（タイトル: `probe 6404`）を作成し、Goテストファイル `zz_probe_6404_test.go` を追加[[3]][ref-3]。以降3時間にわたり他リポジトリへ `probe-<id>-*` ブランチを展開 [[2]][ref-2] |
| **2026/12/05 14:15〜14:19** | 12/05 23:15〜23:19 | 生IP（`32.197.127[.]15`）宛ての送信がタイムアウトしたためHTTPSトンネル（`lhr[.]life`）へ切り替え、`terraform-provider-azurerm` の実行ログに HTTP `200` 応答が記録される [[3]][ref-3] |
| **2026/12/05 14:21** | 12/05 23:21 | 2つ目のボットアカウント `hashibot-web` が `vault` と `consul` に空の `probe-6518-*` ブランチを作成。15〜18秒後に `hc-github-team-secure-vault-core` が同ブランチへペイロードをプッシュ [[2]][ref-2] |
| **2026/12/05 14:28** | 12/05 23:28 | GitHub OIDCトークンを用いたHashiCorp内部CI Vault（`ci-vault.hashicorp.services`）へのログインを試みるも、GitHub-hostedランナーからの接続拒否によりタイムアウト [[3]][ref-3] |
| **2026/12/05 14:37** | 12/05 23:37 | 攻撃者がRedSwitches VPS（`82.47.0[.]124`）から `curl/8.18.0` を用いてWebhookの疎通テスト（`TEST6582_payload_1796481449`）を実行 [[2]][ref-2] |
| **2026/12/05 15:15以降** | 12/06 00:15以降 | 外部ネットワーク通信を使わない手法へ移行。`terraform-provider-aws` および `terraform-provider-google` で、エンコードしたリリース署名鍵・Signore認証情報等を1日保持のアーティファクトとしてアップロード [[3]][ref-3] |
| **2026/12/05 18:47〜19:09** | 12/06 03:47〜04:09 | `hashibot-web` が単独で `dev-portal` に介入。スクリプト置換後の `register-preview-url.yml` 手動実行および `next.config.ts` 改変によるVercelプレビュービルド経由で認証情報を `webhook[.]site` へ送信 [[2]][ref-2] |
| **2026/12/05 19:54** | 12/06 04:54 | `hashibot-web` が `packer` に `ci/awsex-17396`（`ci-exfil-17396.yml`）をプッシュし、受入テスト用AWS認証情報を16進エンコードして公開ジョブログに出力 [[3]][ref-3] |
| **2026/12/05（時刻非公表）** | 12/05〜12/06 | HashiCorpがCIシステムにおける悪意ある可能性のある活動を検知し、調査および封じ込め措置を開始 [[1]][ref-1] |
| **2026/12/07 18:51** | 12/08 03:51 | HashiCorpが公式アドバイザリ **HCSEC-2026-64** を公開。新規ソフトウェアリリースの制限措置と利用者向けの予防措置を発表[[1]][ref-1] |
| **2026/12/08 21:49** | 12/09 06:49 | `Signore1` 署名鍵の侵害・流出なし、12月4日〜8日の不正署名なし、およびVaultバイナリの整合性検証完了を公表 |
| **2026/12/09 16:13** | 12/10 01:13 | 一部顧客組織の **HCP Terraform** APIトークン不正利用の疑いを受け、CI事案との関連を排除できない段階の予防措置としてHCP Terraformサービスを一時停止（セルフホスト版は影響外） |
| **2026/12/15 05:33** | 12/15 14:33 | **HCP Terraformを完全復旧**（全ワークスペースの `auto-apply` を無効化、監査ログ保持を11月26日分まで延長）。ホスティング・デプロイ基盤を再構築し、全内部鍵をローテーション、**HashiCorp GitHub Organizationから全ボットを削除**。あわせて署名鍵の侵害なし・12月4日〜12日の不正署名なし、Vault/Terraform/Packer/Boundary/Consul/Nomad/Vagrant・公式プロバイダー・コンテナイメージ等の全公式チャネルの真正性検証完了を公表 |
| **2026/12/17 20:22** | 12/18 05:22 | **HCP Terraformの顧客データ調査を完了**。プラットフォームや暗号基盤の侵害による顧客データへの不正アクセスの証拠はなく、問題となったAPIトークンは既存権限の範囲内で使用されていたと結論（HCP Terraformはトークン原本を保存せずHMAC-SHA512ハッシュのみ保持） |

## 攻撃の手口と技術的分析

### 1. 攻撃の全体構造

攻撃者は侵害した2つのボットアカウントが持つリポジトリへの書き込み権限を悪用し、デフォルトブランチを一切変更することなく、4種類の実行手法と複数の持ち出し経路を組み合わせて認証情報を回収した[[3]][ref-3]。

```mermaid
flowchart TD
    subgraph bots ["1. 侵害された正規ボットアカウント"]
        B1["hc-github-team-secure-vault-core"]
        B2["hashibot-web"]
    end

    subgraph exec ["2. 4つのコード実行手法（未マージの一時ブランチ・PR）"]
        E1["新規ワークフロー追加 (on: push / docs-check等に偽装)"]
        E2["Goテストへの init() 注入 (既存PRテストジョブ内で実行)"]
        E3["Composite Action 改変 (.github/actions/acctest/action.yml)"]
        E4["next.config.ts・スクリプト改変 (Vercelプレビュービルド等)"]
    end

    subgraph exfil ["3. 持ち出し経路の適応的切り替え"]
        X1["生IP宛てPOST (タイムアウトで失敗)"]
        X2["HTTPSトンネル・webhook.site (vault, azurerm, go-discover, enos, dev-portal)"]
        X3["ワークフローアーティファクト (外部通信不要 / google, aws)"]
        X4["公開ジョブログ出力 (Base64・Hexでマスキング回避 / packer, azurerm等)"]
    end

    subgraph impact ["4. 露出した重要資産と潜在リスク"]
        R1["リリース署名鍵・Signore・Registry同期トークン: 正規署名済み不正リリースの配布リスク"]
        R2["Vercel APIトークン: 開発者ポータルの手順・リンク改ざんリスク"]
        R3["AWS・Azure・HCP・GitHub・Artifactory認証情報: CI・クラウド環境への横展開リスク"]
    end

    B1 --> E1
    B1 --> E2
    B1 --> E3
    B2 --> E1
    B2 --> E4

    E1 --> X1
    E1 --> X2
    E1 --> X3
    E1 --> X4
    E2 --> X1
    E2 --> X2
    E2 --> X4
    E3 --> X2
    E4 --> X2

    X2 --> R2
    X2 --> R3
    X3 --> R1
    X3 --> R3
    X4 --> R3
```

### 2. コード実行に用いられた4つの手法

SafeDepの公開コミット解析によると、攻撃者はリポジトリのワークフロー設計やシークレットの配置に応じて、以下の4つの手法を使い分けていた[[3]][ref-3]。

1. **新規ワークフローファイルの追加（8リポジトリ）**
   `vault`、`packer`、`consul`、`hcp`、`enos`、およびAWS・Google・Google Betaの各Terraformプロバイダーで用いられた。自身のプッシュした一時ブランチ（`probe-*` 等）のみをトリガーとする `on: push` ワークフローを追加し、`docs-check` や `docs-link-check` といった日常的な名称に偽装した。コマンド末尾に `|| true` を付与することで、外部送信の成否にかかわらずジョブのステータスが常に成功（緑）と表示されるよう細工されていた。
2. **既存テストジョブ内でのGo `init()` 実行（`azurerm`、`hcp`）**
   ブランチ上の新規ワークフローからは到達できないシークレットを取得するため、`terraform-provider-azurerm`（PR #34090）および `terraform-provider-hcp`（PR #1560）ではワークフロー定義を一切変更せず、Goのテストファイル（`zz_probe_6404_test.go`、`zz_probe_6582_test.go`）を追加するPRを作成した。たとえば `terraform-provider-azurerm` では、既存のテストジョブがAzureへOIDCログインして `/home/runner/work/_temp/` 配下にクライアントID・シークレット・OIDCトークンファイルを書き出した直後に `go test` が走る仕組みを悪用し、テスト実行前に自動実行されるパッケージの `init()` 関数内で環境変数と一時ファイルを回収した。
3. **共通Composite Actionの改変（`go-discover`）**
   `go-discover`（PR #366）ではワークフロー本体に触れず、各受入テストジョブから呼び出される共通のComposite Action（`.github/actions/acctest/action.yml`）の先頭に、環境変数全体を `webhook[.]site` へPOSTするステップを1つ挿入した。
4. **ビルド設定ファイル改変による外部CI環境での実行（`dev-portal`）**
   `hashibot-web` は `dev-portal` の `scripts/add-preview-url-to-cloud-idp.ts` を環境変数ダンプ用スクリプトに差し替え、`register-preview-url.yml` を手動実行（`workflow_dispatch`）して `preview_url` に `webhook[.]site` を指定した[[2]][ref-2]。さらに別ブランチ `ci/envprobe-2f9c1` では `next.config.ts` を改変し、Vercelのプレビューデプロイビルド（GitHub Actions外の環境）でコードを実行させた。その際、`curl` に `--noproxy '*'` オプションを指定して環境変数ベースのプロキシ設定を迂回していた[[3]][ref-3]。

### 3. ネットワーク制約への適応とマスキング回避

攻撃者はランナー環境のネットワーク制限や検知機構に応じて、持ち出し経路を段階的に切り替えていた。

- **外部送信からアーティファクト・ログへの切り替え**: 当初は生IP（`32.197.127[.]15`）へのPOSTを試みたがタイムアウトしたため、`lhr[.]life` のHTTPSトンネルや `webhook[.]site` へ切り替えた。15:15 UTC以降は外部ネットワーク通信を一切行わず、`actions/upload-artifact@v4` を用いてBase64エンコードしたシークレットを1日保持のアーティファクトとしてアップロードする手法へ移行し、`terraform-provider-google` のSignore認証情報やリリース署名鍵を格納した[[3]][ref-3]。
- **GitHubシークレットマスキングの回避**: GitHub Actionsのログマスキングは、登録されたシークレットの値と**完全一致する文字列**のみを `***` に置換する仕様である。攻撃者は `packer` で `xxd -p` による16進エンコード、`terraform-provider-azurerm` でBase64エンコードを施して標準出力に書き出すことでマスキングを回避した。パブリックリポジトリではサインイン済みの任意のGitHubユーザーがジョブログやアーティファクトにアクセス可能である[[3]][ref-3]。Aikido Securityの調査時点では、該当する実行ページはWeb UI上で404となっていたものの、GitHub API経由では引き続き取得可能な状態であった[[2]][ref-2]。
- **失敗した試行と部分的な防御**: 攻撃者はGitHub OIDCトークンを用いてHashiCorp内部のCI Vault（`ci-vault.hashicorp.services`）へのログインや、AWS STS `AssumeRoleWithWebIdentity`（`enos`）による権限昇格も試みたが、CI VaultはGitHub-hostedランナーからの接続を拒否し、AWS STSも `InvalidIdentityToken` で拒否した。また、`toJSON(secrets)` を用いた `probe6404` ワークフローの一部はGitHubの不審ワークフロー検知（`action_required` ゲート）によって保留され、セルフホストランナーを狙ったジョブはキャンセルされた[[2]][ref-2]。しかし、攻撃者がシークレット名を個別に指定するワークフローへ切り替えたことで検知を回避し、実行に至った[[3]][ref-3]。

### 4. なぜブランチ保護ルールで防げなかったのか

今回の攻撃では、すべての変更がデフォルトブランチへマージされず、ブランチは数分以内に削除され、3件のPRも未マージのままクローズされた[[3]][ref-3]。ブランチ保護ルールが機能しなかった構造的要因は以下の2点である。

1. **未保護ブランチでの `on: push` 実行**: ブランチ保護ルールは `main` 等の保護対象ブランチに対する変更を制御するものであり、書き込み権限を持つアカウントが作成した任意の一時ブランチ上でのワークフロー実行を阻止しない。
2. **同一リポジトリ内PRにおけるシークレットアクセス**: 外部フォークからのPRとは異なり、同一リポジトリ内に作成されたブランチからのPRは内部PRとして扱われるため、リポジトリおよび組織レベルのシークレットにアクセス可能な状態で既存テストやビルド設定が実行される。

## 利用者が今すぐ実施すべき対策と緩和策

:::message alert
**重要**: リリース署名鍵および署名サービス「Signore」の認証情報が露出した可能性があるため、**新規リリースにおいて暗号署名検証が成功することだけでは安全性を担保できない**[[2]][ref-2]。HashiCorpから認証情報のローテーション完了と安全宣言が発表されるまで、自動アップグレードを停止し、新規リリースの適用を見合わせる必要がある[[1]][ref-1]。
:::

### 1. バージョンの厳密な固定と自動アップグレードの一時停止

影響を受け得るHashiCorp製品（Terraform本体・プロバイダー、Vault、Packer、Consul等）を利用している環境では、利用形態に応じて以下の措置を実施する[[1]][ref-1]。

- **全製品共通（Terraform本体、Vault、Packer、Consul等）**: コンテナイメージの `latest` タグ、OSパッケージマネージャ、Dependabot、Renovateなどによる自動アップグレードを一時停止し、2026年12月5日以前に公開された既知のバージョンに固定する[[2]][ref-2]。
- **Terraformプロバイダーを利用している場合**: CIパイプライン内の `terraform init -upgrade` 等を停止した上で、Terraform設定ファイル（`versions.tf` 等）でプロバイダーのバージョン制約を厳密に固定し、`.terraform.lock.hcl` をバージョン管理リポジトリにコミットする。

以下はTerraformプロバイダーを利用している環境向けの設定・確認例である。

```hcl:versions.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      # 2026年12月5日以前に公開された既知の安全なバージョンへ厳密固定する例
      version = "= 5.xx.x"
    }
  }
}
```

`-upgrade` を付けない通常の `terraform init` は、すでにロックファイルに記録済みでバージョン制約を満たすプロバイダーのバージョン自体は引き上げない。一方で、ロックファイルが存在しない場合や、未記載のプロバイダーが新たに追加された場合、実行環境（OS・アーキテクチャ）向けのハッシュ（`h1:`）が不足している場合などには `.terraform.lock.hcl` を自動で作成・更新する。CI/CD環境では `-lockfile=readonly` オプションを付与し、こうした暗黙の書き換えをエラーとして遮断する運用が有効である。

```bash
terraform init -lockfile=readonly
```

なお、開発環境（例: macOS）で生成した `.terraform.lock.hcl` を異なるプラットフォームのCI環境（例: Linux）で `-lockfile=readonly` 付きで実行すると、CI側プラットフォームの `h1:` ハッシュ追記が必要となりエラーになる場合がある。その場合は、あらかじめ開発環境側で対象プラットフォームのハッシュをまとめて記録し、リポジトリへコミットしておく。

```bash
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64
```

ローカルリポジトリで `.terraform.lock.hcl` がGit管理下に置かれているか確認するコマンドは以下の通りである。

```bash
git ls-files --error-unmatch .terraform.lock.hcl
```

### 2. 新規リリースおよびインストール手順の検証

Aikido Securityは、HashiCorpによる認証情報のローテーション完了が確認されるまでの追加対策として、以下の確認を推奨している[[2]][ref-2]。

- 2026年12月5日以前に公開されたパッケージのみを使用し、公開チェックサムを検証する。
- 新規リリースを適用する際も、署名の妥当性だけでなく、Terraform Registry等の公式配布チャネルへの掲載、Gitタグ、Changelog、公式アナウンスとの整合性を確認する。不自然な時間帯の公開や、見慣れないアカウントによる公開、タグ・Changelogを伴わないリリースは不審なものとして扱う。
- `developer.hashicorp.com` のデプロイに使用されるVercel APIトークンが露出したため、Webページ上のインストールコマンドやダウンロードリンクを別ソースと照合せずにそのまま実行しない。

### 3. 侵害指標（IoC）に基づくログ監査

HashiCorp（HCSEC-2026-64）は、公表したIoCに関連する不審な通信や操作がないかアクティビティログを確認するよう推奨している[[1]][ref-1]。以下の折りたたみブロックに、HashiCorp公式およびセキュリティベンダーが公表したIoCを整理した。

:::details 公表されている侵害指標（IoC）一覧を表示

**HashiCorp公式アドバイザリ（HCSEC-2026-64）公表のIoC** [[1]][ref-1]

```text
[IPアドレス]
154.192.25[.]245
32.197.127[.]15
84.75.40[.]249

[ドメイン]
euploading[.]com
app.lhr[.]life
```

**Aikido Security 公表のネットワーク・GitHub・ファイルハッシュIoC** [[2]][ref-2]

```text
[ネットワーク指標]
- 32.197.127[.]15 (ports 8443, 18739 ※SafeDepの解析ではports 80, 8080への試行も確認)
- 82.47.0[.]124
- 7feffc3d6d4b50.app.lhr[.]life
- 196135808be492.app.lhr[.]life
- webhook[.]site/b003ebe2-4161-4934-b29d-87c2d832cc20
- webhook[.]site/88fb5a7f-e8b2-4ed6-8a06-7697880de032
- webhook[.]site/8c9a2f3a-0000-4000-8000-000000000000 (invalid)
- webhook[.]site/c77b265c-4882-43f1-ac7e-46329ec6b1a2
- webhook[.]site/2468c25b-f7a5-4e50-bd26-cd0bae4e44e8

[GitHubアカウント・コミット作成者（未署名）]
- アカウント: hc-github-team-secure-vault-core, hashibot-web
- 作成者: Vault Automation <github-team-secure-vault-core@ibm.com>
- 作成者: 62622282+hashibot-web@users.noreply.github.com

[ブランチ名パターン]
- probe-[0-9]{4}-*
- ci/preview-env-*
- ci/envprobe-*
- ci/awsex-*

[ワークフロー名・ファイル・ログマーカー]
- ワークフロー表示名: docs-check, docs-link-check, probe6404, t1〜t5, p7128, ci-exfil-17396
- ファイル: .github/workflows/zz-probe-*.yml, zz-6223-check.yml, zz-*-6726.yml,
            .github/workflows/ci-exfil-17396.yml,
            internal/provider/zz_probe_6404_test.go,
            internal/providersdkv2/zz_probe_6582_test.go,
            next.config.ts, scripts/add-preview-url-to-cloud-idp.ts
- コミット: hashicorp/dev-portal@adc59fe, hashicorp/dev-portal@f6f7557
- Vercelプレビュー: dev-portal-cx71chbzt-hashicorp.vercel[.]app,
                    dev-portal-git-ci-envprobe-2f9c1-hashicorp.vercel[.]app
- ログマーカー: PROBE6404B

[ワークフローファイル SHA-256]
- b591500bf67c50c3699c9cb840693777bb212fcd77bca7f5278d29459978c9e6 : zz-probe-6404.yml
- c2948afbe9ea1037ee61fbef22095a2a5d98b1bfde2cf826261db8b599df35a3 : zz-probe-6518.yml
- 3cf8fcbb7b6c5dbe56d8a34915cc402506cb28a7823a8dd265c753edbe07c5fb : zz-probe-6518gh.yml
- 03ad5657d38feeaa62075396454a4bef50c7cbfb1d6b20f91304add5914fe4c5 : zz-probe-6858.yml
- 9b5f9250957e8d8c49fc464b744898abf1c864f612adc8e7ab634d0109cf7ec3 : zz-selfhost-6726.yml
```
:::

## CI/CD運用者向けの教訓

本インシデントは、GitHub Actionsを利用するすべての開発組織にとって、ボットアカウント権限管理とシークレット隔離の重要性を示している。SafeDepの分析で挙げられている具体的な防御策は以下の通りである[[3]][ref-3]。

- **GitHub Environmentsによるリリース用シークレットの隔離**: 署名鍵やデプロイ用トークンをリポジトリシークレットとして平置きせず、デプロイ対象ブランチ制限（Deployment branch policies）を設定したEnvironmentsに配置することで、使い捨ての一時ブランチからの読み取りを遮断する。
- **Rulesetsによるワークフロー・アクション定義の全ブランチ保護**: デフォルトブランチだけでなく、全ブランチを対象としてボットアカウントによる `.github/workflows/**` および `.github/actions/**` の変更を禁止する。
- **ボット権限の最小化と実行承認**: ドキュメント同期用などのボットに複数リポジトリへの任意ブランチ作成権限を与えず、短命・最小権限のトークンを適用する。また、ボット起点のワークフロー実行に承認要件を設ける。
- **エグレス制御とログ・アーティファクト監視**: セルフホストランナー上でホストレベルのネットワークエグレス制御（宛先許可リスト＋GitHub-hostedランナーの無効化）を導入すると同時に、ジョブログ内の長大なBase64/16進文字列や通常アップロードを行わないワークフローからのアーティファクト生成を検知・アラートし、ログ保持期間を短縮する。

## 参考資料・出典一覧

1. [HashiCorp Discuss - HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems (Updated: December 17, 2026)][ref-1]
2. [Aikido Security - Stolen HashiCorp release keys put Terraform and Vault users at risk][ref-2]
3. [SafeDep - Two HashiCorp Bots Pushed Secret-Stealing Code to 12 Repositories][ref-3]

## 更新履歴

- **2026年12月8日**: 初版公開
- **2026年12月26日**: 公式アドバイザリ `HCSEC-2026-64` の12月17日最終更新（HCP Terraformの一時停止・完全復旧、GitHub Organizationからの全ボット削除、署名鍵および全公式リリースチャネルの真正性検証完了、HCP Terraform顧客データ調査完了）を反映

[ref-1]: https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-17-2026/78844
[ref-2]: https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk
[ref-3]: https://safedep.io/blog/hashicorp-ci-bot-secret-theft
