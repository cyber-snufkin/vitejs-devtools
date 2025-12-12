# 詳細シーケンス5: RolldownEventsReader.read() 内部処理

## 概要

`RolldownEventsReader.read()` メソッドは、@rolldown/debugプラグインが書き込んだログファイルを増分的に読み取り、イベントをRolldownEventsManagerで処理する中核的な処理です。

## 実装場所

**ファイル**: `packages/vite/src/node/rolldown/events-reader.ts:28-45`

**クラス**: `RolldownEventsReader`

## メソッドシグネチャ

```typescript
async read(): Promise<void>
```

**パラメータ**: なし

**返り値**: `Promise<void>` - 読み取り完了

## 前提条件

**ログファイルの存在**:
- `.rolldown/session-xxx/logs.json` - イベントログ（JSON Lines形式）
- `.rolldown/session-xxx/meta.json` - セッションメタデータ（JSON）

**ログファイル書き込み**: @rolldown/debugプラグインが自動的に書き込み

## 処理シーケンス

```mermaid
sequenceDiagram
    participant Caller as RolldownLogsManager<br/>.loadSession()
    participant Read as read()
    participant FsStat as fs.stat()
    participant LastTimestamp as this.lastTimestamp
    participant LastBytes as this.lastBytes
    participant FsStream as fs.createReadStream()
    participant ParseJson as parseJsonStreamWithConcatArrays()
    participant EventsManager as RolldownEventsManager<br/>.handleEvent()

    Caller->>Read: await reader.read()
    activate Read

    Note over Read: Line 29<br/>ファイル情報取得

    Read->>FsStat: await fs.promises.stat(this.filepath)
    activate FsStat
    Note over FsStat: ファイルのメタデータ取得<br/>・mtime (最終更新時刻)<br/>・size (ファイルサイズ)
    FsStat-->>Read: { mtime, size }
    deactivate FsStat

    Note over Read: Line 30-32<br/>変更チェック

    Read->>LastTimestamp: mtime.getTime() <= this.lastTimestamp ?
    activate LastTimestamp

    alt ファイルが更新されていない
        Note over LastTimestamp: 前回読み取り時と同じ<br/>または古い場合

        LastTimestamp-->>Read: true
        deactivate LastTimestamp

        Read-->>Caller: return (早期終了)
        Note over Read: 新しいデータなし<br/>処理スキップ
    else ファイルが更新されている
        Note over LastTimestamp: 新しいイベントが<br/>書き込まれている

        LastTimestamp-->>Read: false
        deactivate LastTimestamp

        Note over Read: Line 33-35<br/>増分読み取りストリーム作成

        Read->>LastBytes: start = this.lastBytes
        activate LastBytes
        Note over LastBytes: 前回読み取った位置<br/>（バイト数）
        LastBytes-->>Read: start position (bytes)
        deactivate LastBytes

        Read->>FsStream: fs.createReadStream(filepath, {<br/>  start: this.lastBytes<br/>})
        activate FsStream
        Note over FsStream: ファイルの途中から読み取り<br/>（増分読み取り）

        FsStream-->>Read: stream
        Note over FsStream: 読み取りストリーム<br/>readableStream
        deactivate FsStream

        Note over Read: Line 36-42<br/>JSON Lines パース

        Read->>ParseJson: await parseJsonStreamWithConcatArrays(<br/>  stream,<br/>  (event) => {<br/>    manager.handleEvent(event)<br/>    return event<br/>  }<br/>)
        activate ParseJson

        Note over ParseJson: packages/vite/src/node/utils/<br/>json-parse-stream.ts

        loop ストリームから1行ずつ読み取り
            ParseJson->>ParseJson: line = await readLine(stream)
            Note over ParseJson: JSON Lines形式<br/>1行 = 1 JSONオブジェクト

            alt 行が空でない
                ParseJson->>ParseJson: event = JSON.parse(line)
                Note over ParseJson: 例:<br/>{"action":"BuildStart",<br/> "timestamp":1234567890}

                ParseJson->>EventsManager: callback(event)
                activate EventsManager

                Note over EventsManager: manager.handleEvent(event)

                EventsManager->>EventsManager: this.events.push(event)
                Note over EventsManager: イベントを配列に追加

                alt event.action === 'BuildStart'
                    EventsManager->>EventsManager: this.build_start_time = <br/>  +event.timestamp
                end

                alt event.action === 'StringRef'
                    EventsManager->>EventsManager: this.source_refs.set(<br/>  event.id,<br/>  event.content<br/>)
                end

                alt event.action === 'Load'
                    EventsManager->>EventsManager: this.modules.set(<br/>  event.module_id,<br/>  { id, imports, ... }<br/>)
                end

                Note over EventsManager: その他のイベントタイプも<br/>同様に処理

                EventsManager-->>ParseJson: event (処理済み)
                deactivate EventsManager

                ParseJson->>ParseJson: results.push(event)
            else 行が空
                Note over ParseJson: スキップ
            end
        end

        ParseJson-->>Read: 解析完了
        deactivate ParseJson

        Note over Read: Line 43-44<br/>読み取り位置更新

        Read->>LastTimestamp: this.lastTimestamp = mtime.getTime()
        activate LastTimestamp
        Note over LastTimestamp: 最終読み取り時刻を記録<br/>次回の変更検出に使用
        deactivate LastTimestamp

        Read->>LastBytes: this.lastBytes = size
        activate LastBytes
        Note over LastBytes: 現在のファイルサイズを記録<br/>次回の増分読み取り開始位置
        deactivate LastBytes

        Read-->>Caller: 読み取り完了
    end

    deactivate Read

    Note over EventsManager: すべてのイベントが処理され<br/>RolldownEventsManagerに保存済み
```

