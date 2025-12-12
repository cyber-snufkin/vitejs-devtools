# ユースケース3: WebSocket RPC接続確立

## 概要

DevTools UIからサーバーへのWebSocket RPC接続を確立し、クライアント・サーバー間の通信チャネルを構築するフロー。

## エントリポイント

- **クライアント**: `packages/vite/src/app/composables/rpc.ts` の `connect()` 関数
- **タイミング**: UIアプリケーションの起動時

## 主要コンポーネント

- **UI (Vue/Nuxt)**: クライアントアプリケーション
- **HTTP Server**: 接続メタデータ提供
- **WebSocket Client**: birpc（クライアント側）
- **WebSocket Server**: birpc（サーバー側）
- **RPC Functions**: 登録済みRPC関数

## 処理シーケンス

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant UI as DevTools UI<br/>(Vue/Nuxt)
    participant ConnectFn as connect()<br/>function
    participant GetRpcClient as getDevToolsRpcClient()
    participant HTTPServer as HTTP Server
    participant WsClient as WebSocket Client<br/>(birpc)
    participant WsServer as WebSocket Server<br/>(birpc)
    participant RpcFunctions as RPC Functions<br/>(Server)

    User->>Browser: http://localhost:9999 にアクセス
    activate Browser

    Browser->>UI: UIアプリケーション読み込み
    activate UI

    Note over UI: Nuxt SSGアプリ起動<br/>Vue composables初期化

    UI->>ConnectFn: connect()
    activate ConnectFn

    Note over ConnectFn: Nuxt runtimeConfigから<br/>baseURL と connectionMeta を取得

    ConnectFn->>GetRpcClient: getDevToolsRpcClient({<br/>  baseURL: ['/.devtools/', ...],<br/>  connectionMeta,<br/>  wsOptions,<br/>  rpcOptions<br/>})
    activate GetRpcClient

    alt connectionMeta が未提供
        Note over GetRpcClient: 接続メタデータを取得する必要あり

        loop baseURL配列を試行
            GetRpcClient->>HTTPServer: GET /.devtools/.vdt-connection.json
            activate HTTPServer

            HTTPServer-->>GetRpcClient: {<br/>  backend: 'websocket',<br/>  websocket: 7812<br/>}
            deactivate HTTPServer

            Note over GetRpcClient: 成功したらループ終了
        end

        Note over GetRpcClient: connectionMeta取得完了
    end

    Note over GetRpcClient: WebSocket URL構築

    alt websocket がポート番号（数値）
        GetRpcClient->>GetRpcClient: url = `ws://localhost:7812`
        Note over GetRpcClient: location.protocolとhostnameから構築<br/>http → ws, https → wss
    else websocket が完全URL
        GetRpcClient->>GetRpcClient: url = connectionMeta.websocket
    end

    GetRpcClient->>WsClient: createWsRpcPreset({<br/>  url: 'ws://localhost:7812',<br/>  onConnected,<br/>  onError,<br/>  onDisconnected<br/>})
    activate WsClient

    Note over WsClient: WebSocketプリセット作成

    WsClient->>WsClient: new WebSocket(url)

    WsClient->>WsServer: WebSocket接続要求
    activate WsServer

    WsServer->>WsServer: onConnected コールバック
    Note over WsServer: console.log('✓ Websocket client connected')

    WsServer-->>WsClient: WebSocket接続確立
    Note over WsClient,WsServer: WebSocket接続 OK

    WsClient->>WsClient: onConnected コールバック実行
    Note over WsClient: connectionState.connected = true

    deactivate WsServer

    GetRpcClient->>GetRpcClient: createRpcClient<ServerFunctions, ClientFunctions>(<br/>  {},<br/>  { preset, rpcOptions }<br/>)

    Note over GetRpcClient: birpcでRPCクライアント作成

    GetRpcClient->>WsClient: RPCクライアント初期化
    Note over WsClient: WebSocket経由でRPC関数をバインド

    WsClient->>WsServer: RPC関数リスト要求（birpc内部）
    activate WsServer

    WsServer->>RpcFunctions: 登録済みRPC関数を取得
    activate RpcFunctions

    RpcFunctions-->>WsServer: RPC関数リスト<br/>['vite:core:list-rpc-functions',<br/> 'vite:rolldown:list-sessions', ...]
    deactivate RpcFunctions

    WsServer-->>WsClient: RPC関数リスト
    deactivate WsServer

    Note over WsClient: クライアント側でRPC関数を<br/>プロキシとして利用可能に

    WsClient-->>GetRpcClient: RPC client作成完了
    deactivate WsClient

    GetRpcClient-->>ConnectFn: {<br/>  connectionMeta,<br/>  rpc<br/>}
    deactivate GetRpcClient

    ConnectFn->>ConnectFn: rpc.value = result.rpc<br/>connectionState.connected = true

    ConnectFn-->>UI: 接続完了
    deactivate ConnectFn

    Note over UI: RPC関数が利用可能<br/>rpc.value['vite:rolldown:list-sessions']()

    UI-->>Browser: UIレンダリング完了
    deactivate UI

    Browser-->>User: DevTools UI表示
    deactivate Browser

    Note over WsClient,WsServer: WebSocket接続維持<br/>双方向RPC通信可能
