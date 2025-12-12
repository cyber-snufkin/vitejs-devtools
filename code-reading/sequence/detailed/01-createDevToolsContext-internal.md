# ファイル詳細: createDevToolsContext() 内部処理

## 概要

`createDevToolsContext()`関数内部の詳細な処理フローを、ファイル・関数・メソッドレベルで可視化。

## 対象ファイル

**メインファイル**: `packages/core/src/node/context.ts`

**関連ファイル**:
- `packages/core/src/node/host-functions.ts` - RpcFunctionsHost
- `packages/core/src/node/host-docks.ts` - DevToolsDockHost
- `packages/core/src/node/host-views.ts` - DevToolsViewHost
- `packages/core/src/node/rpc/index.ts` - builtinRpcFunctions

## 関数シグネチャ

```typescript
export async function createDevToolsContext(
  viteConfig: ResolvedConfig,
  viteServer?: ViteDevServer,
): Promise<DevToolsNodeContext>
```

**場所**: packages/core/src/node/context.ts:11-55

## 処理シーケンス

```mermaid
sequenceDiagram
    participant Caller as 呼び出し元<br/>(CLI/Plugin)
    participant createContext as createDevToolsContext()<br/>context.ts:11-55
    participant ContextObj as DevToolsNodeContext<br/>Object
    participant RpcHost as RpcFunctionsHost<br/>host-functions.ts
    participant RpcHostProxy as Proxy<br/>(functions)
    participant DocksHost as DevToolsDockHost<br/>host-docks.ts
    participant ViewsHost as DevToolsViewHost<br/>host-views.ts
    participant BuiltinRpc as builtinRpcFunctions<br/>rpc/index.ts
    participant Plugin as Vite Plugin<br/>(devtools property)

    Caller->>createContext: createDevToolsContext(<br/>  viteConfig,<br/>  viteServer<br/>)
    activate createContext

    Note over createContext: Line 15: cwd = viteConfig.root

    createContext->>ContextObj: context = {<br/>  cwd,<br/>  viteConfig,<br/>  viteServer,<br/>  mode: command === 'serve' ? 'dev' : 'build',<br/>  rpc: undefined!,<br/>  docks: undefined!,<br/>  views: undefined!<br/>}
    activate ContextObj
    Note over ContextObj: Line 17-25:<br/>初期オブジェクト作成<br/>rpc, docks, views は後で設定

    createContext->>RpcHost: new RpcFunctionsHost(context)
    activate RpcHost

    Note over RpcHost: Line 7-34 (host-functions.ts):<br/>constructor実行

    RpcHost->>RpcHost: definitions = new Map()
    Note over RpcHost: Line 4:<br/>RPC関数定義を格納するMap

    RpcHost->>RpcHostProxy: functions = new Proxy({}, {...})
    activate RpcHostProxy

    Note over RpcHostProxy: Line 12-33:<br/>Proxy作成<br/>- get: definitions.get(prop)<br/>- has: definitions.has(prop)<br/>- ownKeys: definitions.keys()

    RpcHostProxy-->>RpcHost: Proxy object
    deactivate RpcHostProxy

    RpcHost-->>createContext: rpcHost
    deactivate RpcHost

    createContext->>DocksHost: new DevToolsDockHost(context)
    activate DocksHost

    Note over DocksHost: Line 5-8 (host-docks.ts):<br/>constructor実行

    DocksHost->>DocksHost: views = new Map()
    Note over DocksHost: Line 3:<br/>UIタブ定義を格納するMap

    DocksHost-->>createContext: docksHost
    deactivate DocksHost

    createContext->>ViewsHost: new DevToolsViewHost(context)
    activate ViewsHost

    Note over ViewsHost: constructor実行

    ViewsHost->>ViewsHost: buildStaticDirs = []
    Note over ViewsHost: 静的ファイルディレクトリのリスト

    ViewsHost-->>createContext: viewsHost
    deactivate ViewsHost

    createContext->>ContextObj: context.rpc = rpcHost<br/>context.docks = docksHost<br/>context.views = viewsHost
    Note over ContextObj: Line 29-31:<br/>ホストオブジェクトを設定

    Note over createContext: Line 33-36:<br/>組み込みRPC関数を登録

    loop builtinRpcFunctions配列
        createContext->>BuiltinRpc: fn = builtinRpcFunctions[i]
        activate BuiltinRpc

        Note over BuiltinRpc: Line 7-12 (rpc/index.ts):<br/>組み込みRPC関数リスト<br/>- listRpcFunctions<br/>- listDockEntries<br/>- openInEditor<br/>- openInFinder

        BuiltinRpc-->>createContext: RpcFunctionDefinition
        deactivate BuiltinRpc

        createContext->>RpcHost: rpcHost.register(fn)
        activate RpcHost

        Note over RpcHost: Line 36-41 (host-functions.ts):<br/>register()メソッド

        RpcHost->>RpcHost: if (definitions.has(fn.name))<br/>  throw Error
        Note over RpcHost: 重複チェック

        RpcHost->>RpcHost: definitions.set(fn.name, fn)
        Note over RpcHost: Line 40:<br/>Mapに追加

        RpcHost-->>createContext: void
        deactivate RpcHost
    end

    Note over createContext: Line 38-39:<br/>Viteプラグインからdevtoolsプロパティを抽出

    createContext->>createContext: plugins = viteConfig.plugins<br/>  .filter(plugin => 'devtools' in plugin)

    Note over createContext: Line 41-52:<br/>各プラグインのsetup()を実行

    loop plugins配列
        alt plugin.devtools?.setup が存在
            createContext->>createContext: debug(`Setting up plugin ${plugin.name}`)
            Note over createContext: Line 45:<br/>デバッグログ出力

            createContext->>Plugin: await plugin.devtools.setup(context)
            activate Plugin

            Note over Plugin: プラグインのセットアップ実行:<br/>- RPC関数登録<br/>- UIタブ登録<br/>- 静的ファイルホスト設定

            Plugin->>RpcHost: ctx.rpc.register(customRpcFn)
            activate RpcHost
            RpcHost->>RpcHost: definitions.set(fn.name, fn)
            RpcHost-->>Plugin: void
            deactivate RpcHost

            Plugin->>DocksHost: ctx.docks.register(uiTab)
            activate DocksHost
            DocksHost->>DocksHost: views.set(view.id, view)
            DocksHost-->>Plugin: void
            deactivate DocksHost

            Plugin->>ViewsHost: ctx.views.hostStatic(url, dir)
            activate ViewsHost
            ViewsHost->>ViewsHost: buildStaticDirs.push({baseUrl, distDir})
            ViewsHost-->>Plugin: void
            deactivate ViewsHost

            Plugin-->>createContext: setup完了
            deactivate Plugin

        else plugin.devtools?.setup が存在しない
            Note over createContext: Line 42-43:<br/>スキップ (continue)
        end

        alt エラー発生
            createContext->>createContext: console.error(<br/>  `Error setting up plugin ${plugin.name}:`,<br/>  error<br/>)
            Note over createContext: Line 49:<br/>エラーログ出力

            createContext->>createContext: throw error
            Note over createContext: Line 50:<br/>エラーを再スロー
        end
    end

    createContext-->>Caller: DevToolsNodeContext
    deactivate createContext
    deactivate ContextObj

    Note over ContextObj: 返却されるオブジェクト:<br/>{<br/>  cwd,<br/>  mode,<br/>  viteConfig,<br/>  viteServer,<br/>  rpc: RpcFunctionsHost,<br/>  docks: DevToolsDockHost,<br/>  views: DevToolsViewHost<br/>}
```