## 詳細説明

### 1. ファイル情報取得（Line 29）

```typescript
const { mtime, size } = await fs.promises.stat(this.filepath)
```

**fs.stat() の返り値**:
```typescript
{
  mtime: Date,        // 最終更新時刻
  size: number,       // ファイルサイズ（バイト）
  birthtime: Date,    // 作成時刻
  // ...その他
}
```

**使用する情報**:
- `mtime` - ファイル変更検出
- `size` - 増分読み取りの終了位置

### 2. 変更チェック（Line 30-32）

```typescript
if (mtime.getTime() <= this.lastTimestamp) {
  return
}
```

**目的**: 不要なファイル読み取りを回避

**判定ロジック**:
- `mtime.getTime()` - ファイルの最終更新時刻（ミリ秒）
- `this.lastTimestamp` - 前回読み取った時のファイル更新時刻

**例**:
```typescript
// 初回読み取り
this.lastTimestamp = 0
mtime.getTime() = 1704067200000  // 2024-01-01 00:00:00
// → 1704067200000 > 0 → 読み取り実行

// 2回目読み取り（変更なし）
this.lastTimestamp = 1704067200000
mtime.getTime() = 1704067200000  // 変更なし
// → 1704067200000 <= 1704067200000 → 早期終了

// 3回目読み取り（変更あり）
this.lastTimestamp = 1704067200000
mtime.getTime() = 1704067205000  // 5秒後に更新
// → 1704067205000 > 1704067200000 → 読み取り実行
```

### 3. 増分読み取りストリーム作成（Line 33-35）

```typescript
const stream = fs.createReadStream(this.filepath, {
  start: this.lastBytes,
})
```

**増分読み取りの仕組み**:

#### 初回読み取り

```typescript
this.lastBytes = 0
fs.createReadStream('logs.json', { start: 0 })
// → ファイル全体を読み取り
```

**ログファイル例**:
```
{"action":"BuildStart","timestamp":1000}
{"action":"Load","module_id":"/src/main.ts"}
{"action":"BuildEnd","timestamp":2000}
```

**読み取り**: 全行（0バイト目から）

#### 2回目読み取り（新しいイベント追加後）

