# Vite DevTools データモデル

このドキュメントでは、Vite DevToolsが扱うデータ構造と型定義を解説します。

## 概要

DevToolsのデータは3つのレイヤーで構成されています：

```
┌─────────────────────────────────────────────────────────────────┐
│  [1] ソースデータ層                                               │
│      .rolldown/{session}/logs.json                              │
│      └── @rolldown/debug が出力するNDJSONイベントログ           │
├─────────────────────────────────────────────────────────────────┤
│  [2] 中間データ層                                                │
│      RolldownEventsManager                                      │
│      └── イベントログを解析・集約した構造化データ                │
├─────────────────────────────────────────────────────────────────┤
│  [3] APIデータ層                                                 │
│      RPC Functions                                               │
│      └── クライアントに提供する最終的なデータ形式                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. ソースデータ層

### 1.1 ログファイル構造

```
.rolldown/
├── {timestamp}-{hash}/           # セッションディレクトリ
│   ├── meta.json                 # セッションメタデータ
│   └── logs.json                 # イベントログ（NDJSON形式）
└── ...
```

### 1.2 SessionMeta（セッションメタデータ）

```typescript
// @rolldown/debug より
interface SessionMeta {
  session_id: string
  cwd: string
  timestamp: number
  duration: number
  modules_count: number
  chunks_count: number
  assets_count: number
  plugins: PluginItem[]
}

interface PluginItem {
  id: number
  name: string
}
```

### 1.3 イベント型（logs.json）

logs.json はNDJSON形式で、以下のようなイベントが記録されます：

```typescript
// Resolve イベント
interface HookResolveIdCallStart {
  type: 'HookResolveIdCallStart'
  plugin_id: number
  module_request: string
  importer: string | null
  import_kind: 'import' | 'dynamic-import' | 'require' | string
  timestamp: number
}

interface HookResolveIdCallEnd {
  type: 'HookResolveIdCallEnd'
  plugin_id: number
  resolved_id: string | null
  timestamp: number
}

// Load イベント
interface HookLoadCallStart {
  type: 'HookLoadCallStart'
  plugin_id: number
  module_id: string
  timestamp: number
}

interface HookLoadCallEnd {
  type: 'HookLoadCallEnd'
  plugin_id: number
  content: string | null
  timestamp: number
}

// Transform イベント
interface HookTransformCallStart {
  type: 'HookTransformCallStart'
  plugin_id: number
  module_id: string
  content: string
  timestamp: number
}

interface HookTransformCallEnd {
  type: 'HookTransformCallEnd'
  plugin_id: number
  content: string | null
  timestamp: number
}
```

---

## 2. 中間データ層

### 2.1 RolldownEventsManager

イベントログを解析し、以下の集約データを保持：

```typescript
class RolldownEventsManager {
  events: Event[] // 全イベント
  modules: Map<string, ModuleData> // モジュールごとのデータ
  chunks: Map<string, ChunkInfo> // チャンクごとのデータ
  assets: Map<string, AssetInfo> // アセットごとのデータ
  plugins: PluginItem[] // プラグイン一覧
}
```

### 2.2 モジュール処理フロー

1つのモジュールに対する処理の流れ：

```
┌─────────────────────────────────────────────────────────────────┐
│                    モジュール処理フロー                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  [1] Resolve Phase                                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  import './App.vue'                                       │   │
│  │       ↓                                                   │   │
│  │  Plugin: vite:resolve                                     │   │
│  │       ↓                                                   │   │
│  │  resolved_id: /src/App.vue                               │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           ↓                                      │
│  [2] Load Phase                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  /src/App.vue                                             │   │
│  │       ↓                                                   │   │
│  │  Plugin: vite:vue (ファイル読み込み)                      │   │
│  │       ↓                                                   │   │
│  │  content: <template>...</template>                        │   │
│  └──────────────────────────────────────────────────────────┘   │
│                           ↓                                      │
│  [3] Transform Phase (複数回実行される可能性)                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Plugin: vite:vue (SFC → JS変換)                          │   │
│  │       ↓                                                   │   │
│  │  Plugin: vite:esbuild (TypeScript → JS)                   │   │
│  │       ↓                                                   │   │
│  │  Plugin: unocss (CSS生成)                                 │   │
│  │       ↓                                                   │   │
│  │  最終的なJavaScriptコード                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. APIデータ層（型定義）

