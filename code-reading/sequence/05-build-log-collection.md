# ユースケース5: ビルドログ収集

## 概要

Viteビルド実行時に、Rolldownプラグインからのイベントを収集し、`.rolldown/`ディレクトリにログとして保存する処理フロー。

## エントリポイント

- **コマンド**: `vite build`
- **プラグイン**: `@rolldown/debug` プラグイン
- **イベントマネージャー**: `packages/vite/src/node/rolldown/events-manager.ts`

## 主要コンポーネント

- **Vite Build**: Viteビルドプロセス
- **Rolldown**: バンドラー
- **@rolldown/debug**: デバッグプラグイン
- **RolldownEventsManager**: イベント処理マネージャー
- **RolldownLogsManager**: ログ書き込み管理
- **File System**: `.rolldown/`ディレクトリ

## 処理シーケンス

```mermaid
sequenceDiagram
    actor Developer
    participant ViteCLI as Vite CLI
    participant ViteConfig as Vite Config
    participant Rolldown
    participant DebugPlugin as @rolldown/debug<br/>Plugin
    participant EventsManager as RolldownEventsManager
    participant LogsManager as RolldownLogsManager
    participant FileSystem as File System<br/>(.rolldown/)

    Developer->>ViteCLI: $ vite build
    activate ViteCLI

    ViteCLI->>ViteConfig: load vite.config.ts
    activate ViteConfig

    Note over ViteConfig: rolldownOptions.plugins配列に<br/>@rolldown/debug追加

    ViteConfig-->>ViteCLI: ResolvedConfig
    deactivate ViteConfig

    ViteCLI->>Rolldown: rolldown.build(config)
    activate Rolldown

    Note over Rolldown: ビルド開始

    Rolldown->>DebugPlugin: buildStart() hook
    activate DebugPlugin

    DebugPlugin->>EventsManager: emit('BuildStart', { timestamp })
    activate EventsManager

    EventsManager->>EventsManager: handleEvent({<br/>  action: 'BuildStart',<br/>  timestamp: Date.now()<br/>})

    Note over EventsManager: build_start_time記録<br/>events配列に追加

    deactivate EventsManager

    DebugPlugin-->>Rolldown: buildStart完了
    deactivate DebugPlugin

    loop 各モジュール
        Rolldown->>DebugPlugin: resolveId() hook
        activate DebugPlugin
        DebugPlugin->>EventsManager: emit('ResolveId', {<br/>  importer, source, ...<br/>})
        activate EventsManager
        EventsManager->>EventsManager: handleEvent()
        deactivate EventsManager
        DebugPlugin-->>Rolldown: resolve完了
        deactivate DebugPlugin

        Rolldown->>DebugPlugin: load() hook
        activate DebugPlugin
        DebugPlugin->>EventsManager: emit('Load', {<br/>  module_id, code, ...<br/>})
        activate EventsManager
        EventsManager->>EventsManager: handleEvent()
        Note over EventsManager: modulesマップに追加
        deactivate EventsManager
        DebugPlugin-->>Rolldown: load完了
        deactivate DebugPlugin

        Rolldown->>DebugPlugin: transform() hook
        activate DebugPlugin
        DebugPlugin->>EventsManager: emit('Transform', {<br/>  module_id, code, plugin, ...<br/>})
        activate EventsManager
        EventsManager->>EventsManager: handleEvent()
        EventsManager->>EventsManager: recordBuildMetrics(event)
        Note over EventsManager: ビルドメトリクス計算<br/>parse_time, transform_time
        deactivate EventsManager
        DebugPlugin-->>Rolldown: transform完了
        deactivate DebugPlugin

        Rolldown->>DebugPlugin: moduleParsed() hook
        activate DebugPlugin
        DebugPlugin->>EventsManager: emit('ModuleParsed', {<br/>  module_id, imports, ...<br/>})
        activate EventsManager
        EventsManager->>EventsManager: handleEvent()
        deactivate EventsManager
        DebugPlugin-->>Rolldown: moduleParsed完了
        deactivate DebugPlugin
    end

    loop 各チャンク
        Rolldown->>DebugPlugin: renderChunk() hook
        activate DebugPlugin
        DebugPlugin->>EventsManager: emit('RenderChunk', {<br/>  chunk_id, code, ...<br/>})
        activate EventsManager
        EventsManager->>EventsManager: handleEvent()
        Note over EventsManager: chunksマップに追加
        deactivate EventsManager
        DebugPlugin-->>Rolldown: renderChunk完了
        deactivate DebugPlugin
    end

    Rolldown->>DebugPlugin: generateBundle() hook
    activate DebugPlugin
    DebugPlugin->>EventsManager: emit('GenerateBundle', {<br/>  bundle, ...<br/>})
    activate EventsManager
    EventsManager->>EventsManager: handleEvent()
    deactivate EventsManager
    DebugPlugin-->>Rolldown: generateBundle完了
    deactivate DebugPlugin

    Rolldown->>DebugPlugin: buildEnd() hook
    activate DebugPlugin
    DebugPlugin->>EventsManager: emit('BuildEnd', {<br/>  timestamp<br/>})
    activate EventsManager

    EventsManager->>EventsManager: handleEvent()
    Note over EventsManager: build_end_time記録

    EventsManager->>LogsManager: manager.write({<br/>  events,<br/>  meta,<br/>  chunks,<br/>  modules<br/>})
    activate LogsManager

    Note over LogsManager: セッションID生成<br/>session-{timestamp}

    LogsManager->>FileSystem: mkdir('.rolldown/session-xxx/')
    activate FileSystem
    FileSystem-->>LogsManager: ディレクトリ作成完了
    deactivate FileSystem

    LogsManager->>FileSystem: writeFile(<br/>  '.rolldown/session-xxx/rolldown.log',<br/>  events.map(JSON.stringify).join('\\n')<br/>)
    activate FileSystem
    Note over FileSystem: 各イベントを1行ずつ書き込み
    FileSystem-->>LogsManager: ログ書き込み完了
    deactivate FileSystem

    LogsManager->>FileSystem: writeFile(<br/>  '.rolldown/session-xxx/meta.json',<br/>  JSON.stringify(meta)<br/>)
    activate FileSystem
    Note over FileSystem: メタデータ書き込み<br/>timestamp, cwd, plugins, inputs
    FileSystem-->>LogsManager: メタデータ書き込み完了
    deactivate FileSystem

    LogsManager-->>EventsManager: 書き込み完了
    deactivate LogsManager

    EventsManager-->>DebugPlugin: buildEnd完了
    deactivate EventsManager

    DebugPlugin-->>Rolldown: buildEnd完了
    deactivate DebugPlugin

    Rolldown-->>ViteCLI: ビルド完了
    deactivate Rolldown

    ViteCLI-->>Developer: ✓ built in 234ms
    deactivate ViteCLI

    Note over FileSystem: .rolldown/session-xxx/<br/>  ├── rolldown.log<br/>  └── meta.json
```