```typescript
this.lastBytes = 120  // 前回読み取り後のファイルサイズ
fs.createReadStream('logs.json', { start: 120 })
// → 120バイト目以降のみ読み取り
```

**ログファイル例** (新しいイベントが追加された):
```
{"action":"BuildStart","timestamp":1000}
{"action":"Load","module_id":"/src/main.ts"}
{"action":"BuildEnd","timestamp":2000}
{"action":"BuildStart","timestamp":3000}  ← 新規追加
{"action":"Load","module_id":"/src/App.vue"}  ← 新規追加
```

**読み取り**: 120バイト目以降の2行のみ

**メリット**:
- 大きなログファイルでも高速
- メモリ効率が良い
- 既に処理済みのイベントを再処理しない

### 4. JSON Lines パース（Line 36-42）

**JSON Lines形式**:
- 1行 = 1 JSONオブジェクト
- 改行で区切られた複数のJSON

**ログファイル例**:
```json
{"action":"BuildStart","timestamp":1234567890000,"event_id":"1234567890000#0"}
{"action":"ResolveId","importer":"/src/main.ts","source":"vue","timestamp":1234567890001,"event_id":"1234567890001#1"}
{"action":"Load","module_id":"/src/App.vue","content":"<template>...","timestamp":1234567890002,"event_id":"1234567890002#2"}
```

**parseJsonStreamWithConcatArrays 実装**:

**ファイル**: `packages/vite/src/node/utils/json-parse-stream.ts`

```typescript
export async function parseJsonStreamWithConcatArrays<T>(
  stream: ReadStream,
  callback: (item: T) => T
): Promise<void> {
  const reader = stream.pipe(split())  // 改行で分割

  for await (const line of reader) {
    if (!line.trim()) continue  // 空行スキップ

    try {
      const item = JSON.parse(line)
      callback(item)
    } catch (e) {
      console.error('Failed to parse JSON line:', line)
      throw e
    }
  }
}
```

**処理フロー**:
```
1. ストリームから1行読み取り
   ↓
2. 空行ならスキップ
   ↓
3. JSON.parse(line)
   ↓
4. callback(event) 実行
   ↓
5. manager.handleEvent(event)
   ↓
6. 次の行へ
```

### 5. イベント処理コールバック（Line 38-40）

```typescript
(event) => {
  this.manager.handleEvent(event)
  return event
}
```

**実行内容**:

#### BuildStart イベント

```typescript
event = {
  action: 'BuildStart',
  timestamp: 1234567890000
}

manager.handleEvent(event)
// → manager.build_start_time = 1234567890000
```

#### StringRef イベント

```typescript
event = {
  action: 'StringRef',
  id: 'ref123',
  content: '... large code string ...'
}

manager.handleEvent(event)
// → manager.source_refs.set('ref123', '... large code string ...')
```

#### Load イベント

```typescript
event = {
  action: 'Load',
  module_id: '/src/App.vue',
  content: '$ref:ref123'  // 参照形式
}

manager.handleEvent(event)
// → interpretSourceRefs() で実体に置換
// → manager.modules.set('/src/App.vue', { ... })
```

**詳細**: `RolldownEventsManager.handleEvent()` の詳細シーケンス参照

### 6. 読み取り位置更新（Line 43-44）

```typescript
this.lastTimestamp = mtime.getTime()
this.lastBytes = size
```

**目的**: 次回の増分読み取りのため

**例**:
```typescript
// 読み取り前
this.lastTimestamp = 1704067200000  // 前回の更新時刻
this.lastBytes = 1200               // 前回のファイルサイズ

// 読み取り後
this.lastTimestamp = 1704067205000  // 今回の更新時刻
this.lastBytes = 1500               // 今回のファイルサイズ

// 次回読み取り時
// - mtime <= 1704067205000 → スキップ
// - mtime > 1704067205000 → 1500バイト目から読み取り
```

## クラスフィールド

