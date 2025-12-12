# Vite DevTools プラグイン開発ガイド

## 概要

このドキュメントは、Vite DevToolsを拡張するカスタムプラグインの開発方法をまとめたものです。DevToolsプラグインを作成することで、独自のRPC関数、UIタブ、データ分析機能を追加できます。

> **更新履歴**
> - 2024-12: v0.0.0-alpha.19対応（upstream 1b65b11）
>   - ⚠️ **破壊的変更**: クライアントスクリプトAPI刷新
>   - イベントシステム導入
>   - カスタムレンダラーサポート
>   - `ctx.clientRpc`登録サポート
>   - RPC関数配置変更（internal/public分離）
> - 初版: v0.0.0-alpha.6対応（upstream 8f2fc0e）

## プラグインとは

Vite DevToolsでは、「プラグイン」は以下の2つの意味があります：

1. **DevToolsプラグイン**: DevTools自体を拡張するプラグイン（本ドキュメントの対象）
2. **Viteプラグイン**: Viteのビルドプロセスに介入するプラグイン（DevToolsで分析される対象）

本ドキュメントでは、**DevToolsプラグイン**の開発方法を説明します。

## プラグインアーキテクチャ

### 基本構造

DevToolsプラグインは、通常のViteプラグインに`devtools`プロパティを追加したものです：

```typescript
import type { PluginWithDevTools } from '@vitejs/devtools-kit'

export function MyDevToolsPlugin(): PluginWithDevTools {
  return {
    name: 'my-devtools-plugin',
    devtools: {
      setup(ctx) {
        // プラグインのセットアップ処理
        // RPC関数の登録、UIの追加など
      }
    }
  }
}
```

### 主要なAPI

#### 1. `defineRpcFunction` - RPC関数の定義

**場所**: `@vitejs/devtools-kit`

**用途**: クライアント（UI）からサーバー（Node.js）へのRPC関数を定義

**型定義**:
```typescript
function defineRpcFunction<
  NAME extends string,
  TYPE extends RpcFunctionType,
  ARGS extends any[],
  RETURN = void,
>(
  definition: RpcFunctionDefinition<NAME, TYPE, ARGS, RETURN>
): RpcFunctionDefinition<NAME, TYPE, ARGS, RETURN>

// RpcFunctionType
type RpcFunctionType = 'static' | 'action' | 'query'
```

#### 2. `DevToolsNodeContext` - プラグインコンテキスト

**場所**: `@vitejs/devtools-kit`

**定義**:
```typescript
interface DevToolsNodeContext {
  // プロジェクト情報
  readonly cwd: string
  readonly mode: 'dev' | 'build'
  readonly viteConfig: ResolvedConfig
  readonly viteServer?: ViteDevServer

  // API
  rpc: RpcFunctionsHost       // RPC関数の登録・管理
  docks: DevToolsDockHost     // UIタブの登録・管理
  views: DevToolsViewHost     // 静的ファイルのホスト
}
```

#### 3. `RpcFunctionsHost` - RPC関数ホスト

**API**:
```typescript
interface RpcFunctionsHost {
  context: DevToolsNodeContext
  readonly functions: DevToolsRpcServerFunctions
  readonly definitions: Map<string, RpcFunctionDefinition<...>>
  register: (fn: RpcFunctionDefinition<...>) => void
  update: (fn: RpcFunctionDefinition<...>) => void
}
```

#### 4. `DevToolsDockHost` - UIタブホスト

**API**:
```typescript
interface DevToolsDockHost {
  views: Map<string, DevToolsDockEntry>
  register: (entry: DevToolsDockEntry) => void
  update: (entry: DevToolsDockEntry) => void
  values: () => DevToolsDockEntry[]
}
```

#### 5. `DevToolsViewHost` - 静的ファイルホスト

**API**:
```typescript
interface DevToolsViewHost {
  hostStatic: (baseUrl: string, distDir: string) => void
}
```

## RPC関数の開発

### RPC関数のタイプ

#### 1. `static` - 静的データ

**用途**: キャッシュ・ダンプ可能な静的データを返す関数

**特徴**:
- ビルド時に一度実行され、結果がキャッシュされる
- 静的ビルドモードで`.vdt-rpc-dump.json`にダンプされる
- リアルタイム性が不要なデータに適している

