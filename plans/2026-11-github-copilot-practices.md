# GitHub Copilotの活用プラクティスおよびコスト・トークンの最適化

## 基本情報

- 対象者: 開発者、開発チームのリード、GitHub Copilot管理者
- 目的: Copilotを個人のコード補完にとどめず、開発フローへ安全に組み込み、品質と生産性を保ちながら利用量を最適化する
- 持ち時間: 未定
- 実施日: 未定
- 情報確認日: 2026-11-20

## 伝えたいこと

Copilotの効果は「最も強いモデルをいつも使う」ことではなく、作業に合う機能・モデル・コンテキスト・自律性を選ぶことで高まる。最新機能を小さな業務シナリオから導入し、人が成果をレビューし、品質・時間・利用量を一緒に見てチームの標準へ育てる。

## 全体構成

1. 導入 — Copilot活用の焦点を、補完からタスク完遂・チームの開発フローへ広げる
2. 活用 — IDE、CLI、GitHub上のエージェントと自動化を、仕事の種類に合わせて使い分ける
3. 最適化 — モデル・コンテキスト・実行回数を整え、成果品質と費用・利用枠の両面を評価する
4. 定着 — 管理者がポリシーと共有設定を整え、チームが安全に再利用できる仕組みを作る

## スライド案

| # | タイトル | 要点・伝えること | 図・デモ |
|---|---|---|---|
| 1 | GitHub Copilotを「補完」から「仕事の流れ」へ | CopilotはIDE、CLI、GitHubのIssue/PR、Actionsまで使いどころが広がっている。今日のゴールは、業務に合う使い分けと最適化の型を持ち帰ること | 開発ライフサイクル上にCopilotの接点を並べる |
| 2 | まず仕事の大きさでモードを選ぶ | 質問・理解にはChat/Ask、変更前に整理したい仕事にはPlan、範囲と完了条件が明確な作業にはAgent/Coding Agent。常に自律性の高いモードにせず、レビュー責任は人が持つ | 同じ小タスクをAsk→Plan→Agentで比較 |
| 3 | Copilot Fusion: モデル選びを任せ、努力水準を決める | Fusionはモデル名ではなく、タスクごとにモデルと実行パターンを選ぶルーター/オーケストレーター。Standardは日常業務、Highは複数ファイルの修正など、Maxは深い推論が必要な仕事向け。簡単な依頼は単一モデルで済ませ、必要なときだけ追加レビューする設計が利用効率につながる | ひとつのタスクでStandardとHighの選択・実行ステップを表示。品質と所要時間も比較 |
| 4 | 依頼の質で、やり直しとコンテキストを減らす | 目的、対象ファイル、制約、完了条件、求める出力を具体的に伝える。毎回使う一般的な規約は短いカスタム指示にし、作業固有の文脈は必要なときだけ追加する | 曖昧な依頼と、対象・条件を明記した依頼の比較 |
| 5 | Copilot Spacesでチームの文脈を共有する | リポジトリ、特定ファイル、Issue、PR、メモなどをタスクの文脈としてまとめ、チームに共有できる。リポジトリ全体は検索対象として使い、常時参照するファイルは必要なものに絞る。Spaceへの質問も利用量に計上される | プロジェクト用Spaceを作り、関連Issueと設計資料を追加して質問 |
| 6 | Copilot CLIで調査・実装・検証を回す | CLIは計画、複数ステップの編集、テスト実行、反復を端末で完結できる。ExploreやTaskなどの専門エージェント、スキル、フックを必要に応じて使う。`/fleet`は独立タスクの並列化に使えるが、利用量削減機能ではない。履歴には`/compact`、利用傾向には`/chronicle cost-tips`を使う | 小さなバグ修正を調査→変更→テスト→diffレビューまで実演 |
| 7 | Agent HQ: 作業の場所でエージェントを使い分ける | GitHubや対応クライアントからCoding Agentを選び、非同期のIssue対応やPRフォローを依頼できる。複数エージェントの比較は設計判断やリスクレビューなど高価値な場面に絞り、結果は差分と根拠を人が検証する | Issueからエージェントへ依頼し、生成された変更をPRでレビュー |
| 8 | Agentic Workflowsでリポジトリ運用を自動化する | Agentic Workflowsは2026-10-28にGA。自然言語のMarkdownからGitHub Actionsを生成し、Issueトリアージ、CI失敗分析、ドキュメント更新、テスト作成などを実行する。既存Runnerとポリシーを活用でき、Copilotまたは他のコーディングエージェントを選べる。読み取り専用を既定とする実行、サンドボックス、safe outputs、脅威検出などの保護に加え、`gh aw forecast`による予算予測も紹介する | CI失敗を解析し、根拠と修正候補を安全な出力経路で返す流れ。`gh aw forecast`で費用見積もりも確認 |
| 9 | Copilot Code Reviewをリスクに合わせる | AdaptiveはPRの複雑さ・リスクに応じてLite/Balanced/Maxを選ぶプレビュー機能。関連リポジトリを参照するレビューやシークレット検出もプレビューとして案内されている。日常のレビューは自動化しつつ、重要な指摘を人が確認する | 通常ドキュメント変更と認証変更でレビュー深度の違いを例示 |
| 10 | 管理者・リードが整える共通基盤 | 既定モデルとポリシー、Coding AgentやMCP/プラグインの利用可否、チームに配る再利用設定、利用量・成果の可視化を整える。チーム向けプラグイン既定値は組織ポリシーを上書きしない。小さく導入し、品質・時間・利用量を同じ単位で振り返る | 導入ガードレールのチェックリストとチーム展開サイクル |
| 11 | すぐ試す3つの習慣 | ①依頼に対象と完了条件を含める ②仕事に合うモデル・モードを選ぶ ③差分・テスト・利用量を振り返る。Copilot CLIでは`/chronicle cost-tips`、Agentic Workflowsでは`gh aw forecast`も活用。汎用TIPsは[別資料](2026-11-token-optimization-tips.md)を参照 | チームで翌週に試す小さな実験を選ぶ |

