# ランタイムとSDK仕様

作成日: 2026-12-16
前提: チャットベースのソフトウェアファクトリー。チャットUIで要望を受け、Reactアプリを生成、検証、プレビュー、承認し、ランタイムへリリースする。サンプルアプリのため認証・認可は実装せず、単一のローカル利用者が信頼できるローカル環境または閉じたネットワーク内で使う。

## 1. 全体像

```text
生成アプリ (React + TypeScript)
  client/  React UI
  server/  アクション定義と業務ロジック
  shared/  型、スキーマ、定数
        │ SDK契約
        ▼
ランタイム
  配信 / アクション実行 / DB / Blob / 推論 / ツール / 定期実行 / 計測
```

役割分担:
- **アプリ**: 画面、業務ロジック、データモデル、プロンプト
- **SDK**: アクション契約、型付きRPC、ctxの型、クライアント補助、ビルド規約
- **ランタイム**: 実行基盤、ctx実装、能力仲介、分離、制限、計測、リリース管理

SDKだけではアプリは動かない。ランタイムがctx実装と実行環境を提供する。

## 2. アプリの標準構成

```text
app/
  app.json              AppSpecから生成されるアプリマニフェスト
  package.json          正確な版固定。許可ライブラリのみ
  client/
    src/main.tsx
    src/App.tsx
    src/components/
  server/
    src/actions.ts      アクション定義
    src/schema.ts       DBスキーマ
    src/prompts.ts      プロンプト定義 (任意)
  drizzle/              マイグレーション
  tests/
    actions.test.ts
    fixtures/
```

規約:
- TypeScript + React固定。初期対象は単一ページアプリ
- サーバーコードはアクションハンドラとして書く。任意のHTTPサーバーは立てない
- DBスキーマとマイグレーションはアプリ版に含める
- 依存関係は許可リスト内のみ。版は正確に固定し、ロックファイルを成果物に含める
- シークレット、環境変数、ホストパスをコードへ書かない

## 3. アプリマニフェスト

`app.json` はAppSpecとビルド結果から生成され、ランタイムが読む。

```json
{
  "appId": "stock-dashboard",
  "version": "1.2.0",
  "specVersion": 3,
  "runtimeVersion": "1",
  "entry": "client/dist/index.html",
  "actions": ["getState", "addWatchlist", "refreshPrices"],
  "capabilities": {
    "db": true,
    "blob": false,
    "inference": false,
    "tools": ["finance"],
    "externalFetch": ["query1.finance.yahoo.com"],
    "schedule": [{ "action": "refreshPrices", "cron": "0 16 * * 1-5", "timezone": "Asia/Tokyo" }]
  },
  "limits": {
    "actionTimeoutMs": 30000,
    "storageMb": 100,
    "monthlyCostCap": 100
  }
}
```

ランタイムはマニフェストにない能力を許可しない。能力追加はAppSpec変更と承認を必須にする。

## 4. サーバーアクション契約

### 4.1 定義

```ts
import { defineAction, z } from "@factory/sdk";

export const addWatchlist = defineAction({
  name: "addWatchlist",
  description: "ウォッチリストへ銘柄を追加する",
  input: z.object({
    code: z.string().min(1).max(20),
  }),
  output: z.object({
    ok: z.boolean(),
    message: z.string(),
  }),
  trigger: "user",          // user | scheduled | system
  sideEffect: "write",      // none | read | write | external
  async handler(ctx, input) {
    // 業務ロジック
    return { ok: true, message: "追加しました" };
  },
});
```

契約項目:
- `name`: アプリ内で一意。クライアントRPCと定期実行から参照する
- `description`: 利用者とエージェントが用途を理解できる説明
- `input` / `output`: Zod等のスキーマで検証する。未知フィールドは拒否する
- `trigger`: 呼び出し経路。画面から呼べるのは `user` だけ。`scheduled` / `system` はランタイムだけが呼ぶ
- `sideEffect`: 副作用の種類。確認UIと監査の要否を決める
- `handler(ctx, input)`: 業務ロジック。ctx経由でのみ基盤能力を使う

### 4.2 実行フロー

1. クライアント、定期実行、運用操作のいずれかがアクションを呼ぶ
2. ランタイムがアプリ状態、トリガー、レート制限を確認する
3. 入力をスキーマ検証する
4. ctxを構築し、ハンドラを実行する。タイムアウトとメモリ上限を適用する
5. 出力をスキーマ検証し、結果を返す
6. 実行ログ、コスト、エラーを記録する

### 4.3 エラー

エラーは構造化して返す。内部例外の詳細をクライアントへ漏らさない。

