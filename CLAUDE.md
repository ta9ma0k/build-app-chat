# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリの性質

チャットベースのソフトウェアファクトリー（利用者がチャットで要望を伝え、仕様化 → Reactアプリ生成 → 検証 → プレビュー → 承認 → ランタイムへリリース）の**設計文書のみ**のリポジトリ。ソースコード、ビルド、テスト、lintは存在しない。作業は `docs/` のMarkdown編集が中心で、文書は日本語で書く。

## 文書構成と依存関係

`docs/chat-factory-design.md` が全体設計（親文書）。基本仕様3文書と詳細設計2文書がその詳細を定め、相互に参照し合う。対象はサンプルアプリであり、認証・認可は実装しない。単一のローカル利用者を前提に、信頼できるローカル環境または閉じたネットワーク内でのみ動かす。

| 文書 | 内容 |
|---|---|
| `chat-factory-design.md` | 製品像、設計原則、コンポーネント、利用フロー、MVP範囲、決定事項 |
| `app-spec-schema.md` | AppSpec（アプリ仕様）のJSON Schema（Draft 2020-12）、意味検証、差分の危険度、マニフェスト変換 |
| `runtime-sdk-spec.md` | 生成アプリの構成、`app.json` マニフェスト、サーバーアクション契約、`ctx.*` 能力、リリース/ロールバック、分離 |
| `builder-gates-spec.md` | BuildRequest/BuildResult、サンドボックス、検証ゲート B0〜B8、プレビューと承認、証跡 |
| `detailed-design/01-platform-foundation.md` | 仮決定、サービス分割、状態機械、レジストリのデータモデル、実装順序 |
| `detailed-design/02-appspec-semantic-validation-tests.md` | AppSpec意味検証のテストケース表と要判断の決定 |

## 全体を貫くアーキテクチャ上の不変条件

複数文書にまたがるため、1つを変更したら他文書との整合を確認すること。

- **正本は会話ではなくAppSpec。** 会話から直接コードを作らず、必ずAppSpecを経由する。
- **ランタイムはAppSpecを直接読まない。** 読むのはAppSpecとビルド結果から生成する `app.json` のみ。マニフェスト変換は能力を狭める方向にしか行えない。AppSpec・マニフェスト・実装の三点照合を検証ゲートで行う。
- **能力は既定で全て無効。** `ctx.db` / `ctx.blob` / `ctx.inference` / `ctx.tool` / `ctx.fetch` はAppSpecで明示宣言したものだけ使え、能力の拡大は承認必須。
- **AppSpecの規約:** 全オブジェクト `additionalProperties: false`、シークレット実値は禁止（`connectionRef` 参照のみ）、版は `schemaVersion` / `specVersion` / リリース版（レジストリ採番）の3種に分離、希望状態だけを書く（例外は `desiredState`）。
- **ビルダーは本番へ書けない。** サンドボックス内で作業し、出力は成果物と証跡のみ。リリース可否は決定的ゲートで決め、エージェントの自己評価は使わない。
- **リリースは版管理＋プレビュー＋承認＋ロールバック必須。** プレビューと本番は同一成果物を使う。承認は認可ではなく、単一利用者によるリリース確認である。
- **認証・認可は持たない。** `audience`、アクションの `access`、`viewer.role`、所有者・共有先は仕様に置かない。画面から呼べるのは `trigger: user` のアクションだけとし、`scheduled` / `system` はランタイムだけが呼ぶ。

## 編集時の注意

- 各文書の冒頭にある `作成日` / `前提` / `関連` の見出し形式と、章番号付きの構成（`## 1. …`、`### 1.1 …`）に合わせる。
- 章番号を変えると他文書からの参照が壊れうるので、追加は末尾か小節で行う。
- 決定事項は各文書末尾に集約されている。変更する場合は関連文書との整合を確認する。
- AppSpecのスキーマ（`app-spec-schema.md` §4）を変えた場合は、§3の例、§5の意味検証、§7のマニフェスト変換、`runtime-sdk-spec.md` §3、`builder-gates-spec.md` のB0ゲートへの影響を確認する。
- 既存RAGアプリは基盤の前提にしない（将来ファクトリーで作るアプリの一例、または接続先として扱う）。
