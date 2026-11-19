# GitHub Universe ’26 アップデート一覧

元資料：「GitHub Universe ’26 Recap」（GitHubUniverseUpdate全部のせ.pptx）
- 資料にある発表・機能を、カテゴリごとに整理しました（資料の並び順とは異なります）。
- 提供状況は資料の記載どおりです（資料の確認日：2026/11/9〜11/13）。最新の状況は公式 Docs / Changelog で確認してください。
- 「※非表示スライド」と付けたものは、資料内で非表示になっているスライドの機能です（非表示スライドからは Git 基盤の作り直しのみ掲載）。
- Security canvas・Copilot Automations・VS Code の Agents ウィンドウ・画像生成の提供状況は、公式 Docs / Changelog で確認した内容（2026/11/20 時点）に更新しています。

---

## 早見表

| カテゴリ | 機能名 | 提供状況 |
|---|---|---|
| 1. プラットフォーム・ライセンス | GitHub Enterprise with Copilot Access | GA（GHEC・営業経由） |
| | Microsoft Copilot harness | GA（Foundry 経由はパブリックプレビュー） |
| | Git 基盤の作り直し（Git ストレージ） | 限定プライベートプレビュー |
| 2. コーディング：モデル | Copilot Fusion | GA |
| | Copilot Fusion のローカルモデル選択 | 実験的プレビュー |
| | モデル比較（Compare Models） | プレビュー |
| 3. コーディング：クライアント・agent 体験 | Copilot app | GA（2026/6/17） |
| | Copilot Projects | パブリックプレビュー |
| | Copilot app の computer use | パブリックプレビュー |
| | 画像生成 | パブリックプレビュー |
| | VS Code の Agents ウィンドウ（並行セッション・リモート実行） | プレビュー |
| 4. コンテキスト・カスタマイズ | Copilot Connectors | パブリックプレビュー |
| | Customization Marketplace | プレビュー |
| | Copilot Memory | GA（有料プラン） |
| | Copilot Dreaming | パブリックプレビュー |
| 5. 自動化 | Copilot Automations（app / VS Code） | GA |
| | 共有 Copilot Automations（クラウド） | GA |
| | GitHub Agentic Workflows | GA（10/28） |
| 6. 安全性：agent の実行環境 | sandbox（クラウド sandbox／ローカル sandbox） | クラウドは GA、ローカルは一部プレビュー |
| 7. レビュー・マージ | Code review Max | パブリックプレビュー |
| | Code review approvals | GA |
| | Stacked Pull Requests | GA（10/6） |
| | Agent Merge | GA |
| 8. サプライチェーンセキュリティ | Actions workflow lockfile | GA（10/28） |
| | GitHub Package Firewall | パブリックプレビュー（10/20） |
| | Dependabot の到達可能性分析 | パブリックプレビュー |
| 9. コードセキュリティ | Push protection の AI 検出シークレット | パブリックプレビュー（10/28） |
| | AI Scan for PRs | GA（10/15） |
| | AI Scan for repositories | パブリックプレビュー |
| | Scan for AI applications | パブリックプレビュー（10/28） |
| | Agentic Autofix | GA（10/15） |
| | Security canvas（Copilot app の Security extension） | パブリックプレビュー |
| 10. ガバナンス | Default policy for new features | GA（10/22） |
| | Copilot model policy API | GA（10/19） |
| | Enterprise managed settings enforcement | 提供中（10/13） |

---

## 1. プラットフォーム・ライセンス

### GitHub Enterprise with Copilot Access
- **提供状況**：GA（GHEC が対象。GitHub / Microsoft の営業経由。セルフサーブは未提供）
- **概要**：GitHub Enterprise のライセンスだけで、全ユーザーが Copilot を使える機能。
- **メリット**：Copilot のシートを別途買わなくても組織全体に AI を広げられ、導入のハードルが下がる。
- **機能詳細**：
  - GHE ライセンスを持つ全ユーザーが Copilot を利用可能。機能とモデルは Copilot Enterprise と同じ
  - シートごとの月次 AI クレジットはなし。最初のリクエストから、エンタープライズの予算に対する従量課金
  - 予算がなくても補完と NES は使える。Chat・コードレビュー・クラウド agent は予算が必要
  - GHE ライセンスがない人は Copilot Standalone（月 $10/人）
