# 詳細設計 01: 基盤とレジストリ

作成日: 2026-12-16
前提: `chat-factory-design.md`、`runtime-sdk-spec.md`、`app-spec-schema.md`、`builder-gates-spec.md`
位置づけ: 基本設計の未決事項に**仮決定**を置き、サービス分割、レジストリのデータモデル、状態遷移、実装順序を定める。仮決定は §2 で一覧にし、覆す場合の影響範囲も書く。

## 1. 基本設計の読み合わせで見つけた不整合

詳細設計に入る前に、次を直す必要がある。

| # | 箇所 | 内容 | 扱い |
|---|---|---|---|
| 1 | `chat-factory-design.md` §3.3 の例 | `capabilities.inference: false` と `tools: [finance, web-search]` は旧形式。スキーマ（`app-spec-schema.md`）は `inference.enabled`、`purposes`、`maxTier` を持つ | 設計書の例をスキーマ§3の例に差し替える |
| 2 | 状態名 | `builder-gates-spec.md` §2.3 のジョブ状態とリリース状態（`approved` / `released` / `rolled_back`）が同じ遷移図に混在 | §4 でジョブ（Build）とリリース（Release）の2つの状態機械に分ける |
| 3 | `access` と `audience` | アクションの `access: owner/shared/public/system` と `viewer.role` はあるが、`audience.visibility` との対応表がない | §5.3 で対応表を定義する |
| 4 | ゲートB8 | MVP範囲は B0〜B7 だが、`runtime-sdk-spec.md` §13 は監視・コスト上限を MVP に含む | B8-01（監視）とB6-05（コスト上限）の実行時側はランタイムMVPに含め、B8の再判定ジョブだけを後回しにする |
| 5 | `ctx.db` | SDKは生SQLを受ける（`query(sql)`）。B5の互換判定は「マイグレーション」を見るので、実行時SQLのDDLを禁止する規則が必要 | §6.2 で `ctx.db` はDML専用とし、DDLはマイグレーション経路のみとする |

## 2. 仮決定

基本設計の未決事項を、MVPを動かすための仮の決定として置く。

| 未決事項 | 仮決定 | 理由 | 覆した場合の影響 |
|---|---|---|---|
| 利用者の範囲 | MVPは**組織内の少人数**。公開（`public`）は仕様上は持つがMVPでは承認UIごと無効 | 認証と課金を後回しにできる | 認証基盤、レート制限、乱用対策が前倒し |
| ランタイム基盤 | **コンテナ基盤（単一クラウド）**。アクション実行は隔離ワーカー | 既存クラウドへ寄せつつ、アプリ単位の資源制限ができる | FaaSなら、アクションのコールドスタートとSQLite方式が合わない |
| アプリDB | **アプリ毎SQLiteファイル**。永続ボリュームに置き、Blobへ継続バックアップ | B5-02（既存DB複製で検証）がファイルコピーで済む。分離が強い。SDKの `query(sql)` と整合 | 共有Postgres方式なら、スキーマ分離、複製検証の仕組み、接続数管理が必要 |
| レジストリDB | **Postgres** | 版、承認、監査の整合性にトランザクションが要る | - |
| ジョブキュー | **Postgresベースのキュー**（SKIP LOCKED）。MVPで別ブローカーを入れない | 運用部品を増やさない | 並列ビルドが増えたらキューを外出し |
| サンドボックス | **ジョブ毎の使い捨てコンテナ + gVisor相当のユーザ空間カーネル**。ネットワークは既定遮断、パッケージミラーのみ許可 | ビルダーが生成コードを実行するため、通常コンテナ単独では弱い | VM方式にすると起動が遅く、コストが上がる |
| 推論 | **プロバイダ1社、モデル階層 `small/standard/large` の論理名で抽象化** | `modelTier` をSDKに出している | 複数プロバイダは `ModelRouter` の差し替えで済む |
| 外部API認証情報 | **MVPは持ち込み不可**。`connectionRef` はスキーマに残すが、受理しない | 基本設計の後回し項目と一致 | ボールト連携と仲介プロキシが必要 |
| 既存RAGアプリ | **切り離す**。将来はファクトリーで作るアプリの一例 | 基盤の前提にしない方針 | - |
| プレビュー用データ | **モック（シード）を標準**。`revise` では本番DBの複製を使えるが、機微度 `sensitive` の列は除外して複製 | B7-02を満たしやすい | 匿名化を標準にすると、変換ルールの管理が必要 |
| 自動修正の上限 | `repairRounds: 3`、同一ゲート項目の連続失敗2回で停止、ビルドコスト上限 500（BuildRequest例の値） | 基本設計の例を初期値にする | 運用指標（§9）で調整 |