**実装例**:
```typescript
// packages/vite/src/node/rpc/functions/get-payload.ts
import { defineRpcFunction } from '@vitejs/devtools-kit'

export const getPayload = defineRpcFunction({
  name: 'vite:get-payload',
  type: 'static',
  setup: () => {
    return {
      handler: async () => ({
        timestamp: Date.now(),
      }),
    }
  },
})
```

**使用例**:
- ビルドメタデータ
- 設定情報
- バージョン情報

#### 2. `query` - クエリ

**用途**: リソースをクエリして動的データを返す関数

**特徴**:
- 呼び出されるたびに実行される
- 最新のデータを取得する必要がある場合に使用
- パラメータを受け取れる

**実装例**:
```typescript
// packages/vite/src/node/rpc/functions/rolldown-list-sessions.ts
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

**使用例**:
- セッション一覧の取得
- モジュール詳細の取得
- ファイルシステムの読み取り

#### 3. `action` - アクション

**用途**: 副作用のあるアクションを実行する関数

**特徴**:
- ファイルシステムの変更
- 外部プロセスの起動
- エディタを開くなどのアクション

**実装例**:
```typescript
// packages/core/src/node/rpc/open-in-editor.ts
import { defineRpcFunction } from '@vitejs/devtools-kit'

export const openInEditor = defineRpcFunction({
  name: 'vite:core:open-in-editor',
  type: 'action',
  setup: () => {
    return {
      handler: async (path: string) => {
        await import('launch-editor').then(r => r.default(path))
      },
    }
  },
})
```

**使用例**:
- エディタでファイルを開く
- Finderでフォルダを開く
- ビルドの実行
- ファイルの削除

### RPC関数の命名規則

**推奨フォーマット**: `<namespace>:<category>:<action>`

**例**:
- `vite:core:open-in-editor` - コア機能、エディタを開く
- `vite:rolldown:list-sessions` - Rolldown関連、セッション一覧
- `vite:rolldown:get-module-info` - Rolldown関連、モジュール情報取得

**名前空間の例**:
- `vite:core:` - DevToolsコア機能
- `vite:rolldown:` - Rolldown統合
- `vite:` - Vite関連の一般機能
- `my-plugin:` - カスタムプラグイン（独自の名前空間を使用）

### コンテキストの活用

`setup`関数は`DevToolsNodeContext`を受け取ります。これを使って：

```typescript
export const myRpcFunction = defineRpcFunction({
  name: 'my-plugin:get-info',
  type: 'query',
  setup: (context) => {
    // コンテキストから情報を取得
    const cwd = context.cwd
    const viteConfig = context.viteConfig
    const mode = context.mode

    return {
      handler: async () => {
        // コンテキストを利用した処理
        return {
          projectRoot: cwd,
          buildMode: mode,
          plugins: viteConfig.plugins.map(p => p.name),
        }
      },
    }
  },
})
```

### 型安全なRPC関数

TypeScriptの型推論を活用して型安全なRPC関数を定義：

```typescript
interface MyData {
  id: string
  name: string
  count: number
}

export const getMyData = defineRpcFunction({
  name: 'my-plugin:get-data',
  type: 'query',
  setup: (context) => {
    return {
      // 引数と戻り値の型を明示
      handler: async (id: string): Promise<MyData> => {
        // データ取得処理
        return {
          id,
          name: 'Example',
          count: 42,
        }
      },
    }
  },
})
```

## プラグインの作成

### 基本的なプラグイン

```typescript
// plugins/my-devtools-plugin.ts
import type { PluginWithDevTools } from '@vitejs/devtools-kit'
import { defineRpcFunction } from '@vitejs/devtools-kit'

// RPC関数を定義
const myRpcFunction = defineRpcFunction({
  name: 'my-plugin:hello',
  type: 'query',
  setup: () => {
    return {
      handler: async (name: string) => {
        return `Hello, ${name}!`
      },
    }
  },
})

