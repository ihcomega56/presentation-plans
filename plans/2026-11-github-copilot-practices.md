# GitHub Universe '26で変わるGitHub Copilot

## 基本情報

- 対象者: 開発者、開発チームのリード、GitHub Copilot管理者
- 目的: GitHub Universe '26で発表・提供されたアップデートを起点に、日常の開発での使い方と、品質を保ちながら利用量を最適化する考え方を紹介する
- 想定尺: 約30分（スライドごとの時間配分は設けない）
- 情報確認日: 2026-11-20

## 伝えたいこと

Universe '26のアップデートは、Copilotを「コードを書くときの補助」から、コンテキストを共有し、複数の作業を実行・レビューし、組織がガバナンスする開発基盤へ広げている。機能をすべて常時使うのではなく、仕事に合う機能を選び、利用量・品質・人の確認点を一緒に設計する。

## 全体構成

1. Universe '26でCopilotの開発体験に何が加わったかを俯瞰する。
2. 作業を実行する場所、モデル、コンテキスト、エージェントの使い分けを見る。
3. 繰り返し作業の自動化と、実行環境・レビューの安全策を確認する。
4. セキュリティ・管理・費用の視点を加え、チームでの導入方法につなげる。

## スライド案

| # | タイトル | Universe '26のアップデート | 活用例・コスト最適化TIP | 図・デモ |
|---|---|---|---|---|
| 1 | GitHub Universe '26で変わるGitHub Copilot | 今回は発表機能の羅列ではなく、開発者の仕事の流れに沿って、実行環境・モデル・コンテキスト・自動化・レビュー・ガバナンスの変化を見る。 | 一律に最高性能・最大自律性にせず、タスクに合う機能と確認範囲を選ぶ。 | 「依頼→文脈→実行→検証→運用」の全体像 |
| 2 | Copilotはどこで、どんな作業を動かすか | Microsoft Copilot harnessはCopilotクライアントを支える共通実行基盤として紹介。Copilot appのProjects、computer use、画像生成などが追加。harnessはGA、Foundry Agent Service経由はプレビュー。Projects、computer use、画像生成もプレビュー。 | 同じ作業でもローカル・クラウド・別ホストのどこで実行するかを選ぶ。GUI操作はAPIやCLIで安定して自動化できない場合に使い、画像生成は通常のコード作業とは別の利用枠・課金を確認する。 | appからProjectsを開き、開発タスクと実行先を整理 |
| 3 | モデルを選ぶ手間を減らし、難所に計算資源を使う | Copilot FusionはGA。Standard / High / Maxと、Single / Cascade / Critiqueでタスクごとに実行方法を選ぶ。MAI Code 1.1 Flash / Qwen3.8 Flash Nextを使うローカルモデル選択は実験的プレビューで、Fusion Standardのみ。Compare Modelsはプレビュー。 | 日常タスクはFusion Standard、自動選択から始め、難しい設計・デバッグにだけ高いeffortを選ぶ。Compare Modelsは使ったモデル数分のAIクレジットを消費するので、モデル選定時などに限定。ローカルモデルもルーティング判断にクラウドを使うため、完全オフラインとは説明しない。 | 同じ短い課題でFusionのeffortを切り替え、差分・品質・利用量を比較 |
| 4 | コンテキストを毎回貼るのではなく、再利用する | Connectors、Customization Marketplace、Copilot Memory、Dreamingがコンテキストとカスタマイズを拡張。SpaceはGitHub上の資料・リポジトリ等を集めてCopilotに参照させる現行機能。Connectors / Dreamingはプレビュー、Memoryは有料プランでGA。 | 共有SpaceやMemoryで同じ背景説明の繰り返しを減らす。ただしSpaceへの質問も利用量に含まれ、個別ファイルは全文が各質問の文脈になるため、常時必要な資料だけを置く。Dreamingも実行ごとにAIクレジットを使うので範囲・予算を決める。 | 小さなSpaceに設計資料とIssueをまとめ、必要な情報だけで質問 |
| 5 | Agent HQを「エージェントの統制・セッション管理」として捉える | VS CodeのAgentsウィンドウで並行セッションやリモート実行を扱う。Agent HQはエージェントをGitHubの開発フローへ統合する戦略・体験の呼び名で、独立した単一製品・ライセンスではない。現行の操作面はGitHubのAgentsタブ/パネルやCopilotホーム、各クライアントのセッション管理。Agentsウィンドウはプレビュー。 | 並列化は独立タスクに限る。各エージェントが別々にモデルを呼ぶため、所要時間が短くなっても総利用量は増えることがある。対象・終了条件・レビュー担当を先に決める。 | Issueからセッションを開始し、進行確認・ステアリング・PRレビューまで追う |
| 6 | 繰り返し作業をCopilot AutomationsとAgentic Workflowsへ | Copilot Automationsはローカル/クラウド、個人/共有の自動化を提供し、共有クラウド版もGA。GitHub Agentic Workflowsは10月28日にGA。MarkdownからActionsを生成し、Copilot以外のエージェントも選択可能。 | Issue分類やCI失敗の要約など、レビューしやすい反復作業から始める。AutomationsはAIクレジットに加えActions分数も確認。Agentic Workflowsは`gh aw forecast`で月次予測、`gh aw logs` / `gh aw audit RUN-ID`で実行別利用量を調べる。推定費用は実請求と照合する。 | CI失敗分析を行い、結果をsafe outputs経由でIssue等に返す |
| 7 | エージェントの作業範囲をSandboxで区切る | クラウドSandboxはGA、ローカルSandboxはクライアントごとにプレビュー/実験的機能を含む。ファイル、ネットワーク、認証情報へのアクセス範囲を制御する。 | リポジトリ変更や外部通信を伴うエージェント作業は、権限の広さと実行場所を作業に合わせて設定。sandboxを有効にした後も、依存取得など必要な通信だけを許可する。 | ローカルとクラウドでの作業範囲・ネットワーク境界の比較 |
| 8 | レビューを変更リスクに合わせる | Code Review Maxはプレビュー。Code review approvals、Stacked Pull Requests、Agent MergeはGA。 | 日常的な差分には標準レビュー、高リスク変更にだけMaxを使う。Maxの推定単価を踏まえて対象を選び、承認可能なファイル範囲は狭くする。Stacked PRで大きな変更を小さくレビューし、Agent Mergeは自動修正後も差分とCIを確認する。 | 大きな変更を小さなPRに分け、レビューとマージの流れを示す |
| 9 | セキュリティとサプライチェーンにもAIを適用 | Actions workflow lockfileはGA。Package FirewallとDependabotの到達可能性分析はプレビュー。Push protectionのAI検出シークレット、AI Scan for repositories、Scan for AI applications、Security canvasはプレビュー。AI Scan for PRsとAgentic AutofixはGA。 | 効果と課金単位を機能ごとに確認する。PR単位の検査と全リポジトリスキャンを混同せず、必要な対象・頻度に絞る。AI ScanやAutofixはAIクレジットやActions分数を使うものがあり、CIの実行量も含めて予算を見る。 | PRから検出・アラート・修正候補までのセキュリティフロー |
| 10 | 管理者は使える機能と費用の境界を整える | GitHub Enterprise with Copilot Access、Default policy for new features、Copilot model policy API、Enterprise managed settings enforcementなど、ライセンスと管理・ポリシー機能も拡張。 | 従量課金・共有AIクレジット・Actions分数など、機能ごとの予算責任者と利用状況を明確にする。既定ポリシーとモデル許可を組織で管理し、利用量・品質・手戻りを一緒に評価する。 | 利用者・管理者・予算管理者の責任境界 |
| 11 | 一つのIssueで、アップデートをつなぐ | ここまでの機能を、要件理解、実装委譲、文脈再利用、実行隔離、レビュー、自動化に沿って組み合わせる。 | 例: Spaceで設計背景を共有→Fusionでモデル選択→範囲を絞ってAgentに実装依頼→Sandbox内で検証→リスクに合ったCode Review→必要ならAgent Merge。並列化や高いeffortは効果が見込める段階だけに使う。 | サンプルIssueを使ったエンドツーエンドの流れ |
| 12 | まずは小さく測って、チームの型にする | Universe '26の更新を、機能の導入ではなく改善サイクルとして定着させる。 | 反復作業を一つ選び、成果品質・完了時間・手直し・AIクレジット・Actions利用量を同じ条件で比べる。Copilot CLIでは`/chronicle cost-tips`、Agentic Workflowsでは`gh aw forecast`等で傾向を見る。汎用TIPsは[別資料](2026-11-token-optimization-tips.md)を参照。 | 小規模導入→測定→レビュー→拡大のサイクル |

