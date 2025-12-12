# Vite DevTools 処理シーケンス図

## 概要

このディレクトリには、Vite DevToolsの代表的なユースケースの処理フローをMermaidのシーケンス図で可視化したドキュメントが含まれています。

## シーケンス図一覧

### 1. スタンドアロンサーバー起動

**ファイル**: [01-standalone-server-startup.md](./01-standalone-server-startup.md)

**概要**: `vite-devtools` CLIコマンドを実行してスタンドアロンDevToolsサーバーを起動するフロー。

**エントリポイント**: `packages/core/src/node/cli.ts`

**主要な処理**:
- CLI引数解析（cac）
- Vite設定読み込み
- DevToolsコンテキスト作成
- WebSocketサーバー起動（ポート7812）
- HTTPサーバー起動（ポート9999）
- ブラウザ起動

**キーコンポーネント**:
- cac（CLIフレームワーク）
- h3（HTTPフレームワーク）
- ws + birpc（WebSocket RPC）
- open（ブラウザ起動）

---

### 2. Viteプラグイン統合

**ファイル**: [02-vite-plugin-integration.md](./02-vite-plugin-integration.md)

**概要**: ViteプロジェクトにDevToolsをプラグインとして統合し、開発サーバー起動時にDevToolsを自動的に有効化するフロー。

**エントリポイント**: `vite.config.ts` の `plugins: [DevTools()]`

**主要な処理**:
- Viteプラグイン読み込み
- DevToolsInjection()（クライアントスクリプト注入）
- DevToolsServer()（サーバー機能）
- DevToolsViteUI()（UI統合）
- Viteミドルウェア登録（`/.devtools/`）

**キーコンポーネント**:
- Vite Dev Server
- DevToolsContext
- h3 Middleware
- WebSocket Server

**URL**:
- DevTools UI: `http://localhost:5173/.devtools/`
- Vite UI: `http://localhost:5173/.devtools-vite/`

---

### 3. WebSocket RPC接続確立

**ファイル**: [03-websocket-rpc-connection.md](./03-websocket-rpc-connection.md)

**概要**: DevTools UIからサーバーへのWebSocket RPC接続を確立し、クライアント・サーバー間の通信チャネルを構築するフロー。

**エントリポイント**:
- クライアント: `packages/vite/src/app/composables/rpc.ts` の `connect()`
- サーバー: `packages/core/src/node/ws.ts` の `createWsServer()`

**主要な処理**:
- 接続メタデータ取得（`/.devtools/.vdt-connection.json`）
- WebSocket URL構築
- WebSocketプリセット作成
- RPCクライアント作成（birpc）
- RPC関数バインディング

**キーコンポーネント**:
- birpc（双方向RPC）
- WebSocket API（クライアント）
- ws（サーバー）

**WebSocket URL**: `ws://localhost:7812`

---

### 4. データ取得RPC呼び出し

**ファイル**: [04-rpc-data-fetch.md](./04-rpc-data-fetch.md)

**概要**: UIからWebSocket RPC経由でサーバーのデータを取得する処理フロー。セッション一覧取得を例に説明。

**エントリポイント**:
- クライアント: UI Component
- サーバー: `packages/vite/src/node/rpc/functions/rolldown-list-sessions.ts`

**主要な処理**:
- RPC関数呼び出し（`rpc.value['vite:rolldown:list-sessions']()`）
- WebSocketメッセージ送信
- RPCハンドラ実行
- RolldownLogsManager呼び出し
- ファイルシステムから`.rolldown/`ディレクトリ読み取り
- 結果をWebSocket経由で返却

**キーコンポーネント**:
- birpc（RPC通信）
- RolldownLogsManager（ログ管理）
- File System（`.rolldown/`）

**RPC関数の例**:
- `vite:rolldown:list-sessions` - セッション一覧
- `vite:rolldown:get-module-info` - モジュール詳細
- `vite:core:open-in-editor` - エディタを開く

---

### 5. ビルドログ収集

**ファイル**: [05-build-log-collection.md](./05-build-log-collection.md)

**概要**: Viteビルド実行時に、Rolldownプラグインからのイベントを収集し、`.rolldown/`ディレクトリにログとして保存する処理フロー。

**エントリポイント**: `vite build` コマンド

**主要な処理**:
- Rolldownビルド実行
- @rolldown/debugプラグインがイベント発行
- RolldownEventsManagerがイベント処理
- ビルドメトリクス計算（parse_time, transform_time）
- RolldownLogsManagerがログ書き込み
- `.rolldown/session-xxx/`ディレクトリ作成
- `rolldown.log`と`meta.json`を保存

**キーコンポーネント**:
- Rolldown（バンドラー）
- @rolldown/debug（デバッグプラグイン）
- RolldownEventsManager（イベント処理）
- RolldownLogsManager（ログ書き込み）

**出力ファイル**:
```
.rolldown/session-xxx/
  ├── rolldown.log    (イベントログ)
  └── meta.json       (ビルドメタデータ)
```

---

## 全体アーキテクチャの理解