// プラグインをエクスポート
export function MyDevToolsPlugin(): PluginWithDevTools {
  return {
    name: 'my-devtools-plugin',
    devtools: {
      setup(ctx) {
        // RPC関数を登録
        ctx.rpc.register(myRpcFunction)
      }
    }
  }
}
```

### UIタブを追加するプラグイン

```typescript
// plugins/my-devtools-ui-plugin.ts
import type { PluginWithDevTools } from '@vitejs/devtools-kit'
import { defineRpcFunction } from '@vitejs/devtools-kit'
import { resolve } from 'node:path'

export function MyDevToolsUIPlugin(): PluginWithDevTools {
  return {
    name: 'my-devtools-ui-plugin',
    devtools: {
      setup(ctx) {
        // RPC関数を登録
        ctx.rpc.register(myRpcFunction)

        // 静的ファイルをホスト
        ctx.views.hostStatic(
          '/.my-devtools-ui',
          resolve(__dirname, '../ui/dist')
        )

        // UIタブを登録（iframeタイプ）
        ctx.docks.register({
          id: 'my-plugin',
          title: 'My Plugin',
          icon: 'https://example.com/icon.svg',
          type: 'iframe',
          url: '/.my-devtools-ui/',
        })
      }
    }
  }
}
```

### 複数のRPC関数を持つプラグイン

```typescript
// plugins/my-advanced-plugin/index.ts
import type { PluginWithDevTools } from '@vitejs/devtools-kit'
import { getInfo } from './functions/get-info'
import { listItems } from './functions/list-items'
import { doAction } from './functions/do-action'

// RPC関数の配列
const rpcFunctions = [
  getInfo,
  listItems,
  doAction,
] as const

export function MyAdvancedPlugin(): PluginWithDevTools {
  return {
    name: 'my-advanced-plugin',
    devtools: {
      setup(ctx) {
        // すべてのRPC関数を登録
        for (const fn of rpcFunctions) {
          ctx.rpc.register(fn)
        }
      }
    }
  }
}

// TypeScript型定義をエクスポート
export type ServerFunctions = RpcDefinitionsToFunctions<typeof rpcFunctions>

declare module '@vitejs/devtools-kit' {
  export interface DevToolsRpcServerFunctions extends ServerFunctions {}
}
```

```typescript
// plugins/my-advanced-plugin/functions/get-info.ts
import { defineRpcFunction } from '@vitejs/devtools-kit'

export const getInfo = defineRpcFunction({
  name: 'my-plugin:get-info',
  type: 'static',
  setup: (context) => {
    return {
      handler: async () => ({
        version: '1.0.0',
        cwd: context.cwd,
      }),
    }
  },
})
```

```typescript
// plugins/my-advanced-plugin/functions/list-items.ts
import { defineRpcFunction } from '@vitejs/devtools-kit'

export const listItems = defineRpcFunction({
  name: 'my-plugin:list-items',
  type: 'query',
  setup: (context) => {
    return {
      handler: async () => {
        // データ取得ロジック
        return ['item1', 'item2', 'item3']
      },
    }
  },
})
```

```typescript
// plugins/my-advanced-plugin/functions/do-action.ts
import { defineRpcFunction } from '@vitejs/devtools-kit'

export const doAction = defineRpcFunction({
  name: 'my-plugin:do-action',
  type: 'action',
  setup: () => {
    return {
      handler: async (param: string) => {
        console.log('Action executed with:', param)
      },
    }
  },
})
```

## プラグインの配置場所

### オプション1: プロジェクト内に配置（推奨）

**ディレクトリ構造**:
```
my-vite-project/
├── vite.config.ts
├── plugins/
│   └── my-devtools-plugin.ts
│       または
│   └── my-devtools-plugin/
│       ├── index.ts
│       ├── functions/
│       │   ├── get-info.ts
│       │   └── list-items.ts
│       └── ui/          # オプション: カスタムUI
│           └── dist/
└── src/
```

**vite.config.ts**:
```typescript
import { defineConfig } from 'vite'
import { DevTools } from '@vitejs/devtools'
import { MyDevToolsPlugin } from './plugins/my-devtools-plugin'

