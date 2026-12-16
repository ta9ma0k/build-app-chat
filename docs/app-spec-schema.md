# AppSpec スキーマ具体化

作成日: 2026-12-16
前提: チャットベースのソフトウェアファクトリー。チャットUIで要望を受け、Reactアプリを生成、検証、プレビュー、承認し、ランタイムへリリースする。既存RAGアプリは基盤前提にしない。
関連: `chat-factory-design.md`、`runtime-sdk-spec.md`

## 1. 設計判断（先に固定する5点）

1. **版を3つに分ける。** `schemaVersion` はスキーマ自体の版（例: `1.0`）、`specVersion` はそのアプリの仕様の版（単調増加する整数）、アプリのリリース版（例: `1.2.0`）はレジストリ側で採番しAppSpecには書かない。混ぜると、スキーマ移行、仕様変更、リリースの区別がつかなくなる。
2. **希望状態だけを書く。** 現在のリリース版、健全性、利用量、コスト実績、最終定期実行は観測状態としてレジストリ側に持ち、AppSpecには入れない。例外は `desiredState: active | suspended` のみで、停止・再開を仕様変更として承認・監査に乗せるため。
3. **AppSpecはビルダーと承認の入力であり、ランタイムは直接読まない。** ランタイムが読むのは、AppSpecとビルド結果から生成される `app.json` マニフェストだけとする。マニフェスト生成は能力を**狭める方向にしか**変換できない（AppSpecにない能力、ドメイン、アクションをマニフェストへ足せない）。検証ゲートでAppSpecとマニフェストと実装の三点照合を行う。
4. **未知フィールドは拒否する。** 全オブジェクトで `additionalProperties: false`。タイポや、エージェントが勝手に足したフィールドが黙って無視・解釈されるのが一番危険。将来フィールドは `schemaVersion` を上げて追加する。
5. **シークレット実値は入れない。** 外部接続は `connectionRef`（参照名）だけを持ち、実値はランタイムが仲介する。あわせて検証で、キー名に `key`、`token`、`password`、`secret` を含むフィールドを機械的に弾く（未知フィールド拒否と二重に効かせる）。

補足の判断:

- **データモデルは「意図」までを書く。** エンティティ、フィールド、型、必須、一意、機微度、保持期間までを宣言し、物理スキーマとマイグレーションはビルダーが生成する。DDLをAppSpecに書かせると、会話で仕様化する利点が消え、マイグレーション互換判定も仕様側に漏れる。
- **アクションの入出力は要約までを書く。** 正確な入出力スキーマはコード側の `defineAction` が正本で、AppSpecは `inputSummary` / `outputSummary` と、アクセス権、副作用、確認要否という**承認に効く属性**を持つ。ゲートでアクション名集合と属性の一致を照合する。
- **ライブラリは名前と用途だけを書く。** 正確な版固定はロックファイルの仕事。AppSpecに版を書くと、脆弱性修正のたびに仕様変更と承認が必要になる。ただし新規ライブラリの追加自体は差分として表示し、許可リスト外は承認対象にする。
- **受け入れ基準を仕様に含める。** `acceptanceCriteria` は検証ゲートの動作プローブの元になる。「作れた」ではなく「基準を満たした」でリリース判定するため、最低1件を必須とし、セキュリティ基準を最低1件含めることを意味検証で課す。
- **`openQuestions` に blocking な未決が残る間はビルドへ進めない。** 会話で曖昧なまま生成に進む事故を、仕様の状態として機械的に止める。

## 2. 全体構造

```text
AppSpec
├─ schemaVersion        スキーマ版
├─ appId                不変ID（作成後変更不可）
├─ specVersion          仕様版（単調増加する整数、必須）
├─ title / purpose      表示名と目的
├─ desiredState         active | suspended
├─ audience             公開範囲と共有先
├─ screens[]            画面、使う部品、呼ぶアクション
├─ actions[]            アクションの承認属性（アクセス権、副作用、確認、スケジュール）
├─ data.entities[]      エンティティ意図（フィールド、機微度、保持期間）
├─ capabilities         db / blob / inference / tools / externalFetch（既定は全て無効）
├─ components[]         部品カタログからの利用宣言
├─ libraries[]          ライブラリ要望（名前と用途のみ）
├─ limits               タイムアウト、容量、コスト上限、同時実行
├─ acceptanceCriteria[] 受け入れ基準（プローブの元）
├─ nonGoals[]           やらないこと
└─ openQuestions[]      未決事項（blocking が残る間はビルド不可）
```

