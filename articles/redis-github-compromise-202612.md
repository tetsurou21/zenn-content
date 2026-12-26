---
title: "【2026年12月】RedisのGitHubアカウント侵害・CI/CDシークレット流出懸念事案"
emoji: "🚨"
type: "tech"
topics: ["security", "redis", "githubactions", "supplychain", "cicd"]
published: true
---

## 概要

- **何が起きたか**: 2026年12月13日（UTC）、攻撃者がRedis社のソフトウェアテスト結果管理サービスへ侵入して保存されていた認証情報を取得し、翌12月14日に侵害したGitHubトークン（エンジニア2名のアカウント）を用いて、Redisの内部リポジトリおよび少なくとも9つの公開リポジトリに対してCI/CDシークレットを窃取するGitHub Actionsワークフローを投入した[[1]][ref-1]。
- **主な影響とリスク**: Redis社は内部リポジトリで不正ワークフローが実行され限定的な認証情報が露出したこと、およびサードパーティサービス経由で購入されたエントリーレベルのRedisデータベース26件のバックアップデータ（合計8.4 MB）が取得されたことを公式に確認した。また、公開リポジトリ `redis/memtier_benchmark` の保護されていない `Build` 環境には `packages.redis.io` のAPT署名秘密鍵が配置されており、攻撃者のワークフローがこの環境を標的にしていたことがStepSecurityの調査で判明した[[3]][ref-3]。なお、現時点で公式パッケージやコンテナイメージの改ざんは確認されておらず、公式クライアントライブラリへの影響もない[[1]][ref-1]。
- **Redis社の対応と利用者が取るべき対応**: Redis社は侵害トークンの失効、208リポジトリでのGitHub Actions停止、モジュールリリース用GitHub App鍵3種の交換を実施したほか、従来のパッケージ署名鍵を廃止してAPT用・RPM用の鍵を分離し、AWS KMSでの署名生成へ移行して `packages.redis.io` を再署名した。さらに **2026年12月17日 23:26 UTC** に全ソフトウェアリリースの検証完了を公表し、**攻撃者によるソフトウェアの改ざん・差し替え・不正公開は一切なく安全に利用可能であり、本件を理由としたロールバック・バージョン固定・再インストールは不要**と宣言した（唯一の必須対応は `packages.redis.io` 利用者における新署名鍵への入れ替えのみ）[[1]][ref-1]。

:::message
本記事は 2026年12月17日 時点の調査・レポートに基づき執筆し、2026年12月26日 時点でRedis社公式発表の12月17日（全ソフトウェアリリースの安全確認完了）および12月22日（追加影響なし・継続監視状況）の更新内容を追記したものである。
:::

## 影響範囲とRedis社の対応状況

2026年12月16日、Aikido Securityが本事案を特定してRedis社へ通知・公表したのち、同日16:14 UTCにRedis社が公式のセキュリティアップデートを公開し、18:00 UTCにパッケージ署名鍵の刷新とAWS KMS移行に関する続報を発表した[[1]][ref-1]。

| 項目 | 公表・確認されている内容 |
| :--- | :--- |
| **初期侵入の発生日** | 2026年12月13日（ソフトウェアテスト結果管理サービスへの侵入・認証情報取得）[[1]][ref-1] |
| **GitHub上の不正活動日時** | 2026年12月14日 18:45〜19:00 UTC[[3]][ref-3] |
| **侵害されたアカウント** | Redisエンジニア2名のGitHubアカウント（本記事では従業員A・従業員Bと表記）[[2]][ref-2] |
| **標的となった公開リポジトリ** | 9リポジトリ（ワークフロー投入）＋1リポジトリ（ブランチ作成・削除のみ）[[3]][ref-3] |
| **内部リポジトリへの影響** | 不正ワークフローが実行され、ジョブ出力およびファイル書き出しにより限定的な認証情報が露出[[1]][ref-1] |
| **顧客データへの影響** | サードパーティサービス経由のエントリーレベルDB 26件のバックアップデータ（8.4 MB）が流出（対象顧客へ連絡済み、他ティアへの影響なし） |
| **公式クライアントライブラリ** | 影響なし |
| **既存リリース・イメージの改ざん** | **なし（2026年12月17日に全リリースの検証完了を公式宣言）**。Redis Open Source、Redis Software、Redis Cloud、モジュール、公式コンテナイメージ、クライアントライブラリ、Terraformプロバイダー v2.21.0 のいずれも改ざん・不正公開なし |
| **Redis社の主な対処** | トークン失効（12/14）、208リポジトリのGitHub Actions無効化（12/15）、GitHub App鍵3種交換、APT/RPM署名鍵の刷新・分離とAWS KMS移行（12/16） |