## 用語メモ

- **Copilot Spaces**: リポジトリ、ファイル、Issue、PR、メモなど、Copilotに参照させる資料をまとめて共有できるコンテキスト機能。現在もGitHub Docsで案内されている。GitHub Chatに加え、対応IDEではGitHub MCP経由でも利用可能。チャット履歴そのものや実行環境ではない。
- **Agent HQ**: GitHub上で複数のコーディングエージェントを扱う構想・製品体験のブランド名。いまも有効な概念だが、利用者向けの具体的な機能はAgentsタブ/パネル、Copilotホーム、セッションの進捗確認・ステアリング・レビュー等として提供される。独立した単一製品や別ライセンスを指す名称として扱わない。

## 話す内容・デモのメモ

- 更新一覧の全項目を同じ深さで説明するのではなく、主要機能を開発者の流れに沿って紹介する。個別アップデートの網羅表は[GitHub Universe '26 アップデート一覧](2026-11-github-universe.md)を参照。
- 出典資料の提供状況は2026-11-20時点の記載と公式情報に基づく。発表・提供状況は更新されるため、発表直前に公式Docs/Changelogで再確認する。
- 「GA」「Preview」「実験的」は明確に区別し、Copilotプラン、管理者ポリシー、クライアント、リポジトリ条件による差を説明する。
- AIの利用量、GitHub Actions分数、Security AI credits、各モデルプロバイダーの請求を一つの料金指標として扱わない。
- Copilotの推定費用や測定値を節約保証として提示せず、代表タスクで品質・時間・手直しと併せて比較する。

## 準備すること

- [ ] 使用するCopilotプランと管理者ポリシーで、デモ機能の提供状況を確認する
- [ ] Copilot app / IDE / CLIの利用可能機能を確認し、紹介するアップデートの画面を準備する
- [ ] Agentic Workflowsの安全な出力経路と予算予測を試す
- [ ] 同じタスクでモデル・effort・実行方法を変え、品質と利用量を比較する
- [ ] Universe資料の一覧とプレゼン内の用語・提供状況が一致するか確認する

## 参考資料

- [GitHub Universe '26 アップデート一覧](2026-11-github-universe.md)
- [トークン最適化の汎用TIPs](2026-11-token-optimization-tips.md)
- [About GitHub Copilot Spaces](https://docs.github.com/copilot/concepts/prompting-and-context/spaces)
- [Introducing Agent HQ: Any agent, any way you work](https://github.blog/news-insights/company-news/welcome-home-agents/)
- [Agent management](https://docs.github.com/copilot/concepts/agents/coding-agent/agent-management)
- [Managing agent sessions](https://docs.github.com/copilot/how-tos/copilot-on-github/use-copilot-agents/manage-and-track-agents)
- [GitHub Agentic Workflows generally available](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)
