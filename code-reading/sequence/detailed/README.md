# Vite DevTools 詳細処理シーケンス図

## 概要

このディレクトリには、Vite DevToolsの主要関数の内部処理を**ファイル・行単位の粒度**で可視化した詳細シーケンス図が含まれています。

高レベルのユースケースシーケンスは [../README.md](../README.md) を参照してください。

## 詳細シーケンス図一覧

### 1. createDevToolsContext() 内部処理

**ファイル**: [01-createDevToolsContext-internal.md](./01-createDevToolsContext-internal.md)

**実装場所**: `packages/core/src/node/context.ts:11-55`

**概要**: DevToolsコンテキスト作成の内部フロー

**主要な処理**:
- 空のコンテキストオブジェクト作成（Line 17-25）
- RpcFunctionsHostインスタンス化（Line 26）
  - JavaScript Proxyによる動的RPC関数アクセス
- DevToolsDockHost/ViewHostインスタンス化（Line 27-28）
- ビルトインRPC関数登録（Line 34-36）
- Viteプラグインのsetup()実行（Line 39-52）

**キーポイント**:
- Proxyパターンでの動的関数アクセス実装
- プラグインシステムの初期化フロー

---

### 2. RolldownEventsManager.handleEvent() 内部処理

**ファイル**: [02-RolldownEventsManager-handleEvent-internal.md](./02-RolldownEventsManager-handleEvent-internal.md)

**実装場所**: `packages/vite/src/node/rolldown/events-manager.ts:120-185`

**概要**: Rolldownビルドイベント処理の内部フロー

**主要な処理**:
- イベントID生成（Line 121-123）
- BuildStart/BuildEnd時刻記録（Line 127-133）
- StringRef参照システム（Line 135-138）
- ChunkGraphReady処理（Line 140-145）
- 文字列参照解決（Line 147）
- ビルドメトリクス記録（Line 148）
  - resolve/load/transform時間計算
  - プラグイン別メトリクス
- モジュール初期化（Line 150-162）
- ModuleGraphReady処理（Line 164-174）
- AssetsReady処理（Line 176-180）

**キーポイント**:
- 8種類のイベントタイプ処理
- DURATION_THRESHOLD（10ms）による最適化
- 文字列参照によるメモリ効率化

---

### 3. createWsServer() 内部処理

**ファイル**: [03-createWsServer-internal.md](./03-createWsServer-internal.md)

**実装場所**: `packages/core/src/node/ws.ts:16-61`

**概要**: WebSocket RPCサーバー作成の内部フロー

**主要な処理**:
- ポート番号解決（Line 19）
  - get-port-pleaseで空きポート検索
- WebSocketクライアント管理Set作成（Line 21）
- createWsRpcPreset()実行（Line 23-31）
  - WebSocketServer作成
  - 接続/切断ハンドラ登録
- createRpcServer()実行（Line 33-44）
  - createBirpcGroup()
  - プリセット初期化
- 接続メタデータ取得関数作成（Line 46-50）

**キーポイント**:
- クライアント接続時の非同期処理フロー
- birpcとWebSocketの統合方法
- Channel抽象化レイヤー

---

### 4. getDevToolsRpcClient() 内部処理

**ファイル**: [04-getDevToolsRpcClient-internal.md](./04-getDevToolsRpcClient-internal.md)

**実装場所**: `packages/kit/src/client/index.ts:19-66`

**概要**: クライアント側WebSocket RPC接続確立の内部フロー

**主要な処理**:
- baseURL正規化（Line 25-28）
  - 複数URLでフォールバック対応
- 接続メタデータ取得（Line 32-47）
  - `.vdt-connection.json` fetch試行
  - エラーハンドリング
- WebSocket URL構築（Line 49-51）
  - ポート番号 vs 完全URL
  - http→ws, https→wss 変換
- createWsRpcPreset()実行
  - WebSocket作成
  - イベントハンドラ登録（open/error/close）
- createRpcClient()実行
  - createBirpc()
  - Proxy経由のRPC関数アクセス

**キーポイント**:
- ブラウザ標準WebSocket APIの使用
- 非同期イベント処理（接続/エラー/切断）
- RPC通信フロー（送信/受信）

