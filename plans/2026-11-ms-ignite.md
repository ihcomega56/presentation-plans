# Microsoft Ignite 2026 アップデート一覧（GitHub / Azure DevOps / Azure SRE Agent）

元資料：Microsoft Ignite 2026（2026/11/17〜）の公式ブログ・Changelog・Azure DevOps リリースノート（2026/11/19 時点で確認）
- Ignite で発表された GitHub 関連、Azure DevOps 関連、Azure SRE Agent 関連の内容を、カテゴリごとに整理しました。
- 提供状況は各公式記事の記載どおりです。最新の状況は公式 Docs / Changelog / リリースノートで確認してください。
- 一部の公式ページは本文を取得できず、検索結果に表示された要約の範囲でまとめています。記載のない詳細は出典を参照してください。

---

## 早見表

| カテゴリ | 機能名 | 提供状況 |
|---|---|---|
| 1. GitHub | GitHub Copilot app の Azure DevOps 連携 | パブリックプレビュー |
| | GitHub Copilot app の Browser use | パブリックプレビュー |
| | GitHub Copilot app の GHES 対応 | GA（app 1.2.0 以降） |
| | GitHub Copilot for JetBrains の更新（クラウド sandbox・リモートアクセスなど） | 段階的に展開 |
| | GitHub Copilot の Microsoft Agent 365 連携 | 提供開始 |
| 2. Azure DevOps | Copilot Code Review for Azure DevOps | GA |
| | Copilot Autofix（GitHub Advanced Security for Azure DevOps） | パブリックプレビュー |
| | Azure DevOps Remote MCP Server | GA（2026/8〜） |
| | Azure DevOps Plugin in Microsoft Copilot Cowork | 提供開始（Sprint 282） |
| 3. Azure SRE Agent | Teams 参加（Microsoft Entra のエージェントユーザー） | パブリックプレビュー |
| | Microsoft Entra Agent ID／Agent 365 連携 | パブリックプレビュー |
| | AWS・Google Cloud コネクタ | パブリックプレビュー |
| | Agent collaboration（A2A） | パブリックプレビュー |
| | Customer Managed Keys（CMK）によるデータ暗号化 | パブリックプレビュー |
| | 利用場所の拡大（ACA ポータル・Azure CLI・Grafana） | パブリックプレビュー |
| | Connector Triggers | パブリックプレビュー |

---

## 1. GitHub

### GitHub Copilot app の Azure DevOps 連携
- **提供状況**：パブリックプレビュー（クラウドセッションは Azure DevOps リポジトリでは未対応）
- **概要**：Azure Repos のリポジトリを、GitHub Copilot app からそのまま扱える機能。
- **メリット**：コードを Azure Repos に置いたままでも、agent によるブランチ作成から PR 完了までを 1 つのアプリで進められる。
- **機能詳細**：
  - Azure DevOps リポジトリを clone し、agent にブランチ作成・コード変更・PR 作成を任せられる
  - PR の状況をサイドバーで確認。レビューコメントの Fix で agent が修正
  - agent merge を有効にすると、CI の失敗を直し、Azure DevOps のチェックとポリシーを満たした時点で PR を完了
  - 有効化：Settings > Experimental で Azure DevOps integration をオン → Accounts > Add account で Azure DevOps 用の Microsoft アカウントでサインイン
  - GitHub Enterprise Cloud には Copilot アクセスが含まれ、この連携も対象（AI 利用分は AI クレジットで別課金、既存顧客は段階的に移行）
- **出典**：https://github.blog/changelog/2026-11-17-github-copilot-app-microsoft-ignite-releases/

### GitHub Copilot app の Browser use
- **提供状況**：パブリックプレビュー（Copilot CLI・VS Code・JetBrains でも利用可）
- **概要**：サインイン済みのブラウザ上で、Copilot にフォーム入力・情報収集・Web アプリのテストやデバッグを任せられる機能。
- **メリット**：認証済みのブラウザをそのまま使えるため、手作業の確認や入力を減らせる。
- **機能詳細**：
  - Chrome や Edge などの Chromium 系ブラウザで、GitHub Copilot の Chrome 拡張とあわせて動作
  - 隔離されたタブグループ内で実行
  - computer use と併用可能
- **出典**：https://github.blog/changelog/2026-11-17-github-copilot-app-microsoft-ignite-releases/

### GitHub Copilot app の GitHub Enterprise Server（GHES）対応
- **提供状況**：GA（Copilot app 1.2.0 以降。従来はオプトインのプレビュー）
- **概要**：GHES のアカウントを追加し、リモートリポジトリ・Issue・PR を Copilot app で扱える機能。
- **メリット**：オンプレミスの GHES 環境でも同じ app で作業できる。
- **出典**：https://github.blog/changelog/2026-11-17-github-copilot-app-microsoft-ignite-releases/