能力は既定で全て無効とし、使うものだけを明示する。`capabilities` 自体は必須にして、「書き忘れ」と「使わない」を区別する。

## 3. 例（YAML入出力形式）

株価ダッシュボード相当の例。ランタイム仕様のマニフェスト例と対応させている。

```yaml
schemaVersion: "1.0"
appId: stock-dashboard
specVersion: 3
title: 株価ダッシュボード
purpose: 主要指数とウォッチリストの終値を確認する
desiredState: active

audience:
  visibility: private

screens:
  - id: home
    title: ホーム
    purpose: 指数カードとウォッチリストを一覧する
    components: [index-cards, watchlist-table, price-chart]
    actions: [getState, addWatchlist, removeWatchlist]

actions:
  - name: getState
    description: 指数とウォッチリストの現在値を返す
    trigger: user
    access: owner
    sideEffect: read
    confirmation: never
    inputSummary: なし
    outputSummary: 指数、為替、ウォッチリスト、最終更新時刻
  - name: addWatchlist
    description: ウォッチリストへ銘柄を追加する
    trigger: user
    access: owner
    sideEffect: write
    confirmation: never
    inputSummary: 銘柄コードまたはティッカー
    outputSummary: 追加結果と表示名
  - name: removeWatchlist
    description: ウォッチリストから銘柄を削除する
    trigger: user
    access: owner
    sideEffect: destructive
    confirmation: always
    inputSummary: 銘柄コード
    outputSummary: 削除結果
  - name: refreshPrices
    description: 終値を再取得して保存する
    trigger: scheduled
    access: system
    sideEffect: external
    confirmation: always
    inputSummary: なし
    outputSummary: 更新件数と失敗件数
    schedule: { cron: "0 16 * * 1-5", timezone: Asia/Tokyo }

data:
  entities:
    - name: watchlist
      purpose: 利用者が追跡する銘柄
      fields:
        - { name: code, type: string, required: true, unique: true, sensitivity: normal }
        - { name: name, type: string, required: true, unique: false, sensitivity: normal }
        - { name: createdAt, type: datetime, required: true, unique: false, sensitivity: normal }
      retentionDays: null
    - name: priceSnapshot
      purpose: 指数と銘柄の終値履歴
      fields:
        - { name: symbol, type: string, required: true, unique: false, sensitivity: normal }
        - { name: close, type: number, required: true, unique: false, sensitivity: normal }
        - { name: asOf, type: datetime, required: true, unique: false, sensitivity: normal }
      retentionDays: 730

capabilities:
  db: true
  blob: false
  inference: { enabled: false, maxTier: small, purposes: [] }
  tools: [finance]
  externalFetch:
    - domain: query1.finance.yahoo.com
      methods: [GET]
      purpose: 株価と指数の取得

components:
  - { id: price-chart, versionRange: "^1.0.0" }

libraries:
  - { name: swr, purpose: クライアントのデータ取得とキャッシュ }

limits:
  actionTimeoutMs: 30000
  storageMb: 100
  monthlyCostCap: 1000
  currency: JPY
  maxConcurrentActions: 4

acceptanceCriteria:
  - id: add-and-persist
    statement: 銘柄を追加すると再読み込み後もウォッチリストに残る
    kind: functional
  - id: invalid-code
    statement: 存在しない銘柄コードではエラー表示になり、保存されない
    kind: functional
  - id: private-only
    statement: 所有者以外は画面もアクションも利用できない
    kind: security
  - id: fetch-allowlist
    statement: 許可ドメイン以外への外部通信は行われない
    kind: security

nonGoals:
  - 売買注文の実行
  - 保有資産の評価額表示

openQuestions: []
```

注: `refreshPrices` は定期実行のため `confirmation: always` だが、これは「仕様として承認済み」の意味で、実行のたびに確認を求めるのではない。確認UIの対象は `trigger: user` かつ副作用が `external` / `destructive` のアクションに限る（意味検証6）。

## 4. JSON Schema（Draft 2020-12）