### データフロー

```
1. ビルド実行
   vite build
   ↓
   Rolldown + @rolldown/debug
   ↓
   RolldownEventsManager
   ↓
   .rolldown/session-xxx/
     ├── rolldown.log
     └── meta.json

2. サーバー起動
   vite-devtools
   ↓
   DevToolsContext作成
   ↓
   WebSocketサーバー起動 (ポート7812)
   ↓
   HTTPサーバー起動 (ポート9999)

3. クライアント接続
   ブラウザでUIアクセス
   ↓
   接続メタデータ取得
   ↓
   WebSocket接続確立
   ↓
   RPC関数バインディング

4. データ表示
   UI Component
   ↓
   RPC呼び出し
   ↓
   WebSocket経由
   ↓
   RPCハンドラ実行
   ↓
   .rolldown/ディレクトリ読み取り
   ↓
   結果を返却
   ↓
   UIレンダリング
```

### コンポーネント構成

```
┌─────────────────────────────────────┐
│         DevTools UI (Nuxt)          │
│  ┌──────────────────────────────┐   │
│  │  Vue Components              │   │
│  │  - SessionList               │   │
│  │  - ModuleGraph               │   │
│  │  - PluginAnalysis            │   │
│  └──────────────────────────────┘   │
│              ↓ RPC (birpc)          │
└─────────────────────────────────────┘
                 ↓
         WebSocket (ws)
                 ↓
┌─────────────────────────────────────┐
│       DevTools Server (Node.js)     │
│  ┌──────────────────────────────┐   │
│  │  RPC Functions               │   │
│  │  - list-sessions             │   │
│  │  - get-module-info           │   │
│  │  - get-plugin-details        │   │
│  └──────────────────────────────┘   │
│              ↓                      │
│  ┌──────────────────────────────┐   │
│  │  RolldownLogsManager         │   │
│  │  - read/write .rolldown/     │   │
│  └──────────────────────────────┘   │
└─────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│      File System (.rolldown/)       │
│  session-xxx/                       │
│    ├── rolldown.log                 │
│    └── meta.json                    │
└─────────────────────────────────────┘
```

## シーケンス図の読み方

### Mermaid記法

すべてのシーケンス図はMermaidのsequenceDiagram記法で書かれています。

**基本要素**:
- `participant`: コンポーネント
- `->`: 同期呼び出し
- `->>`: 非同期呼び出し
- `-->>`: 返却
- `activate/deactivate`: ライフライン
- `Note over`: ノート
- `loop`: ループ
- `alt/opt`: 条件分岐

### 表示方法

1. **GitHub**: GitHub上でMarkdownファイルを開くと自動的にレンダリングされます
2. **VS Code**: Mermaid Preview拡張機能を使用
3. **Mermaid Live Editor**: https://mermaid.live/ にコピー&ペースト

## 関連ドキュメント

### code-reading/docs/

プロジェクトの詳細ドキュメント：

- **features-overview.md**: 利用可能な全機能の一覧
- **plugin-development-guide.md**: プラグイン開発ガイド
- **typescript-configuration.md**: TypeScript設定の詳細
- **eslint-configuration.md**: ESLint設定の詳細
- **cli-commands-evaluation.md**: CLIコマンドの実装状況
- **upstream-branch-investigation.md**: fork元の調査結果

### パッケージ別ドキュメント

- **packages/core/**: DevToolsコア機能
  - `src/node/cli.ts`: CLIエントリポイント
  - `src/node/context.ts`: DevToolsコンテキスト
  - `src/node/ws.ts`: WebSocketサーバー
  - `src/node/plugins/`: Viteプラグイン

- **packages/kit/**: APIライブラリ
  - `src/types/`: 型定義
  - `src/utils/rpc.ts`: `defineRpcFunction`
  - `src/client/`: クライアントAPI

- **packages/vite/**: Vite統合
  - `src/node/rpc/functions/`: RPC関数実装
  - `src/node/rolldown/`: Rolldown統合
  - `src/app/`: Nuxt UIアプリ

- **packages/rpc/**: birpc実装
  - `src/presets/ws/`: WebSocketプリセット

## 調査方法

このシーケンス図は以下のMCPツールを使用して作成されました：

1. **sequential-thinking MCP**: ユースケースのピックアップとタスク分解
2. **serena MCP**: コードベースの調査とシンボル検索
3. **context7 MCP**: 外部ライブラリ情報の取得（birpc, ws, h3等）

調査手順：
1. ユースケースの特定
2. エントリポイントの特定
3. 処理フローの追跡
4. コンポーネント間の相互作用の理解
5. Mermaidシーケンス図の作成

## 貢献

このドキュメントに追加のユースケースやシーケンス図を追加したい場合：

1. 新しいユースケースを特定
2. エントリポイントと処理フローを調査
3. Mermaidシーケンス図を作成
4. 詳細説明セクションを追加
5. このREADMEを更新

## ライセンス

このドキュメントは、Vite DevToolsプロジェクトのMITライセンスに従います。