```ts
type ActionError = {
  code: "validation" | "forbidden" | "not_found" | "rate_limited" | "timeout" | "external" | "internal";
  message: string;       // 利用者向け
  retryable: boolean;
  traceId: string;
};
```

## 5. ctx (能力インターフェース)

ctxはランタイムが注入する。アプリはctx経由でのみ基盤能力を使う。

```ts
interface Ctx {
  app: { id: string; version: string };
  db: Db;
  blob: BlobStore;
  inference: Inference;
  tool: Tools;
  fetch: ExternalFetch;
  emit(event: StreamEvent): void;
  invalidate(keys: string[]): void;
  log: Logger;
  now(): Date;
}
```

ctxに含めないもの:
- 環境変数、シークレット、APIキー
- 他アプリのDB、ファイル、設定
- ホストファイルシステム、プロセス実行
- 任意のネットワーク接続

### 5.1 ctx.db

アプリ専用DBへのアクセス。初期はSQLite互換を想定し、アプリごとに分離する。

```ts
interface Db {
  query<T>(sql: string, params?: unknown[]): Promise<T[]>;
  execute(sql: string, params?: unknown[]): Promise<{ rowsAffected: number }>;
  transaction<T>(fn: (tx: Db) => Promise<T>): Promise<T>;
}
```

規約:
- スキーマはアプリ側で定義し、マイグレーションで版管理する
- リリース時にマイグレーションを適用する。失敗したら前版を維持する
- 破壊的変更は前方互換を原則とし、列削除や型変更は段階移行にする
- ORM利用は許可するが、接続文字列やDBファイルパスはアプリへ渡さない

### 5.2 ctx.blob

ファイル保存。原本、生成物、アップロードを置く。

```ts
interface BlobStore {
  put(key: string, data: Uint8Array, options?: { contentType?: string }): Promise<void>;
  get(key: string): Promise<Uint8Array | null>;
  delete(key: string): Promise<void>;
  list(prefix?: string): Promise<string[]>;
  signedUrl(key: string, options: { expiresInSeconds: number }): Promise<string>;
}
```

規約:
- キーはアプリ名前空間内に閉じる
- 署名URLは短命とし、対象と有効期間を最小化する
- 容量上限と保持期間はマニフェストで制限する

### 5.3 ctx.inference

LLM推論。モデルとコストはランタイムが管理する。

```ts
interface Inference {
  complete<T>(request: {
    prompt: string;
    schema: Schema<T>;
    modelTier?: "small" | "standard" | "large";
    maxTokens?: number;
  }): Promise<T>;
  stream(request: {
    prompt: string;
    modelTier?: "small" | "standard" | "large";
  }): AsyncIterable<string>;
}
```

規約:
- 構造化出力はスキーマ検証を通す。検証失敗時は再試行上限を設ける
- プロンプト、モデル、トークン、コスト、レイテンシをトレースに残す
- 文書や利用者入力をプロンプトへ入れる場合は、インジェクション対策と出典分離を行う
- 埋め込みが必要な場合は、別能力として明示し、次元とモデル版を固定する

### 5.4 ctx.tool

許可済みツールの呼び出し。検索、金融、天気など。

```ts
interface Tools {
  call<T>(name: string, input: unknown): Promise<T>;
}
```

規約:
- ツール名はマニフェストの許可リスト内のみ
- 入出力スキーマをランタイム側で検証する
- 副作用のあるツールは確認と監査を必須にする

### 5.5 ctx.fetch

外部HTTP取得。許可リスト方式。

```ts
interface ExternalFetch {
  get(url: string, options?: { headers?: Record<string, string>; timeoutMs?: number }): Promise<{
    status: number;
    headers: Record<string, string>;
    bodyText: string;
  }>;
}
```

規約:
- 許可ドメイン外は拒否する。リダイレクト先も検証する
- プライベートIP、メタデータエンドポイント、内部ネットワークへの接続を遮断する
- サイズ、時間、回数の上限を適用する
- 認証情報が必要な外部APIは、ランタイムが仲介し、生キーをアプリへ渡さない

### 5.6 ctx.emit / ctx.invalidate

- `emit`: 長時間アクションの進捗やストリーミング結果をクライアントへ送る
- `invalidate`: クライアントキャッシュの無効化を通知する。定期更新後に開いている画面を更新するために使う

## 6. クライアントSDK

```ts
import { createActionClient } from "@factory/sdk/client";

const api = createActionClient<typeof actions>();

const state = await api.getState({});
await api.addWatchlist({ code: "7203" });
```

提供するもの:
- 型付きRPC。入力と出力の型をサーバー定義から共有する
- 再試行、タイムアウト、エラー整形
- キャッシュ無効化の受信
- テーマ、セーフエリアなどの表示補助
- PDFビューア、地図、グラフなどの標準部品 (任意)

