---
title: "【2026年12月】NSAのPQC移行加速勧告と各社動向・対応状況・設定手順"
emoji: "🔐"
type: "tech"
topics: ["security", "pqc", "tls", "cryptography", "openssl"]
published: true
---

:::message
本記事は 2026年12月7日 時点の公開情報をもとに執筆している。各クラウドサービスやブラウザのロードマップ、標準化動向は今後も更新される可能性があるため、最新情報は各提供元の公式ドキュメントを確認してほしい。
:::

## 概要

2026年12月2日、ホワイトハウス国家サイバー長官室（ONCD）、米国国家安全保障局（NSA）、およびCISAは、官民のデジタルインフラにおける耐量子計算機暗号（PQC: Post-Quantum Cryptography）への移行とセキュリティ強化を迅速に進めるよう求める共同声明を発表した[[1]][ref-1]。その背景には、従来の量子コンピュータによる将来的な脅威（Harvest Now, Decrypt Later: HNDL）に加え、最先端AIモデルの評価過程で現行の公開鍵暗号に関する数学的弱点が見出され、暗号解読研究の進度が想定以上に早まっているという事情がある[[3]][ref-3]。

本記事では、この勧告を起点とした各社の対応動向、2026年のAIを用いた暗号解読研究のタイムライン、主要クラウド・ブラウザ・OSS・プログラミング言語におけるPQC対応状況、および現場で今すぐ実施できる主要ソフトウェア（Nginx、Apache、OpenSSL、OpenSSH）の設定手順を整理する。

- **政府・業界の認識**: 米国政府およびAnthropic・OpenAIは、今回の発見が広く運用中の暗号に対する「差し迫った広範な脅威ではない」と説明しており、NISTのPQC標準（ML-KEM、ML-DSA、SLH-DSA）は影響を受けない[[3]][ref-3]
- **最優先の期限**: Google ChromeとMicrosoft Edge（WebView2を含む）は、**2027年3月15日**以降、証明書チェーン内の認証局（CA）にECDSA P-256鍵を含むTLS証明書の信頼を停止する方針を発表した[[4]][ref-4][[5]][ref-5]
- **今すぐ取るべき行動**: ①自サイトの証明書チェーンにECDSA P-256のCA鍵が含まれていないか確認し、該当する場合は2027年3月15日までにP-384やRSA-3072以上のCAへ切り替えること、②Webサーバー・ロードバランサー・SSHでハイブリッドPQC鍵交換（`X25519MLKEM768` / `mlkem768x25519-sha256`）を有効化すること

---

## NSAの勧告と各社の動き

2026年12月初旬の一連の発表は、AI研究所による非公開報告、米国政府の勧告、主要テック企業の共同声明、そしてブラウザベンダーによる具体的な非推奨化方針が数日のうちに連鎖する形で展開された。

```mermaid
flowchart TD
    A["AIモデルの評価で現行暗号の数学的弱点を発見（Anthropic・OpenAIが米政府へ報告）"] --> B["2026年12月2日: 米国政府（NSA/CISA/ONCD）がPQC移行の即時加速を勧告"]
    B --> C["2026年12月2日: 主要テック企業9社が共同声明でNIST PQC移行加速を支持"]
    B --> D["2026年12月3日: NISTがPQC標準の安全性を再確認し廃止期限前倒しを予告"]
    B --> E["2026年12月3日〜4日: Chrome・Edgeが2027年3月15日にP-256 CA信頼停止を発表"]
    B --> F["2026年12月3日〜5日: Cloudflare（2027年末）・AI2社（2027年前半）が移行を前倒し"]
```

### 主要テック企業9社の共同声明

2026年12月2日、米国政府の勧告発表に呼応し、**Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle**の9社が連名で共同声明を公表した[[6]][ref-6]。

声明は極めて簡潔であり、以下の趣旨を表明している。

- 米国国立標準技術研究所（NIST）のPQC標準アルゴリズムへの移行と、可能な限り早期の移行加速を求める米国政府のガイダンスを強く支持する
- インターネット全体でこの移行を実現するため、各組織および政府を支援する取り組みを進める[[6]][ref-6]

クラウドインフラ、OS・ブラウザ、主要AI開発企業が競合の垣根を越えて同一文面の声明を同日に発出した点は、PQC移行が長期的な計画段階から即時の実行段階へ移ったことを示している。

### 「差し迫った広範な脅威はない」という説明と各機関の温度感

米国政府（NSA、CISA、ONCD）の共同声明では、今回の新たな発見は「現在使用されている一部の暗号の安全性に影響を与える」としつつも、現時点の評価として「差し迫った広範な脅威をもたらすものではない（do not present an immediate and widespread threat）」と説明している[[1]][ref-1]。

同様に、12月5日に共同声明を発表したAnthropicおよびOpenAIも、未公開モデルのテスト中に個別に発見した弱点は「基礎となる数学にもともと存在していたもの」であり、NISTのPQC標準には影響せず、一般に対する差し迫った脅威ではないと明言した[[3]][ref-3]。NISTも12月3日の声明で、NIST PQC標準の安全性に対する信頼を維持しつつ、量子コンピュータに脆弱な既存暗号標準の廃止タイムラインをより前倒しした形へ近く改定する方針を示した[[7]][ref-7]。

