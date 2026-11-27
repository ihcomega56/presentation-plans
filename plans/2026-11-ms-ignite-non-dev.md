# Microsoft Ignite 2026 アップデート一覧（Developer 関連以外）

元資料：Microsoft Ignite 2026（2026/11/17〜）の公式ブログ・Book of News・各製品ブログ（2026/11/27 時点で、検索結果に表示された要約の範囲で確認）
- Developer 関連（GitHub / Azure DevOps / SRE Agent）は `2026-11-ms-ignite.md` を参照。ここではそれ以外を扱います。
- 提供状況は各記事の記載どおりです。公式ページ本文は取得できなかったため、記載のない詳細は出典を参照してください。
- 網羅ではなく、「GHCP を企業で使う文脈」と「MS の AI ストーリー」に関わるものを中心に選んでいます。

---

## 早見表

| カテゴリ | 機能名 | 提供状況 |
|---|---|---|
| 1. 全体像 | Copilot が「仕事の OS」／Microsoft IQ（Work IQ・Fabric IQ・Foundry IQ・Web IQ） | 一部 GA |
| 2. Copilot（M365） | Home（Chat + Cowork）、Office in Copilot | GA |
| | Copilot Managed Runtime | GA |
| | Code | 数週間以内に GA 予定 |
| | Autopilot | Frontier 顧客へ順次提供 |
| | Cowork の価値測定（作業量ベース） | Frontier Public |
| 3. エージェント管理 | Agent 365（Entra Agent ID の対象拡大、ローカル agent 検出ほか） | 2026/5 GA。Ignite で拡張（一部プレビュー） |
| | Agent 365 Business Analytics | 発表 |
| | Cost management（Copilot Credits） | 提供中（対象サービス順次拡大） |
| 4. セキュリティ | Microsoft Perception（red / blue / green team agents） | 一部 GA・一部プレビュー |
| | Defender：ローカル agent のランタイム保護（Windows） | GA |
| | Defender：他社 agent の態勢管理（Bedrock / Vertex AI / Claude など） | プレビュー |
| | 統合 SOC（Sentinel SIEM 機能 + 90 日保持） | 対象ライセンスに提供 |
| | Codename MDASH | 限定／拡大プレビュー（Ignite セッション BRK319） |
| 5. Foundry・モデル | Foundry Agent Service の更新（Agent controls、egress 制御ほか） | GA／プレビュー混在 |
| | Microsoft Copilot harness（Foundry） | パブリックプレビュー |
| | MAI の Code 2 / Code 2 Flash、Microsoft-Decision-1.1、MAI Licensed Weights | Code 2 系・Decision-1.1 は GA |
| 6. Azure・データ | Azure HorizonDB、Fabric HorizonDB、Database Hub、Fabric apps | HorizonDB・Database Hub・Fabric apps は GA、Fabric HorizonDB はプレビュー |
| | Azure Resource Manager MCP Server／Azure Copilot の更新 | 一部プレビュー |

---

## 1. 全体像（キーノートのメッセージ）

### Copilot は「仕事の OS」
- **要点**：Chat・Cowork・Code・Autopilot という複数の形を 1 つの Copilot に束ね、知識労働・コーディング・業務プロセスを 1 つの体験にする、という方針。
- **機能詳細**：
  - 裏側では、適切な知能を適切な文脈・形に当てはめる「モデルシステム」が動く
  - Salesforce を Copilot に取り込むなど、パートナー連携も拡大
  - Agent 365 を「AI 利用の ERP」に例え、Business Analytics を発表
- **出典**：https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/

### Microsoft IQ（文脈の層）
- **提供状況**：文脈系の機能は GA（Copilot・GitHub Copilot・Foundry・MCP 対応の任意の agent harness で利用可）
- **概要**：エージェントに、企業の知識と文脈を与える層。
- **機能詳細**：
  - Work IQ：仕事のデータと意思決定の背景（M365 の 19.5 エクサバイト超のデータが対象）
  - Fabric IQ：ビジネスデータと指標の意味づけ。Excel・GitHub Copilot・ChatGPT・Claude にも連携
  - Foundry IQ：非構造化データと業務データからエンタープライズのナレッジグラフを作成
  - Web IQ：実世界の情報
  - 数百の新コネクタ。業務プラグイン（business plugins）を組織内で共有・継承
- **出典**：https://news.microsoft.com/events/ignite/2026/book-of-news/

---

## 2. Copilot（Microsoft 365）

### Home・Office in Copilot・Copilot Managed Runtime・Code・Autopilot
- **提供状況**：Home／Office in Copilot／Managed Runtime は GA、Code は数週間以内に GA 予定、Autopilot は Frontier 顧客へ順次提供
- **機能詳細**：
  - Autopilot：テナント内で動く常時稼働の自律 agent。専用の ID・メモリ・ツールを持ち、Teams・Outlook などで @メンション可能。Work IQ で既存の権限の範囲内で動き、重要な操作の前に確認を挟める
  - Autopilot は Entra 上に専用の Agent ユーザーと ID を持ち、Conditional Access・ID Protection・アクセスガバナンスを適用できる
  - Copilot Managed Runtime：アプリを安全にホスト・管理（利用は Copilot Credits を消費）
  - Cowork の価値測定：トークンではなく「完了した作業」で投資を測る（作業内容、人が行った場合の所要時間、Cowork が担った割合から時間と金額を推定）
