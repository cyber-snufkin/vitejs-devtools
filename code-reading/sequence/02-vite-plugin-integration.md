# ユースケース2: Viteプラグイン統合

## 概要

ViteプロジェクトにDevToolsをプラグインとして統合し、開発サーバー起動時にDevToolsを自動的に有効化するフロー。

## エントリポイント

- **設定**: `vite.config.ts` の `plugins: [DevTools()]`
- **ファイル**: `packages/core/src/node/plugins/index.ts`
- **コマンド**: `vite dev` または `pnpm dev`

## 主要コンポーネント

- **Vite Dev Server**: Vite開発サーバー
- **DevTools() Plugin**: DevToolsプラグインファクトリ
- **DevToolsInjection**: クライアント側スクリプト注入
- **DevToolsServer**: DevToolsサーバー機能
- **DevToolsViteUI**: Vite統合UI（オプション）
- **WebSocket Server**: RPCサーバー
- **h3 Middleware**: DevToolsミドルウェア

## vite.config.ts での設定

```typescript
import { defineConfig } from 'vite'
import { DevTools } from '@vitejs/devtools'

export default defineConfig({
  plugins: [
    DevTools({
      builtinDevTools: true  // Vite統合UIを有効化（デフォルト: true）
    }),
  ],
})
```

## 処理シーケンス

