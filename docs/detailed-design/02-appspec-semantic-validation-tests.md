# 詳細設計 02: AppSpec 意味検証テストケース表

作成日: 2026-12-16
対象: `packages/appspec` の意味検証（`app-spec-schema.md` §5 の14項目）
前提: `app-spec-schema.md`、`detailed-design/01-platform-foundation.md` §5.3、§6.2。サンプルアプリのため認証・認可は実装しない
位置づけ: 実装段階0の入力。テストはこの表から機械的に起こす。

## 1. 範囲とインターフェース

### 1.1 範囲

- 対象: JSON Schema を**通過した**AppSpec に対する意味検証（§5 の1〜14）。ただし規則14のシークレット風キー名検査はスキーマ検証の前段で走る
- 対象外: JSON Schema 自体の検証（別のスキーマテストで行う）、差分の危険度分類（`app-spec-schema.md` §6。別表で扱う）、マニフェスト変換
- 意味検証はスキーマ検証の**後**に走る。スキーマ違反の入力は意味検証に渡さない。§17 の横断ケースで順序を確認する

### 1.2 関数シグネチャ（案）

```ts
validateSemantics(spec: AppSpec, ctx: SemanticContext): SemanticResult

type SemanticContext = {
  previous: AppSpec | null;                 // 前版。新規作成は null
  componentCatalog: ReadonlySet<string>;    // 標準部品カタログのID
  policy: { allowConnectionRef: boolean };  // MVP は false
};

type SemanticResult = {
  errors: SemanticIssue[];                  // 1件でもあればビルド不可
  warnings: SemanticIssue[];                // ビルド可。チャットで提示する
  derived: { confirmationUiActions: string[] };  // 確認UIが必要なアクション名
};

type SemanticIssue = { rule: number; code: string; path: string };  // path は JSON Pointer
```

設計方針:

- **全違反を集めて返す。** 最初の1件で止めない。チャットで1回の往復で直せるようにするため
- **純粋関数。** 入力を変更せず、同じ入力から同じ結果（順序含む）を返す。結果は `(path, rule, code)` の昇順
- `path` は違反箇所の JSON Pointer。重複は**2件目以降**の位置を指す

### 1.3 期待値の書き方

| 表記 | 意味 |
|---|---|
| `OK` | `errors` が空 |
| `E:CODE@/path` | その `code` と `path` のエラーがちょうど1件ある（他のエラーは出ない） |
| 変更列の `set` / `del` / `add` | 基準フィクスチャへのJSON Patch相当の変更 |
| `W:CODE@/path` | その `code` と `path` の警告がちょうど1件ある |

## 2. 基準フィクスチャ F0

`app-spec-schema.md` §3 の株価ダッシュボードの例をそのまま使う。`ctx` の基準値:

```text
previous        = F0 の前版（specVersion = 2、その他はF0と同じ）
componentCatalog = { index-cards, watchlist-table, price-chart }
policy          = { allowConnectionRef: false }
```

F0 の性質（テストの前提）:
- アクション4件: `getState`（user/read）、`addWatchlist`（user/write）、`removeWatchlist`（user/destructive/確認always）、`refreshPrices`（scheduled/system/external/確認always）
- `components[]` は `price-chart` のみ宣言。`index-cards`、`watchlist-table` はカタログからの暗黙利用（意味検証4で許容される）
- 認証・認可に関するフィールドなし
- セキュリティ基準2件、`externalFetch` 1件、`openQuestions: []`

各ケースは **F0 に対する最小の変更**とし、1ケース1違反を原則とする。

## 3. ケース: 基準

| ID | 目的 | 入力 | 期待 |
|---|---|---|---|
| S00-01 | F0 が合格する | F0 | OK、`warnings` 空 |
| S00-02 | F0 で `derived.confirmationUiActions` が正しい | F0 | `["removeWatchlist"]` |
| S00-03 | 純粋性 | F0 を2回実行 | 結果が深い等価。入力オブジェクトに差分なし |

## 4. ケース: 規則1 `appId` 不変

| ID | 変更 | ctx | 期待 |
|---|---|---|---|
| S01-01 | なし | previous = F0 の前版 | OK |
| S01-02 | set `/appId` = "stock-board" | previous = F0 の前版 | E:APPID_CHANGED@/appId |
| S01-03 | set `/appId` = "stock-board" | previous = null | OK（新規作成は検査しない） |
| S01-04 | set `/appId` = "Stock-Dashboard" | previous = F0 の前版 | スキーマ層で拒否。意味検証には到達しない（§17 S90-04） |

## 5. ケース: 規則2 `specVersion`