### 1. 標的となった公開リポジトリと影響を受け得るコンポーネント

StepSecurityが14のRedis関連Organization配下を調査した結果、侵害時間帯に活動が確認された公開リポジトリは以下の計10リポジトリであり、`redis/redis` 本体には直接ワークフローがプッシュされていないことが確認されている[[3]][ref-3]。

| 対象リポジトリ / コンポーネント | 関連製品・利用形態 | 本事案での確認状況と波及リスク |
| :--- | :--- | :--- |
| **`RediSearch/RediSearch`** / **`RedisJSON/RedisJSON`** / **`RedisTimeSeries/RedisTimeSeries`** | Redis 8、Redis Stack に同梱されるモジュール群[[2]][ref-2] | 悪意あるワークフローがプッシュされた。RediSearchではS3バケット `redismodules` へのアップロード用AWSキーや書き込み権限を持つGitHub App秘密鍵が環境外のシークレットとして設定されていた[[3]][ref-3] |
| **`redis/memtier_benchmark`** | Redis負荷テストツール（`packages.redis.io` 配布基盤を共有） | 悪意あるワークフローがプッシュされ、ブランチ制限・承認ルールがない `Build` 環境が標的となった。この環境には `redis-server` 本体を含む `packages.redis.io` のAPT署名秘密鍵（`APT_SIGNING_KEY`）とS3キーが配置されていた |
| **`RedisJSON/jsonpath_rs`** | Rustクレート（crates.ioで公開） | 悪意あるワークフローがプッシュされた。`CARGO_REGISTRY_TOKEN` は2022年（スコープ付きトークン導入前）に利用されていた個人アカウントのトークンの可能性があり、同一所有者の `redis-module` クレートにも波及する懸念が指摘されている |
| **`redis/docs`** | Redis公式ドキュメント | 悪意あるワークフローがプッシュされた。`RC_API_KEY`（Redis Cloud APIキー）や `DOCS_APP_PRIVATE_KEY` が環境外に設定されていた |
| **`redis/vector-db-benchmark`** / **`redis/redis-benchmarks-specification`** / **`RediSearch/ftsb`** | ベンチマークツール群 | 悪意あるワークフローがプッシュされた。`vector-db-benchmark` では保護のない `staging` 環境が標的となった（`build` 環境はブランチ規則によりブロック）。`DOCKER_PASSWORD` や `PYPI_TOKEN` 等が環境外に存在した |
| **`RedisLabs/terraform-provider-rediscloud`** | Redis Cloud向けTerraformプロバイダー | 悪意あるワークフロー自体はプッシュされなかったものの、2つ目の侵害アカウント（従業員B）によるブランチ作成・削除が3回行われた。また同アカウントのタグプッシュにより `v2.21.0` のリリースが起動されている[[2]][ref-2] |

なお、Redis 8系の公式Dockerイメージにはビルド方式の違いがある。`redis:8.2`、`8.4`、`8.6`、`8.8` はビルド時に `BUILD_WITH_MODULES=yes` を用いてRediSearch・RedisJSON・RedisTimeSeriesをGitタグ指定でcloneする構成であり、3リポジトリにはタグ保護ルールセットが設定されていなかった（なお、今回の事案で既存タグの移動や削除は確認されておらず、すべてのモジュールタグは攻撃前のコミットを指したままである）。一方、`redis:8`（`8.12.2`）および `8.10.5` はSHA-256ハッシュで固定されたリリースのtarballを使用する構成である[[3]][ref-3]。

### 2. 露出の可能性があるシークレットとRedis社のローテーション状況

Redis社は、内部リポジトリで実行されたワークフローによって限定的な認証情報が露出したことを認め、公開リポジトリについても削除されたワークフロー実行履歴に関するGitHubの監査ログを確認のうえ、リスクのある認証情報のローテーションを進めている[[1]][ref-1]。

