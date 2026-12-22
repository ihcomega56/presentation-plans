# GitHub Enterprise Cloud with data residency（GHE.com）― 何が違い、何ができず、どこでつまずくか

2026年12月22日現在。GitHub Docs（Enterprise Cloud 版）と GitHub の公式発表を基に整理した。機能の提供状況、対応リージョン、利用可能モデル、IP レンジは頻繁に変わるため、提案・設計の前に必ず最新の公式文書と契約条件で確認する。

**GHE.com は「GitHub.com の EMU を、選んだリージョンの専用サブドメインで動かすもの」と捉えるのが近い。** GHES のように自前で運用する製品ではなく、GitHub.com と同じ SaaS の開発体験を、データの保存先を選んだうえで使う。その代わりに、URL・認証・ネットワーク・連携まわりの「GitHub.com 前提」がそのままでは通らない箇所があり、そこが導入時の論点になる。

**読み進め方：** [1. 概要](#overview) → [2. 他環境との違い](#comparison) → [3. できないこと・制約](#limitations) → [4. 構築・設定の注意点](#setup) → [5. 提案時の確認事項](#questions) → [6. チートシート](#cheatsheet)

<a id="overview"></a>

## 1. GHE.com とは

GitHub Enterprise Cloud with data residency（以下 GHE.com）は、GitHub Enterprise Cloud（GHEC）の提供形態の一つ。企業ごとに `SUBDOMAIN.ghe.com` という専用サブドメインが払い出され、コードや利用者データを選択したリージョンに保存する。[概要][about]

| 観点 | 内容 |
|---|---|
| 対応リージョン | **US、EU（EFTA の Norway・Switzerland の Azure リージョンを含む）、Japan、Australia、Brazil、India**。今後追加予定 [概要][about] |
| ID 管理 | **Enterprise Managed Users（EMU）一択**。個人アカウントは使えず、IdP からプロビジョニングしたアカウントのみ [概要][about] |
| 位置付け | GitHub.com のコミュニティから隔離された、企業専用の環境。メンバーは自社 Enterprise のリソースだけに関与できる |
| 契約 | **GitHub Enterprise プラン**で契約し、必要なら GHES も同プランでカバーできる。支払いはクレジットカード／PayPal または Azure サブスクリプション。使用量ベース課金（GHE・GHAS）も選べる [概要][about] |
| GHES と比べた利点 | GitHub.com の新機能（Copilot など）を GHES のリリース待ちなしで使える。メンテナンスやアップグレードの計画停止が不要 [概要][about] |

### データはどこに置かれるか

![GitHub Data Residency のリージョン内外のデータ範囲](data-residency-scope.svg)

**Data Residency は「すべてのデータがリージョン外に一切出ない」ことを意味しない。** 対象データと例外を分けて説明する。[データ保存][storage]

| 区分 | 主なデータ |
|---|---|
| **リージョン内に保存** | リポジトリ（名前・ソースコード）、PR・コメント・ファイルパス・raw URL などのユーザー生成コンテンツ、構造化／Blob ストレージ、**Actions のデータとログ**、BCDR 用データ、メールアドレス・ユーザー名・氏名・IP アドレス |
| **リージョン外に保存され得る** | 個人に紐づく一貫した識別子を含むテレメトリ・ログ（整数のユーザー ID、ソルトなしハッシュなど）、課金・購入・ライセンス・連絡先情報、サポート・フィードバック（ケース記録、通話、チャット、リモート支援）、**Copilot のデータとログ（既定）**、**secret scanning の validity checks／extended metadata checks のデータ（有効化した場合）** |
| その他の転送 | GitHub はリージョン外転送の理由を文書化するが、**転送が発生するたびに通知はしない**。サブドメインの TLS 証明書情報は CA と Certificate Transparency に送られ、その一部はリージョン外にある |

データ主体からの請求（DSR）に GitHub が処理者として関わる場合、GitHub はデータ主体を顧客側へ案内し、顧客の対応に協力する。[データ保存][storage]

<a id="comparison"></a>

## 2. 他環境との違い

| 観点 | GitHub.com（GHEC、個人アカウント） | GitHub.com（GHEC、EMU） | **GHE.com（GHEC with data residency）** | GHES |
|---|---|---|---|---|
| ホスティング | GitHub の SaaS | GitHub の SaaS | GitHub の SaaS（選択リージョン） | 自社インフラ（オンプレ／自社クラウド） |
| URL | `github.com` | `github.com` | `SUBDOMAIN.ghe.com` | 任意のホスト名 |
| データ保存先 | 原則 US | 原則 US | 選択リージョン（例外あり） | 自社で決める |
| アカウント | 個人アカウントを SAML SSO で紐付け | IdP 管理のアカウント | IdP 管理のアカウント（**必須**） | ローカル／LDAP／SAML／CAS 等 |
| パブリックリポジトリ・Gist | 使える | 使えない | **使えない** | インスタンス内では使える |
| 新機能の反映 | 即時 | 即時（EMU 制約あり） | ほぼ即時。プレビュー機能は GA まで来ない場合がある | リリース待ち |
| Marketplace | 使える | 使える | **使えない**（ソースから個別導入は可） | 不可（Actions は GitHub Connect 経由） |
| 運用負荷 | なし | なし | なし | 自社で障害対応・容量・バックアップ・更新 |

**EMU on GitHub.com と GHE.com の差は「データの置き場所」と「URL が変わることによる連携の影響」に集約される。** GHE.com の機能は、GitHub.com の EMU で使える機能とほぼ同じで、追加と例外がある。[機能概要][features]

「閉域」との関係にも注意する。GHE.com はデータの保存地域を選ぶ仕組みで、GitHub への通信をプライベート化する仕組みではない。ネットワーク要件の整理は [閉域環境での GitHub と Azure](closed-network-github-azure.md) を参照。

<a id="limitations"></a>

## 3. できないこと・制約

### 3.1 プラットフォーム全体

| 区分 | 機能 | 内容 |
|---|---|---|
| **現在は使えない（将来対応の可能性あり）** | Dependency insights | Organization／Enterprise レベルの依存関係インサイトはデータが表示されない |
| | GitHub Codespaces | **Brazil リージョンのみ**使えない |
| | macOS ランナー | GitHub-hosted の macOS ランナーは使えない（larger runner も同様） |
| | GitHub Packages の Maven／Gradle | 使えない |
| | GitHub Marketplace | 検索・購入・直接インストールとしての Marketplace は使えない。アプリや Action はソースから入手できるが、改修が必要な場合がある |
| | 一部のプレビュー機能 | GitHub.com でプレビュー中の機能が、GA まで GHE.com に来ないことがある |
| **恒久的に使えない** | EMU で使えない機能 | Gist、パブリックリポジトリ、個人プロフィールなど。EMU が唯一の選択肢のため |
| | GitHub Importer | Web UI の「Import repository」。**GitHub Enterprise Importer（GEI）とは別物**で、GEI は使える |

出典：[機能概要][features]、[EMU の制約][emu]

そのほか、個別ドキュメントに散らばっている制約：

- **SSH over HTTPS ポート（443）は使えない**。22 番が塞がれた環境では HTTPS での clone に寄せる。[SSH over HTTPS][ssh443]
- **ユーザー名の上限が 39 文字から 30 文字に減る**。非表示の shortcode がユーザー名の末尾に付くため。[ユーザー名][username]
- **GHE.com から GitHub.com／GHES への移行は公式ツールで未対応**（GitHub Expert Services に相談）。事実上の片道切符として扱う。[移行パス][migpaths]
- GitHub Enterprise プランで使える GHEC のデプロイメントは **1 つだけ**。GitHub.com の GHEC を使いながら GHE.com も使う場合、1 つのプランではカバーされない。[GitHub 間の移行][migwithin]

### 3.2 GitHub Copilot

| 論点 | 内容 |
|---|---|
| ライセンス | **Copilot Business／Enterprise のみ**。EMU は Copilot Free／Pro に登録できない [概要][about]／[EMU の制約][emu] |
| データの所在 | **既定ではリージョン外**に保存・処理される。リージョン内に保つには **Restrict Copilot to data residency compliant models** ポリシーを有効化する（既定は無効）[Copilot DR][copilotdr] |
| Copilot DR の対応地域 | **US と EU のみ**。**Japan リージョンの GHE.com では、Copilot の推論・ログを国内に閉じる選択肢は現時点でない**。日本の顧客に提案する際の最重要ポイント [Copilot DR][copilotdr] |
| Copilot DR の効き方 | 認証トークンがリージョン専用エンドポイントにしか通らない。モデル選択肢がリージョンで認証済みのモデルに絞られる。ログとテレメトリはリージョン内に保存 |
| 使えるモデル | リージョンごとに異なり、GitHub.com より少ない。新モデルは、提供元がリージョンのインフラと認証を整えるまで遅れて来る |
| コスト | Copilot DR を有効にすると **AI credits の消費が 10% 増える**（100 → 110） |
| クライアント要件 | 2025 年以降にリリースされた拡張機能／CLI が目安。古いクライアントは更新を求められる |
| 機能 | GA 済みの Copilot 機能はすべて Copilot DR 下で動く。プレビュー機能は GA 時に対応モデル付きで提供される |
| FedRAMP | **US リージョン**では、**Restrict Copilot to FedRAMP models** ポリシーで FedRAMP Moderate 認証のモデルに限定できる。これも AI credits 10% 増 [FedRAMP][fedramp] |
| 非対応の機能例 | **Copilot Dreaming**（プレビュー）は GHE.com 非対応。**GitHub 外リポジトリのセマンティックインデックス**は GitHub.com 限定 [Dreaming][dreaming]／[インデックス][indexing] |
| クラウドエージェント | EMU の**個人リポジトリでは使えない**（GitHub-hosted runner が個人リポジトリで使えないため）。Organization のリポジトリで使う [EMU の制約][emu] |
| 外部連携 | Jira は「GitHub Copilot for Jira（GHEC with Data Residency）」という**別アプリ**。Linear は `SUBDOMAIN.ghe.com/apps/external-app/github-copilot-for-linear` から導入。Teams も data residency 用アプリを AppSource から入れる [Jira][jira]／[Linear][linear]／[Teams][teams] |
| IDE の設定 | 各 IDE で**接続先を GHE.com に向ける設定が必要**。詳細は [6. チートシート](#cheatsheet) |

### 3.3 GitHub Actions

| 論点 | 内容 |
|---|---|
| macOS ランナー | 使えない。iOS／macOS のビルドは self-hosted runner を用意する [ランナー][runners] |
| Marketplace の Action | `api.github.com` をハードコードした Action は動かない。GitHub.com 上のリソースにアクセスする Action も、作者が別トークンを渡す仕組みを用意していない限り動かない。**GHE.com の `GITHUB_TOKEN` は GitHub.com のリソースに権限を持たない** [機能概要][features] |
| Action の解決順 | `uses:` の Action は、**まず自社 Enterprise 内を探し、なければ GitHub.com にフォールバック**する。社内フォーク版が優先される [名前空間][namespace] |
| 名前空間のリタイア | GitHub.com の Action を初めて使うと、その `owner/repo` 名前空間が自社 Enterprise 内で**予約（retired）**され、同名の Organization／リポジトリを作れなくなる。乗っ取り防止のため。Enterprise 設定の **Retired namespaces** で解除できるが、解除後すぐにリポジトリを作らないと、ワークフローの実行で再びリタイアされる [名前空間][namespace] |
| OIDC | 発行者が `https://token.actions.SUBDOMAIN.ghe.com` に変わる。クラウド側の信頼設定（Azure のフェデレーション資格情報、AWS の IAM ロール等）を書き換える [OIDC][oidc] |
| Azure private networking | 対応 Azure リージョンが GitHub.com と異なる。**Japan は x64／arm64 が `japaneast`・`japanwest`、GPU は `japaneast` のみ**。NSG の `AllowOutBoundGitHub` に GHE.com の ingress レンジも追加する [ネットワーク][network]／[private networking][privnet] |
| self-hosted runner | GitHub.com 用の一覧に加え、GHE.com 用のホスト名に通信できる必要がある [self-hosted runner][selfhosted] |
| GitHub Connect（GHES → GHE.com） | Server Statistics は使えない。ライセンス自動同期は GHES 3.15 以降。GitHub.com の Action を使うには GHES 3.20.6 以降、または 3.21.0 以降の各リリース [機能概要][features] |
| Artifact attestations | Kubernetes の admission controller で検証する場合、`trust-policies` チャートに **GitHub trust domain** の指定が必要 [attestations][attest] |
| ワークフローテンプレート | EMU はユーザーとしてワークフローテンプレートを作れない [EMU の制約][emu] |

### 3.4 GitHub Advanced Security（GHAS）

| 論点 | 内容 |
|---|---|
| Dependency insights | Organization／Enterprise レベルは使えない（データが表示されない）[機能概要][features] |
| secret scanning のデータ所在 | **validity checks と extended metadata checks を有効化すると、そのデータはリージョン外に保存され得る**。データ所在の要件が厳しければ、有効化の可否を判断材料に入れる [データ保存][storage] |
| Public monitoring | 公開リポジトリへの漏えいを自社に紐づける方法のうち、「Enterprise メンバーシップ」は使えない（テナント分離で名簿が共有されないため）。**検証済みドメインでの照合だけ**になるので、最低 1 つドメインを検証しておく [public monitoring][pubmon]／[有効化][pubmonen] |
| CodeQL CLI のパック | 既定では GitHub.com の Container registry（`ghcr.io`）を参照する。GHE.com のレジストリを使うには `qlconfig.yml` で `https://containers.SUBDOMAIN.ghe.com` を指定し、認証は `CODEQL_REGISTRIES_AUTH` などで渡す [CodeQL パック][codeqlpacks] |
| CodeQL for VS Code | `github-enterprise.uri` を設定し、認証してから使う。Multi-repository variant analysis の「Top XX repositories」一覧は出ない [CodeQL VS Code][codeqlvsc] |
| トライアル | 公式文書は「GitHub.com のトライアルには GHAS が含まれる」と書くが、GHE.com のトライアルについては明記がない。GHAS を評価したい場合は事前に確認する [トライアル][trial] |

<a id="setup"></a>

## 4. 構築・設定の注意点

### 4.1 立ち上げの流れ

```mermaid
flowchart LR
  A[トライアル申込<br>リージョン・サブドメイン選択] --> B[setup user で初回サインイン<br>パスワード・2FA]
  B --> C[PAT 作成<br>scim:enterprise・無期限]
  C --> D[認証設定<br>OIDC または SAML]
  D --> E[SCIM プロビジョニング<br>IdP グループと Team を同期]
  E --> F[ネットワーク・IDE 設定]
  F --> G[課金を有効化]
  G --> H[必要なら移行]
```

| ステップ | 注意点 |
|---|---|
| トライアル申込 | 期間は **30 日**、作れる Organization は **3 つまで**（移行した Organization も数に入る）。申込画面の「Get started with managed users」→「Data hosting」でリージョンを選ぶ [導入][getstarted] |
| サブドメイン | **後から変更できない**。Enterprise のスラッグや SSH のユーザー名にもなるので、社名変更や組織再編も見越して決める |
| プロビジョニング待ち | 数時間かかることがある。パスワード再設定リンクで `net::ERR_CERT_COMMON_NAME_INVALID` が出たら、プロビジョニング完了を待って再試行 |
| setup user | ユーザー名はランダムな shortcode ＋ `_admin`（例：`2abvd19d_admin`）。**シークレットウィンドウ**で作業し、2FA を有効化してリカバリーコードを保存。認証情報は社内のパスワード管理ツールで保管する。IdP の付け替えやリカバリーで将来も必要になる |
| PAT | setup user で作成。`scim:enterprise` スコープ、**有効期限なし**の classic PAT |
| 認証方式 | **Entra ID なら OIDC 推奨**（条件付きアクセス〈CAP〉に対応）。**1 つの Entra テナントから複数の Enterprise をプロビジョニングする場合、2 つ目以降は SAML 必須**。Okta や PingFederate は SAML |
| PingFederate | GitHub.com 用のコネクタ ZIP にある SAML メタデータは使えず、**GHE.com 用の XML を手作業で作る** [PingFederate][ping] |
| 課金 | Azure サブスクリプションで払う場合は Azure ポータルの管理者権限か、管理者同意のワークフローが必要。接続時の OAuth で `https://github.com/enterprises/oauth_callback` を経由するので、**FW の許可リストに一時的に追加**する（接続後は外してよい。変更時は再追加）[ネットワーク][network] |
| Copilot の購入 | GHE.com の Copilot Business／Enterprise は営業窓口経由での契約となる場合がある [Copilot の設定][copilotent] |

### 4.2 ネットワーク

クライアント（開発端末、ランナー、IdP、ストレージ連携など）が GHE.com に到達できる必要がある。[ネットワーク][network]

- **許可するホスト名**：`*.SUBDOMAIN.ghe.com`、`*.pages.SUBDOMAIN.ghe.com`、`*.actions.SUBDOMAIN.ghe.com`、`*.githubassets.com`、`*.githubusercontent.com`、`*.blob.core.windows.net`、`auth.ghe.com`
- `*.blob.core.windows.net` をワイルドカードで許可できない場合は、`/meta` API の `domains.storage` から**自社専用の Blob ホスト名一覧**を取得して個別に許可する
- **IP レンジはリージョンごとに異なり、egress と ingress が別**。Japan は egress・ingress とも `/28` が 3 本ずつ。IdP や Azure Storage の FW には egress レンジを登録する
- **Copilot** は基本的に `*.SUBDOMAIN.ghe.com` と `SUBDOMAIN.ghe.com` で足りる。GitHub.com で必要な他ドメインの多くは不要。ただし、公開コードとの照合を使うなら `origin-tracker.githubusercontent.com`、ブラウザのクラウドセッションには自社用の `*.webpubsub.azure.com` ホストも許可する [allowlist][allowlist]
- **IP allow list**：GHE.com では、Issue や PR に添付した画像・動画の匿名化 URL も IP allow list の対象に入る（GitHub.com では対象外）[IP allow list][ipallow]

### 4.3 監査ログストリーミング

[監査ログストリーミング][auditstream]

- 送信先の SIEM やストレージを、**データ所在の要件に合うリージョン**に置いてから有効化する。AWS S3 などはリージョン外も選べてしまう
- **Azure Blob Storage と Azure Event Hubs は、IP ファイアウォールを有効にした状態では受けられない**。Blob は「すべてのネットワークから許可」にして、`Create`・`Write` のみの SAS で絞る。`/meta` の `hooks` レンジを Blob の FW に入れても通らない
- AWS へ OIDC でストリーミングする場合、信頼ポリシーの `sub` 条件を `https://SUBDOMAIN.ghe.com` に置き換える
- Copilot エージェントセッションのイベントは、Microsoft Purview や Microsoft Agent 365 にもストリーミングできる（パブリックプレビュー、EMU on GitHub.com と GHE.com 限定）

### 4.4 移行

| 移行元 | ツール | 注意点 |
|---|---|---|
| GHES | **Enterprise Live Migrations（ELM）**（GHES 3.17 以降。2026年9月 GA）または GEI | ELM は移行中もソース側で作業を続けられる。リリースアセットは 2GB まで。パブリックリポジトリは拒否されるので事前に可視性を変更。移行中の force push は避ける |
| Azure DevOps Services | GEI、または ELM（パブリックプレビュー、GHE.com 宛てのみ） | Azure DevOps Server は先に Services へ移すか、履歴のみ移行 |
| GitHub.com、Bitbucket Server、GitLab | GEI | 40GB を超える複雑なリポジトリは Expert Services を推奨 |
| 別の GHE.com | GEI | アーカイブは 5GB 未満 |

出典：[移行パス][migpaths]、[ELM][elm]、[ELM の準備][elmprep]

共通の落とし穴：

- GEI のコマンドには `--target-api-url https://api.SUBDOMAIN.ghe.com` が必要。GHES 形式の `/api/v3` を付けると失敗する
- **Organization の設定、Team、Projects は移行されない**ので、移行先で作り直す
- コミット以外の活動は **mannequin**（仮のユーザー）に紐づく。移行後に reclaim する
- コミットの作者はメールアドレスで紐づく。**EMU はユーザー自身がメールを追加できない**ので、IdP 側のプライマリメールをコミットのメールに合わせる
- Web UI で作ったコミットの署名鍵は GitHub.com・GHES・GHE.com で異なり、**リージョン間でも異なる場合がある**。移行後に「Unverified」と表示されることがある。ユーザーは自分の GPG／SSH 署名鍵を GHE.com のアカウントに登録し直す
- GEI の通信元 IP は `/meta` の `github_enterprise_importer` キーで取得し、移行元の IP allow list に追加する

### 4.5 開発者のオンボーディング

- Docs は「GitHub Enterprise Cloud」版を読み、`github.com` を `SUBDOMAIN.ghe.com` に置き換えて読むよう周知する [Docs のバージョン][docsver]
- IDE、GitHub CLI、Desktop、Mobile、Codespaces それぞれで接続先の設定が必要（[6. チートシート](#cheatsheet)）
- GitHub.com の OSS 活動用の個人アカウントは別に持つことになる。CLI は `gh auth login` を両ホストで行い、`--hostname` で使い分ける [複数アカウント][ghcli]

<a id="questions"></a>

## 5. 提案時の確認事項

1. **データ所在の要件は「どのデータ」についてか。** ソースコードと Actions ログだけか、Copilot のプロンプト・応答も含むか、テレメトリや課金情報まで含むか
2. **Copilot のデータを国内に閉じる必要があるか。** 現時点で Copilot DR は US・EU のみ。Japan リージョンの GHE.com では Copilot はリージョン外で処理される前提になる
3. **macOS／iOS のビルドはあるか。** あれば self-hosted runner が必要
4. **Marketplace の Action や GitHub App に依存していないか。** 棚卸しして、GHE.com 対応版や社内フォークに置き換える計画を立てる
5. **Maven／Gradle の GitHub Packages を使っていないか。**
6. **IdP は何か、1 テナントから複数 Enterprise を作る予定はあるか。** Entra ID なら OIDC＋CAP、2 つ目以降の Enterprise は SAML
7. **FW・IdP・Storage の IP 制限を、リージョン別の GHE.com レンジに合わせて変更できるか。** 監査ログの送信先が IP 制限必須でないかも確認する
8. **将来 GitHub.com に戻す可能性はあるか。** 公式ツールでは戻せない

<a id="cheatsheet"></a>

## 6. チートシート

### 6.1 URL の対応表

`SUBDOMAIN` は自社のサブドメイン（例：`octocorp`）。

| 用途 | GitHub.com | GHE.com |
|---|---|---|
| Web | `https://github.com` | `https://SUBDOMAIN.ghe.com` |
| REST／GraphQL API | `https://api.github.com` | `https://api.SUBDOMAIN.ghe.com` |
| SSH clone | `git@github.com:OWNER/REPO.git` | `SUBDOMAIN@SUBDOMAIN.ghe.com:OWNER/REPO.git`（**ユーザー名は `git` ではなくサブドメイン**） |
| Raw | `https://raw.githubusercontent.com/` | `https://raw.SUBDOMAIN.ghe.com/` |
| 画像・動画の添付 | `https://private-user-images.githubusercontent.com/` | `https://SUBDOMAIN.ghe.com/user-attachments/assets/` |
| Container registry | `ghcr.io` | `https://containers.SUBDOMAIN.ghe.com` |
| npm／NuGet／RubyGems | `npm.pkg.github.com` など | `npm.SUBDOMAIN.ghe.com`、`nuget.SUBDOMAIN.ghe.com`、`rubygems.SUBDOMAIN.ghe.com` |
| Actions OIDC 発行者 | `https://token.actions.githubusercontent.com` | `https://token.actions.SUBDOMAIN.ghe.com` |
| SCIM（Entra ID のテナント URL） | `https://api.github.com/scim/v2/enterprises/ENTERPRISE` | `https://api.SUBDOMAIN.ghe.com/scim/v2/enterprises/SUBDOMAIN` |
| SAML Entity ID | `https://github.com/enterprises/ENTERPRISE` | `https://SUBDOMAIN.ghe.com/enterprises/SUBDOMAIN` |
| SAML ACS | `https://github.com/enterprises/ENTERPRISE/saml/consume` | `https://SUBDOMAIN.ghe.com/enterprises/SUBDOMAIN/saml/consume` |
| GitHub Pages | `USER.github.io/REPO` | `pages.SUBDOMAIN.ghe.com/USER/REPO` |
| リモート GitHub MCP サーバー | `https://api.githubcopilot.com/mcp/` | `https://copilot-api.SUBDOMAIN.ghe.com/mcp` |
| Copilot のプロキシ（例） | — | `https://copilot-proxy.SUBDOMAIN.ghe.com/` |
| Enterprise 設定 | `https://github.com/enterprises/SLUG` | `https://SUBDOMAIN.ghe.com`（スラッグ＝サブドメイン） |

出典：[機能概要][features]、[ネットワーク][network]、[PingFederate][ping]、[MCP][mcp]、[Pages][pages]、[Packages][packages]

### 6.2 クライアント設定

| クライアント | 設定 |
|---|---|
| VS Code（Copilot） | `"github-enterprise.uri": "https://SUBDOMAIN.ghe.com"` と `"github.copilot.advanced": { "authProvider": "github-enterprise" }`。GitHub.com に戻すときは `authProvider` を消す |
| JetBrains | Copilot 拡張 **1.4.11 以降**。Settings → Tools → GitHub Copilot → Authentication Provider に `SUBDOMAIN.ghe.com` |
| Visual Studio | GitHub アカウントの追加で「GitHub Enterprise URL」に `https://SUBDOMAIN.ghe.com` |
| Xcode | GitHub Copilot for Xcode → Advanced → Auth provider URL |
| Eclipse | Copilot → Edit Preferences → GitHub Enterprise Authentication Endpoint |
| Copilot CLI | `copilot login --host SUBDOMAIN.ghe.com`。gh のトークンを使う場合は `GH_HOST`（`COPILOT_GH_HOST` が優先） |
| Copilot app | サインイン時に「GitHub Enterprise Cloud」を選び、`*.ghe.com` のホスト名を入力 |
| GitHub CLI | `gh auth login --hostname SUBDOMAIN.ghe.com`。以降は `--hostname` か `GH_HOST` で切り替え |
| ローカル MCP サーバー | `GITHUB_HOST=https://SUBDOMAIN.ghe.com`（または `--gh-host`） |
| Codespaces（VS Code デスクトップ） | `Github-enterprise: Uri` と `Github > Codespaces: Auth Provider` を設定 |
| GitHub Desktop | 「Sign Into GitHub Enterprise」から GHE.com にサインイン |
| GitHub Mobile | **iOS 1.182.0／Android 1.178.0 以降**。Profile を長押し → Add Enterprise Account |
| CodeQL for VS Code | `"github-enterprise.uri": "SUBDOMAIN.ghe.com"` |

出典：[Copilot 認証][copilotauth]、[Copilot CLI][copilotcli]、[Copilot app][copilotapp]、[GitHub CLI][ghcli]、[MCP][mcp]、[Codespaces][codespaces]、[Mobile][mobile]、[CodeQL VS Code][codeqlvsc]

### 6.3 よく使うコマンド

```shell
# SSH ホスト鍵のフィンガープリントや IP レンジなどを取得
gh api /meta --hostname SUBDOMAIN.ghe.com

# 自社専用の Azure Blob Storage ホスト名（FW の個別許可用）
gh api /meta --hostname SUBDOMAIN.ghe.com --jq '.domains.storage[]'

# Artifact attestations の trust domain
gh api meta --jq .domains.artifact_attestations.trust_domain

# Azure private networking 用の Enterprise databaseId
gh auth login -s 'read:enterprise' -h SUBDOMAIN.ghe.com
gh api graphql --hostname SUBDOMAIN.ghe.com \
  -f query='query($slug: String!) { enterprise (slug: $slug) { slug databaseId } }' \
  -f slug='SUBDOMAIN'

# GEI で GHE.com に移行
gh gei migrate-repo --target-api-url https://api.SUBDOMAIN.ghe.com ...
```

### 6.4 押さえておきたい数字

| 項目 | 値 |
|---|---|
| 対応リージョン | 6（US、EU、Japan、Australia、Brazil、India） |
| Copilot DR の対応リージョン | 2（US、EU） |
| Copilot DR／FedRAMP ポリシー有効時の AI credits | **+10%** |
| トライアル期間／Organization 数 | 30 日／3 つまで |
| ユーザー名の上限 | 30 文字（GitHub.com は 39 文字） |
| GHE.com 間の GEI アーカイブ | 5GB 未満 |
| ELM のリリースアセット上限 | 2GB |
| Expert Services 推奨の目安 | 約 40GB を超える複雑なリポジトリ |
| GHES の要件 | ELM：3.17 以降、ライセンス自動同期：3.15 以降、GitHub.com の Action 利用：3.20.6 以降または 3.21.0 以降 |
| JetBrains Copilot 拡張 | 1.4.11 以降 |
| GitHub Mobile | iOS 1.182.0／Android 1.178.0 以降 |
| Copilot のクライアント | 2025 年以降のリリースが目安 |

### 6.5 ニッチだが効く小ネタ

- **ドキュメントは「GitHub Enterprise Cloud」版を読む。** GHE.com 専用版はない
- **サポートは GHE.com のアカウントでサインインして起票する。** 障害状況は githubstatus.com でリージョン別に確認できる [トラブル対応][resolving]
- **Enterprise の shortcode はランダム生成で、普段は見えない。** 見えるのは setup user 名（`xxxx_admin`）くらい [ユーザー名][username]
- **GHE.com の API は、GitHub.com で認証不要なエンドポイントにも認証が要る。** 匿名アクセス前提のスクリプトは動かない [機能概要][features]
- **一部のユーザー名・Organization 名は GHE.com の内部用に予約されている。** 作成時に「unavailable」エラーが出る
- **クライアントの実験（`default.exp-tas.com`）は GHE.com では無効。** 許可リストに入れる必要はない [allowlist][allowlist]
- **Copilot の業界比較ダッシュボードは、同じデータレジデンシーリージョン内の企業だけを母集団にする。** リージョンをまたいでデータを混ぜない [業界比較][industry]
- **GHES の貢献数を GHE.com のプロフィールに送れる。** GitHub Connect の contribution sharing を使う
- **Azure DevOps のライセンス自動判定（GHE ユーザーを Basic 扱い）は、GHE.com では Enterprise を Azure DevOps に紐付けないと効かない。** GitHub.com の EMU では自動 [Azure DevOps][ado]
- **GHES のライセンスファイルを GHE.com の REST API でダウンロードできる。** トークンは GHE.com で作ったものが必要（GitHub.com のトークンは通らない）[ライセンス][license]
- **SSH 認証局（SSH CA）の証明書には、製品ごとのログイン拡張を 2 つ入れられる。** GitHub.com と GHE.com の両方に同じ証明書で入れる [SSH CA][sshca]
- **Copilot の使用量メトリクス API は、GHE.com のクラウドエージェントのセッションも対象。** EMU の Enterprise オーナーだけが使える [メトリクス API][metrics]

## 7. 国内データ要件への対応、機能の利用条件、費用

### 7.1 Impact dashboard／Industry comparisons／ELM は DR 専用か

「データ所在地付きでないと使えない機能」と「データ所在地付きでも使える機能」を分ける。

| 機能 | GitHub.com の Enterprise でも利用可能か | GHE.com での位置付け・内容 |
|---|---|---|
| **Copilot Impact dashboard** | **利用可能**。GHE.com 専用ではない | Copilot の利用者を利用成熟度のコホートに分け、機能エンゲージメント、採用状況の6か月推移、PRのマージ数・マージ所要時間との関連、ROIの概算、推奨アクションを表示する。ダッシュボードは因果関係や確定した投資効果を証明するものではなく、ROIも参考値 |
| **Industry comparisons** | **利用可能**。Copilot Impact dashboard 内の任意参加の比較機能 | 28日間の「agentic adoption（エージェントを主に使う／複数エージェントを使う利用者の比率）」と「leverage（エージェント利用者と非利用者のPRマージ率の比）」を、参加組織の集計値と比較する。既定で無効。組織名・コード・ユーザー別データ・PR本文は共有せず、集計スコアのみを同意後に提供する |
| **Industry comparisons の DR 固有動作** | ― | GHE.com では**同じデータ所在地リージョン内の参加者だけ**で比較する。リージョンをまたいで混ぜない。十分な参加者がいなければ業界比較を全業界へ広げ、それでも足りなければランキングが表示されない。DR専用の追加ベンチマークではなく、データ境界を守った比較 |
| **Copilot usage／code generation metrics** | **利用可能**。通常の GHEC にもある | Copilot の利用状況・コード補完・モデル・IDE・生成／削除行数などをダッシュボード／APIで把握する。GHE.comにも2026年1月にパブリックプレビューとして追加された。既存Enterpriseから移行すると履歴データは統合されず、移行前後で利用実績が分かれる |
| **Enterprise Live Migrations（ELM）** | GitHub.comを移行先とする機能ではない | **GHE.comを移行先とする**ライブ移行の仕組み。GHES、または Azure DevOps Services を移行元にできる。ソースで作業を続けながら差分同期し、最後に切り替える。低停止時間と大規模リポジトリの扱いが利点。リポジトリ以外の設定・データは別途移行する |
| **Copilot data-residency compliant models** | GitHub.com 向けの機能ではない | GHE.com の Copilot 推論・プロンプト・応答・ログ等をリージョン内に保つポリシー。対応は現時点でUS／EUのみで、Copilot credits消費が10%増える |

Copilot の使用量メトリクスは「GHE.comで使えるが、DRの専用機能ではない」。一方で、**ELMはGHE.comを移行先に選ぶ時に使う経路**であり、通常のGitHub.comへ移行するための一般機能ではない。[Impact dashboard][impact]／[メトリクス][metricref]／[Industry comparisons][industry]／[Copilot metrics on GHE.com][ghemetrics]／[ELM][elm]

### 7.2 自治体など「国内にデータを置く」要件が出た場合

**日本リージョンのGHE.comは有力な選択肢だが、「全データが日本国内に留まる」と説明してはいけない。** まず要件をデータ分類と処理場所に分け、GitHubと契約・法務・セキュリティ担当に最新の適用条件を確認する。

1. **対象を具体化する。** ソースコードやPRだけか、利用者情報・Actionsログ・Copilotへのプロンプトと応答・監査ログの転送先まで含むかを確認する。GitHubの公開資料では課金・サポート情報やテレメトリ等にリージョン外の例外があり、データ転送が発生するたびの通知もない。
2. **自治体の調達・契約要件に照らす。** 「国内リージョンに保存」なのか「処理・バックアップ・サポート・テレメトリを含め国内限定」なのか、再委託先、国外移転、監査証跡、保存期間、削除、インシデント報告などを確認する。データ所在地の選択だけで法令・ガイドライン適合が自動的に保証されるわけではない。
3. **Copilotを個別に判定する。** 日本リージョンは選択できるが、Copilotをリージョン内処理に限定するポリシーの対応地域はUS／EU。自治体要件でAI処理も国内限定なら、現状はGHE.com上でその条件を満たせるとは言えない。Copilotを使わない／対象データを入力させない運用にするか、GitHubに正式確認する。ポリシーを有効にしても日本リージョンでの国内推論にはならない。
4. **分離単位を決める。** GHE.comはEnterprise単位の専用環境で、リポジトリごとにデータリージョンを選ぶ方式ではない。自治体向けリポジトリだけを日本リージョンの別Enterpriseに分ける案はあり得るが、ID・組織・ポリシー・課金・連携運用も分かれる。契約上、GitHub.comとGHE.comのCloud環境を同時に1つのEnterprise契約で使えるとは限らないため、並行期間を含めて確認する。
5. **要件がより厳しければGHESも比較する。** GHESなら顧客管理インフラを選べるが、可用性、バックアップ、更新、脆弱性対応、GitHub Connectや外部連携のデータ経路は自社責任。GHESだから全連携データが自動的に国内に閉じるわけではない。

### 7.3 メリット・デメリット

| 観点 | メリット | トレードオフ／要確認 |
|---|---|---|
| データ所在地 | 対象となるコード、ユーザー生成コンテンツ、Actionsデータ等の保存リージョンを選べる。日本リージョンを選択可能 | リージョン外のデータ・転送例外がある。Copilotの国内推論は現状選べない |
| クラウド運用 | GitHubがホスティング、保守、アップグレードを担う。GHESの更新計画・容量管理が不要 | 自社環境への配置・完全エアギャップではない。ネットワーク許可、外部連携、IdPやクライアントのGHE.com対応が必要 |
| 開発機能 | GitHub.comのEnterprise機能やCopilotをクラウドで利用しやすい。Copilot metrics、Industry comparisons、ELMなどの経路も利用可能 | EMU必須、public repo／Gist不可。Marketplaceや一部機能・runner・Packagesの制約があり、GitHub.com前提のAPI・Actionの修正が必要 |
| コンプライアンス | データ所在地を特定したクラウド構成を選択でき、要件整理や説明の材料になる | 地域選択だけで自治体案件の規制・調達条件への適合が認定されるわけではない。契約、リージョン外例外、AI、SIEM転送先を個別評価 |
| 将来の選択肢 | 将来GHESからGHE.comへ移行する場合にELMを利用できる | GHE.comからGitHub.com／GHESへ戻す公式移行ツールはない。サブドメインも後から変更不可 |

### 7.4 費用の見方（公開価格と個別見積を分ける）

GitHubの公開価格ページでは、**GitHub EnterpriseはUSD $21／ユーザー／月**で、Data residencyはEnterpriseプランに含まれる機能として掲載されている（2026年12月22日確認）。したがって、公開情報上は「データ所在地のための別SKU加算」は確認できない。ただし実契約は販売条件・数量割引・通貨・税・既存契約によるため、見積書で確定する。[GitHub pricing][pricing]／[GHE.comの課金][about]

| 費用項目 | 見積もり方・留意点 |
|---|---|
| Enterprise ライセンス | 公開価格で単純試算する場合は **対象ユーザー数 × $21 × 12か月**。例えば100人なら $25,200／年（税、割引、契約条件を除く概算）。GitHub EnterpriseのCloud利用枠は **GitHub.comかGHE.comのどちらか1デプロイメント**。両環境を並行利用する期間の追加契約・費用を営業に確認する |
| GHESとの併用 | Enterprise契約ではCloudとServerの併用権があるが、Cloud側は1環境。CloudとGHESで同じユーザーを重複課金しないためのライセンス同期条件を確認する |
| 従量・追加製品 | Actions／Codespaces等の許容量超過、GHAS、Copilotの追加AI credits、Premium Support等は別項目として試算。Copilotのリージョン準拠モデルポリシーを使う場合はAI credits +10% |
| ELMツール費 | **Azure DevOps ServicesからGHE.comへのELMは、Microsoft Learn上でELM自体は無料**。ただしAzure Pipelinesの並列ジョブ枠を超える場合の追加費用、移行用self-hosted Linux agentの計算資源は別。GHESからのELMについて同じ無料条件を一般化せず、契約担当に確認 |
| 移行作業費 | ツール利用料と別に、棚卸し・データ整理・IdP／SCIM設計、ネットワーク許可、Action/API/URLの書き換え、移行検証、組織設定・Team再作成、ユーザー活動のreclaim、教育、切替支援に要する社内工数・委託費を見積もる |
| 並行期間 | GitHub Enterprise契約で許可されるCloud環境は1つなので、移行元GitHub.comを残したままGHE.comへ移す期間の扱いを確認する。30日トライアルを使える可能性はあるが、移行対象Organizationも上限3つに数えられるため、長期並行の前提にしない |

### 7.5 移行方式とコストを左右する要素

| 移行元 | 候補 | コスト・停止時間の違い |
|---|---|---|
| GHES | **ELM**（対応するGHES 3.17以降）またはGEI | ELMは継続同期で作業停止時間を切替時に寄せられ、大規模monorepoにも適する。GEIはリポジトリ単位の移行で、移行中に開発者が利用できない時間が長くなり得る。Organization設定、Teams、Projectsなどの再構築工数はどちらでも別途 |
| Azure DevOps Services | **ELM**またはGEI | ELMは継続同期・cutoverができる。現行Microsoft Learnでは移行ごとに1件ずつ実行し、self-hosted Linux agentを使う。コード・履歴・PR等が対象だが、Work Items、Pipelines定義、Releases、Wikis、Test Plans、Artifactsは移行されないため、代替・再作成の工数を加える |
| GitHub.com | **GEI**などの対応ツール | ELMの対象経路ではない。ユーザーIDや組織が変わることによる影響、mannequin reclaim、署名検証、並行稼働時のライセンスを確認 |
| その他のGitサービス | 移行元に応じGEIまたはソース／履歴移行 | データ量、Git LFS、リリース資産、PRやIssue等のメタデータ移行範囲で工数が変わる。複雑な大規模repoは事前検証・Expert Servicesの要否を相談 |

Azure DevOps向けELMの公開仕様では、1リポジトリずつ移行し、継続同期は最大21日以内に切替または中止する。一般的なリポジトリの切替時は通常30分未満を目安としている。大きなファイルや履歴、PRサイズによる事前検証エラー、Azure DevOps Pipelinesとの並列ジョブ競合も見積もり時に確認する。[Azure DevOps ELM][adoelm]。GHES向けELMは、並列数・対応パッチ・リリース資産上限などを[移行準備ガイド][elmprep]で確認する。

**実見積もりに必要な入力:** ユーザー数と既存Enterprise契約、GitHub.com／GHES／Azure DevOpsの移行元、リポジトリ数・最大サイズ・LFS量、PR／Issues等のメタデータ移行要否、GitHub Actions・GHAS・Copilotの利用量、並行稼働期間、必要な切替時間、自治体側のデータ分類・保存／処理条件。これらを揃えてGitHub営業と移行チームに問い合わせる。

## 参考資料

- [About GitHub Enterprise Cloud with data residency][about]
- [About storage of your data with data residency][storage]
- [Feature overview for GitHub Enterprise Cloud with data residency][features]
- [Getting started with data residency for GitHub Enterprise Cloud][getstarted]
- [GitHub Copilot with data residency][copilotdr]
- [Viewing the Copilot impact dashboard][impact]
- [Copilot dashboard metrics][metricref]
- [Industry comparisons for Copilot usage metrics][industry]
- [Copilot metrics in GHE.com][ghemetrics]
- [Enterprise Live Migrations for Azure DevOps][adoelm]
- [GitHub Enterprise pricing][pricing]
- [Billing for GitHub Enterprise][billing]
- [Network details for GHE.com][network]
- [Resolving issues with your enterprise on GHE.com][resolving]

[about]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency
[storage]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-storage-of-your-data-with-data-residency
[features]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/feature-overview-for-github-enterprise-cloud-with-data-residency
[getstarted]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/getting-started-with-data-residency-for-github-enterprise-cloud
[copilotdr]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency
[network]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/network-details-for-ghecom
[resolving]: https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/resolving-issues-with-your-enterprise-on-ghecom
[emu]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/understanding-iam-for-enterprises/abilities-and-restrictions-of-managed-user-accounts
[username]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/iam-configuration-reference/username-considerations-for-external-authentication
[ssh443]: https://docs.github.com/en/enterprise-cloud@latest/authentication/troubleshooting-ssh/using-ssh-over-the-https-port
[migpaths]: https://docs.github.com/en/enterprise-cloud@latest/migrations/overview/migration-paths-to-github
[migwithin]: https://docs.github.com/en/enterprise-cloud@latest/migrations/overview/migrations-within-github
[fedramp]: https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/enterprise/fedramp-models
[dreaming]: https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/prompting-and-context/copilot-dreaming
[indexing]: https://docs.github.com/en/enterprise-cloud@latest/copilot/concepts/prompting-and-context/repository-indexing
[jira]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira
[linear]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-linear
[teams]: https://docs.github.com/en/enterprise-cloud@latest/integrations/how-tos/teams/integrate-github-with-teams
[runners]: https://docs.github.com/en/enterprise-cloud@latest/actions/reference/runners/github-hosted-runners
[namespace]: https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/administer/reuse-namespaces-on-ghecom
[oidc]: https://docs.github.com/en/enterprise-cloud@latest/actions/reference/security/oidc#substituted-values-on-ghecom
[privnet]: https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/configuring-private-networking-for-hosted-compute-products/configuring-private-networking-for-github-hosted-runners-in-your-enterprise
[selfhosted]: https://docs.github.com/en/enterprise-cloud@latest/actions/reference/runners/self-hosted-runners
[attest]: https://docs.github.com/en/enterprise-cloud@latest/actions/how-tos/secure-your-work/use-artifact-attestations/enforce-artifact-attestations
[pubmon]: https://docs.github.com/en/enterprise-cloud@latest/code-security/concepts/secret-security/public-monitoring
[pubmonen]: https://docs.github.com/en/enterprise-cloud@latest/code-security/how-tos/secure-at-scale/configure-enterprise-security/manage-your-coverage/enabling-public-monitoring-for-your-enterprise
[codeqlpacks]: https://docs.github.com/en/enterprise-cloud@latest/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/publish-and-use-packs
[codeqlvsc]: https://docs.github.com/en/enterprise-cloud@latest/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-vs-code/customize-settings
[trial]: https://docs.github.com/en/enterprise-cloud@latest/admin/overview/setting-up-a-trial-of-github-enterprise-cloud
[ping]: https://docs.github.com/en/enterprise-cloud@latest/admin/managing-iam/provisioning-user-accounts-with-scim/configuring-authentication-and-provisioning-with-pingfederate
[copilotent]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-enterprise
[allowlist]: https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/copilot-allowlist-reference#copilot-on-ghecom
[ipallow]: https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list
[auditstream]: https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise
[elm]: https://docs.github.com/en/enterprise-cloud@latest/migrations/elm/about-live-migrations
[elmprep]: https://docs.github.com/en/enterprise-cloud@latest/migrations/elm/ghes-to-ghecom/prepare-for-your-migration
[docsver]: https://docs.github.com/en/enterprise-cloud@latest/get-started/using-github-docs/about-versions-of-github-docs
[ghcli]: https://docs.github.com/en/enterprise-cloud@latest/github-cli/github-cli/using-multiple-accounts
[mcp]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-in-your-ide/customize-copilot/extend-copilot-with-tools-and-context/enterprise-configuration
[pages]: https://docs.github.com/en/enterprise-cloud@latest/get-started/start-your-journey/deploying-your-website-automatically
[packages]: https://docs.github.com/en/enterprise-cloud@latest/packages/working-with-a-github-packages-registry/working-with-the-container-registry
[copilotauth]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-in-your-ide/set-up-copilot/authenticate-to-ghecom
[copilotcli]: https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli
[copilotapp]: https://docs.github.com/en/enterprise-cloud@latest/copilot/get-started/quickstart-copilot-app
[codespaces]: https://docs.github.com/en/enterprise-cloud@latest/codespaces/developing-in-a-codespace/using-github-codespaces-in-visual-studio-code#connecting-to-an-enterprise-on-ghecom
[mobile]: https://docs.github.com/en/enterprise-cloud@latest/get-started/using-github/github-mobile
[industry]: https://docs.github.com/en/enterprise-cloud@latest/copilot/reference/copilot-usage-metrics/industry-comparisons
[ado]: https://docs.github.com/en/enterprise-cloud@latest/billing/concepts/enterprise-billing/azure-devops-licenses
[license]: https://docs.github.com/en/enterprise-cloud@latest/billing/how-tos/manage-server-licenses/download-your-license
[sshca]: https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-git-access-to-your-organizations-repositories/about-ssh-certificate-authorities
[metrics]: https://docs.github.com/en/enterprise-cloud@latest/rest/copilot/copilot-usage-metrics
[impact]: https://docs.github.com/en/copilot/how-tos/administer-copilot/view-impact-dashboard
[metricref]: https://docs.github.com/en/copilot/reference/copilot-usage-metrics/copilot-usage-metrics
[ghemetrics]: https://blog.github.com/changelog/2026-01-29-copilot-metrics-in-github-enterprise-cloud-with-data-residency-in-public-preview/
[adoelm]: https://learn.microsoft.com/en-us/azure/devops/repos/enterprise-live-migrations/overview?view=azure-devops
[pricing]: https://github.com/pricing
[billing]: https://docs.github.com/en/enterprise-cloud@latest/billing/concepts/enterprise-billing/billing-for-enterprises