- **出典**：https://github.blog/changelog/2026-10-28-github-enterprise-now-includes-access-to-github-copilot/

### Microsoft Copilot harness
- **提供状況**：GA（Microsoft Foundry〈Foundry Agent Service〉から使う形はパブリックプレビュー）
- **概要**：GitHub が作ったマルチモデル対応の agent 実行基盤を、Microsoft の各製品で共通に使える仕組み。
- **メリット**：どの画面（App・CLI・VS Code など）を使っても同じ harness が動くため、1か所の改善が全製品に効く。実行場所とモデルを別々に選べる。
- **機能詳細**：
  - Copilot app、Copilot CLI、VS Code、Visual Studio、GitHub.com、Microsoft 365、Copilot Studio の裏で動く
  - 実行場所：PC（Windows / Mac / Linux）、リモート（WSL・SSH・Codespaces）、クラウド（GitHub・Foundry）
  - 20以上のフロンティアモデルと BYOK に対応
  - SDK の名称は Microsoft Copilot SDK に。自社の agent にも組み込める
  - 参考：runtime を Rust に書き直し（80万行超、大半を agent が作成、128 PR）
- **出典**：https://blogs.microsoft.com/blog/2026/10/28/introducing-the-microsoft-copilot-harness-unlocking-the-potential-of-truly-multi-model-agentic-work/

### Git 基盤の作り直し（Git ストレージ）※非表示スライド
- **提供状況**：限定プライベートプレビュー
- **概要**：大量の agent が同時に動く時代に向けて、リポジトリの保存・複製の仕組みを作り直した基盤。
- **メリット**：ボトルネックや待ち時間が減り、スケーラビリティが上がる。開発者の使い方は変わらない。
- **機能詳細**：
  - 方針は3つ：プリミティブの単純化／ストレージと計算の分離／協調の最小化
  - 社内テストで、1リポジトリに agent 5,000 が同時に動き、毎秒 7,200 push を処理
  - push / fetch / branch の使い方は従来どおり
  - 今年の増強：CPU 400万コア、ストレージ 160PB、ネットワーク 50Tb/s。Azure のマルチリージョン構成へ移行中
- **出典**：https://github.blog/engineering/architecture-optimization/inside-githubs-new-git-storage-architecture/

---

## 2. コーディング：モデル

### Copilot Fusion
- **提供状況**：GA
- **概要**：タスクに合わせてモデルを自動で選び、複数モデルの強みを組み合わせて1つの回答を返す機能。
- **メリット**：開発者がモデル選びやオーケストレーションを管理しなくてよい。選ぶのは「どこまで深く考えさせるか」だけ。
- **機能詳細**：
  - モデルピッカーで Fusion を選び、effort（Standard / High / Max）を選ぶ。effort を上げると高性能なモデルが選ばれやすくなる
  - 実行パターン：Single（1モデル）／Cascade（効率的なモデルの案を Judge が確認し、足りなければ上位モデルへ）／Critique（複数モデルが並列レビューし最初のモデルが修正）
  - 対応：VS Code、CLI、Copilot app、JetBrains。全 Copilot プランで利用可
  - Fusion 自体に追加料金はなく、使ったモデルの料金がかかる。2026/11/30 まで有料プランの Fusion のモデル費用が30%オフ
  - 管理者が許可していないモデルは Fusion でも使われない
- **出典**：https://docs.github.com/en/copilot/concepts/models/copilot-fusion

### Copilot Fusion のローカルモデル選択
- **提供状況**：実験的プレビュー（オプトイン）
- **概要**：Fusion の振り分け先として、手元で動くローカルモデルを選べる機能。
- **メリット**：日常的な作業の一部を手元のモデルで処理できる。
- **機能詳細**：
  - 対象モデルは MAI Code 1.1 Flash と Qwen3.8 Flash Next の2つ
  - 使われるのは Fusion Standard のときだけ
  - App や CLI で有効化が必要。App では Windows ML で管理するモデルが対象
  - ルーティング判断はクラウドで行うため、完全オフラインにはならない