一方で、ブラウザベンダーであるMozillaは12月3日の公式ブログにおいて、米国政府の「差し迫った広範な脅威ではない」という表現に対し、暗号工学チームとしての現実的なリスク評価を述べている。Mozillaは発見の詳細を開示されていないと前置きしつつも、「広く普及している少なくとも1つの公開鍵暗号方式に対する古典的な暗号解読において大きな進展があった」と理解しており、潤沢な計算資源を持つ国家レベルの攻撃者の手に届けば、高価値ターゲットに対する「差し迫っているが限定的な脅威（immediate but narrow threat）」になり得ると想定して対策を前倒しする判断を下した[[8]][ref-8]。

### Chrome・EdgeによるECDSA P-256 CA証明書の拒否方針

実運用上の最も直接的な影響となるのが、主要ブラウザによる証明書チェーンの検証ポリシー変更である。

- **Google Chrome**（12月3日発表）: **2027年3月15日**より、証明書チェーン内の認証局（ルートCA、中間CA、クロス署名を含むCA証明書）にECDSA P-256（`secp256r1`）鍵を使用するTLSサーバー証明書の信頼を停止する方針を発表した。期日以降、該当する証明書チェーンを用いるWebサイトにアクセスしたユーザーには、証明書エラー警告が表示される。Chromeセキュリティチームはすべての対象CAに連絡済みであるとし、サイト運営者に対してCNSA 1.0準拠のCAへの切り替え、サーバー自身の鍵のP-256からの移行、および`X25519MLKEM768`の導入を推奨している[[4]][ref-4]
- **Microsoft Edge**（12月4日発表）: Chromeと歩調を合わせ、**2027年3月15日**までにECDSA P-256鍵を用いるCAに連鎖するサイト証明書の信頼を停止し、証明書エラー警告を表示する方針を発表した。この変更はMicrosoft Edge本体だけでなく、**Microsoft WebView2**を利用するアプリケーションにも適用される[[5]][ref-5]

なお、この2027年3月15日の信頼停止措置の対象は**証明書チェーン上のCA鍵**であり、リーフ証明書（Webサイト自身のサーバー証明書）の鍵自体は直ちにブロック対象とはされないものの、Google・Microsoftともにサーバー自身の鍵もP-256から移行するよう強く推奨している[[4]][ref-4][[5]][ref-5]。

### インフラ・AI各社による移行期限の前倒し

- **Cloudflare**（12月3日発表）: 「Project Quantum Leap」を発表し、自社インフラおよび全製品の完全なPQC移行完了目標を従来の2029年から2年前倒しし、**2027年末**とした。Cloudflareエッジへの人間によるブラウザ接続の約73%はすでにハイブリッドPQC鍵交換で暗号化されているが、2027年に向けてMerkle Tree Certificates（MTCs）によるPQC認証や内部システム・ベンダー連携の完全移行を完了させる計画である[[2]][ref-2]
- **Anthropic・OpenAI**（12月5日発表）: 自社システムのPQC移行計画を数年先から**2027年前半**へ大幅に前倒しし、重要システムについてはさらに早期に完了させると表明した[[3]][ref-3]

---

## 最近のAIを用いた暗号解読の動き（2026年タイムライン）

2026年に入り、最先端AIモデルは単なるコード生成ツールから、暗号アルゴリズムの実装最適化や数学的証明の探索を行う研究ツールへと進化した。2026年12月のNSA勧告に至るまでのAIと暗号解読に関する主な動きは以下の通りである。

| 時期 | 事象 | 技術的実態と現行暗号への影響 |
| :--- | :--- | :--- |
| **2026年7月** | NIST追加デジタル署名標準化候補「HAWK」の取り下げ | Anthropicが格子ベース署名候補HAWKに脆弱性を発見したことで、候補から取り下げられた[[9]][ref-9]。標準化プロセスにおけるAI活用の具体例となった |
| **2026年9月** | AI支援エンジニアリングによるRSA-896の素因数分解 | 従来の一般数体ふるい法（GNFS）の実装・GPUクラスタ最適化をAI支援で高速化し、RSA-896（270桁）の素因数分解を達成。新しい数学的ブレークスルーではなく、標準的なRSA-2048の解読は依然として計算量的に到達不能だが、レガシー鍵（RSA-1024等）のリスク評価を早めた |
| **2026年11月下旬** | 「AIがRSA-2048を破った」との噂の拡散 | SNS等でフロンティアAIがRSA-2048を完全に解読したとの憶測が拡散。実際にはRSA-2048に対する実用的な多項式時間アルゴリズムは示されておらず、誤情報であった |
| **2026年11月30日** | Anthropicによる格子暗号論文4本とLean 4形式証明の公開 | 未公開研究モデルが発見したモジュール格子等に対する準多項式量子アルゴリズムを発表。ただしNIST標準のML-KEM / ML-DSA（環次数 $n = 256$）に対しては $2^{1000}$ を超える量子演算を要する「銀河アルゴリズム（galactic algorithm）」であり、既知攻撃より大幅に遅く実用的脅威はない。併せて公開された他3本の論文は、非構造化格子（LWE/SIS）の理論的基盤をむしろ強化する内容であった[[9]][ref-9] |
| **2026年12月2日** | 米国政府（NSA/CISA/ONCD）のPQC移行加速勧告とテック9社共同声明 | AI研究の進展による既存暗号への影響を踏まえ、PQC移行の即時加速を要請[[1]][ref-1][[6]][ref-6] |
| **2026年12月3日** | NIST声明、Cloudflare・Chrome・Firefoxの移行加速発表 | NISTはPQC標準の安全性を再確認しつつ既存暗号の廃止タイムライン前倒しを予告[[7]][ref-7]。Chromeは2027年3月のP-256 CA拒否を発表[[4]][ref-4] |
| **2026年12月4日** | Microsoft EdgeのP-256 CA拒否発表 | EdgeおよびWebView2も2027年3月15日にP-256 CAを信頼停止すると発表[[5]][ref-5] |
| **2026年12月5日** | Anthropic・OpenAI共同声明 | 未公開モデルの評価過程で現行インターネット暗号の基礎数学に既存の弱点を個別発見し、米政府に報告していたことを公表。11月30日の格子暗号論文とは無関係であり、NIST PQC標準には影響しないと明言[[3]][ref-3] |