export default defineConfig({
  plugins: [
    DevTools(),
    MyDevToolsPlugin(),
  ],
})
```

**メリット**:
- プロジェクト固有の分析機能を追加できる
- セットアップが簡単
- プロジェクトと一緒にバージョン管理できる

### オプション2: npmパッケージとして配布

**ディレクトリ構造**:
```
vite-devtools-my-plugin/         # 別リポジトリ
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts                  # プラグインエントリー
│   ├── functions/
│   │   ├── get-info.ts
│   │   └── list-items.ts
│   └── ui/                       # オプション: カスタムUI
│       ├── App.vue
│       └── main.ts
├── dist/                         # ビルド出力
└── README.md
```

**package.json**:
```json
{
  "name": "vite-devtools-my-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "peerDependencies": {
    "@vitejs/devtools-kit": "^0.0.0-alpha.6",
    "vite": "^6.0.0"
  }
}
```

**使用方法**:
```bash
# インストール
pnpm add -D vite-devtools-my-plugin
```

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import { DevTools } from '@vitejs/devtools'
import { MyPlugin } from 'vite-devtools-my-plugin'

export default defineConfig({
  plugins: [
    DevTools(),
    MyPlugin(),
  ],
})
```

**メリット**:
- 複数のプロジェクトで再利用できる
- npmで配布可能
- 独立したバージョン管理

## UIタブの種類

DevToolsでは3種類のUIタブを追加できます：

### 1. iframeタイプ

**用途**: 独自のWebアプリケーションをiframeで表示

```typescript
ctx.docks.register({
  id: 'my-iframe-view',
  title: 'My View',
  icon: 'https://example.com/icon.svg',
  type: 'iframe',
  url: '/.my-devtools-ui/',
  frameId: 'my-frame',  // オプション: 複数タブで同じiframeを共有
})
```

**特徴**:
- 完全に独立したUIを実装可能
- Vue、React等、任意のフレームワークを使用可能
- DevTools UIとは別のスタイリング

### 2. Web Componentタイプ

**用途**: Web Componentとして実装されたUIを表示

```typescript
ctx.docks.register({
  id: 'my-webcomponent-view',
  title: 'My Component',
  icon: 'https://example.com/icon.svg',
  type: 'webcomponent',
  from: '/.my-devtools-ui/component.js',  // コンポーネントのスクリプト
  import: 'my-custom-element',            // エレメント名
})
```

**特徴**:
- DevTools UIと統合しやすい
- スタンダードなWeb技術
- 軽量

### 3. Actionタイプ

**用途**: クリック時にアクションを実行するボタン

```typescript
ctx.docks.register({
  id: 'my-action',
  title: 'Run Action',
  icon: 'https://example.com/icon.svg',
  type: 'action',
  importFrom: '/.my-devtools-ui/action.js',
  importName: 'default',  // デフォルト: 'default'
})
```

**特徴**:
- 軽量なアクション
- UIを開かずに実行
- 例: ビルドの実行、キャッシュのクリア

## 実装例: カスタム分析プラグイン

### シナリオ

プロジェクトのImport文を分析して、循環依存を検出するプラグインを作成します。

### 実装

```typescript
// plugins/import-analyzer/index.ts
import type { PluginWithDevTools } from '@vitejs/devtools-kit'
import { defineRpcFunction } from '@vitejs/devtools-kit'
import { analyzeImports } from './analyzer'

interface CircularDependency {
  chain: string[]
}

// RPC関数: 循環依存を検出
const detectCircularDeps = defineRpcFunction({
  name: 'import-analyzer:detect-circular',
  type: 'query',
  setup: (context) => {
    return {
      handler: async (): Promise<CircularDependency[]> => {
        const result = await analyzeImports(context.cwd)
        return result.circularDeps
      },
    }
  },
})

// RPC関数: インポートグラフを取得
const getImportGraph = defineRpcFunction({
  name: 'import-analyzer:get-graph',
  type: 'query',
  setup: (context) => {
    return {
      handler: async () => {
        const result = await analyzeImports(context.cwd)
        return result.graph
      },
    }
  },
})

// プラグイン
export function ImportAnalyzerPlugin(): PluginWithDevTools {
  return {
    name: 'import-analyzer-plugin',
    devtools: {
      setup(ctx) {
        // RPC関数を登録
        ctx.rpc.register(detectCircularDeps)
        ctx.rpc.register(getImportGraph)

        // UIを登録（オプション）
        ctx.docks.register({
          id: 'import-analyzer',
          title: 'Import Analyzer',
          icon: 'i-ph-graph-duotone',
          type: 'iframe',
          url: '/.import-analyzer-ui/',
        })
      }
    }
  }
}
```

