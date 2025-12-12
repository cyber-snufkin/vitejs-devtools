# 詳細シーケンス4: getDevToolsRpcClient() 内部処理

## 概要

`getDevToolsRpcClient()` 関数は、DevTools UIからサーバーへのWebSocket RPC接続を確立し、クライアント側のRPC関数呼び出しを可能にする中核的な処理です。

## 実装場所

**ファイル**: `packages/kit/src/client/index.ts:19-66`

## 関数シグネチャ

```typescript
export async function getDevToolsRpcClient(
  options: DevToolsRpcClientOptions = {}
): Promise<{
  connectionMeta: ConnectionMeta
  rpc: BirpcReturn<DevToolsRpcServerFunctions, DevToolsRpcClientFunctions>
}>
```

**パラメータ**:
```typescript
interface DevToolsRpcClientOptions {
  baseURL?: string | string[]
  connectionMeta?: ConnectionMeta
  wsOptions?: {
    onConnected?: (e: Event) => void
    onError?: (e: Error) => void
    onDisconnected?: (e: CloseEvent) => void
  }
  rpcOptions?: {
    onError?: (error: Error, name: string) => void
    timeout?: number
  }
}
```

**返り値**:
- `connectionMeta` - WebSocket接続情報
- `rpc` - RPC関数呼び出しインターフェース

## 処理シーケンス