:::message
**11月30日の格子暗号論文と12月2日〜5日の勧告の切り分け**: Anthropicの11月30日の論文（格子暗号に対する準多項式量子アルゴリズム）と、12月2日のNSA勧告の引き金となった未公開モデルによる発見（現行の古典暗号に関する数学的弱点）は**別個の事案**である。Anthropic・OpenAIの共同声明でも両者は無関係であると明確に切り分けられている[[3]][ref-3]。また、格子暗号論文についてもPQShieldやCloudflare等の独立評価により、ML-KEMおよびML-DSAの実運用パラメータには影響しないことが確認されている[[9]][ref-9][[10]][ref-10]。
:::

---

## 本記事で扱う主なPQC用語

以降の対応状況および設定手順で頻出する主要アルゴリズム・方式の概要は以下の通りである。

| 用語 | 役割・標準 | 概要 |
| :--- | :--- | :--- |
| **ハイブリッドPQC鍵交換** | 通信の秘匿性（例: `X25519MLKEM768`） | 従来の古典暗号（`X25519` 等）と耐量子暗号（`ML-KEM-768` 等）を同時に用いて共通鍵を合意する方式。どちらか一方に未知の弱点が見つかっても安全性を維持できるため、PQC移行期の標準となっている |
| **ML-KEM** | 鍵カプセル化 / 鍵共有（NIST FIPS 203） | 格子暗号（Module-LWE問題）に基づく耐量子鍵共有アルゴリズム（旧称: CRYSTALS-Kyber）。従来のECDHの置き換え対象であり、`ML-KEM-512` / `768`（Web標準） / `1024`（CNSA 2.0向け）の3段階がある |
| **ML-DSA** | デジタル署名（NIST FIPS 204） | 格子暗号（Module-LWE / Module-SIS問題）に基づく耐量子デジタル署名アルゴリズム（旧称: CRYSTALS-Dilithium）。従来のRSA署名・ECDSAの置き換え対象であり、`ML-DSA-44` / `65` / `87` がある |
| **Merkle Tree Certificates**（MTCs） | Web PKI向けの耐量子証明書形式 | 多数の証明書をハッシュ木（マークルツリー）にまとめ、個別のTLS接続時には軽量なハッシュ経路（包含証明）のみを送信する方式。PQC署名のサイズ肥大化によるTLSハンドシェイクの遅延を抑えつつ耐量子認証を実現する |

---

## PQCの対応状況

Web通信におけるPQC移行は、「通信の秘匿性（鍵交換）」と「通信相手の認証（証明書・デジタル署名）」の2段階で進んでいる。

- **第1段階：通信の秘匿性**（鍵交換）: 現在の暗号化通信を傍受・保存しておき将来復号するHarvest Now, Decrypt Later（HNDL）攻撃への対策が最優先とされてきた。すでに主要ブラウザ、主要クラウド、OpenSSL 3.5、OpenSSH 10.0などで `X25519MLKEM768` や `mlkem768x25519-sha256` といったハイブリッドPQC鍵交換が実用段階に達している。
- **第2段階：通信相手の認証**（証明書・デジタル署名）: なりすましや署名偽造を防ぐ認証層は、当面の暫定策として2027年3月までにECDSA P-256 CAからP-384やRSA-3072以上へ移行しつつ、本格的なPQC認証としてMerkle Tree Certificates（MTCs）やML-DSAの導入を進めるフェーズに入っている。

なお、TLS 1.3では接続ごとに使い捨ての鍵ペアを生成する「鍵交換」と、サーバー証明書による「認証」が分離されている。そのため、第1段階のハイブリッドPQC鍵交換（`X25519MLKEM768`）は**既存のRSA証明書やECDSA証明書をそのまま利用でき、証明書の再発行なしで有効化できる**。2027年3月15日までに証明書の差し替えが必要となるのは、あくまで第2段階の認証側（証明書チェーン内のCAにECDSA P-256鍵が使われている場合）に限られる。

### クラウドサービスの対応状況

主要クラウドおよびCDN事業者（Cloudflare、AWS、Microsoft Azure、Google Cloud）における主なサービスのPQC対応状況は以下の通りである。