```typescript
// plugins/import-analyzer/analyzer.ts
import { readdir, readFile } from 'node:fs/promises'
import { join } from 'node:path'

export async function analyzeImports(cwd: string) {
  // インポート分析ロジック
  const files = await findSourceFiles(cwd)
  const imports = new Map<string, string[]>()

  for (const file of files) {
    const content = await readFile(file, 'utf-8')
    const fileImports = extractImports(content)
    imports.set(file, fileImports)
  }

  return {
    graph: Object.fromEntries(imports),
    circularDeps: detectCycles(imports),
  }
}

function extractImports(content: string): string[] {
  const importRegex = /import .+ from ['"](.+)['"]/g
  const matches = content.matchAll(importRegex)
  return Array.from(matches, m => m[1])
}

function detectCycles(imports: Map<string, string[]>): any[] {
  // 循環依存検出アルゴリズム
  // ...
  return []
}

async function findSourceFiles(dir: string): Promise<string[]> {
  // ソースファイルを再帰的に検索
  // ...
  return []
}
```

## ベストプラクティス

### 1. 名前空間を使用する

```typescript
// ❌ 名前空間なし
name: 'get-info'

// ✅ 名前空間あり
name: 'my-plugin:get-info'
```

### 2. 型安全性を確保する

```typescript
// ✅ 型を明示
export const getInfo = defineRpcFunction({
  name: 'my-plugin:get-info',
  type: 'query',
  setup: (context) => {
    return {
      handler: async (id: string): Promise<MyInfoType> => {
        // 型安全な実装
      },
    }
  },
})
```

### 3. エラーハンドリング

```typescript
export const getData = defineRpcFunction({
  name: 'my-plugin:get-data',
  type: 'query',
  setup: (context) => {
    return {
      handler: async (id: string) => {
        try {
          // データ取得処理
          const data = await fetchData(id)
          return data
        }
        catch (error) {
          console.error('[my-plugin] Failed to fetch data:', error)
          throw new Error(`Failed to fetch data for ${id}`)
        }
      },
    }
  },
})
```

### 4. パフォーマンスを考慮する

```typescript
// ✅ 重い処理はキャッシュする
export const getExpensiveData = defineRpcFunction({
  name: 'my-plugin:get-expensive-data',
  type: 'static',  // staticにしてキャッシュ
  setup: (context) => {
    return {
      handler: async () => {
        // 一度だけ実行される重い処理
        return await computeExpensiveData()
      },
    }
  },
})
```

### 5. ドキュメントを書く

```typescript
/**
 * プロジェクトのインポート構造を分析して循環依存を検出します。
 *
 * @returns 循環依存のリスト。各要素はファイルパスのチェーンを含みます。
 *
 * @example
 * ```typescript
 * const circularDeps = await rpc['import-analyzer:detect-circular']()
 * console.log(circularDeps)
 * // [{ chain: ['a.ts', 'b.ts', 'c.ts', 'a.ts'] }]
 * ```
 */
export const detectCircularDeps = defineRpcFunction({
  // ...
})
```

## デバッグ

### RPC関数のデバッグ

```typescript
export const myFunction = defineRpcFunction({
  name: 'my-plugin:debug',
  type: 'query',
  setup: (context) => {
    console.log('[my-plugin] Setup called with context:', {
      cwd: context.cwd,
      mode: context.mode,
    })

    return {
      handler: async (param: string) => {
        console.log('[my-plugin] Handler called with param:', param)

        try {
          const result = await doSomething(param)
          console.log('[my-plugin] Result:', result)
          return result
        }
        catch (error) {
          console.error('[my-plugin] Error:', error)
          throw error
        }
      },
    }
  },
})
```

### DevTools Console

ブラウザのDevTools Consoleで、RPC関数を直接呼び出してテストできます：

```javascript
// クライアント側のRPCオブジェクトにアクセス
const rpc = useRpc()

// RPC関数を呼び出し
const result = await rpc.value['my-plugin:debug']('test')
console.log(result)
```