```

## 詳細説明

### 1. UIアプリケーション起動

**実装場所**: `packages/vite/src/app/composables/rpc.ts:18-52`

```typescript
export async function connect() {
  const runtimeConfig = useRuntimeConfig()
  try {
    const result = await getDevToolsRpcClient({
      baseURL: ['/.devtools/', runtimeConfig.app.baseURL],
      connectionMeta: runtimeConfig.app.connection,
      wsOptions: { ... },
      rpcOptions: { ... },
    })
    rpc.value = result.rpc
    connectionState.connected = true
  }
  catch (e) {
    connectionState.error = e as Error
  }
}
```

**Nuxt runtimeConfig**:
- `runtimeConfig.app.baseURL`: ベースURL（例: `/`）
- `runtimeConfig.app.connection`: 接続メタデータ（オプション）

### 2. 接続メタデータの取得

**実装場所**: `packages/kit/src/client/index.ts:32-49`

```typescript
if (!connectionMeta) {
  const errors: Error[] = []
  for (const url of urls) {
    try {
      connectionMeta = await fetch(`${url}.vdt-connection.json`)
        .then(r => r.json()) as ConnectionMeta
      break
    }
    catch (e) {
      errors.push(e as Error)
    }
  }
  if (!connectionMeta) {
    throw new Error(`Failed to get connection meta from ${urls.join(', ')}`)
  }
}
```

**試行するURL**:
1. `/.devtools/.vdt-connection.json`
2. `${runtimeConfig.app.baseURL}.vdt-connection.json`

**返却されるデータ**:
```json
{
  "backend": "websocket",
  "websocket": 7812
}
```

**サーバー側実装**:
- **場所**: `packages/core/src/node/server.ts:12-16`
- **エンドポイント**: `/.vdt-connection.json`

### 3. WebSocket URL構築

**実装場所**: `packages/kit/src/client/index.ts:51-53`

```typescript
const url = isNumeric(connectionMeta.websocket)
  ? `${location.protocol.replace('http', 'ws')}//${location.hostname}:${connectionMeta.websocket}`
  : connectionMeta.websocket as string
```

**変換ロジック**:
- `connectionMeta.websocket` がポート番号の場合:
  - プロトコル変換: `http` → `ws`, `https` → `wss`
  - ホスト名は現在のページと同じ
  - 例: `ws://localhost:7812`
- `connectionMeta.websocket` が完全URLの場合:
  - そのまま使用
  - 例: `ws://custom-host:7812`

### 4. WebSocketプリセット作成

**実装場所**: `packages/kit/src/client/index.ts:55-61`

```typescript
const rpc = createRpcClient<DevToolsRpcServerFunctions, DevToolsRpcClientFunctions>({}, {
  preset: createWsRpcPreset({
    url,
    ...options.wsOptions,
  }),
  ...options.rpcOptions,
})
```

**ライブラリ**: `@vitejs/devtools-rpc/presets/ws/client`

**wsOptions**:
```typescript
{
  onConnected: () => {
    connectionState.connected = true
  },
  onError: (e) => {
    connectionState.error = e
  },
  onDisconnected: () => {
    connectionState.connected = false
  },
}
```

### 5. RPCクライアント作成

**ライブラリ**: `birpc`

**処理内容**:
1. **WebSocket接続確立**: `new WebSocket(url)`
2. **メッセージハンドラ設定**: WebSocketメッセージをRPCコールとして処理
3. **RPC関数プロキシ作成**: サーバー側のRPC関数をクライアントから透過的に呼び出せるようにする

**birpc の特徴**:
- **双方向RPC**: クライアント→サーバー、サーバー→クライアント両方向で関数呼び出し可能
- **型安全**: TypeScript型定義でRPC関数の型を保証
- **Promise ベース**: 非同期関数呼び出し

### 6. RPC関数のバインディング

**クライアント側で利用可能になるRPC関数**:

```typescript
// 型定義
type RpcClient = BirpcReturn<DevToolsRpcServerFunctions, DevToolsRpcClientFunctions>

// 使用例
const sessions = await rpc.value['vite:rolldown:list-sessions']()
const moduleInfo = await rpc.value['vite:rolldown:get-module-info']({ session, module })
await rpc.value['vite:core:open-in-editor'](filePath)
```