- **出典**：https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/

---

## 3. エージェント管理・コスト

### Agent 365
- **提供状況**：2026/5 に商用顧客向け GA。Microsoft 365 E7 に含まれる、または単体で 1 ユーザーあたり月 $15。Ignite で拡張
- **概要**：組織内の AI agent を、観測・ガバナンス・保護する管理基盤（コントロールプレーン）。
- **メリット**：Microsoft 製でも他社製でも、人と同じように agent を台帳管理し、ID・アクセス・データ保護・ネットワークの統制を掛けられる。
- **機能詳細（Ignite）**：
  - 接続プラットフォームの拡大：Salesforce Agentforce、Amazon AgentCore、Google Vertex AI、Databricks、Snowflake、Anthropic Claude Managed Agents、OpenAI、Oracle、SAP、ServiceNow、UiPath などの agent が自動で Entra Agent ID を取得（12 月に展開完了予定）
  - Defender と Entra Global Secure Access が 60 種類超のローカル AI agent（Claude Code、GitHub Copilot CLI など）と、設定済みの MCP サーバーを検出。ローカル agent にも Entra Agent ID を付与（GitHub Copilot CLI・Claude Code から。プレビュー）
  - データ保護は、クラウドと対応デバイス上の agent に追従
  - 9 月の更新：registry の AI モード（自然言語での検索、プレビュー）、Agent Management Rules（条件に応じた自動ブロックやポリシー適用、プレビュー）、Azure API Management 連携（9/30 から展開）
- **出典**：https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753 ／ https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/ ／ https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-agent-365---september-2026/4560803

### Agent 365 Business Analytics と Cost management
- **提供状況**：Business Analytics は Ignite で発表。Cost management は提供中で、対象サービスを順次拡大（Cowork、WorkIQ、Code、Copilot Managed Runtime。Copilot Studio は 10 月予定）
- **概要**：AI の利用量とコストを可視化し、上限（ガードレール）を設定して、価値と結びつける「AI の FinOps」。
- **機能詳細**：
  - 単位は Copilot Credits（現時点で 1 クレジット = 1 セント）
  - Business Analytics：組織・部門・職種などの切り口で、サービス別・モデルプロバイダー別・ユースケース別に支出を内訳表示。GitHub Copilot と Cowork などの比較もできる
  - Microsoft 365 管理センターの Cost Management で、従量課金（Azure サブスクリプション連携）を有効化し、支出ポリシーを作成。ID またはリソース（共有 agent など）単位で、累計・ユーザー別の月次上限、アラート、利用可能なモデルを設定
  - 課金方法：Copilot Credit 事前購入プラン（P3）、従量課金、事前購入キャパシティパック
  - Microsoft Graph の Cost Management API で、ポリシーの管理と消費の監視を自動化
- **出典**：https://techcommunity.microsoft.com/blog/microsoftmechanicsblog/manage-ai-cost--roi-with-copilot-and-agent-365/4574647 ／ https://learn.microsoft.com/en-us/copilot/plan/usage-based-billing-overview-copilot-credits ／ https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-setup

---

## 4. セキュリティ

### Microsoft Perception
- **提供状況**：エージェント型 SOC の blue team agents 4 種と Recon Agent は GA。Web App Pen Test Agent・green team 系の一部はプレビュー
- **概要**：red（攻撃経路の発見と検証）／blue（トリアージ・調査・検知作成）／green（露出の特定と是正の調整）の専門 agent で防御を行う構想。
- **機能詳細**：
  - blue team agents：Alert Triage、Attack Investigation、Detection Authoring、Threat Intelligence の各 Agent（GA）
  - サードパーティ（Okta・Salesforce・AWS など）のシグナルも推論対象に
  - 「agentic insider」対策：Entra ID Governance の dynamic permissions（タスク単位・期間限定のアクセス）、Conditional Access の dynamic controls（限定プレビュー）
  - Microsoft 365 E7 と組み合わせ、agent の台帳・アクセス・挙動を一貫して調査
  - Defender Suite・M365 E5・E7 の対象顧客に Sentinel SIEM 機能、90 日の既定保持、500 超のコネクタ、データレイクを提供
- **出典**：https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/ ／ https://techcommunity.microsoft.com/blog/perception-blog/whats-new-with-microsoft-perception-at-ignite-2026/4571834