```typescript
export class RolldownEventsReader {
  lastBytes: number = 0           // 前回読み取り後のファイルサイズ
  lastTimestamp: number = 0       // 前回読み取り時のファイル更新時刻
  manager = new RolldownEventsManager()  // イベント処理マネージャー
  meta: SessionMeta | undefined   // セッションメタデータ
}
```

**lastBytes**: 増分読み取りの開始位置

**lastTimestamp**: ファイル変更検出

**manager**: イベント処理とデータ保存

**meta**: セッション情報（別ファイルから読み込み）

## シングルトンパターン

```typescript
const readers: Map<string, RolldownEventsReader> = new Map()

static get(filepath: string) {
  if (readers.has(filepath)) {
    return readers.get(filepath)!
  }
  const reader = new RolldownEventsReader(filepath)
  readers.set(filepath, reader)
  return reader
}
```

**目的**: 同じファイルに対して1つのReaderインスタンスのみ作成

**メリット**:
- 読み取り位置（lastBytes）を共有
- 重複読み取りを防止
- メモリ効率が良い

**使用例**:
```typescript
// 同じファイルパスで複数回呼び出し
const reader1 = RolldownEventsReader.get('/path/to/logs.json')
const reader2 = RolldownEventsReader.get('/path/to/logs.json')

console.log(reader1 === reader2)  // true（同じインスタンス）
```

## 呼び出し元

### 1. RolldownLogsManager.loadSession()

**ファイル**: `packages/vite/src/node/rolldown/logs-manager.ts:41-50`

```typescript
async loadSession(session: string) {
  const reader = RolldownEventsReader.get(join(this.dir, session, 'logs.json'))
  await reader.read()  // ← ここで呼び出し

  if (!reader.meta) {
    const metaReader = RolldownEventsReader.get(join(this.dir, session, 'meta.json'))
    await metaReader.read()  // メタデータも読み取り
    reader.meta = metaReader.manager.events.at(-1) as SessionMeta
  }
  return reader
}
```

### 2. RolldownLogsManager.list()

**ファイル**: `packages/vite/src/node/rolldown/logs-manager.ts:18-39`

```typescript
async list() {
  if (!existsSync(this.dir)) {
    return []
  }
  const sessions = await fs.readdir(this.dir, {
    withFileTypes: true,
  })
  return await Promise.all(sessions
    .filter(d => d.isDirectory())
    .map(async (d): Promise<BuildInfo> => {
      const reader = RolldownEventsReader.get(join(this.dir, d.name, 'meta.json'))
      await reader.read()  // ← メタデータ読み取り
      const meta = reader.manager.events[reader.manager.events.length - 1] as SessionMeta
      return {
        id: d.name,
        timestamp: meta.timestamp,
        meta,
      }
    }),
  )
}
```

## ログファイル構造

### logs.json（イベントログ）

**形式**: JSON Lines（1行 = 1 JSON）

**例**:
```json
{"action":"BuildStart","timestamp":1234567890000,"event_id":"1234567890000#0"}
{"action":"StringRef","id":"ref1","content":"export default { ... }"}
{"action":"ResolveId","importer":"/src/main.ts","source":"vue","timestamp":1234567890001}
{"action":"Load","module_id":"/src/App.vue","content":"$ref:ref1","timestamp":1234567890002}
{"action":"Transform","module_id":"/src/App.vue","content":"...","plugin":"vite:vue","timestamp":1234567890003}
{"action":"ModuleGraphReady","modules":[...],"timestamp":1234567890100}
{"action":"BuildEnd","timestamp":1234567890234,"event_id":"1234567890234#999"}
```

### meta.json（メタデータ）

**形式**: 単一JSON（イベント配列）

**例**:
```json
[
  {
    "action": "SessionMeta",
    "timestamp": 1234567890000,
    "cwd": "/Users/dev/my-project",
    "platform": "browser",
    "format": "esm",
    "plugins": [
      { "name": "vite:vue" },
      { "name": "vite:esbuild" }
    ],
    "inputs": [
      { "name": "main", "filename": "/src/main.ts" }
    ]
  }
]
```

