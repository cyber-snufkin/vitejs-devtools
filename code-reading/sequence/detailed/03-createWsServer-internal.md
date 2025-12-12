# 詳細シーケンス3: createWsServer() 内部処理

## 概要

`createWsServer()` 関数は、WebSocketベースのRPCサーバーを作成し、クライアントからの接続を受け付けてRPC関数を実行できるようにする中核的な処理です。

## 実装場所

**ファイル**: `packages/core/src/node/ws.ts:16-61`

## 関数シグネチャ

```typescript
export async function createWsServer(options: CreateWsServerOptions): Promise<{
  port: number
  rpc: BirpcGroup<any, any>
  functions: RpcFunctionsHost
  getMetadata: () => Promise<ConnectionMeta>
}>
```

**パラメータ**:
```typescript
interface CreateWsServerOptions {
  cwd: string
  portWebSocket?: number
  base?: string
  context: DevToolsNodeContext
}
```

**返り値**:
- `port` - WebSocketサーバーのポート番号
- `rpc` - Birpc RPCサーバーインスタンス
- `functions` - RPC関数ホスト（登録済みRPC関数）
- `getMetadata` - 接続メタデータ取得関数

## 処理シーケンス

```mermaid
sequenceDiagram
    participant Caller as CLI/Plugin<br/>(呼び出し元)
    participant CreateWsServer as createWsServer()
    participant GetPort as getPort()<br/>(get-port-please)
    participant WsClients as wsClients Set
    participant CreatePreset as createWsRpcPreset()
    participant WsServer as WebSocketServer<br/>(ws library)
    participant CreateRpcServer as createRpcServer()
    participant CreateBirpcGroup as createBirpcGroup()<br/>(birpc)
    participant Preset as preset<br/>initialization

    Caller->>CreateWsServer: createWsServer({ context, ... })
    activate CreateWsServer

    Note over CreateWsServer: Line 18<br/>RPC関数ホスト取得

    CreateWsServer->>CreateWsServer: rpcHost = options.context.rpc
    Note over CreateWsServer: RpcFunctionsHost<br/>登録済みRPC関数を含む

    Note over CreateWsServer: Line 19<br/>ポート番号解決

    alt options.portWebSocket が指定済み
        CreateWsServer->>CreateWsServer: port = options.portWebSocket
        Note over CreateWsServer: 明示的に指定されたポート使用
    else ポート未指定
        CreateWsServer->>GetPort: await getPort({<br/>  port: 7812,<br/>  random: true<br/>})
        activate GetPort
        Note over GetPort: 7812が使用可能か確認<br/>使用中なら空きポートを探す
        GetPort-->>CreateWsServer: 使用可能なポート番号
        deactivate GetPort
        Note over CreateWsServer: 例: 7812 or 7813
    end

    Note over CreateWsServer: Line 21<br/>WebSocketクライアント管理用Set作成

    CreateWsServer->>WsClients: new Set<WebSocket>()
    activate WsClients
    Note over WsClients: 接続中のクライアントを追跡
    WsClients-->>CreateWsServer: wsClients Set
    deactivate WsClients

    Note over CreateWsServer: Line 23-31<br/>WebSocket RPCプリセット作成

    CreateWsServer->>CreatePreset: createWsRpcPreset({<br/>  port,<br/>  onConnected,<br/>  onDisconnected<br/>})
    activate CreatePreset

    Note over CreatePreset: packages/rpc/src/presets/ws/server.ts:15-60

    CreatePreset->>WsServer: new WebSocketServer({ port })
    activate WsServer
    Note over WsServer: wsライブラリを使用<br/>指定ポートでWebSocket待ち受け開始
    WsServer-->>CreatePreset: wss (WebSocketServer instance)
    Note over WsServer: ポート7812で待機中
    deactivate WsServer

    CreatePreset->>CreatePreset: return (rpc) => { ... }
    Note over CreatePreset: プリセット初期化関数を返却<br/>後でRPCサーバー作成時に実行される

    CreatePreset-->>CreateWsServer: preset function
    deactivate CreatePreset

    Note over CreateWsServer: Line 33-44<br/>RPCサーバー作成

    CreateWsServer->>CreateRpcServer: createRpcServer(<br/>  rpcHost.functions,<br/>  {<br/>    preset,<br/>    rpcOptions: { onError }<br/>  }<br/>)
    activate CreateRpcServer

    Note over CreateRpcServer: packages/rpc/src/server.ts:3-17

    CreateRpcServer->>CreateBirpcGroup: createBirpcGroup<ClientFns, ServerFns>(<br/>  functions,<br/>  [],<br/>  rpcOptions<br/>)
    activate CreateBirpcGroup
    Note over CreateBirpcGroup: birpcライブラリ<br/>双方向RPC通信を提供

    CreateBirpcGroup->>CreateBirpcGroup: rpc = new BirpcGroup({<br/>  functions: rpcHost.functions,<br/>  channels: [],<br/>  onError: (error, name) => { ... }<br/>})
    Note over CreateBirpcGroup: ServerFunctions =<br/>DevToolsRpcServerFunctions<br/>(15+ RPC関数)

    CreateBirpcGroup-->>CreateRpcServer: rpc (BirpcGroup instance)
    deactivate CreateBirpcGroup

    Note over CreateRpcServer: Line 12<br/>プリセット実行

    CreateRpcServer->>Preset: options.preset(rpc)
    activate Preset

    Note over Preset: プリセット初期化関数実行<br/>WebSocketサーバーとRPCを統合

    Preset->>WsServer: wss.on('connection', (ws) => { ... })
    activate WsServer

    Note over WsServer: 新しいWebSocket接続を待機<br/>接続時のハンドラを登録

    WsServer-->>Preset: リスナー登録完了
    deactivate WsServer

    Note over Preset: これ以降、クライアント接続時に<br/>以下の処理が実行される:

    rect rgb(240, 240, 255)
        Note over Preset: 【クライアント接続時の処理】<br/>(非同期で実行)

        Note over Preset: 1. Channel作成
        Preset->>Preset: channel = {<br/>  post: (data) => ws.send(data),<br/>  on: (fn) => ws.on('message', ...),<br/>  serialize,<br/>  deserialize<br/>}

        Note over Preset: 2. RPCチャンネルに追加
        Preset->>CreateBirpcGroup: rpc.updateChannels((channels) => {<br/>  channels.push(channel)<br/>})
        Note over CreateBirpcGroup: 新しいクライアントの<br/>通信チャンネルを登録

        Note over Preset: 3. 切断ハンドラ登録
        Preset->>WsServer: ws.on('close', () => { ... })
        Note over WsServer: 切断時にチャンネルを削除

        Note over Preset: 4. onConnectedコールバック実行
        Preset->>WsClients: wsClients.add(ws)
        Note over WsClients: 接続クライアントを追跡

        Preset->>Preset: console.log('✓ Websocket client connected')
    end

    Preset-->>CreateRpcServer: プリセット初期化完了
    deactivate Preset

    CreateRpcServer-->>CreateWsServer: rpc (BirpcGroup)
    deactivate CreateRpcServer

    Note over CreateWsServer: Line 46-50<br/>メタデータ取得関数作成

    CreateWsServer->>CreateWsServer: getMetadata = async () => ({<br/>  backend: 'websocket',<br/>  websocket: port<br/>})
    Note over CreateWsServer: クライアントがWebSocket URLを<br/>構築するために使用

    Note over CreateWsServer: Line 52-56<br/>返却オブジェクト作成

    CreateWsServer->>CreateWsServer: return {<br/>  port,<br/>  rpc,<br/>  functions: rpcHost,<br/>  getMetadata<br/>}

    CreateWsServer-->>Caller: WebSocketサーバー情報
    deactivate CreateWsServer

    Note over WsServer: WebSocketサーバー起動済み<br/>ポート7812で待機中
```