---

### 5. RolldownEventsReader.read() 内部処理

**ファイル**: [05-RolldownEventsReader-read-internal.md](./05-RolldownEventsReader-read-internal.md)

**実装場所**: `packages/vite/src/node/rolldown/events-reader.ts:28-45`

**概要**: ログファイル増分読み取りの内部フロー

**主要な処理**:
- ファイル情報取得（Line 29）
  - fs.stat()でmtimeとsize取得
- 変更チェック（Line 30-32）
  - 前回読み取り時から変更なしなら早期終了
- 増分読み取りストリーム作成（Line 33-35）
  - fs.createReadStream({ start: lastBytes })
- JSON Linesパース（Line 36-42）
  - parseJsonStreamWithConcatArrays()
  - 1行ずつJSON.parse()
  - RolldownEventsManager.handleEvent()呼び出し
- 読み取り位置更新（Line 43-44）
  - lastTimestamp, lastBytes更新

**キーポイント**:
- 増分読み取りによる高速化
- JSON Lines形式（1行=1JSON）
- ストリーム処理によるメモリ効率化

---

## 詳細シーケンス図の特徴

### 粒度

- **行番号**: 各処理がソースコードの何行目で実行されるか明記
- **変数値**: 実行時の変数の値や型を例示
- **分岐**: if/else, alt/opt, loopを詳細に記述
- **メソッド呼び出し**: 内部メソッドの呼び出しまで追跡

### 高レベルとの違い

| 比較項目 | 高レベルシーケンス | 詳細シーケンス |
|---------|------------------|--------------|
| **粒度** | ユースケース全体 | 関数内部の処理 |
| **行番号** | なし | あり（Line XX） |
| **ファイル** | エントリポイントのみ | 複数ファイル横断 |
| **変数値** | なし | 例示あり |
| **コード例** | 簡易 | 実装そのまま |
| **目的** | 全体フロー理解 | 実装詳細理解 |

## 使い分け

### 高レベルシーケンス図を使うべき場合

- Vite DevToolsの全体的な動作を理解したい
- エントリポイントから処理の流れを追いたい
- 各コンポーネントの役割を把握したい
- プレゼンテーションや説明資料として使いたい

**推奨**: [../README.md](../README.md) の5つのシーケンス図

### 詳細シーケンス図を使うべき場合

- 特定の関数の実装詳細を理解したい
- バグ修正や機能追加のため内部動作を知りたい
- パフォーマンス最適化のポイントを探したい
- コードレビューの参考資料として使いたい

**推奨**: このディレクトリの5つの詳細シーケンス図

## 関数間の関係

```
createDevToolsContext()                   (詳細1)
  ├─ RpcFunctionsHost作成
  ├─ DevToolsDockHost作成
  └─ プラグインsetup()実行
      └─ RPC関数登録
          └─ 後でRPC呼び出し可能に

createWsServer()                          (詳細3)
  ├─ WebSocketServer作成
  ├─ birpc統合
  └─ RPC関数ホスト登録
      └─ RpcFunctionsHostを使用 ←┐
                                  │
getDevToolsRpcClient()                    (詳細4)
  ├─ 接続メタデータ取得           │
  ├─ WebSocket接続               │
  └─ birpc作成                   │
      └─ サーバー側RPC関数呼び出し ┘

RolldownEventsManager.handleEvent()       (詳細2)
  ├─ イベント処理
  ├─ メトリクス記録
  └─ データ保存
      └─ ログファイルに書き込み
          └─ 後でRolldownEventsReader.read()で読み取り

RolldownEventsReader.read()               (詳細5)
  ├─ ログファイル読み取り
  ├─ JSON Linesパース
  └─ イベント処理
      └─ RolldownEventsManager.handleEvent()呼び出し
```

## データフロー