## パフォーマンス最適化

### 1. 増分読み取り

**効果**: ファイル全体を毎回読み直さない

**ビフォー**:
```typescript
// 毎回全体を読み取り
const content = await fs.readFile('logs.json', 'utf-8')
const lines = content.split('\n')  // 10,000行
```

**アフター**:
```typescript
// 前回の続きから読み取り
const stream = fs.createReadStream('logs.json', { start: lastBytes })
// → 新しい100行のみ読み取り
```

**性能比較** (10,000イベント、10回更新):
- 全体読み取り: 10,000 × 10 = 100,000行処理
- 増分読み取り: 1,000行ずつ × 10 = 10,000行処理

### 2. 変更検出

**効果**: 変更なしの場合はファイルアクセスなし

```typescript
if (mtime.getTime() <= this.lastTimestamp) {
  return  // fs.createReadStream() をスキップ
}
```

**典型的なケース**:
- UI更新ポーリング: 1秒ごとに read() 呼び出し
- ビルド中のみファイル更新
- 99%のケースで早期終了

### 3. ストリーム処理

**効果**: メモリ使用量を抑える

**ビフォー**:
```typescript
// ファイル全体をメモリに読み込み
const content = await fs.readFile('logs.json', 'utf-8')  // 10MB
const lines = content.split('\n')
lines.forEach(line => JSON.parse(line))
```

**アフター**:
```typescript
// ストリームで1行ずつ処理
const stream = fs.createReadStream('logs.json')
for await (const line of stream.pipe(split())) {
  JSON.parse(line)  // 1行ずつメモリ解放
}
```

**メモリ使用量**:
- 全体読み込み: 10MB
- ストリーム: 数KB

## エラーハンドリング

### ファイルが存在しない

```typescript
try {
  await reader.read()
} catch (error) {
  if (error.code === 'ENOENT') {
    console.error('Log file not found:', filepath)
  }
}
```

**原因**: セッションディレクトリはあるがログファイルがない

### JSON パースエラー

```typescript
try {
  const item = JSON.parse(line)
} catch (e) {
  console.error('Failed to parse JSON line:', line)
  throw e
}
```

**原因**:
- ログファイルが破損
- 書き込み中にファイルを読み取り（不完全な行）

**対策**: @rolldown/debugプラグインがアトミックに書き込み

### ファイル書き込み中の読み取り

**問題**: ビルド実行中にUIがログを読み取る

**対策**:
- 増分読み取りで部分的に読める
- JSON Lines形式なので不完全な最終行は無視

## リソース管理

### dispose()メソッド

```typescript
dispose() {
  readers.delete(this.filepath)  // シングルトンキャッシュから削除
  this.manager.dispose()         // イベント配列をクリア
}

[Symbol.dispose]() {
  this.dispose()
}
```

**使用例**:
```typescript
using reader = RolldownEventsReader.get('logs.json')
await reader.read()
// スコープ終了時に自動的にdispose()実行
```

## 関連ファイル

- `packages/vite/src/node/rolldown/events-reader.ts:28-45` - read()実装
- `packages/vite/src/node/rolldown/events-manager.ts:120-185` - handleEvent()実装
- `packages/vite/src/node/utils/json-parse-stream.ts` - JSON Linesパーサー
- `packages/vite/src/node/rolldown/logs-manager.ts` - 呼び出し元

## まとめ

`RolldownEventsReader.read()` の処理内容:

1. **ファイル情報取得** - mtimeとsizeでファイル状態確認
2. **変更チェック** - 前回読み取り時から変更なしなら早期終了
3. **増分読み取り** - 前回の続きからストリーム読み取り
4. **JSON Linesパース** - 1行ずつJSONパースして処理
5. **イベント処理** - RolldownEventsManager.handleEvent()で処理
6. **位置更新** - 次回の増分読み取りのため位置記録

この増分読み取り方式により、大きなログファイルでも高速かつメモリ効率的に処理できます。
