# 詳細設計 02: AppSpec 意味検証テストケース表

作成日: 2026-12-16
対象: `packages/appspec` の意味検証（`app-spec-schema.md` §5 の13項目）
前提: `app-spec-schema.md`、`detailed-design/01-platform-foundation.md` §5.3、§6.2
位置づけ: 実装段階0の入力。テストはこの表から機械的に起こす。

## 1. 範囲とインターフェース

### 1.1 範囲

- 対象: JSON Schema を**通過した**AppSpec に対する意味検証（§5 の1〜13）と、`01` §5.3 の `access` と `audience` の整合
- 対象外: JSON Schema 自体の検証（別のスキーマテストで行う）、差分の危険度分類（`app-spec-schema.md` §6。別表で扱う）、マニフェスト変換
- 意味検証はスキーマ検証の**後**に走る。スキーマ違反の入力は意味検証に渡さない。§17 の横断ケースで順序を確認する

### 1.2 関数シグネチャ（案）

```ts
validateSemantics(spec: AppSpec, ctx: SemanticContext): SemanticResult

type SemanticContext = {
  previous: AppSpec | null;                 // 前版。新規作成は null
  componentCatalog: ReadonlySet<string>;    // 標準部品カタログのID
  connections: ReadonlyMap<string, { ownerId: string }>;  // connectionRef の解決用
  requesterId: string;
  policy: { allowPublic: boolean; allowConnectionRef: boolean };  // MVP は両方 false
};

type SemanticResult = {
  errors: SemanticIssue[];                  // 1件でもあればビルド不可
  approvals: ApprovalRequirement[];         // 明示承認が必要な項目（エラーではない）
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
| `A:path` | `approvals` にその項目が含まれる |
| 変更列の `set` / `del` / `add` | 基準フィクスチャへのJSON Patch相当の変更 |
| 【保留】 | §18 の要判断が決まるまで期待値を確定できない。実装時は `test.todo` にする |

## 2. 基準フィクスチャ F0

`app-spec-schema.md` §3 の株価ダッシュボードの例をそのまま使う。`ctx` の基準値:

```text
previous        = null
componentCatalog = { index-cards, watchlist-table, price-chart }
connections     = {}
requesterId     = "user:okada"
policy          = { allowPublic: false, allowConnectionRef: false }
```

F0 の性質（テストの前提）:
- アクション4件: `getState`（user/read）、`addWatchlist`（user/write）、`removeWatchlist`（user/destructive/確認always）、`refreshPrices`（scheduled/system/external/確認always）
- `components[]` は `price-chart` のみ宣言。`index-cards`、`watchlist-table` はカタログからの暗黙利用（意味検証4で許容される）
- `visibility: private`、`sharedWith` なし
- セキュリティ基準2件、`externalFetch` 1件、`openQuestions: []`

各ケースは **F0 に対する最小の変更**とし、1ケース1違反を原則とする。

## 3. ケース: 基準

| ID | 目的 | 入力 | 期待 |
|---|---|---|---|
| S00-01 | F0 が合格する | F0 | OK、`approvals` 空 |
| S00-02 | F0 で `derived.confirmationUiActions` が正しい | F0 | `["removeWatchlist"]` |
| S00-03 | 純粋性 | F0 を2回実行 | 結果が深い等価。入力オブジェクトに差分なし |

## 4. ケース: 規則1 `appId` 不変

| ID | 変更 | ctx | 期待 |
|---|---|---|---|
| S01-01 | なし | previous = F0 | OK |
| S01-02 | set `/appId` = "stock-board" | previous = F0 | E:APPID_CHANGED@/appId |
| S01-03 | set `/appId` = "stock-board" | previous = null | OK（新規作成は検査しない） |
| S01-04 | set `/appId` = "Stock-Dashboard" | previous = F0 | スキーマ層で拒否。意味検証には到達しない（§17 S90-04） |

## 5. ケース: 規則2 `specVersion`

| ID | 変更 | ctx | 期待 |
|---|---|---|---|
| S02-01 | set `/specVersion` = 4 | previous.specVersion = 3 | OK |
| S02-02 | set `/specVersion` = 3 | previous.specVersion = 3 | E:SPEC_VERSION_NOT_INCREASED@/specVersion |
| S02-03 | set `/specVersion` = 2 | previous.specVersion = 3 | E:SPEC_VERSION_NOT_INCREASED@/specVersion |
| S02-04 | set `/specVersion` = 6 | previous.specVersion = 3 | 【保留】G2。「前版より大きい」ならOK、「採番値と食い違えば拒否」なら E:SPEC_VERSION_MISMATCH |
| S02-05 | F0（specVersion = 3） | previous = null | 【保留】G2。新規で1以外を許すか |

## 6. ケース: 規則3 一意性

| ID | 変更 | 期待 |
|---|---|---|
| S03-01 | add `/screens/1` = `/screens/0` の複製 | E:DUPLICATE_ID@/screens/1/id |
| S03-02 | add `/actions/4` = `/actions/0` の複製 | E:DUPLICATE_ACTION_NAME@/actions/4/name |
| S03-03 | add `/data/entities/2` = `/data/entities/0` の複製 | E:DUPLICATE_ENTITY_NAME@/data/entities/2/name |
| S03-04 | set `/acceptanceCriteria/1/id` = `/acceptanceCriteria/0/id` | E:DUPLICATE_CRITERIA_ID@/acceptanceCriteria/1/id |
| S03-05 | `actions[0].name` を3件に重複させる | 2件目と3件目の両方を報告（計2件） |
| S03-06 | 名前が大文字小文字だけ違う（`getState` と `getstate`） | OK。別名として扱う。ただしスキーマの pattern により `getstate` は有効な名前 |
| S03-07 | 同一エンティティ内でフィールド名が重複 | 【保留】G6。E:DUPLICATE_FIELD_NAME@/data/entities/0/fields/1/name を提案 |
| S03-08 | 異なる種別で同じID（screen `home` と criteria `home`） | OK。一意性は種別内 |

## 7. ケース: 規則4 参照整合

| ID | 変更 | 期待 |
|---|---|---|
| S04-01 | add `/screens/0/actions/3` = "noSuchAction" | E:ACTION_REF_UNKNOWN@/screens/0/actions/3 |
| S04-02 | set `/screens/0/components/0` = "unknown-widget" | E:COMPONENT_REF_UNKNOWN@/screens/0/components/0 |
| S04-03 | add `/components/1` = `{id: "index-cards", versionRange: "^1.0.0"}`（カタログ内） | OK |
| S04-04 | add `/components/1` = `{id: "unknown-widget", versionRange: "^1.0.0"}` | 【保留】G7。E:COMPONENT_NOT_IN_CATALOG@/components/1/id を提案 |
| S04-05 | set `/screens/0/components` = [] | OK |
| S04-06 | `refreshPrices` をどの画面にも載せない（F0 の状態） | OK。定期実行は画面に載せない |
| S04-07 | user トリガーのアクションをどの画面にも載せない | OK（警告も出さない）。【保留】G8 で警告化を検討 |
| S04-08 | 画面が定期実行アクション（`refreshPrices`）を呼ぶ | 【保留】G8。画面から `system` アクセスのアクションを呼ぶのは意図不整合 |
| S04-09 | 参照が複数不正 | 不正箇所ごとに1件、計N件 |

## 8. ケース: 規則5 公開範囲と共有先、`access` との整合

| ID | 変更 | ctx | 期待 |
|---|---|---|---|
| S05-01 | F0（private、sharedWith なし） | - | OK |
| S05-02 | add `/audience/sharedWith` = [] | - | OK |
| S05-03 | add `/audience/sharedWith` = ["user:a"] | - | E:SHARED_WITH_MUST_BE_EMPTY@/audience/sharedWith |
| S05-04 | set `/audience/visibility` = "shared"、sharedWith なし | - | E:SHARED_WITH_REQUIRED@/audience |
| S05-05 | set `/audience/visibility` = "shared"、sharedWith = [] | - | E:SHARED_WITH_REQUIRED@/audience/sharedWith |
| S05-06 | set `/audience/visibility` = "shared"、sharedWith = ["user:a"] | - | OK、A:/audience/visibility |
| S05-07 | set `/audience/visibility` = "public" | allowPublic = true | OK、A:/audience/visibility |
| S05-08 | set `/audience/visibility` = "public" | allowPublic = false（MVP） | E:PUBLIC_DISABLED@/audience/visibility |
| S05-09 | set `/audience/visibility` = "public"、sharedWith = ["user:a"] | allowPublic = true | 【保留】G3。sharedWith を禁止するか |
| S05-10 | set `/audience/visibility` = "organization" | - | 【保留】G1。スキーマにあるが意味検証に規則がない |
| S05-11 | previous も visibility = "shared"（拡大でない） | - | OK、`approvals` に含めない（承認は拡大時のみ。分類は差分側の責務） |
| S05-12 | `addWatchlist.access` = "shared"、visibility = private | - | E:ACCESS_EXCEEDS_VISIBILITY@/actions/1/access |
| S05-13 | `addWatchlist.access` = "shared"、visibility = shared（sharedWith あり） | - | OK |
| S05-14 | `getState.access` = "public"、visibility = private | - | E:ACCESS_EXCEEDS_VISIBILITY@/actions/0/access |
| S05-15 | `refreshPrices.access` = "system"、visibility = private | - | OK（`system` は全公開範囲で許可） |

注: S05-11 の `approvals` は `previous` との比較を要する。`approvals` の算出を意味検証に含めるか、差分モジュールに任せるかは G4 で決める。S05-06、S05-07 の `A:` 期待は、含める場合のみ有効。

## 9. ケース: 規則6 確認UIと実行時確認

スキーマが `external` / `destructive` に `confirmation: always` を強制するため、確認なしの違反はスキーマ層で落ちる。意味検証は**確認UIの対象一覧を導出**し、トリガー別の扱いを固定する。

| ID | 変更 | 期待 |
|---|---|---|
| S06-01 | F0 | `confirmationUiActions` = ["removeWatchlist"]（`refreshPrices` を含めない） |
| S06-02 | `addWatchlist.sideEffect` = "external"、confirmation = "always" | `confirmationUiActions` に `addWatchlist` を含む |
| S06-03 | `getState.sideEffect` = "none" | `confirmationUiActions` に含まない |
| S06-04 | `refreshPrices.sideEffect` = "destructive"、confirmation = "always" | OK。`confirmationUiActions` に含めない（定期実行は仕様承認で確認済み） |
| S06-05 | user トリガーで external、confirmation = "never" | スキーマ層で拒否（S90-05） |
| S06-06 | trigger = "system" で sideEffect = "destructive"、confirmation = "always" | 【保留】G5。system トリガーの扱いが規則6に書かれていない |
| S06-07 | 確認UI対象アクションが複数 | 配列は `actions` の定義順 |

## 10. ケース: 規則7 公開アクションの制限

前提: 公開範囲の整合（S05）を避けるため、visibility = "public"、allowPublic = true を併用する。

| ID | 変更 | 期待 |
|---|---|---|
| S07-01 | `getState.access` = "public"、sideEffect = "none" | OK |
| S07-02 | `getState.access` = "public"、sideEffect = "read" | OK |
| S07-03 | `addWatchlist.access` = "public"（write） | E:PUBLIC_WRITE_FORBIDDEN@/actions/1/access |
| S07-04 | public + sideEffect = "external"（confirmation = always） | E:PUBLIC_WRITE_FORBIDDEN@/actions/1/access |
| S07-05 | public + sideEffect = "destructive"（confirmation = always） | E:PUBLIC_WRITE_FORBIDDEN@/actions/1/access |
| S07-06 | public アクションが複数あり、うち2件が write | 該当2件のみ報告 |
| S07-07 | 公開範囲 private のままで `access` = "public" の read | E:ACCESS_EXCEEDS_VISIBILITY（S05-14 と同じ。規則7単独では通る） |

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
| S09-08 | "localhost" | - | E:DOMAIN_LOCAL_NAME@... 【保留】G9 |
| S09-09 | "printer.local"、"db.internal" | - | E:DOMAIN_LOCAL_NAME@... 【保留】G9 |
| S09-10 | "example"（ラベル1つ） | - | E:DOMAIN_INVALID@... 【保留】G9 |
| S09-11 | ".example.com" | - | E:DOMAIN_INVALID@... |
| S09-12 | "example.com."（末尾ドット） | - | E:DOMAIN_INVALID@... |
| S09-13 | "a..example.com" | - | E:DOMAIN_INVALID@... |
| S09-14 | "-a.example.com"、"a-.example.com" | - | E:DOMAIN_INVALID@...（各1件） |
| S09-15 | ラベル64文字 | - | E:DOMAIN_INVALID@... |
| S09-16 | 全体254文字 | - | E:DOMAIN_INVALID@... |
| S09-17 | 同じドメインを2件宣言 | - | E:DOMAIN_DUPLICATE@/capabilities/externalFetch/1/domain 【保留】G6 |
| S09-18 | `connectionRef` = "yahoo-key" | allowConnectionRef = false | E:CONNECTION_REF_DISABLED@.../connectionRef |
| S09-19 | `connectionRef` = "yahoo-key"、存在しない | allowConnectionRef = true | E:CONNECTION_NOT_FOUND@.../connectionRef |
| S09-20 | `connectionRef` = "yahoo-key"、所有者が別 | allowConnectionRef = true | E:CONNECTION_FORBIDDEN@.../connectionRef |
| S09-21 | `connectionRef` = "yahoo-key"、所有者が requesterId | allowConnectionRef = true | OK |
| S09-22 | `externalFetch` = []（`refreshPrices` は external のまま） | - | 【保留】G10。外部副作用アクションと通信宣言の対応 |

## 13. ケース: 規則10 受け入れ基準

| ID | 変更 | 期待 |
|---|---|---|
| S10-01 | F0 | OK |
| S10-02 | `/acceptanceCriteria` を `kind: security` なしの1件にする | E:SECURITY_CRITERIA_REQUIRED@/acceptanceCriteria |
| S10-03 | `kind: security` を1件だけ残す（visibility = private、`externalFetch` = []） | OK |
| S10-04 | `kind: security` を1件だけ残す（`externalFetch` 1件あり） | 【保留】G11。「該当する」基準の機械判定 |
| S10-05 | visibility = shared、`kind: security` が1件で内容が共有に無関係 | 【保留】G11 |
| S10-06 | `/acceptanceCriteria` = []（最低1件） | スキーマ層で拒否（S90-06） |

## 14. ケース: 規則11 未決事項

| ID | 変更 | 期待 |
|---|---|---|
| S11-01 | `openQuestions` = [] | OK |
| S11-02 | `openQuestions` = [{question: "通貨は?", blocking: false}] | OK |
| S11-03 | `openQuestions` = [{question: "通貨は?", blocking: true}] | E:BLOCKING_OPEN_QUESTION@/openQuestions/0 |
| S11-04 | blocking が3件中2件 | 該当2件のみ報告 |
| S11-05 | `openQuestions` を省略 | OK（スキーマ上は任意） |
| S11-06 | blocking を false に降格し、理由を残す | 【保留】G12。理由を書く欄がなく、検証できない |

## 15. ケース: 規則12 機微データ

| ID | 変更 | 期待 |
|---|---|---|
| S12-01 | F0（sensitive なし） | OK |
| S12-02 | `watchlist.fields[0].sensitivity` = "sensitive"、retentionDays = null | E:SENSITIVE_RETENTION_REQUIRED@/data/entities/0/retentionDays |
| S12-03 | 同上、retentionDays = 30 | OK |
| S12-04 | `sensitivity` = "personal"、retentionDays = null | OK |
| S12-05 | sensitive が2フィールド、retentionDays = null | 1件（エンティティ単位で報告。フィールド数分は出さない） |
| S12-06 | 2エンティティが sensitive を含み、両方 null | 2件（エンティティごと） |
| S12-07 | sensitive あり、retentionDays = 30、`inference.enabled` = true | 【保留】G13。「ログと推論送信の対象外」を示す基準の機械判定 |

## 16. ケース: 規則13 破壊的変更

`previous` と差分を取る。`previous` が null なら検査しない。

| ID | previous → 現行の変更 | 期待 |
|---|---|---|
| S13-01 | previous = null、任意 | OK |
| S13-02 | 変更なし | OK |
| S13-03 | エンティティ `priceSnapshot` を削除 | E:BREAKING_ENTITY_REMOVED@/data/entities（旧パスを `previous` 側で参照）、A:migration-plan |
| S13-04 | フィールド `watchlist.name` を削除 | E:BREAKING_FIELD_REMOVED@/data/entities/0/fields |
| S13-05 | `watchlist.code` の型を string → number | E:BREAKING_FIELD_TYPE_CHANGED@/data/entities/0/fields/0/type |
| S13-06 | `watchlist.name` の `required` を false → true | E:BREAKING_FIELD_REQUIRED@/data/entities/0/fields/1/required |
| S13-07 | `watchlist.name` の `required` を true → false | OK |
| S13-08 | 任意フィールド（required = false）を追加 | OK |
| S13-09 | 必須フィールド（required = true）を既存エンティティへ追加 | 【保留】G14。既存行が満たせない |
| S13-10 | エンティティ `priceSnapshot` を `priceHistory` へ改名（削除 + 追加） | E:BREAKING_ENTITY_REMOVED（改名は削除として扱う） |
| S13-11 | 新エンティティを追加 | OK |
| S13-12 | `unique` を false → true | 【保留】G14。既存行が重複していると失敗 |
| S13-13 | `retentionDays` を 730 → 30（短縮） | 【保留】G14。データが消える |
| S13-14 | `retentionDays` を null → 365 | 【保留】G14 |
| S13-15 | 削除・型変更・required化が複数 | 項目ごとに1件ずつ |
| S13-16 | 破壊的変更あり | 結果の `approvals` に「マイグレーション計画必須」の項目が1件含まれる（件数ではなく、有無） |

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
| S90-08 | シークレット風のキー名 | `limits.apiKey`、`libraries[0].token` を追加 | スキーマエラー（未知フィールド）。キー名検査（`key`、`token`、`password`、`secret`）も独立して走り、同じ入力で両方の理由が出る【保留】G15 |
| S90-09 | 規模 | screens 50件、actions 100件、entities 100件（上限値） | 1秒以内に完了し、結果が決定的 |
| S90-10 | 不変性 | 入力を `Object.freeze`（深い） | 例外なし |
| S90-11 | 日本語の文字列 | title、purpose、questions に日本語・絵文字 | 影響なし |

## 18. 要判断リスト

テストケースを書いて見つかった、基本設計の記述不足。各項目に提案を付ける。決まるまで、該当ケースは `test.todo`。

| # | 内容 | 提案 | 関連ケース |
|---|---|---|---|
| G1 | `visibility: organization` がスキーマにあるが、規則5と `01` §5.3 の表に出てこない | MVPでは `organization` を意味検証で拒否し（`ORGANIZATION_DISABLED`）、`allowPublic` と同様に `policy` で切り替える。有効化時は `sharedWith` を空とし、`approvals` は `shared` より重くする | S05-10 |
| G2 | `specVersion` が「前版より大きい」と「適用時に採番し、食い違えば拒否」の2通りに読める。新規作成の初期値も未定 | 採番は `registry-service` が行い、入力値は**前版 + 1 と等しい**ことを要求する。新規は 1。F0 の `specVersion: 3` は、前版が 2 の例として扱う | S02-04、S02-05 |
| G3 | `public` のとき `sharedWith` を許すか | 禁止する（`SHARED_WITH_MUST_BE_EMPTY`）。`public` は全員に開くので共有先は意味を持たない | S05-09 |
| G4 | `approvals` を意味検証が返すのか、差分モジュールが返すのか | 差分モジュールに寄せる。意味検証は `errors` と `derived` だけにし、`approvals` はここから外す。S05-06、S05-07、S13-16 の `A:` 期待は差分モジュールのテストへ移す | S05、S13 |
| G5 | `trigger: system` のアクションの確認UIと副作用の扱いが規則6にない | `system` トリガーは `scheduled` と同じく仕様承認で確認済みとし、確認UIの対象にしない | S06-06 |
| G6 | フィールド名、`externalFetch` のドメインの重複を禁止する規則がない | 規則3に追加する（`DUPLICATE_FIELD_NAME`、`DOMAIN_DUPLICATE`）。DBスキーマ生成と許可リスト生成で曖昧になる | S03-07、S09-17 |
| G7 | `components[]` の宣言IDがカタログに存在するか検証する規則がない | 規則4に追加する（`COMPONENT_NOT_IN_CATALOG`） | S04-04 |
| G8 | user トリガーのアクションがどの画面からも呼ばれない、画面が `system` アクセスのアクションを呼ぶ、という不整合 | 後者はエラー（`ACTION_NOT_CALLABLE_FROM_SCREEN`）、前者は警告。警告の枠（`warnings`）が `SemanticResult` にない。追加するか | S04-07、S04-08 |
| G9 | `localhost`、`*.local`、`*.internal`、ラベル1つの名前を規則9で拒否するか | 拒否する。実行時の SSRF 対策（`egress-proxy`）と二重に効かせる | S09-08〜S09-10 |
| G10 | `sideEffect: external` のアクションがあるのに `externalFetch` が空（または `tools` が空）のとき | 検証しない。外部副作用の手段は `externalFetch` だけとは限らない（ツール経由もある）。ゲートB2/B4の動作プローブで担保する | S09-22 |
| G11 | 規則10の「該当するセキュリティ基準」は、`kind: security` のみで内容を機械判定できない | 機械判定は `kind: security` の件数のみとする。非 private、または `externalFetch` 非空のときは**2件以上**を要求する。内容の妥当性はB2-06（受け入れ基準の充足）で見る | S10-04、S10-05 |
| G12 | 規則11の「非blockingへ降格して理由を残す」は、理由を書く欄がなく検証できない | `openQuestions[].resolution`（任意の文字列）を追加し、降格時に必須とするか、理由は監査ログ側にのみ残すかを決める。提案は後者（スキーマを増やさない） | S11-06 |
| G13 | 規則12の「ログと推論送信の対象外であることを受け入れ基準に含める」を判定できない | `sensitive` フィールドがあるとき、`kind: data` の基準が1件以上あることを要求する。内容の充足はB2-06 | S12-07 |
| G14 | 規則13が列挙するのは削除・型変更・required化のみ。必須フィールド追加、`unique` 化、保持期間短縮も既存データに影響する | すべて破壊的変更に含める（`BREAKING_REQUIRED_FIELD_ADDED`、`BREAKING_UNIQUE_ADDED`、`BREAKING_RETENTION_SHORTENED`）。保持期間の延長（`null` への変更含む）は非破壊 | S13-09、S13-12〜14 |
| G15 | シークレット風キー名の検査（`app-spec-schema.md` §1 判断5）が、意味検証13項目に番号を持たない | 規則14として独立させる。未知フィールド拒否と二重に効かせる設計意図に沿い、スキーマ層の前段で全オブジェクトのキーを走査する | S90-08 |

## 19. 実装メモ

- テストは**表駆動**にする。1行を `{ id, patch, ctx, expect }` のデータとし、基準フィクスチャ F0 に JSON Patch を当てて実行する。ID はテスト名にそのまま使う
- F0 は YAML ファイルとして `packages/appspec/test/fixtures/f0.yaml` に置き、`app-spec-schema.md` §3 の例と一致していることを別テストで確認する。ドキュメントの例とフィクスチャが乖離するのを防ぐ
- 【保留】のケースは `test.todo(id)` で残し、G の決定後に期待値を埋める。決定は `app-spec-schema.md` に反映してから実装する
- ケース数の内訳: 全134件のうち、保留24件、確定110件
- 次に作るもの: G1〜G15 の決定を `app-spec-schema.md` §5 に反映し、規則数が13から14（G15）へ、およびG6、G7、G14による拡張を含めた版へ改訂する