## 詳細説明

### ステップ1: コンテキストオブジェクト初期化

**コード**: context.ts:17-25

```typescript
const context: DevToolsNodeContext = {
  cwd,
  viteConfig,
  viteServer,
  mode: viteConfig.command === 'serve' ? 'dev' : 'build',
  rpc: undefined!,
  docks: undefined!,
  views: undefined!,
}
```

**処理内容**:
- `cwd`: Viteプロジェクトのルートディレクトリ
- `mode`: 'dev'（開発モード）または 'build'（ビルドモード）
- `rpc`, `docks`, `views`: 一時的に`undefined!`（次のステップで設定）

### ステップ2: RpcFunctionsHost 作成

**コード**: context.ts:26、host-functions.ts:7-34

```typescript
const rpcHost = new RpcFunctionsHost(context)
```

**RpcFunctionsHostコンストラクタ**:

```typescript
constructor(public readonly context: DevToolsNodeContext) {
  const definitions = this.definitions
  const self = this
  this.functions = new Proxy({}, {
    get(_, prop) {
      const definition = definitions.get(prop as string)
      if (!definition)
        return undefined
      return getRpcHandler(definition, self.context)
    },
    has(_, prop) {
      return definitions.has(prop as string)
    },
    getOwnPropertyDescriptor(_, prop) {
      return {
        value: definitions.get(prop as string)?.handler,
        configurable: true,
        enumerable: true,
      }
    },
    ownKeys() {
      return Array.from(definitions.keys())
    },
  }) as DevToolsRpcServerFunctions
}
```