- **交換・移行完了が公表された鍵**:
  - 侵害されたエンジニア2名のGitHubトークン（12月14日に失効済み）
  - RedisJSON、RedisTimeSeries、RedisBloom のリリースに使用されるGitHub App鍵3種（旧鍵を失効させ新鍵のみ登録済みであることを確認）
  - Open Source Redisのパッケージ署名鍵（旧鍵を廃止し、APT用・RPM用の別々の鍵をAWS KMS上で生成して `packages.redis.io` を再署名）
- **広範な認証情報レビューの対象**:
  - AWS・EC2アクセスキー（RediSearchのS3アップロードキー等）、Docker Hub認証情報、PyPIトークン、Redis Cloud APIキー、OpenAIおよびClaude CodeのAPIトークン、`jsonpath_rs` のcrates.io公開トークン

### 3. 既存リリースの検証状況と残存する注意点

Redis社およびセキュリティベンダー2社による検証結果は以下の通りであり、現時点で悪意ある改ざんリリースは確認されていない。

- **ソフトウェア配布ストレージ・Docker Hub**: Redis Softwareの配布ストレージでは攻撃者による読み取りはあったものの、12月14日の監査ログ上で書き込みや削除は確認されていない。Docker Hub（`redis` および `redislabs` Organization）についても12月15日 04:55 UTCまでのログに攻撃者の活動は確認されていない[[1]][ref-1]。
- **`packages.redis.io`・S3・各種レジストリ**: StepSecurityの12月16日 09:15 UTC時点の調査では、12月8日以降の新たなAPT/RPMインデックス更新はなく、S3バケット `redismodules` へ12月14日 18:00 UTC以降に書き込まれた334ファイルもすべて通常のCI実行と一致していた（その後、12月16日 18:00 UTCまでにRedis社が新鍵で `packages.redis.io` を再署名した[[1]][ref-1]）。crates.ioの `jsonpath_rs` も2022年4月10日公開の `0.0.3` から更新されていない[[7]][ref-7]。また `redis/redis` 本体の最新リリースも2026年12月8日公開の `8.12.2` のままである[[8]][ref-8]。
- **`RedisLabs/terraform-provider-rediscloud` v2.21.0**: 侵害時間帯の12月14日 18:56:07 UTCに `github-actions[bot]` により公開された[[6]][ref-6]。当初はソースコードおよびビルド記録との照合検証が継続されていたが、**12月17日 23:26 UTCの更新で検証が完了し、クリーンなリリースであると確定した**。Redis社はv2.20.0以降の全コミット確認、リリース署名の検証、公開済み13プラットフォームアーカイブのチェックサム照合に加え、タグ付きソースから全13バイナリを再ビルドして公開ファイルとバイト単位（byte-for-byte）で完全一致することを確認している[[1]][ref-1]。
- **12月17日〜22日の公式検証完了（安全宣言）と継続監視**: 12月17日の検証完了報告では、上記に加えて公開リポジトリ（RediSearch、RedisJSON、RedisTimeSeries）へ投入された悪意あるワークフローはGitHubにより承認待ちで保留され一度も実行されなかったこと、crates.io・PyPI・npm・Maven Centralでの不正公開はなく `jsonpath_rs` のcrates.ioトークンも攻撃者のジョブに到達していなかったこと（12月16日に予防的失効済み）、およびロールバック・バージョン固定・再インストールは不要であることが明記された。さらに12月22日 20:33 UTCの更新でも追加の影響顧客は確認されていないと報告された一方、露出した認証情報の悪用試行に対するアクセス制限と、12月21日に検知・遮断したRedis Cloudサインインへの自動パスワード推測攻撃（顧客アカウントへの不正アクセスは未確認）に伴うログイン保護強化が公表されている[[1]][ref-1]。

## インシデントの時系列

Redis社公式発表およびAikido Security・StepSecurityの調査から判明している時系列は以下の通りである（時刻はUTC）。

