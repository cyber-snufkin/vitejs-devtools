# 詳細シーケンス2: RolldownEventsManager.handleEvent() 内部処理

## 概要

`RolldownEventsManager.handleEvent()` メソッドは、Rolldownビルド中に発生する各種イベントを処理し、ビルドメトリクスを記録する中核的な処理です。

## 実装場所

**ファイル**: `packages/vite/src/node/rolldown/events-manager.ts:120-185`

**クラス**: `RolldownEventsManager`

## メソッドシグネチャ

```typescript
handleEvent(raw: Event): Event | undefined
```

**パラメータ**:
- `raw: Event` - Rolldownプラグインから発行された生イベント

**返り値**:
- `Event | undefined` - 処理済みイベント（StringRef, ChunkGraphReadyの場合はundefined）

## 処理シーケンス

```mermaid
sequenceDiagram
    participant Caller as @rolldown/debug<br/>Plugin
    participant HandleEvent as handleEvent()
    participant EventsArray as this.events[]
    participant SourceRefs as this.source_refs<br/>Map
    participant Chunks as this.chunks<br/>Map
    participant InterpretRefs as interpretSourceRefs()
    participant RecordMetrics as recordBuildMetrics()
    participant Modules as this.modules<br/>Map
    participant Assets as this.assets<br/>Map

    Caller->>HandleEvent: handleEvent(raw)
    activate HandleEvent

    Note over HandleEvent: Line 121-123<br/>イベントID生成

    HandleEvent->>HandleEvent: event = {<br/>  ...raw,<br/>  event_id: `${timestamp}#${events.length}`<br/>}

    Note over HandleEvent: event_id例:<br/>"1234567890123#42"

    HandleEvent->>EventsArray: this.events.push(event)
    activate EventsArray
    Note over EventsArray: Line 125<br/>全イベントを記録
    EventsArray-->>HandleEvent: 配列長
    deactivate EventsArray

    alt event.action === 'BuildStart'
        Note over HandleEvent: Line 127-129<br/>ビルド開始時刻記録

        HandleEvent->>HandleEvent: this.build_start_time = +event.timestamp
        Note over HandleEvent: タイムスタンプ例:<br/>1234567890123
    end

    alt event.action === 'BuildEnd'
        Note over HandleEvent: Line 131-133<br/>ビルド終了時刻記録

        HandleEvent->>HandleEvent: this.build_end_time = +event.timestamp
        Note over HandleEvent: 総ビルド時間 =<br/>build_end_time - build_start_time
    end

    alt event.action === 'StringRef'
        Note over HandleEvent: Line 135-138<br/>文字列参照を保存

        HandleEvent->>SourceRefs: this.source_refs.set(<br/>  event.id,<br/>  event.content<br/>)
        activate SourceRefs
        Note over SourceRefs: 大きなコード文字列を<br/>参照で管理<br/>(メモリ最適化)
        SourceRefs-->>HandleEvent: 保存完了
        deactivate SourceRefs

        HandleEvent-->>Caller: return (undefined)
        Note over HandleEvent: StringRefは<br/>early return
    end

    alt event.action === 'ChunkGraphReady'
        Note over HandleEvent: Line 140-145<br/>チャンク情報を保存

        loop event.chunks配列
            HandleEvent->>Chunks: this.chunks.set(<br/>  chunk.chunk_id,<br/>  chunk<br/>)
            activate Chunks
            Note over Chunks: ChunkInfo {<br/>  chunk_id,<br/>  filename,<br/>  modules,<br/>  ...<br/>}
            Chunks-->>HandleEvent: 保存完了
            deactivate Chunks
        end

        HandleEvent-->>Caller: return (undefined)
        Note over HandleEvent: ChunkGraphReadyも<br/>early return
    end

    Note over HandleEvent: Line 147<br/>文字列参照を解決

    HandleEvent->>InterpretRefs: this.interpretSourceRefs(<br/>  event,<br/>  'content'<br/>)
    activate InterpretRefs

    alt event.content が '$ref:' で始まる
        InterpretRefs->>SourceRefs: this.source_refs.get(refKey)
        activate SourceRefs
        SourceRefs-->>InterpretRefs: 実際のコード文字列
        deactivate SourceRefs

        InterpretRefs->>InterpretRefs: event.content = 文字列
        Note over InterpretRefs: Line 26-35<br/>参照を実体に置換
    end

    InterpretRefs-->>HandleEvent: event (参照解決済み)
    deactivate InterpretRefs

    Note over HandleEvent: Line 148<br/>ビルドメトリクス記録

    HandleEvent->>RecordMetrics: this.recordBuildMetrics(<br/>  event as ModuleBuildHookEvents<br/>)
    activate RecordMetrics

    alt MODULE_BUILD_START_HOOKS
        Note over RecordMetrics: Line 39-41<br/>['HookResolveIdCallStart',<br/> 'HookLoadCallStart',<br/> 'HookTransformCallStart']

        RecordMetrics->>RecordMetrics: this.module_build_hook_events.set(<br/>  event.call_id,<br/>  event<br/>)
        Note over RecordMetrics: 開始時刻を記録<br/>後でduration計算に使用
    end

    alt MODULE_BUILD_END_HOOKS
        Note over RecordMetrics: Line 42-116<br/>['HookResolveIdCallEnd',<br/> 'HookLoadCallEnd',<br/> 'HookTransformCallEnd']

        RecordMetrics->>RecordMetrics: start = this.module_build_hook_events<br/>  .get(event.call_id)
        Note over RecordMetrics: 対応する開始イベント取得

        RecordMetrics->>RecordMetrics: duration = <br/>  timestamp_end - timestamp_start

        alt event.action === 'HookResolveIdCallEnd'
            Note over RecordMetrics: Line 56-67<br/>resolveId メトリクス

            RecordMetrics->>RecordMetrics: module_build_metrics<br/>  .resolve_ids.push({<br/>    type: 'resolve',<br/>    duration,<br/>    importer,<br/>    module_request,<br/>    resolved_id,<br/>    ...<br/>  })

            RecordMetrics->>RecordMetrics: plugin_build_metrics<br/>  .calls.push({<br/>    type: 'resolve',<br/>    module: module_request,<br/>    duration,<br/>    ...<br/>  })
        end

        alt event.action === 'HookLoadCallEnd'
            Note over RecordMetrics: Line 69-84<br/>load メトリクス

            alt content無し && duration < 10ms
                Note over RecordMetrics: 高速処理は記録スキップ<br/>(DURATION_THRESHOLD)
            else content有り || duration >= 10ms
                RecordMetrics->>RecordMetrics: module_build_metrics<br/>  .loads.push({<br/>    type: 'load',<br/>    duration,<br/>    content,<br/>    ...<br/>  })

                RecordMetrics->>RecordMetrics: plugin_build_metrics<br/>  .calls.push({<br/>    type: 'load',<br/>    module: module_id,<br/>    unchanged: !content,<br/>    ...<br/>  })
            end
        end

        alt event.action === 'HookTransformCallEnd'
            Note over RecordMetrics: Line 86-111<br/>transform メトリクス

            RecordMetrics->>RecordMetrics: no_changes = <br/>  (start.content === end.content)

            alt no_changes && duration < 10ms
                Note over RecordMetrics: 変更なし && 高速処理<br/>記録スキップ
            else 変更あり || duration >= 10ms
                RecordMetrics->>RecordMetrics: module_build_metrics<br/>  .transforms.push({<br/>    type: 'transform',<br/>    duration,<br/>    content_from,<br/>    content_to,<br/>    source_code_size,<br/>    transformed_code_size,<br/>    ...<br/>  })

                RecordMetrics->>RecordMetrics: plugin_build_metrics<br/>  .calls.push({<br/>    type: 'transform',<br/>    module: module_id,<br/>    unchanged,<br/>    ...<br/>  })
            end
        end

        RecordMetrics->>RecordMetrics: this.plugin_build_metrics.set(<br/>  pluginId,<br/>  metrics<br/>)

        RecordMetrics->>RecordMetrics: this.module_build_metrics.set(<br/>  module_id,<br/>  metrics<br/>)
    end

    RecordMetrics-->>HandleEvent: メトリクス記録完了
    deactivate RecordMetrics

    alt 'module_id' in event
        Note over HandleEvent: Line 150-162<br/>モジュール初期化

        alt !this.modules.has(event.module_id)
            HandleEvent->>Modules: this.modules.set(<br/>  event.module_id,<br/>  {<br/>    id,<br/>    is_external: false,<br/>    imports: [],<br/>    importers: [],<br/>    build_metrics: {<br/>      resolve_ids: [],<br/>      loads: [],<br/>      transforms: []<br/>    }<br/>  }<br/>)
            activate Modules
            Note over Modules: 新しいモジュールを<br/>初期化して登録
            Modules-->>HandleEvent: 登録完了
            deactivate Modules
        else モジュール既存
            Note over HandleEvent: 既に登録済みの場合は<br/>スキップ
        end
    end

    alt event.action === 'ModuleGraphReady'
        Note over HandleEvent: Line 164-174<br/>モジュールグラフ構築完了

        HandleEvent->>HandleEvent: this.module_build_hook_events.clear()
        Note over HandleEvent: ビルドフック一時データをクリア<br/>(メモリ解放)

        loop event.modules配列
            HandleEvent->>Modules: this.modules.set(<br/>  module.id,<br/>  {<br/>    ...module,<br/>    build_metrics: <br/>      this.module_build_metrics<br/>        .get(module.id)<br/>  }<br/>)
            activate Modules
            Note over Modules: 最終的なモジュール情報を<br/>ビルドメトリクスと共に保存

            Modules->>Modules: module.importers = <br/>  Array.from(new Set(importers))<br/>    .sort()
            Note over Modules: 重複削除してソート

            Modules->>Modules: module.imports = <br/>  Array.from(new Set(imports))<br/>    .sort()
            Note over Modules: 重複削除してソート

            Modules-->>HandleEvent: 保存完了
            deactivate Modules
        end
    end

    alt event.action === 'AssetsReady'
        Note over HandleEvent: Line 176-180<br/>アセット情報保存

        loop event.assets配列
            HandleEvent->>Assets: this.assets.set(<br/>  asset.filename,<br/>  asset<br/>)
            activate Assets
            Note over Assets: AssetInfo {<br/>  filename,<br/>  size,<br/>  type,<br/>  ...<br/>}
            Assets-->>HandleEvent: 保存完了
            deactivate Assets
        end
    end

    Note over HandleEvent: Line 182<br/>処理済みイベントを返却

    HandleEvent-->>Caller: return event
    deactivate HandleEvent