**利用可能なRPC関数** (15個以上):
- `vite:core:list-rpc-functions`
- `vite:core:list-dock-entries`
- `vite:core:open-in-editor`
- `vite:core:open-in-finder`
- `vite:get-payload`
- `vite:rolldown:list-sessions`
- `vite:rolldown:get-session-summary`
- `vite:rolldown:get-module-info`
- `vite:rolldown:get-module-transforms`
- `vite:rolldown:get-chunks-graph`
- `vite:rolldown:get-assets-list`
- `vite:rolldown:get-asset-details`
- `vite:rolldown:get-plugin-details`
- `vite:rolldown:get-packages`
- `vite:rolldown:get-package-details`
- など

## 接続確立後の状態

### クライアント側

**state管理**:
```typescript
export const connectionState = reactive<{
  connected: boolean
  error: Error | null
}>({
  connected: false,
  error: null,
})
```

**RPC client**:
```typescript
const rpc = shallowRef<BirpcReturn<...>>(undefined!)

export function useRpc() {
  return rpc
}
```

**使用方法**:
```vue
<script setup>
import { useRpc } from '~/composables/rpc'

const rpc = useRpc()

onMounted(async () => {
  const sessions = await rpc.value['vite:rolldown:list-sessions']()
  console.log(sessions)
})
</script>
```

### サーバー側

**WebSocket接続プール**:
```typescript
const wsClients = new Set<WebSocket>()
```

**接続/切断ハンドラ**:
```typescript
onConnected: (ws) => {
  wsClients.add(ws)
  console.log('✓ Websocket client connected')
}

onDisconnected: (ws) => {
  wsClients.delete(ws)
  console.log('✓ Websocket client disconnected')
}
```

## エラーハンドリング

### 接続メタデータ取得失敗

```typescript
if (!connectionMeta) {
  throw new Error(`Failed to get connection meta from ${urls.join(', ')}`, {
    cause: errors,
  })
}
```

**原因**:
- サーバーが起動していない
- `.vdt-connection.json` エンドポイントが利用不可
- ネットワークエラー

### WebSocket接続失敗

```typescript
wsOptions: {
  onError: (e) => {
    connectionState.error = e
  },
}
```

**原因**:
- WebSocketサーバーが起動していない
- ポート7812がブロックされている
- ファイアウォール設定

### RPC呼び出しエラー

```typescript
rpcOptions: {
  onError: (e, name) => {
    connectionState.error = e
    console.error(`[vite-devtools] RPC error on executing "${name}":`)
  },
}
```

**原因**:
- RPC関数が未登録
- 引数の型が不正
- サーバー側でエラーが発生

## birpc の仕組み

### 双方向RPC

```
┌─────────────┐                    ┌─────────────┐
│   Client    │                    │   Server    │
├─────────────┤                    ├─────────────┤
│ ServerFns   │◄───── call ────────┤ ServerFns   │
│ (proxy)     │                    │ (実装)      │
├─────────────┤                    ├─────────────┤
│ ClientFns   │────── call ───────►│ ClientFns   │
│ (実装)      │                    │ (proxy)     │
└─────────────┘                    └─────────────┘
         │                                │
         └──────── WebSocket ─────────────┘
```

### メッセージフォーマット

**RPC呼び出し**:
```json
{
  "type": "call",
  "id": "1",
  "method": "vite:rolldown:list-sessions",
  "args": []
}
```

**RPC応答**:
```json
{
  "type": "return",
  "id": "1",
  "result": [...]
}
```

**RPCエラー**:
```json
{
  "type": "error",
  "id": "1",
  "error": { "message": "...", "stack": "..." }
}
```

## 関連ファイル

- `packages/vite/src/app/composables/rpc.ts` - クライアント側RPC接続
- `packages/kit/src/client/index.ts` - `getDevToolsRpcClient`実装
- `packages/core/src/node/ws.ts` - WebSocketサーバー作成
- `packages/core/src/node/server.ts` - 接続メタデータエンドポイント
- `packages/rpc/src/presets/ws/client.ts` - WebSocketクライアントプリセット
- `packages/rpc/src/presets/ws/server.ts` - WebSocketサーバープリセット

## 依存ライブラリ

- **birpc**: 双方向RPC（`@vitejs/devtools-rpc`として再エクスポート）
- **ws**: WebSocketサーバー（サーバー側）
- **WebSocket API**: ブラウザ標準（クライアント側）

## デバッグ

### WebSocket接続状態の確認

ブラウザのDevTools（Chrome/Firefox）:
1. **Network タブ**
   - WebSocketセクションで接続状態を確認
   - `ws://localhost:7812` への接続を確認

2. **Console**
   - `connectionState.connected` をチェック
   - エラーメッセージを確認

### RPC関数の確認

```javascript
// ブラウザConsoleで実行
const rpc = useRpc()
const functions = await rpc.value['vite:core:list-rpc-functions']()
console.log(functions)
```

### WebSocketメッセージの監視

Chrome DevTools → Network → WS → Messages タブで、WebSocketメッセージの送受信を確認できます。