| プロバイダー | 対象サービス・領域 | 対応アルゴリズム・方式 | 対応状況・補足 |
| :--- | :--- | :--- | :--- |
| **Cloudflare** | エッジTLS（Webサイト / API） | ハイブリッドPQC鍵交換 | **GA**（既定有効）。TLS 1.3で `X25519MLKEM768` を使用。ブラウザ経由トラフィックの約73%がPQC暗号化済み[[2]][ref-2] |
| **Cloudflare** | オリジンTLS / Workers外向き通信 | ハイブリッドPQC鍵交換、ML-DSA | **GA**。オリジン間通信で `X25519MLKEM768` に対応。Custom Origin Trust StoreおよびAuthenticated Origin PullsでML-DSA証明書を利用可能[[11]][ref-11] |
| **Cloudflare** | Zero Trust（WARP / Cloudflare Tunnel） | ハイブリッドPQC鍵交換 | **GA**。WARPはMASQUEプロトコル経由、Tunnel（`cloudflared`）はQUIC経由で対応（HTTP/2は非対応） |
| **Cloudflare** | Web PKI証明書（MTCs） | Merkle Tree Certificates | **展開中**。Project Quantum Leapにより2027年末までに全製品・インフラの完全移行を計画 |
| **AWS** | 基盤暗号ライブラリ（AWS-LC） | ML-KEM、ML-DSA | **GA**。オープンソース暗号モジュールとして初めてML-KEMを含むFIPS 140-3検証を取得[[12]][ref-12] |
| **AWS** | CloudFront / S3 / IAM / API Gateway | ハイブリッドPQC鍵交換 | **GA**。主要パブリックエンドポイントでECDHとML-KEMを組み合わせたハイブリッド鍵交換を展開済み |
| **AWS** | AWS KMS | ML-KEM、ML-DSA | **GA**。2026年10月にML-KEM（512 / 768 / 1024）の鍵カプセル化を正式サポート[[13]][ref-13]。ML-DSA署名鍵にも対応 |
| **AWS** | AWS Private CA | ML-DSA | **GA**。耐量子ルート・デジタル署名に対応 |
| **Microsoft Azure** | 全般（Quantum Safe Program / SFI） | 暗号アジリティ・PQC移行全般 | **移行加速中**。Quantum Safe Program（QSP）の製品・サービス移行目標を2029年へ前倒しし、Secure Future Initiative（SFI）にPQC要件を統合[[14]][ref-14] |
| **Microsoft Azure** | ネットワーク / TLS | ハイブリッドPQC鍵交換 | **順次展開**。重要エンドポイントでのTLS 1.3既定化を基盤とし、ハイブリッドPQC鍵交換の展開を推進 |
| **Microsoft Azure** | Azure Key Vault / Managed HSM | 対称鍵ラップ（AES-256） | **段階的移行中**。ネイティブPQC鍵タイプの展開に先立ち、HSM保護下の対称鍵（`oct-HSM`）によるデータ鍵保護や暗号アジリティ設計を推奨[[15]][ref-15] |
| **Google Cloud (GCP)** | Cloud Load Balancing / Googleエッジ | ハイブリッドPQC鍵交換 | **GA**（既定有効）。TLS 1.3で `X25519MLKEM768` を使用。Cloud Load Balancing、Workspace（Gmail SMTP含む）、Android・Chrome間で転送中PQC保護を提供[[16]][ref-16] |
| **Google Cloud (GCP)** | Cloud KMS / Cloud VPN / Tink | ML-KEM、PQC署名 | **提供中・拡充中**。Cloud VPNでML-KEM-1024構成が可能。Google TinkによりPQC署名移行を通常の鍵ローテーションとして扱う構成を提供 |
| **Google Cloud (GCP)** | Google Trust Services（GTS） | ML-DSA | **GA**。2026年12月7日の週よりACMEアカウント鍵としてML-DSA（44 / 65 / 87）を本番受付開始（発行証明書自体のPQC化は別トラックで推進）[[17]][ref-17] |

### ブラウザの対応状況と既存暗号の除外・格下げ動向

主要4ブラウザは、いずれもTLS 1.3におけるハイブリッドPQC鍵交換（`X25519MLKEM768`）を標準で有効化している。2026年12月の勧告を受けて注目すべき点は、**P-256など既存の古典暗号の除外・優先度引き下げ**と、**Merkle Tree Certificates（MTCs）によるPQC認証の導入**である。

| ブラウザ | ハイブリッド鍵交換（`X25519MLKEM768`） | 既存暗号の除外・格下げの動き | PQC認証（証明書）の動向 |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | 既定有効 | **2027年3月15日**以降、ECDSA P-256鍵を持つCA証明書を含むチェーンを信頼停止（証明書エラー警告） | Merkle Tree Certificates（MTCs）の相互運用テストを実施中。2027年初頭の提供を目指す[[4]][ref-4] |
| **Microsoft Edge** | 既定有効 | **2027年3月15日**までにECDSA P-256 CAに連鎖する証明書の信頼を停止（WebView2含む） | Microsoft Trusted Root Programと連携し、2027年初頭のMTCs対応を計画[[5]][ref-5] |
| **Mozilla Firefox** | 既定有効（2024年10月〜、TLSハンドシェイクの52%が保護済み） | ハイブリッドPQ非対応サーバー接続時のフォールバック鍵交換で**P-384をX25519およびP-256より上位へ引き上げ**。Web PKIでのP-256脱却もCAと調整中 | プライベートPKI向けのTLS PQC認証を実装済み。Web向けにはMTCsを採用予定[[8]][ref-8] |
| **Apple Safari** | 既定有効（iOS 26 / iPadOS 26 / macOS Tahoe 26 / visionOS 26以降のOSネットワークスタック）[[18]][ref-18] | P-256 CA拒否の個別期日は執筆時点で公式未公表（Appleはテック9社共同声明に参加）[[6]][ref-6] | OS組み込みの`URLSession` / `Network.framework`単位でPQC対応を推進 |