### GitHub Copilot for JetBrains の Ignite 向け更新
- **提供状況**：段階的に展開（機能ごとに異なる）
- **概要**：JetBrains IDE 向けの Copilot に、実行環境・リモート・音声などの機能を追加した更新。
- **メリット**：IDE を変えずに、他クライアントとのセッション連携やクラウド実行を使える。
- **機能詳細**：
  - クラウド sandbox：GitHub ホストの隔離環境でセッションを実行。ローカル資源を消費せず並列実行が可能
  - リモートアクセス（オプトイン）：Copilot チャットを VS Code や Copilot app など他クライアントから利用
  - Browser use（Chrome 拡張と併用）、オンデバイス音声入力、split mode のリモート開発に対応
  - エンタープライズ管理設定では、管理者のポリシーで許可しない限り Claude・Codex を無効化
  - Copilot Fusion は管理者設定の tier 既定値を適用。コードレビューは Copilot agent review engine を使用
- **出典**：https://github.blog/changelog/2026-11-17-github-copilot-in-jetbrains-ignite-releases/

---


### GitHub Copilot の Microsoft Agent 365 連携
- **提供状況**：提供開始
- **概要**：GitHub Copilot の agent 活動データを Microsoft Agent 365 にストリーミングし、他の AI ワークロードとあわせて確認できる機能。
- **メリット**：Copilot クライアントをまたいだ活動の監査や利用傾向の把握、リスク調査に活用できる。
- **機能詳細**：
  - GitHub.com の cloud agents、Copilot CLI、VS Code、Visual Studio、JetBrains・Eclipse などのパートナー IDE の活動を確認
  - ユーザーセッションのプロンプト・応答・ツール呼び出しや利用傾向を Agent 365 で確認
  - Microsoft Purview と Defender で追加のリスク情報を参照し、調査やリスク軽減に活用
- **出典**：https://github.blog/changelog/2026-11-17-monitor-github-copilot-activity-through-microsoft-agent-365/

## 2. Azure DevOps

### Copilot Code Review for Azure DevOps
- **提供状況**：GA
- **概要**：Azure Repos の PR で、Copilot にコードレビューを依頼できる機能。
- **メリット**：レビューの初動を自動化し、人のレビュー負荷を減らせる。
- **機能詳細**：
  - 任意の PR でレビューを依頼可能
  - ブランチポリシーを追加すると、PR 作成時に自動でレビューを実行
  - インラインコメントと修正提案を残し、PR 上で適用・解決できる
- **出典**：https://devblogs.microsoft.com/devops/azure-devops-and-github-start-your-agentic-journey-where-you-are/

### Copilot Autofix（GitHub Advanced Security for Azure DevOps）
- **提供状況**：パブリックプレビュー（Sprint 282 のリリースノートでは Agentic Autofix の名称）
- **概要**：セキュリティアラートの修正を、Copilot coding agent が PR として作る機能。
- **メリット**：アラートの調査から修正案の作成までの手間が減る。
- **機能詳細**：
  - 対象：脆弱な OSS 依存関係、CodeQL とサードパーティツールの code scanning アラート
  - アラートで Generate fix を選ぶと、agent がリポジトリを分析し、説明付きの修正 PR を作成
  - 開発者は PR で内容を確認してからマージ
- **出典**：https://devblogs.microsoft.com/devops/azure-devops-and-github-start-your-agentic-journey-where-you-are/ ／ https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-282-update

### Azure DevOps Remote MCP Server
- **提供状況**：GA（2026/8〜。Microsoft Foundry・Copilot Studio にも対応）
- **概要**：Microsoft がホストする MCP エンドポイントで、Copilot などを Azure DevOps のプロジェクトに接続する仕組み。
- **メリット**：インストール不要で、Entra ID 認証により安全に work item・PR・リポジトリ・パイプラインへアクセスさせられる。
- **機能詳細**：
  - Visual Studio、VS Code、Copilot CLI、GitHub Copilot app で設定可能
  - バックログから優先度の高い work item を探し、その説明から agent セッションを開始できる
  - 指示次第で、ブランチ・コミット・PR を work item に紐づけ、状態更新やコメント追加も行う
- **出典**：https://devblogs.microsoft.com/devops/azure-devops-and-github-start-your-agentic-journey-where-you-are/ ／ https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-278-update

### Azure DevOps Plugin in Microsoft Copilot Cowork
- **提供状況**：提供開始（Sprint 282）
- **概要**：Copilot Cowork から Azure DevOps のプロジェクトを直接操作できるプラグイン。
- **メリット**：アプリを切り替えずに、バックログ整理や bug の仕分けができる。
- **機能詳細**：
  - work item、PR、テストプラン、パイプラインなどにアクセス
  - バックログのレビュー、bug のトリアージ、機能要望の構造化された work item 化を支援する組み込みスキル付き
