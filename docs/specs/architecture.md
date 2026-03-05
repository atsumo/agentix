# 技術アーキテクチャ

## 技術スタック

| カテゴリ | 技術 | 選定理由 |
|----------|------|----------|
| デスクトップフレームワーク | Electron | macOS ネイティブ機能アクセス、Craft Agents の実績 |
| UI フレームワーク | React 19 | エコシステムの充実、Server Components 不要のため SPA で利用 |
| 言語 | TypeScript (strict) | 型安全性、メインプロセス・レンダラー間の型共有 |
| スタイリング | Tailwind CSS v4 + shadcn/ui | ユーティリティファースト、アクセシブルなコンポーネント |
| ランタイム/パッケージマネージャ | Bun | 高速なインストール・ビルド・テスト実行 |
| AI SDK | Claude Agent SDK | エージェントループ、ツール実行、マルチエージェント対応 |
| ビルド/バンドル | electron-vite | Vite ベースの高速ビルド、HMR 対応 |
| データ永続化 | SQLite (better-sqlite3) | ローカルファーストのセッション・設定管理 |
| 暗号化 | Node.js crypto (AES-256-GCM) | 資格情報のセキュアな保存 |
| テスト | Vitest + Playwright | ユニットテスト + E2E テスト |

## Electron プロセス構成

```
┌─────────────────────────────────────────────────────┐
│                   Electron App                       │
│                                                     │
│  ┌──────────────────────┐  ┌──────────────────────┐ │
│  │    Main Process      │  │  Renderer Process    │ │
│  │                      │  │                      │ │
│  │  AgentService        │◄─┤  React 19 SPA        │ │
│  │  MCPManager          │  │  Tailwind v4         │ │
│  │  SkillManager        │  │  shadcn/ui           │ │
│  │  SessionManager      │──►                      │ │
│  │  CredentialStore     │  │  Pages:              │ │
│  │  PermissionController│  │  - Chat              │ │
│  │  ProxyManager        │  │  - MCP Settings      │ │
│  │                      │  │  - Skill Manager     │ │
│  │  SQLite DB           │  │  - Settings          │ │
│  │  MCP Server Procs    │  │  - Onboarding        │ │
│  └──────────┬───────────┘  └──────────────────────┘ │
│             │                                       │
│             │ IPC (contextBridge)                    │
│             │                                       │
│  ┌──────────▼───────────┐                           │
│  │  Preload Script      │                           │
│  │  (Type-safe API)     │                           │
│  └──────────────────────┘                           │
└─────────────────────────────────────────────────────┘
         │                    │
         ▼                    ▼
┌─────────────────┐  ┌─────────────────┐
│  Claude API     │  │  MCP Servers    │
│  / LiteLLM      │  │  (stdio/SSE)   │
│  Proxy          │  │                 │
└─────────────────┘  └─────────────────┘
```

## コアモジュール

### AgentService
- Claude Agent SDK を利用したエージェントループの管理
- ストリーミングレスポンスの処理と Renderer への中継
- マルチエージェント (サブエージェント) のオーケストレーション
- ツール実行結果のハンドリング

### MCPManager
- MCP サーバーの起動・停止・ライフサイクル管理
- stdio / SSE トランスポートの抽象化
- サーバーごとのヘルスチェック・自動再起動
- MCP カタログからのサーバー情報取得

### SkillManager
- スキル (カスタムプロンプト + ツール設定) の CRUD
- テンプレートからのスキル作成
- 自然言語によるスキル生成 (Claude を利用)
- スキルのインポート/エクスポート

### SessionManager
- チャットセッションの作成・保存・復元・削除
- 自動保存 (デバウンス付き)
- セッション履歴の検索
- SQLite によるデータ永続化

### CredentialStore
- API キー、OAuth トークンの暗号化保存 (AES-256-GCM)
- macOS Keychain との連携オプション
- LiteLLM Proxy URL の管理
- 資格情報のローテーション

### PermissionController
- 3 段階の権限モード管理
  - **見るだけ** (Read-only): ツール実行なし、閲覧のみ
  - **確認して実行** (Confirm): ツール実行前にユーザー承認
  - **おまかせ** (Auto): 自動実行 (危険操作のみ確認)
- ツール実行の承認/拒否ハンドリング
- 権限モードのセッション単位での切り替え

### ProxyManager
- HTTP/HTTPS プロキシ設定の管理
- カスタム CA 証明書の登録
- プロキシ認証 (Basic / NTLM)
- 環境変数 (`HTTP_PROXY`, `HTTPS_PROXY`) の適用

## ディレクトリ構成

```
agentix/
├── docs/
│   └── specs/               # 仕様書
├── src/
│   ├── main/                # Electron Main Process
│   │   ├── index.ts         # エントリーポイント
│   │   ├── services/
│   │   │   ├── agent.ts         # AgentService
│   │   │   ├── mcp.ts           # MCPManager
│   │   │   ├── skill.ts         # SkillManager
│   │   │   ├── session.ts       # SessionManager
│   │   │   ├── credential.ts    # CredentialStore
│   │   │   ├── permission.ts    # PermissionController
│   │   │   └── proxy.ts         # ProxyManager
│   │   ├── ipc/
│   │   │   └── handlers.ts     # IPC ハンドラー定義
│   │   └── db/
│   │       ├── schema.ts       # SQLite スキーマ
│   │       └── migrations/     # マイグレーション
│   ├── preload/
│   │   └── index.ts         # Preload スクリプト (contextBridge)
│   ├── renderer/            # React 19 SPA
│   │   ├── index.html
│   │   ├── main.tsx         # React エントリーポイント
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── ui/          # shadcn/ui コンポーネント
│   │   │   ├── chat/        # チャット関連
│   │   │   ├── mcp/         # MCP 設定関連
│   │   │   ├── skill/       # スキル管理関連
│   │   │   ├── settings/    # 設定関連
│   │   │   └── onboarding/  # オンボーディング
│   │   ├── hooks/           # カスタムフック
│   │   ├── stores/          # 状態管理 (Zustand)
│   │   ├── lib/             # ユーティリティ
│   │   ├── i18n/            # 国際化
│   │   │   ├── ja.json
│   │   │   └── en.json
│   │   └── types/           # 型定義
│   └── shared/              # Main/Renderer 共通型・定数
│       ├── types.ts
│       └── constants.ts
├── resources/               # アイコン・アセット
├── electron.vite.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── package.json
├── bunfig.toml
└── README.md
```