## 詳細説明

### 1. RPC関数ホスト取得（Line 18）

```typescript
const rpcHost = options.context.rpc
```

**rpcHost の内容**:
- `definitions: Map<string, RpcFunctionDefinition>` - RPC関数定義
- `functions: DevToolsRpcServerFunctions` - 実行可能なRPC関数（Proxy経由）

**登録されているRPC関数例**:
- `vite:core:list-rpc-functions`
- `vite:core:list-dock-entries`
- `vite:core:open-in-editor`
- `vite:rolldown:list-sessions`
- `vite:rolldown:get-module-info`
- ... (15+ 関数)

### 2. ポート番号解決（Line 19）

```typescript
const port = options.portWebSocket ?? await getPort({ port: 7812, random: true })
```

**get-port-pleaseライブラリ**:
- `port: 7812` - 希望ポート番号
- `random: true` - 使用中の場合はランダムな空きポートを探す

**実行例**:
1. ポート7812が空き → `7812` を返す
2. ポート7812が使用中 → `7813`, `7814` ... と空きポートを探して返す

**設定方法**:
```bash
# CLI引数で指定
$ vite-devtools --port-ws 8080

# vite.config.ts で指定
export default defineConfig({
  plugins: [
    DevTools({ portWebSocket: 8080 })
  ]
})
```

