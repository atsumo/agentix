# Agentix - アプリケーション仕様書

## プロダクト概要

Agentix は、非エンジニアでも AI エージェントを活用できるデスクトップアプリケーションである。Claude Desktop が社内ポリシーで利用できない環境において、MCP サーバーやスキルの設定をビジュアル UI で管理し、マルチエージェントによるタスク実行を可能にする。

## フィロソフィー

1. **誰でも使える** - 技術的知識がなくても AI エージェントの力を引き出せる
2. **安全にコントロール** - 権限モードにより、エージェントの行動範囲をユーザーが制御できる
3. **柔軟に接続** - Claude Max/Pro OAuth、API キー、LiteLLM Proxy など複数の接続方式をサポート
4. **拡張可能** - MCP サーバーとスキルのエコシステムにより、エージェントの能力を自由に拡張できる

## 対象プラットフォーム

- macOS のみ (Apple Silicon / Intel)

## 競合比較表

| 機能 | Agentix | Claude Desktop | Craft Agents | Augment Intent | Conductor |
|------|---------|----------------|--------------|----------------|-----------|
| MCP ビジュアル設定 | Yes | No (JSON手動編集) | No | N/A | N/A |
| スキルビジュアル管理 | Yes | No | No | N/A | N/A |
| マルチエージェント | Yes (並列) | No | Yes | Yes | Yes |
| 権限制御モード | 3段階 | 限定的 | N/A | N/A | N/A |
| 非エンジニア向けUX | Yes | No | No | No | No |
| LiteLLM Proxy対応 | Yes | No | No | N/A | N/A |
| オンボーディング | ウィザード | なし | なし | なし | なし |
| 日本語UI | Yes | 部分的 | No | No | No |
| OSS | Yes | No | Yes | No | No |

## スペック目次

| ドキュメント | 内容 |
|-------------|------|
| [architecture.md](./architecture.md) | 技術アーキテクチャ・ディレクトリ構成・データフロー |
| [features.md](./features.md) | 機能仕様 (MVP・将来) |
| [ui-ux.md](./ui-ux.md) | UI/UX デザイン仕様・画面構成・オンボーディング |
| [security.md](./security.md) | セキュリティ仕様・権限制御・暗号化 |

## 技術スタック概要

- **フレームワーク**: Electron + React 19 + TypeScript
- **スタイリング**: Tailwind CSS v4 + shadcn/ui
- **ランタイム/ビルド**: Bun
- **AI SDK**: Claude Agent SDK (Anthropic)
- **接続方式**: Claude Max/Pro OAuth / Anthropic API キー / LiteLLM Proxy URL

## 主な参考資料

- [Craft Agents OSS](https://github.com/lukilabs/craft-agents-oss) - Electron + React + Claude Agent SDK
- Augment Intent - マルチエージェントオーケストレーション
- Conductor - 並列ワークスペース、Diff Viewer
