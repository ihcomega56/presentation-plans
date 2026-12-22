# 閉域で GitHub を使うための設定ガイド

最終確認：2026年12月22日。GitHub Enterprise Cloud（GitHub.com または GHE.com）を中心に、Azure／オンプレミスと連携する場合を整理します。名称、対応プラン、設定画面や必要な通信先は変わるため、導入時にはリンク先の最新版を確認してください。GHES は最後に別途補足します。

**結論：GitHub の「IP allow list（旧称としてホワイトリスト）」だけでは閉域利用は完成しません。** GitHub が受け付ける送信元の制限と、社内から出てよい宛先の制限は別物です。Actions、Copilot、IdP、外部連携を使う場合は、それぞれの通信も確認します。

## 1. まず通信方向を区別する

```text
  自社ネットワーク                         GitHub / 外部サービス

  開発者・CI・runner ──(A) HTTPS / SSH──▶ GitHub のリポジトリ・API
           │            自社FWの出口制御     GitHubのIP allow list
           │
           └──────────(B) HTTPS / WSS──▶ Copilot 等のサービス
                        自社FWの出口制御

  Azure 内部リソース ◀─(C) 内部接続──── runner
      Private Endpoint / DNS / 経路 / NSG    runner group

  社内のWebhook受信口 ◀─(D) HTTPS POST── GitHub の webhook
      自社側の受信制御・署名検証
```

上図の矢印は**接続を開始する向き**の例で、応答やデータが戻ることを妨げる意味ではありません。GitHub の IP allow list は主に (A) の「GitHub に入る要求の送信元」を見る設定で、(B) の通信先を社内 FW で許可する設定とは逆方向です。(D) の webhook は GitHub から社内へ届くため、runner が GitHub へ外向き接続する場合とも異なります。

## 2. 設定一覧

| 設定／確認項目 | どこで設定する？ | 何を制御する？ | 必要になる場面・注意点 |
|---|---|---|---|
| **GitHub IP allow list** | GitHub Enterprise／Organization のセキュリティ設定 | GitHub の保護対象にアクセスできる**送信元 IP／CIDR** | 自社の固定出口だけから GitHub の対象リソースへアクセスさせたい場合。認証・権限の代わりではない |
| **GitHub App の IP 許可** | GitHub の IP allow list、または IdP の条件付きアクセス | App が GitHub API 等にアクセスする際の送信元 | 外部 SaaS・連携 App を使う場合。App ごとの IP 範囲・認証方式を確認 |
| **EMU の条件付きアクセス** | Microsoft Entra ID と GitHub Enterprise の認証設定 | 対象のユーザー操作について、IP など IdP の条件を評価 | EMU + Entra ID + OIDC を使う場合。GitHub の IP allow list との選択・App の扱いに注意 |
| **GitHub／Actions 宛ての出口許可** | 社内 FW・プロキシ、Azure Firewall 等 | 端末や runner からアクセスできる**宛先** | Git、API、Actions、成果物等が必要とするドメインへ通信できるようにする |
| **Runner の配置・runner group** | GitHub Actions と Azure／オンプレミス | どこでジョブを実行し、どのリポジトリ等に runner を使わせるか | プライベートなレジストリやデプロイ先へアクセスする場合 |
| **Hosted runner の Azure private networking** | Azure の VNet／委任サブネットと GitHub の network configuration | GitHub 管理 runner と自社 VNet の接続 | GitHub 管理 runner から Azure のプライベートリソースへ接続したい場合。GitHub 本体が VNet 内に入るわけではない |
| **Azure 内部の接続制御** | Azure の DNS、Private Endpoint、NSG、ルート、FW、IAM | runner から内部サービスへの名前解決・通信・権限 | プライベートな DB、レジストリ、本番リソース等へ接続する場合。ネットワーク到達性と認証・権限は別 |
| **Copilot 宛ての出口許可** | 社内 FW・プロキシ／開発者の IDE | Copilot と認証サービスへのアクセス | GitHub 本体だけでなく Copilot のプラン・機能・環境に応じた接続先が必要 |
| **Webhook 受信** | GitHub の webhook 設定と自社側の受信口 | GitHub から社内システムへのイベント配送 | 必要な場合だけ受信経路を用意し、送信元・署名を検証する |
| **Data Residency／Copilot ポリシー** | GHE.com の Enterprise 設定等 | 対象データの保存地域や、対応モデルによる推論 | データ所在地が要件の場合。IP 制限やプライベート接続とは別の設定 |

## 3. GitHub の IP allow list

### 何を登録する？

GitHub が要求の送信元として見る IP アドレスまたは CIDR です。通常のインターネット接続では、端末の `10.x.x.x` のような内部 IP ではなく、**NAT／プロキシ通過後に GitHub から見える出口 IP** を基準に考えます。オフィス、VPN、開発環境、CI、外部連携サービスで出口が異なる場合は、それぞれ必要です。IPv6 を使う経路も確認します。