## イベントの種類

Rolldownプラグインから発行されるイベント：

### ビルドライフサイクル

1. **BuildStart**: ビルド開始
2. **BuildEnd**: ビルド終了

### モジュール処理

3. **ResolveId**: モジュールパス解決
4. **Load**: モジュール読み込み
5. **Transform**: コード変換
6. **ModuleParsed**: モジュール解析完了

### チャンク処理

7. **RenderChunk**: チャンクレンダリング
8. **GenerateBundle**: バンドル生成

## RolldownEventsManagerの実装

**実装場所**: `packages/vite/src/node/rolldown/events-manager.ts`

```typescript
export class RolldownEventsManager {
  events: RolldownEvent[] = []
  chunks: Map<number, ChunkInfo> = new Map()
  modules: Map<string, ModuleInfo & { build_metrics?: ModuleBuildMetrics }> = new Map()
  private build_start_time?: number
  private build_end_time?: number

  handleEvent(raw: Event) {
    const event = {
      ...raw,
      event_id: `${raw.timestamp}#${this.events.length}`
    }
    this.events.push(event)

    if (event.action === 'BuildStart') {
      this.build_start_time = +event.timestamp
    }
    else if (event.action === 'BuildEnd') {
      this.build_end_time = +event.timestamp
    }
    else if (event.action === 'Load') {
      this.modules.set(event.module_id, { ... })
    }
    else if (event.action === 'Transform') {
      this.recordBuildMetrics(event)
    }
    // ...
  }

  recordBuildMetrics(event: ModuleBuildHookEvents) {
    const module = this.modules.get(event.module_id)
    if (!module)
      return

    const metrics = module.build_metrics ??= {
      parse_time: 0,
      transform_time: 0,
    }

    if (event.hook === 'load') {
      const parseStart = event.timestamp
      const parseEnd = /* find next transform event */
      metrics.parse_time = parseEnd - parseStart
    }
    // ...
  }
}
```

## RolldownLogsManagerの実装

**実装場所**: `packages/vite/src/node/rolldown/logs-manager.ts`

```typescript
export class RolldownLogsManager {
  private readonly logsDir: string