```

## イベントタイプと処理内容

### 1. BuildStart / BuildEnd（ビルドライフサイクル）

**処理内容**:
```typescript
// Line 127-129
if (event.action === 'BuildStart') {
  this.build_start_time = +event.timestamp
}

// Line 131-133
if (event.action === 'BuildEnd') {
  this.build_end_time = +event.timestamp
}
```

**目的**: ビルド全体の経過時間を計測

**計算式**:
```typescript
const totalBuildTime = this.build_end_time - this.build_start_time
```

### 2. StringRef（文字列参照）

**処理内容** (Line 135-138):
```typescript
if (event.action === 'StringRef') {
  this.source_refs.set(event.id, event.content)
  return // early return
}
```

**目的**: 大きなコード文字列をメモリ効率的に管理

**使用例**:
```typescript
// イベント1: 文字列を保存
{ action: 'StringRef', id: 'ref123', content: '... 10KB of code ...' }

// イベント2: 参照として使用
{ action: 'Transform', content: '$ref:ref123' }

// interpretSourceRefs()で実体に置換
event.content = this.source_refs.get('ref123') // 実際のコードに展開
```

### 3. ChunkGraphReady（チャンクグラフ構築完了）

**処理内容** (Line 140-145):
```typescript
if (event.action === 'ChunkGraphReady') {
  for (const chunk of event.chunks) {
    this.chunks.set(chunk.chunk_id, chunk)
  }
  return // early return
}
```

**ChunkInfo構造**:
```typescript
interface ChunkInfo {
  chunk_id: number
  filename: string
  modules: string[]
  size: number
  // ...
}
```

### 4. モジュールビルドメトリクス記録

**処理フロー**:

#### Step 1: 開始フック記録

```typescript
// Line 39-41
if (MODULE_BUILD_START_HOOKS.includes(event.action)) {
  // ['HookResolveIdCallStart', 'HookLoadCallStart', 'HookTransformCallStart']
  this.module_build_hook_events.set(event.call_id, event)
}
```

**call_id**: ビルドフックの開始と終了をペアリングするユニークID

#### Step 2: 終了フックで時間計算

```typescript
// Line 42-116
else if (MODULE_BUILD_END_HOOKS.includes(event.action)) {
  const start = this.module_build_hook_events.get(event.call_id)
  const duration = +event.timestamp - +start.timestamp

  // メトリクスを記録
}
```

#### Step 3: フック種別ごとのメトリクス

##### resolveId メトリクス (Line 56-67)

```typescript
module_build_metrics.resolve_ids.push({
  id: event.event_id,
  timestamp_start: +start.timestamp,
  timestamp_end: +event.timestamp,
  duration: duration,
  plugin_id: pluginId,
  plugin_name: event.plugin_name,
  type: 'resolve',
  importer: start.importer,
  module_request: start.module_request,
  import_kind: start.import_kind,
  resolved_id: event.resolved_id,
})
```

**測定内容**: モジュールパス解決にかかった時間

##### load メトリクス (Line 69-84)

```typescript
// 高速 && 内容なし → スキップ
if (!event.content && info.duration < DURATION_THRESHOLD) {
  return
}