クライアント規約:
- 生HTML挿入を避け、サニタイズ済み描画を基本にする
- 外部リンクは確認と安全なrelを付ける
- モバイルとデスクトップの両方で操作できること

## 7. ビルドと成果物

ビルド入力:
- アプリソース
- AppSpecとマニフェスト
- 許可ライブラリとロックファイル

ビルド出力:
- クライアント静的成果物
- サーバーアクション成果物
- マイグレーション
- 成果物メタデータ。版、ハッシュ、依存関係、SBOM、ゲート結果

ビルド規約:
- 再現可能にする。同じ入力からは同じ成果物ハッシュになることを目指す
- 依存関係は正確な版固定。脆弱性検査を通す
- 成果物にシークレットと不要ファイルを含めない
- プレビュー成果物と本番成果物は同じビルドを使う。プレビューだけ別物にしない

## 8. リリースとロールバック

リリース手順:
1. ゲート通過済み成果物をレジストリへ登録する
2. マイグレーション互換性を確認する
3. プレビューで利用者承認を取る
4. 現在版を切り替える。旧版は保持する
5. 定期実行とキャッシュ無効化を新版へ切り替える
6. 結果をチャットと監査へ記録する

ロールバック:
- 成果物は前版へ戻せる
- DBマイグレーションが前方互換でない場合は、データ移行計画なしにロールバックしない
- 部品や設定だけの問題は、アプリ全体を戻さず無効化できる形も用意する

## 9. 分離と制限

分離単位はアプリである。

- データ: アプリ専用DBとBlob名前空間
- 実行: アクション単位のタイムアウト、メモリ、同時実行上限
- 外部通信: 許可ドメイン、レート制限、SSRF対策
- コスト: 推論、ツール、外部fetch、ストレージの上限とアラート
- 呼び出し経路: 画面からの `user`、定期実行の `scheduled`、ランタイム内部の `system` を分ける。利用者の区別はしない

制限超過時は、アプリを止める前に警告し、超過分を拒否する。緊急時は運用者がアプリを停止できる。

## 10. 定期実行

- スケジュールはマニフェストで宣言し、タイムゾーンを明示する
- 実行はシステム主体としてアクションを呼ぶ。利用者権限を借りない
- 失敗時は再試行上限、次回実行、利用者通知を定義する
- 長時間処理は分割し、進捗をジョブとして記録する

## 11. 観測と監査

記録するもの:
- アクション実行: アプリ、版、アクション、主体、所要時間、結果、traceId
- 推論とツール: モデル、トークン、コスト、エラー
- 外部fetch: ドメイン、ステータス、サイズ、所要時間
- リリース: 仕様版、成果物ハッシュ、ゲート結果、承認者
- 定期実行: 開始、終了、失敗理由、再試行

利用者向けには、アプリごとのエラー、コスト、最終更新をチャットと一覧で確認できるようにする。

## 12. SDK版管理

- SDKはsemverで版管理し、ランタイム互換範囲をマニフェストに書く
- 破壊的変更はメジャーバージョンを上げ、旧版アプリを移行期間中動かす
- 非推奨APIは代替と期限を示し、ビルダーが移行差分を生成できるようにする
- テンプレート、SDK、ランタイムの互換表をレジストリで管理する

## 13. MVP範囲

最初に実装するもの:
- 標準構成とマニフェスト
- defineAction、型付きRPC、入力出力検証
- ctx.db、ctx.blob、ctx.inference.complete、ctx.tool、ctx.fetch、ctx.invalidate
- 静的配信、アクション実行、定期実行
- ビルド、ゲート、プレビュー、リリース、ロールバック
- ログ、コスト、監査の最小セット

後回しにするもの:
- 任意フレームワーク、任意サーバーコード
- 任意外部APIと認証情報持ち込み
- 認証・認可、共有権限、組織管理
- マーケットプレイスと課金
- 高度なストリーミングとリアルタイム協調編集

## 14. 決定事項

- サンプルアプリのため認証・認可、共有、公開範囲は持たない。単一のローカル利用者を前提に、信頼できるローカル環境または閉じたネットワーク内でのみ動かし、インターネットへ直接公開しない
- ランタイム基盤は単一ホストのコンテナ構成とする
- アプリDBはアプリ毎SQLiteファイル、レジストリDBはPostgresとする
- 推論はプロバイダ1社を論理的なモデル階層で抽象化し、コスト上限はアプリ単位の月額（JPY）とする
- 外部API認証情報の持ち込みはMVPでは不可とする
- 既存RAGアプリは切り離す