## 3. サービス分割

```text
[chat-ui]  ──HTTP/SSE──▶  [api-gateway]  ──▶ [orchestrator]  ──▶ [registry-service]
                              │                    │                    │
                              │                    ├──▶ [build-queue] ──▶ [builder-worker]──▶ [sandbox]
                              │                    │                          │
                              │                    │                          ▼
                              │                    │                    [gate-runner]
                              ▼                    ▼
                         [runtime-edge] ◀──────  [release-controller]
                              │
                              ▼
                    [action-executor]  ──▶  per-app SQLite / Blob / [model-router] / [tool-broker] / [egress-proxy]
```

| サービス | 責務 | 状態を持つか | 主な依存 |
|---|---|---|---|
| `chat-ui` | チャット、プレビュー、承認UI | なし（正本はレジストリ） | api-gateway |
| `api-gateway` | 認証、レート制限、ルーティング。SSEでジョブ進捗を配信 | なし | registry、orchestrator |
| `orchestrator` | 会話からAppSpec案を作る、質問、ジョブ進行管理、結果報告。**本番へ書かない** | 会話状態のみ。ジョブ状態は持たない | model-router、registry |
| `registry-service` | アプリ、版、仕様、ビルド、リリース、承認、監査の**唯一の書き込み口** | Postgres | - |
| `builder-worker` | BuildRequestを受け、サンドボックスで生成からビルドまで行う | ジョブ中のみ | sandbox、model-router |
| `gate-runner` | ゲートB0〜B7を決定的に実行し、結果と証跡を返す。ビルダーとは別プロセス | なし | sandbox、registry |
| `release-controller` | マイグレーション適用、現行版切替、定期実行の付け替え、ロールバック | なし（状態はレジストリ） | registry、runtime |
| `runtime-edge` | 静的配信、アプリルーティング、認証・認可 | なし | registry（現行版の参照） |
| `action-executor` | アクション実行、ctx構築、制限適用、計測 | アプリDBファイル | model-router、tool-broker、egress-proxy |
| `model-router` | 推論の仲介、コスト計測。オーケストレータ、ビルダー、アプリの全推論が通る | 使用量台帳 | 推論プロバイダ |
| `tool-broker` | 許可ツールの呼び出し、入出力検証 | なし | 外部ツール |
| `egress-proxy` | `ctx.fetch` の許可リスト、リダイレクト検証、プライベートIP遮断 | なし | - |
| `scheduler` | cron宣言からアクション呼び出しを発火。システム主体 | レジストリのスケジュール表 | action-executor |

設計上の要点:

- **`gate-runner` をビルダーから分離する。** 生成側が自分の合否を判定しないという原則を、プロセス境界で守る。ゲートの実装とテストフィクスチャはビルダーのサンドボックスに入れない。
- **`registry-service` だけがレジストリへ書く。** オーケストレータもビルダーも、状態遷移はAPI経由で依頼する。遷移の前提条件（ゲート通過、承認ハッシュ一致）はここで強制する。
- **`model-router` を共通経路にする。** ファクトリー自身の推論コストとアプリの推論コストを同じ台帳で扱い、アプリ単位の上限を一箇所で効かせる。

## 4. 状態機械

状態を2つに分ける。レジストリが正本で、遷移は `registry-service` だけが行う。

### 4.1 Build（ビルドジョブ）

```text
queued → preparing → generating → building → gating → succeeded
                                     ▲          │
                                     └─ repairing ◀┘      （上限まで）
任意の実行中状態 → failed | needs_input | cancelled
```

`succeeded` は「必須ゲートを全て通過し、プレビュー成果物ができた」状態。`builder-gates-spec.md` の `preview_ready` はこれに対応する（名称を `succeeded` に統一し、BuildResult の `status` も合わせる）。

### 4.2 Release（版ごとのリリース）

```text
candidate → previewing → approved → releasing → live → superseded
                │            │          │         └→ rolled_back
                └→ rejected  └→ expired └→ release_failed
```