**Proxyの役割**:
- 動的にRPC関数にアクセス可能
- `rpc.functions['vite:rolldown:list-sessions']` のようにアクセス
- 実際には`definitions` Mapから取得

### ステップ3: DevToolsDockHost 作成

**コード**: context.ts:27、host-docks.ts:5-8

```typescript
const docksHost = new DevToolsDockHost(context)
```

**DevToolsDockHostコンストラクタ**:

```typescript
constructor(public readonly context: DevToolsNodeContext) {
  // views Mapはプロパティとして初期化済み
}
```

**役割**:
- UIタブ（ドック）の管理
- `views` Mapにタブ定義を格納

### ステップ4: DevToolsViewHost 作成

**コード**: context.ts:28

```typescript
const viewsHost = new DevToolsViewHost(context)
```

**役割**:
- 静的ファイルのホスト管理
- `buildStaticDirs` 配列に設定を格納

### ステップ5: コンテキストへの設定

**コード**: context.ts:29-31

```typescript
context.rpc = rpcHost
context.docks = docksHost
context.views = viewsHost
```

**処理内容**:
- 作成したホストオブジェクトをコンテキストに設定
- これで完全な`DevToolsNodeContext`オブジェクトが完成

### ステップ6: 組み込みRPC関数の登録

**コード**: context.ts:33-36

```typescript
for (const fn of builtinRpcFunctions) {
  rpcHost.register(fn)
}
```

**builtinRpcFunctions** (rpc/index.ts:7-12):

```typescript
export const builtinRpcFunctions = [
  listRpcFunctions,     // 'vite:core:list-rpc-functions'
  listDockEntries,      // 'vite:core:list-dock-entries'
  openInEditor,         // 'vite:core:open-in-editor'
  openInFinder,         // 'vite:core:open-in-finder'
] as const
```

**register()メソッド** (host-functions.ts:36-41):

```typescript
register(fn: RpcFunctionDefinition<string, any, any, any>): void {
  if (this.definitions.has(fn.name)) {
    throw new Error(`RPC function "${fn.name}" is already registered`)
  }
  this.definitions.set(fn.name, fn)
}
```

### ステップ7: Viteプラグインのフィルタリング

**コード**: context.ts:39

```typescript
const plugins = viteConfig.plugins.filter(plugin => 'devtools' in plugin)
```

**処理内容**:
- `viteConfig.plugins`配列から`devtools`プロパティを持つプラグインのみ抽出
- 例: `DevToolsViteUI()` プラグイン

### ステップ8: プラグインのセットアップ実行

**コード**: context.ts:41-52

```typescript
for (const plugin of plugins) {
  if (!plugin.devtools?.setup)
    continue
  try {
    debug(`Setting up plugin ${plugin.name}`)
    await plugin.devtools?.setup?.(context)
  }
  catch (error) {
    console.error(`[Vite DevTools] Error setting up plugin ${plugin.name}:`, error)
    throw error
  }
}
```

**プラグインのsetup()例** (DevToolsViteUI):

```typescript
setup(ctx) {
  // RPC関数登録
  for (const fn of rpcFunctions) {
    ctx.rpc.register(fn)  // → rpcHost.register()
  }

  // 静的ファイルホスト
  ctx.views.hostStatic('/.devtools-vite', clientPublicDir)

  // UIタブ登録
  ctx.docks.register({
    id: 'vite',
    title: 'Vite',
    icon: 'https://vite.dev/logo.svg',
    type: 'iframe',
    url: '/.devtools-vite/',
  })
}
```

