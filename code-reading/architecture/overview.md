# Vite DevTools アーキテクチャ概要

このドキュメントは、Vite DevTools（v0.0.0-alpha.19）の全体アーキテクチャを図解します。

## 全体構成図

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Vite DevTools                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────┐  │
│  │   @vitejs/devtools  │    │ @vitejs/devtools-kit│    │@vitejs/devtools │  │
│  │      (core)         │    │       (kit)         │    │     -rpc        │  │
│  │   packages/core     │    │   packages/kit      │    │  packages/rpc   │  │
│  └──────────┬──────────┘    └──────────┬──────────┘    └────────┬────────┘  │
│             │                          │                        │           │
│             └──────────────────────────┼────────────────────────┘           │
│                                        │                                     │
│                          ┌─────────────▼─────────────┐                      │
│                          │  @vitejs/devtools-vite   │                      │
│                          │      packages/vite        │                      │
│                          │    (Nuxt UI + Plugin)     │                      │
│                          └───────────────────────────┘                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## パッケージ依存関係

```
                    ┌──────────────┐
                    │  devtools    │
                    │   (core)     │
                    └──────┬───────┘
                           │ uses
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │   kit    │ │   rpc    │ │  vite    │
        │(utils/   │ │(birpc    │ │(UI +     │
        │ types)   │ │ wrapper) │ │ Plugin)  │
        └──────────┘ └──────────┘ └────┬─────┘
                                       │ uses
                                       ▼
                                 ┌──────────┐
                                 │   kit    │
                                 │   rpc    │
                                 └──────────┘
```

## データフロー

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Build Process                                     │
│                                                                              │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐        │
│  │   Vite +     │ build   │  @rolldown/  │  log    │  .rolldown/  │        │
│  │  Rolldown    │────────▶│    debug     │────────▶│   directory  │        │
│  │              │         │   plugin     │         │              │        │
│  └──────────────┘         └──────────────┘         └──────┬───────┘        │
│                                                           │                 │
└───────────────────────────────────────────────────────────┼─────────────────┘
                                                            │
                                                            │ read
                                                            ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          DevTools Server                                     │
│                                                                              │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐        │
│  │   Logs       │ parse   │   Events     │ process │    RPC       │        │
│  │  Manager     │────────▶│   Reader     │────────▶│  Functions   │        │
│  │              │         │              │         │              │        │
│  └──────────────┘         └──────────────┘         └──────┬───────┘        │
│                                                           │                 │
└───────────────────────────────────────────────────────────┼─────────────────┘
                                                            │
                                                            │ WebSocket (birpc)
                                                            ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          DevTools Client (UI)                                │
│                                                                              │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐        │
│  │   RPC        │ fetch   │    State     │ render  │    Vue       │        │
│  │  Client      │────────▶│   Store      │────────▶│ Components   │        │
│  │              │         │              │         │              │        │
│  └──────────────┘         └──────────────┘         └──────────────┘        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## コンポーネント詳細

### 1. packages/core（@vitejs/devtools）

```
packages/core/
├── src/
│   ├── node/                      # Node.js サーバーサイド
│   │   ├── cli.ts                 # CLI エントリーポイント
│   │   ├── cli-commands.ts        # CLI コマンド定義
│   │   ├── context.ts             # DevToolsContext
│   │   ├── server.ts              # HTTP/WS サーバー
│   │   ├── ws.ts                  # WebSocket管理
│   │   ├── standalone.ts          # スタンドアロンモード
│   │   │
│   │   ├── host-docks.ts          # ドック機能ホスト
│   │   ├── host-functions.ts      # RPC関数ホスト
│   │   ├── host-terminals.ts      # ターミナルホスト [NEW]
│   │   ├── host-views.ts          # ビューホスト
│   │   │
│   │   ├── plugins/               # Viteプラグイン
│   │   │   ├── index.ts
│   │   │   └── server.ts
│   │   │
│   │   └── rpc/                   # RPC関数定義
│   │       ├── internal/          # 内部API [NEW]
│   │       │   ├── docks-list.ts
│   │       │   ├── docks-on-launch.ts
│   │       │   ├── rpc-server-list.ts
│   │       │   ├── terminals-list.ts
│   │       │   └── terminals-read.ts
│   │       └── public/            # 公開API [NEW]
│   │           ├── open-in-editor.ts
│   │           └── open-in-finder.ts
│   │
│   └── client/                    # クライアントサイド
│       ├── inject/                # スクリプト注入
│       ├── standalone/            # スタンドアロンUI
│       └── webcomponents/         # Web Components
│           ├── components/        # UIコンポーネント
│           │   ├── Dock.vue
│           │   ├── DockEntry.vue      [NEW]
│           │   ├── DockIcon.vue       [NEW]
│           │   ├── DockPanel.vue
│           │   ├── FloatingTooltip.vue [NEW]
│           │   ├── ViewBuiltinTerminals.vue    [NEW]
│           │   ├── ViewBuiltinTerminalPanel.vue [NEW]
│           │   ├── ViewCustomRenderer.vue       [NEW]
│           │   ├── ViewLauncher.vue   [NEW]
│           │   └── icons/
│           │       ├── VitePlus.vue   [NEW]
│           │       └── VitePlusCore.vue [NEW]
│           │
│           ├── state/             # 状態管理 [NEW]
│           │   ├── context.ts
│           │   ├── docks.ts
│           │   ├── floating-tooltip.ts
│           │   ├── setup-script.ts
│           │   └── terminals.ts
│           │
│           └── utils/
│               └── PersistedDomViewsManager.ts [NEW]
```

