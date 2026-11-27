# GHCP をエンタープライズで使うための知識整理と、Microsoft の AI ストーリー

目的：GitHub Copilot（GHCP）を企業で使う際のガバナンス・コスト管理を、セキュリティ・Microsoft 365 の世界とつなげて語れるようにする。
- 事実は、Ignite 2026 と GitHub Universe ’26 の公式記事に基づく（出典は各節に記載）。
- 「推測・解釈」と書いた箇所は、公式記事の主張ではなく、資料をつなげた筆者の整理。話すときは区別すること。
- 詳細な機能一覧は `2026-11-ms-ignite.md`（Developer）、`2026-11-ms-ignite-non-dev.md`（それ以外）、`2026-11-github-universe.md` を参照。

---

## 1. ストーリーの骨格（1 分で話す版）

1. **agent は「働く主体」になった。** Copilot は Chat・Cowork・Code・Autopilot へ広がり、Satya は「Copilot is the new OS for work」と表現した。コーディングも業務も 1 つの Copilot の中の形の違いとして描かれる。
2. **主体が増えると、管理対象が人からエージェントに広がる。** そこで Microsoft は、agent を人と同じように ID・台帳・ポリシー・監査の対象にする層を作った。それが Entra Agent ID と Agent 365。
3. **管理は 4 つの問いに分解できる。** 誰か（ID）／何を知っているか（文脈・データ）／何をしてよいか（権限・ポリシー・sandbox）／いくらか（コスト）。
4. **agent は守る対象であり、守る側でもある。** Defender・Perception・MDASH は、agent の脅威への防御と、agent による脆弱性発見・防御の両面を担う。
5. **GHCP はこの全体の「開発者向けの出口」。** GHCP の管理は、GitHub 側の設定だけで完結せず、Entra・Defender・Agent 365・課金基盤とつながっていく。

> 一言でいうと：「agent に ID を与え、文脈を与え、権限と予算の枠を与え、その行動を見張る。GHCP はその上で動く開発者向けの agent」。

---

## 2. 4 つの問いで整理する（管理の地図）

| 問い | Microsoft の答え | GHCP との接点 |
|---|---|---|
| ① 誰か（Identity） | Entra Agent ID。agent を人と区別して台帳化し、Conditional Access などを適用 | GitHub Copilot CLI にもローカル agent として Entra Agent ID を付与（プレビュー）。SRE Agent も Entra Agent ID を取得可能 |
| ② 何を知っているか（Context） | Microsoft IQ（Work IQ・Fabric IQ・Foundry IQ・Web IQ）。MCP で配布 | 文脈系の機能は GitHub Copilot からも利用可（GA）。Azure DevOps Remote MCP Server |
| ③ 何をしてよいか（Control） | Agent 365 の Management Rules、Defender のランタイム保護、Foundry の Agent controls、Azure Policy | GHCP のポリシー（Default policy、model policy API、managed settings enforcement）、sandbox、agent merge |
| ④ いくらか（Cost） | Copilot Credits、Cost management、Business Analytics | GitHub Enterprise with Copilot Access は AI クレジットの従量課金。Agent 365 Business Analytics で GitHub Copilot のコストも比較・可視化できる |

---

## 3. 主要コンポーネントの解説

### 3-1. Agent 365：agent のコントロールプレーン
- 位置づけ：組織内の agent を観測・ガバナンス・保護する基盤。2026/5 に GA。M365 E7 に含まれ、単体では 1 ユーザー月 $15（agent を管理・スポンサーする人、または agent で仕事をする人が対象）。
- できること：registry で agent を一覧化／所有者なし・非稼働・リスクのある agent の発見／Management Rules で自動ブロックやポリシー適用／Azure API Management 連携で AI 資産（agent・ツール・モデル・MCP サーバー）を自動検出／Entra のネットワーク制御を Copilot Studio agent とローカル agent に拡張。
- Ignite での拡張：他社プラットフォーム（Salesforce、Amazon、Google、Databricks、Snowflake、Anthropic、OpenAI など）の agent にも Entra Agent ID を付与。60 種類超のローカル agent（Claude Code、GitHub Copilot CLI など）と MCP サーバーを検出。
- GHCP との関係（解釈）：開発者の PC で動く Copilot CLI などの「ローカル agent」は、従来は IT から見えにくい領域だった。Agent 365 + Defender + Global Secure Access は、そこを見えるようにする。
- 出典：https://www.microsoft.com/en-us/security/blog/2026/05/01/microsoft-agent-365-now-generally-available-expands-capabilities-and-integrations/ ／ https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753 ／ https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-agent-365---september-2026/4560803