```mermaid
sequenceDiagram
    participant Caller as connect()<br/>(rpc.ts)
    participant GetRpcClient as getDevToolsRpcClient()
    participant FetchMeta as fetch()<br/>(Browser API)
    participant HttpServer as HTTP Server<br/>/.vdt-connection.json
    participant UrlBuilder as WebSocket URL<br/>Builder
    participant CreatePreset as createWsRpcPreset()
    participant WsClient as WebSocket<br/>(Browser API)
    participant CreateRpcClient as createRpcClient()
    participant CreateBirpc as createBirpc()<br/>(birpc)

    Caller->>GetRpcClient: getDevToolsRpcClient({<br/>  baseURL,<br/>  wsOptions,<br/>  rpcOptions<br/>})
    activate GetRpcClient

    Note over GetRpcClient: Line 25-28<br/>baseURL正規化

    GetRpcClient->>GetRpcClient: baseURL = options.baseURL ?? '/.devtools/'
    GetRpcClient->>GetRpcClient: urls = Array.isArray(baseURL)<br/>  ? baseURL<br/>  : [baseURL]
    Note over GetRpcClient: 例: ['/.devtools/', '/']

    Note over GetRpcClient: Line 29<br/>接続メタデータ取得

    alt options.connectionMeta 提供済み
        Note over GetRpcClient: 既に接続情報があれば<br/>スキップ
        GetRpcClient->>GetRpcClient: connectionMeta = options.connectionMeta
    else 接続メタデータ未提供
        Note over GetRpcClient: Line 32-47<br/>複数URLで接続メタデータを試行

        GetRpcClient->>GetRpcClient: errors = []

        loop urls配列の各URL
            Note over GetRpcClient: 例: '/.devtools/'

            GetRpcClient->>FetchMeta: fetch(`${url}.vdt-connection.json`)
            activate FetchMeta

            FetchMeta->>HttpServer: GET /.devtools/.vdt-connection.json
            activate HttpServer

            alt サーバーが応答
                HttpServer-->>FetchMeta: 200 OK<br/>{<br/>  "backend": "websocket",<br/>  "websocket": 7812<br/>}
                deactivate HttpServer

                FetchMeta->>FetchMeta: r.json()
                FetchMeta-->>GetRpcClient: connectionMeta
                deactivate FetchMeta

                Note over GetRpcClient: 成功したらループを抜ける<br/>break
            else サーバーエラー/ネットワークエラー
                HttpServer-->>FetchMeta: 404 Not Found / Network Error
                deactivate HttpServer
                FetchMeta-->>GetRpcClient: Error
                deactivate FetchMeta

                GetRpcClient->>GetRpcClient: errors.push(e)
                Note over GetRpcClient: 次のURLを試行
            end
        end

        alt すべてのURL失敗
            GetRpcClient->>GetRpcClient: throw new Error(<br/>  'Failed to get connection meta',<br/>  { cause: errors }<br/>)
            Note over GetRpcClient: エラーでアプリ起動失敗
        end
    end

    Note over GetRpcClient: Line 49-51<br/>WebSocket URL構築

    GetRpcClient->>UrlBuilder: isNumeric(connectionMeta.websocket)
    activate UrlBuilder

    alt websocket がポート番号（数値）
        Note over UrlBuilder: connectionMeta.websocket = 7812

        UrlBuilder->>UrlBuilder: protocol = location.protocol<br/>  .replace('http', 'ws')
        Note over UrlBuilder: 'http:' → 'ws:'<br/>'https:' → 'wss:'

        UrlBuilder->>UrlBuilder: url = `${protocol}//${location.hostname}:${websocket}`
        Note over UrlBuilder: 例: ws://localhost:7812
    else websocket が完全URL（文字列）
        Note over UrlBuilder: connectionMeta.websocket =<br/>'ws://custom-host:8080'

        UrlBuilder->>UrlBuilder: url = connectionMeta.websocket
        Note over UrlBuilder: そのまま使用
    end

    UrlBuilder-->>GetRpcClient: url (WebSocket URL)
    deactivate UrlBuilder

    Note over GetRpcClient: Line 53-59<br/>WebSocket RPCクライアント作成

    GetRpcClient->>CreateRpcClient: createRpcClient({}, {<br/>  preset: createWsRpcPreset({<br/>    url,<br/>    ...wsOptions<br/>  }),<br/>  ...rpcOptions<br/>})
    activate CreateRpcClient

    Note over CreateRpcClient: packages/rpc/src/client.ts:3-19

    CreateRpcClient->>CreatePreset: createWsRpcPreset({<br/>  url: 'ws://localhost:7812',<br/>  onConnected,<br/>  onError,<br/>  onDisconnected<br/>})
    activate CreatePreset

    Note over CreatePreset: packages/rpc/src/presets/ws/client.ts:13-60

    CreatePreset->>WsClient: new WebSocket(url)
    activate WsClient
    Note over WsClient: ブラウザ標準WebSocket API<br/>ws://localhost:7812 に接続開始

    WsClient-->>CreatePreset: ws (WebSocket instance)
    Note over WsClient: readyState = CONNECTING (0)

    CreatePreset->>WsClient: ws.addEventListener('open', (e) => {<br/>  onConnected(e)<br/>})
    Note over WsClient: 接続成功時のハンドラ登録

    CreatePreset->>WsClient: ws.addEventListener('error', (e) => {<br/>  onError(e)<br/>})
    Note over WsClient: エラー時のハンドラ登録

    CreatePreset->>WsClient: ws.addEventListener('close', (e) => {<br/>  onDisconnected(e)<br/>})
    Note over WsClient: 切断時のハンドラ登録

    CreatePreset->>CreatePreset: return {<br/>  on,<br/>  post,<br/>  serialize,<br/>  deserialize<br/>}
    Note over CreatePreset: birpcが使用する<br/>通信インターフェース

    CreatePreset-->>CreateRpcClient: preset (channel options)
    deactivate CreatePreset

    Note over CreateRpcClient: Line 12-16<br/>birpc作成

    CreateRpcClient->>CreateBirpc: createBirpc<ServerFns, ClientFns>(<br/>  {},<br/>  {<br/>    ...preset,<br/>    timeout: -1,<br/>    ...rpcOptions<br/>  }<br/>)
    activate CreateBirpc

    Note over CreateBirpc: birpcライブラリ<br/>双方向RPC通信を提供

    CreateBirpc->>CreateBirpc: rpc = new Birpc({<br/>  functions: {},<br/>  on: preset.on,<br/>  post: preset.post,<br/>  serialize,<br/>  deserialize,<br/>  timeout: -1,<br/>  onError<br/>})

    Note over CreateBirpc: Proxyベースの<br/>RPC関数アクセスを作成

    CreateBirpc->>CreateBirpc: return new Proxy({}, {<br/>  get: (_, method) => (...args) => {<br/>    return callRemoteFunction(method, args)<br/>  }<br/>})

    Note over CreateBirpc: rpc['vite:rolldown:list-sessions']()<br/>のような呼び出しを可能に

    CreateBirpc-->>CreateRpcClient: rpc (BirpcReturn)
    deactivate CreateBirpc

    CreateRpcClient-->>GetRpcClient: rpc
    deactivate CreateRpcClient

    Note over GetRpcClient: Line 61-64<br/>返却オブジェクト作成

    GetRpcClient->>GetRpcClient: return {<br/>  connectionMeta,<br/>  rpc<br/>}

    GetRpcClient-->>Caller: { connectionMeta, rpc }
    deactivate GetRpcClient

    Note over WsClient: 【非同期で実行される処理】

    rect rgb(240, 255, 240)
        Note over WsClient: WebSocket接続確立<br/>(数ミリ秒後)

        WsClient->>WsClient: readyState = OPEN (1)

        WsClient->>WsClient: 'open' イベント発火

        WsClient->>Caller: onConnected(event)
        Note over Caller: connectionState.connected = true<br/>console.log('Connected')
    end

    rect rgb(255, 240, 240)
        Note over WsClient: エラー発生時

        WsClient->>WsClient: 'error' イベント発火

        WsClient->>Caller: onError(error)
        Note over Caller: connectionState.error = error<br/>console.error('Connection error')
    end

    rect rgb(240, 240, 255)
        Note over WsClient: 切断時

        WsClient->>WsClient: readyState = CLOSING/CLOSED

        WsClient->>WsClient: 'close' イベント発火

        WsClient->>Caller: onDisconnected(event)
        Note over Caller: connectionState.connected = false<br/>console.log('Disconnected')
    end
