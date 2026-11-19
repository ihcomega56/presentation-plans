# トークン最適化の汎用TIPs

AIアシスタントやエージェントの利用時に、品質を落とさず不要な入力・出力・ツール実行を減らすための実践集です。GitHub Copilot以外のツールにも応用できます。

> トークン数だけで請求額が決まるとは限りません。製品・プランによって、モデル別のAIクレジット、プレミアムリクエスト、利用枠などの計算方法が異なります。最適化前後は、利用中サービスの課金・利用量の定義に沿って確認してください。

## 選択

### モデル

- 自動選択がある場合は活用する。モデルを毎回手で選ぶコストや、強いモデルを選びっぱなしにする無駄を減らせる。
- 推論強度をむやみに上げない。まず低〜中程度で試し、難しい設計判断や複雑なデバッグなど、必要性があるタスクだけ上げる。
- タスクに合うモデルを選ぶ。分類・要約・定型変換には軽量モデル、複雑な推論や広範囲の変更には高性能モデルを候補にする。
- モデル、推論強度、実行パターンは品質・速度・費用のトレードオフで選び、同じ条件の代表タスクで比較する。
- プラン、管理者ポリシー、モデルの提供状況、請求方式を確認する。「トークン数が少ない」ことだけで費用が下がるとは限らない。

### カスタム指示とスキル

- 繰り返し行う作業や、毎回説明しているプロジェクト固有の規約は、カスタム指示やスキルにまとめる。
- すべての依頼に共通する指示と、必要なときだけ使う作業固有の指示を分ける。常時読み込む指示は短く保つ。
- 指示は具体的・簡潔・相互に矛盾しないものにする。重複、古い情報、不要な背景説明を整理する。
- 同じ内容をプロンプト、カスタム指示、ファイル添付へ重ねて載せない。

### 実行モード

- Ask/Chatは質問や小さな調査、Planは複数段階の作業を始める前の設計、Agentは対象と完了条件が明確な実装に使い分ける。
- いつも自律性の高いAgentを使わない。必要以上の探索、ツール実行、反復を起こさない作業モードを選ぶ。
- 大きな変更はPlanで範囲と手順を絞ってから実行する。単純な作業のためだけに計画や複数段階の委譲を増やさない。
- 同じ作業でも、利用クライアントによってモード名や動作が異なる。実際のUI/CLIで使えるモードを確認する。

## 文脈の設計

### 具体的な指示

- 例を交えて、対象、目的、制約、期待する結果を具体的に書く。曖昧な依頼による推測ややり直しを減らす。
- 対象ファイル、関数、ディレクトリ、差分、ログのエラーと時間帯など、調べる場所を指定する。
- 必要な回答の形や詳しさを伝える。「原因と修正案だけ」「変更ファイルと確認結果を箇条書きで」など、不要に長い出力を避ける。
- 既存のコード規約や出力例を示す場合は、関係する短い例に絞る。

### 不要な情報を整理する

- 会話やファイルを丸ごと再掲せず、必要な情報と関連箇所を渡す。長いログはエラー前後の状況・再現条件を残して絞る。
- 不要な処理過程ではなく、求める結果や判断材料を渡す。根拠の確認に必要な情報まで省かない。
- 大規模リポジトリ全体や大量の資料を毎回コンテキストに含めない。検索で関連部分を取得する方式と、個別ファイル全文を常時含める方式を使い分ける。
- 作業に関係しない過去の会話や背景情報は持ち込まない。プロジェクトの定常的な知識は短い指示へ、作業固有の知識はその依頼へ分ける。

### AIの使いどころを意識する

- 機械的に決まるテキスト処理、検索、整形、lint、テスト、SASTなどは、既存ツールやスクリプトを優先する。
- 決定的なツールで安価・高速・再現可能にできる処理まで、エージェントに都度推論させない。
- 設計判断、曖昧な要求の整理、複数ステップの変更など、推論が価値を生む仕事にAIを使う。

## 会話と実行の制御

### リセットと要約