```mermaid
sequenceDiagram
    actor Developer
    participant ViteCLI as Vite CLI
    participant ViteServer as Vite Dev Server
    participant DevToolsPlugin as DevTools()<br/>Plugin Factory
    participant InjectionPlugin as DevToolsInjection<br/>Plugin
    participant ServerPlugin as DevToolsServer<br/>Plugin
    participant UIPlugin as DevToolsViteUI<br/>Plugin
    participant Context as DevToolsContext<br/>Factory
    participant Middleware as createDevTools<br/>Middleware
    participant WsServer as WebSocket Server<br/>(birpc)
    participant H3App as h3 App<br/>(middleware)

    Developer->>ViteCLI: $ vite dev
    activate ViteCLI

    ViteCLI->>ViteCLI: load vite.config.ts
    Note over ViteCLI: plugins配列を読み込み

    ViteCLI->>DevToolsPlugin: DevTools({ builtinDevTools: true })
    activate DevToolsPlugin

    Note over DevToolsPlugin: プラグインファクトリ実行

    DevToolsPlugin->>InjectionPlugin: DevToolsInjection()
    activate InjectionPlugin
    InjectionPlugin-->>DevToolsPlugin: Plugin { name: 'vite:devtools:injection',<br/>enforce: 'pre' }
    deactivate InjectionPlugin

    DevToolsPlugin->>ServerPlugin: DevToolsServer()
    activate ServerPlugin
    ServerPlugin-->>DevToolsPlugin: Plugin { name: 'vite:devtools:server',<br/>enforce: 'post', apply: 'serve' }
    deactivate ServerPlugin

    opt builtinDevTools === true
        DevToolsPlugin->>UIPlugin: DevToolsViteUI()
        activate UIPlugin
        UIPlugin-->>DevToolsPlugin: Plugin { name: 'vite:devtools:vite-ui',<br/>devtools: { setup } }
        deactivate UIPlugin
    end

    DevToolsPlugin-->>ViteCLI: [InjectionPlugin, ServerPlugin, UIPlugin]
    deactivate DevToolsPlugin

    ViteCLI->>ViteServer: createServer({ plugins: [...] })
    activate ViteServer

    Note over ViteServer: プラグインを読み込み<br/>enforce順にソート:<br/>pre → normal → post

    ViteServer->>ServerPlugin: configureServer(viteDevServer)
    activate ServerPlugin

    ServerPlugin->>Context: createDevToolsContext(<br/>  viteDevServer.config,<br/>  viteDevServer<br/>)
    activate Context

    Note over Context: DevToolsNodeContext作成<br/>mode: 'dev'

    Context->>Context: new RpcFunctionsHost(context)
    Context->>Context: new DevToolsDockHost(context)
    Context->>Context: new DevToolsViewHost(context)

    loop 組み込みRPC関数
        Context->>Context: rpcHost.register(builtinRpcFunction)
    end

    loop Viteプラグイン（devtoolsプロパティ有）
        Context->>UIPlugin: plugin.devtools.setup(context)
        activate UIPlugin
        Note over UIPlugin: RPC関数登録:<br/>vite:rolldown:list-sessions<br/>vite:rolldown:get-module-info<br/>など15個以上
        UIPlugin->>Context: ctx.rpc.register(rpcFunction)
        Note over UIPlugin: UIタブ登録
        UIPlugin->>Context: ctx.docks.register({<br/>  id: 'vite',<br/>  title: 'Vite',<br/>  type: 'iframe',<br/>  url: '/.devtools-vite/'<br/>})
        Note over UIPlugin: 静的ファイルホスト
        UIPlugin->>Context: ctx.views.hostStatic(<br/>  '/.devtools-vite',<br/>  clientPublicDir<br/>)
        UIPlugin-->>Context: setup完了
        deactivate UIPlugin
    end

    Context-->>ServerPlugin: DevToolsNodeContext
    deactivate Context

    ServerPlugin->>Middleware: createDevToolsMiddleware({<br/>  cwd,<br/>  context<br/>})
    activate Middleware

    Middleware->>H3App: createApp()
    activate H3App
    H3App-->>Middleware: h3 app
    deactivate H3App

    Middleware->>WsServer: createWsServer({ cwd, context })
    activate WsServer

    Note over WsServer: WebSocketサーバー起動<br/>ポート: 7812

    WsServer->>WsServer: createWsRpcPreset({ port, ... })
    WsServer->>WsServer: createRpcServer(<br/>  rpcHost.functions,<br/>  { preset, ... }<br/>)

    WsServer-->>Middleware: { rpc, getMetadata }
    deactivate WsServer

    Middleware->>H3App: app.use('/.vdt-connection.json',<br/>  eventHandler(async () => getMetadata()))
    activate H3App
    Note over H3App: 接続メタデータエンドポイント登録
    deactivate H3App

    Middleware->>H3App: app.use(sirv(dirClientStandalone))
    activate H3App
    Note over H3App: 静的ファイルサーブ設定
    deactivate H3App

    Middleware-->>ServerPlugin: { h3: app, middleware, rpc }
    deactivate Middleware

    ServerPlugin->>ViteServer: viteDevServer.middlewares.use(<br/>  '/.devtools/',<br/>  middleware<br/>)
    Note over ViteServer: Viteミドルウェアに登録<br/>パス: /.devtools/*

    ServerPlugin-->>ViteServer: configureServer完了
    deactivate ServerPlugin

    ViteServer->>ViteServer: server.listen(port, host)
    Note over ViteServer: 開発サーバー起動完了<br/>通常ポート: 5173

    ViteServer-->>ViteCLI: サーバー起動完了
    deactivate ViteServer

    ViteCLI-->>Developer: ✓ Vite Dev Server ready<br/>Local: http://localhost:5173<br/>DevTools: http://localhost:5173/.devtools/
    deactivate ViteCLI

    Note over WsServer,ViteServer: サーバー稼働中<br/>WebSocket: ポート7812<br/>HTTP (Vite): ポート5173<br/>DevTools UI: /.devtools/
```

## 詳細説明

### 1. プラグインファクトリの実行

**実装場所**: `packages/core/src/node/plugins/index.ts:17-32`

```typescript
export function DevTools(options: DevToolsOptions = {}): Plugin[] {
  const { builtinDevTools = true } = options

  const plugins = [
    DevToolsInjection(),
    DevToolsServer(),
  ]

  if (builtinDevTools) {
    plugins.push(DevToolsViteUI())
  }

  return plugins
}
```

**返却されるプラグイン**:

