# GitHub Agentic Workflows ― 判断を伴う開発業務をどこまで自動化できるか

2026年12月14日現在。GitHub Docs、GitHubの発表、`github/gh-aw` の公式設計パターンと実例を基に整理した。導入手順や指標の提案は製品仕様と区別して示す。

**テストが落ちたことは、CIがすでに知っている。時間がかかるのは、そのあとだ。** 失敗したログを読み、直前の変更と突き合わせ、担当者が確認すべき箇所を示す。GitHub Agentic Workflowsが引き受けられるのは、この「結果を読んで次の判断に必要な材料を作る」仕事だ。テストの合否をAIに決めさせる仕組みではない。

最初の投資先には、**繰り返し発生し、判断の良し悪しを人が短時間で確かめられ、間違っても元に戻せる業務**が向く。例えば、新規Issueに対する質問案を、投稿せずに人手の一次対応と比較する。質問の質を確かめるだけなら、実際にコメントを公開したり、コードを変更したりする必要はない。

**読み進め方：** [1. 仕組みと責任の境界](#introduction) → [2. ユースケースと16の設計パターン](#patterns) → [3. メリットと測り方](#benefits) → [4. 導入・運用の判断](#adoption)

<a id="introduction"></a>

## 1. Agentic Workflowsとは何か

GitHub Agentic Workflowsは、リポジトリに置いたMarkdownで目的を記述し、GitHub Actions上でコーディングエージェントに実行させる仕組みである。GitHub Nextに始まるオープンソースのプロジェクトで、2026年10月28日に **GitHub.comのFree、Team、Enterpriseで一般提供（GA）** となった。既定のGitHub Copilot CLIエンジンにはCopilotの利用資格が必要だ。GitHub.comでの提供範囲から、GitHub Enterprise Serverでも同じ構成を使えるとは判断できない。[GA発表][ga]／[GitHub Docsの概要][overview]

GitHubは、トリアージ、文書、テスト、報告といった活動にAIを継続的に組み込む考え方を **Continuous AI** と呼ぶ。CI/CDが「変更を毎回ビルドし、同じ基準でテストする」仕組みなら、Continuous AIでは「変化を毎回調べ、今回に適した説明や提案を返す」。後者を加えても、前者の合否基準は変えない。[GitHub Blogの解説][continuous]

### どの仕事にどの仕組みを使うか

| 仕組み | 任せる判断 | CI失敗を例にすると |
|---|---|---|
| スクリプト・通常のGitHub Actions | 入力と正しい出力の関係を規則で書ける。Actionsは実行のきっかけ、順序、権限も管理する | 終了コードで失敗を判定し、失敗したテスト名を抽出する。これにモデルは不要 |
| GitHub Copilot CLI | 人が対話しながら、その場で調査・実装の方向を変える | 開発者が手元で再現を試し、「この変更の前後を比較して」と掘り下げる |
| Copilotのクラウド上のコーディングエージェント | 範囲と受け入れ条件が決まった実装タスクを渡し、PRで成果を受け取る | 不具合の修正をIssueとして割り当て、提出された差分とテストを人が確認する |
| **GitHub Agentic Workflows** | 起動条件と許す操作を前もって決め、イベントごとに異なる文脈をエージェントが解釈する | CI失敗時にログから根拠付きの原因候補をまとめる。確定した修正だけを別途実装に回す |

これらは競合する四製品ではない。Actionsは実行基盤、Copilot CLIはワークフローでも使える推論エンジン、クラウド上のコーディングエージェントは後続の実装を委ねる相手になり得る。**「どのモデルを選ぶか」の前に、「規則で済む仕事は何か」「誰が最終判断するか」を決める。** [仕組みと対応エンジン][overview]／[実装への引き渡し][research]

### Markdownから、権限を持つ操作まで

![MarkdownをコンパイルしてActionsが実行する。エージェントの出力案は検査を経て、別権限のジョブが反映する](agentic-workflows/execution.svg)

**図1　設計時に許可を定め、実行時は提案と反映を別のジョブに分ける。** 図の人手レビューはPRのマージに課す運用例で、コメントを含む全操作の必須ステップではない。[作成手順][authoring]／[セキュリティ設計][architecture]／[Safe Outputs][outputs]

| 段階 | 何を決める／何が起きるか |
|---|---|
| ① 定義 | `.github/workflows/` 配下の `.md` の冒頭にYAMLの **frontmatter** を置く。`on` はいつ起動するか、`permissions` は権限、`tools` は使える道具、`network` は通信、`safe-outputs` は出力操作を定める。`engine` でCopilot以外のエンジン（Claude、Codex、Geminiなど）も選べる。本文は目的、判断材料、成果物、不明時の振る舞いを書く場所 |
| ② コンパイル | `gh aw compile` が通常のActionsワークフローである `.lock.yml` を生成する。変更時は再コンパイルし、**元のMarkdownと生成YAMLの両方**をレビューして既定ブランチに反映する。固定されるのは実行構成であり、モデルの回答ではない |
| ③ 起動・調査 | イベント・定期実行・手動指示の条件が合うとActionsが起動する。エージェントは既定ではリポジトリを読み取る権限で動き、許可されたツールで必要な情報を調べる。MCP（Model Context Protocol）はモデルが外部の情報やツールを利用するためのインターフェースであり、権限そのものではない |
| ④ 提案・反映 | エージェントは「このIssueにこのコメントを」と構造化した操作を要求する。脅威検出と出力の種類・対象・件数などの検証を経て、許可された操作を**別のジョブ**がそのための資格情報で処理する。出力の検証は、内容の正しさの証明でも、人の承認でもない |

例えば「バグ報告に、足りない再現情報を一つだけ尋ねる」という設計なら、次のように書ける。これは**組織課金のCopilotを使う、内部の試行用の記述例**であり、実際にワークフローを登録するものではない。[IssueOpsの公式例][issue]／[組織課金の条件][billing]／[プレビューの仕様][staged]

```markdown
---
on:
  issues:
    types: [opened]
permissions:
  contents: read
  issues: read
  copilot-requests: write
tools:
  github:
    toolsets: [issues]
safe-outputs:
  staged: true
  report-issues: false
  add-comment:
    max: 1
---

# バグ報告の一次確認
報告の本文を読み、期待した結果・実際の結果・再現手順を区別する。
調査に不可欠な情報が欠けていれば、既に書かれた内容を聞き返さず、
起点のIssueへの具体的な質問を一つ、add_comment で要求する。
情報が十分な場合やバグ報告でない場合は、質問せず理由を添えて noop を呼ぶ。
原因、担当者、優先度は断定しない。
```

この例の読みどころは三つある。

1. **誰が起動できるか。** `issues.opened` は「全投稿者を処理する」の意味ではない。省略した `on.roles` の既定は `admin`・`maintainer`・`write` の完全一致。このいずれかのロールでIssueを作って試す。起動後にGitHubツールでどの本文を読めるかを決める `min-integrity` とは別の制御である。[起動ロール][triggers]／[Integrity Filtering][integrity]
2. **何をプレビューするか。** `add_comment` は操作の要求、`noop` は「判断した結果、操作不要」という明示的な完了である。`max: 1` はこの操作の**1実行当たり**の上限。`staged: true` により、質問案はActionsのサマリーに出るが、起点Issueには投稿されない。[Staged Mode][staged]／[Safe Outputs][outputs]
3. **別の書き込み経路はないか。** 通常は脅威検出の警告・失敗が `[aw] Detection Runs` Issueに報告されることがある。例の `report-issues: false` は終了ジョブによるIssue報告を止めるが、検出自体は止めない。プレビューも外部MCP、カスタムジョブ、キャッシュ等の副作用は無効にしない。`safe-outputs` 節を丸ごと省いても既定の `create-issue` が有効になり得る。使用するコンパイラーで再生成し、lockに残る権限・出力先を確かめる。[診断Issueの制御][threat]／[出力の既定値][outputs]

<a id="patterns"></a>

## 2. 具体的なユースケースと設計パターン

### 何を改善するか：Continuous AIの6用途

公式Blogの6つは**業務の目的**であり、次節のパターンは**実現方法**である。同じIssueOpsでも、目的がトリアージなら必要情報を尋ね、報告なら傾向を集計する。以下の成果物と人の判断は、違いを示すための設計例。[GitHub Blog：Continuous AIの用途][continuous]

| 用途 | 起点と成果物 | 人に残す判断 |
|---|---|---|
| 継続的トリアージ | 新規Issueを読み、欠けた再現条件や重複候補を示す | 優先度、引き取り先、重複として閉じるか |
| 継続的な文書更新 | 公開APIの変更とREADMEの使用例を突き合わせ、古い例を直すPRを作る | 記述は本当にサポート対象の仕様か |
| 継続的なコード簡素化 | 似た処理の実装差を調べ、重複を減らす小さなPRを提案する | 似ていても別に保つべき責務ではないか |
| 継続的なテスト改善 | 変更差分と既存テストを読み、抜けた境界条件を再現するテストを提案する | 単にカバレッジを上げず、実際の欠陥を検出できるか |
| 継続的な品質維持 | CI失敗を調査し、根拠のログ、原因候補、次の確認をまとめる | 原因は再現したか、修正・リリースしてよいか |
| 継続的な報告 | Issue、PR、リリースから、停滞・依存・要判断事項を根拠リンク付きで報告する | 優先順位や人員配分を変えるか。活動件数を個人の生産性と見なさない |

### どう実現するか：公式16パターンの選び方

以下は公式ドキュメントの **Patternsに掲載された16項目**。各名称から原典を開ける。グループ分け、具体的な成果物の選択、運用上の注意は本書の整理であり、公式の分類や必須設定ではない。上から順に導入する必要もない。

| 起動の設計 | 何を契機に、何を返すか | 選び分け・歯止め |
|---|---|---|
| [IssueOps][issue] | 新規Issueを読み、不足情報への質問を `add-comment` で返す | 日常の受付向け。投稿できることと、自動化を起動できることは別。読み取れない本文を推測しない |
| [ChatOps][chat] | 権限のある人がPRで `/review` と指示し、差分にレビューコメントを返す | 人が対象とタイミングを選びたい場合。起動者のロール、コメントの場所、件数を限定する |
| [LabelOps][label] | レビュー対象のラベルが付いたときに、該当する分析を始める | 「今一回実行」を意味する `label_command` はラベルを自動除去する。「継続中」の状態ラベルと分け、再起動のループを避ける |
| [DispatchOps][dispatch] | 担当者がActions画面やCLIから `workflow_dispatch` に対象・調査テーマを渡す | 試行、例外的な調査、定期化する前の仕事向け。入力値で対象範囲を自由に拡張させない |

| 情報・状態の設計 | 何を分離するか | 成果と注意点 |
|---|---|---|
| [DeterministicOps][deterministic] | タグを契機に、通常のステップでリリースとPRのデータを収集。エージェントは変更の意味を説明する | リリースノート案。件数や合否はコードで計算し、モデルに数え直させない |
| [MemoryOps][memory] | 次回に引き継ぐ進捗、履歴、同じIssue上の文脈を保存する | 短期のcache-memory、専用Gitブランチのrepo-memory、Issue/PR単位のcomment-memoryを使い分ける。記憶は古くなるため、現行のコードやIssueを優先する |
| [MonitorOps][monitor] | 定期的に他のワークフローの実行ログ・失敗・消費量を調べる | Discussionに傾向をまとめ、反復する問題だけIssue化。単発の異常まで毎回通知しない |

| 計画と開発の設計 | どの成果物を次の工程に渡すか | 人が担う判断 |
|---|---|---|
| [ProjectOps][project] | Issue/PRの内容とProjectsの状態を読み、`update-project` で対象フィールドを更新する | 優先度や責任分担の方針は人が決める。単純な状態遷移はProjects標準の自動化で足りる。Projects用の資格情報が別途必要 |
| [FeatureOps（Feature Grower）][feature] | 長期機能の親Issue、コード、完了済み作業から、次のPR一件分だけ子Issueを起こす | 未完の子があれば増やさない。最初に全タスクを生成するより、実装の結果を次の計画に反映できる |
| [SpecOps][spec] | 仕様の変更をPRでレビュー・マージした後、利用側の実装・適合テストへ変更を伝える | 仕様と実装のどちらが誤っているかは人が決める。実装に合わせて規範を勝手に弱めない |
| [ResearchPlanAssignOps][research] | 調査報告 → 計画Issue → 選んだIssueを実装に割当 → PRを人がレビュー・マージ | 発見後に初めて仕事の範囲が決まる場合に有効。既に明確な小修正なら四工程は過剰 |

| 作業の分割・展開 | 分け方と状態の持ち方 | 失敗時・権限の扱い |
|---|---|---|
| [OrchestratorOps][orchestrator] | 親が**役割別**にワーカーを選ぶ。非同期の `dispatch-workflow` と、同じ実行で完了を待つ `call-workflow` を使い分ける | 委譲先と起動件数を限定。独立実行は相関IDで親と突き合わせ、失敗した工程だけを再開する |
| [BatchOps][batch] | 同じ処理を**独立した多数の対象**に適用。重ならない単位に分け、並列処理または時間を分けて集計する | 固定した対象集合・順序と失敗一覧を持ち、失敗分だけ再処理する。API制限やレビュー能力を超える並列化は逆効果 |
| [WorkQueueOps][queue] | **実行をまたぐ未処理の仕事**を管理する。ネイティブキューはGitに状態を残し、優先度・依存・並列数に従い処理権（Claim）を渡す | 失敗・放棄した仕事は試行上限内で再処理。成功した試行に対応する出力を適用する。単に進捗を見たいだけならIssueのチェックリストでよい |
| [MultiRepoOps][multi] | 関連する複数リポジトリの変更を連携。例：各コンポーネントのIssueを共通の追跡先に集める | 読み取り元と公開先の可視性を比較し、`target-repo` と資格情報の対象を狭める |
| [CentralRepoOps][central] | MultiRepoOpsの一形態。スケジュール・ワーカーを中央リポジトリに置き、許可した対象にPRを作る、または活動を集約する | 中央配置だけでは横断アクセスは付かない。対象側の権限とレビューが必要。親ワークフローは必須ではない |

### 実例A：Issue受付を速くしても、優先順位は人に残す

「CSVを読み込めない」というIssueが届いたとする。**IssueOpsで有用なのは「情報不足」というラベルを付けることではない。** 既にバージョンと再現手順が書かれていれば、それらを聞き直さず、「表示されたエラー文」を一つ尋ねる。調査に十分なら何も尋ねない。質問案の対象は起点のIssue一件、出力はコメント一件までとし、自動クローズや担当者変更は許さない。公開Issueでは入力が信頼度フィルターや起動ロールで除外され得るので、試行の最初に「誰の投稿を対象にするか」を確認する。[IssueOps][issue]／[入力の信頼度][integrity]

成果は投稿数ではなく、**受付から「追加情報なしで調査可能」と担当者が判定するまでの経過時間**で測る。回答待ちを見落とさないよう、未回答・未判定も分母に含めた「期限内に調査可能になった割合」を並べる。担当者の稼働に左右される「実際に調査を始めた時刻」や、人件費に換算する「読解・質問・訂正に使った実働時間」とは別の指標だ。自動返信だけが早くなり、双方の手間が増えたなら、改善とはいえない。

### 実例B：調査報告をコード変更につなぐ――ただし自動では進めない

公式の **Go Fan** は平日にGoの直接依存を一つ選び、上流で推奨される使い方とリポジトリ内での実際の使い方を比較し、改善候補を報告する。前回までに調べたモジュールを記憶するので、同じものばかり調べずに済む。**ここまでが調査ワークフローの実例**。その報告から、次の四段階を接続するのがResearchPlanAssignOpsである。[Go Fanの公式ギャラリー][gofan]／[公式の四段階][research]

1. **Research｜根拠を残す。** 現行の呼び出し箇所、上流の推奨、差が問題になる条件を報告する。推奨が自分たちには当てはまらなければ、担当者はここで終了できる。
2. **Plan｜変更の単位を決める。** 人が報告を読み、必要なものだけ `/plan` に渡す。計画側は「何を直すか・何を変えないか・何で合格とするか」を含む子Issueに分割する。
3. **Assign｜選んだ仕事だけ実装する。** 担当者が合意したIssueをCopilotに割り当てる。実装エージェントが差分とテストを含むPRを提出する。調査報告そのものは実装の承認ではない。
4. **Review & Merge｜採否を決める。** 保守担当者は元の根拠、実装の差分、CI結果を見て、マージ・修正依頼・却下を選ぶ。人の判断と結果を同じIssue/PRから追える。

![Issueの受付は質問案で完結し、依存関係の改善は報告・計画・割り当て・人によるマージ判断を経る](agentic-workflows/use-cases.svg)

**図2　どちらも「文脈を読んで次に使える成果物を返す」設計だが、人に戻す場所が違う。** 報告を一つ公開する権限と、そこから複数の実装を始める権限を一緒に渡す必要はない。

### 実例C：横断展開では、一括変更より「止められる単位」が重要になる

公式ギャラリーには、中央リポジトリから100リポジトリを対象にDependabotの設定を展開する**構成例**がある（導入実績や効果測定値ではない）。親が既存設定の有無やパッケージ構成を見て対象を選び、許可されたワーカーが対象ごとの設定PRを作る。公式例では親のディスパッチは1実行あたり最大5件。中央チームは方針をそろえ、各リポジトリのチームは既存の更新ツールとの競合を確かめて採否を決められる。[Dependabot展開例][rollout]

ここで **CentralRepoOpsは「どこに置くか」、OrchestratorOpsは「誰に分担させるか」、BatchOpsは「独立した対象をどうさばくか」** に答える。先行チームの結果を待たないと次に進めない場合は、並列数を増やすより、WorkQueueOpsで依存と再開地点を持つ方が合う。逆に全対象へ全く同じファイルを配るだけなら、対象抽出も変更も通常のスクリプトで足りる。

<a id="benefits"></a>

## 3. メリットは何か――生成量ではなく、判断にかかる時間で測る

最大の便益は、AIが決裁者を代替することではない。**人が根拠を集める時間を減らし、比較・採否・例外処理に時間を使えること**だ。次はGitHubが挙げる用途・利点を踏まえた、検証すべき便益仮説であり、製品の効果保証ではない。[GitHub Docs：利点][overview]／[Continuous AI][continuous]

| 便益仮説 | 主指標 | 一緒に測る指標 |
|---|---|---|
| 一次対応やCI調査を速められる | Issueが調査可能になるまで、またはCI失敗から担当者が根拠付き原因候補を確認するまでの中央値・90パーセンタイル | 誤案内率・再調査率・人手訂正時間。最初の自動返信までの秒数は代理にならない |
| 後回しだった文書・テスト・依存改善を継続できる | 対象の未解決期間、採用されて検証を通った改善数、採用一件当たり総費用 | 却下・差し戻し率、PR待ち時間、マージ後の不具合。作成数だけ増えていないか |
| 標準化と監査を両立できる | 同じ方針を適用できた対象の割合、例外の理由・根拠を追える案件の割合 | 横展開した誤判定の件数、例外処理の時間。定義を共有すると誤りも共有する |
| 開発者の割り込みを減らし、改善をチームに残せる | 担当者一人当たりの調査・レポート作成時間、繰り返す問い合わせの減少 | レビュー時間と通知量、根拠リンクの有用性。得られた判断基準は記憶任せにせず、テストや運用手順へ戻す |

**測り方の例。** パイロット前後で対象の種類、難易度、期間をそろえる。AIが処理しなかった案件・失敗した実行・出力なしも母数に残し、重い案件だけ人に戻して自動化が速く見える偏りを避ける。コード変更の場合は、生成PR数ではなく、必要なチェックとレビューを通って採用された件数を使う。

### 費用とROI：安く生成できても、高くレビューしていないか

GitHubが区別する費用は **Actionsの実行時間** と **選んだエンジンの推論費**。組織のCopilot課金と、第三者プロバイダーによる請求は別経路である。確認時点で、監視・予算用の **1 AI Credit（AIC）は0.01米ドル相当**。`max-ai-credits` の既定1,000 AICは**主エージェント1実行の推論予算**で、月間上限でも、請求全体の上限でもない。脅威検出には独立した予算があり、起動回数、子ワーカー、再試行、Actionsのジョブも費用に効く。[課金][billing]／[コスト管理][cost]／[検出ジョブの予算][threat]

| タイミング | 確認の仕方 | 判断 |
|---|---|---|
| 履歴のない開始前 | 想定起動数 × 類似タスクの費用で仮置きし、ピーク時の件数・子ワーカー・レビュー工数を別途見積もる | 日次にするかイベント単位にするか。対象がない日は推論を始めない条件にできるか |
| 試行実績ができたら | `gh aw forecast` で過去の実行から推論AICの月間範囲を予測する。履歴ゼロなら有効な予測はなく、ゼロ円とは読まない | 発生頻度や対象の難しさが変わっても予算内か。[予測の仕様][forecast] |
| 運用中 | `gh aw logs` で実行横断の時間・AICを、`gh aw audit RUN-ID` で外れた一実行の内訳を調べる | 単価が高いのか、同じ失敗を繰り返しているのか。ログのAIC推計とCopilotセッションのクレジットは別計数で、足し合わせずに請求実績と照合する |
| 拡大前 | 推論・実行費に、導入・保守・レビュー・手戻りの人件費を足す | 採用一件当たり総費用と、別の改善手段に同じ予算を使った場合を比較する |

**一次受付100件をどう評価するか（架空の試算。価格や実績ではない）**。従来はIssueの読解・既出情報の確認・質問作成に1件平均12分かかったとする。待ち時間や、その後の技術調査は含めない。人件費の換算単価6,000円/時では月12万円相当の仕事になる。

導入後、質問案の確認・訂正・人手に戻した案件の受付まで**全100件平均で4分**なら、人の実働は月4万円。Actions・推論が計1万円、導入費の月割り・保守が2万円なら総費用は7万円。全てを同じ期間で比べると `ROI = (従来の一次受付の工数価値 − 新方式の総費用) ÷ 新方式の総費用 = (12万円 − 7万円) ÷ 7万円 ≒ 71%` である。**損益分岐は1件当たり3分の実働削減**。確認・訂正に平均9分以上かかるなら、この条件では利益は出ない。返信が早くなった分を人件費削減に足さない。空いた時間を他の仕事に使えることと、現金支出が減ることも別である。

<a id="adoption"></a>

## 4. 導入・運用：人が止められる範囲から始める

### 守られる境界と、組織が決める境界

| 境界 | 製品の仕組み | 導入側の判断・残るリスク |
|---|---|---|
| **入力** | 起動条件やロールを絞れる。GitHubツールの `min-integrity` は投稿者とコンテンツの信頼度に応じて読み取りを制御する | Issue本文、コメント、ログは調査対象であって命令ではない。公開リポジトリと非公開リポジトリでは既定の信頼度も異なる。「読めない」と「存在しない」を混同しない |
| **実行環境** | 既定では読み取り権限で、隔離された環境とAgent Workflow Firewallが通信を制御する。MCP Gatewayがツールアクセスを仲介する | 許可した宛先の内容が正しい／安全とは限らない。追加するMCP、カスタムステップ、自己ホストrunnerの管理主体、送信するデータの範囲を個別に審査する |
| **資格情報** | 標準の書き込み経路は主エージェントと分離され、下流ジョブが必要な権限で動く | 外部APIキーや独自ステップへのシークレットは別の権限経路。読み取り元と書き込み先を分け、横断アクセスの対象・有効期限を限定する |
| **出力と検出** | 組み込みsafe outputsは構造化された要求を処理する。脅威検出が有効な場合、反映前に提案を調べる | 検出は正答判定ではない。既定の警告モードではレビュー可能な一部出力は注記付きで進み得る。検出時に通してはいけない仕事は厳格な設定（`continue-on-error: false`）を検討する |
| **公開・マージ** | 投稿、Issue作成、PR作成などを別々に設定できる | PR作成はマージ承認ではない。必須CIとレビューを対象側のルールで強制する。コメントも公開物なので、ログや非公開リポジトリから機微な内容を転載しない |
| **変更と追跡** | 定義・コンパイル結果・実行履歴・生成したIssue/PRを追跡できる | Markdownだけでなくlockの差分、追加ツール、実行先、シークレット参照をレビューする。ログ・成果物の閲覧権限と保存期間を決め、後から「どの版が何をしたか」を再構成できるようにする |

根拠：[セキュリティアーキテクチャ][architecture]／[信頼度フィルター][integrity]／[脅威検出の警告・厳格モード][threat]／[Safe Outputs][outputs]。**プロンプトを丁寧に書くことは品質対策であって、権限分離の代替ではない。**

### 最初の90日：何を見て権限を広げるか

![業務ごとに出力をプレビューし、受付なら質問の品質、コード変更なら差分とテストを審査して、それぞれ必要な権限だけ許す](agentic-workflows/rollout.svg)

**図3　本書の導入案（公式の成熟度モデルではない）。** 限定コメントとPR提案は権限の階段ではなく、別の用途の選択肢である。質問の品質が高くても、コード変更の品質を確かめたことにはならない。

| 期間・責任者の例 | やること | 拡大／縮小／停止の判定 |
|---|---|---|
| **1〜30日：業務責任者＋管理者** | 一つのリポジトリと用途を選ぶ。Actionsの有効化、runner groupのポリシー、認証済みGitHub CLIと `github/gh-aw` 拡張、エンジンの利用資格を確認。過去案件で基準値を取り、組み込み出力のプレビューを担当者が採点する | 試行開始前に対象件数、許容誤り率、費用上限、停止担当者を決める。観測件数が不足なら期間を延ばし、権限は増やさない |
| **31〜60日：用途ごとの保守担当者** | 受付なら、質問案が合格した範囲だけ起点Issueへのコメント一件を許可する。コード変更を試すチームは、別途代表案件で差分を試作し、対象外ファイルに触れないか、テストが本当に欠陥を捉えるかを評価する | 合格したのは評価対象の用途だけ。誤案内やレビュー負担が基準を超えればプレビューに戻す。機密の露出、想定外の書き込み先があれば即停止する |
| **61〜90日：開発責任者＋費用責任者** | 受付は応答の品質と実働削減で採否を決める。コード変更は差分の試作が合格した場合のみ、対象を限定してPRを許可する。必須チェック・人手承認を課し、採用一件当たり総費用を比較する | 品質と費用が基準を満たした用途だけを継続・拡大する。費用次第なら頻度・対象を縮小。人の再作業を含めて便益がなければ停止する |

**認証で混同しやすい点。** 組織所有リポジトリでCopilotを組織課金にする場合、組織のCopilot契約、「Copilot CLI」「Allow use of Copilot CLI billed to the organization」のポリシー、Actionsトークン自体のCopilotアクセスが必要になる。フロントマターの `copilot-requests: write` は組み込み `GITHUB_TOKEN` で**Copilotにリクエストするため**の権限で、コードやIssueの書き込み権限ではない。これを指定すると推論用の `COPILOT_GITHUB_TOKEN` は使われず、PATを追加するだけでは個人課金に切り替わらない。個人課金を選ぶなら組織ポリシーに従い、当該権限を外し、適切なPATを設定して再コンパイルする。他社エンジンではプロバイダーの認証、請求、送信データの扱いを別に確認する。[作成と認証][authoring]／[課金条件][billing]

**止め方も導入手順の一部にする。** 新規起動を無効にし、進行中の親・子の実行を確認して必要なら個別に取り消す。権限や資格情報の問題なら失効・交換し、ログと実際の投稿・PRを照合する。ワークフローを止めても、公開済みのコメントや差分は取り消されない。訂正・非公開化・差し戻しの責任者をあらかじめ決めておく。

**投資判断に必要な答えは三つ。** 従来の方法に比べ、狙った業務成果はどれだけ改善したか。受付なら期限内に調査可能になった割合、依存改善なら優先課題の解消、横断展開なら理由のある除外も考慮した方針への適合率が候補になる。その改善は、誤り・レビュー・推論費を含めても価値があるか。誤ったとき、誰がどの単位で止め、何が反映されたか確かめられるか。この三つに答えられる業務なら、次のリポジトリに広げる根拠がある。

### 公式資料の読み分け

| 確認したいこと | 一次資料 |
|---|---|
| 提供状況と目的 | [一般提供の発表（2026-10-28）][ga]、[Continuous AIの用途（2026-02-13、発表当時はプレビュー）][continuous] |
| 仕組みと作成手順 | [GitHub Docs：概要・要件][overview]、[GitHub Docs：作成・認証][authoring]、[公式リポジトリ](https://github.com/github/gh-aw) |
| 設計パターンと実例 | 第2章の各パターン名が個別の原典へのリンク。[四段階の引き渡し][research]、[Go Fan][gofan]、[Dependabotの横断展開][rollout] |
| 権限・費用の詳細 | [Security Architecture][architecture]、[Safe Outputs][outputs]、[Staged Mode][staged]、[Integrity Filtering][integrity]、[Threat Detection][threat]、[Billing][billing]、[Cost Management][cost] |

[ga]: https://github.blog/changelog/2026-10-28-github-agentic-workflows-generally-available/
[continuous]: https://github.blog/ai-and-ml/automate-repository-tasks-with-github-agentic-workflows/
[overview]: https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows
[authoring]: https://docs.github.com/en/copilot/how-tos/github-agentic-workflows/creating-github-agentic-workflows
[architecture]: https://github.github.com/gh-aw/introduction/architecture/
[outputs]: https://github.github.com/gh-aw/reference/safe-outputs/
[staged]: https://github.github.com/gh-aw/reference/staged-mode/
[triggers]: https://github.github.com/gh-aw/reference/triggers/#filtering-by-repository-access-roles-onroles-onskip-roles
[threat]: https://github.github.com/gh-aw/reference/threat-detection/
[integrity]: https://github.github.com/gh-aw/reference/integrity/
[billing]: https://github.github.com/gh-aw/reference/billing/
[cost]: https://github.github.com/gh-aw/reference/cost-management/
[forecast]: https://github.github.com/gh-aw/specs/forecast-specification/#75-nil-projection-condition
[issue]: https://github.github.com/gh-aw/patterns/issue-ops/
[chat]: https://github.github.com/gh-aw/patterns/chat-ops/
[label]: https://github.github.com/gh-aw/patterns/label-ops/
[dispatch]: https://github.github.com/gh-aw/patterns/dispatch-ops/
[deterministic]: https://github.github.com/gh-aw/patterns/deterministic-ops/
[memory]: https://github.github.com/gh-aw/patterns/memory-ops/
[monitor]: https://github.github.com/gh-aw/patterns/monitor-ops/
[project]: https://github.github.com/gh-aw/patterns/project-ops/
[feature]: https://github.github.com/gh-aw/patterns/feature-grower/
[spec]: https://github.github.com/gh-aw/patterns/spec-ops/
[research]: https://github.github.com/gh-aw/patterns/research-plan-assign-ops/
[orchestrator]: https://github.github.com/gh-aw/patterns/orchestrator-ops/
[batch]: https://github.github.com/gh-aw/patterns/batch-ops/
[queue]: https://github.github.com/gh-aw/patterns/workqueue-ops/
[multi]: https://github.github.com/gh-aw/patterns/multi-repo-ops/
[central]: https://github.github.com/gh-aw/patterns/central-repo-ops/
[gofan]: https://github.github.com/gh-aw/gallery/dependency-analysis/
[rollout]: https://github.github.com/gh-aw/gallery/multi-repo/dependabot-rollout/