- **出典**：https://github.blog/changelog/2026-10-28-github-copilot-fusion-now-supports-selection-of-local-models/

### モデル比較（Compare Models）
- **提供状況**：プレビュー
- **概要**：VS Code の Agents ウィンドウで、同じ依頼を複数のモデルで同時に実行し、結果を比べられる機能。
- **メリット**：「いつも最新のモデル」ではなく、課題に合うモデルを根拠を持って選べる。
- **機能詳細**：
  - 結果を並べて比較。Judge モデルによるスコアカード、Synthesize で結果を統合
  - 設定：sessions.chat.compareAgents.enabled（Agents ウィンドウのみ）
  - 実行した数だけ AI クレジットを消費するため、常用よりモデル選定の場面向き

---

## 3. コーディング：クライアント・agent 体験

### Copilot app
- **提供状況**：GA（2026/6/17）。Universe での追加機能は個別に提供状況が異なる
- **概要**：agent と一緒に開発するための、Copilot のデスクトップアプリ。
- **メリット**：プロジェクト・セッション・成果物を1つの画面で追い、複数の作業を並行して見渡せる。
- **機能詳細**：
  - macOS / Windows / Linux に対応、全 Copilot プランで利用可
  - Business / Enterprise は app ポリシーが有効であること（既定で有効、CLI ポリシーとは別）
  - Universe で Projects、Connectors、画像生成、computer use が追加
- **出典**：https://github.blog/changelog/2026-10-28-github-copilot-app-universe-releases/

### Copilot Projects
- **提供状況**：パブリックプレビュー
- **概要**：目標を渡すと、Copilot が複雑な作業をまとめて進め、プロジェクト内で進捗を追える機能。
- **メリット**：複数の仕事を1か所で整理・追跡できる。開発以外の作業にも使える。
- **機能詳細**：
  - 複数リポジトリにまたがる作業も、リポジトリなしの作業も可能
  - Overview で状態別に進捗を表示（Needs input / Open / Working / Done）
  - Library に資料を共有（生成物は Agent、自分の資料は User）
  - 定期タスクは会話で頼めば設定され、Automations タブで管理
- **出典**：https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-projects

### Copilot app の computer use
- **提供状況**：パブリックプレビュー
- **概要**：API・CLI・MCP がない GUI アプリでも、画面を読んでクリックや入力ができる機能。
- **メリット**：agent に任せられる作業の範囲が GUI 専用のアプリにまで広がる。
- **機能詳細**：
  - macOS / Windows のローカルセッションで動作
  - 操作の前に承認を求める
  - 組織で無効化できる
- **出典**：https://docs.github.com/copilot/how-tos/github-copilot-app/computer-use

### 画像生成
- **提供状況**：パブリックプレビュー
- **概要**：チャットで自然言語で指示して、画像を生成・編集できる機能。
- **メリット**：会話を離れずにアイコンなどの素材を作り、そのままプロジェクトに保存できる。
- **機能詳細**：
  - VS Code、Copilot app、Copilot CLI、GitHub.com のクラウドで利用可
  - 生成には専用モデル（GPT Image 2.5 Flare）を使用。同じ会話で修正を重ねられる
  - 対象：Copilot Pro / Pro+ / Max / Business / Enterprise（Free・Student は対象外）
  - セッションのモデルとは別に課金され、AI クレジットを消費
  - 組織はモデルポリシーで有効・無効を管理できる
  - C2PA メタデータが付く。「Made with AI」の透かしはユーザーごとにオプトイン
- **出典**：https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/image-generation