```

## 詳細説明

### 1. baseURL正規化（Line 25-28）

```typescript
const {
  baseURL = '/.devtools/',
} = options
const urls = Array.isArray(baseURL) ? baseURL : [baseURL]
```

**目的**: 複数のベースURLで接続メタデータ取得を試行可能にする

**使用例**:
```typescript
// 単一URL
getDevToolsRpcClient({ baseURL: '/.devtools/' })
// urls = ['/.devtools/']

// 複数URL（フォールバック）
getDevToolsRpcClient({ baseURL: ['/.devtools/', '/'] })
// urls = ['/.devtools/', '/']
```

**実際の使用** (packages/vite/src/app/composables/rpc.ts):
```typescript
const result = await getDevToolsRpcClient({
  baseURL: ['/.devtools/', runtimeConfig.app.baseURL],
  // ...
})
```

### 2. 接続メタデータ取得（Line 32-47）

#### Step 1: 複数URLで試行

```typescript
const errors: Error[] = []
for (const url of urls) {
  try {
    connectionMeta = await fetch(`${url}.vdt-connection.json`)
      .then(r => r.json()) as ConnectionMeta
    break  // 成功したら抜ける
  }
  catch (e) {
    errors.push(e as Error)
  }
}
```

**試行URL例**:
1. `/.devtools/.vdt-connection.json`
2. `/.vdt-connection.json` (フォールバック)

#### Step 2: エラーハンドリング

```typescript
if (!connectionMeta) {
  throw new Error(`Failed to get connection meta from ${urls.join(', ')}`, {
    cause: errors,
  })
}
```

**エラー例**:
```
Error: Failed to get connection meta from /.devtools/, /
  cause: [
    TypeError: Failed to fetch,
    TypeError: Failed to fetch
  ]