### 2. packages/kit（@vitejs/devtools-kit）

```
packages/kit/
├── src/
│   ├── index.ts                   # メインエクスポート
│   │
│   ├── client/                    # クライアントユーティリティ [REFACTORED]
│   │   ├── index.ts
│   │   ├── client-script.ts       [NEW]
│   │   ├── docks.ts               [NEW]
│   │   └── rpc.ts                 [NEW]
│   │
│   ├── types/                     # 型定義
│   │   ├── index.ts
│   │   ├── docks.ts               [NEW]
│   │   ├── events.ts              [NEW]
│   │   ├── rpc.ts
│   │   ├── terminals.ts           [NEW]
│   │   ├── utils.ts
│   │   └── vite-plugin.ts
│   │
│   └── utils/                     # ユーティリティ
│       ├── define.ts
│       └── events.ts              [NEW]
```

### 3. packages/vite（@vitejs/devtools-vite）

```
packages/vite/
├── src/
│   ├── app/                       # Nuxt UIアプリケーション
│   │   ├── components/
│   │   │   ├── assets/
│   │   │   │   └── BaseInfo.vue   [NEW]
│   │   │   ├── chunks/
│   │   │   │   ├── BaseInfo.vue   [NEW]
│   │   │   │   ├── FlatList.vue   [NEW]
│   │   │   │   ├── Graph.vue
│   │   │   │   └── Imports.vue    [NEW]
│   │   │   ├── data/
│   │   │   │   ├── PathSelector.vue     [NEW]
│   │   │   │   ├── PathSelectorItem.vue [NEW]
│   │   │   │   └── ...
│   │   │   └── display/
│   │   │       └── ExpandableContainer.vue [NEW]
│   │   │
│   │   ├── composables/
│   │   │   ├── graph-path-selector.ts  [NEW]
│   │   │   ├── moduleGraph.ts
│   │   │   └── rpc.ts
│   │   │
│   │   └── pages/
│   │       └── session/
│   │           └── [session]/
│   │               ├── chunks.vue     [UPDATED]
│   │               └── graph/
│   │                   └── index.vue  [UPDATED]
│   │
│   ├── node/                      # Viteプラグイン
│   │   ├── plugin.ts
│   │   ├── rolldown/
│   │   │   ├── events-manager.ts
│   │   │   └── logs-manager.ts
│   │   ├── rpc/
│   │   │   └── functions/
│   │   └── utils/
│   │       └── chunk.ts           [NEW]
│   │
│   └── shared/
│       └── types/
│           └── data.ts
```