| ID | 変更 | ctx | 期待 |
|---|---|---|---|
| S02-01 | set `/specVersion` = 4 | previous.specVersion = 3 | OK |
| S02-02 | set `/specVersion` = 3 | previous.specVersion = 3 | E:SPEC_VERSION_MISMATCH@/specVersion |
| S02-03 | set `/specVersion` = 2 | previous.specVersion = 3 | E:SPEC_VERSION_MISMATCH@/specVersion |
| S02-04 | set `/specVersion` = 6 | previous.specVersion = 3 | E:SPEC_VERSION_MISMATCH@/specVersion |
| S02-05 | F0（specVersion = 3） | previous = null | E:SPEC_VERSION_MISMATCH@/specVersion（新規は1） |

## 6. ケース: 規則3 一意性

| ID | 変更 | 期待 |
|---|---|---|
| S03-01 | add `/screens/1` = `/screens/0` の複製 | E:DUPLICATE_ID@/screens/1/id |
| S03-02 | add `/actions/4` = `/actions/0` の複製 | E:DUPLICATE_ACTION_NAME@/actions/4/name |
| S03-03 | add `/data/entities/2` = `/data/entities/0` の複製 | E:DUPLICATE_ENTITY_NAME@/data/entities/2/name |
| S03-04 | set `/acceptanceCriteria/1/id` = `/acceptanceCriteria/0/id` | E:DUPLICATE_CRITERIA_ID@/acceptanceCriteria/1/id |
| S03-05 | `actions[0].name` を3件に重複させる | 2件目と3件目の両方を報告（計2件） |
| S03-06 | 名前が大文字小文字だけ違う（`getState` と `getstate`） | OK。別名として扱う。ただしスキーマの pattern により `getstate` は有効な名前 |
| S03-07 | 同一エンティティ内でフィールド名が重複 | E:DUPLICATE_FIELD_NAME@/data/entities/0/fields/1/name |
| S03-08 | 異なる種別で同じID（screen `home` と criteria `home`） | OK。一意性は種別内 |

## 7. ケース: 規則4 参照整合

| ID | 変更 | 期待 |
|---|---|---|
| S04-01 | add `/screens/0/actions/3` = "noSuchAction" | E:ACTION_REF_UNKNOWN@/screens/0/actions/3 |
| S04-02 | set `/screens/0/components/0` = "unknown-widget" | E:COMPONENT_REF_UNKNOWN@/screens/0/components/0 |
| S04-03 | add `/components/1` = `{id: "index-cards", versionRange: "^1.0.0"}`（カタログ内） | OK |
| S04-04 | add `/components/1` = `{id: "unknown-widget", versionRange: "^1.0.0"}` | E:COMPONENT_NOT_IN_CATALOG@/components/1/id |
| S04-05 | set `/screens/0/components` = [] | OK |
| S04-06 | `refreshPrices` をどの画面にも載せない（F0 の状態） | OK。定期実行は画面に載せない |
| S04-07 | user トリガーのアクションをどの画面にも載せない | OK、W:ACTION_NOT_ON_SCREEN@/actions/0/name |
| S04-08 | 画面が定期実行アクション（`refreshPrices`）を呼ぶ | E:ACTION_NOT_CALLABLE_FROM_SCREEN@/screens/0/actions/3 |
| S04-09 | 参照が複数不正 | 不正箇所ごとに1件、計N件 |

## 8. ケース: 規則5 トリガー境界

認証・認可を持たないため、公開範囲とアクセス権のケースは置かない。`audience` やアクションの `access` を書いた場合は、未知フィールドとしてスキーマ層で拒否する（§17）。

| ID | 変更 | 期待 |
|---|---|---|
| S05-01 | F0 | OK |
| S05-02 | 画面が `scheduled` アクションを呼ぶ | E:ACTION_NOT_CALLABLE_FROM_SCREEN@/screens/0/actions/3 |
| S05-03 | 画面が `system` アクションを呼ぶ | E:ACTION_NOT_CALLABLE_FROM_SCREEN@/screens/0/actions/3 |
| S05-04 | `user` アクションをどの画面にも載せない | OK、W:ACTION_NOT_ON_SCREEN@/actions/0/name |
| S05-05 | ルートに `audience` を追加 | スキーマエラー |
| S05-06 | アクションに `access` を追加 | スキーマエラー |

## 9. ケース: 規則6 確認UIと実行時確認

スキーマが `external` / `destructive` に `confirmation: always` を強制するため、確認なしの違反はスキーマ層で落ちる。意味検証は**確認UIの対象一覧を導出**し、トリガー別の扱いを固定する。

