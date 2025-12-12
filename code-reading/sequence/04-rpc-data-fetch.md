# ユースケース4: データ取得RPC呼び出し

## 概要

UIからWebSocket RPC経由でサーバーのデータを取得する処理フロー。セッション一覧取得 (`vite:rolldown:list-sessions`) を例に説明します。

## エントリポイント

- **クライアント**: UIコンポーネントからのRPC関数呼び出し
- **サーバー**: `packages/vite/src/node/rpc/functions/rolldown-list-sessions.ts`

## 処理シーケンス

```mermaid
sequenceDiagram
    actor User
    participant UI as DevTools UI<br/>(Vue Component)
    participant RpcClient as RPC Client<br/>(birpc)
    participant WsConnection as WebSocket<br/>Connection
    participant WsServer as WebSocket<br/>Server
    participant RpcHandler as RPC Handler
    participant LogsManager as RolldownLogsManager
    participant FileSystem as File System<br/>(.rolldown/)

    User->>UI: トップページにアクセス
    activate UI

    Note over UI: onMounted()フック実行

    UI->>RpcClient: await rpc.value['vite:rolldown:list-sessions']()
    activate RpcClient

    RpcClient->>WsConnection: WebSocketメッセージ送信<br/>{<br/>  type: 'call',<br/>  id: '1',<br/>  method: 'vite:rolldown:list-sessions',<br/>  args: []<br/>}
    activate WsConnection

    WsConnection->>WsServer: WebSocketメッセージ
    activate WsServer

    WsServer->>RpcHandler: handler()実行
    activate RpcHandler

    Note over RpcHandler: rolldownListSessions関数

    RpcHandler->>LogsManager: manager.list()
    activate LogsManager

    LogsManager->>FileSystem: readdir('.rolldown/')
    activate FileSystem

    FileSystem-->>LogsManager: ['session-1', 'session-2', ...]
    deactivate FileSystem

    loop 各セッションディレクトリ
        LogsManager->>FileSystem: readFile('.rolldown/session-1/meta.json')
        activate FileSystem
        FileSystem-->>LogsManager: { timestamp, ... }
        deactivate FileSystem
    end

    LogsManager->>LogsManager: buildInfoリスト構築<br/>[{<br/>  id: 'session-1',<br/>  timestamp: 1234567890,<br/>  ...<br/>}, ...]

    LogsManager-->>RpcHandler: BuildInfo[]
    deactivate LogsManager

    RpcHandler->>RpcHandler: list.sort((a, b) => <br/>  b.timestamp - a.timestamp)
    Note over RpcHandler: タイムスタンプ降順でソート

    RpcHandler-->>WsServer: BuildInfo[] (sorted)
    deactivate RpcHandler

    WsServer->>WsConnection: WebSocketメッセージ送信<br/>{<br/>  type: 'return',<br/>  id: '1',<br/>  result: [...]<br/>}
    deactivate WsServer

    WsConnection->>RpcClient: Promiseを解決
    deactivate WsConnection

    RpcClient-->>UI: BuildInfo[]
    deactivate RpcClient

    UI->>UI: セッションリストをレンダリング

    UI-->>User: セッション一覧を表示
    deactivate UI
```

## RPC関数の実装

### クライアント側呼び出し

**実装場所**: `packages/vite/src/app/pages/index.vue`

```typescript
<script setup>
import { useRpc } from '#imports'

const rpc = useRpc()
const sessions = ref([])

onMounted(async () => {
  sessions.value = await rpc.value['vite:rolldown:list-sessions']()
})
</script>
```

### サーバー側実装

**実装場所**: `packages/vite/src/node/rpc/functions/rolldown-list-sessions.ts`

```typescript
import { defineRpcFunction } from '@vitejs/devtools-kit'
import type { BuildInfo } from '../../rolldown/logs-manager'
import { getLogsManager } from '../utils'

export const rolldownListSessions = defineRpcFunction({
  name: 'vite:rolldown:list-sessions',
  type: 'query',
  setup: (context) => {
    const manager = getLogsManager(context)
    return {
      handler: async (): Promise<BuildInfo[]> => {
        const list = await manager.list()
        return list.sort((a, b) => b.timestamp - a.timestamp)
      },
    }
  },
})
```

### LogsManagerの実装

**実装場所**: `packages/vite/src/node/rolldown/logs-manager.ts`

```typescript
export class RolldownLogsManager {
  private readonly logsDir: string

  constructor(logsDir: string) {
    this.logsDir = logsDir
  }

  async list(): Promise<BuildInfo[]> {
    const sessions = await readdir(this.logsDir)
    const buildInfos: BuildInfo[] = []

    for (const session of sessions) {
      const metaPath = join(this.logsDir, session, 'meta.json')
      try {
        const meta = JSON.parse(await readFile(metaPath, 'utf-8'))
        buildInfos.push({
          id: session,
          timestamp: meta.timestamp,
          // ...
        })
      } catch (e) {
        // セッションディレクトリが不正な場合はスキップ
      }
    }

    return buildInfos
  }
}
```