例として `203.0.113.10/32` は単一アドレス、`203.0.113.0/24` は範囲の表記です。これは説明用の予約アドレスであり、実際の許可値には使いません。許可範囲はネットワーク管理者に確認し、必要最小限にします。

**Azure private networking を使う GitHub-hosted runner は注意：** GitHub の公式資料は、この構成では Azure サブネットの IP を使うよう案内しています。一般的なインターネット出口 IP の話だけで判断せず、利用する runner 方式に応じた公式手順を確認してください。[Enterprise の IP allow list と Actions](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list)

### どこで有効にする？

Enterprise または Organization の **Authentication security → IP allow list** で設定します。管理者が IP／CIDR を追加してから有効化します。Enterprise のエントリーは Organization に継承され、Organization owner は追加のエントリーを設定できます。適用範囲はプランや設定方式を確認してください。[Enterprise 設定](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list)／[Organization 設定](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization)

有効化前に、**現在の管理者の出口 IP** を必ず登録し、テスト機能で想定 IP を確認します。VPN 切断時、緊急時の管理経路、CI や GitHub Apps、IPv6 も棚卸しし、切り替え後は許可・拒否の両方を試験します。Owner にも制限が適用されるため、締め出しに注意してください。

### 対象と例外

- 対象となるリソースへのブラウザー、Git、API アクセスには、PAT、SSH key、GitHub App のトークン、Actions の `GITHUB_TOKEN` 等によるアクセスも含まれます。
- **すべての GitHub 機能を一律に覆うわけではありません。** 匿名でアクセスされる公開リソース、GitHub から private／organization データを直接取得しない Copilot 機能など、公式に挙げられた例外があります。
- EMU のユーザー所有リソースは、ユーザーレベルの適用を別途有効化しない限り、Enterprise のリストでは既定で制限されません。SCIM 等のプロビジョニング操作にも例外があります。
- GitHub App が**ユーザーアカウントにインストール**され、その installation token でアクセスする場合など、トークンとインストール先による例外もあります。最新の対象表を参照してください。