| 日時 (UTC) | 出来事 |
| :--- | :--- |
| **2026/12/13** | 攻撃者がRedis社のソフトウェアテスト結果管理サービスへ侵入し、侵害したアクセスキーを用いて保存されていた認証情報を読み取る[[1]][ref-1] |
| **2026/12/14 18:38** | `RedisLabs/terraform-provider-rediscloud` でPR #1237がマージされる（侵害開始前）[[3]][ref-3] |
| **2026/12/14 18:45:00** | 従業員Aのアカウントが `RediSearch/RediSearch` でブランチ `i27620-secret-audit-20261215` を作成・削除し、18:45:20に `echo hi` を実行するテスト用ワークフロー（コミットメッセージ `probe`）をプッシュ |
| **2026/12/14 18:46:05** | 従業員Aのアカウントが16進ダンプ版ワークフローを `RediSearch`、`ftsb`、`jsonpath_rs`、`RedisJSON`、`RedisTimeSeries` へ順次プッシュ開始。18:46:34に従業員Bのアカウントが `terraform-provider-rediscloud` で同名ブランチを作成し2〜3秒で削除 |
| **2026/12/14 18:48:27** | 従業員Bのアカウントによるタグプッシュで `terraform-provider-rediscloud` v2.21.0のリリースワークフローが起動。18:48:47には従業員Aのアカウントが `RediSearch` へ初回の書き戻し（write-back）版ワークフローをプッシュ（未設定変数 `$BRANCH` の不具合あり） |
| **2026/12/14 18:50:37** | 従業員Aのアカウントが `redis/docs`、`redis/memtier_benchmark`（`Build` 環境ジョブ含む）、`redis/redis-benchmarks-specification`、`redis/vector-db-benchmark`（`build`・`staging` 環境ジョブ含む）へ16進ダンプ版をプッシュ |
| **2026/12/14 18:53:29** | 攻撃者がターゲットブランチ名をハードコードした修正版write-backワークフローを `RedisJSON` へ初回プッシュ。以降18:55〜18:59にかけて対象9リポジトリへ再投入 |
| **2026/12/14 18:56:04** | 従業員Bのアカウントが `terraform-provider-rediscloud` で2回目のブランチ作成・削除を実施。18:56:07に `github-actions[bot]` により `v2.21.0` が公開[[6]][ref-6] |
| **2026/12/14 18:57:12** | 従業員Bのアカウントが `terraform-provider-rediscloud` で3回目のブランチ作成・削除を実施（同秒に従業員Aのアカウントが `RedisTimeSeries` ブランチを作成）[[3]][ref-3] |
| **2026/12/14 19:00:19** | 従業員Aのアカウントが `vector-db-benchmark` で最後のブランチ削除を完了。同日中にRedis社は侵害されたGitHubトークンを失効[[1]][ref-1] |
| **2026/12/15** | Redis社がインシデント対象として把握した208リポジトリすべてでGitHub Actionsの無効化を確認 |
| **2026/12/16** | Aikido Securityが不正活動を特定してRedis社へ通知し、最初の公開レポートを発表[[2]][ref-2]。同日16:14 UTCにRedis社が公式発表を公開し、18:00 UTCにAPT/RPM署名鍵の刷新・AWS KMS移行および `packages.redis.io` の再署名完了を公表[[1]][ref-1] |
| **2026/12/17 23:26** | Redis社が**全ソフトウェアリリースの検証完了**を公表。Redis Open Source・Redis Software・Redis Cloud・モジュール・公式コンテナイメージ・クライアントライブラリ・`terraform-provider-rediscloud` v2.21.0（全13バイナリの再現ビルドによるバイト単位一致確認）のいずれも改ざん・不正公開はなく、ロールバックやバージョン固定・再インストールは不要と宣言[[1]][ref-1] |
| **2026/12/22 20:33** | Redis社が追加の影響顧客は確認されていない旨を更新。露出認証情報の悪用試行に対するアクセス制限を継続していること、および12月21日にRedis Cloudサインインへの自動パスワード推測攻撃を検知・遮断しログイン保護を強化したこと（顧客アカウント侵害の証拠なし）を公表 |

## 攻撃の手口と技術的分析

### 1. 初期侵入からCI/CD侵害・データ流出までの全体像

本事案は12月13日のテスト結果管理サービスへの侵入を起点とし、そこから取得した認証情報・GitHubトークンを用いて翌14日にCI/CDパイプラインおよびバックアップストレージへ被害が波及した構造になっている[[1]][ref-1]。