  async write(data: {
    events: RolldownEvent[]
    meta: BuildMeta
    chunks: Map<number, ChunkInfo>
    modules: Map<string, ModuleInfo>
  }) {
    const sessionId = `session-${Date.now()}`
    const sessionDir = join(this.logsDir, sessionId)

    await mkdir(sessionDir, { recursive: true })

    // イベントログを書き込み
    const logPath = join(sessionDir, 'rolldown.log')
    const logContent = data.events.map(e => JSON.stringify(e)).join('\n')
    await writeFile(logPath, logContent)

    // メタデータを書き込み
    const metaPath = join(sessionDir, 'meta.json')
    await writeFile(metaPath, JSON.stringify(data.meta, null, 2))

    console.log(`✓ Rolldown logs written to ${sessionDir}`)
  }

  async list(): Promise<BuildInfo[]> {
    const sessions = await readdir(this.logsDir)
    const buildInfos: BuildInfo[] = []

    for (const session of sessions) {
      const metaPath = join(this.logsDir, session, 'meta.json')
      const meta = JSON.parse(await readFile(metaPath, 'utf-8'))
      buildInfos.push({
        id: session,
        timestamp: meta.timestamp,
        // ...
      })
    }

    return buildInfos
  }
}
```

## ログファイルの構造

### rolldown.log

1行ごとにJSONイベント：

```json
{"action":"BuildStart","timestamp":1234567890000,"event_id":"1234567890000#0"}
{"action":"ResolveId","importer":"/src/main.ts","source":"vue","timestamp":1234567890001,"event_id":"1234567890001#1"}
{"action":"Load","module_id":"/src/App.vue","code":"...","timestamp":1234567890002,"event_id":"1234567890002#2"}
{"action":"Transform","module_id":"/src/App.vue","code":"...","plugin":"vite:vue","timestamp":1234567890003,"event_id":"1234567890003#3"}
...
{"action":"BuildEnd","timestamp":1234567890234,"event_id":"1234567890234#999"}
```

### meta.json

ビルドメタデータ：

```json
{
  "timestamp": 1234567890000,
  "cwd": "/Users/dev/my-project",
  "platform": "browser",
  "format": "esm",
  "plugins": [
    { "name": "vite:vue" },
    { "name": "vite:esbuild" },
    ...
  ],
  "inputs": [
    { "name": "main", "filename": "/src/main.ts" }
  ]
}
```

## @rolldown/debugプラグインの設定

**vite.config.ts**での設定例：

```typescript
import { defineConfig } from 'vite'
import { rolldownDebug } from '@rolldown/debug'
import { RolldownLogsManager } from '@vitejs/devtools-vite'

export default defineConfig({
  rolldownOptions: {
    plugins: [
      rolldownDebug({
        onEvent: (event) => {
          // RolldownEventsManagerにイベント送信
          eventsManager.handleEvent(event)
        }
      })
    ]
  }
})
```

## ビルドメトリクスの計算

### Parse Time（解析時間）

```
Load hook開始 → Transform hook開始
```

### Transform Time（変換時間）

```
Transform hook開始 → Transform hook終了
```

### Total Build Time（総ビルド時間）

```
BuildStart → BuildEnd
```

## データの活用

### セッション一覧表示

```typescript
const sessions = await rpc.value['vite:rolldown:list-sessions']()
// [
//   { id: 'session-1234567890000', timestamp: 1234567890000, ... },
//   { id: 'session-1234567890234', timestamp: 1234567890234, ... },
// ]
```

### モジュール情報取得

```typescript
const moduleInfo = await rpc.value['vite:rolldown:get-module-info']({
  session: 'session-1234567890000',
  module: '/src/App.vue'
})
// {
//   id: '/src/App.vue',
//   imports: [...],
//   importers: [...],
//   build_metrics: {
//     parse_time: 12,
//     transform_time: 45
//   }
// }
```

### ビルド時間分析

```typescript
const pluginDetails = await rpc.value['vite:rolldown:get-plugin-details']({
  session: 'session-1234567890000',
  plugin: 'vite:vue'
})
// {
//   name: 'vite:vue',
//   total_time: 1234,
//   hook_times: {
//     transform: 1000,
//     load: 234
//   }
// }
```

## 関連ファイル

- `packages/vite/src/node/rolldown/events-manager.ts` - イベント処理
- `packages/vite/src/node/rolldown/logs-manager.ts` - ログ書き込み
- `packages/vite/src/node/rolldown/events-reader.ts` - ログ読み込み
- `.rolldown/` - ログディレクトリ

## まとめ

ビルドログ収集の流れ：
1. `vite build`実行
2. Rolldownが@rolldown/debugプラグインを実行
3. 各ビルドフックでイベント発行
4. RolldownEventsManagerがイベントを処理
5. ビルドメトリクスを計算
6. RolldownLogsManagerが`.rolldown/`ディレクトリに保存
7. DevTools UIで分析可能に

このログデータがDevToolsの分析機能の基盤となります。