### OpenSSL・OpenSSHの対応状況

サーバーインフラの要となるOpenSSLとOpenSSHは、すでに標準構成でPQCを利用できるバージョンが提供されている。

| ソフトウェア | バージョン | PQC対応内容・デフォルト挙動 |
| :--- | :--- | :--- |
| **OpenSSL** | **3.5 LTS**（2025年4月8日リリース、2030年4月までサポート） | **ML-KEM、ML-DSA、SLH-DSA** をネイティブ実装。複数TLS KeyShare送信および `no-tls-deprecated-ec` ビルドオプションを追加[[19]][ref-19]。TLS 1.3のハイブリッド鍵交換（`X25519MLKEM768`）にも対応 |
| **OpenSSH** | **9.0**（2022年） | ハイブリッド鍵交換 `sntrup761x25519-sha512` を導入 |
| **OpenSSH** | **9.9**（2024年9月） | NIST標準のML-KEM-768とX25519を組み合わせた **`mlkem768x25519-sha256`** をデフォルト利用可能アルゴリズムとして追加[[20]][ref-20] |
| **OpenSSH** | **10.0**（2025年4月9日リリース） | **`mlkem768x25519-sha256`** をデフォルトの鍵交換方式に昇格。あわせて脆弱なDSA署名を完全削除し、`sshd` で有限体（modp）Diffie-Hellman鍵交換をデフォルト無効化[[21]][ref-21] |

### 主要プログラミング言語のライブラリ対応状況

アプリケーション開発で使われる主要言語エコシステムでも、標準ライブラリや定番パッケージへのPQC統合が進んでいる。

| 言語 | 主要ライブラリ / ランタイム | 対応アルゴリズム・特徴 |
| :--- | :--- | :--- |
| **Go** | 標準ライブラリ `crypto/mlkem`、`crypto/tls` | FIPS 203準拠の `crypto/mlkem` パッケージを標準搭載[[22]][ref-22]。`crypto/tls` でもハイブリッド鍵交換（`X25519MLKEM768`）に対応 |
| **Java / OpenJDK** | OpenJDK 24〜（JEP 496 / JEP 497）、Bouncy Castle | JEP 496（ML-KEM）およびJEP 497（ML-DSA）により、`javax.crypto` / `java.security` の標準JCA/JCE APIでML-KEMおよびML-DSAを利用可能[[23]][ref-23][[24]][ref-24] |
| **Node.js** | 組み込み `node:crypto`、`node:tls` | `node:crypto` で `ml-kem-512` / `768` / `1024` および `ml-dsa-44` / `65` / `87` をネイティブサポート[[25]][ref-25]。OpenSSL 3.5+ 同梱版では `node:tls` でのハイブリッド鍵交換にも対応 |
| **Python** | `pyca/cryptography`（47.x〜） | `cryptography.hazmat.primitives.asymmetric.mldsa` 等のネイティブAPIを通じてML-DSA等のPQCプリミティブを提供[[26]][ref-26] |
| **Rust** | `rustls`（`aws-lc-rs` プロバイダー） | `rustls` は `aws-lc-rs` 暗号プロバイダーと組み合わせて耐量子鍵交換をサポート[[27]][ref-27] |

#### ライブラリを利用する際の注意点

PQC対応ライブラリをアプリケーションへ組み込む際には、古典暗号にはなかった実装・運用上の落とし穴に注意する必要がある。

:::message alert
**ライブラリ移行時の主要リスク**: 古いハードニング設定のまま `CurvePreferences` や暗号グループリストを手動で固定していると、ランタイムやOpenSSLを最新化してもPQCハイブリッド鍵交換が暗黙的に無効化される。また、ハイブリッドPQC鍵交換の導入によりTLS ClientHelloメッセージが大きくなるため、大きなClientHelloを正しく読み取れない古いTLS実装のレガシーサーバーへの接続が失敗する場合がある[[18]][ref-18]。
:::

1. **ハイブリッド方式の原則を守る**: TLS等の通信経路では、単独のML-KEMではなく `X25519MLKEM768` のような古典暗号＋PQCのハイブリッド方式を選択する。万一PQC側に未知の弱点が見つかっても古典暗号の安全性が維持され、逆に古典暗号が破られてもPQC側で保護される[[9]][ref-9]。
2. **鍵・署名・暗号文サイズの増大を見積もる**: PQCは古典暗号に比べてデータサイズが大幅に増大する。鍵共有ではX25519の公開鍵が32バイトであるのに対し、ML-KEM-768は公開鍵1,184バイト・暗号文1,088バイトに達する。デジタル署名ではさらに顕著であり、ECDSA（P-256）の署名が64バイトであるのに対し、ML-DSA-65は署名3,309バイト（公開鍵1,952バイト）、ML-DSA-87は署名4,627バイトとなる。このため、以下のような上限への影響を事前に検証する必要がある。
   - **JWTとHTTPヘッダー**: ML-DSA署名をJWTに用いるとBase64URLエンコード後に署名だけで約4.4KB〜6.2KBとなるため、`Authorization` ヘッダーや `Cookie`（ブラウザの1 Cookieあたり約4KB上限、Nginx／Apache等の既定8KBヘッダー上限）に収まらず `431 Request Header Fields Too Large` 等が発生する可能性がある
   - **データベースのカラム長**: TLSの一時鍵ではなく、アプリ層で保存するユーザー／デバイスの公開鍵・JWK、エンベロープ暗号化でML-KEMによりラップしたデータ暗号化鍵（暗号文）、監査ログや契約証跡のML-DSA署名データなどが、既存の `VARCHAR` 等のカラム長上限を超えないか確認が必要である
   - **ネットワーク・ハードウェア制限**: UDPベースプロトコル（QUIC / DTLS / DNS）のMTU上限や、HSMのメモリ・オブジェクトサイズ制限への影響も検証しておく必要がある
