# ユースケース1: スタンドアロンサーバー起動

## 概要

`vite-devtools` CLIコマンドを実行してスタンドアロンDevToolsサーバーを起動するフロー。

## エントリポイント

- **コマンド**: `vite-devtools [options]`
- **ファイル**: `packages/core/src/node/cli.ts` (69-109行)
- **実装**: デフォルトコマンドの `.action()` ハンドラ

## 主要コンポーネント

- **CLI**: cac（コマンドライン引数パーサー）
- **Vite**: Vite設定の読み込み
- **DevToolsContext**: DevTools実行コンテキスト
- **WebSocketServer**: RPCサーバー（ポート7812）
- **HTTPServer**: 静的ファイルサーバー（ポート9999）
- **Browser**: デフォルトブラウザ

## 処理シーケンス

```mermaid
sequenceDiagram
    actor User
    participant CLI as CLI<br/>(cac)
    participant ViteConfig as Vite<br/>Config Loader
    participant Context as DevToolsContext<br/>Factory
    participant RpcHost as RpcFunctionsHost
    participant WsServer as WebSocket Server<br/>(ws + birpc)
    participant HttpServer as HTTP Server<br/>(h3 + http)
    participant Browser

    User->>CLI: $ vite-devtools --port 9999
    activate CLI
    Note over CLI: オプション解析<br/>root, config, host, port, open

    CLI->>ViteConfig: loadConfigFromFile(configFile, 'build')
    activate ViteConfig
    ViteConfig-->>CLI: ResolvedConfig
    deactivate ViteConfig

    CLI->>Context: createDevToolsContext(viteConfig)
    activate Context

    Note over Context: DevToolsNodeContext作成<br/>cwd, mode, viteConfig設定

    Context->>RpcHost: new RpcFunctionsHost(context)
    activate RpcHost
    RpcHost-->>Context: rpcHost
    deactivate RpcHost

    Note over Context: DevToolsDockHost作成<br/>DevToolsViewHost作成

    loop 組み込みRPC関数
        Context->>RpcHost: register(builtinRpcFunction)
    end

    loop Viteプラグイン
        Context->>Context: plugin.devtools?.setup(context)
        Note over Context: カスタムRPC関数登録<br/>UIタブ登録
    end

    Context-->>CLI: DevToolsNodeContext
    deactivate Context

    CLI->>WsServer: createWsServer(options)
    activate WsServer

    Note over WsServer: ポート取得: 7812

    WsServer->>WsServer: createWsRpcPreset({<br/>  port,<br/>  onConnected,<br/>  onDisconnected<br/>})

    WsServer->>WsServer: createRpcServer(<br/>  rpcHost.functions,<br/>  { preset, rpcOptions }<br/>)
    Note over WsServer: birpcでRPCサーバー作成

    WsServer-->>CLI: { port, rpc, functions, getMetadata }
    deactivate WsServer

    Note over CLI: h3アプリケーション作成

    CLI->>CLI: app.use('/', eventHandler(async (event) => {<br/>  return await serveStatic(event, { ... })<br/>}))

    CLI->>CLI: app.use(eventHandler((event) => {<br/>  return sendRedirect(event, '/.devtools-vite/')<br/>}))

    CLI->>HttpServer: createServer(toNodeListener(app))
    activate HttpServer

    Note over HttpServer: ポート取得: 9999

    HttpServer->>HttpServer: server.listen(port, host)

    HttpServer-->>CLI: HTTPサーバー起動完了
    deactivate HttpServer

    Note over CLI: コンソール出力:<br/>✓ Vite DevTools started at http://localhost:9999

    opt options.open === true
        CLI->>Browser: open(`http://localhost:${port}`)
        activate Browser
        Note over Browser: デフォルトブラウザで<br/>DevTools UIを開く
        deactivate Browser
    end

    deactivate CLI

    Note over WsServer,HttpServer: サーバー稼働中<br/>WebSocket: ポート7812<br/>HTTP: ポート9999
```

## 詳細説明

### 1. CLI起動とオプション解析

**実装場所**: `packages/core/src/node/cli.ts:69-79`

```typescript
cli
  .command('', 'Start devtools')
  .option('--root <root>', 'Root directory', { default: process.cwd() })
  .option('--config <config>', 'Vite config file')
  .option('--host <host>', 'Host', { default: '127.0.0.1' })
  .option('--port <port>', 'Port', { default: 9999 })
  .option('--open', 'Open browser', { default: true })
  .action(async (options) => { ... })