### 3. WebSocketクライアント管理（Line 21）

```typescript
const wsClients = new Set<WebSocket>()
```

**目的**: 接続中のクライアントを追跡

**使用箇所**:
- `onConnected`: クライアント接続時に追加
- `onDisconnected`: クライアント切断時に削除

**将来的な活用例**:
```typescript
// 全クライアントにブロードキャスト
wsClients.forEach(ws => {
  ws.send(JSON.stringify({ type: 'notification', data: '...' }))
})
```

### 4. WebSocket RPCプリセット作成（Line 23-31）

**実装場所**: `packages/rpc/src/presets/ws/server.ts:15-60`

#### Step 1: WebSocketサーバー作成

```typescript
const wss = new WebSocketServer({ port })
```

**wsライブラリ**: Node.js用WebSocketサーバー実装

**動作**:
- 指定ポート（例: 7812）でWebSocket接続を待ち受け
- `ws://localhost:7812` でアクセス可能

#### Step 2: プリセット初期化関数を返却

```typescript
return <ClientFunctions, ServerFunctions>(rpc: BirpcGroup<...>) => {
  wss.on('connection', (ws) => {
    // 接続時の処理
  })
}
```

**返却する関数**: RPCサーバー作成時に実行され、WebSocketとRPCを統合

#### Step 3: クライアント接続時の処理

**イベント**: `wss.on('connection', (ws) => { ... })`

**処理内容**:

##### 3-1. Channel作成

```typescript
const channel: ChannelOptions = {
  post: (data) => {
    ws.send(data)  // WebSocket経由でメッセージ送信
  },
  on: (fn) => {
    ws.on('message', (data) => {
      fn(data.toString())  // WebSocketメッセージ受信時にコールバック実行
    })
  },
  serialize,    // JSON.stringify相当
  deserialize,  // JSON.parse相当
}
```

**目的**: birpcがWebSocket経由で通信するための抽象化レイヤー

##### 3-2. RPCチャンネルに追加

```typescript
rpc.updateChannels((channels) => {
  channels.push(channel)
})
```

**効果**: 新しいクライアントがRPC関数を呼び出せるようになる

##### 3-3. 切断ハンドラ登録

```typescript
ws.on('close', () => {
  rpc.updateChannels((channels) => {
    const index = channels.indexOf(channel)
    if (index >= 0)
      channels.splice(index, 1)  // チャンネルを削除
  })
  onDisconnected(ws)  // カスタムコールバック実行
})
```

**目的**: クライアント切断時のクリーンアップ

##### 3-4. onConnectedコールバック実行

```typescript
onConnected(ws)
```

**実装** (Line 25-27):
```typescript
onConnected: (ws) => {
  wsClients.add(ws)
  console.log(c.green`${MARK_CHECK} Websocket client connected`)
}
```

**出力例**:
```
✓ Websocket client connected
```

