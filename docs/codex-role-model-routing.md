# Codex ロール別モデルルーティング

ローカルCodexで `build-app-chat` を作業させるための、コスト優先のロール別モデル割り当てです。設定本体は `.codex/config.toml` と `.codex/agents/*.toml`、委譲ルールは `AGENTS.md` にあります。

## 前提

- 親エージェントがオーケストレーターを務め、必要に応じてサブエージェントへ明示的に委譲する
- カスタムエージェントごとに `model` と `model_reasoning_effort` を固定する
- モデル名はアカウント、プラン、Codexバージョンで利用可否が変わる。最初に `/model` で利用可能モデルを確認する
- 既定はTerra/Lunaに寄せ、Solは設計、レビュー、セキュリティのゲートだけに使う
- Astraは通常割り当てから外し、Sol highでも判断できない場合の最終エスカレーションにする
- 安価で速いモデルは、探索、抽出、分類、定型作業、評価集計に寄せる
- 実装の主力はTerraとし、失敗時だけSolへ上げる

## 割り当て

| ロール | モデル | 推論量 | 用途 | エスカレーション先 |
|---|---|---|---|---|
| orchestrator（親） | `gpt-6.1-terra` | medium | 計画、委譲、統合、日常判断 | `gpt-6.2-sol` medium |
| architect | `gpt-6.2-sol` | high | アーキテクチャ、設計判断、難しい障害切り分け | `gpt-6.3-astra` high |
| explorer | `gpt-6-luna` | low | ファイル探索、参照検索、単純な事実確認 | `gpt-6.1-terra` low |
| source-auditor | `gpt-6-luna` | medium | 情報源棚卸し、文書構造、OCR・引用可能性 | `gpt-6.1-terra` medium |
| test-designer | `gpt-6.1-terra` | high | テストケース妥当性、Gold Context、評価設計 | `gpt-6.2-sol` high |
| implementer | `gpt-6.1-terra` | medium | 通常実装、修正、テスト追加 | `gpt-6.2-sol` medium |
| ui-implementer | `gpt-6.1-terra` | low | React UI、表示、視覚確認、アクセシビリティ | `gpt-6.1-terra` medium |
| reviewer | `gpt-6.2-sol` | high | コード・設計レビュー、回帰リスク | `gpt-6.3-astra` high |
| security-auditor | `gpt-6.2-sol` | high | 権限、外部送信、インジェクション、秘密情報 | `gpt-6.3-astra` high |
| evaluator | `gpt-6-luna` | medium | 評価実行、失敗分類、指標集計 | `gpt-6.1-terra` medium |
| docs-writer | `gpt-6-luna` | low | 文書作成、要約、リリースノート | `gpt-6.1-terra` low |

## フェーズ別ルーティング

| フェーズ | 主担当 | 補助 |
|---|---|---|
| 現状調査 | explorer | architect |
| ユースケース・RAG仕様検討 | architect | test-designer, source-auditor |
| 情報源確認 | source-auditor | explorer |
| テストケース妥当性検証 | test-designer | source-auditor |
| 設計 | architect | security-auditor, test-designer |
| データ取り込み実装 | implementer | source-auditor |
| 検索・回答実装 | implementer | test-designer |
| UI実装 | ui-implementer | reviewer |
| テストケース検証 | evaluator | test-designer |
| 改善 | implementer / ui-implementer | reviewer, evaluator |
| リリース準備 | docs-writer | reviewer, security-auditor |

## 使い分けの原則

### Sol highを使う場面

- 設計の分岐点で、後戻りコストが大きい
- 複数サービス、複数文書、複数条件をまたぐ推論が必要
- セキュリティや権限境界の判断
- 実装担当とは独立したレビュー
- Terra/Lunaで一度失敗し、原因仮説を変える必要がある

### Terraを使う場面

- 仕様が固まった実装
- テスト追加、リファクタ、バグ修正
- テストケース設計など、判断は必要だが探索範囲が限定される作業
- 親エージェントの計画、委譲、統合
- UIの視覚確認と通常の画面実装

### Lunaを使う場面

- ファイル探索、参照検索、抽出、分類、要約
- 文書の棚卸し、定型的な評価集計、文書作成
- 成功条件が明確で、失敗しても再実行コストが低い作業

## 推論量の調整

- `low`: 探索、抽出、定型作業
- `medium`: 通常実装、情報源確認、評価集計
- `high`: 設計、レビュー、セキュリティ、テスト妥当性
- `xhigh` 以上: 通常は使わない。難しい障害や設計で、時間とコストを許容できる場合だけ親が明示する

モデルを上げる前に、入力を絞る、成果物形式を固定する、決定的テストを用意する方が効くことが多い。Astraは通常割り当てに入れず、Sol highでも判断できない設計・レビュー・セキュリティ案件だけ、理由を記録して使う。

## 権限について

カスタムエージェント定義は、主に指示とモデル選択を固定するためのものです。サンドボックスと承認ポリシーは親セッション側で決まります。

そのため、`explorer` や `reviewer` に「編集しない」と書いても、それだけで書き込み権限が消えるわけではありません。強制したい場合は、次のどちらかにします。

1. 親セッション自体を読み取り専用サンドボックスで起動する
2. ロールごとに別プロセスのCodex実行として分け、プロファイルで権限を分ける

別プロセス方式では、ロールごとに `codex -m <model>` とサンドボックス設定を分けて実行し、成果物をファイルで受け渡します。並列編集の衝突を避けやすく、モデルと権限を同時に固定できます。

## 運用ルール

- 同じファイルを複数エージェントが同時に編集しない
- 実装担当とレビュー担当を分ける
- ゲート判定は決定的手段を優先し、LLMレビューだけで合格にしない
- モデルが利用できない場合は、同じティア以下へ下げるか、ユーザーへ確認する
- エスカレーション表にない高額モデルへ勝手に切り替えない
- 同じ作業で2回失敗したら、モデルを上げる前に原因仮説と入力範囲を見直す
- 実行記録には、ロール、モデル、推論量、入力成果物、出力成果物、ゲート結果を残す

## 初回確認

ローカルで最初に次を確認してください。

1. Codexのバージョン
2. `/model` で表示される利用可能モデル
3. プロジェクトが信頼済みで `.codex/` 設定が読み込まれること
4. `explorer` のような軽量ロールでサブエージェントが起動すること
5. `gpt-6.2-sol`、`gpt-6.1-terra`、`gpt-6-luna` が利用できること