```

#### Step 3: ConnectionMeta構造

```typescript
interface ConnectionMeta {
  backend: 'websocket'
  websocket: number | string  // ポート番号 or 完全URL
}
```

**サーバー応答例**:
```json
{
  "backend": "websocket",
  "websocket": 7812
}
```

**サーバー側実装** (packages/core/src/node/server.ts):
```typescript
router.get('/.vdt-connection.json', async () => {
  return await wsServer.getMetadata()
})
```

### 3. WebSocket URL構築（Line 49-51）

```typescript
const url = isNumeric(connectionMeta.websocket)
  ? `${location.protocol.replace('http', 'ws')}//${location.hostname}:${connectionMeta.websocket}`
  : connectionMeta.websocket as string
```

#### パターン1: ポート番号（数値）

**入力**:
```typescript
connectionMeta.websocket = 7812
location.protocol = 'http:'
location.hostname = 'localhost'
```

**処理**:
```typescript
protocol = 'http:'.replace('http', 'ws')  // 'ws:'
url = `ws://localhost:7812`
```

**HTTPSの場合**:
```typescript
location.protocol = 'https:'
protocol = 'https:'.replace('http', 'ws')  // 'wss:' (Secure WebSocket)
url = `wss://localhost:7812`
```

#### パターン2: 完全URL（文字列）

**入力**:
```typescript
connectionMeta.websocket = 'ws://custom-host:8080'
```

**処理**:
```typescript
url = 'ws://custom-host:8080'  // そのまま使用
```

**用途**: カスタムWebSocketサーバーへの接続

### 4. WebSocket RPCプリセット作成（Line 53-59内のcreateWsRpcPreset）

**実装場所**: `packages/rpc/src/presets/ws/client.ts:13-60`

#### Step 1: WebSocket作成

```typescript
const ws = new WebSocket(options.url)
```

**ブラウザ標準WebSocket API**:
- 非ブロッキング接続
- 初期状態: `readyState = WebSocket.CONNECTING (0)`

#### Step 2: イベントハンドラ登録

##### 接続成功ハンドラ

```typescript
ws.addEventListener('open', (e) => {
  onConnected(e)
})
```

**実装** (packages/vite/src/app/composables/rpc.ts):
```typescript
wsOptions: {
  onConnected: () => {
    connectionState.connected = true
  }
}
```

**実行タイミング**: WebSocket接続確立後（数ミリ秒～数秒）

##### エラーハンドラ

```typescript
ws.addEventListener('error', (e) => {
  const _e = e instanceof Error ? e : new Error(e.type)
  onError(_e)
})
```

**実装**:
```typescript
wsOptions: {
  onError: (e) => {
    connectionState.error = e
  }
}
```

**エラー例**:
- `Error: WebSocket connection failed`
- `Error: WebSocket was closed`

##### 切断ハンドラ

```typescript
ws.addEventListener('close', (e) => {
  onDisconnected(e)
})
```

**実装**:
```typescript
wsOptions: {
  onDisconnected: () => {
    connectionState.connected = false
  }
}
```

**CloseEvent情報**:
- `code` - 切断コード（1000 = 正常終了）
- `reason` - 切断理由

#### Step 3: 通信インターフェース作成

```typescript
return {
  on: (handler: (data: string) => void) => {
    ws.addEventListener('message', (e) => {
      handler(e.data)
    })
  },
  post: (data: string) => {
    if (ws.readyState === WebSocket.OPEN) {
      ws.send(data)
    }
    else {
      // 接続確立を待ってから送信
      function handler() {
        ws.send(data)
        ws.removeEventListener('open', handler)
      }
      ws.addEventListener('open', handler)
    }
  },
  serialize: stringify,    // JSON.stringify相当
  deserialize: parse,      // JSON.parse相当
}
```

**on関数**: WebSocketメッセージ受信時のコールバック登録

**post関数**: WebSocketメッセージ送信
- 接続済み → 即座に送信
- 未接続 → 接続確立を待ってから送信（キューイング）

**serialize/deserialize**: RPC通信のデータ変換

### 5. RPC クライアント作成（Line 53-59）

**実装場所**: `packages/rpc/src/client.ts:3-19`

```typescript
export function createRpcClient<ServerFunctions, ClientFunctions>(
  functions: ClientFunctions,
  options: {
    preset: BirpcOptions<ServerFunctions>
    rpcOptions?: Partial<BirpcOptions<ServerFunctions>>
  },
): BirpcReturn<ServerFunctions, ClientFunctions> {
  const { preset, rpcOptions = {} } = options
  return createBirpc<ServerFunctions, ClientFunctions>(functions, {
    ...preset,
    timeout: -1,  // タイムアウトなし
    ...rpcOptions,
  })
}
```

#### Step 1: オプション統合

```typescript
{
  on: preset.on,           // WebSocketメッセージ受信
  post: preset.post,       // WebSocketメッセージ送信
  serialize: stringify,
  deserialize: parse,
  timeout: -1,             // 無制限待機
  onError: (error, name) => { ... },  // rpcOptionsから
}
```

#### Step 2: createBirpc実行

**birpcライブラリ**: 双方向RPC通信を提供

**返り値**: `BirpcReturn<ServerFunctions, ClientFunctions>`

**型定義**:
```typescript
type BirpcReturn<ServerFunctions, ClientFunctions> =
  ServerFunctions & ClientFunctions & {
    $functions: string[]
    // 内部メソッド
  }
