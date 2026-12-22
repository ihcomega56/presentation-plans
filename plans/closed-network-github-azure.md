# 「閉域」と GitHub・Azure をつなぐための基礎レポート

## まず一言でいうと

**「閉域」はひとつの製品名や単一の設定ではなく、誰がどのネットワークから何に到達できるかを制限した構成の総称**です。Azure のサービスを Private Endpoint でプライベート IP 経由にしても、GitHub.com や GitHub Enterprise Cloud (GHEC) まで自動的にプライベート接続になるわけではありません。GitHub の SaaS と連携するなら、たいていは GitHub に必要な通信だけを許可する出口経路が要ります。

会話では、まず「閉域」が **インターネットから到達不能**なのか、**社内・指定 IP からだけ到達可能**なのか、**データを外部 SaaS に送れない**という意味なのかを確かめると、議論がかみ合います。

## 1. 「閉域」は段階で考える

「閉域」は日常会話で便利な一方、要件としては曖昧です。次の段階を区別すると整理できます。

![「閉域」の6つの区別を示す図](closed-network-stages.svg)

図の6項目は、必ず順番に強くしていく段階というより、**別々の観点から組み合わせるネットワーク制御**です。たとえば「VNet 内に配置」しつつ、「Private Endpoint で接続」し、「外向きは GitHub だけ許可」する構成があり得ます。

| 言い方 | 実際に意味すること | GitHub との関係 |
|---|---|---|
| プライベートネットワーク | VNet、社内 LAN など、管理されたネットワーク内に配置 | GitHub SaaS は通常そのネットワークの外にある |
| プライベート接続 | Private Endpoint、VPN、ExpressRoute などで特定の宛先へプライベート経路を使う | Azure Private Link が GitHub SaaS 全体を VNet 内に移すわけではない |
| インターネット非公開 | サービスの公開エンドポイントを無効化し、許可された経路に限定 | GitHub への通信は別途設計する必要がある |
| IP 制限 | 許可した送信元 IP からだけ対象サービスを利用できる | GitHub の IP allow list はアクセス制御であって、専用のプライベート回線ではない |
| インターネット出口制限 | FW／プロキシで外向き通信を原則禁止し、例外だけ許可 | GitHub、Actions、Copilot などの宛先を用途に応じて許可する |
| エアギャップ | 外部ネットワークと接続しない、または実質的に完全分離 | SaaS の GitHub、Copilot、GitHub-hosted Actions は通常そのままでは使えない |