- 間違った方向へ進み始めたら早めに止め、何が違うかと正しい目的を短く伝える。誤った前提のまま反復させない。
- 話題や作業内容が変わったら、無関係な履歴を引き継がない新しい会話・セッションを使う。
- 会話履歴が長くなったら、必要な要点を保って要約・圧縮する。Copilot CLIでは `/compact` が使える。
- `/clear` や `/new` はCLIの会話切り替えに使う。履歴を残して再開する必要があるなら、削除・リセットの前にCLIのセッション管理方法を確認する。

### 不要なツールをオフにする

- タスクで使わないMCPサーバー、プラグイン、ツール、コンテキストソースは有効化しない。
- ツールの数を減らすだけでなく、不要な探索やツール呼び出しを避ける指示・権限設定にする。
- 作業に必要なツールへのアクセスは残し、利用量削減のために検証や安全上必要な確認まで省かない。

### 実行条件と並列化

- 依頼前に、対象範囲、許可する操作、終了条件、必要なテストを決める。完了条件を満たした後の不要な調査や反復を止める。
- 対話型の作業では、必要なターン数・試行回数や中断条件も先に決め、進展のない反復を続けない。
- `/fleet` は複数の独立した作業を並列に進めるときの選択肢。並列化は所要時間を短縮しうる一方、複数エージェントの作業で総利用量が増えることがある。トークン節約策として常用せず、独立性と便益を見て選ぶ。
- タスク単位で支出を予測・制御できるツールでは、上限や予算を設定する。たとえばCopilot CLIのAI credit session limitは、ソフト上限であり応答処理中は超過しうる。

## 継続的に改善する

- 同じ目的・完了条件のタスクで、品質、利用量、完了時間、手直し回数を比較する。利用量だけを減らして品質を落とさない。
- Copilot CLIの `/chronicle cost-tips` で、最近のセッションにおけるトークン利用、プロンプト長、ツール呼び出し、継続ターンなどを振り返り、改善案を得る。
- Agentic Workflowsでは `gh aw forecast` でAIクレジットの月次予測を確認し、`gh aw logs` や `gh aw audit RUN-ID` で実行ごとの利用量と推定費用を調べる。推定値は請求額と一致するとは限らないため、プロバイダーの請求画面でも確認する。
- まず一つの反復作業で改善を試し、効果が確認できてからチームの標準へ反映する。

## コマンド早見表

以下は製品・クライアント固有の例です。コマンドや機能の提供状況は、利用中のバージョンとプランで確認してください。

| コマンド | 用途 | 留意点 |
|---|---|---|
| `/compact` (Copilot CLI) | 会話履歴を要約し、コンテキスト使用量を抑える | 要約後に必要な前提が残っているか確認する |
| `/clear`・`/new` (Copilot CLI) | 無関係になった会話から切り替える | 会話を再開する必要があるときはセッション管理を使う |
| `/fleet` (Copilot CLI) | 分割可能な作業を並列化する | 時間短縮向け。総利用量は増える可能性がある |
| `/chronicle cost-tips` (Copilot CLI) | 過去の利用履歴を分析し、コスト最適化の提案を得る | Copilot CLIの履歴を使う |
| `/limits set max-ai-credits N` (Copilot CLI) | セッションのAIクレジット上限を設定する | パブリックプレビューのソフト上限。最低値など現行制約を確認する |
| `gh aw forecast` (Agentic Workflows) | Agentic Workflowsの月次AIクレジット利用を予測する | GA後のCLI機能。予測値として扱う |
| `gh aw logs` / `gh aw audit RUN-ID` | Agentic Workflows実行の時間・トークン・推定費用を見る | 推定値をプロバイダーの請求情報と照合する |

## 参考資料

- [GitHub Copilot CLI command reference](https://docs.github.com/copilot/reference/cli-command-reference)
- [Best practices for GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/cli-best-practices)
- [Using GitHub Copilot CLI session data (`/chronicle`)](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/chronicle)
- [Setting an AI credit session limit in GitHub Copilot CLI](https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/set-session-limit)
- [Delegating and parallelizing work with agents (`/fleet`)](https://docs.github.com/copilot/concepts/agents/copilot-cli/fleet)
- [GitHub Agentic Workflows: monitor and understand usage](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows)
- [About GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion)
- [About GitHub Copilot Spaces](https://docs.github.com/en/copilot/concepts/prompting-and-context/spaces)
- [Custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions)