### 3-2. Microsoft Entra Agent ID：agent の身元
- 目的：agent を人と区別できる ID にし、ライフサイクル管理、Conditional Access、ID リスク評価、アクセス取り消しを可能にする。
- 広がり：Microsoft 製 agent、Foundry の自律 agent（専用の Agent ユーザー、メールボックスなど）、Autopilot、SRE Agent（監査ログに agent 自身の名前で記録）、他社 agent、ローカル agent。
- 語りどころ：「agent の行動を、人の行動と混ぜずに監査できる」ことが、責任の所在を示す出発点。
- 出典：https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753 ／ https://techcommunity.microsoft.com/blog/appsonazureblog/what%E2%80%99s-new-in-azure-sre-agent-at-microsoft-ignite-2026/4573607 ／ https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/

### 3-3. MDASH（Codename MDASH）：セキュリティ側の multi-model agentic scanning
- 位置づけ：コードの脆弱性を、100 以上の専門 agent と複数モデルで「発見→議論→検証（悪用可能かの証明）」するスキャン基盤。Microsoft Security の Autonomous Code Security チームが開発。
- 状況：2026/5 に限定プライベートプレビュー、Build 2026 で拡大プレビュー。Ignite では BRK319 セッションで、顧客の発見例や社内での効果が解説された。一般提供の発表は、確認できた範囲ではなし。関心がある場合は Microsoft のアカウント担当経由で相談する形（Build 時の案内）。
- 設計思想：モデル非依存（モデルを入れ替えても、検証・証明のインフラはそのまま）。高性能モデル、蒸留モデル、独立した別モデルの役割分担でコストと精度を両立。
- GHCP・GitHub との関係：GitHub Code Security（CodeQL）が全 PR で行う意味解析を補完し、ロジックの欠陥、競合状態、AI 特有のリスク（プロンプトインジェクションなど）を狙う。Defender for Cloud と GitHub Code Security の連携（GA）で、ランタイムのリスクをコード側へ結びつける。
- 語りどころ（解釈）：GHCP などで「コードを書く速度」が上がるほど、「脆弱性を見つける速度」も agent で上げる必要がある。MDASH はその防御側の答え。Universe の AI Scan・Agentic Autofix と同じ流れ（発見と修正の自動化）にある。
- 出典：https://tech.hub.ms/all/videos/find-and-fix-code-vulnerabilities-faster-with-codename-mdash-brk319 ／ https://www.infoq.com/news/2026/05/microsoft-mdash/ ／ https://www.microsoft.com/en-us/security/blog/2026/05/12/defense-at-ai-speed-microsofts-new-multi-model-agentic-security-system-tops-leading-industry-benchmark/ ／ https://techcommunity.microsoft.com/blog/microsoftdefendercloudblog/start-secure-stay-secure-how-microsoft-is-closing-the-gap-from-code-to-runtime/4524580

### 3-4. Microsoft Perception：エージェント型セキュリティの傘
- red（攻撃経路の検証）／blue（トリアージ・調査・検知作成）／green（露出の特定と是正）の agent。blue の 4 種と Recon Agent は GA。
- 「agentic insider」への対策：agent が内部者のように権限を持つ前提で、Entra ID Governance の dynamic permissions（タスク単位・期間限定）などを提供（限定プレビュー）。
- 注意：MDASH が Perception の一部として提供されるかは、確認できた記事からは不明。別々に語ること。
- 出典：https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/ ／ https://techcommunity.microsoft.com/blog/perception-blog/whats-new-with-microsoft-perception-at-ignite-2026/4571834

### 3-5. Defender / Entra / Purview：agent を守る・見る・記録する
- Defender：ローカル agent（Claude Code、GitHub Copilot CLI など）のランタイム保護が Windows で GA。他社クラウド agent の態勢管理（プレビュー）。ID 悪用（device code フィッシング → Copilot CLI の悪用）を検知し、アカウント無効化まで自動化。
- Entra Global Secure Access：agent の通信先・MCP サーバー・リソースをネットワークで可視化・制限。
- Purview：agent の活動追跡、調査、監査・コンプライアンスの証跡（Ignite のデータ保護セッションの案内で、Purview・Defender・Entra の連携が説明されている）。
- 出典：https://techcommunity.microsoft.com/blog/microsoftthreatprotectionblog/ignite-2026-whats-new-in-microsoft-defender--sentinel/4569975 ／ https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-data-at-microsoft-ignite-2026-plan-your-experience/4573071