```
ビルド実行
  ↓
@rolldown/debug プラグイン
  ↓ イベント発行
RolldownEventsManager.handleEvent()        [詳細2]
  ↓ メトリクス記録
.rolldown/session-xxx/logs.json
  ↓ ファイル書き込み (by @rolldown/debug)
RolldownEventsReader.read()                [詳細5]
  ↓ 増分読み取り
RolldownEventsManager                      (再構築)
  ↓ データ提供
RPC関数 (vite:rolldown:list-sessions)
  ↓ WebSocket RPC
  ↓
クライアント (getDevToolsRpcClient)        [詳細4]
  ↓ RPC呼び出し
  ↓
サーバー (createWsServer)                  [詳細3]
  ↓ RPC処理
  ↓
DevToolsContext                            [詳細1]
  └─ RpcFunctionsHost
```

## 技術スタック詳細

### Node.js APIs

- **fs.createReadStream()**: 増分ストリーム読み取り（詳細5）
- **fs.promises.stat()**: ファイル情報取得（詳細5）
- **WebSocketServer**: ws library（詳細3）

### ブラウザ APIs

- **WebSocket**: ブラウザ標準API（詳細4）
- **fetch()**: 接続メタデータ取得（詳細4）
- **location**: URL情報（詳細4）

### ライブラリ

- **birpc**: 双方向RPC（詳細3, 4）
- **get-port-please**: 空きポート検索（詳細3）
- **ws**: WebSocketサーバー（詳細3）

### パターン

- **Proxy**: 動的RPC関数アクセス（詳細1, 4）
- **Singleton**: RolldownEventsReader（詳細5）
- **Observer**: イベントリスナー（詳細3, 4）
- **Stream**: ファイル読み取り（詳細5）

## パフォーマンス最適化ポイント

### 1. 増分読み取り（詳細5）

```typescript
// 前回の続きから読み取り
fs.createReadStream(filepath, { start: lastBytes })
```

**効果**: 大きなログファイルでも高速

### 2. 変更検出（詳細5）

```typescript
// ファイル変更なしなら早期終了
if (mtime.getTime() <= this.lastTimestamp) {
  return
}
```

**効果**: 不要なファイルアクセスを回避

### 3. DURATION_THRESHOLD（詳細2）

```typescript
// 10ms未満 && 変更なし → スキップ
if (no_changes && info.duration < 10) {
  return
}
```

**効果**: 無意味なメトリクスを記録しない

### 4. 文字列参照（詳細2）

```typescript
// 大きなコードを参照で管理
{ action: 'StringRef', id: 'ref1', content: '...' }
{ action: 'Load', content: '$ref:ref1' }
```

**効果**: イベントログのサイズ削減

## コーディングパターン

### Proxy パターン（詳細1, 4）

**用途**: 動的なRPC関数アクセス

```typescript
new Proxy({}, {
  get(_, prop) {
    const definition = definitions.get(prop as string)
    return getRpcHandler(definition, context)
  }
})

// 使用例
rpc['vite:rolldown:list-sessions']()
```

### Channel 抽象化（詳細3, 4）

**用途**: birpcとWebSocketの統合

```typescript
const channel = {
  post: (data) => ws.send(data),
  on: (fn) => ws.on('message', (data) => fn(data.toString())),
  serialize: JSON.stringify,
  deserialize: JSON.parse,
}
```

### 増分ストリーム（詳細5）

**用途**: メモリ効率的なファイル読み取り

```typescript
const stream = fs.createReadStream(filepath, {
  start: lastBytes  // 前回の続きから
})
for await (const line of stream.pipe(split())) {
  process(line)
}
```

## 調査方法

このシーケンス図は以下のツールを使用して作成されました：

1. **serena MCP**: ファイル読み取りとシンボル検索
   - `find_symbol`: 関数やクラスの定義を取得
   - `search_for_pattern`: コード内の特定パターン検索
   - `get_symbols_overview`: ファイルのシンボル一覧

2. **手動コードリーディング**: 行番号と変数値の確認

3. **実行トレース**: 実際の動作確認

## 関連ドキュメント

- **高レベルシーケンス図**: [../README.md](../README.md)
- **機能一覧**: [../../docs/features-overview.md](../../docs/features-overview.md)
- **プラグイン開発ガイド**: [../../docs/plugin-development-guide.md](../../docs/plugin-development-guide.md)

## ライセンス

このドキュメントは、Vite DevToolsプロジェクトのMITライセンスに従います。