module_build_metrics.loads.push({
  id: event.event_id,
  timestamp_start: +start.timestamp,
  timestamp_end: +event.timestamp,
  duration: duration,
  plugin_id: pluginId,
  plugin_name: event.plugin_name,
  type: 'load',
  content: event.content,
})
```

**測定内容**: ファイル読み込みにかかった時間

**最適化**: 10ms未満 && 内容変更なし → 記録スキップ

##### transform メトリクス (Line 86-111)

```typescript
const no_changes = _start.content === _end.content

// 変更なし && 高速 → スキップ
if (no_changes && info.duration < DURATION_THRESHOLD) {
  return
}

module_build_metrics.transforms.push({
  id: event.event_id,
  timestamp_start: +start.timestamp,
  timestamp_end: +event.timestamp,
  duration: duration,
  plugin_id: pluginId,
  plugin_name: event.plugin_name,
  type: 'transform',
  content_from: _start.content,
  content_to: _end.content,
  source_code_size: getContentByteSize(_start.content!),
  transformed_code_size: getContentByteSize(_end.content!),
})
```

**測定内容**:
- 変換処理にかかった時間
- コードサイズ変化（バイト数）

**最適化**: コード変更なし && 10ms未満 → 記録スキップ

### 5. モジュール初期化（Line 150-162）

```typescript
if ('module_id' in event) {
  if (this.modules.has(event.module_id))
    return

  this.modules.set(event.module_id, {
    id: event.module_id,
    is_external: false,
    imports: [],
    importers: [],
    build_metrics: {
      resolve_ids: [],
      loads: [],
      transforms: [],
    },
  })
}
```

**目的**: 初めて見るモジュールIDを記録

**注意**: 既に登録済みの場合はスキップ（同じモジュールが複数イベントで言及される）

### 6. ModuleGraphReady（モジュールグラフ完成）

**処理内容** (Line 164-174):

```typescript
if (event.action === 'ModuleGraphReady') {
  this.module_build_hook_events.clear() // メモリ解放

  for (const module of event.modules) {
    this.modules.set(module.id, {
      ...module,
      build_metrics: this.module_build_metrics.get(module.id),
    })

    // 重複削除とソート
    module.importers = Array.from(new Set(module.importers || [])).sort((a, b) => a.localeCompare(b))
    module.imports = Array.from(new Set(module.imports || [])).sort((a, b) => a.module_id.localeCompare(b.module_id))
  }
}
```

**重要ポイント**:
- ビルド完了時に最終的なモジュール情報を保存
- `module_build_hook_events` をクリアしてメモリ節約
- ビルドメトリクスをモジュール情報にマージ
- import/importer配列の重複削除とソート

### 7. AssetsReady（アセット準備完了）

**処理内容** (Line 176-180):
```typescript
if (event.action === 'AssetsReady') {
  for (const asset of event.assets) {
    this.assets.set(asset.filename, asset)
  }
}
```

**AssetInfo例**:
```typescript
{
  filename: 'assets/index-abc123.js',
  size: 123456,
  type: 'chunk',
  chunk_id: 0
}
```

## データ構造の関係

```
RolldownEventsManager
├── events: RolldownEvent[]                    // 全イベントの生ログ
├── source_refs: Map<string, string>           // 文字列参照マップ
├── chunks: Map<number, ChunkInfo>             // チャンク情報
├── assets: Map<string, AssetInfo>             // アセット情報
├── modules: Map<string, ModuleInfo>           // モジュール情報
│   └── build_metrics: ModuleBuildMetrics      // ↓ マージされる
├── module_build_metrics: Map<string, ...>     // モジュール別メトリクス
│   ├── resolve_ids: ResolveIdMetric[]
│   ├── loads: LoadMetric[]
│   └── transforms: TransformMetric[]
├── plugin_build_metrics: Map<number, ...>     // プラグイン別メトリクス
│   └── calls: PluginCallMetric[]
└── module_build_hook_events: Map<string, ...> // 一時的なフックペアリング
    └── (ModuleGraphReadyでクリアされる)