## 活用シナリオの箇条書き

### 開発者の日常

- 既存コードの理解: Chat/Askで対象ファイルや関数を指定し、処理の流れ・依存先・不明点を短く確認する。
- 小さな変更: 範囲を絞ったAgent依頼に、期待する挙動とテスト条件を添えて実装・検証させる。
- 大きな変更: Planで先に作業を分割・レビューし、妥当な計画を承認してからAgentに実行させる。
- 複雑な修正: Fusion Highなどで複数ファイルの変更を支援させ、追加の推論・レビューが必要な理由がある場合にのみ高い努力水準を選ぶ。
- 定型作業: 生成AIに繰り返し実行させる前に、決定的なCLI・formatter・lint・テストで自動化できないかを確認する。
- 長時間のCLI作業: 節目で結果を要約し、不要な会話履歴は `/compact` または新しい会話へ切り替えて整理する。
- チーム知識の再利用: Spaceに設計資料や関連Issueをまとめ、毎回同じ背景説明をチャットに貼らない。

### チーム・管理者

- Agentic Workflowsの活用: GA済みの機能としてIssueトリアージやCI分析などの反復作業に適用する。読み取り専用を既定とすること、安全な出力経路、権限、脅威検出、Runner/ネットワーク境界を理解し、変更はレビュー可能な単位にする。
- コスト把握: `gh aw forecast`で月次AIクレジット利用を予測し、`gh aw logs` / `gh aw audit RUN-ID`で実行別のトークンと推定費用を確認する。推定値は請求額と一致するとは限らない。
- PRレビュー改善: Adaptiveなどの新機能はプレビューであることと、適用範囲・既定値・上限設定を理解して段階導入する。
- 標準化: 信頼できるスキルやプラグイン、カスタム指示を共有する。組織ポリシーの許可・禁止を優先する。
- 導入評価: AI利用量だけでなく、レビュー手戻り、完了時間、テスト結果、利用者の採用率を合わせて比較する。
- コストの扱い: トークン量と請求単位を同一視せず、プラン別のAIクレジット・プレミアムリクエスト・組織利用枠の定義を確認する。

## 話す内容・デモのメモ

- Fusionのモデル・実行パターン・努力水準はリリースに伴って変わるため、「最も安い/速い」と断定せず、その時点の利用可能状況を確認する。
- Agent HQの利用可能エージェントや契約条件はプラン・管理者設定・発表後の変更に左右される。デモ環境の表示を事前確認する。
- Agentic Workflowsは2026-10-28にGA。GitHub Free、Team、EnterpriseでGitHub.com上の機能が利用可能。既定のGitHub Copilot CLIエンジンで実行するにはCopilotライセンスが必要。管理者ポリシー、利用可能エンジン、Runner要件をデモ前に確認する。
- Copilot Code ReviewのAdaptive・クロスリポジトリ文脈・シークレット検出はプレビューとして紹介し、プランや設定による違いを明示する。
- コスト削減率を約束しない。代表タスクで品質、時間、モデル/実行条件、利用量を揃えて比較する。
- 「トークン最適化TIPs」はプレゼンをまたいで使う資料として独立管理し、この構成案から相対リンクする。

## 準備すること

- [ ] 使用するプランとデモ環境でFusion、Agent HQ、Agentic Workflows、Code Reviewの利用可否を確認する
- [ ] 小さなサンプルリポジトリでAgentic Workflowsの安全な出力経路を使うデモを準備する
- [ ] 同一タスクでモデル/努力水準や依頼の具体性を変え、品質と利用量を比較する
- [ ] 発表直前に公式リリースノートとプラン別提供状況を再確認する

## 参考資料

- [GitHub Agentic Workflows generally available](https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/)
- [GitHub Agentic Workflows: monitor and understand usage](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows)
- [GitHub Copilot Fusion updates: more availability, benchmarks, and models](https://github.blog/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/)
- [About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [GitHub Copilot CLI is now generally available](https://github.blog/changelog/2026-02-25-github-copilot-cli-is-now-generally-available/)
- [Pick your agent: Use Claude and Codex on Agent HQ](https://github.blog/news-insights/company-news/pick-your-agent-use-claude-and-codex-on-agent-hq/)
- [About GitHub Copilot Spaces](https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces)
- [Customize GitHub Copilot for your team](https://github.blog/changelog/2026-11-18-customize-github-copilot-for-your-team/)
- [Copilot code review: Adaptive effort, secret detection, and more](https://github.blog/changelog/2026-11-17-copilot-code-review-adaptive-effort-secret-detection-and-more/)
- [トークン最適化の汎用TIPs](2026-11-token-optimization-tips.md)