3. **明示的な曲線リストの上書きを点検する**: Goの `tls.Config.CurvePreferences`、Node.jsの `ecdhCurve`、Nginxの `ssl_ecdh_curve` などに過去の推奨設定（例: `X25519:P-256`）が残っていると、デフォルト有効の `X25519MLKEM768` が除外されてしまう。明示指定する場合は先頭に `X25519MLKEM768` を追加するか、特別な理由がなければデフォルトに委ねる。
4. **パラメータセットの選択基準を明確化する**: 一般的な商用Webトラフィックの標準は **ML-KEM-768**（NISTセキュリティカテゴリ3）だが、米国政府・防衛関連のCNSA 2.0要件を満たす必要があるシステムでは **ML-KEM-1024**（カテゴリ5）や **ML-DSA-87** が要求される。アルゴリズム名をコードにハードコードせず設定から差し替えられる「暗号アジリティ（Crypto-Agility）」を確保することが重要である[[14]][ref-14]。

---

## 各ソフトウェアの設定方法と確認手順

ここでは、OpenSSL 3.5+ および OpenSSH 9.9 / 10.0+ を前提とした、実運用サーバー向けのPQC設定例と検証コマンドを示す。

### 1. OpenSSL（システム設定・証明書チェーン点検・鍵生成）

まず、稼働中のOpenSSLバージョンが 3.5 以上であることを確認する。

```bash
openssl version
# 例: OpenSSL 3.5.0 8 Apr 2025 (Library: OpenSSL 3.5.0 ...)
```

#### システム全体のデフォルトTLSグループ設定（`openssl.cnf`）

OpenSSL 3.5以降ではデフォルトで `X25519MLKEM768` が優先されるが、明示的に制御する場合は `openssl.cnf` の `[system_default_sect]` 等で `Groups` を指定する。ハイブリッド非対応時のフォールバックとしてP-384を上位に置く構成例は以下の通りである。

```ini:/etc/ssl/openssl.cnf
[system_default_sect]
MinProtocol = TLSv1.2
Groups = X25519MLKEM768:X25519:secp384r1:prime256v1
```

#### 接続先サーバーのハイブリッド鍵交換およびP-256 CAチェーンの確認

TLS 1.3で `X25519MLKEM768` がネゴシエーションされているかは、以下のコマンドで確認できる。

```bash
openssl s_client -connect example.com:443 -servername example.com -tls1_3 < /dev/null 2>/dev/null | grep -E "Protocol|Cipher|Negotiated TLS1.3 group"
# 期待される出力例:
# Negotiated TLS1.3 group: X25519MLKEM768
```

また、2027年3月15日のChrome/EdgeによるP-256 CA拒否に備え、証明書チェーン内の各証明書（リーフおよび中間CA）の公開鍵アルゴリズムを確認するには、以下のシェルスクリプトを保存して実行する。

```bash:check-cert-chain.sh
#!/usr/bin/env bash
set -euo pipefail

if [ $# -lt 1 ]; then
  echo "Usage: $0 <hostname> [port]" >&2
  exit 1
fi

HOST="$1"
PORT="${2:-443}"
TMPDIR="$(mktemp -d)"
trap 'rm -rf "$TMPDIR"' EXIT

openssl s_client -connect "${HOST}:${PORT}" -servername "${HOST}" -showcerts < /dev/null 2>/dev/null | \
  awk -v dir="$TMPDIR" '/BEGIN CERTIFICATE/,/END CERTIFICATE/{
    if (/BEGIN CERTIFICATE/) { a++ }
    print > (dir "/cert_" a ".pem")
  }'

shopt -s nullglob
CERTS=("$TMPDIR"/cert_*.pem)
if [ ${#CERTS[@]} -eq 0 ]; then
  echo "Error: Failed to retrieve certificates from ${HOST}:${PORT}" >&2
  exit 1
fi

for f in "${CERTS[@]}"; do
  echo "=== $(basename "$f") ==="
  openssl x509 -in "$f" -noout -subject -issuer -text | \
    grep -E "Subject:|Issuer:|Public Key Algorithm:|Public-Key:|ASN1 OID:|NIST CURVE:"
done
```

以下のようにホスト名（必要に応じてポート番号）を引数に指定して実行する。

```bash
chmod +x check-cert-chain.sh
./check-cert-chain.sh example.com
```

出力された中間CA・ルートCAの `NIST CURVE` に **`P-256`**（`ASN1 OID: prime256v1`）が含まれている場合は、2027年3月15日までにCAまたはホスティング事業者へ連絡し、P-256を使用しないCA（CNSA 1.0準拠のCA等）から発行された証明書へ切り替える必要がある[[4]][ref-4]。