```

## パフォーマンス最適化

### 1. DURATION_THRESHOLD（10ms）

**定数定義** (Line 11):
```typescript
const DURATION_THRESHOLD = 10
```

**適用箇所**:
- load: 内容変更なし && 10ms未満 → スキップ
- transform: コード変更なし && 10ms未満 → スキップ

**理由**: 高速で影響の小さい処理はメトリクス記録不要

### 2. StringRef参照システム

**問題**: 大きなコード文字列（数十KB）が複数イベントで重複

**解決策**:
1. 最初に `StringRef` イベントで文字列を保存
2. 他のイベントでは `$ref:xxx` として参照
3. `interpretSourceRefs()` で実体に置換

**効果**: イベントログのサイズを大幅削減

### 3. module_build_hook_events のクリア

**処理** (Line 165):
```typescript
if (event.action === 'ModuleGraphReady') {
  this.module_build_hook_events.clear()
  // ...
}
```

**理由**: 開始/終了フックのペアリング用一時データはビルド完了後不要

### 4. 重複チェック

**モジュール初期化** (Line 151-152):
```typescript
if (this.modules.has(event.module_id))
  return
```

**理由**: 同じモジュールが複数イベントで言及される可能性がある

## 呼び出し元

**@rolldown/debugプラグイン**:

```typescript
// packages/vite/src/node/rolldown/events-manager.ts の外部で使用
import { RolldownEventsManager } from './events-manager'