```mermaid
flowchart TD
    Init["12/13: テスト結果管理サービスへの侵入"] --> Creds["保存されていた認証情報・アクセスキーを取得"]
    Creds --> Backup["バックアップストレージへアクセス"]
    Backup --> DBLeak["エントリーレベルDB 26件 (8.4 MB) のバックアップ取得"]

    Creds --> GH["侵害GitHubトークン2件 (従業員A / 従業員B)"]
    GH --> Internal["Redis内部リポジトリ群"]
    Internal --> IntExec["ワークフロー実行・限定的な認証情報が露出 (公式確認)"]

    GH --> Public["公開9リポジトリ (RediSearch / RedisJSON / memtier_benchmark 等)"]
    Public --> PubPayload["27コミット投入 (16進ダンプ版 / 書き戻し版) 後にブランチ・履歴削除"]
    PubPayload --> EnvRisk["memtier_benchmark の Build 環境 (packages.redis.io 署名鍵) 等が標的"]

    GH --> TF["terraform-provider-rediscloud (従業員B)"]
    TF --> TFBranch["ブランチ作成・3秒以内削除を3回 (ワークフロー未投入)"]
```

従業員Bのアカウントが `terraform-provider-rediscloud` でブランチを作成・削除するにとどまりワークフローファイルをプッシュできなかった理由について、StepSecurityは「`workflow` 権限を持たないGitHubトークンはブランチ作成はできても `.github/workflows/` 配下へのプッシュができないため」という可能性を指摘している[[3]][ref-3]。

### 2. 投入されたGitHub Actionsワークフローの仕組み

攻撃者は `i27620-secret-audit-20261215` ブランチへの `push` イベントで起動する `.github/workflows/i27620-secret-audit.yml` を投入した。データ持ち出しは外部サーバーへ送信せず、GitHub上のジョブログまたはリポジトリ内ファイルへ出力する設計だった[[3]][ref-3]。

#### 手法1：公開ジョブログへの16進ダンプ（hex-dump版）

`redis/memtier_benchmark` へ投入されたワークフローは、環境指定なしの `repo` ジョブに加え、デプロイ環境 `Build` を指定する `e0` ジョブを含んでいた[[3]][ref-3]。

```yaml
name: i27620-secret-audit
on:
  push:
    branches:
      - i27620-secret-audit-20261215
permissions:
  contents: read
jobs:
  repo:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: dump
        shell: bash
        env:
          SJ: ${{ toJSON(secrets) }}
        run: |
          echo "I27620B_repo"
          printf '%s' "$SJ" | od -An -v -tx1 | tr -d ' \n' | fold -w 500
          echo ""
          echo "I27620E_repo"
  e0:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    environment: "Build"
    steps:
      - name: dump
        shell: bash
        env:
          SJ: ${{ toJSON(secrets) }}
        run: |
          echo "I27620B_e0"
          printf '%s' "$SJ" | od -An -v -tx1 | tr -d ' \n' | fold -w 500
          echo ""
          echo "I27620E_e0"
```

`${{ toJSON(secrets) }}` でジョブから参照可能なすべてのシークレットをJSON文字列として取得し、`od -An -v -tx1` で16進表記に変換して出力している。GitHub Actionsは登録済みシークレットの平文出力を自動で `***` にマスキングするが、16進エンコードによりマスキングを回避できる[[3]][ref-3]。

#### 手法2：リポジトリへの書き戻し（write-back版）

18:48 UTC以降の17コミットでは `permissions: contents: write` を要求し、`${{ toJSON(secrets) }}` をBase64エンコードしたうえで `github.token` を使ってGitHub Contents API（`PUT /repos/.../contents/i27620-secret-dump-<run_id>-<job>.txt`）経由で同じブランチへコミットする方式へ切り替えた。最初の2回は未設定変数 `$BRANCH` を指定する不具合があったが、18:53 UTCにブランチ名をハードコードした修正版へ更新して再投入している[[3]][ref-3]。

### 3. `packages.redis.io` 署名鍵への波及構造と削除証跡

StepSecurityの分析により、本事案が単なるベンチマークツールやモジュールの問題にとどまらず、Linuxパッケージ配布基盤全体のリスクへ直結した構造的要因が明らかになっている[[3]][ref-3]。