### 5. RPCサーバー作成（Line 33-44）

**実装場所**: `packages/rpc/src/server.ts:3-17`

#### Step 1: BirpcGroup作成

```typescript
const rpc = createBirpcGroup<ClientFunctions, ServerFunctions>(
  functions,   // rpcHost.functions (サーバー側RPC関数)
  [],          // channels (初期は空配列)
  rpcOptions   // { onError }
)
```

**BirpcGroup**: 複数クライアントに対応する双方向RPCグループ

**型パラメータ**:
- `ClientFunctions` - クライアント側から呼び出せる関数（未使用）
- `ServerFunctions` - サーバー側から呼び出せる関数（DevToolsRpcServerFunctions）

#### Step 2: プリセット実行

```typescript
options.preset(rpc)
```

**実行内容**:
- `wss.on('connection', ...)` リスナー登録
- WebSocketサーバーとRPCサーバーの統合完了

#### Step 3: エラーハンドリング

```typescript
rpcOptions: {
  onError(error, name) {
    console.error(c.red`⬢ RPC error on executing "${c.bold(name)}":`)
    console.error(error)
    throw error
  },
}
```

**エラー例**:
```
⬢ RPC error on executing "vite:rolldown:list-sessions":
Error: Failed to read .rolldown directory
    at RolldownLogsManager.list (...)
```

### 6. 接続メタデータ取得関数（Line 46-50）

```typescript
const getMetadata = async (): Promise<ConnectionMeta> => {
  return {
    backend: 'websocket',
    websocket: port,
  }
}
```

**ConnectionMeta型**:
```typescript
interface ConnectionMeta {
  backend: 'websocket'
  websocket: number  // ポート番号
}
```

**使用箇所**: `/.vdt-connection.json` エンドポイント

**クライアント側での使用**:
```typescript
// 1. メタデータ取得
const meta = await fetch('/.devtools/.vdt-connection.json').then(r => r.json())
// { backend: 'websocket', websocket: 7812 }

// 2. WebSocket URL構築
const wsUrl = `ws://localhost:${meta.websocket}`
// ws://localhost:7812

// 3. WebSocket接続
const ws = new WebSocket(wsUrl)
```

### 7. 返却オブジェクト（Line 52-56）

```typescript
return {
  port,           // WebSocketサーバーのポート番号
  rpc,            // BirpcGroup インスタンス
  functions: rpcHost,  // RpcFunctionsHost
  getMetadata,    // 接続メタデータ取得関数
}
```

**返り値の使用例**:
```typescript
const wsServer = await createWsServer({ context, ... })

console.log(`WebSocket server running on port ${wsServer.port}`)
// WebSocket server running on port 7812

const metadata = await wsServer.getMetadata()
// { backend: 'websocket', websocket: 7812 }
```

## クライアント接続フロー（実行時）

```
1. ブラウザでDevTools UIを開く
   ↓
2. クライアント: WebSocket接続要求
   ws://localhost:7812
   ↓
3. サーバー: wss.on('connection') イベント発火
   ↓
4. サーバー: Channel作成
   - post: ws.send()
   - on: ws.on('message')
   ↓
5. サーバー: rpc.updateChannels() でチャンネル追加
   ↓
6. サーバー: wsClients.add(ws)
   ↓
7. サーバー: console.log('✓ Websocket client connected')
   ↓
8. クライアント: RPC関数呼び出し可能
   await rpc['vite:rolldown:list-sessions']()
   ↓
9. サーバー: channel.on() でメッセージ受信
   ↓
10. サーバー: RPC関数実行
    ↓
11. サーバー: channel.post() で結果送信
    ↓
12. クライアント: Promise解決、結果取得
```

## クライアント切断フロー（実行時）

```
1. ブラウザを閉じる / タブを閉じる
   ↓
2. WebSocket接続切断
   ↓
3. サーバー: ws.on('close') イベント発火
   ↓
4. サーバー: rpc.updateChannels() でチャンネル削除
   ↓
5. サーバー: wsClients.delete(ws)
   ↓