## データフロー

```
UI Component
  ↓ RPC call
RPC Client (birpc)
  ↓ WebSocket
WebSocket Server
  ↓ handler dispatch
RPC Handler
  ↓ call
RolldownLogsManager
  ↓ file I/O
.rolldown/ directory
  ↓ read
meta.json files
  ↓ parse
BuildInfo[]
  ↓ return
UI Component
```

## 他のRPC関数の例

### モジュール詳細取得

```typescript
// クライアント
const moduleInfo = await rpc.value['vite:rolldown:get-module-info']({
  session: 'session-id',
  module: '/src/App.vue'
})

// サーバー
export const rolldownGetModuleInfo = defineRpcFunction({
  name: 'vite:rolldown:get-module-info',
  type: 'query',
  setup: (context) => {
    const manager = getLogsManager(context)
    return {
      handler: async ({ session, module }) => {
        return manager.getModule(session, module)
      }
    }
  }
})
```

### プラグイン詳細取得

```typescript
// クライアント
const pluginDetails = await rpc.value['vite:rolldown:get-plugin-details']({
  session: 'session-id',
  plugin: 'vite:vue'
})

// サーバー
export const rolldownGetPluginDetails = defineRpcFunction({
  name: 'vite:rolldown:get-plugin-details',
  type: 'query',
  setup: (context) => {
    const manager = getLogsManager(context)
    return {
      handler: async ({ session, plugin }) => {
        return manager.getPluginDetails(session, plugin)
      }
    }
  }
})
```

### エディタを開く（アクション）

```typescript
// クライアント
await rpc.value['vite:core:open-in-editor']('/src/App.vue')

// サーバー
export const openInEditor = defineRpcFunction({
  name: 'vite:core:open-in-editor',
  type: 'action',
  setup: () => {
    return {
      handler: async (path: string) => {
        await import('launch-editor').then(r => r.default(path))
      }
    }
  }
})
```

## RPC関数のタイプ

### 1. static - 静的データ

```typescript
export const getPayload = defineRpcFunction({
  name: 'vite:get-payload',
  type: 'static',  // キャッシュ可能
  setup: () => {
    return {
      handler: async () => ({
        timestamp: Date.now(),
      })
    }
  }
})
```

### 2. query - クエリ

```typescript
export const rolldownListSessions = defineRpcFunction({
  name: 'vite:rolldown:list-sessions',
  type: 'query',  // 毎回実行
  setup: (context) => {
    const manager = getLogsManager(context)
    return {
      handler: async () => {
        return await manager.list()
      }
    }
  }
})
```

### 3. action - アクション

```typescript
export const openInEditor = defineRpcFunction({
  name: 'vite:core:open-in-editor',
  type: 'action',  // 副作用あり
  setup: () => {
    return {
      handler: async (path: string) => {
        await import('launch-editor').then(r => r.default(path))
      }
    }
  }
})
```

## エラーハンドリング

### クライアント側

```typescript
try {
  const sessions = await rpc.value['vite:rolldown:list-sessions']()
} catch (e) {
  console.error('Failed to fetch sessions:', e)
  connectionState.error = e
}
```

### サーバー側

```typescript
export const rolldownListSessions = defineRpcFunction({
  name: 'vite:rolldown:list-sessions',
  type: 'query',
  setup: (context) => {
    const manager = getLogsManager(context)
    return {
      handler: async () => {
        try {
          const list = await manager.list()
          return list.sort((a, b) => b.timestamp - a.timestamp)
        } catch (e) {
          console.error('[rolldown] Failed to list sessions:', e)
          throw new Error('Failed to list sessions')
        }
      }
    }
  }
})
```

## パフォーマンス

### キャッシング

- `type: 'static'` の関数は結果がキャッシュされる
- 静的ビルドモードでは`.vdt-rpc-dump.json`にダンプされる

### 非同期処理

- すべてのRPC関数はPromiseベース
- 並列実行が可能

```typescript
const [sessions, packages] = await Promise.all([
  rpc.value['vite:rolldown:list-sessions'](),
  rpc.value['vite:rolldown:get-packages']({ session: 'latest' })
])
```

## 関連ファイル

- `packages/vite/src/node/rpc/functions/rolldown-list-sessions.ts` - セッション一覧RPC
- `packages/vite/src/node/rpc/functions/rolldown-get-module-info.ts` - モジュール詳細RPC
- `packages/vite/src/node/rolldown/logs-manager.ts` - ログ管理
- `packages/vite/src/app/composables/rpc.ts` - クライアントRPC接続
- `packages/rpc/` - birpc実装

## まとめ

RPCデータ取得の流れ：
1. UIコンポーネントがRPC関数を呼び出し
2. birpcがWebSocketメッセージに変換
3. サーバーがRPCハンドラを実行
4. LogsManagerがファイルシステムからデータ取得
5. 結果をWebSocket経由でクライアントに返却
6. UIがデータをレンダリング

すべてのRPC呼び出しは型安全で、Promise ベースの非同期処理です。