:::details OpenSSL 3.5でのML-DSA署名鍵・ML-KEM鍵の生成コマンド例
```bash
# ML-DSA-65（FIPS 204）秘密鍵・公開鍵の生成
openssl genpkey -algorithm ML-DSA-65 -out mldsa65_priv.pem
openssl pkey -in mldsa65_priv.pem -pubout -out mldsa65_pub.pem

# ML-KEM-768（FIPS 203）秘密鍵・公開鍵の生成
openssl genpkey -algorithm ML-KEM-768 -out mlkem768_priv.pem
openssl pkey -in mlkem768_priv.pem -pubout -out mlkem768_pub.pem
```
:::

### 2. Nginx

NginxはリンクされているOpenSSLが 3.5 以上であれば、追加モジュールなしでハイブリッドPQC鍵交換を利用できる。`ssl_protocols` に `TLSv1.3` を含め、鍵交換グループを指定する `ssl_ecdh_curve` ディレクティブ[[28]][ref-28]の先頭に `X25519MLKEM768` を指定する。

```nginx:/etc/nginx/conf.d/default.conf
server {
    listen 443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/ssl/certs/fullchain.pem;
    ssl_certificate_key /etc/ssl/private/privkey.pem;

    # ハイブリッドPQC鍵交換はTLS 1.3で動作する
    ssl_protocols TLSv1.3 TLSv1.2;

    # X25519MLKEM768を最優先にし、フォールバックにP-384 / X25519 / P-256を配置
    ssl_ecdh_curve X25519MLKEM768:secp384r1:X25519:prime256v1;
}
```

設定後、`nginx -V` でリンク先のOpenSSLバージョンが3.5以上であることを確認し、構文テストとリロードを行う。

```bash
nginx -V 2>&1 | grep -i openssl
sudo nginx -t && sudo systemctl reload nginx
```

### 3. Apache HTTP Server（`mod_ssl`）

Apache HTTP Serverの `mod_ssl` では、OpenSSLの設定コマンドを渡す `SSLOpenSSLConfCmd` ディレクティブ[[29]][ref-29]を用いて `Groups` パラメータを指定する。

```apache:/etc/apache2/sites-available/default-ssl.conf
<VirtualHost *:443>
    ServerName example.com

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/fullchain.pem
    SSLCertificateKeyFile /etc/ssl/private/privkey.pem

    # TLS 1.3を有効化
    SSLProtocol -all +TLSv1.3 +TLSv1.2

    # OpenSSL 3.5+ でハイブリッドPQC鍵交換グループを指定
    SSLOpenSSLConfCmd Groups X25519MLKEM768:secp384r1:X25519:prime256v1
</VirtualHost>
```

RHEL系ディストリビューションなどOS全体の暗号ポリシー（`update-crypto-policies`）が適用されている環境では、OS側ポリシーにより利用可能グループが制限される場合があるため、適用後に必ず `openssl s_client` または macOS Tahoe 26以降の `nscurl --tls-diagnostics`[[18]][ref-18]で実際のネゴシエーション結果を検証する。

```bash
sudo apachectl configtest && sudo systemctl reload apache2
```

### 4. OpenSSH（サーバー・クライアント）

OpenSSH 10.0以降では `mlkem768x25519-sha256` がデフォルトで最優先されるが[[21]][ref-21]、OpenSSH 9.9環境や、過去のハードニング設定で `KexAlgorithms` を明示的に固定している環境では、設定ファイルに `mlkem768x25519-sha256` を明記する必要がある[[20]][ref-20]。

#### サーバー側設定（`/etc/ssh/sshd_config`）

```text:/etc/ssh/sshd_config
# NIST標準ML-KEM-768 + X25519を最優先し、次にsntrup761、古典曲線へフォールバック
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
```

#### クライアント側設定（`~/.ssh/config`）

```text:~/.ssh/config
Host *
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org
```

#### 設定の反映と確認

```bash
# OpenSSHがサポートする鍵交換アルゴリズム一覧の確認
ssh -Q kex | grep -E "mlkem|sntrup"

# sshd設定の構文チェックと反映
sudo sshd -t && sudo systemctl reload sshd

# 実際の接続でネゴシエーションされたKEXを確認
ssh -vvv user@example.com 2>&1 | grep "kex: algorithm:"
# 期待される出力例:
# debug1: kex: algorithm: mlkem768x25519-sha256
```

---

## まとめ

2026年12月のNSA勧告と主要テック企業9社の共同声明は、PQC移行が「将来の量子コンピュータに備える長期課題」から、「AIによる暗号解析の加速も見据えた当面のインフラ近代化課題」へ位置づけが変わったことを示している。現行のRSA-2048やNIST PQC標準が直ちに破られたわけではないが、2027年3月15日のChrome/EdgeによるECDSA P-256 CA信頼停止という明確な期限が設定された以上、サイト運営者およびインフラ担当者は以下の順序で着実に対応を進める必要がある。