### VS Code の Agents ウィンドウ（並行セッション・リモート実行）
- **提供状況**：プレビュー（2026年5月に VS Code Stable でプレビューとして提供開始。GA の公式発表はなし。リモートエージェントもプレビュー）
- **概要**：VS Code で、agent のセッションを一覧・管理し、複数の作業を並行して任せられる機能群。
- **メリット**：「ファイルを開いて書く」から「ゴールを渡して任せる」働き方へ移れる。
- **機能詳細**：
  - Agents ウィンドウ：agent のセッションを一覧・管理する専用ウィンドウ（code --agents で起動）
  - 並行セッション：セッションごとに現在のブランチか新しい worktree を選び、差分はセッション単位で確認
  - リモートで動かす（SSH / Dev Tunnels）：別のマシン上で agent を動かし手元から操作。クライアントを切断しても作業が続く（リモート側のマシンと Agent Host は起動しておく必要あり）
  - ローカル Automations は「5. 自動化」を参照
- **出典**：https://code.visualstudio.com/docs/agents/run/agents-window 、https://github.blog/changelog/2026-06-03-github-copilot-in-visual-studio-code-may-releases/

---

## 4. コンテキスト・カスタマイズ

### Copilot Connectors
- **提供状況**：パブリックプレビュー
- **概要**：Slack や Work IQ などの外部サービスに、GitHub 検証済みの MCP サーバーでつなげる機能。
- **メリット**：MCP の設定と認証を GitHub が管理するため、一度サインインすれば各画面で再設定なしに使える。
- **機能詳細**：
  - 接続先の例：Slack、Work IQ（Teams・SharePoint）、Atlassian Rovo、Sentry、Microsoft Learn Docs など（対応27サービス、2026年11月時点。Azure DevOps は対象外）
  - 設定場所：app の Customize、CLI の /mcp、VS Code の Agents ウィンドウ、クラウドのカスタマイズページ
  - Actions で動くセッション（Issue を Copilot に割り当てた場合など）は未対応
  - 組織側でエディタープレビュー機能・MCP のポリシーの有効化、レジストリ制限「Allow all」が必要
- **出典**：https://docs.github.com/en/copilot/concepts/customizations/copilot-connectors

### Customization Marketplace
- **提供状況**：プレビュー
- **概要**：Skills・プラグイン・MCP サーバーを探して導入できる入口。
- **メリット**：必要なカスタマイズを見つけて入れやすくなる。社内用の配布先も用意できる。
- **機能詳細**：
  - Skills・プラグイン・MCP サーバーを検索・導入
  - 社内のマーケットプレイスも追加できる
  - 「つながること」と「操作してよいこと」は別。MCP ポリシー、許可リスト（managed settings）、接続先の権限で管理する

### Copilot Memory
- **提供状況**：GA（有料の全 Copilot プラン）
- **概要**：リポジトリの事実やユーザーの好みを、セッションやツールをまたいで覚えておく機能。
- **メリット**：同じ説明を何度もしなくてよくなる。
- **機能詳細**：
  - Repository-level facts：コーディング規約・設計判断・ビルドやテストのコマンドなど。共同作業者と共有（read 権限で使われ、作れるのは write 権限の人）
  - User-level preferences：返答の書き方、承認が必要な操作など。repo をまたいで本人に適用
  - 出典（根拠のコード箇所や発言）付きで保存し、Copilot が自動で確認・評価。保持期間は既定90日（repo の事実は組織が7〜180日で設定可）
  - Business / Enterprise は、個人の好みは管理者がポリシーを有効にするまで無効
  - シークレットを含むメモリは保存されない。必ず守らせたいルールは custom instructions に書く
  - プレビュー中、Memory を使った CLI セッションの93%で好みへの準拠が改善
- **出典**：https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory

### Copilot Dreaming
- **提供状況**：パブリックプレビュー（オプトイン）
- **概要**：会話を開いていなくても裏で動き、メモリや指示ファイルを最新に保つ機能。
- **メリット**：使うほどリポジトリの文脈が整い、メンテナンスされた知識で作業できる。
- **機能詳細**：
  - 3種類：個人メモリの整理／repo のカスタマイズ（skill・指示ファイルの改善提案）／code review のカスタマイズ（よく採用される指摘を指針に）
  - メモリは自動で更新。指示ファイルや skill（AGENTS.md など）の変更は PR で提案
  - 更新されるのは文脈で、AI モデル自体は変わらない
  - 条件：GPT-6.1 Sol の許可が必要。Copilot Pro とデータ所在地指定の GHEC は対象外
  - 実行ごとに AI クレジットを消費（動きのない repo でも）。事前に対象範囲と予算上限を決めておく
