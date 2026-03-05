# セキュリティ仕様

## 概要

Agentix は非エンジニアが利用するデスクトップアプリケーションであり、セキュリティをデフォルトで強固に保ちつつ、ユーザーに複雑な設定を求めない設計とする。

## 資格情報の暗号化

### 暗号化方式

- アルゴリズム: AES-256-GCM
- 鍵導出: PBKDF2 (SHA-512, 100,000 iterations)
- IV: 12 bytes (ランダム生成、暗号文と共に保存)
- Auth Tag: 16 bytes

### 保存対象

| 情報 | 保存場所 | 暗号化 |
|------|----------|--------|
| API キー | SQLite (encrypted column) | AES-256-GCM |
| OAuth トークン | SQLite (encrypted column) | AES-256-GCM |
| OAuth リフレッシュトークン | SQLite (encrypted column) | AES-256-GCM |
| LiteLLM Proxy URL | SQLite (encrypted column) | AES-256-GCM |
| プロキシ認証情報 | SQLite (encrypted column) | AES-256-GCM |
| MCP サーバー環境変数 | SQLite (encrypted column) | AES-256-GCM |

### 暗号化キーの管理

- マスターキーは macOS Keychain に保存
- アプリ初回起動時にランダムなマスターキーを生成
- Keychain アクセスはアプリバンドル ID で制限
- マスターキーはメモリ内で最小限の時間のみ保持

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────┐
│  macOS Keychain │────►│  Master Key      │────►│  PBKDF2  │
│  (master key)   │     │  (in memory)     │     │  導出    │
└─────────────────┘     └──────────────────┘     └────┬─────┘
                                                      │
                                                      ▼
                        ┌──────────────────┐     ┌──────────┐
                        │  SQLite DB       │◄────│ AES-256  │
                        │  (encrypted)     │     │ GCM暗号化│
                        └──────────────────┘     └──────────┘
```

## 権限制御モデル

### 3 段階の権限モード

#### Readonly (見るだけ)
- Claude Agent SDK のツール実行を完全に無効化
- テキスト応答のみ許可
- MCP サーバーへの接続は維持するがツール呼び出しをブロック

#### Confirm (確認して実行)
- すべてのツール実行前にユーザー承認を要求
- 承認ダイアログにツール名、パラメータ、影響範囲を表示
- 「今回だけ許可」「常に許可」「拒否」の 3 択
- 「常に許可」はセッション終了時にリセット

#### Auto (おまかせ)
- 通常のツール実行は自動承認
- 破壊的操作のみ承認ダイアログを表示
- 破壊的操作の定義:
  - ファイル・ディレクトリの削除
  - データベースへの書き込み・変更
  - 外部 API への POST/PUT/DELETE リクエスト
  - システム設定の変更
  - 金銭的コストが発生する操作

### ツールレベルの権限

- MCP サーバーごとにツールの有効/無効を設定可能
- ツールごとの危険度レベル (safe / caution / dangerous)
- 危険度レベルは MCP サーバーのメタデータまたは手動設定

```
ツール実行フロー:

ToolCall ──► PermissionController
                    │
                    ├── Mode: readonly ──► Block (エラー応答)
                    │
                    ├── Mode: confirm ──► 承認ダイアログ表示
                    │                          │
                    │                    ├── 許可 ──► 実行
                    │                    └── 拒否 ──► Block
                    │
                    └── Mode: auto
                            │
                            ├── 非破壊的 ──► 自動実行
                            └── 破壊的 ──► 承認ダイアログ表示
                                                │
                                          ├── 許可 ──► 実行
                                          └── 拒否 ──► Block