1. **DevToolsInjection()**: クライアント側スクリプト注入
   - `enforce: 'pre'` - 最初に実行
   - 役割: HTMLにDevToolsクライアントスクリプトを注入

2. **DevToolsServer()**: DevToolsサーバー機能
   - `enforce: 'post'` - 最後に実行
   - `apply: 'serve'` - 開発サーバーのみ
   - 役割: WebSocketサーバーとミドルウェアのセットアップ

3. **DevToolsViteUI()** (オプション、デフォルト有効):
   - 役割: Vite統合UIの提供
   - RPC関数の登録、UIタブの登録

### 2. DevToolsServerの初期化

**実装場所**: `packages/core/src/node/plugins/server.ts:8-22`

```typescript
export function DevToolsServer(): Plugin {
  return {
    name: 'vite:devtools:server',
    enforce: 'post',
    apply: 'serve',
    async configureServer(viteDevServer) {
      const context = await createDevToolsContext(
        viteDevServer.config,
        viteDevServer
      )
      const { middleware } = await createDevToolsMiddleware({
        cwd: viteDevServer.config.root,
        context,
      })
      viteDevServer.middlewares.use('/.devtools/', middleware)
    },
  }
}
```

**処理内容**:
1. **DevToolsコンテキスト作成**: `createDevToolsContext()`
2. **ミドルウェア作成**: `createDevToolsMiddleware()`
3. **Viteミドルウェアに登録**: `/.devtools/` パスで登録

### 3. DevToolsミドルウェアの作成

**実装場所**: `packages/core/src/node/server.ts:6-26`

```typescript
export async function createDevToolsMiddleware(
  options: CreateWsServerOptions
) {
  const app = createApp()  // h3アプリ作成

  const { rpc, getMetadata } = await createWsServer(options)

  // 接続メタデータエンドポイント
  app.use('/.vdt-connection.json', eventHandler(async (event) => {
    event.node.res.setHeader('Content-Type', 'application/json')
    return event.node.res.end(JSON.stringify(await getMetadata()))
  }))

  // 静的ファイルサーブ
  app.use(fromNodeMiddleware(sirv(dirClientStandalone, {
    dev: true,
    single: true,
  })))

  return { h3: app, middleware: toNodeListener(app), rpc }
}
```

**作成されるエンドポイント**:

1. **`/.devtools/.vdt-connection.json`**: 接続メタデータ
   - 返却データ例:
     ```json
     {
       "backend": "websocket",
       "websocket": 7812
     }
     ```
   - クライアントがWebSocket接続情報を取得するために使用

2. **`/.devtools/*`**: 静的ファイル
   - DevTools UIの静的ファイル（HTML/CSS/JS）
   - sirv（静的ファイルサーバー）で提供
   - `dirClientStandalone`: `packages/core/src/client/standalone/dist`

### 4. DevToolsViteUIのセットアップ

**実装場所**: `packages/vite/src/node/plugin.ts:5-31`

```typescript
export function DevToolsViteUI(): PluginWithDevTools {
  return {
    name: 'vite:devtools:vite-ui',
    devtools: {
      setup(ctx) {
        // RPC関数を登録
        for (const fn of rpcFunctions) {
          ctx.rpc.register(fn)
        }

        // 静的ファイルをホスト
        ctx.views.hostStatic('/.devtools-vite', clientPublicDir)

        // UIタブを登録
        ctx.docks.register({
          id: 'vite',
          title: 'Vite',
          icon: 'https://vite.dev/logo.svg',
          type: 'iframe',
          url: '/.devtools-vite/',
        })
      }
    }
  }
}
```

**登録されるRPC関数** (`rpcFunctions`配列):
- `vite:get-payload`
- `vite:rolldown:list-sessions`
- `vite:rolldown:get-session-summary`
- `vite:rolldown:get-module-info`
- `vite:rolldown:get-module-transforms`
- `vite:rolldown:get-chunks-graph`
- `vite:rolldown:get-assets-list`
- など15個以上

