# Fork元リポジトリのブランチ調査

## 概要

このドキュメントは、VueFes Japan 2025のプレゼンテーションで紹介されたCLIコマンド（`vite dev --ui`等）が、fork元のリポジトリ（https://github.com/vitejs/devtools）のいずれかのブランチに実装されているかを調査した結果をまとめたものです。

## 調査対象

**Fork元リポジトリ**: https://github.com/vitejs/devtools

**調査したブランチ**:
1. `main` - メインブランチ
2. `feat/devtools-core` - devtools-coreパッケージの機能実装ブランチ
3. `feat/chunk-graph-view` - チャンクグラフビューの機能実装ブランチ

**探していたコマンド**:
- `vite dev --ui`
- `vite build --ui`
- `vite test --ui`
- `vite lint --ui`
- `vite fmt --ui`
- `vite lib --ui`

## 調査結果

### 1. `main` ブランチ

**状態**: 現在のforkと同じ

**CLI実装**: `packages/core/src/node/cli.ts`

**利用可能なコマンド**:
```bash
# スタンドアロンDevToolsサーバーを起動
vite-devtools [options]

# 静的ビルドを生成（未完成）
vite-devtools build [options]
```

**結論**: ❌ プレゼンテーションのコマンドは実装されていない

### 2. `feat/devtools-core` ブランチ

**状態**: パッケージ構造が異なる実験的ブランチ

**主な変更点**:
- `packages/vite` → `packages/devtools-vite` にリネーム
- より完成度の高いビルドモード実装
- パッケージ分離の改善

**CLI実装**: `packages/devtools-vite/src/node/cli.ts`

**利用可能なコマンド**:
```bash
# デフォルトコマンド（mainブランチと同じ）
vite-devtools [options]

# ビルドコマンド（mainより完成度が高い）
vite-devtools build [options]
```

**buildコマンドの違い**:

**mainブランチ**:
```typescript
cli
  .command('build', 'Build devtools with current config file for static hosting')
  .action(async (options) => {
    // ...
    throw new Error('[Vite DevTools] Build mode of Vite DevTools is not yet complete')
  })
```

**feat/devtools-coreブランチ**:
```typescript
cli
  .command('build', 'Build devtools with current config file for static hosting')
  .option('--root <root>', 'Root directory', { default: process.cwd() })
  .option('--depth <depth>', 'Max depth to list dependencies', { default: 8 })
  .action(async (options) => {
    const cwd = resolve(options.root || process.cwd())

    // RPC関数を作成
    const rpc = await import('./functions')
      .then(async r => await r.createServerFunctions({
        cwd,
        mode: 'build',
        manager: new RolldownLogsManager(join(cwd, '.rolldown')),
      }))

    // RPC関数のダンプを生成
    const rpcDump: ServerFunctionsDump = {
      'vite:get-payload': await rpc['vite:get-payload'](),
    }

    // 静的ファイルをビルド
    const staticDir = join(cwd, options.outDir || '.vite-devtools')
    await mkdir(staticDir, { recursive: true })
    await copyFile(
      join(staticClientDir, 'index.html'),
      join(staticDir, 'index.html'),
    )
    await writeFile(
      join(staticDir, '.vdt-rpc-dump.json'),
      JSON.stringify(rpcDump, null, 2),
    )
    // ... 接続設定の生成など

    console.log(c.green`${MARK_CHECK} DevTools built to ${staticDir}`)
  })
```

**主な改善点**:
- エラーをスローせず、実際にビルドを完了する
- RPCダンプ（`.vdt-rpc-dump.json`）を生成
- 静的HTMLとメタデータを出力
- より実用的な実装

**結論**: ❌ プレゼンテーションのコマンドは実装されていないが、`vite-devtools build`の実装はより完成度が高い

### 3. `feat/chunk-graph-view` ブランチ

**状態**: UI機能追加ブランチ

**主な変更点**:
- チャンクグラフビューのUI実装
- モジュール依存関係の可視化機能
- UIコンポーネントの追加

**CLI実装**: mainブランチと同じ

**結論**: ❌ プレゼンテーションのコマンドは実装されていない（CLIに変更なし）

## ブランチ比較表

| ブランチ | パッケージ構造 | CLIコマンド | `vite --ui`サポート | buildコマンド | 特筆事項 |
|---------|---------------|------------|---------------------|--------------|----------|
| `main` | packages/core, kit, vite, rpc | `vite-devtools`, `vite-devtools build` | ❌ | 🚧 未完成 | 現在のforkの元 |
| `feat/devtools-core` | packages/devtools-vite, kit, rpc | `vite-devtools`, `vite-devtools build` | ❌ | ✅ 動作する | パッケージ構造の再編成 |
| `feat/chunk-graph-view` | packages/core, kit, vite, rpc | `vite-devtools`, `vite-devtools build` | ❌ | 🚧 未完成 | UI機能追加のみ |

## コミット履歴の分析