## トラブルシューティング

### プラグインが読み込まれない

**原因**:
- プラグインの配列に追加されていない
- DevToolsより後にプラグインを追加している

**解決方法**:
```typescript
// ✅ 正しい順序
export default defineConfig({
  plugins: [
    DevTools(),        // DevToolsを先に
    MyPlugin(),        // カスタムプラグインを後に
  ],
})

// ❌ 間違った順序
export default defineConfig({
  plugins: [
    MyPlugin(),        // DevToolsの前では動作しない
    DevTools(),
  ],
})
```

### RPC関数が登録されない

**原因**:
- `ctx.rpc.register()`を呼び出していない
- RPC関数の名前が重複している

**解決方法**:
```typescript
export function MyPlugin(): PluginWithDevTools {
  return {
    name: 'my-plugin',
    devtools: {
      setup(ctx) {
        // ✅ 必ず register() を呼び出す
        ctx.rpc.register(myRpcFunction)
      }
    }
  }
}
```

### 型エラーが出る

**原因**:
- `@vitejs/devtools-kit`がインストールされていない
- 型定義のエクスポートが不足

**解決方法**:
```bash
# 依存関係をインストール
pnpm add -D @vitejs/devtools-kit
```

```typescript
// 型定義をエクスポート
import type { RpcDefinitionsToFunctions } from '@vitejs/devtools-kit'

declare module '@vitejs/devtools-kit' {
  export interface DevToolsRpcServerFunctions extends ServerFunctions {}
}
```

## 参考実装

### 既存のプラグイン実装

Vite DevToolsのソースコードには、参考になる実装例があります：

#### 1. packages/core/src/node/rpc/
**組み込みRPC関数**:
- `list-rpc-functions.ts` - RPC関数一覧
- `list-dock-entries.ts` - UIタブ一覧
- `open-in-editor.ts` - エディタを開く（action）
- `open-in-finder.ts` - Finderを開く（action）

#### 2. packages/vite/src/node/rpc/functions/
**Rolldown統合のRPC関数**:
- `rolldown-list-sessions.ts` - セッション一覧（query）
- `rolldown-get-session-summary.ts` - セッション詳細（query）
- `rolldown-get-module-info.ts` - モジュール詳細（query）
- `get-payload.ts` - ペイロード取得（static）

#### 3. packages/vite/src/node/plugin.ts
**プラグイン実装の例**:
- `DevToolsViteUI()` - RPC関数登録、UI登録の完全な例

### ファイル構成の参考

```
packages/vite/src/node/
├── plugin.ts                     # プラグインエントリー
├── rpc/
│   ├── index.ts                  # RPC関数のエクスポート
│   ├── utils.ts                  # 共通ユーティリティ
│   └── functions/
│       ├── get-payload.ts
│       ├── rolldown-list-sessions.ts
│       ├── rolldown-get-session-summary.ts
│       └── ...
└── rolldown/
    ├── logs-manager.ts           # データ管理
    └── events-manager.ts
```

## まとめ

### プラグイン開発の手順

1. **RPC関数を定義**:
   ```typescript
   const myRpcFunction = defineRpcFunction({ ... })
   ```

2. **プラグインを作成**:
   ```typescript
   export function MyPlugin(): PluginWithDevTools {
     return {
       name: 'my-plugin',
       devtools: { setup(ctx) { ... } }
     }
   }
   ```

3. **プラグインを配置**:
   - プロジェクト内: `plugins/my-plugin.ts`
   - npmパッケージ: 別リポジトリで開発

4. **プラグインを登録**:
   ```typescript
   // vite.config.ts
   plugins: [DevTools(), MyPlugin()]
   ```

5. **テスト**:
   - `pnpm dev` または `pnpm build`
   - DevTools UIでRPC関数を呼び出し

### 利用可能なAPI一覧

| API | 用途 | 場所 |
|-----|------|------|
| `defineRpcFunction` | RPC関数定義 | `@vitejs/devtools-kit` |
| `PluginWithDevTools` | プラグイン型 | `@vitejs/devtools-kit` |
| `DevToolsNodeContext` | コンテキスト型 | `@vitejs/devtools-kit` |
| `ctx.rpc.register()` | RPC関数登録 | `DevToolsNodeContext.rpc` |
| `ctx.docks.register()` | UIタブ登録 | `DevToolsNodeContext.docks` |
| `ctx.views.hostStatic()` | 静的ファイルホスト | `DevToolsNodeContext.views` |