- **出典**：https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-dreaming

> 補足：Memory / Dreaming は「GitHub intelligence」という発表の一部です。同じ発表に Code Search も含まれますが、資料内に詳細の記載はありません。

---

## 5. 自動化

### Copilot Automations（app / VS Code のローカル実行）
- **提供状況**：GA（公式 Docs にプレビュー表記なし。資料の一部にある「クラウド版はプレビュー」という記載とは異なる）
- **概要**：繰り返す agent のタスクを保存して、スケジュールか手動で実行できる機能。
- **メリット**：Issue の振り分けなど繰り返しの作業が減り、開発に時間を使える。
- **機能詳細**：
  - 作成・管理場所：Copilot app、GitHub の repo の Agents タブ、VS Code の Agents ウィンドウの Automations タブ
  - Local：手元の環境で実行（PC の起動が必要）。GitHub のリポジトリは必須ではない
  - Cloud：「Run in the cloud」で PC がオフでも実行。cloud agent の有効化と組織ポリシーが前提
  - Personal（本人の ID・本人のクレジット）と Shared（Copilot の ID・所有者のクレジット）
  - クレジット上限はクラウドのみ設定可（1回あたり最低30）
  - 注意：クラウドのプロンプトとログは repo の read 権限者全員に見える
- **出典**：https://docs.github.com/en/copilot/how-tos/github-copilot-app/using-automations

### 共有 Copilot Automations（クラウド）
- **提供状況**：GA（公式 roadmap で GA・Shipped を確認）
- **概要**：プロンプト・トリガー・ツールを決めておくと、Copilot がクラウドで自動実行する、チーム共有の自動化機能。
- **メリット**：Issue のトリアージやコードレビューなどの反復作業をチームで自動化し、結果から継続的に改善できる。
- **機能詳細**：
  - トリガー：スケジュール、Issue 作成、PR 作成・同期、API
  - read 権限で閲覧、write 権限で編集
  - AI クレジットは repo 所有者に課金、操作は Copilot 名義
  - 対象：Pro / Pro+ / Max / Business / Enterprise、private・internal repo のみ
  - 実行ごとに AI クレジットと Actions 分数を消費
- **出典**：https://github.blog/changelog/2026-10-28-build-shared-workflows-for-your-team-with-copilot-automations/

### GitHub Agentic Workflows
- **提供状況**：GA（10/28）
- **概要**：自動化の内容を自然言語の Markdown で書くと、GitHub Actions 上で agent が実行する機能。
- **メリット**：YAML を細かく書かなくても繰り返しの作業を自動化でき、本来の開発に時間を使える。
- **機能詳細**：
  - 定義は通常の Actions YAML にコンパイルされる
  - 例：Issue トリアージ、CI 失敗の分析、ドキュメント更新、テスト作成
  - agent は Copilot のほか自前のものも使える
  - 安全策：既定は読み取り専用、サンドボックスのコンテナとファイアウォール、safe outputs、脅威検出ジョブ
  - 対象：Free / Team / Enterprise。既定の Copilot CLI エンジンなら Copilot ライセンスが必要
- **出典**：https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/

---

## 6. 安全性：agent の実行環境

### sandbox（クラウド sandbox／ローカル sandbox）
- **提供状況**：クラウド sandbox は GA（10/28）。ローカルは一部プレビュー（下記）
- **概要**：agent が実行するコマンドの届く範囲（ファイル・ネットワーク・認証情報）を区切る機能。
- **メリット**：agent に作業を任せても、手元の環境や認証情報への影響を抑えられる。
- **機能詳細**：
  - ローカル sandbox：同じ PC 上で OS の仕組みを使い、書き込める場所と通信先をポリシーで制限（VM やコンテナではない軽めの隔離）
  - クラウド sandbox：GitHub がホストする完全隔離・短命の Linux 環境。任意のデバイスからセッションを引き継げる。コードを扱うには GitHub 上のリポジトリが前提
  - 提供状況の内訳：VS Code（macOS / Linux / WSL2）は状態表記なし、VS Code（Windows）は Experimental、CLI は Experimental、app は パブリックプレビュー、managed settings による強制は Preview
  - Windows のプロキシ環境では chat.agent.sandbox.network.allowLocalNetwork を true にする必要あり