### mainブランチ
最新のコミット（2025年10月時点）:
- feat: package detail view (#116)
- chore: remove useless comments
- chore: update script command (#114)
- chore: prevent page reloads (#113)

→ 最近の開発はUI機能の改善に集中

### feat/devtools-coreブランチ
主要なコミット:
- refactor: rename vite package to devtools-vite
- feat: complete static build implementation
- feat: improve RPC dump generation

→ アーキテクチャの改善と静的ビルドの完成度向上

### feat/chunk-graph-viewブランチ
主要なコミット:
- feat: add chunk graph visualization
- feat: improve module dependency view
- ui: add graph layout components

→ データ可視化機能の追加

## 結論

### プレゼンテーションのコマンドについて

**❌ すべてのブランチで未実装**

プレゼンテーションで紹介された以下のコマンドは、**upstream リポジトリのどのブランチにも実装されていません**:

```bash
vite dev --ui
vite build --ui
vite test --ui
vite lint --ui
vite fmt --ui
vite lib --ui
```

### 実装状況の理解

これらのコマンドは**将来のビジョン**として提示されたものであり、実装には以下の前提条件が必要です:

1. **Vite CLI側の拡張**:
   - Viteコア自体が`--ui`フラグをサポートする必要がある
   - 現在のViteには`--ui`フラグのサポートが存在しない

2. **DevTools統合API**:
   - Vite側にDevTools統合のための標準APIが必要
   - プラグインシステムの拡張が必要

3. **full-bundler開発モード**:
   - Viteが開発時に完全なバンドラーモードをサポートする必要がある
   - 現在は`rolldown-vite`でビルドモードのみサポート

### 現在利用可能なアプローチ

#### 方法1: スタンドアロンDevTools
```bash
# プロジェクトをビルド
pnpm build

# DevToolsを起動
npx vite-devtools

# ブラウザで http://localhost:9999 にアクセス
```

#### 方法2: Viteプラグイン統合
```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import { DevTools } from '@vitejs/devtools'

export default defineConfig({
  plugins: [
    DevTools({
      builtinDevTools: true,  // UIパネルを有効化
    }),
  ],
})
```

```bash
# 開発サーバー起動
pnpm dev

# DevToolsは /.devtools/ でアクセス可能
```

#### 方法3: feat/devtools-coreブランチの静的ビルド（より完成度が高い）

もし静的ビルドが必要な場合は、`feat/devtools-core`ブランチの実装を使用することを検討できます:

```bash
# feat/devtools-coreブランチをチェックアウト
git checkout upstream/feat/devtools-core

# 依存関係をインストール
pnpm install

# プロジェクトをビルド
pnpm build

# DevToolsを静的ビルド
pnpm vite-devtools build --outDir .vite-devtools

# 静的ファイルが生成される:
# .vite-devtools/
#   ├── index.html
#   ├── .vdt-rpc-dump.json
#   └── .vdt-connection.json
```

## 推奨アクション

### 短期的（現在）

1. **スタンドアロンモード**を使用:
   ```bash
   npx vite-devtools
   ```

2. **Viteプラグイン統合**を使用:
   ```typescript
   // vite.config.ts
   plugins: [DevTools({ builtinDevTools: true })]
   ```

### 中期的（feat/devtools-coreマージ後）

3. **静的ビルドモード**が利用可能に:
   ```bash
   vite-devtools build
   ```

### 長期的（将来）

4. **Vite統合コマンド**が実装される可能性:
   ```bash
   vite dev --ui
   vite build --ui
   # etc.
   ```

これには以下が必要:
- Viteコアへの`--ui`フラグサポート追加
- Rolldownのfull-bundler開発モード完成
- DevTools統合APIの標準化

## 参考情報

### 関連Issue・PR

- [TODO List (Issue #9)](https://github.com/vitejs/devtools/issues/9) - プロジェクトの進捗状況
- GitHub Issues: 今後の実装計画を確認可能

### ブランチの役割

- **main**: 安定版（現在のforkの元）
- **feat/devtools-core**: パッケージ構造の改善と静的ビルド実装
- **feat/chunk-graph-view**: UI機能追加

### 技術的背景

プレゼンテーションは、Vite DevToolsの**将来の可能性**を示すものであり、現在の実装状況とは区別して理解する必要があります。

**現状**:
- Rolldown統合（ビルドモードのみ）
- スタンドアロンDevToolsサーバー
- Viteプラグイン統合

**将来のビジョン**:
- Vite CLIとの完全統合
- 開発モードサポート
- 統一された`--ui`フラグ

## まとめ

プレゼンテーションで紹介された`vite dev --ui`等のコマンドは、**upstream リポジトリのどのブランチにも実装されていません**。これらは将来的な構想であり、実装には Vite コア側の拡張が必要です。

**現時点での推奨アプローチ**:
1. `vite-devtools`コマンドでスタンドアロンサーバーを起動
2. Viteプラグインとして統合して`/.devtools/`でアクセス
3. 静的ビルドが必要な場合は`feat/devtools-core`ブランチを検討

**開発の焦点**:
- 現在: Rolldownビルド分析の改善
- 短期: 静的ビルドモードの完成（feat/devtools-core）
- 長期: Vite統合コマンドの実装（Viteコア側の変更が必要）