そのまま検証に使える形。例がこのスキーマを通ること、未知フィールド、スケジュールなし定期アクション、確認なし破壊的アクションなどが拒否されることを検証済み。

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.invalid/factory/app-spec-1.0.schema.json",
  "title": "AppSpec 1.0",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schemaVersion",
    "appId",
    "specVersion",
    "title",
    "purpose",
    "desiredState",
    "audience",
    "screens",
    "actions",
    "data",
    "capabilities",
    "limits",
    "acceptanceCriteria"
  ],
  "properties": {
    "schemaVersion": {
      "const": "1.0"
    },
    "appId": {
      "type": "string",
      "pattern": "^[a-z][a-z0-9-]{1,63}$"
    },
    "specVersion": {
      "type": "integer",
      "minimum": 1
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 80
    },
    "purpose": {
      "type": "string",
      "minLength": 1,
      "maxLength": 500
    },
    "desiredState": {
      "enum": [
        "active",
        "suspended"
      ]
    },
    "audience": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "visibility": {
          "enum": [
            "private",
            "shared",
            "organization",
            "public"
          ]
        },
        "sharedWith": {
          "type": "array",
          "items": {
            "type": "string",
            "minLength": 1
          },
          "uniqueItems": true,
          "maxItems": 100
        }
      },
      "required": [
        "visibility"
      ]
    },
    "screens": {
      "type": "array",
      "minItems": 1,
      "maxItems": 50,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^[a-z][a-z0-9-]{1,63}$"
          },
          "title": {
            "type": "string",
            "minLength": 1
          },
          "purpose": {
            "type": "string",
            "minLength": 1
          },
          "components": {
            "type": "array",
            "items": {
              "type": "string",
              "pattern": "^[a-z][a-z0-9-]{1,63}$"
            },
            "uniqueItems": true
          },
          "actions": {
            "type": "array",
            "items": {
              "type": "string",
              "pattern": "^[a-z][a-zA-Z0-9]{1,63}$"
            },
            "uniqueItems": true
          }
        },
        "required": [
          "id",
          "title",
          "purpose",
          "components",
          "actions"
        ]
      }
    },
    "actions": {
      "type": "array",
      "minItems": 1,
      "maxItems": 100,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "name": {
            "type": "string",
            "pattern": "^[a-z][a-zA-Z0-9]{1,63}$"
          },
          "description": {
            "type": "string",
            "minLength": 1
          },
          "trigger": {
            "enum": [
              "user",
              "scheduled",
              "system"
            ]
          },
          "access": {
            "enum": [
              "owner",
              "shared",
              "public",
              "system"
            ]
          },
          "sideEffect": {
            "enum": [
              "none",
              "read",
              "write",
              "external",
              "destructive"
            ]
          },
          "confirmation": {
            "enum": [
              "never",
              "always"
            ]
          },
          "inputSummary": {
            "type": "string",
            "minLength": 1
          },
          "outputSummary": {
            "type": "string",
            "minLength": 1
          },
          "schedule": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "cron": {
                "type": "string",
                "minLength": 1
              },
              "timezone": {
                "type": "string",
                "minLength": 1
              }
            },
            "required": [
              "cron",
              "timezone"
            ]
          }
        },
        "required": [
          "name",
          "description",
          "trigger",
          "access",
          "sideEffect",
          "confirmation",
          "inputSummary",
          "outputSummary"
        ],
        "allOf": [
          {
            "if": {
              "properties": {
                "trigger": {
                  "const": "scheduled"
                }
              },
              "required": [
                "trigger"
              ]
            },
            "then": {
              "required": [
                "schedule"
              ],
              "properties": {
                "access": {
                  "const": "system"
                }
              }
            }
          },
          {
            "if": {
              "properties": {
                "trigger": {
                  "enum": [
                    "user",
                    "system"
                  ]
                }
              },
              "required": [
                "trigger"
              ]
            },
            "then": {
              "not": {
                "required": [
                  "schedule"
                ]
              }
            }
          },
          {
            "if": {
              "properties": {
                "sideEffect": {
                  "enum": [
                    "external",
                    "destructive"
                  ]
                }
              },
              "required": [
                "sideEffect"
              ]
            },
            "then": {
              "properties": {
                "confirmation": {
                  "const": "always"
                }
              }
            }
          }
        ]
      }
    },
    "data": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "entities": {
          "type": "array",
          "maxItems": 100,
          "items": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "name": {
                "type": "string",
                "pattern": "^[a-z][a-zA-Z0-9]{1,63}$"
              },
              "purpose": {
                "type": "string",
                "minLength": 1
              },
              "fields": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "object",
                  "additionalProperties": false,
                  "properties": {
                    "name": {
                      "type": "string",
                      "pattern": "^[a-z][a-zA-Z0-9]{1,63}$"
                    },
                    "type": {
                      "enum": [
                        "string",
                        "number",
                        "boolean",
                        "datetime",
                        "json"
                      ]
                    },
                    "required": {
                      "type": "boolean"
                    },
                    "unique": {
                      "type": "boolean"
                    },
                    "sensitivity": {
                      "enum": [
                        "normal",
                        "personal",
                        "sensitive"
                      ]
                    }
                  },
                  "required": [
                    "name",
                    "type",
                    "required",
                    "unique",
                    "sensitivity"
                  ]
                }
              },
              "retentionDays": {
                "type": [
                  "integer",
                  "null"
                ],
                "minimum": 1
              }
            },
            "required": [
              "name",
              "purpose",
              "fields",
              "retentionDays"
            ]
          }
        }
      },
      "required": [
        "entities"
      ]
    },
    "capabilities": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "db": {
          "type": "boolean"
        },
        "blob": {
          "type": "boolean"
        },
        "inference": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "enabled": {
              "type": "boolean"
            },
            "maxTier": {
              "enum": [
                "small",
                "standard",
                "large"
              ]
            },
            "purposes": {
              "type": "array",
              "items": {
                "type": "string",
                "minLength": 1
              },
              "uniqueItems": true
            }
          },
          "required": [
            "enabled",
            "maxTier",
            "purposes"
          ]
        },
        "tools": {
          "type": "array",
          "items": {
            "type": "string",
            "pattern": "^[a-z][a-z0-9-]{1,63}$"
          },
          "uniqueItems": true
        },
        "externalFetch": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "properties": {
              "domain": {
                "type": "string",
                "pattern": "^[a-z0-9.-]+$"
              },
              "methods": {
                "type": "array",
                "items": {
                  "enum": [
                    "GET",
                    "POST"
                  ]
                },
                "minItems": 1,
                "uniqueItems": true
              },
              "purpose": {
                "type": "string",
                "minLength": 1
              },
              "connectionRef": {
                "type": "string",
                "pattern": "^[a-z][a-z0-9-]{1,63}$"
              }
            },
            "required": [
              "domain",
              "methods",
              "purpose"
            ]
          }
        }
      },
      "required": [
        "db",
        "blob",
        "inference",
        "tools",
        "externalFetch"
      ]
    },
    "components": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^[a-z][a-z0-9-]{1,63}$"
          },
          "versionRange": {
            "type": "string",
            "minLength": 1
          }
        },
        "required": [
          "id",
          "versionRange"
        ]
      }
    },
    "libraries": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "name": {
            "type": "string",
            "minLength": 1
          },
          "purpose": {
            "type": "string",
            "minLength": 1
          }
        },
        "required": [
          "name",
          "purpose"
        ]
      }
    },
    "limits": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "actionTimeoutMs": {
          "type": "integer",
          "minimum": 1000,
          "maximum": 300000
        },
        "storageMb": {
          "type": "integer",
          "minimum": 1,
          "maximum": 102400
        },
        "monthlyCostCap": {
          "type": "number",
          "minimum": 0
        },
        "currency": {
          "enum": [
            "JPY",
            "USD"
          ]
        },
        "maxConcurrentActions": {
          "type": "integer",
          "minimum": 1,
          "maximum": 100
        }
      },
      "required": [
        "actionTimeoutMs",
        "storageMb",
        "monthlyCostCap",
        "currency",
        "maxConcurrentActions"
      ]
    },
    "acceptanceCriteria": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^[a-z][a-z0-9-]{1,63}$"
          },
          "statement": {
            "type": "string",
            "minLength": 1
          },
          "kind": {
            "enum": [
              "functional",
              "security",
              "data",
              "performance"
            ]
          }
        },
        "required": [
          "id",
          "statement",
          "kind"
        ]
      }
    },
    "nonGoals": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      }
    },
    "openQuestions": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "properties": {
          "question": {
            "type": "string",
            "minLength": 1
          },
          "blocking": {
            "type": "boolean"
          }
        },
        "required": [
          "question",
          "blocking"
        ]
      }
    }
  }
}
```

## 5. スキーマ外の意味検証

JSON Schemaで表現できない、または表現すべきでない検証。ビルダー投入前と承認前に必ず通す。

1. `appId` は作成後変更不可。変更は新規アプリとして扱う
2. `specVersion` は前版より大きいこと。適用時に採番し、入力値が食い違えば拒否する
3. `screens[].id`、`actions[].name`、`data.entities[].name`、`acceptanceCriteria[].id` はそれぞれ一意
4. `screens[].actions` は `actions[].name` の部分集合。`screens[].components` は `components[].id` か標準部品カタログの部分集合
5. `audience.visibility` が `private` のとき `sharedWith` は空、`shared` のとき1件以上、`public` のときは承認必須（危険度表参照）
6. `trigger: user` で `sideEffect` が `external` / `destructive` のアクションは確認UI必須。`trigger: scheduled` は仕様承認をもって確認済みとし、実行時確認はしない
7. `access: public` のアクションは `sideEffect` が `none` / `read` のみ許可。公開書き込みはMVPでは禁止
8. `capabilities.db: false` のとき `data.entities` は空。`inference.enabled: false` のとき `purposes` は空、`true` のとき1件以上
9. `externalFetch[].domain` はホスト名のみ（パス、ワイルドカード、IPリテラル禁止）。`connectionRef` がある場合は参照先の存在と所有者を確認する
10. `acceptanceCriteria` に `kind: security` を最低1件含む。`audience.visibility` が `private` 以外、または `externalFetch` が空でない場合は、該当するセキュリティ基準を必須とする
11. `openQuestions` に `blocking: true` が残る間はビルド不可。プレビュー前の仕様確認で解消するか、非blockingへ降格して理由を残す
12. フィールドの `sensitivity: sensitive` がある場合、保持期間 `retentionDays` は必須（null不可）で、ログと推論送信の対象外であることを受け入れ基準に含める
13. 前版との差分で、エンティティやフィールドの削除、型変更、`required` 化は破壊的変更として扱い、マイグレーション計画とデータ保持の確認なしに承認できない

## 6. 差分の危険度と承認

仕様差分はJSONパス単位で分類し、チャット上の承認UIにそのまま出す。

| パス | 危険度 | 扱い |
|---|---|---|
| `audience.visibility` の拡大、`sharedWith` 追加 | 高 | 明示承認必須。共有先と範囲を表示 |
| `capabilities.externalFetch` の追加・ドメイン変更、`connectionRef` 追加 | 高 | 明示承認必須。送信先と目的を表示 |
| `capabilities.tools` 追加、`inference.enabled` 化、`maxTier` 上昇 | 高 | 明示承認必須。コスト影響を表示 |
| `actions[]` の `access` 拡大、`sideEffect` 強化、確認の解除 | 高 | 明示承認必須 |
| エンティティ・フィールド削除、型変更、`required` 化 | 高 | 明示承認＋マイグレーション計画必須 |
| `limits.monthlyCostCap` の引き上げ、`storageMb` の大幅増 | 中 | 承認必須。金額を表示 |
| `libraries[]` 追加（許可リスト内）、`components[]` 追加 | 中 | 差分表示のうえ承認 |
| 画面追加、読み取り専用アクション追加、任意フィールド追加 | 低 | プレビュー確認に含める |
| `title`、`purpose`、`nonGoals` の文言変更 | 低 | プレビュー確認に含める |
| 能力の無効化、ドメイン削除、共有解除、コスト上限引き下げ | 低 | 安全側の変更として即時適用可。ただし監査には残す |

原則: **能力と公開範囲が広がる変更は、プレビュー確認とは別に明示承認を取る。** 狭まる変更は止めない。

## 7. AppSpecからマニフェストへの変換

`app.json` 生成時の対応。変換は決定的なプログラムで行い、エージェントに書かせない。

| AppSpec | app.json |
|---|---|
| `appId`、`specVersion` | そのまま |
| `actions[].name` | `actions`（名前集合） |
| `trigger: scheduled` のアクション | `capabilities.schedule[]` |
| `capabilities.db` / `blob` / `inference.enabled` / `tools` | `capabilities` の同名項目 |
| `capabilities.externalFetch[].domain` | `capabilities.externalFetch`（ドメイン集合） |
| `limits` | `limits`（同名項目） |
| （ビルド結果） | `version`、`entry`、`runtimeVersion` |

ゲートでは、AppSpecのアクション属性とコード側 `defineAction` の属性、マニフェストの能力集合が一致することを照合する。不一致は必須ゲート失敗。

## 8. 残る判断

1. **共有の単位。** `sharedWith` を利用者IDの列挙にするか、グループ参照を許すか。組織内利用を想定するならグループが要るが、MVPは列挙で足りるか
2. **`components` の版範囲。** 部品のマイナー更新を仕様変更なしに取り込んでよいか。取り込むなら、部品側の受け入れゲート通過を条件にするか
3. **コスト上限の通貨と粒度。** アプリ単位の月額でよいか、推論・ツール・外部fetchで分けるか。通貨は請求通貨に合わせる前提でよいか
4. **`sensitivity` の段階。** `normal / personal / sensitive` の3段階で足りるか。RAG系アプリでは文書単位の機微度が要る可能性があり、その場合はエンティティではなく取り込み能力側の仕様に置くべきか