| ID | 変更 | 期待 |
|---|---|---|
| S06-01 | F0 | `confirmationUiActions` = ["removeWatchlist"]（`refreshPrices` を含めない） |
| S06-02 | `addWatchlist.sideEffect` = "external"、confirmation = "always" | `confirmationUiActions` に `addWatchlist` を含む |
| S06-03 | `getState.sideEffect` = "none" | `confirmationUiActions` に含まない |
| S06-04 | `refreshPrices.sideEffect` = "destructive"、confirmation = "always" | OK。`confirmationUiActions` に含めない（定期実行は仕様承認で確認済み） |
| S06-05 | user トリガーで external、confirmation = "never" | スキーマ層で拒否（S90-05） |
| S06-06 | trigger = "system" で sideEffect = "destructive"、confirmation = "always" | OK。`confirmationUiActions` に含めない |
| S06-07 | 確認UI対象アクションが複数 | 配列は `actions` の定義順 |

## 10. ケース: 規則7 廃止

認証・認可を持たないため、公開アクション制限は置かない。破壊的・外部副作用アクションの確認は規則6で扱う。

| ID | 変更 | 期待 |
|---|---|---|
| S07-01 | `user` アクションが `destructive` で確認あり | OK、確認UI対象に含む |
| S07-02 | `user` アクションが `destructive` で確認なし | スキーマエラー |

## 11. ケース: 規則8 能力と宣言の整合

| ID | 変更 | 期待 |
|---|---|---|
| S08-01 | set `/capabilities/db` = false、entities そのまま（2件） | E:ENTITIES_REQUIRE_DB@/data/entities |
| S08-02 | set `/capabilities/db` = false、`/data/entities` = [] | OK |
| S08-03 | set `/capabilities/db` = true、`/data/entities` = [] | OK |
| S08-04 | set `/capabilities/inference/purposes` = ["要約"]（enabled = false） | E:INFERENCE_PURPOSES_MUST_BE_EMPTY@/capabilities/inference/purposes |
| S08-05 | set `/capabilities/inference/enabled` = true、purposes = [] | E:INFERENCE_PURPOSES_REQUIRED@/capabilities/inference/purposes |
| S08-06 | set `/capabilities/inference/enabled` = true、purposes = ["要約"] | OK |
| S08-07 | `db` = false かつ `inference.enabled` = true、purposes = [] | 2件（S08-01 相当と S08-05 相当）を同時に報告 |
| S08-08 | `blob` = true、entities はそのまま | OK（`blob` に付随する規則はない） |

## 12. ケース: 規則9 外部通信先

スキーマの pattern は `^[a-z0-9.-]+$` のため、パス、ワイルドカード（`*`）、大文字、IPv6、ポートは**スキーマ層**で落ちる。意味検証が扱うのは、pattern を通るが危険な値。

| ID | `externalFetch[0].domain` | ctx | 期待 |
|---|---|---|---|
| S09-01 | "query1.finance.yahoo.com" | - | OK |
| S09-02 | "xn--eckwd4c7c.example.jp"（punycode） | - | OK |
| S09-03 | "192.168.0.1" | - | E:DOMAIN_IP_LITERAL@/capabilities/externalFetch/0/domain |
| S09-04 | "169.254.169.254" | - | 同上（メタデータエンドポイント） |
| S09-05 | "127.0.0.1" | - | 同上 |
| S09-06 | "2130706433"（10進整数表記のIP） | - | 同上 |
| S09-07 | "0x7f.1"（16進混在） | - | 同上 |
| S09-08 | "localhost" | - | E:DOMAIN_LOCAL_NAME@... |
| S09-09 | "printer.local"、"db.internal" | - | E:DOMAIN_LOCAL_NAME@... |
| S09-10 | "example"（ラベル1つ） | - | E:DOMAIN_INVALID@... |
| S09-11 | ".example.com" | - | E:DOMAIN_INVALID@... |
| S09-12 | "example.com."（末尾ドット） | - | E:DOMAIN_INVALID@... |
| S09-13 | "a..example.com" | - | E:DOMAIN_INVALID@... |
| S09-14 | "-a.example.com"、"a-.example.com" | - | E:DOMAIN_INVALID@...（各1件） |
| S09-15 | ラベル64文字 | - | E:DOMAIN_INVALID@... |
| S09-16 | 全体254文字 | - | E:DOMAIN_INVALID@... |
| S09-17 | 同じドメインを2件宣言 | - | E:DOMAIN_DUPLICATE@/capabilities/externalFetch/1/domain |
| S09-18 | `connectionRef` = "yahoo-key" | allowConnectionRef = false | E:CONNECTION_REF_DISABLED@.../connectionRef |
| S09-19 | `connectionRef` = "yahoo-key" | allowConnectionRef = true | 【将来】参照解決を実装するまでは対象外。MVPでは S09-18 のみ |
| S09-22 | `externalFetch` = []（`refreshPrices` は external のまま） | - | OK。外部副作用の手段はツール経由もありうるため、意味検証では対応を要求しない |