1. **暗号インベントリの棚卸し**: 自社サービスが利用するTLS証明書チェーン（特に中間CA・ルートCAの鍵種別）、SSH、API通信、内部PKIの暗号方式を一覧化する
2. **2027年3月15日までのP-256 CA脱却**: 証明書チェーンにECDSA P-256のCAが含まれる場合、P-384やRSA-3072以上のCAへ移行し、ACME等による証明書ライフサイクルの自動化を整備する
3. **ハイブリッドPQC鍵交換の有効化**: OpenSSL 3.5+、OpenSSH 10.0+、およびクラウドのロードバランサー／CDNにおいて `X25519MLKEM768` や `mlkem768x25519-sha256` を有効化し、HNDL攻撃への耐性を確保する

---

## 参考資料・出典一覧

1. [CISA - Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities][ref-1]
2. [Cloudflare Blog - Project Quantum Leap: Cloudflare will be fully post-quantum in 2027][ref-2]
3. [Anthropic - Joint statement from Anthropic and OpenAI on recent advances in cryptography][ref-3]
4. [Google Blog - Keeping HTTPS Connections Safe in Chrome][ref-4]
5. [Microsoft Edge Blog - Post-quantum certificate changes coming to Microsoft Edge][ref-5]
6. [OpenAI - Joint statement on transition to post-quantum cryptography][ref-6]
7. [NIST - NIST Statement on Implications of Recent Research on Cryptographic Security][ref-7]
8. [The Mozilla Blog - Accelerating Mozilla's post-quantum cryptography transition][ref-8]
9. [PQShield - Did Anthropic break PQC? No, far from it, and here is why][ref-9]
10. [Cloudflare Blog - Post-quantum cryptography is still safe][ref-10]
11. [Cloudflare Docs - Protect traffic with post-quantum encryption on Cloudflare][ref-11]
12. [AWS - Post-Quantum Cryptography][ref-12]
13. [AWS What's New - AWS Key Management Service now supports ML-KEM for post-quantum key encapsulation][ref-13]
14. [Microsoft Security Blog - Accelerating the quantum-safe timeline][ref-14]
15. [Microsoft Learn Q&A - Post-quantum options and backup recovery in Azure Key Vault Premium and Managed HSM][ref-15]
16. [Google Cloud Blog - Moving to post-quantum cryptography: How enterprises can prepare now][ref-16]
17. [Google for Developers - December 2026 - Post-Quantum ML-DSA ACME Account Keys][ref-17]
18. [Apple Support - Prepare your network for quantum-secure encryption in TLS][ref-18]
19. [OpenSSL Library - OpenSSL 3.5 Final Release - Live][ref-19]
20. [OpenSSH 9.9 Release Notes][ref-20]
21. [OpenSSH 10.0 Release Notes][ref-21]
22. [Go Packages - crypto/mlkem][ref-22]
23. [OpenJDK - JEP 496: Quantum-Resistant Module-Lattice-Based Key Encapsulation Mechanism][ref-23]
24. [OpenJDK - JEP 497: Quantum-Resistant Module-Lattice-Based Digital Signature Algorithm][ref-24]
25. [Node.js Documentation - Crypto][ref-25]
26. [Cryptography Documentation - ML-DSA signing][ref-26]
27. [docs.rs - rustls][ref-27]
28. [Nginx Documentation - Module ngx_http_ssl_module][ref-28]
29. [Apache HTTP Server Documentation - mod_ssl][ref-29]

[ref-1]: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
[ref-2]: https://blog.cloudflare.com/project-quantum-leap
[ref-3]: https://www.anthropic.com/news/joint-statement-cryptography
[ref-4]: https://blog.google/security/keeping-https-connections-safe-in-chrome/
[ref-5]: https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/
[ref-6]: https://openai.com/index/joint-statement-post-quantum-cryptography/
[ref-7]: https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
[ref-8]: https://blog.mozilla.org/en/mozilla/post-quantum-transition/
[ref-9]: https://pqshield.com/publications/did-anthropic-break-pqc-no-far-from-it-and-here-is-why/
[ref-10]: https://blog.cloudflare.com/pq-is-still-safe/
[ref-11]: https://developers.cloudflare.com/use-cases/solutions/protect-traffic-post-quantum-encryption/
[ref-12]: https://aws.amazon.com/security/post-quantum-cryptography/
[ref-13]: https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/
[ref-14]: https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/
[ref-15]: https://learn.microsoft.com/en-us/answers/questions/6090171/post-quantum-options-and-backup-recovery-in-azure
[ref-16]: https://cloud.google.com/blog/products/identity-security/moving-to-post-quantum-cryptography-how-enterprises-can-prepare-now
[ref-17]: https://developers.google.com/public-key-infrastructure/updates/december2026-mldsa-account-keys
[ref-18]: https://support.apple.com/en-me/122756
[ref-19]: https://openssl-library.org/post/2025-04-08-openssl-35-final-release/
[ref-20]: https://www.openssh.org/txt/release-9.9
[ref-21]: https://www.openssh.org/txt/release-10.0
[ref-22]: https://pkg.go.dev/crypto/mlkem
[ref-23]: https://openjdk.org/jeps/496
[ref-24]: https://openjdk.org/jeps/497
[ref-25]: https://nodejs.org/api/crypto.html
[ref-26]: https://cryptography.io/en/47.0.0/hazmat/primitives/asymmetric/mldsa/
[ref-27]: https://docs.rs/rustls/latest/rustls/
[ref-28]: https://nginx.org/en/docs/http/ngx_http_ssl_module.html
[ref-29]: https://httpd.apache.org/docs/2.4/mod/mod_ssl.html