---

## 7. レビュー・マージ

### Code review Max
- **提供状況**：パブリックプレビュー
- **概要**：提供元の違う複数のモデルが深い推論でレビューし、結果を1つに統合する、Copilot code review の最上位のレビューレベル。
- **メリット**：認証ロジックや共有ライブラリなど、見落とすと影響が大きい変更をマージ前に深く確認できる。
- **機能詳細**：
  - レビューの深さは Lite / Balanced（既定）/ Max の3段階
  - 複数のレビュー agent が並行レビュー → 集約 agent が食い違いを解消して1つのレビューに
  - 1回あたりの平均費用（推定）：Lite $0.25、Balanced $1.50、Max $10
  - Enterprise・Org・repo で使える effort の上限や既定値を設定できる
  - 対象：Pro / Pro+ / Max / Business / Enterprise
- **出典**：https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/

### Code review approvals
- **提供状況**：GA
- **概要**：Copilot code review の承認を、必要な承認数に数えられる機能。
- **メリット**：決めた範囲の変更は Copilot の承認でマージを進められ、人のレビュー負荷を減らせる。
- **機能詳細**：
  - 既定はオフ。管理者が有効化し、承認してよいファイルパスを指定
  - 承認後に新しい push があると承認は外れる（人の承認と同じ扱い）
- **出典**：https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/

### Stacked Pull Requests
- **提供状況**：GA（10/6）。github.com の全プラン。GHES は今後対応予定
- **概要**：大きな変更を、互いにつながった小さな PR の積み重ねに分けてレビューし、まとめてマージできる機能。
- **メリット**：複雑な変更でも、レビュアーが追いやすい単位で確認できる。
- **機能詳細**：
  - 最初の PR はスタックの trunk を、以降の PR は1つ下の PR のブランチをターゲットにする
  - Rebase stack しても、変更がなければ承認は残る
  - merge queue ではスタックが1つのマージグループになる
  - スタック用の auto-merge は数週間かけて展開。gh stack 拡張が Git worktree に対応
- **出典**：https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available/

### Agent Merge
- **提供状況**：GA
- **概要**：PR を見張り、失敗した Actions やマージコンフリクトを Copilot が自動で直す機能。
- **メリット**：PR が通るまでの手戻りを Copilot に任せて、次の仕事に集中できる。
- **機能詳細**：
  - PR の「Watch and fix」から有効化
  - auto-merge と組み合わせ可能
  - 有料の Copilot プランで利用可
  - stacked PR、フォークからの PR は対象外

---

## 8. サプライチェーンセキュリティ

### Actions workflow lockfile
- **提供状況**：GA（10/28）。GHEC（データ所在地指定含む）/ Team / Free
- **概要**：workflow が使う action を、間接的な依存も含めて commit SHA で固定・記録する機能。
- **メリット**：tag の付け替えなどで実行コードが勝手に変わるリスクを防げる。参照は読みやすい tag のまま。
- **機能詳細**：
  - ファイル：.github/workflows/actions.lock。gh actions-lock で生成し、手で編集しない
  - workflow 単位で段階的に導入できる
  - 「Require lockfile」ポリシーで必須化（未登録の workflow は実行をブロック。Evaluate モードは GHEC のみ）
  - Dependabot がバージョン更新 PR で lockfile も同時に更新。CI では gh actions-lock --verify で最新性を確認
  - 再利用 workflow（jobs.<id>.uses）は対象外（定義元 repo の lockfile で管理）
- **出典**：https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/