詳細は [Which resources are protected?](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/hardening-security-for-your-enterprise/restricting-network-traffic-to-your-enterprise-with-an-ip-allow-list#which-resources-are-protected)。

### GitHub Apps と EMU／Entra ID

GitHub の allow list を使う場合、インストール済み GitHub Apps が公開する IP 設定を自動的に追加する選択肢があります。ただし、それは App の installation による要求に関する扱いで、同じ IP にいる一般ユーザーを許可する設定ではありません。App が範囲を提供しているか、連携先がどのトークンを使うかを個別に確認します。

EMU + **Microsoft Entra ID + OIDC** の構成では、GitHub 側の IP allow list と IdP の allow list 制限のどちらを使うか選べます。IdP 側のリストを選ぶと Organization の GitHub 側リスト設定は無効化されます。条件付きアクセスの評価範囲は認証方式やトークンにより異なり、GitHub App の installation access token には OIDC CAP が適用されません。例外設定を使う場合も含めて、利用する App ごとに影響を確認します。[IdP 条件付きアクセスのサポート](https://docs.github.com/en/enterprise-cloud@latest/admin/identity-and-access-management/using-enterprise-managed-users-for-iam/about-support-for-your-idps-conditional-access-policy)

## 4. 自社ネットワークから GitHub への出口

GitHub の IP allow list に自社の送信元 IP を入れても、社内 FW が GitHub 宛て通信を拒否していれば接続できません。逆に、FW で GitHub 宛てを許可しても、GitHub 側の IP allow list が送信元を拒否すればアクセスできません。**両方が通り、さらに認証・認可も成功して初めて利用できます。**

| 利用するもの | 出口側で確認すること |
|---|---|
| Git／ブラウザー／API | GitHub.com か GHE.com か、HTTPS／SSH のどちらを使うか、認証先や関連アセットも含めて確認 |
| Actions self-hosted runner | runner から GitHub Actions への外向き HTTPS、ジョブで使う Actions・成果物・依存パッケージの取得先を確認 |
| GitHub-hosted runner + Azure VNet | 委任サブネットの出口規則と Actions の必要ドメインを確認。DNS／ドメインベースの制御が推奨される |
| Copilot | 使用プラン、IDE／CLI／ブラウザー、GitHub.com／GHE.com に応じた接続先、プロキシ、必要に応じた WebSocket を確認 |
| GHAS／外部 CI | CodeQL 等の取得・解析や SARIF アップロードの通信先を、採用する実行方式に応じて確認 |

Actions の Azure private networking では、公式資料は GitHub の `/meta` に掲載されたドメインを使う方法を推奨しています。ドメイン一覧やサービスの依存先は変わるため、固定の IP を一度だけ登録して終わりにせず、変更検知と定期更新の運用を設けます。GHE.com のネットワーク情報は GitHub.com と異なり、専用サブドメインやリージョンを確認する必要があります。[Actions self-hosted runner の通信要件](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)／[Azure private networking の設定](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/configuring-private-networking-for-hosted-compute-products/configuring-private-networking-for-github-hosted-runners-in-your-enterprise)／[GHE.com のネットワーク情報](https://docs.github.com/en/enterprise-cloud@latest/admin/data-residency/network-details-for-ghecom)

Copilot は [公式 allowlist reference](https://docs.github.com/en/copilot/reference/copilot-allowlist-reference) を正とします。たとえばブラウザーの cloud sessions には通常の HTTPS だけでなく、対象ホストへの **WebSocket over TLS（WSS）** が必要になる場合があります。GitHub の IP allow list は Copilot の全機能を対象にしないため、利用可否をそれだけで判断しないことも重要です。

## 5. Actions と Azure の接続・権限

1. **Runner 方式を決める。** 自社管理の self-hosted runner にするか、Azure VNet に接続する GitHub-hosted runner にするかを選びます。GitHub の IP allow list を使う場合、公式資料は self-hosted runner または固定 IP 範囲を持つ larger runner 等の対応方式を案内しています。通常の GitHub-hosted runner をそのまま前提にしないでください。
2. **ネットワークをつなぐ。** Azure private networking の場合は Azure の委任サブネットと GitHub の network configuration を用意し、runner group に関連付けます。プラン・リージョン・サブネットの容量などの前提条件を確認します。
3. **宛先を名前解決できるようにする。** Azure の Private Endpoint は作成だけで完了ではありません。runner がサービス名をプライベート IP に解決でき、ルートや NSG 等で到達できる必要があります。
4. **実行できる主体を絞る。** runner group の Organization／repository／workflow へのアクセス範囲、環境別のネットワーク、デプロイ承認を検討します。信頼できないコードが本番向け runner の権限を使わないようにします。
5. **Azure 認証を設定する。** GitHub Actions の OIDC と Azure 側のフェデレーションを使う構成なら、GitHub workflow の `id-token` 権限、Azure 側の信頼条件、Azure RBAC の対象範囲をそれぞれ設定します。OIDC は認証手段であり、ネットワーク経路そのものは作りません。

[Runner groups](https://docs.github.com/en/actions/concepts/runners/runner-groups)／[Azure への OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure)／[Azure Private Endpoint](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

## 6. Webhook・GHES を使う場合

**Webhook：** GitHub から社内の受信システムへイベントを送る場合、受信側に到達可能な経路が必要です。たとえば公開側の reverse proxy が受け取り、社内へ中継する方式があります。許可すべき GitHub の webhook 送信元 IP は公式の `/meta` 等で確認し、変更にも追従します。送信元 IP の制限だけに頼らず、webhook secret による署名検証も行います。これは GitHub 側の IP allow list とは逆方向の設定です。[プライベートシステムへの webhook 配送](https://docs.github.com/en/webhooks/using-webhooks/delivering-webhooks-to-private-systems)／[Webhook の署名検証](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)

**GHES：** 自社ネットワーク内に GHES を配置する場合は、利用者・runner から GHES への到達性に加え、GHES や runner から外部に出る更新、GitHub Connect、Actions、パッケージ取得等の要件を、使う機能ごとに確認します。GHEC の GHE.com や GitHub.com の設定一覧をそのまま GHES に適用せず、使用バージョンの公式資料を参照します。[GHES のネットワーク構成](https://docs.github.com/en/enterprise-server@3.21/admin/configuring-settings/configuring-network-settings)

## 7. 導入時の確認順序

1. **対象を決める：** GitHub.com／GHE.com／GHES、使う Actions・GHAS・Copilot・連携 App、対象リポジトリと利用者を列挙する。
2. **通信を棚卸しする：** 開発端末、VPN、Azure runner、CI、IdP、App、webhook について、送信元・宛先・方向・プロトコルを記録する。
3. **アクセス制御を決める：** GitHub または対応する IdP の IP 制限、自社 FW の出口制御、runner group、Azure 側の経路・権限を分けて設計する。
4. **締め出しを防ぐ：** 管理者の現在の出口 IP、緊急時の管理経路、IPv6、CI・連携 App を確認してから制限を有効化する。
5. **実際に試す：** 許可／拒否される場所からのアクセス、Git clone／push、Actions、Azure へのデプロイ、Copilot、必要な webhook とセキュリティ機能を検証する。
6. **変更を追う：** IP・ドメイン、App、runner、プロキシ、GitHub の仕様変更を継続的に管理する。

**会話の要点：**「GitHub の IP allow list に自社の送信元を入れる話ですか？ それとも社内 FW から GitHub／Copilot 宛ての出口を許可する話ですか？」と聞くと、最初のすれ違いを避けられます。