### 3.1 セッション関連

```typescript
// セッション概要
interface SessionContext {
  id: string
  meta: SessionMeta
  modulesList: ModuleListItem[]
  buildDuration: number
}

// セッション比較用
interface SessionCompareContext {
  id: string
  meta: SessionMeta
  build_duration: number
  modules: number
  chunks: number
  assets: number
  bundle_size: number
  initial_js: number
}
```

### 3.2 モジュール関連

```typescript
// モジュール一覧アイテム
interface ModuleListItem {
  id: string // モジュールパス（例: /src/App.vue）
  path?: string // 相対パス
  fileType: string // ファイル種別（vue, ts, css等）
  imports: ModuleImport[] // このモジュールがimportしているモジュール
  importers: string[] // このモジュールをimportしているモジュール
  buildMetrics: ModuleBuildMetrics // ビルドメトリクス
}

// モジュール詳細
interface ModuleInfo {
  id: string
  loads: RolldownModuleLoadInfo[] // load処理の履歴
  transforms: RolldownModuleTransformInfo[] // transform処理の履歴
  resolve_ids: RolldownResolveInfo[] // resolve処理の履歴
  chunks: RolldownChunkInfo[] // 出力先チャンク
  imports: ModuleImport[] | null // import先
  importers: string[] | null // importer
  assets: RolldownAssetInfo[] // 関連アセット
  build_metrics: ModuleBuildMetrics // ビルドメトリクス
}

// モジュールのimport情報
interface ModuleImport {
  specifier: string // import指定子（例: './utils'）
  resolved_id: string // 解決後のパス
  kind: string // import種別
}
```

### 3.3 処理情報

```typescript
// Resolve処理情報
interface RolldownResolveInfo {
  type: 'resolve'
  id: string
  plugin_name: string
  plugin_id: number
  importer: string | null
  module_request: string
  import_kind: string
  resolved_id: string | null
  timestamp_start: number
  timestamp_end: number
  duration: number // ミリ秒
}

// Load処理情報
interface RolldownModuleLoadInfo {
  type: 'load'
  id: string
  plugin_name: string
  plugin_id: number
  content: string | null
  timestamp_start: number
  timestamp_end: number
  duration: number
}

// Transform処理情報
interface RolldownModuleTransformInfo {
  type: 'transform'
  id: string
  plugin_name: string
  plugin_id: number
  content_from: string | null // 変換前コード
  content_to: string | null // 変換後コード
  diff_added: number // 追加行数
  diff_removed: number // 削除行数
  timestamp_start: number
  timestamp_end: number
  duration: number
}
```

### 3.4 チャンク関連

```typescript
// チャンク情報
interface RolldownChunkInfo {
  type: 'chunk'
  name: string // チャンク名（例: index, vendor）
  file_name: string // 出力ファイル名
  modules: string[] // 含まれるモジュール
  imports: ChunkImport[] // インポートしているチャンク
  is_initial?: boolean // 初期ロードチャンクかどうか
  asset?: RolldownAssetInfo // 関連アセット
  reason?: string // チャンク分割の理由
}

// チャンクのインポート情報
interface RolldownChunkImport {
  chunk_name: string
  imports: number // インポート数
  modules: number // モジュール数
  name: string
  reason: string
}
```

### 3.5 アセット関連

```typescript
// アセット情報
interface RolldownAssetInfo {
  type: 'asset'
  name: string
  file_name: string
  size: number // バイト数
  source?: string // ソースコード（テキストの場合）
  chunk?: RolldownChunkInfo // 関連チャンク
}
```