**登録されるUIタブ**:
- ID: `vite`
- タイトル: `Vite`
- URL: `/.devtools-vite/`
- タイプ: `iframe`

### 5. Viteミドルウェアへの登録

```typescript
viteDevServer.middlewares.use('/.devtools/', middleware)
```

**動作**:
- Viteの開発サーバーのミドルウェアスタックに追加
- パス `/.devtools/*` へのリクエストをDevToolsミドルウェアで処理
- 例:
  - `http://localhost:5173/.devtools/` → DevTools UI
  - `http://localhost:5173/.devtools/.vdt-connection.json` → 接続メタデータ
  - `http://localhost:5173/.devtools-vite/` → Vite統合UI

## サーバー稼働状態

Vite開発サーバー起動後、以下のエンドポイントが利用可能：

### Vite Dev Server（ポート5173）
- **URL**: `http://localhost:5173/`
- **用途**: アプリケーションの開発サーバー

### DevTools UI（Viteミドルウェア経由）
- **URL**: `http://localhost:5173/.devtools/`
- **用途**: DevToolsのスタンドアロンUI

### Vite統合UI（Viteミドルウェア経由）
- **URL**: `http://localhost:5173/.devtools-vite/`
- **用途**: Vite統合のDevTools UI（Nuxt製）

### 接続メタデータ
- **URL**: `http://localhost:5173/.devtools/.vdt-connection.json`
- **用途**: WebSocket接続情報の提供

### WebSocketサーバー（ポート7812）
- **URL**: `ws://localhost:7812`
- **用途**: RPC通信

## スタンドアロンサーバーとの違い

| 項目 | スタンドアロン | Viteプラグイン統合 |
|------|---------------|-------------------|
| 起動コマンド | `vite-devtools` | `vite dev` |
| HTTPサーバー | 独立（ポート9999） | Viteに統合（ポート5173） |
| WebSocketサーバー | ポート7812 | ポート7812（同じ） |
| UI URL | `http://localhost:9999/` | `http://localhost:5173/.devtools/` |
| Viteサーバー | 不要 | 必須 |
| 使用シーン | ビルド後の分析 | 開発中の分析 |

## コンソール出力例

```
VITE v6.0.0  ready in 234 ms

  ➜  Local:   http://localhost:5173/
  ➜  DevTools: http://localhost:5173/.devtools/

✓ Websocket client ready at ws://localhost:7812
```

## 関連ファイル

- `packages/core/src/node/plugins/index.ts` - プラグインファクトリ
- `packages/core/src/node/plugins/server.ts` - DevToolsServerプラグイン
- `packages/core/src/node/plugins/injection.ts` - DevToolsInjectionプラグイン
- `packages/core/src/node/server.ts` - DevToolsミドルウェア作成
- `packages/core/src/node/context.ts` - DevToolsコンテキスト作成
- `packages/vite/src/node/plugin.ts` - DevToolsViteUIプラグイン

## 依存ライブラリ

- **vite**: Vite開発サーバー
- **h3**: HTTPフレームワーク（ミドルウェア）
- **sirv**: 静的ファイルサーバー
- **ws**: WebSocketサーバー
- **birpc**: 双方向RPC
- **get-port-please**: ポート検索

## 注意事項

### 開発モードでの制限

現在（v0.0.0-alpha.6）、開発モード（`vite dev`）では以下の制限があります：

- ✅ WebSocketサーバーは起動する
- ✅ RPCエンドポイントは利用可能
- ✅ UIは表示される
- ❌ Rolldownビルドデータは開発モードでは生成されない
- ❌ `.rolldown`ディレクトリは作成されない
- ❌ セッション一覧は空

**推奨**: ビルド後に分析する場合はスタンドアロンサーバーを使用

### apply: 'serve' の意味

```typescript
{
  apply: 'serve'  // 開発サーバーのみで有効
}
```

- `vite dev`: プラグイン有効 ✅
- `vite build`: プラグイン無効 ❌

開発モード専用のため、ビルド時にはDevToolsServerは動作しません。