## 13. ケース: 規則10 受け入れ基準

| ID | 変更 | 期待 |
|---|---|---|
| S10-01 | F0 | OK |
| S10-02 | `/acceptanceCriteria` を `kind: security` なしの1件にする | E:SECURITY_CRITERIA_REQUIRED@/acceptanceCriteria |
| S10-03 | `kind: security` を1件だけ残す（`externalFetch` = []） | OK |
| S10-04 | `kind: security` を1件だけ残す（`externalFetch` 1件あり） | E:SECURITY_CRITERIA_REQUIRED@/acceptanceCriteria（2件以上必要） |
| S10-05 | `kind: security` が2件あるが内容が無関係 | OK。内容の妥当性はB2-06で見る |
| S10-06 | `/acceptanceCriteria` = []（最低1件） | スキーマ層で拒否（S90-06） |

## 14. ケース: 規則11 未決事項

| ID | 変更 | 期待 |
|---|---|---|
| S11-01 | `openQuestions` = [] | OK |
| S11-02 | `openQuestions` = [{question: "通貨は?", blocking: false}] | OK |
| S11-03 | `openQuestions` = [{question: "通貨は?", blocking: true}] | E:BLOCKING_OPEN_QUESTION@/openQuestions/0 |
| S11-04 | blocking が3件中2件 | 該当2件のみ報告 |
| S11-05 | `openQuestions` を省略 | OK（スキーマ上は任意） |
| S11-06 | blocking を false に降格する | OK。降格理由は監査ログに残し、AppSpecには書かない |

## 15. ケース: 規則12 機微データ

| ID | 変更 | 期待 |
|---|---|---|
| S12-01 | F0（sensitive なし） | OK |
| S12-02 | `watchlist.fields[0].sensitivity` = "sensitive"、retentionDays = null | E:SENSITIVE_RETENTION_REQUIRED@/data/entities/0/retentionDays |
| S12-03 | 同上、retentionDays = 30 | OK |
| S12-04 | `sensitivity` = "personal"、retentionDays = null | OK |
| S12-05 | sensitive が2フィールド、retentionDays = null | 1件（エンティティ単位で報告。フィールド数分は出さない） |
| S12-06 | 2エンティティが sensitive を含み、両方 null | 2件（エンティティごと） |
| S12-07 | sensitive あり、retentionDays = 30、`kind: data` の基準なし | E:DATA_CRITERIA_REQUIRED@/acceptanceCriteria |

## 16. ケース: 規則13 破壊的変更

`previous` と差分を取る。`previous` が null なら検査しない。

| ID | previous → 現行の変更 | 期待 |
|---|---|---|
| S13-01 | previous = null、任意 | OK |
| S13-02 | 変更なし | OK |
| S13-03 | エンティティ `priceSnapshot` を削除 | E:BREAKING_ENTITY_REMOVED@/data/entities（旧パスを `previous` 側で参照） |
| S13-04 | フィールド `watchlist.name` を削除 | E:BREAKING_FIELD_REMOVED@/data/entities/0/fields |
| S13-05 | `watchlist.code` の型を string → number | E:BREAKING_FIELD_TYPE_CHANGED@/data/entities/0/fields/0/type |
| S13-06 | `watchlist.name` の `required` を false → true | E:BREAKING_FIELD_REQUIRED@/data/entities/0/fields/1/required |
| S13-07 | `watchlist.name` の `required` を true → false | OK |
| S13-08 | 任意フィールド（required = false）を追加 | OK |
| S13-09 | 必須フィールド（required = true）を既存エンティティへ追加 | E:BREAKING_REQUIRED_FIELD_ADDED@/data/entities/0/fields |
| S13-10 | エンティティ `priceSnapshot` を `priceHistory` へ改名（削除 + 追加） | E:BREAKING_ENTITY_REMOVED（改名は削除として扱う） |
| S13-11 | 新エンティティを追加 | OK |
| S13-12 | `unique` を false → true | E:BREAKING_UNIQUE_ADDED@/data/entities/0/fields/1/unique |
| S13-13 | `retentionDays` を 730 → 30（短縮） | E:BREAKING_RETENTION_SHORTENED@/data/entities/1/retentionDays |
| S13-14 | `retentionDays` を null → 365 | E:BREAKING_RETENTION_SHORTENED@/data/entities/0/retentionDays |
| S13-15 | 削除・型変更・required化が複数 | 項目ごとに1件ずつ |
| S13-16 | 破壊的変更あり | エラーに加え、差分モジュールがマイグレーション計画必須として分類する |