- **出典**：https://learn.microsoft.com/en-us/azure/devops/release-notes/2026/sprint-282-update

---

## 3. Azure SRE Agent

背景：2026/3 に GA。Microsoft 社内では 11,000 以上の agent が稼働しており、GA 時点の約 7 倍（Azure の運用系アップデート記事より）。

### Teams への参加
- **提供状況**：パブリックプレビュー
- **概要**：インシデント対応中の Teams チャットに、SRE Agent を「チームメイト」として追加できる機能。
- **メリット**：全員が同じスレッドで同じ調査結果を見られ、対応が分散しない。
- **機能詳細**：
  - Microsoft Entra に専用のエージェントユーザーを持ち、@メンションで呼び出せる
  - 接続済みのシステムから証拠を集め、スレッドに返信
  - 複数クラウドにまたがる調査にも対応
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

### Microsoft Entra Agent ID／Agent 365 連携
- **提供状況**：パブリックプレビュー
- **概要**：SRE Agent に専用の ID を持たせ、組織のガバナンス対象にする機能。
- **メリット**：agent の操作を、Entra や Azure のアクティビティログで agent 自身の名前で追跡できる。
- **機能詳細**：
  - 従来のマネージド ID（システム割り当て／ユーザー割り当て）に加え、Entra Agent ID を利用可能
  - Microsoft Agent 365 を通じ、テナントの agent レジストリで SRE agent を検出し、Defender と Purview で監視
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

### AWS・Google Cloud コネクタ
- **提供状況**：パブリックプレビュー
- **概要**：Azure だけでなく、AWS と Google Cloud の環境も調査できる組み込みコネクタ。
- **メリット**：ワークロードを移したり、別コンソールで調査し直したりせずに、マルチクラウドの障害を 1 つの調査にまとめられる。
- **機能詳細**：
  - AWS：AWS MCP Server のツールを使用。IAM ロールを引き受ける
  - Google Cloud：組み込みの gcloud CLI を使用。Workload Identity Federation で接続
  - どちらも Azure マネージド ID からのフェデレーションで、アクセスキーやサービスアカウントキーの管理は不要。カスタムコネクタや MCP サーバーの構築も不要
  - AWS はアカウントごとに接続を追加。Google Cloud は 1 接続で、権限のある複数プロジェクトにアクセス可能
  - 参照できる範囲は、各クラウドの IAM と設定した承認で制御
- **出典**：https://techcommunity.microsoft.com/blog/AppsonAzureBlog/azure-sre-agent-now-natively-supports-aws-and-google-cloud/4569556

### Agent collaboration（A2A）
- **提供状況**：パブリックプレビュー
- **概要**：オープンな A2A プロトコルで、他チームの agent に質問できる機能。
- **メリット**：インシデントの担当を保ったまま、他チームの知見を借りられる。
- **機能詳細**：
  - 受け側の agent は自身のツールと権限で回答
  - 受け側のチームが、呼び出し元ごとに承認
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

### Customer Managed Keys（CMK）によるデータ暗号化
- **提供状況**：パブリックプレビュー
- **概要**：SRE Agent のデータを、顧客管理のキーで暗号化する機能。
- **メリット**：本番環境向けのセキュリティ・コンプライアンス要件に対応しやすくなる。
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

### 利用場所の拡大
- **提供状況**：いずれもパブリックプレビュー
- **概要**：運用作業を始める場所から、SRE Agent を呼び出せるようにした更新。
- **機能詳細**：
  - Azure Container Apps ポータル：コンテナアプリで Debug with Azure SRE Agent を選択。デプロイ不要で、読み取り専用、利用者自身の Azure ID で動作
  - Azure CLI：ターミナルやスクリプトから SRE Agent を操作
  - Grafana：Talk to AI でダッシュボード作成、メトリクスの質問、スパイクの原因リソースの特定
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

### Connector Triggers
- **提供状況**：パブリックプレビュー
- **概要**：外部の出来事をきっかけに、agent のワークフローを開始する機能。
- **機能詳細**：
  - トリガー：Outlook のメール、GitHub の Issue、Azure DevOps の work item
- **出典**：https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607

---

## 関連：Azure の運用系アップデート（参考）
- ARM MCP Server：リソースの読み取りに加え、作成・管理・更新にも対応。Azure Policy がポータルと同様に agent の変更にも適用される
- Azure Copilot の spaces とカスタムスキル：パブリックプレビュー。環境ごとの文脈と運用知識を保持
- Azure Copilot observability agent：アラートを自動調査につなげ、50 以上のサービスに対応。1 アラートあたり約 30 分の削減
- 出典：https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831