```

## 承認ダイアログ

### 表示内容

| 項目 | 説明 |
|------|------|
| ツール名 | MCP ツールの表示名 (日本語) |
| 操作概要 | 何をしようとしているかの平易な説明 |
| パラメータ | ツールに渡される引数 (折りたたみ) |
| 危険度 | safe (緑) / caution (黄) / dangerous (赤) |
| MCP サーバー | どの外部ツールを使うか |

### アクション

- **拒否する**: ツール実行をブロック、エージェントに拒否を通知
- **今回だけ許可**: この 1 回のみ実行を許可
- **常に許可**: このセッション中、同じツールの実行を自動許可 (セッション終了でリセット)

### タイムアウト

- 承認ダイアログは 5 分でタイムアウト
- タイムアウト時は自動的に拒否扱い

## Electron セキュリティ

### contextIsolation

- `contextIsolation: true` を必須とする
- Renderer プロセスから Node.js API への直接アクセスを禁止
- すべてのメイン/レンダラー間通信は `contextBridge.exposeInMainWorld` 経由

### Sandbox

- `sandbox: true` を必須とする
- Renderer プロセスを OS レベルでサンドボックス化

### nodeIntegration

- `nodeIntegration: false` を必須とする
- Renderer プロセスでの `require()` を禁止

### Content Security Policy (CSP)

```
default-src 'self';
script-src 'self';
style-src 'self' 'unsafe-inline';
img-src 'self' data: blob:;
font-src 'self';
connect-src 'self' https://api.anthropic.com https://api.claude.ai;
```

- `unsafe-inline` は Tailwind CSS の動的スタイル挿入に必要 (最小限)
- `connect-src` にはユーザー設定の LiteLLM Proxy URL を動的に追加

### webSecurity

- `webSecurity: true` を維持
- 外部 URL のナビゲーションをブロック
- `will-navigate` イベントで許可リスト外の URL をブロック

### Protocol Handler

- カスタムプロトコル (`agentix://`) の登録は最小限に
- OAuth コールバック用のみ許可

### 自動更新

- electron-updater による署名付きアップデート
- コード署名 (macOS: Developer ID)
- 差分更新による帯域節約

## MCP サーバーのセキュリティ

### プロセス分離

- 各 MCP サーバーは独立した子プロセスとして実行
- プロセスごとのリソース制限 (メモリ、CPU)

### ファイルシステムアクセス

- ユーザーが明示的に許可したディレクトリのみアクセス可能
- ホームディレクトリ全体へのアクセスは非推奨の警告を表示

### ネットワークアクセス

- SSE 接続先はユーザーが指定した URL のみ
- stdio サーバーのネットワークアクセスは OS レベルで制限しない (将来的に検討)

## 企業向けセキュリティ

### プロキシ対応

- HTTP/HTTPS プロキシのサポート
- プロキシ認証: Basic / NTLM
- `NO_PROXY` 環境変数によるバイパス設定
- システムプロキシの自動検出 (macOS System Preferences)

### カスタム CA 証明書

- PEM 形式の CA 証明書の登録
- 登録された CA 証明書を Node.js の `NODE_EXTRA_CA_CERTS` に追加
- 自己署名証明書のサポート (警告表示付き)

### LiteLLM Proxy 経由の接続

```
┌──────────┐     ┌──────────────┐     ┌───────────────────┐
│ Agentix  │────►│ LiteLLM      │────►│ Anthropic API     │
│          │     │ Proxy        │     │ / Bedrock         │
│          │     │ (社内)       │     │ / Vertex AI       │
└──────────┘     └──────────────┘     └───────────────────┘
     │                │
     │ Anthropic 互換  │ プロバイダー変換
     │ エンドポイント   │ 認証情報管理
```

- Agentix は Anthropic 互換エンドポイントとして LiteLLM Proxy に接続
- API キーやクラウド認証情報は LiteLLM Proxy 側で管理
- Agentix 側には LiteLLM Proxy の URL と認証情報のみ保存
- Bedrock / Vertex AI の IAM 認証は LiteLLM Proxy が処理

### データの局所性

- すべてのデータはローカルマシン上にのみ保存
- セッション履歴、設定、資格情報の外部送信なし
- テレメトリ・分析データの送信なし (完全オフライン対応)
- 例外: Claude API / LiteLLM Proxy へのメッセージ送信のみ

## セキュリティチェックリスト

### 開発時

- [ ] 依存パッケージの脆弱性スキャン (`bun audit`)
- [ ] Electron のバージョンを最新安定版に維持
- [ ] CSP の `unsafe-inline` 使用箇所の最小化
- [ ] IPC ハンドラーの入力バリデーション
- [ ] SQL インジェクション対策 (プリペアドステートメント)

### リリース時

- [ ] macOS コード署名 (Developer ID Application)
- [ ] 公証 (Notarization)
- [ ] 自動更新の署名検証
- [ ] セキュリティヘッダーの確認

### 運用時

- [ ] 定期的な依存パッケージの更新
- [ ] セキュリティアドバイザリの監視
- [ ] ユーザーからの脆弱性報告の受付体制