## データフロー: チャット送信から応答まで

```
[Renderer]                    [Main Process]              [External]
    │                              │                          │
    │  1. ユーザーがメッセージ送信    │                          │
    │  ───────────────────────►    │                          │
    │  (IPC: chat:send)           │                          │
    │                              │                          │
    │                    2. PermissionController              │
    │                       権限モード確認                      │
    │                              │                          │
    │                    3. AgentService                      │
    │                       セッション取得/作成                  │
    │                              │                          │
    │                    4. MCPManager                        │
    │                       利用可能ツール収集                   │
    │                              │                          │
    │                              │  5. Claude Agent SDK     │
    │                              │  ───────────────────►    │
    │                              │  メッセージ送信             │
    │                              │  (ストリーミング)          │
    │                              │                          │
    │  6. ストリーム中継             │  ◄─── テキストチャンク     │
    │  ◄───────────────────────    │                          │
    │  (IPC: chat:stream)         │                          │
    │                              │                          │
    │                              │  7. ツール実行要求          │
    │                              │  ◄───────────────────    │
    │                              │                          │
    │  8a. [確認モード]             │                          │
    │  ◄── 承認ダイアログ表示        │                          │
    │  ユーザー承認 ──►             │                          │
    │                              │                          │
    │                    9. MCPManager                        │
    │                       ツール実行                          │
    │                              │  ───────────────────►    │
    │                              │  (MCP Server)            │
    │                              │  ◄───────────────────    │
    │                              │                          │
    │  10. ツール実行結果表示        │  11. 結果を Claude へ     │
    │  ◄───────────────────────    │  ───────────────────►    │
    │                              │                          │
    │                              │  12. 最終応答              │
    │  13. 応答表示                 │  ◄───────────────────    │
    │  ◄───────────────────────    │                          │
    │                              │                          │
    │                   14. SessionManager                    │
    │                       セッション自動保存                   │
    │                              │                          │
```

## マルチエージェント構成

```
                    ┌─────────────────┐
                    │  Main Agent     │
                    │  (Orchestrator) │
                    └────────┬────────┘
                             │
                    タスク分割・割り当て
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌────────────┐ ┌────────────┐ ┌────────────┐
     │ Sub Agent 1│ │ Sub Agent 2│ │ Sub Agent 3│
     │ (調査)     │ │ (実行)     │ │ (検証)     │
     └──────┬─────┘ └──────┬─────┘ └──────┬─────┘
            │              │              │
            ▼              ▼              ▼
       MCP Tools      MCP Tools      MCP Tools
```

- Main Agent がユーザーのリクエストを分析し、サブタスクに分割
- 各 Sub Agent は並列実行可能 (独立したタスクの場合)
- Sub Agent の結果は Main Agent が集約して最終応答を生成
- Sub Agent ごとに利用可能な MCP ツールを制限可能

## IPC 通信設計

Main Process と Renderer 間の通信は `contextBridge` を経由した型安全な IPC を使用する。

```typescript
// shared/types.ts - IPC チャネル定義
type IPCChannels = {
  // Chat
  'chat:send': (message: ChatMessage) => void
  'chat:stream': (chunk: StreamChunk) => void
  'chat:cancel': (sessionId: string) => void

  // Session
  'session:list': () => Session[]
  'session:get': (id: string) => Session
  'session:create': (config: SessionConfig) => Session
  'session:delete': (id: string) => void

  // MCP
  'mcp:list-servers': () => MCPServerConfig[]
  'mcp:add-server': (config: MCPServerConfig) => void
  'mcp:remove-server': (id: string) => void
  'mcp:test-connection': (id: string) => ConnectionResult

  // Skill
  'skill:list': () => Skill[]
  'skill:create': (skill: SkillInput) => Skill
  'skill:update': (id: string, skill: SkillInput) => Skill
  'skill:delete': (id: string) => void

  // Permission
  'permission:get-mode': () => PermissionMode
  'permission:set-mode': (mode: PermissionMode) => void
  'permission:approve': (requestId: string) => void
  'permission:deny': (requestId: string) => void

  // Settings
  'settings:get': () => AppSettings
  'settings:update': (settings: Partial<AppSettings>) => void
  'settings:test-connection': (config: ConnectionConfig) => ConnectionResult
}
```

## 状態管理 (Renderer)

Zustand を使用し、ドメインごとにストアを分割する。

| ストア | 責務 |
|--------|------|
| `useChatStore` | 現在のチャットメッセージ、ストリーミング状態、入力状態 |
| `useSessionStore` | セッション一覧、アクティブセッション |
| `useMCPStore` | MCP サーバー一覧、接続状態 |
| `useSkillStore` | スキル一覧、エディタ状態 |
| `useSettingsStore` | アプリ設定、接続設定、権限モード |
| `useUIStore` | サイドバー開閉、モーダル、通知 |