### Defender：AI agent の保護
- **提供状況**：ローカル agent のランタイム保護（Windows）は GA、他社クラウド agent の態勢管理はプレビュー
- **機能詳細**：
  - agent ループの要所を検査し、悪意ある指示を実行前にブロック。対象は Claude Code、GitHub Copilot CLI、OpenClaw、ChatGPT Desktop など
  - Amazon Bedrock、Google Gemini、Vertex AI、Anthropic Claude 上の agent を、Copilot Studio・Foundry の agent と同じインベントリでリスク評価
  - ID を悪用する攻撃（例：device code フィッシングで開発者の GitHub アカウントを奪い、GitHub Copilot CLI を悪用）を検知し、アカウント無効化やセッション取り消しで自動遮断
- **出典**：https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975

### Codename MDASH（Microsoft Security の multi-model agentic scanning harness）
- **提供状況**：2026/5 に限定プライベートプレビューで公開。Build 2026 で拡大プレビュー。Ignite では Developer 向けセッション BRK319 で解説（Ignite での一般提供の発表は確認できず）
- **概要**：100 以上の専門 AI agent と複数モデルを組み合わせ、コードの脆弱性を発見・議論・検証（exploitable かの証明）まで行うスキャン基盤。Microsoft の Autonomous Code Security チームが開発（DARPA AI Cyber Challenge 優勝チームの Team Atlanta のメンバーを含む）。
- **メリット**：理論上の警告ではなく、「悪用可能と検証済み」の指摘に絞れる。モデルを入れ替えても周辺の検証基盤はそのまま使える。
- **機能詳細**：
  - 構成：高性能モデルを主推論、蒸留モデルを低コストの議論役、別の高性能モデルを独立した反論役に使う
  - 実績（Microsoft 公表）：Windows のネットワーク・認証スタックで 16 件の新規脆弱性（Critical の RCE 4 件を含む）、CyberGym ベンチマークで 88.45%、管理テストで仕込んだ 21 件の脆弱性をすべて検出（誤検知なし）
  - GitHub Code Security（CodeQL）を補完する位置づけ。ロジックの欠陥、競合状態、プロンプトインジェクションなどを対象
  - Defender for Cloud と GitHub Code Security のネイティブ連携は GA（ランタイムのリスクを PR 上の検出に結びつける）
- **出典**：https://tech.hub.ms/all/videos/find-and-fix-code-vulnerabilities-faster-with-codename-mdash-brk319 ／ https://www.microsoft.com/en-us/security/blog/2026/05/12/defense-at-ai-speed-microsofts-new-multi-model-agentic-security-system-tops-leading-industry-benchmark/ ／ https://techcommunity.microsoft.com/blog/microsoftdefendercloudblog/start-secure-stay-secure-how-microsoft-is-closing-the-gap-from-code-to-runtime/4524580

---

## 5. Foundry・モデル

### Foundry Agent Service の更新
- **機能詳細**：
  - Agent controls（パブリックプレビュー）：決定的ルール・安全分類器・LLM 判定で、agent が行おうとする操作を実行前に評価（例：上限を超える送金をツール実行前に拒否）
  - hosted agent の egress 制御と Azure Policy によるガバナンス（パブリックプレビュー）
  - 外部 agent（他クラウドやオンプレ）の登録とトレース・評価
  - 自律 agent：Entra の Agent ユーザーを持ち、専用のメールボックス・予定表・OneDrive で動作。責任を持つ管理者を指名
  - A2A ツール（GA）、音声 agent（GA）、Work IQ・Fabric IQ 連携（プレビュー）
  - Microsoft Copilot harness（パブリックプレビュー）：agent ループと sandbox を Microsoft が運用
  - 継続的改善ループ（ライブシグナル・評価・agent optimizer）
- **出典**：https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/ ／ https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/

### MAI のモデル
- **提供状況**：Code 2 / Code 2 Flash は GA（GitHub Copilot のモデルピッカーと Copilot Fusion、Foundry で利用可）。Microsoft-Decision-1.1 は GA
- **機能詳細**：
  - Code 2：日常的なエンタープライズのコーディング向けに、フロンティア級のコスト性能。Code 2 Flash は高頻度・高速な作業向け
  - MAI Licensed Weights：信頼された顧客に Microsoft AI のモデル重みを提供（Frontier Co. 経由）
- **出典**：https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/

---

## 6. Azure・データ（参考）

- Azure HorizonDB：PostgreSQL 互換のマネージド DB（GA）。ベクトルインデックス内蔵、GitHub Copilot・VS Code から利用可
- Fabric HorizonDB（パブリックプレビュー）、Database Hub in Fabric（GA）、Fabric apps（GA）。Fabric に Copilot Credits の従量課金オプション
- Azure Resource Manager MCP Server と Azure Copilot の更新（SRE Agent 側の資料を参照）
- 出典：https://azure.microsoft.com/en-us/blog/microsoft-ignite-2026-whats-new-in-azure-the-platform-purpose-built-for-ai/ ／ https://news.microsoft.com/events/ignite/2026/book-of-news/ ／ https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831