const manager = new RolldownEventsManager()

rolldownDebug({
  onEvent: (event) => {
    manager.handleEvent(event)
  }
})
```

**イベント発行頻度**:
- BuildStart: 1回
- ResolveId: モジュール数 × import数
- Load: モジュール数
- Transform: モジュール数 × プラグイン数
- ModuleParsed: モジュール数
- ChunkGraphReady: 1回
- RenderChunk: チャンク数
- AssetsReady: 1回
- BuildEnd: 1回

**例**: 100モジュール、10プラグイン → 約1000イベント

## データの利用

### ビルド時間分析

```typescript
// 総ビルド時間
const totalTime = manager.build_end_time - manager.build_start_time

// モジュール別変換時間
const moduleMetrics = manager.modules.get('/src/App.vue')?.build_metrics
const transformTime = moduleMetrics?.transforms.reduce((sum, t) => sum + t.duration, 0)

// プラグイン別処理時間
const pluginMetrics = manager.plugin_build_metrics.get(pluginId)
const totalPluginTime = pluginMetrics?.calls.reduce((sum, c) => sum + c.duration, 0)
```

### モジュールグラフ分析

```typescript
// モジュールの依存関係
const module = manager.modules.get('/src/App.vue')
console.log('Imports:', module.imports)        // このモジュールがインポートしているもの
console.log('Importers:', module.importers)    // このモジュールをインポートしているもの
```

### チャンク分析

```typescript
// チャンクに含まれるモジュール
const chunk = manager.chunks.get(0)
console.log('Modules in chunk:', chunk.modules)
console.log('Chunk size:', chunk.size)
```

## 関連ファイル

- `packages/vite/src/node/rolldown/events-manager.ts:120-185` - handleEvent実装
- `packages/vite/src/node/rolldown/events-manager.ts:37-118` - recordBuildMetrics実装
- `packages/vite/src/node/rolldown/events-manager.ts:26-35` - interpretSourceRefs実装
- `packages/vite/src/node/rolldown/logs-manager.ts` - ログ書き込み
- `packages/vite/src/node/rpc/functions/rolldown-get-module-info.ts` - データ取得RPC

## まとめ

`RolldownEventsManager.handleEvent()` の処理内容:

1. **イベントID生成とログ記録** - すべてのイベントを配列に保存
2. **ビルドライフサイクル追跡** - BuildStart/BuildEndで時間計測
3. **文字列参照管理** - メモリ効率化のため参照システム使用
4. **チャンク情報保存** - バンドル結果の構造を記録
5. **ビルドメトリクス計算** - resolve/load/transformの時間とサイズを測定
6. **モジュールグラフ構築** - 依存関係とメトリクスを統合
7. **アセット情報保存** - 出力ファイルの情報を記録
8. **パフォーマンス最適化** - 不要なデータはスキップ、一時データはクリア

このメトリクスデータがDevTools UIのビルド分析機能の基盤となります。