### プラグインの配置場所

| 方法 | 場所 | 適用範囲 |
|------|------|----------|
| プロジェクト内 | `plugins/my-plugin.ts` | 単一プロジェクト |
| npmパッケージ | 別リポジトリ → `node_modules/` | 複数プロジェクト |

### 次のステップ

- 既存のプラグイン実装（packages/vite/src/node/plugin.ts）を参照
- RPC関数の実装例（packages/vite/src/node/rpc/functions/）を確認
- 独自の分析機能を実装してDevToolsを拡張

## 破壊的変更 (v0.0.0-alpha.19)

v0.0.0-alpha.19で以下の破壊的変更が行われました。既存のプラグインをアップグレードする際は注意してください。

### クライアントスクリプトAPI刷新

**変更内容**: クライアントスクリプトのAPIが全面的に刷新されました。

**旧API**:
```typescript
// v0.0.0-alpha.6以前
ctx.docks.register({
  id: 'my-view',
  type: 'iframe',
  // クライアントスクリプトは毎回実行
})
```

**新API**:
```typescript
// v0.0.0-alpha.19以降
// クライアントスクリプトは1回のみ実行
// 状態変更はイベントで検知
```

### イベントシステム導入

**変更内容**: クライアントスクリプトは1回のみ実行され、状態変更はイベントで通知されます。

**新しいイベントファイル**: `packages/kit/src/types/events.ts`

```typescript
// イベントを購読
ctx.on('dock:update', (entry) => {
  // ドックエントリーが更新された
})
```

### DockClientScriptコンテキスト変更

**変更内容**: `DockClientScript`のコンテキストAPIが変更されました。

**新しいファイル**: `packages/kit/src/client/client-script.ts`

### カスタムレンダラーサポート

**新機能**: 独自のUIレンダラーを定義できるようになりました。

**UIコンポーネント**: `ViewCustomRenderer.vue`

```typescript
ctx.docks.register({
  id: 'my-custom-view',
  type: 'custom-renderer',
  renderer: MyCustomRenderer,
})
```

### `ctx.clientRpc` 登録サポート

**新機能**: クライアント側RPCを登録できるようになりました。

**新しいファイル**: `packages/kit/src/client/rpc.ts`

```typescript
// クライアント側でRPC関数を定義
ctx.clientRpc.register({
  name: 'my-client-function',
  handler: async () => { /* ... */ }
})
```

### RPC関数配置変更

**変更内容**: RPC関数が`internal/`と`public/`に分離されました。

**旧構造**:
```
packages/core/src/node/rpc/
├── list-rpc-functions.ts
├── list-dock-entries.ts
├── open-in-editor.ts
└── open-in-finder.ts
```

**新構造**:
```
packages/core/src/node/rpc/
├── internal/
│   ├── rpc-server-list.ts      (旧: list-rpc-functions.ts)
│   ├── docks-list.ts           (新規)
│   ├── docks-on-launch.ts      (新規)
│   ├── terminals-list.ts       (新規)
│   └── terminals-read.ts       (新規)
└── public/
    ├── open-in-editor.ts
    └── open-in-finder.ts
```

### 移行ガイド

1. **クライアントスクリプトの更新**:
   - 毎回実行される前提のコードをイベントベースに変更
   - `ctx.on()`でイベントを購読

2. **RPC関数のインポートパス更新**:
   - `vite:core:list-dock-entries` → 内部APIに変更
   - 公開APIは`public/`配下を参照

3. **カスタムレンダラーへの移行**:
   - iframeからカスタムレンダラーへの移行を検討
   - より統合されたUXを提供可能

## 参考リンク

- [Vite DevTools Repository](https://github.com/vitejs/devtools)
- [packages/kit - Core API](https://github.com/vitejs/devtools/tree/main/packages/kit)
- [packages/vite - Vite Integration Example](https://github.com/vitejs/devtools/tree/main/packages/vite)