Azure の Private Endpoint は、VNet 内のプライベート IP を使って Azure サービス等に接続する仕組みです。オンプレミスからも VPN や ExpressRoute を経由して利用できる場合がありますが、DNS 解決の設計も必要です。[Azure Private Endpoint の概要](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)／[Azure ネットワーク基盤の概要](https://learn.microsoft.com/azure/networking/foundations/network-foundations-overview)

**「プライベートにした」と言うときは、何を、どの方向から、どの経路で、どの公開面を閉じたのかをセットで話す**のがコツです。

## 2. Azure で閉域の開発・本番環境を作るとき

典型的には、Azure の VNet を開発・本番・共通基盤などのサブネットに分け、NSG／ルート／Firewall で東西（サブネット間）と外向き通信を管理します。PaaS のストレージやデータベースは Private Endpoint で接続し、DNS がそのプライベート IP を返すように構成します。オンプレミスから Azure へは Site-to-Site VPN または ExpressRoute で接続します。

大事なのは、Private Endpoint が主に **クライアントから Azure サービスへの接続**をプライベート化する仕組みだということです。それだけで VNet 全体のインターネット出口がなくなるわけではありませんし、GitHub のような外部 SaaS への経路も作られません。外向き通信を絞るなら、Azure Firewall やプロキシ等を介して必要な宛先だけ許可します。[Private Endpoint の仕組み](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)／[Private Link のセキュリティ設計](https://learn.microsoft.com/en-us/azure/private-link/secure-private-link)

### 開発環境の例

- 開発者端末から GitHub へは、社内プロキシや VPN を経由して接続する。
- 開発用 Azure VNet 内の開発環境から、必要な Azure PaaS は Private Endpoint で利用する。
- 開発環境から GitHub への通信は、HTTPS（多くの場合 TCP 443）を中心に、必要な宛先を FW／プロキシで許可する。
- 開発者や CI がソースを取得し、処理結果を GitHub に返すための経路を確保する。

### 本番環境の例

- 本番アプリ、データベース、ストレージ等を本番用ネットワークに置き、データ系サービスは Private Endpoint や適切な内部経路で接続する。
- インターネットから本番内部へ直接入れる構成を避け、公開が必要な Web アプリなどは WAF／Application Gateway 等の公開境界に限定する。
- デプロイは GitHub Actions から Azure に行う場合でも、Azure の本番リソースへ広く開いた受信口を作るのではなく、OIDC のフェデレーション等を使う認証・権限設計や、適切なネットワーク経路を組み合わせる。
- デプロイ経路は本番サービスへの不要な通信を許可せず、GitHub Actions から必要な操作だけを実行できるようにする。

つまり「本番を閉域にする」は、開発者や GitHub から本番へ何でも自由に入れるという意味ではありません。**デプロイに必要な主体・宛先・権限だけを通す**設計が必要です。

## 3. GitHub 側は何がどこを通るのか

GitHub を「リポジトリを置く場所」だけでなく、認証、API、Actions、セキュリティ解析、Copilot などを含む SaaS のサービス群として見ると、通信設計が理解しやすくなります。

### GitHub Enterprise Cloud と IP allow list

GitHub Enterprise Cloud は GitHub が運用する SaaS です。企業のネットワークから GitHub へ接続する場合、通常はインターネット経由の HTTPS などを使います。IP allow list を設定すると、GitHub の保護対象リソースにアクセスできる送信元 IP を制限できます。これは**GitHub の側で行うアクセス制御**であり、GitHub SaaS を Azure VNet 内に移したり、インターネットを通らない専用接続にしたりする機能ではありません。[GitHub Enterprise の IP allow list](https://docs.github.com/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list)

閉域での利用に必要な設定の一覧や、通信方向別の確認手順は、別冊の[閉域で GitHub を使うための設定ガイド](github-closed-network-settings.md)を参照してください。

### GitHub Actions

Actions では、GitHub が用意する GitHub-hosted runner と、利用者が管理する self-hosted runner を区別します。

- **Self-hosted runner**：Azure VNet やオンプレミスに置けます。一般的には runner が GitHub に外向きの HTTPS 接続を行い、ジョブを受け取って実行し、結果を返します。GitHub から runner へインターネット越しの受信口を開ける設計とは限りません。必要な GitHub 宛先への外向き通信は残ります。[Self-hosted runner の要件](https://docs.github.com/actions/reference/runners/self-hosted-runners)
- **GitHub-hosted runner の private networking**：Azure VNet injection では、GitHub が管理する runner を自社 VNet の委任サブネットに接続し、プライベートなレジストリやサービスへアクセスさせられます。runner の実行環境は GitHub 管理ですが、指定した VNet／サブネットのネットワーク制御は自社側で行います。**VNet 内に runner が接続されても、GitHub のサービス本体まで自社 VNet 内に移るわけではありません**。GitHub の IP allow list を使う場合は runner 側の IP も考慮します。[GitHub-hosted runner の private networking](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/configuring-private-networking-for-hosted-compute-products/configuring-private-networking-for-github-hosted-runners-in-your-enterprise)／[Actions の private networking 概要](https://docs.github.com/actions/concepts/runners/private-networking)

![Self-hosted runner と GitHub-hosted runner のネットワーク経路の違い](actions-runner-network.svg)

どちらの方式でも GitHub のサービス本体は SaaS 側にあります。違いは、**runner の管理主体**と、runner を自社 VNet に配置・接続する方法です。

閉域の本番 VNet に self-hosted runner を置く場合は特に注意が必要です。ワークフローではリポジトリのコードを実行するため、runner が本番の秘密情報や内部サービスにアクセスできる状態だと、悪意のある／想定外のワークフローがその権限を使う危険があります。Runner group、環境別のネットワーク分離、最小権限、承認ゲート、短命（ephemeral）runner などを検討します。GitHub は self-hosted runner のリスクと ephemeral runner の利用を説明しています。[Actions のセキュリティ強化ガイド](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

### GHAS（GitHub Advanced Security）

「GHAS」は、コードスキャンやシークレットスキャンなど GitHub のセキュリティ機能をまとめて呼ぶ言い方としてよく使われます。実際の機能・ライセンス名称は変わることがあるので、会話では「CodeQL の解析結果」「secret scanning のアラート」のように機能を特定すると確実です。

- **Code scanning／CodeQL**：Actions runner や外部 CI で解析を実行し、結果を GitHub に送ってアラートとして表示できます。外部 CI の場合も、SARIF 形式の解析結果をアップロードする方法があります。[外部 CI から code scanning を使う](https://docs.github.com/en/enterprise-cloud@latest/code-security/how-tos/find-and-fix-code-vulnerabilities/integrate-with-existing-tools/using-code-scanning-with-your-existing-ci-system)
- **Secret scanning**：GitHub 上のリポジトリ内にある認証情報等を検出し、アラートや push protection に結びつけます。クラウド版では GitHub がリポジトリを管理する前提で動く機能です。[Secret scanning の概要](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)

![Code scanning と secret scanning の処理場所・データフロー](ghas-data-flow.svg)

そのため「解析自体を社内ネットワーク内で実施できるか」と「ソースや解析結果を GitHub に送ってよいか」は別々の問いです。**完全なエアギャップが必須なら、クラウド版 GitHub の機能と同じ運用が成立するとは限らない**ので、GitHub Enterprise Server を含む選択肢や、結果の持ち出し要件を個別に確認します。

### GitHub Copilot（GHCP）

Copilot を閉域ネットワーク内で使う場合も、開発者の IDE やブラウザーから Copilot／GitHub のサービスへネットワーク接続できる必要があります。企業 FW やプロキシで許可すべきホスト名は、プランや機能、GitHub.com／GHE.com によって異なり、変更もあり得ます。固定の古い一覧をコピーするより、公式の allowlist reference を運用手順に組み込む方が安全です。[Copilot のネットワーク許可リスト](https://docs.github.com/copilot/reference/copilot-allowlist-reference)／[Enterprise の Copilot ネットワークアクセス管理](https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-access/manage-network-access)

Copilot が使えることと「情報がネットワーク外へ出ない」ことは同義ではありません。閉域要件では、通信可否だけでなく、どのコードやプロンプトをサービスに渡し得るか、適用する組織ポリシー、データ保護・契約条件も合わせて確認します。

## 4. オンプレミスとの対比

| 観点 | GitHub Enterprise Cloud | GitHub Enterprise Server (GHES) をオンプレ／自社クラウドに構築 |
|---|---|---|
| GitHub 本体の運用 | GitHub が運用 | 自社がアプライアンス／インフラを運用 |
| ネットワーク境界 | SaaS への外向き接続が基本。IP 制限等を組み合わせる | 社内ネットワーク内に配置しやすいが、利用者・runner・外部連携の通信設計は必要 |
| パッチ・アップグレード | GitHub 側でサービス運用 | 自社で計画・実施・検証する責任がある |
| Data Residency | GHE.com の専用サブドメインと選択したリージョンを利用。対象データの範囲とリージョン外の例外を確認 | GHES を配置するインフラや保管先を自社で選定・管理。外部連携先へのデータ転送は別途確認 |
| 閉域との相性 | 外向き通信を許可できる閉域・制限ネットワークなら成立しやすい。完全切断とは別 | 自社の管理境界に置けるが、完全エアギャップを意味するわけではない。アップデートや連携先も要検討 |
| 運用負担 | サービス基盤の管理を GitHub に任せられる | 自社で障害対応、容量、バックアップ、アップグレード等を担う |

オンプレミスだから自動的に安全、クラウドだから閉域にできない、という二分法ではありません。比較すべきなのは、**データの所在、経路、管理責任、使う機能**です。

## 5. DR（Data Residency／データレジデンシー）を理解する

このレポートでいう **DR は Disaster Recovery（災害復旧）ではなく、Data Residency（データレジデンシー）**です。データレジデンシーは、組織のデータをどの地理的リージョンに保存・処理するかを管理し、データ所在地に関する要件に対応する考え方です。

### GitHub Enterprise Cloud の Data Residency

通常の GitHub.com ではなく **GitHub Enterprise Cloud with data residency** を選ぶと、企業の環境は GHE.com 上の専用サブドメインとなり、対応リージョンからデータのホスティング先を選択します。公開ドキュメントでは EU、Australia、US、Japan が掲載されています。GHE.com の企業は Enterprise Managed Users (EMU) を利用します。[GHEC with data residency の概要](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/about-github-enterprise-cloud-with-data-residency)／[Data Residency の導入](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/getting-started-with-data-residency-for-github-enterprise-cloud)

![GitHub Data Residency のリージョン内外のデータ範囲](data-residency-scope.svg)

### 「選んだリージョンに全部ある」とは限らない

GitHub の説明では、リポジトリやユーザー投稿コンテンツ、GitHub Actions のデータ／ログなどは選択リージョン内に保存されます。一方で、テレメトリ、課金・ライセンス情報、サポート情報、特定の secret scanning データなどはリージョン外に保存される場合があります。**Data Residency は、すべてのデータを一切リージョン外へ出さない「完全隔離」ではありません。**どのデータが対象で、どの例外があるかを契約・公式文書で確認します。また、特定地域で保存されることだけで、あらゆる法令・規制要件を満たすと自動的に判断できるわけではありません。[Data Residency でのデータ保存範囲](https://docs.github.com/enterprise-cloud@latest/admin/data-residency/about-storage-of-your-data-with-data-residency)

### Copilot のデータレジデンシー

GHEC with data residency を利用していても、Copilot のデータやログは標準ではリージョン外に保存される場合があります。Enterprise policy の **Restrict Copilot to data residency compliant models** を有効にすると、対応するモデルに限り、推論、プロンプト、応答、ログ、テレメトリをリージョン内に保つ構成にできます。2026年12月時点の公開ドキュメントでは、この機能の対応地域は米国と EU で、利用可能モデルも地域ごとに異なります。ポリシーは既定で無効であり、有効にすると AI credits の消費量が増えるため、導入時に最新の仕様と価格を確認します。[GitHub Copilot with data residency](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/github-copilot-with-data-residency)

### GitHub Enterprise Server／オンプレミスとの違い

GHES の場合は、自社が用意・運用するインフラ上に GitHub Enterprise Server を配置するため、そのインスタンスの主なデータの保存場所は自社側で設計します。これは GHE.com の Data Residency とは別の提供形態です。GHES を選べばすべての連携データが自動的に社内に留まるという意味ではなく、認証、外部 CI、GitHub Connect 等、利用する連携機能が送受信するデータも確認します。

## 6. EMU は「閉域」機能ではなく、アカウント管理方式

**EMU（Enterprise Managed Users）**は、企業の IdP から GitHub のユーザーライフサイクルや認証を管理する方式です。ユーザーは IdP で認証し、企業がアカウントや組織メンバーシップ等を管理できます。管理対象ユーザーは企業外での共同作業などに制約があります。[EMU の概要](https://docs.github.com/admin/authentication/managing-your-enterprise-users-with-your-identity-provider/about-enterprise-managed-users)／[Managed user accounts の制限](https://docs.github.com/enterprise-cloud@latest/admin/identity-and-access-management/understanding-iam-for-enterprises/abilities-and-restrictions-of-managed-user-accounts)

ただし EMU は**ネットワークを閉じる仕組みではありません**。GitHub への通信経路を自動的にプライベート化する機能でもありません。ネットワーク制御、データの保存地域、アカウント管理は異なる観点です。ただし、GHE.com 上で Data Residency を利用する企業は EMU を使うため、概念は別でもその構成では組み合わさります。整理すると、

- **EMU**：誰がアカウントを作り、認証し、管理するか
- **IP allow list／FW／Private Endpoint**：どこから何に通信できるか
- **Data Residency (DR)**：対象データをどの地域に保存・処理するか

という違いです。

## 7. 会話で使える確認フレーズ

「閉域にしたい」という話が出たら、次のように聞くと具体化できます。

1. 「閉域というのは、インターネットからの**受信を止めたい**話ですか、それとも**外向き通信も遮断**する要件ですか？」
2. 「GitHub.com／GHE.com への通信は許可できますか。必要な宛先を FW／プロキシで許可する方式は可能ですか？」
3. 「Actions は GitHub-hosted runner の private networking を使いたいですか、それとも自社管理 runner が必要ですか？」
4. 「ソースコードや Copilot のプロンプト、CodeQL の結果を GitHub SaaS に送ることは許容されますか？」
5. 「要件の中心は IP 制限、プライベート経路、データ所在地、完全エアギャップのどれですか？」
6. 「リポジトリ、Actions のログ、Copilot のプロンプトなど、どのデータの所在地を要件にしていますか？」

### 最後に覚えるポイント

- **Private Endpoint は Azure リソースへのプライベート接続であり、GitHub SaaS の Private Endpoint ではない。**
- **GitHub の IP allow list はアクセス元制限であり、専用閉域網ではない。**
- **GitHub Actions の runner を VNet に接続しても、GitHub のサービス本体は VNet 内に移らない。**
- **EMU はアカウント・ID 管理、Data Residency (DR) はデータの保存・処理地域で、別の概念。ただし GHE.com では組み合わさる。**
- **閉域要件は「どの通信を、どちら向きに、何のデータについて止めるか」で定義する。**
- **Data Residency はネットワーク閉域や完全なデータ隔離と同義ではなく、リージョン外に保存されるデータや機能ごとの条件も確認する。**