6. サーバー: console.log('✓ Websocket client disconnected')
```

## 依存ライブラリ

### ws（WebSocketサーバー）

```typescript
import { WebSocketServer } from 'ws'

const wss = new WebSocketServer({ port: 7812 })
```

**機能**:
- Node.js環境でWebSocketサーバーを提供
- `wss.on('connection', ...)` で接続イベント処理
- `ws.send()`, `ws.on('message', ...)` で双方向通信

### birpc（双方向RPC）

```typescript
import { createBirpcGroup } from 'birpc'

const rpc = createBirpcGroup<ClientFns, ServerFns>(functions, channels, options)
```

**機能**:
- WebSocket上で双方向RPC通信
- Promise ベースのAPI
- 型安全（TypeScript）

### get-port-please（空きポート検索）

```typescript
import { getPort } from 'get-port-please'

const port = await getPort({ port: 7812, random: true })
```

**機能**:
- 指定ポートが使用可能かチェック
- 使用中なら空きポートを探す

## エラーハンドリング

### ポート使用中エラー

```typescript
try {
  const wsServer = await createWsServer({ context, portWebSocket: 7812 })
} catch (error) {
  if (error.code === 'EADDRINUSE') {
    console.error('Port 7812 is already in use')
  }
}
```

**対策**: `random: true` で自動的に空きポートを探す

### RPC実行エラー

```typescript
rpcOptions: {
  onError(error, name) {
    console.error(`⬢ RPC error on executing "${name}":`)
    console.error(error)
    throw error  // クライアントに再スロー
  },
}
```

**クライアント側での処理**:
```typescript
try {
  await rpc['vite:rolldown:list-sessions']()
} catch (error) {
  console.error('Failed to fetch sessions:', error)
}
```

## パフォーマンス考察

### 複数クライアント対応

**BirpcGroup**:
- 複数のチャンネル（クライアント）を管理
- 各クライアントに独立したWebSocket接続

**スケーリング**:
```typescript
// 10クライアント接続時
wsClients.size // 10
rpc.channels.length // 10
```

### メモリ使用量

**WebSocket接続あたり**:
- WebSocketインスタンス: 数KB
- Channel オブジェクト: 数百バイト
- 合計: 約10KB/接続

**想定**:
- 通常は1-2クライアント（DevTools UI）
- メモリ影響は最小限

## 関連ファイル

- `packages/core/src/node/ws.ts:16-61` - createWsServer実装
- `packages/rpc/src/server.ts:3-17` - createRpcServer実装
- `packages/rpc/src/presets/ws/server.ts:15-60` - createWsRpcPreset実装
- `packages/core/src/node/cli.ts` - CLIからの呼び出し
- `packages/core/src/node/plugins/devtools-server.ts` - Viteプラグインからの呼び出し

## 呼び出し元

### 1. スタンドアロンサーバー起動

**ファイル**: `packages/core/src/node/cli.ts`

```typescript
const wsServer = await createWsServer({
  cwd: process.cwd(),
  portWebSocket: options.portWs,
  context: devtoolsContext,
})

console.log(`WebSocket server: ${c.cyan`ws://localhost:${wsServer.port}`}`)
```

### 2. Viteプラグイン統合

**ファイル**: `packages/core/src/node/plugins/devtools-server.ts`

```typescript
configureServer(server) {
  const wsServer = await createWsServer({
    cwd: server.config.root,
    context: devtoolsContext,
  })
  // ...
}
```

## まとめ

`createWsServer()` の処理内容:

1. **ポート解決** - 希望ポートまたは空きポートを取得
2. **WebSocketサーバー作成** - wsライブラリでWebSocket待ち受け開始
3. **RPCプリセット作成** - WebSocketとRPCの統合層
4. **RPCサーバー作成** - birpcで双方向RPC通信を確立
5. **接続管理** - クライアント接続/切断の追跡
6. **メタデータ提供** - クライアントがWebSocket URLを構築するための情報

この関数により、DevTools UIはWebSocket経由でサーバーのRPC関数を透過的に呼び出せるようになります。