```

**主なオプション**:
- `--root`: プロジェクトルート（デフォルト: `process.cwd()`）
- `--config`: Vite設定ファイルのパス
- `--host`: ホスト（デフォルト: `127.0.0.1`）
- `--port`: HTTPポート（デフォルト: `9999`）
- `--open`: ブラウザ自動起動（デフォルト: `true`）

### 2. Vite設定の読み込み

**実装場所**: `packages/core/src/node/cli.ts:81-84`

```typescript
const { config } = await loadConfigFromFile(
  { command: 'build', mode: 'production' },
  options.config,
  cwd,
)
```

**ライブラリ**: `vite` の `loadConfigFromFile`

**処理内容**:
- vite.config.tsファイルを読み込み
- ビルドモードで設定を解決
- ResolvedConfigオブジェクトを返す

### 3. DevToolsコンテキストの作成

**実装場所**: `packages/core/src/node/context.ts:10-54`

```typescript
export async function createDevToolsContext(
  viteConfig: ResolvedConfig,
  viteServer?: ViteDevServer,
): Promise<DevToolsNodeContext>
```

**処理内容**:
1. **コンテキストオブジェクト作成**:
   ```typescript
   const context: DevToolsNodeContext = {
     cwd: viteConfig.root,
     viteConfig,
     viteServer,
     mode: 'build',
     rpc: undefined!,
     docks: undefined!,
     views: undefined!,
   }
   ```

2. **ホストオブジェクト作成**:
   ```typescript
   const rpcHost = new RpcFunctionsHost(context)
   const docksHost = new DevToolsDockHost(context)
   const viewsHost = new DevToolsViewHost(context)
   ```

3. **組み込みRPC関数の登録**:
   ```typescript
   for (const fn of builtinRpcFunctions) {
     rpcHost.register(fn)
   }
   ```
   - `vite:core:list-rpc-functions`
   - `vite:core:list-dock-entries`
   - `vite:core:open-in-editor`
   - `vite:core:open-in-finder`

4. **プラグインのセットアップ**:
   ```typescript
   const plugins = viteConfig.plugins.filter(plugin => 'devtools' in plugin)
   for (const plugin of plugins) {
     await plugin.devtools?.setup?.(context)
   }
   ```
   - Viteプラグインの`devtools`プロパティを検出
   - 各プラグインの`setup`関数を実行
   - カスタムRPC関数やUIタブを登録

### 4. WebSocketサーバーの起動

**実装場所**: `packages/core/src/node/ws.ts:17-62`

```typescript
export async function createWsServer(options: CreateWsServerOptions)
```

**処理内容**:

1. **ポート取得**:
   ```typescript
   const port = options.portWebSocket ?? await getPort({ port: 7812, random: true })
   ```
   - デフォルト: 7812
   - 使用中の場合はランダムポート

2. **WebSocketプリセット作成**:
   ```typescript
   const preset = createWsRpcPreset({
     port: port!,
     onConnected: (ws) => {
       wsClients.add(ws)
       console.log('✓ Websocket client connected')
     },
     onDisconnected: (ws) => {
       wsClients.delete(ws)
       console.log('✓ Websocket client disconnected')
     },
   })
   ```

3. **RPCサーバー作成**:
   ```typescript
   const rpc = createRpcServer<any, any>(
     rpcHost.functions,
     { preset, rpcOptions: { onError: ... } }
   )
   ```
   - **ライブラリ**: `birpc`（双方向RPC）
   - 登録されたRPC関数をWebSocket経由で公開

**ライブラリ**:
- `ws`: WebSocketサーバー
- `birpc`: 双方向RPC（@vitejs/devtools-rpc）
- `get-port-please`: 利用可能なポート検索

### 5. HTTPサーバーの起動

**実装場所**: `packages/core/src/node/cli.ts:90-107`

**処理内容**:

1. **h3アプリケーション作成**:
   ```typescript
   const app = createApp()
   ```

2. **静的ファイルサーブ**:
   ```typescript
   app.use('/', eventHandler(async (event) => {
     return await serveStatic(event, {
       getContents: id => readFile(id),
       getMeta: async (id) => { ... }
     })
   }))
   ```
   - DevTools UIの静的ファイルを提供
   - クライアントディレクトリ: `packages/vite/public`

3. **ルートリダイレクト**:
   ```typescript
   app.use(eventHandler((event) => {
     if (event.path === '/')
       return sendRedirect(event, '/.devtools-vite/')
   }))
   ```

4. **HTTPサーバー起動**:
   ```typescript
   const server = createServer(toNodeListener(app))
   server.listen(port, host, async () => { ... })
   ```
   - デフォルトポート: 9999
   - h3をNode.js HTTPサーバーに変換

**ライブラリ**:
- `h3`: 軽量HTTPフレームワーク
- `node:http`: Node.js HTTPサーバー
- `get-port-please`: 利用可能なポート検索

### 6. ブラウザ起動

**実装場所**: `packages/core/src/node/cli.ts:106-107`

```typescript
if (options.open)
  await open(`http://${host === '127.0.0.1' ? 'localhost' : host}:${port}`)
```

**ライブラリ**: `open`（クロスプラットフォームのブラウザ起動）

**動作**:
- デフォルトブラウザでDevTools UIを開く
- URL: `http://localhost:9999`
- `--no-open`オプションで無効化可能

## サーバー稼働状態

起動完了後、2つのサーバーが稼働します：

### WebSocketサーバー（ポート7812）
- **用途**: クライアント・サーバー間のRPC通信
- **プロトコル**: WebSocket
- **ライブラリ**: ws + birpc
- **公開API**: 登録されたRPC関数（15個以上）

### HTTPサーバー（ポート9999）
- **用途**: DevTools UIの静的ファイル配信
- **プロトコル**: HTTP
- **ライブラリ**: h3 + Node.js http
- **コンテンツ**: Nuxt SSGで生成されたHTML/CSS/JS

## コンソール出力例

```
✓ Vite DevTools started at http://localhost:9999

WebSocket Server: ws://localhost:7812
```

## 関連ファイル

- `packages/core/src/node/cli.ts` - CLIエントリポイント
- `packages/core/src/node/context.ts` - DevToolsコンテキスト作成
- `packages/core/src/node/ws.ts` - WebSocketサーバー作成
- `packages/core/src/node/rpc/index.ts` - 組み込みRPC関数
- `packages/vite/public/` - UI静的ファイル

## 依存ライブラリ

- **cac**: CLIフレームワーク
- **vite**: Vite設定読み込み
- **ws**: WebSocketサーバー
- **birpc**: 双方向RPC
- **h3**: HTTPフレームワーク
- **get-port-please**: ポート検索
- **open**: ブラウザ起動
- **ansis**: コンソール色付け