| 遷移 | 前提条件（`registry-service` が検査） |
|---|---|
| `candidate` 作成 | Buildが `succeeded`、成果物ハッシュとマニフェストハッシュが登録済み |
| `previewing` → `approved` | 承認レコードの `artifact_hash` が現行候補のハッシュと一致。高危険度の差分は、項目ごとの個別承認が揃っている |
| `approved` → `releasing` | 承認から有効期限内（初期値24時間）。期限切れは `expired` |
| `releasing` → `live` | マイグレーション適用成功、現行版ポインタ切替、スケジュール付け替え完了を1つの手順として実行 |
| `releasing` → `release_failed` | マイグレーション失敗。前版を維持し、DBは適用前のスナップショットへ戻す |
| `live` → `rolled_back` | B5-04で宣言した「ロールバック可否と条件」を満たす。不可の場合は、データ移行計画の承認を要求する |

承認の無効化: 承認後に成果物ハッシュが変わる、または仕様差分が増えたら承認を無効にして `previewing` へ戻す。

## 5. レジストリのデータモデル

Postgres。ID は ULID。全テーブルに `created_at`。

### 5.1 テーブル

```text
apps
  app_id (PK, appIdスラッグ) / owner_id / title / desired_state(active|suspended)
  / current_release_id (FK, null可) / created_at

app_specs                       AppSpecの版。追記のみ
  app_id + spec_version (PK) / schema_version / body (jsonb) / body_hash
  / created_by / approval_scope_diff (jsonb)   前版との差分と危険度分類

builds
  build_id (PK) / app_id / kind / spec_version / base_version / status
  / instruction / requested_by / limits (jsonb) / repair_rounds_used
  / cost_used / started_at / finished_at / failure_class

artifacts                       追記のみ。1ビルド1成果物
  artifact_id (PK) / build_id / version (semver, appごとに一意)
  / hash / manifest_hash / sbom_hash / storage_uri

gate_results
  build_id + gate_item_id (PK) / class(必須|警告|手動) / status(pass|fail|waived_warning)
  / evidence_uri / message / warning_deadline

releases
  release_id (PK) / app_id / artifact_id / status
  / previous_release_id / rollback_condition (jsonb)   B5-04の宣言

approvals                       追記のみ
  approval_id (PK) / release_id / artifact_hash / scope (jsonb: 承認した差分項目のパス)
  / approver_id / decided_at / expires_at / decision(approve|reject)

schedules
  schedule_id (PK) / app_id / release_id / action / cron / timezone / next_run_at / status

action_runs                     実行ログ（月次パーティション）
  run_id (PK) / app_id / version / action / principal / started_at / duration_ms
  / result_code / trace_id

usage_ledger                    コストと利用量の台帳。追記のみ
  entry_id (PK) / app_id / source(inference|tool|fetch|storage|build) / quantity / cost
  / run_id or build_id / occurred_at

audit_events                    追記のみ。更新・削除権限なし
  event_id (PK) / occurred_at / actor / actor_kind(user|orchestrator|builder|runtime|operator)
  / action / target_type / target_id / payload (jsonb) / prev_hash
```

### 5.2 不変条件

- `app_specs`、`artifacts`、`approvals`、`audit_events` は追記のみ。アプリケーションロールに UPDATE/DELETE を与えない。
- `audit_events.prev_hash` でハッシュ連鎖にし、改ざんを検知できるようにする（MVPは連鎖の記録まで、検証ジョブは後回し）。
- `apps.current_release_id` の更新は `release-controller` のロールだけに許す。
- `artifacts.version` は `registry-service` が採番する。AppSpecには書かない（`app-spec-schema.md` §1 の判断1）。
- シークレットと本番データは `evidence_uri` の先にも入れない。持ち出し検査（B4-01）の対象にする。

### 5.3 `access` と `audience` の対応

| `audience.visibility` | `viewer.role` が取りうる値 | `access` の許可範囲 |
|---|---|---|
| `private` | `owner`、`system` | `owner`、`system` |
| `shared` | `owner`、`shared`、`system` | 上記 + `shared` |
| `public` | 上記 + 匿名 | 上記 + `public`（`sideEffect` が `none` / `read` のみ。MVPでは未提供） |

`access` が `visibility` の範囲を超える組み合わせは、意味検証（B0-02）で拒否する。

## 6. 主要インターフェース

### 6.1 レジストリAPI（内部、MVP）