## 17. 横断ケース

| ID | 目的 | 入力 | 期待 |
|---|---|---|---|
| S90-01 | 複数規則の同時違反 | 規則3、5、8、11 を1つずつ違反 | 4件。`(path, rule, code)` の昇順 |
| S90-02 | 全違反を集める | 同一規則で10件違反 | 10件すべて報告 |
| S90-03 | 順序の安定性 | S90-01 の入力で配列の定義順を並べ替える | 結果の順序は入力の並びに依存せず、`path` で決まる |
| S90-04 | スキーマ違反は意味検証に渡さない | `appId` = "Stock-Dashboard" | パイプラインがスキーマエラーを返し、意味検証は実行されない |
| S90-05 | 同上（確認なしの破壊的操作） | user + destructive + confirmation = "never" | スキーマエラー |
| S90-06 | 同上（受け入れ基準なし） | `acceptanceCriteria` = [] | スキーマエラー |
| S90-07 | 未知フィールドの拒否 | ルートに `foo` を追加 | スキーマエラー |
| S90-08 | シークレット風のキー名 | `limits.apiKey`、`libraries[0].token` を追加 | 規則14のキー名検査で2件報告し、スキーマ検証へ進まない |
| S90-09 | 規模 | screens 50件、actions 100件、entities 100件（上限値） | 1秒以内に完了し、結果が決定的 |
| S90-10 | 不変性 | 入力を `Object.freeze`（深い） | 例外なし |
| S90-11 | 日本語の文字列 | title、purpose、questions に日本語・絵文字 | 影響なし |

## 18. 要判断の決定

| # | 内容 | 決定 |
|---|---|---|
| G1 | `visibility: organization` | 認証・認可を持たないため、`audience` 自体を廃止する |
| G2 | `specVersion` の採番 | レジストリが採番し、新規は1、更新は前版+1と等しいことを要求する |
| G3 | `public` のときの `sharedWith` | 認証・認可を持たないため廃止する |
| G4 | `approvals` の責務 | 差分モジュールに寄せる。意味検証は `errors`、`warnings`、`derived` を返す |
| G5 | `trigger: system` の確認UI | `scheduled` と同じく仕様承認で確認済みとし、確認UIの対象にしない |
| G6 | フィールド名とドメインの重複 | 規則3に追加して禁止する |
| G7 | `components[]` のカタログ存在確認 | 規則4に追加する |
| G8 | 画面とアクションの不整合 | 画面が `scheduled` / `system` を呼ぶ場合はエラー、どの画面からも呼ばれない `user` アクションは警告とする。`SemanticResult` に `warnings` を追加する |
| G9 | ローカル名の外部通信先 | 規則9で拒否し、実行時のSSRF対策と二重に効かせる |
| G10 | 外部副作用と通信宣言の対応 | 意味検証では要求しない。ゲートB2/B4の動作プローブで担保する |
| G11 | セキュリティ基準の機械判定 | `kind: security` の件数で判定する。`externalFetch` が空でない場合は2件以上 |
| G12 | blocking降格の理由 | AppSpecには書かず、監査ログに残す |
| G13 | sensitiveデータの基準 | `kind: data` の基準を1件以上要求する |
| G14 | 破壊的変更の範囲 | 必須フィールド追加、`unique` 化、保持期間短縮も含める。保持期間の延長は非破壊 |
| G15 | シークレット風キー名 | 規則14として独立させ、スキーマ検証の前段で走査する |

## 19. 実装メモ

- テストは**表駆動**にする。1行を `{ id, patch, ctx, expect }` のデータとし、基準フィクスチャ F0 に JSON Patch を当てて実行する。ID はテスト名にそのまま使う
- F0 は YAML ファイルとして `packages/appspec/test/fixtures/f0.yaml` に置き、`app-spec-schema.md` §3 の例と一致していることを別テストで確認する。ドキュメントの例とフィクスチャが乖離するのを防ぐ
- 承認が必要な差分の分類は差分モジュールのテストで扱い、意味検証のテストには含めない
- 次に作るもの: `packages/appspec` のスキーマ検証、規則14の前段走査、意味検証、差分危険度分類、マニフェスト変換