## クラスとメソッドの詳細

### RpcFunctionsHost

**ファイル**: packages/core/src/node/host-functions.ts

**プロパティ**:
- `definitions: Map<string, RpcFunctionDefinition>` - RPC関数定義のMap
- `functions: DevToolsRpcServerFunctions` - Proxyオブジェクト
- `context: DevToolsNodeContext` - DevToolsコンテキスト

**メソッド**:

#### register(fn)

**場所**: host-functions.ts:36-41

**処理**:
1. 重複チェック: `definitions.has(fn.name)`
2. エラーがなければMapに追加: `definitions.set(fn.name, fn)`

#### update(fn)

**場所**: host-functions.ts:43-48

**処理**:
1. 存在チェック: `definitions.has(fn.name)`
2. 既存の関数を更新: `definitions.set(fn.name, fn)`

### DevToolsDockHost

**ファイル**: packages/core/src/node/host-docks.ts

**プロパティ**:
- `views: Map<string, DevToolsDockEntry>` - UIタブ定義のMap
- `context: DevToolsNodeContext` - DevToolsコンテキスト

**メソッド**:

#### register(view)

**場所**: host-docks.ts:14-19

**処理**:
1. 重複チェック: `views.has(view.id)`
2. Mapに追加: `views.set(view.id, view)`

#### values()

**場所**: host-docks.ts:10-12

**処理**:
- `Array.from(views.values())` - 全UIタブを配列で返す

### DevToolsViewHost

**ファイル**: packages/core/src/node/host-views.ts

**プロパティ**:
- `buildStaticDirs: { baseUrl: string, distDir: string }[]`
- `context: DevToolsNodeContext`

**メソッド**:

#### hostStatic(baseUrl, distDir)

**処理**:
- `buildStaticDirs.push({ baseUrl, distDir })`
- 静的ファイル設定を追加

## データフロー

```
入力: viteConfig, viteServer
  ↓
コンテキストオブジェクト作成
  ↓
ホストオブジェクト作成
  - RpcFunctionsHost (Proxy使用)
  - DevToolsDockHost
  - DevToolsViewHost
  ↓
組み込みRPC関数登録 (4個)
  ↓
Viteプラグインフィルタ
  ↓
各プラグインのsetup()実行
  - カスタムRPC関数登録
  - UIタブ登録
  - 静的ファイル設定
  ↓
出力: DevToolsNodeContext
```

## エラーハンドリング

### RPC関数の重複登録

```typescript
if (this.definitions.has(fn.name)) {
  throw new Error(`RPC function "${fn.name}" is already registered`)
}
```

### プラグインセットアップエラー

```typescript
catch (error) {
  console.error(`[Vite DevTools] Error setting up plugin ${plugin.name}:`, error)
  throw error
}
```

## パフォーマンス考慮

- **Proxy使用**: `functions`オブジェクトは遅延評価（`get`トラップで実行）
- **Map使用**: `definitions`と`views`はMapで高速検索
- **async/await**: プラグインsetup()は非同期で順次実行

## 関連ファイル

- `packages/core/src/node/context.ts` - メイン関数
- `packages/core/src/node/host-functions.ts` - RpcFunctionsHost
- `packages/core/src/node/host-docks.ts` - DevToolsDockHost
- `packages/core/src/node/host-views.ts` - DevToolsViewHost
- `packages/core/src/node/rpc/index.ts` - 組み込みRPC関数
- `packages/kit/src/types/vite-plugin.ts` - DevToolsNodeContext型定義

## まとめ

`createDevToolsContext()`は以下の処理を実行：

1. ✅ 空のコンテキストオブジェクト作成
2. ✅ 3つのホストオブジェクト作成（RPC、Docks、Views）
3. ✅ 組み込みRPC関数を4個登録
4. ✅ Viteプラグインをフィルタ
5. ✅ 各プラグインのsetup()を順次実行
6. ✅ 完全なDevToolsNodeContextを返却

このコンテキストオブジェクトが、DevToolsの全機能の基盤となります。