1. **`memtier_benchmark` の `Build` 環境に保護設定がなかった**: 12月8日の `memtier_benchmark` 2.6.2 リリース実行ログから、`Build` 環境（GitHubの環境名は大文字・小文字を区別しないため `build` と同一）のジョブが `APT_SIGNING_KEY`（フィンガープリント `5431 8FA4 052D 1E61 A6B6 F7BB 5F43 49D6 BF53 AA0C`）をインポートし、`redis-server` 本体も配布している `packages.redis.io` の `InRelease` ファイルへ署名していたことが確認された。この `Build` 環境にはブランチ制限も必須レビュアー設定もなかったため、攻撃者が作成した使い捨てブランチのジョブからそのままアクセス可能な状態だった。
2. **対照的な `vector-db-benchmark` の `build` 環境**: 一方、`vector-db-benchmark` の `build` 環境には `master` およびリリースタグのみを許可するブランチ規則が設定されていたため、使い捨てブランチからのジョブ実行はブロックされた（ただしレビュアー設定自体は侵害アカウント本人が唯一のレビュアーかつ自己レビュー許可であり機能していなかった）。
3. **残存した実行記録 `#5` による削除の裏付け**: リポジトリ単位の実行一覧（`/actions/runs`）には不正ワークフローの履歴が表示されないが、RediSearchのワークフロー単位のAPI（`/actions/workflows/454051836/runs`）には18:55:45 UTCに作成された実行 `#5`（`action_required`）が残存していた。実行番号は連番で増加するため、`#1`〜`#4` が実際に作成された後に削除されたことが裏付けられている。

## ユーザー・運用者が今すぐ取るべき対策

:::message alert
**重要**: `packages.redis.io` からRedisをインストール・更新している環境では、Redis社による署名鍵の刷新に伴い旧鍵での署名検証が失敗するようになる。APT/RPMの署名検証は無効化せず、必ず公式手順に従って旧鍵を削除し新しい署名鍵へ入れ替えること[[1]][ref-1]。また、Redis社のリリース検証が完了するまでは自動アップグレードを停止し、2026年12月14日以前のバージョンへ固定することが推奨される[[2]][ref-2]。
:::

### 1. `packages.redis.io` 利用者：APT / RPM 署名鍵の入れ替え

Redis社は2026年12月16日 18:00 UTCの更新で従来のパッケージ署名鍵を廃止し、APT用・RPM用の鍵を分離して `packages.redis.io` を再署名した[[1]][ref-1]。次回のインストール・更新前に、以下の手順で鍵を入れ替える必要がある。

#### Debian / Ubuntu（APT）の場合

旧署名鍵（`54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C`）が配置されているパスを確認する[[4]][ref-4]：

```bash
for f in /usr/share/keyrings/* /etc/apt/keyrings/* /etc/apt/trusted.gpg /etc/apt/trusted.gpg.d/*; do
  gpg --show-keys "$f" 2>/dev/null | grep -q 54318FA4052D1E61A6B6F7BB5F4349D6BF53AA0C && echo "$f"
done
```

新しいAPT署名鍵（`https://packages.redis.io/keys/deb`）を取得してキーリングを上書き更新する[[4]][ref-4]：

```bash
curl -fsSL https://packages.redis.io/keys/deb | sudo gpg --dearmor --yes -o /usr/share/keyrings/redis-archive-keyring.gpg
sudo chmod 644 /usr/share/keyrings/redis-archive-keyring.gpg
sudo apt-get update
```

#### Rocky Linux / AlmaLinux（RPM）の場合

旧署名鍵（`gpg-pubkey-bf53aa0c`）を削除する[[5]][ref-5]：

```bash
sudo rpm -e gpg-pubkey-bf53aa0c
sudo rm -f /etc/pki/rpm-gpg/redis-archive-keyring.gpg
```

新しいRPM署名鍵（`https://packages.redis.io/keys/rpm`）を取得・確認してインポートする[[5]][ref-5]：

```bash
curl -fsSL https://packages.redis.io/keys/rpm -o /tmp/redis-rpm.asc
gpg --show-keys /tmp/redis-rpm.asc
sudo rpm --import /tmp/redis-rpm.asc
```

あわせて `/etc/yum.repos.d/redis.repo` の `gpgkey` が `https://packages.redis.io/keys/rpm` を指すよう更新し、`gpgcheck=1` を維持する[[5]][ref-5]。

### 2. 自動アップグレードの停止とバージョン・ダイジェスト固定

Redis社のリリース検証が完了するまで、Redisパッケージ、コンテナイメージ（Redis 8、Redis Stack等）、Helmチャート、およびTerraformプロバイダー（`RedisLabs/rediscloud`）の自動アップグレードを停止し、**2026年12月14日より前に公開されたバージョンへ固定**する[[2]][ref-2]。