### GitHub Package Firewall
- **提供状況**：パブリックプレビュー（10/20）
- **概要**：パッケージ取得の途中に入り、インストール時点でリスクのあるパッケージをポリシーでブロックする機能。
- **メリット**：悪性パッケージを、コードに入る前（実行前）に止められる。
- **機能詳細**：
  - エンドポイントと上流レジストリの間に入り、メタデータ要求とダウンロードの両方を検査
  - クールダウン期間、Advisory DB 照合、attestation のダウングレード検知
  - 誤ブロックは例外申請できる
  - 対象：GHEC（データ所在地指定含む）、現在は npm のみ
  - Preview 中は無料。GA 後は従量課金
- **出典**：https://github.blog/changelog/2026-10-20-github-package-firewall-in-public-preview/

### Dependabot の到達可能性分析
- **提供状況**：パブリックプレビュー（10/28）
- **概要**：脆弱な依存関係の関数を、自分のコードから実際に呼んでいるかを判定する機能。
- **メリット**：アラートのノイズが減り、本当に優先すべき修正に早く集中できる。
- **機能詳細**：
  - CodeQL で呼び出しグラフを作り、Reachable / Potentially / Unreachable / unavailable を判定
  - 判定でアラートが自動で閉じることはない
  - 対象：JavaScript / TypeScript（npm / Yarn / pnpm の lockfile）、GHEC、GitHub-hosted runners
  - Preview 中は無料。GHAS ライセンス不要、Actions 分数も課金なし
  - 既定オフ。毎日再スキャン
- **出典**：https://github.blog/changelog/2026-10-28-prioritize-dependabot-alerts-with-reachability-analysis/

---

## 9. コードセキュリティ

### Push protection の AI 検出シークレット
- **提供状況**：パブリックプレビュー（10/28）
- **概要**：決まった形式のないシークレットも、AI が文脈を見て push の時点でブロックする機能。
- **メリット**：パターンでは見逃すシークレットを、リスクになる前に止められる。
- **機能詳細**：
  - Microsoft Applied Sciences と共同開発。初期結果で検知できた push が2倍超
  - AI-detected secrets と push protection の両方を有効化する必要あり（既定オフ）
  - 対象：github.com の Secret Protection / GHAS
  - push 時の検出は AI クレジットを消費。push 後のアラートは追加料金なし
- **出典**：https://github.blog/changelog/2026-10-28-push-protection-beyond-predefined-secret-patterns/

### AI Scan for PRs
- **提供状況**：GA（10/15）
- **概要**：CodeQL が対応していない言語・設定ファイルを、PR の変更で AI がスキャンする機能。
- **メリット**：レビューの流れを止めずに、CodeQL の外側のセキュリティリスクを早期に見つけられる。
- **機能詳細**：
  - 例：PHP、Shell、Terraform（HCL）、Dockerfile、JSP、Blazor
  - 結果は「AI」ラベル付きで、修正案が付くこともある
  - 助言の扱いで、チェック失敗やマージのブロックはしない
  - fork からの PR と Dependabot の PR では実行しない
  - private・internal は Code Security / GHAS が必要。Copilot ライセンス不要
- **出典**：https://github.blog/changelog/2026-10-15-ai-scan-for-pull-requests-generally-available/

### AI Scan for repositories
- **提供状況**：パブリックプレビュー
- **概要**：default branch 全体を AI が全言語でスキャンし、結果を code scanning のアラート一覧に追加する機能。
- **メリット**：既存コードに隠れた脆弱性を棚卸しでき、スキャン範囲が広がる。
- **機能詳細**：
  - write 権限のユーザーが手動で実行（スケジュール・push 時は不可）
  - CodeQL のアラートと並んで表示され、Agentic Autofix の対象にもなる
  - 対象：組織の public repo、または Code Security / GHAS のある private・internal。Copilot ライセンス不要
  - Code Security AI クレジットを消費。1回の検出は30分・15万クレジットが上限
  - Enterprise ポリシーは既定で「Not allowed」
- **出典**：https://docs.github.com/en/code-security/concepts/code-scanning/ai-scan-for-repositories