## WebSocket RPC 通信

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         WebSocket RPC Architecture                           │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                          Server (Node.js)                            │    │
│  │                                                                      │    │
│  │  ┌──────────────────────────────────────────────────────────────┐   │    │
│  │  │                    RpcFunctionsHost                          │   │    │
│  │  │                                                              │   │    │
│  │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐            │   │    │
│  │  │  │   static   │  │   query    │  │   action   │            │   │    │
│  │  │  │  functions │  │  functions │  │  functions │            │   │    │
│  │  │  │            │  │            │  │            │            │   │    │
│  │  │  │ get-payload│  │list-session│  │open-editor │            │   │    │
│  │  │  │            │  │get-module  │  │open-finder │            │   │    │
│  │  │  └────────────┘  └────────────┘  └────────────┘            │   │    │
│  │  │                                                              │   │    │
│  │  └───────────────────────────────┬──────────────────────────────┘   │    │
│  │                                  │                                   │    │
│  └──────────────────────────────────┼───────────────────────────────────┘    │
│                                     │                                        │
│                                     │ birpc (WebSocket)                      │
│                                     │ Port: 7812 (default)                   │
│                                     │                                        │
│  ┌──────────────────────────────────┼───────────────────────────────────┐    │
│  │                                  │                                   │    │
│  │  ┌───────────────────────────────▼──────────────────────────────┐   │    │
│  │  │                    RPC Client                                │   │    │
│  │  │                                                              │   │    │
│  │  │  const rpc = useRpc()                                       │   │    │
│  │  │  const data = await rpc.value['vite:rolldown:list-sessions']│   │    │
│  │  │                                                              │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  │                                                                      │    │
│  │                          Client (Browser)                            │    │
│  │                                                                      │    │
│  └──────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## RPC関数カテゴリ

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RPC Functions                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────┐                                                    │
│  │      Core RPC       │                                                    │
│  │  (packages/core)    │                                                    │
│  ├─────────────────────┤                                                    │
│  │ internal/           │◀─── 内部専用                                       │
│  │  ├ docks-list       │                                                    │
│  │  ├ docks-on-launch  │                                                    │
│  │  ├ rpc-server-list  │                                                    │
│  │  ├ terminals-list   │                                                    │
│  │  └ terminals-read   │                                                    │
│  │                     │                                                    │
│  │ public/             │◀─── 公開API                                        │
│  │  ├ open-in-editor   │                                                    │
│  │  └ open-in-finder   │                                                    │
│  └─────────────────────┘                                                    │
│                                                                              │
│  ┌─────────────────────┐                                                    │
│  │      Vite RPC       │                                                    │
│  │  (packages/vite)    │                                                    │
│  ├─────────────────────┤                                                    │
│  │ rolldown-*          │◀─── Rolldown統合                                   │
│  │  ├ list-sessions    │                                                    │
│  │  ├ get-session-*    │                                                    │
│  │  ├ get-module-*     │                                                    │
│  │  ├ get-chunk-*      │                                                    │
│  │  ├ get-asset-*      │                                                    │
│  │  └ get-package-*    │                                                    │
│  └─────────────────────┘                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 起動モード

### スタンドアロンモード

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Standalone Mode                                         │
│                                                                              │
│                         $ vite-devtools                                      │
│                               │                                              │
│                               ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                        DevTools Server                                │   │
│  │                                                                       │   │
│  │  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐  │   │
│  │  │  HTTP Server    │    │   WS Server     │    │   Static Files  │  │   │
│  │  │  Port: 9999     │    │   Port: 7812    │    │   /.devtools/   │  │   │
│  │  └─────────────────┘    └─────────────────┘    └─────────────────┘  │   │
│  │                                                                       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│                    http://localhost:9999                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Viteプラグインモード

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      Vite Plugin Mode                                        │
│                                                                              │
│                           $ vite build                                       │
│                               │                                              │
│                               ▼                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                         Vite Server                                   │   │
│  │                                                                       │   │
│  │  ┌─────────────────────────────────────────────────────────────┐    │   │
│  │  │                  DevTools Plugin                             │    │   │
│  │  │                                                              │    │   │
│  │  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │    │   │
│  │  │  │ configResolved│    │transformIndex│    │ configureServer│  │    │   │
│  │  │  │    hook      │    │    hook      │    │     hook     │  │    │   │
│  │  │  └──────────────┘    └──────────────┘    └──────────────┘  │    │   │
│  │  │                                                              │    │   │
│  │  └──────────────────────────────────────────────────────────────┘    │   │
│  │                                                                       │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                               │                                              │
│                               ▼                                              │
│                    http://localhost:5173/.devtools/                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 技術スタック

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Technology Stack                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Frontend                                                                    │
│  ├── Vue 3                   # UIフレームワーク                              │
│  ├── Nuxt 4                  # メタフレームワーク (packages/vite)            │
│  ├── UnoCSS                  # CSSフレームワーク                             │
│  ├── VueUse                  # Vue Composition Utilities                    │
│  ├── CodeMirror              # コードエディタ                                │
│  └── D3.js / ECharts         # データ可視化                                  │
│                                                                              │
│  Backend                                                                     │
│  ├── Node.js                 # ランタイム                                    │
│  ├── Vite / Rolldown         # ビルドツール                                  │
│  ├── birpc                   # 双方向RPC                                     │
│  └── ws                      # WebSocket                                     │
│                                                                              │
│  Build                                                                       │
│  ├── tsdown                  # TypeScriptコンパイラ                          │
│  ├── pnpm                    # パッケージマネージャー                         │
│  └── Vitest                  # テストフレームワーク                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 更新履歴

- 2024-12: v0.0.0-alpha.19対応
  - ターミナル機能追加
  - RPC関数の配置変更（internal/public分離）
  - 新しいUIコンポーネント追加
  - イベントシステム導入