```

**実装**: JavaScript Proxy経由でサーバー関数を透過的に呼び出し

```typescript
return new Proxy({}, {
  get(_, method) {
    if (method === '$functions') {
      return Object.keys(functions)
    }
    return (...args: any[]) => {
      // WebSocket経由でサーバー側のメソッドを呼び出す
      return callRemoteFunction(method, args)
    }
  }
})
```

**使用例**:
```typescript
const rpc = createRpcClient<DevToolsRpcServerFunctions, {}>({}, ...)

// Proxy経由でサーバー関数を呼び出し
const sessions = await rpc['vite:rolldown:list-sessions']()

// 内部動作:
// 1. WebSocket経由で { method: 'vite:rolldown:list-sessions', args: [] } を送信
// 2. サーバーが関数を実行
// 3. WebSocket経由で結果を受信
// 4. Promise解決
```

### 6. 返却オブジェクト（Line 61-64）

```typescript
return {
  connectionMeta,  // { backend: 'websocket', websocket: 7812 }
  rpc,             // BirpcReturn (Proxy)
}
```

**使用例** (packages/vite/src/app/composables/rpc.ts):
```typescript
const result = await getDevToolsRpcClient({ ... })
rpc.value = result.rpc

// RPC関数呼び出し
const sessions = await rpc.value['vite:rolldown:list-sessions']()
```

## RPC通信フロー（実行時）

### クライアント → サーバー（関数呼び出し）

```
1. UIコンポーネント
   await rpc['vite:rolldown:list-sessions']()
   ↓
2. birpc Proxy
   callRemoteFunction('vite:rolldown:list-sessions', [])
   ↓
3. serialize
   JSON.stringify({ method: '...', args: [] })
   ↓
4. preset.post
   ws.send('{"method":"vite:rolldown:list-sessions","args":[]}')
   ↓
5. WebSocket送信
   ws://localhost:7812 → サーバー
```

### サーバー → クライアント（結果返却）

```
1. サーバー
   return [{ id: 'session-1', ... }]
   ↓
2. WebSocket送信
   ws.send('{"result":[...]}')
   ↓
3. クライアントWebSocket受信
   ws.addEventListener('message', (e) => { ... })
   ↓
4. preset.on
   handler(e.data)
   ↓
5. deserialize
   JSON.parse('{"result":[...]}')
   ↓
6. birpc Promise解決
   resolve([{ id: 'session-1', ... }])
   ↓
7. UIコンポーネント
   sessions = [{ id: 'session-1', ... }]
