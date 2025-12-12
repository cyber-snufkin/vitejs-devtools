# v0.0.0-alpha.19 新機能詳細

このドキュメントは、v0.0.0-alpha.7 から v0.0.0-alpha.19 までに追加された主要な新機能を詳しく解説します。

## 目次

1. [Vite 8 対応](#1-vite-8-対応)
2. [ターミナルサポート](#2-ターミナルサポート)
3. [グラフセレクター](#3-グラフセレクター)
4. [チャンク機能拡張](#4-チャンク機能拡張)
5. [カスタムレンダラー](#5-カスタムレンダラー)
6. [イベントシステム](#6-イベントシステム)
7. [Launcher改善](#7-launcher改善)
8. [UI/UX改善](#8-uiux改善)

---

## 1. Vite 8 対応

**コミット**: `0738d13` - feat: switch to Vite 8

### 概要

DevToolsがVite 8に対応しました。これにより最新のViteエコシステムで利用可能になります。

### 影響

- `rolldown-vite` のバージョン要件が更新
- 一部のAPIに互換性の変更がある可能性

### 確認方法

```bash
# package.jsonでViteバージョンを確認
cat package.json | grep vite
```

---

## 2. ターミナルサポート

**コミット**: `01ba983` - feat: basic terminals support (#136)

### 概要

DevTools内でターミナル出力を表示できるようになりました。ビルドプロセスのログをリアルタイムで確認できます。

### ファイル構成

```
packages/core/src/
├── node/
│   ├── host-terminals.ts          # ターミナルホスト機能
│   └── rpc/internal/
│       ├── terminals-list.ts      # ターミナル一覧RPC
│       └── terminals-read.ts      # ターミナル読み取りRPC
└── client/webcomponents/
    ├── components/
    │   ├── ViewBuiltinTerminals.vue      # ターミナル一覧UI
    │   └── ViewBuiltinTerminalPanel.vue  # ターミナルパネルUI
    └── state/
        └── terminals.ts           # ターミナル状態管理
```

### 主要な型定義

**場所**: `packages/kit/src/types/terminals.ts`

```typescript
interface TerminalInfo {
  id: string
  name: string
  // ... その他のプロパティ
}
```

### 使用方法

1. DevToolsを起動
2. ドックからターミナルアイコンをクリック
3. ビルドログがリアルタイムで表示される

### 制限事項

- 読み取り専用（インタラクティブ入力は不可）
- ビルドプロセスのログ表示に最適化

---

## 3. グラフセレクター

### 3.1 モジュールグラフセレクター

**コミット**: `4fd4692` - feat: module graph selector (#138)

#### 概要

モジュールグラフ内で特定のパスを選択・ハイライトできる機能です。

#### ファイル

- `packages/vite/src/app/composables/graph-path-selector.ts`
- `packages/vite/src/app/components/data/PathSelector.vue`
- `packages/vite/src/app/components/data/PathSelectorItem.vue`

#### 機能

- 2つのモジュール間のパスを検索
- 依存関係チェーンをハイライト表示
- 複雑な依存関係の可視化

#### 使用方法

1. グラフページ (`/session/[session]/graph`) を開く
2. セレクターパネルで開始モジュールを選択
3. 終了モジュールを選択
4. パスがハイライト表示される

### 3.2 チャンクグラフセレクター

**コミット**: `e1617b2` - feat: chunk graph selector (#144)

#### 概要

チャンクグラフでも同様のパス選択機能が利用可能です。

#### 使用方法

1. チャンクページ (`/session/[session]/chunks`) を開く
2. グラフビューを選択
3. セレクターでチャンク間のパスを確認

---

## 4. チャンク機能拡張

### 4.1 チャンク検索

**コミット**: `2213026` - feat: search for chunks (#140)

#### 機能

- チャンク名でフィルタリング
- リアルタイム検索

### 4.2 フラットリスト表示

**コミット**: `97b7b7d` - feat: chunk flat list view (#124)

#### 機能

- グラフ以外にフラットリストでも表示可能
- ソート・フィルター機能付き

#### ファイル

- `packages/vite/src/app/components/chunks/FlatList.vue`

### 4.3 initialタグ

**コミット**: `840ca77` - feat: add `initial` tag for chunk (#123)

#### 機能

- 初期ロードチャンクに `initial` タグを表示
- コード分割の分析に有用

### 4.4 インポート総サイズ

**コミット**: `d3992af` - feat(vite): add total size of imports for chunk

#### 機能

- チャンクがインポートするモジュールの合計サイズを表示
- バンドルサイズ最適化に有用

### 4.5 チャンクインポーター

**コミット**: `63c5bdd` - feat: chunk importers

#### 機能

- このチャンクをインポートしているチャンクを表示
- 依存関係の逆引きが可能

### 4.6 アセット情報

**コミット**: `04cb1a2` - feat: add chunk info for assets (#133)

#### 機能

- アセットにチャンク情報を追加
- アセット→チャンクの関連を表示

---

## 5. カスタムレンダラー

**コミット**: `0b678da` - feat(kit)!: refactor client script API, support custom renderer

### 概要

独自のUIレンダラーを定義してDevToolsを拡張できるようになりました。

### ファイル

- `packages/core/src/client/webcomponents/components/ViewCustomRenderer.vue`

### 使用方法

```typescript
ctx.docks.register({
  id: 'my-custom-view',
  type: 'custom-renderer',
  renderer: {
    setup(container) {
      // カスタムUIをcontainerにマウント
      container.innerHTML = '<div>My Custom UI</div>'
    },
    dispose() {
      // クリーンアップ処理
    }
  }
})
```

### メリット

- iframeより軽量
- DevTools UIとの統合が容易
- 任意のフレームワーク（React, Vue等）を使用可能

---

## 6. イベントシステム

**コミット**: `64794fa` - feat(kit)!: introduce events to client scripts

### 概要

クライアントスクリプトは1回のみ実行され、状態変更はイベントで通知されるようになりました。

### ファイル

- `packages/kit/src/types/events.ts`
- `packages/kit/src/utils/events.ts`

### 主要なイベント

```typescript
// ドック更新イベント
ctx.on('dock:update', (entry) => {
  console.log('Dock updated:', entry)
})

// 接続イベント
ctx.on('connect', () => {
  console.log('Connected to DevTools server')
})
```

### 移行ガイド

**旧コード（毎回実行）**:
```typescript
// クライアントスクリプト
function setup(ctx) {
  // このコードは毎回実行されていた
  updateUI(ctx.state)
}
```

**新コード（イベントベース）**:
```typescript
// クライアントスクリプト
function setup(ctx) {
  // 初回のみ実行
  updateUI(ctx.state)

  // 状態変更はイベントで検知
  ctx.on('state:change', (newState) => {
    updateUI(newState)
  })
}
```

---

## 7. Launcher改善

**コミット**: `f38b069` - feat(core): launcher view improvement

### 概要

起動画面（Launcher）のUIが改善されました。

### ファイル

- `packages/core/src/client/webcomponents/components/ViewLauncher.vue`

### 改善点

- より直感的なUI
- 接続状態の表示改善
- エラーメッセージの改善

---

## 8. UI/UX改善

### 8.1 展開可能コンテナ

**コミット**: `19d7a9a`, `2444c72` - feat: expandable container

#### ファイル

- `packages/vite/src/app/components/display/ExpandableContainer.vue`

#### 機能

- 長いリストを展開/折りたたみ可能
- パフォーマンス向上
- 見やすさ改善

### 8.2 リアクティブドックエントリー

**コミット**: `827a170` - feat: reactive dock entries

#### 機能

- ドックエントリーがリアクティブに更新
- 状態変更が即座に反映

### 8.3 Iconifyアイコン

**コミット**: `5aeb507` - feat: support rendering iconify icon

#### 機能

- Iconifyアイコンのレンダリングサポート
- より豊富なアイコン選択

### 8.4 Vite Plusロゴ

**コミット**: `7d9011c` - feat(kit): add vite plus logo

#### ファイル

- `packages/core/src/client/webcomponents/components/icons/VitePlus.vue`
- `packages/core/src/client/webcomponents/components/icons/VitePlusCore.vue`

### 8.5 ツールチップ改善

**コミット**: `98b084f` - feat(kit): improve tooltip

#### ファイル

- `packages/core/src/client/webcomponents/components/FloatingTooltip.vue`
- `packages/core/src/client/webcomponents/state/floating-tooltip.ts`

---

## まとめ

v0.0.0-alpha.19では以下の大きな改善が行われました：

| カテゴリ | 変更 | 影響度 |
|---------|------|--------|
| 互換性 | Vite 8対応 | 高 |
| 新機能 | ターミナルサポート | 中 |
| 新機能 | グラフセレクター | 中 |
| 拡張性 | カスタムレンダラー | 高 |
| API | イベントシステム | 高（破壊的変更） |
| UX | 各種UI改善 | 低 |

### アップグレード時の注意

1. **クライアントスクリプト**を使用している場合はイベントベースに移行
2. **RPC関数**のインポートパスが変更されている可能性あり
3. **Viteバージョン**の互換性を確認

---

## 参照コミット一覧

| コミット | 説明 |
|----------|------|
| `0738d13` | Vite 8対応 |
| `01ba983` | ターミナルサポート (#136) |
| `4fd4692` | モジュールグラフセレクター (#138) |
| `e1617b2` | チャンクグラフセレクター (#144) |
| `2213026` | チャンク検索 (#140) |
| `97b7b7d` | チャンクフラットリスト (#124) |
| `840ca77` | initialタグ (#123) |
| `04cb1a2` | アセットにチャンク情報 (#133) |
| `0b678da` | カスタムレンダラー |
| `64794fa` | イベントシステム |
| `f38b069` | Launcher改善 |