### Scan for AI applications
- **提供状況**：パブリックプレビュー（10/28）
- **概要**：AI agent のコードに特有のリスクを、PR で検出する機能。
- **メリット**：AI アプリならではの脆弱性を、マージ前に見つけられる。
- **機能詳細**：
  - Preview 中の検出は間接プロンプトインジェクション（XPIA）のみ（対象は今後拡大）
  - LLM ベースなので言語の制約なし。有効にした repo で PR 時に自動実行
  - 助言の扱いで、マージは止めない
  - GHAS が必要（public repo も対象）、AI クレジットを追加で消費。GHES 非対応
  - Enterprise・Org・repo いずれも既定オフ
- **出典**：https://github.blog/changelog/2026-10-28-code-scanning-for-ai-applications-in-public-preview/

### Agentic Autofix
- **提供状況**：GA（10/15）
- **概要**：code scanning のアラートを Copilot に割り当てると、修正・検証してドラフト PR にしてくれる機能。
- **メリット**：セキュリティのバックログを任せて、レビューできる修正を受け取れる。
- **機能詳細**：
  - 修正 → CodeQL を再実行して検証 → ドラフト PR
  - 最大25件のアラートを1つの PR にまとめられる。REST API からも使える
  - 対象は default branch のアラート
  - 対象：GHEC の Code Security / GHAS。Enterprise の「Agentic autofix」ポリシーの有効化が必要。Copilot ライセンス不要
  - Code Security AI クレジットと Actions 分数を消費
- **出典**：https://github.blog/changelog/2026-10-15-agentic-autofix-for-code-scanning-alerts-general-availability/

### Security canvas（Copilot app の Security extension）
- **提供状況**：パブリックプレビュー（公式 Changelog で確認。スライド上の GA バッジは誤り）
- **概要**：Copilot app の中で code scanning のアラートを確認し、説明や修正を Copilot に頼める機能。
- **メリット**：調査から修正まで1か所で進められ、脆弱性対応がスムーズになる。
- **機能詳細**：
  - app 内でアラートを一覧し、Explain / Fix を依頼
  - 修正はローカルの作業コピーだけ。commit・push はしない
  - /security-review で手元の変更を事前にチェック
  - Explain / Fix / /security-review は AI クレジットを消費（アラートの閲覧・却下は消費なし）
  - 対象：github.com と GHEC（データ所在地指定）。GHES 非対応。private repo は Code Security が必要
- **出典**：https://github.blog/changelog/2026-10-28-security-extension-for-the-github-copilot-app/

---

## 10. ガバナンス

### Default policy for new features
- **提供状況**：GA（10/22）
- **概要**：まだ設定していない Copilot の GA 機能に、既定のポリシーを一括で当てられる機能。
- **メリット**：新機能が出るたびに個別設定しなくても、決めた範囲で使わせられる。
- **機能詳細**：
  - 既定値は Enabled / Disabled / Let organizations decide から選ぶ
  - 明示的に設定済みの機能はそのまま維持
  - Preview 機能はオプトインのまま
- **出典**：https://github.blog/changelog/2026-10-22-global-default-for-copilot-features-generally-available/

### Copilot model policy API
- **提供状況**：GA（10/19）
- **概要**：Copilot で使えるモデルのポリシーを、REST API で取得・更新できる機能。
- **メリット**：モデルの許可設定をコードで一括管理・自動化できる。
- **機能詳細**：
  - Enterprise / Enterprise team / Agent apps / Org のモデルポリシーを GET・PATCH
- **出典**：https://github.blog/changelog/2026-10-19-copilot-model-policy-api-for-enterprise-orgs-and-teams/

### Enterprise managed settings enforcement
- **提供状況**：提供中（10/13）
- **概要**：クライアントが起動時に必ず最新の組織ポリシーを取得して動くよう強制する機能。
- **メリット**：古いキャッシュのポリシーのまま動く状態を防げる。
- **機能詳細**：
  - forceRemoteSettingsRefresh：起動時に最新ポリシーを取得し、取れなければ動かない（fail closed）
  - 対応：Copilot CLI、VS Code、Copilot app
  - sandbox 設定時は、最低クライアントバージョンを強制し古いクライアントを更新させる
- **出典**：https://github.blog/changelog/2026-10-13-enterprise-managed-settings-enforcement-updates/