```

## エラーハンドリング

### 接続メタデータ取得失敗

```typescript
try {
  const result = await getDevToolsRpcClient({ ... })
} catch (error) {
  console.error('Failed to get connection meta:', error)
  // エラー表示: サーバーが起動していません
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
    console.error('WebSocket error:', e)
    // エラー表示: サーバーに接続できません
  }
}
```

**原因**:
- WebSocketサーバーが起動していない
- ポート7812がブロックされている
- ファイアウォール設定
- HTTPS → WS プロトコルミスマッチ（HTTPS → WSS必要）

### RPC呼び出しエラー

```typescript
rpcOptions: {
  onError: (error, name) => {
    console.error(`RPC error on "${name}":`, error)
    // エラー表示: データ取得に失敗しました
  }
}
```

**原因**:
- サーバー側でエラー発生
- タイムアウト（timeout設定時）
- WebSocket切断中

## パフォーマンス考察

### 接続確立時間

**測定**:
```typescript
const start = performance.now()
const result = await getDevToolsRpcClient({ ... })
const elapsed = performance.now() - start
console.log(`Connection established in ${elapsed}ms`)
```

**典型的な時間**:
- 接続メタデータ取得: 10-50ms
- WebSocket接続: 10-100ms
- 合計: 20-150ms

### メモリ使用量

**WebSocket接続あたり**:
- WebSocketインスタンス: 約5KB
- birpc Proxy: 約1KB
- 合計: 約6KB

### タイムアウト設定

```typescript
rpcOptions: {
  timeout: 5000,  // 5秒タイムアウト
}
```

**デフォルト**: `-1` (無制限)

**推奨**: 長時間処理が予想される場合は無制限、それ以外は5-10秒

## 依存ライブラリ

### birpc（双方向RPC）

**機能**:
- Proxy ベースのAPI
- Promise ベース
- 型安全（TypeScript）
- タイムアウト対応

**使用**:
```typescript
import { createBirpc } from 'birpc'
```

### WebSocket（ブラウザ標準API）

**機能**:
- 双方向通信
- イベントベース
- バイナリ/テキストデータ対応

**使用**:
```typescript
const ws = new WebSocket('ws://localhost:7812')
```

## 関連ファイル

- `packages/kit/src/client/index.ts:19-66` - getDevToolsRpcClient実装
- `packages/rpc/src/client.ts:3-19` - createRpcClient実装
- `packages/rpc/src/presets/ws/client.ts:13-60` - createWsRpcPreset実装
- `packages/vite/src/app/composables/rpc.ts` - 呼び出し元（connect関数）
- `packages/core/src/node/server.ts` - 接続メタデータ提供

## 呼び出し元

**ファイル**: `packages/vite/src/app/composables/rpc.ts:18-52`

```typescript
export async function connect() {
  const runtimeConfig = useRuntimeConfig()
  try {
    const result = await getDevToolsRpcClient({
      baseURL: ['/.devtools/', runtimeConfig.app.baseURL],
      connectionMeta: runtimeConfig.app.connection,
      wsOptions: {
        onConnected: () => {
          connectionState.connected = true
        },
        onError: (e) => {
          connectionState.error = e
        },
        onDisconnected: () => {
          connectionState.connected = false
        },
      },
      rpcOptions: {
        onError: (e, name) => {
          connectionState.error = e
          console.error(`[vite-devtools] RPC error on executing "${name}":`)
        },
      },
    })
    rpc.value = result.rpc
    connectionState.connected = true
  }
  catch (e) {
    connectionState.error = e as Error
  }
}
```

## まとめ

`getDevToolsRpcClient()` の処理内容:

1. **baseURL正規化** - 複数URLでフォールバック可能に
2. **接続メタデータ取得** - `.vdt-connection.json` から WebSocket情報取得
3. **WebSocket URL構築** - プロトコル変換とポート番号処理
4. **WebSocket作成** - ブラウザ標準APIでWebSocket接続
5. **イベントハンドラ登録** - 接続/エラー/切断の検知
6. **通信インターフェース作成** - on/postでbirpcと統合
7. **RPC クライアント作成** - Proxy経由でサーバー関数を透過的に呼び出し

この関数により、DevTools UIはWebSocket RPC経由でサーバーの関数を透過的に呼び出せるようになります。