### 3.6 パッケージ関連

```typescript
// パッケージ情報
interface PackageInfo {
  name: string // パッケージ名
  version: string // バージョン
  dir: string // node_modules内のパス
  type?: string // パッケージタイプ
  transformedCodeSize: number // 変換後コードサイズ
  duplicated?: boolean // 重複しているかどうか
  files: {
    path: string
    transformedCodeSize: number
    importers: Array<{
      path: string
      version: string
    }>
  }[]
}
```

### 3.7 ビルドメトリクス

```typescript
// モジュールごとのビルドメトリクス
interface ModuleBuildMetrics {
  resolve_ids: RolldownResolveInfo[]
  loads: RolldownModuleLoadInfo[]
  transforms: Array<{
    source_code_size: number
    transformed_code_size: number
    // ... その他のTransformInfo
  }>
}

// プラグインごとのビルドメトリクス
interface PluginBuildMetrics {
  plugin_name: string
  plugin_id: number
  calls: PluginBuildInfo[]
}

interface PluginBuildInfo {
  type: 'resolve' | 'load' | 'transform'
  id: string
  duration: number
  plugin_id: number
  plugin_name: string
  module: string
  timestamp_start: number
  timestamp_end: number
}
```

---

## 4. データフロー詳細

### 4.1 ログ読み込みフロー

```
┌─────────────────────────────────────────────────────────────────┐
│                     ログ読み込みフロー                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  RolldownLogsManager.list()                                     │
│       │                                                          │
│       ▼                                                          │
│  .rolldown/ ディレクトリをスキャン                               │
│       │                                                          │
│       ▼                                                          │
│  各セッションの meta.json を読み込み                             │
│       │                                                          │
│       ▼                                                          │
│  BuildInfo[] を返却                                              │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  RolldownLogsManager.loadSession(session)                       │
│       │                                                          │
│       ▼                                                          │
│  RolldownEventsReader.get(logs.json)                            │
│       │                                                          │
│       ▼                                                          │
│  ストリーム解析（NDJSON）                                        │
│       │                                                          │
│       ▼                                                          │
│  RolldownEventsManager.handleEvent() で各イベントを処理          │
│       │                                                          │
│       ▼                                                          │
│  構造化データ（modules, chunks, assets）を構築                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 RPC呼び出しフロー

```
┌─────────────────────────────────────────────────────────────────┐
│                     RPC呼び出しフロー                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Client (Browser)                                               │
│       │                                                          │
│       │ rpc['vite:rolldown:get-module-info'](session, moduleId) │
│       ▼                                                          │
│  WebSocket (birpc)                                              │
│       │                                                          │
│       ▼                                                          │
│  Server (Node.js)                                               │
│       │                                                          │
│       ▼                                                          │
│  rolldown-get-module-info.ts                                    │
│       │                                                          │
│       ├── logsManager.loadSession(session)                      │
│       ├── reader.manager.getModuleInfo(moduleId)                │
│       └── 結果を整形して返却                                     │
│       │                                                          │
│       ▼                                                          │
│  Client: ModuleInfo を受信                                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. 型定義ファイルの場所

| ファイル | 内容 |
|----------|------|
| `packages/vite/src/shared/types/data.ts` | DevToolsで使用する主要な型定義 |
| `packages/kit/src/types/rpc.ts` | RPC関連の型定義 |
| `packages/kit/src/types/docks.ts` | ドック関連の型定義 |
| `packages/kit/src/types/terminals.ts` | ターミナル関連の型定義 |
| `packages/kit/src/types/events.ts` | イベント関連の型定義 |

---

## 関連ドキュメント

- [Vite DevToolsとは](./what-is-devtools.md) - 概要と目的
- [可視化機能ガイド](./visualization-guide.md) - 各可視化機能の使い方
- [アーキテクチャ概要](../architecture/overview.md) - システム構成図