| メソッド | パス | 呼び出し元 | 概要 |
|---|---|---|---|
| POST | `/apps` | orchestrator | アプリ作成、`appId` 確定 |
| POST | `/apps/{id}/specs` | orchestrator | AppSpec版を登録。意味検証と差分危険度分類を実行 |
| POST | `/apps/{id}/builds` | orchestrator | BuildRequestを登録してキューへ |
| POST | `/builds/{id}/transition` | builder-worker | 状態遷移の依頼。許可されない遷移は409 |
| PUT | `/builds/{id}/gates/{item}` | gate-runner | ゲート結果の登録 |
| POST | `/builds/{id}/artifact` | builder-worker | 成果物の登録（ハッシュを検証） |
| POST | `/releases/{id}/approvals` | api-gateway（利用者操作） | 承認・却下。ハッシュを検証 |
| POST | `/releases/{id}/activate` | release-controller | `releasing` → `live` |
| POST | `/apps/{id}/rollback` | api-gateway | ロールバック。可否条件を検査 |
| GET | `/apps/{id}/current` | runtime-edge | 現行版のマニフェストと成果物URI |
| GET | `/builds/{id}/events` | api-gateway | SSEで進捗配信 |

認証: 内部サービス間は相互TLS + サービスアイデンティティ。利用者操作は `api-gateway` が付ける利用者コンテキストを検証する。

### 6.2 `ctx.db` のDDL禁止

`ctx.db.query/execute` は DML（SELECT/INSERT/UPDATE/DELETE）専用とする。`CREATE`、`ALTER`、`DROP`、`ATTACH`、`PRAGMA` は `action-executor` の SQL 検査で拒否する。スキーマ変更は `drizzle/` のマイグレーションだけが行い、`release-controller` が適用する。これにより、B5 の互換判定がマイグレーションの静的解析で完結する。

## 7. リポジトリ構成案（実装開始時）

```text
packages/
  appspec/          スキーマ、意味検証、差分危険度、マニフェスト変換（決定的）
  sdk/              defineAction、ctx型、クライアントSDK
  runtime/          runtime-edge、action-executor、scheduler
  registry/         registry-service、マイグレーション
  builder/          builder-worker、テンプレート、プロンプト
  gates/            gate-runner、B0〜B7 の各ゲート
  orchestrator/
  chat-ui/
  templates/react-app/   固定テンプレート
```

`appspec` を最初に作り、他は全てこれに依存させる。スキーマ変更の影響が一箇所に閉じる。

## 8. 実装順序

依存の少ない順。各段階の完了条件は「次の段階が使える」こと。

| 段階 | 作るもの | 完了条件 |
|---|---|---|
| 0 | `appspec`（スキーマ、意味検証13項目、危険度分類、マニフェスト変換） | `app-spec-schema.md` §3 の例が通り、不正例（未知フィールド、シークレット名、blocking未決）が全て落ちる |
| 1 | `sdk` + `templates/react-app` + `runtime` の最小（手書きアプリを `app.json` で配信、アクション実行、`ctx.db`） | 手作りの株価ダッシュボードが動く |
| 2 | `registry`（§5 のテーブル、状態遷移、承認ハッシュ検査） | 手作り成果物をレジストリ経由でリリース・ロールバックできる |
| 3 | `gates`（B0、B1、B4 の機械検査から着手。次に B2、B5、B3、B6、B7） | 手作りアプリでゲート結果が証跡付きで出る |
| 4 | `builder` + サンドボックス | AppSpecから、ゲートを通る成果物が自動生成できる |
| 5 | `orchestrator` + `chat-ui` | チャットから新規作成→プレビュー→承認→リリースまで通る |
| 6 | 修正（`revise`）、定期実行、コスト上限、監視 | 基本設計 §4.2、§4.3 の利用フローが通る |

先に「手作りアプリでランタイムとレジストリとゲートを通す」ことで、生成エージェントの品質問題と基盤の問題を切り分けられる。

## 9. 次に詳細化する対象

優先順:

1. `packages/appspec` の意味検証13項目のテストケース表（段階0の入力）
2. `action-executor` の実行モデル（ワーカー隔離、SQLite の持ち方、同時実行）
3. `gate-runner` のゲート別実装方針（各ゲートの入力、判定ロジック、証跡形式）
4. サンドボックスのネットワーク設計とパッケージミラー運用
5. `orchestrator` の会話→AppSpec 変換と質問方針

## 10. 未解決の問い

- 承認の有効期限を24時間としたが、利用者が離席する運用で短すぎないか
- `release_failed` 時のスナップショット復元は、SQLiteファイルのコピーで済む前提。アプリDBが大きい場合の上限をどう決めるか
- 組織内利用の認証方式（既存IdP連携かどうか）。`api-gateway` の設計に直結する