### 3-6. コスト：Copilot Credits と GitHub 側の課金
- Microsoft 側：Copilot Credits が AI 消費の共通単位（現時点で 1 クレジット = 1 セント）。M365 管理センターの Cost management で、従量課金の有効化、支出ポリシー（ID・リソース単位、累計・ユーザー別の月次上限、アラート、利用可能モデルの制御）、Graph API による自動化。Business Analytics で組織・部門別、サービス・モデルプロバイダー別、ユースケース別に可視化し、価値（時間・金額）と対比。
- GitHub 側：GitHub Enterprise with Copilot Access（GA、営業経由）。GHE ライセンスで全員が Copilot を使えるが、シートごとの月次 AI クレジットはなく、最初のリクエストから企業の予算に対する従量課金。予算がなくても補完と NES は使え、Chat・コードレビュー・クラウド agent は予算が必要。
- Azure DevOps 利用でも同様：GHEC に Copilot アクセスが含まれ、GitHub Copilot app の Azure DevOps 連携も対象。AI 利用は AI クレジットで別課金、既存顧客は段階的に移行。
- つながり：Agent 365 Business Analytics では GitHub Copilot と Cowork のコスト比較ができると説明されている。ただし、GitHub 側の予算設定と、Microsoft 365 管理センターの支出ポリシーがどう連動するか（設定が一元化されるのか）は、確認できた資料では不明。導入前に要確認。
- 出典：https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot/ ／ https://devblogs.microsoft.com/devops/azure-devops-and-github-start-your-agentic-journey-where-you-are/ ／ https://techcommunity.microsoft.com/blog/microsoftmechanicsblog/manage-ai-cost--roi-with-copilot-and-agent-365/4574647 ／ https://learn.microsoft.com/en-us/copilot/plan/usage-based-billing-overview-copilot-credits ／ https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-setup

### 3-7. GitHub 側のガバナンス（Universe ’26 より）
- Default policy for new features（GA）：未設定の GA 機能に既定ポリシーを一括適用。Preview 機能はオプトインのまま。
- Copilot model policy API（GA）：モデルのポリシーを REST API で管理。
- Enterprise managed settings enforcement：起動時に最新ポリシーを取得できなければ動かない（fail closed）。対応は Copilot CLI・VS Code・Copilot app。
- sandbox（クラウドは GA）：agent の実行環境を隔離。
- Actions workflow lockfile、Package Firewall、Dependabot の到達可能性分析など：サプライチェーン側の統制。
- 詳細：`2026-11-github-universe.md`
- JetBrains 版の更新でも、管理設定により Claude・Codex は管理者が許可しない限り無効化される（Ignite 時の Changelog）。出典：https://github.blog/changelog/2026-11-17-github-copilot-in-jetbrains-ignite-releases/

---

## 4. 「つながり」をどう語るか（ナラティブ案）

### 流れ A：基盤 → 管理 → 防御 → 価値
1. **Microsoft Copilot harness**：GitHub が作った agent 基盤を Microsoft 製品で共通化（Universe）。どの画面でも同じ agent が動く。
2. **Microsoft IQ**：その agent に、仕事・業務データ・非構造化情報・Web の文脈を与える（Ignite）。MCP で GitHub Copilot からも使える。
3. **Entra Agent ID + Agent 365**：増えた agent を、人と同じ枠組みで管理する。
4. **Defender / Perception / MDASH**：agent を守り、agent で守る。
5. **Cost management / Business Analytics**：使った分を可視化し、価値と対比する。「トークンではなく、完了した作業で測る」というメッセージ。

### 流れ B：開発者の 1 日で語る
- 朝：GitHub Copilot app で Azure DevOps の work item から agent を起動（Remote MCP Server）→ PR で Copilot Code Review が自動実行 → Autofix が脆弱性修正 PR を作る。
- 昼：ローカルの Copilot CLI を、Defender が検出して Entra Agent ID を付与し、危険な指示はブロック。
- 夜：本番で障害 → SRE Agent が Teams のインシデントチャットに参加し、AWS・GCP も含めて調査。GitHub の Issue や Azure DevOps の work item をトリガーにも使える。
- 全体を通じて：Agent 365 で台帳管理され、Business Analytics でコストが見える。

### 想定される問いと答えの方向性
- 「なぜ GHCP のために M365 / Entra の知識が必要か？」→ agent の ID・アクセス・データ・ネットワークの統制は、GitHub の外（Entra・Defender・Purview）にある。Copilot CLI のようなローカル agent は Agent 365 の管理対象にもなる。
- 「コストはどこで管理するのか？」→ GitHub は GHE の予算で従量課金。Microsoft 側は Copilot Credits と Cost management。両者の連動は要確認。
- 「GitHub と Microsoft はどう役割分担しているのか？」→ 解釈：GitHub は開発者体験・コード・CI・サプライチェーンの統制、Microsoft は ID・端末・ネットワーク・データ・コスト・横断的な agent 管理。harness、モデル（Code 2）、MCP・IQ が両者をつなぐ。

---

## 5. 確認が必要な点（話す前のチェックリスト）
- MDASH の提供形態：Ignite 時点で GA ではない可能性が高い。最新はアカウント担当・Microsoft Security のプレビュー窓口で確認
- GitHub 側の予算と Microsoft 365 の支出ポリシーの連動範囲
- Agent 365 の GHCP 関連の対応範囲（ローカル agent 検出は Copilot CLI が中心。プレビュー）
- ローカル agent のランタイム保護は Windows で GA（Mac は未確認）
- 検索結果の要約のみで確認した項目は、出典の原文で最終確認すること