- コンテナイメージはタグ指定ではなくダイジェスト（`@sha256:...`）で固定する[[3]][ref-3]。
- 固定したバージョンを変更する前や、2026年12月14日以降にRedis Softwareをインストール・更新した場合は、利用中のコンポーネント種別・現在バージョン・移行先バージョンを添えてRedis Supportへ問い合わせることが案内されている[[1]][ref-1]。

### 3. 稼働中資産の棚卸しとバックアップ確認

2026年12月14日以降に導入または更新されたRedis関連コンポーネントがないか、バージョン・ダイジェスト・ハッシュ値を確認・記録する[[2]][ref-2]。

Docker環境で稼働中のRedis系イメージとダイジェストを確認する例：

```bash
docker images --digests | grep -iE 'redis|redis-stack'
```

Terraformで `rediscloud` プロバイダーのバージョンとロック状態を確認する例：

```bash
grep -A 5 'RedisLabs/rediscloud' .terraform.lock.hcl
```

Rustプロジェクトで `jsonpath_rs` や `redis-module` への依存を確認する例：

```bash
cargo tree -p jsonpath_rs
```

Redis Cloudのバックアップ状態を確認したい場合は、サブスクリプションIDとデータベースIDを添えてRedis Supportへ連絡するよう案内されている[[1]][ref-1]。

### 4. CI/CD運用者への教訓（再発防止策）

本事案の分析から、GitHub Actionsを利用するすべての組織が点検すべき設計上の教訓として以下が挙げられる[[3]][ref-3]。

- **デプロイ環境の保護設定を必須化する**: 署名鍵や公開トークンを保持するEnvironmentには、必ず許可ブランチ／タグ規則と必須レビュアーを設定し、自己レビュー禁止（Prevent self-review）を有効にする。
- **公開用認証情報をリポジトリ・Organizationシークレットから排除する**: 環境外に置かれたシークレットは使い捨てブランチの新規ワークフローからでも読み取れるため、OIDC連携やAWS KMSなど秘密鍵をCIランナーへ渡さない構成へ移行する。
- **他ビルドから参照されるGitタグを保護する**: 今回の事案で既存タグの移動・削除自体は確認されていないが、外部のビルドやDockerイメージ生成がGitタグを参照するリポジトリでは、書き込み権限の侵害時にタグの付け替えで改ざんコードを取り込まれるリスクを防ぐため、タグの移動・削除を防ぐルールセットを適用する。
- **ワークフロー単位の監視と監査ログの外部保存**: リポジトリ単位の実行一覧に出ない実行履歴や `workflows.delete_workflow_run` イベントを検知し、GitHub Enterprise Cloudの監査ログにおけるGitイベントの保持期間（7日間）経過による失効を防ぐため、監査ログの外部エクスポート・ストリーミングを設定する。

## 参考資料・出典一覧

1. [Redis Blog - Security Incident: Update on Redis development systems and software releases][ref-1]
2. [Aikido Security - Compromised Redis CI/CD environment puts Redis Stack users at risk][ref-2]
3. [StepSecurity - Redis CI Compromise: Secret-Dumping Workflows Pushed From Two Engineer Accounts][ref-3]
4. [Redis Docs - Install Redis on Linux (APT instructions)][ref-4]
5. [Redis Docs - Install Redis on Linux (RPM instructions)][ref-5]
6. [GitHub - RedisLabs/terraform-provider-rediscloud Release v2.21.0][ref-6]
7. [crates.io API - jsonpath_rs][ref-7]
8. [GitHub - redis/redis Releases][ref-8]

## 更新履歴

- **2026年12月17日**: 初版公開
- **2026年12月26日**: Redis社公式発表の12月17日更新（全ソフトウェアリリースの検証完了・改ざんなしの安全宣言、`terraform-provider-rediscloud` v2.21.0の再現ビルドによるクリーン確定、ロールバック・バージョン固定不要の明記）および12月22日更新（追加影響なし、露出認証情報の悪用試行制限、12月21日のRedis Cloudサインインへの自動パスワード推測攻撃遮断）を追記

[ref-1]: https://redis.io/blog/security-incident-redis-development-systems-122026/
[ref-2]: https://www.aikido.dev/blog/redis-github-accounts-compromised
[ref-3]: https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline
[ref-4]: https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/
[ref-5]: https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/
[ref-6]: https://github.com/RedisLabs/terraform-provider-rediscloud/releases/tag/v2.21.0
[ref-7]: https://crates.io/api/v1/crates/jsonpath_rs
[ref-8]: https://github.com/redis/redis/releases
