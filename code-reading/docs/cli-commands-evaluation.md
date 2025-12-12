# CLIコマンド評価

## 概要

このドキュメントは、VueFes Japan 2025のプレゼンテーション（`2025-10-25-vuefes-ja.pdf`）で紹介されたCLIコマンドと、現在のVite DevToolsの実装状況を評価します。

> **更新履歴**
> - 2024-12: v0.0.0-alpha.19対応（upstream 1b65b11）
>   - CLI実装がcli-commands.tsに分離
>   - buildコマンドの実装が進展（依然として最後にエラー）
>   - `--ui`フラグは依然として未実装
> - 初版: v0.0.0-alpha.6対応（upstream 8f2fc0e）

## プレゼンテーションで紹介されたコマンド

以下のコマンドがプレゼンテーションで紹介されました：

```bash
vite dev --ui
vite build --ui
vite test --ui
vite lint --ui
vite fmt --ui
vite lib --ui
```

これらは、Viteの各サブコマンドに`--ui`フラグを追加して、DevToolsのUIを起動する構想です。

## 現在の実装状況

### 実装されているコマンド

現在（v0.0.0-alpha.19）、以下のコマンドのみが実装されています：

#### 1. `vite-devtools` (デフォルトコマンド)

**用途**: スタンドアロンDevToolsサーバーを起動

**実装場所**:
- エントリー: `packages/core/src/node/cli.ts:21-30`
- 実装: `packages/core/src/node/cli-commands.ts:25-63`

**使用方法**:
```bash
vite-devtools [options]
```

**オプション**:
- `--root <root>`: ルートディレクトリ (デフォルト: `process.cwd()`)
- `--config <config>`: Vite設定ファイルのパス
- `--host <host>`: ホスト (デフォルト: `127.0.0.1`)
- `--port <port>`: ポート (デフォルト: `9999`)
- `--open`: ブラウザを自動起動 (デフォルト: `true`)

**実行例**:
```bash
# デフォルト設定で起動
vite-devtools

# カスタムポートで起動
vite-devtools --port 3000

# ブラウザを開かずに起動
vite-devtools --no-open
```

**動作**:
1. Vite設定を読み込み
2. DevToolsコンテキストを作成
3. WebSocketサーバー起動（ポート7812）
4. HTTPサーバー起動（指定ポート）
5. ブラウザで`http://localhost:{port}`を開く

#### 2. `vite-devtools build`

**用途**: DevToolsの静的ビルドを生成

**実装場所**:
- エントリー: `packages/core/src/node/cli.ts:11-19`
- 実装: `packages/core/src/node/cli-commands.ts:73-110`

**使用方法**:
```bash
vite-devtools build [options]
```

**オプション**:
- `--root <root>`: ルートディレクトリ (デフォルト: `process.cwd()`)
- `--config <config>`: Vite設定ファイルのパス
- `--base <baseURL>`: デプロイ用ベースURL (デフォルト: `/`)
- `--outDir <dir>`: 出力ディレクトリ (デフォルト: `.vite-devtools`)

**実行例**:
```bash
# デフォルト設定でビルド
vite-devtools build

# カスタム出力先
vite-devtools build --outDir dist/devtools

# カスタムベースURL
vite-devtools build --base /my-app/devtools/
```

**動作** (v0.0.0-alpha.19で改善):
1. DevToolsコンテキストを作成（`startStandaloneDevTools`）
2. 出力ディレクトリを作成・クリーンアップ
3. クライアントスタンドアロンファイルをコピー
4. 各ビューの静的ファイルをコピー
5. 接続設定を生成（`.vdt-connection.json`）
6. staticタイプのRPC関数のダンプを生成（`.vdt-rpc-dump.json`）

**⚠️ 注意**:
v0.0.0-alpha.19でも最後にエラーをスローしますが、実際のビルド処理は完了しています：
```javascript
throw new Error('[Vite DevTools] Build mode of Vite DevTools is not yet complete')
```

**v0.0.0-alpha.6からの改善点**:
- 実際のファイルコピーとRPCダンプ生成が動作するようになった
- 出力ディレクトリの自動クリーンアップ
- 複数のビュー（staticDirs）のサポート

## 未実装のコマンド

### `vite dev --ui`

**状態**: ❌ 未実装

**想定される動作**:
- `vite dev`コマンドにDevTools UIを統合
- 開発サーバー起動時に自動的にDevToolsを起動
- ブラウザでViteプロジェクトとDevToolsを同時に表示

**現在の代替方法**:
1. Viteプラグインとして統合:
   ```typescript
   // vite.config.ts
   import { DevTools } from '@vitejs/devtools'

   export default {
     plugins: [
       DevTools()
     ]
   }
   ```
2. 別ターミナルで`vite-devtools`を実行

### `vite build --ui`

**状態**: ❌ 未実装

**想定される動作**:
- ビルドプロセスをDevTools UIで可視化
- Rolldownのビルドメトリクスをリアルタイム表示
- ビルド完了後に結果を分析

**現在の代替方法**:
1. ビルド後に`vite-devtools`を起動
2. `.rolldown`ディレクトリのログを確認

### `vite test --ui`

**状態**: ❌ 未実装

**想定される動作**:
- テスト実行をUIで可視化
- テスト結果の詳細表示
- カバレッジレポートの表示

**現在の代替方法**:
- Vitestの独自UI: `vitest --ui`

### `vite lint --ui`

**状態**: ❌ 未実装

**想定される動作**:
- ESLintの実行結果をUIで表示
- ファイル別のエラー/警告一覧
- 自動修正の適用

**現在の代替方法**:
- ESLintを通常通り実行: `pnpm lint`
- ESLint Config Inspector: `npx @eslint/config-inspector`

### `vite fmt --ui`

**状態**: ❌ 未実装

**想定される動作**:
- コードフォーマットの実行とプレビュー
- フォーマット前後の差分表示
- ファイル単位での適用/スキップ

**現在の代替方法**:
- ESLint自動修正: `pnpm lint --fix`
- エディタの保存時フォーマット

### `vite lib --ui`

**状態**: ❌ 未実装

**想定される動作**:
- ライブラリモードのビルド可視化
- エクスポートの分析
- バンドルサイズの最適化提案

**現在の代替方法**:
- 通常のViteライブラリモード
- `vite-devtools build`で静的分析

## 実装の進捗状況

### 現在の焦点（v0.0.0-alpha.19）

✅ **完了**:
- スタンドアロンDevToolsサーバー
- Viteプラグイン統合
- Rolldownビルド分析
- WebSocket RPC通信
- Nuxt UIアプリケーション
- Vite 8対応
- ターミナルサポート
- グラフセレクター（モジュール/チャンク）

🚧 **進行中**:
- 静的ビルドモード（ほぼ完成、エラースローのみ残存）
- ビルド時検査の改善

⏸️ **保留**:
- 開発モード統合（Vite full-bundler待ち）
- `--ui`フラグサポート（Viteコア側の拡張が必要）
- webextパッケージ

### 将来の計画

プレゼンテーションで紹介されたコマンドは、**将来のビジョン**として提示されたものです。実装には以下の前提条件があります：

1. **Vite CLIの拡張**:
   - Viteコア側での`--ui`フラグサポート
   - DevTools統合APIの標準化

2. **full-bundler開発モード**:
   - Viteが完全なバンドラーモードをサポート
   - 開発時のビルドメトリクス取得

3. **プラグインエコシステム**:
   - test, lint, fmt等の統合
   - 標準化されたUI APIの提供

## 使用例（現在の実装）

### 1. 開発中のプロジェクトを分析

```bash
# プロジェクトのルートで
cd my-vite-project

# ビルドしてメタデータを生成
pnpm build

# DevToolsを起動
npx vite-devtools

# ブラウザで http://localhost:9999 を開く
```

### 2. Viteプラグインとして使用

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

### 3. 静的ビルドの生成（試験的）

```bash
# 静的DevToolsを生成
vite-devtools build --outDir public/devtools

# 静的サイトとしてホスト
# 注意: 現在は完全に動作しません
```

## まとめ

### 実装状況サマリー

| コマンド | 状態 | 代替方法 |
|---------|------|----------|
| `vite dev --ui` | ❌ 未実装 | Viteプラグイン + `vite-devtools` |
| `vite build --ui` | ❌ 未実装 | ビルド後に`vite-devtools` |
| `vite test --ui` | ❌ 未実装 | `vitest --ui` |
| `vite lint --ui` | ❌ 未実装 | `pnpm lint` + ESLint Inspector |
| `vite fmt --ui` | ❌ 未実装 | `pnpm lint --fix` |
| `vite lib --ui` | ❌ 未実装 | 通常のライブラリモード |
| `vite-devtools` | ✅ 実装済み | - |
| `vite-devtools build` | 🚧 ほぼ完成 | 最後にエラースロー |

### 評価結論

**プレゼンテーションで紹介されたコマンドは、このコードベース（v0.0.0-alpha.19）では利用できません。**

これらは将来的な機能提案であり、実装には：
1. Viteコア側の拡張が必要
2. Rolldownの成熟が必要
3. プラグインエコシステムの標準化が必要

**現時点での推奨アプローチ**:
- Viteプラグインとして`@vitejs/devtools`を使用
- 別途`vite-devtools`コマンドでスタンドアロンUIを起動
- ビルド後に`.rolldown`ディレクトリを分析

## 参考情報

### CLI実装コード（v0.0.0-alpha.19）

```typescript
// packages/core/src/node/cli.ts
// v0.0.0-alpha.19でcli-commands.tsに実装が分離

import cac from 'cac'
import { build, start } from './cli-commands'

const cli = cac('vite-devtools')

// buildコマンド
cli
  .command('build', 'Build devtools with current config file for static hosting')
  .option('--root <root>', 'Root directory', { default: process.cwd() })
  .option('--config <config>', 'Vite config file')
  .option('--base <baseURL>', 'Base URL for deployment', { default: '/' })
  .option('--outDir <dir>', 'Output directory', { default: '.vite-devtools' })
  .action(build)

// デフォルトコマンド
cli
  .command('', 'Start devtools')
  .option('--root <root>', 'Root directory', { default: process.cwd() })
  .option('--config <config>', 'Vite config file')
  .option('--host <host>', 'Host', { default: '127.0.0.1' })
  .option('--port <port>', 'Port', { default: 9999 })
  .option('--open', 'Open browser', { default: true })
  .action(start)

cli.help()
cli.parse()
```

```typescript
// packages/core/src/node/cli-commands.ts (抜粋)

export async function start(options: StartOptions) {
  const devtools = await startStandaloneDevTools({ cwd: options.root })
  const { h3 } = await createDevToolsMiddleware({...})
  // HTTP/WSサーバー起動
}

export async function build(options: BuildOptions) {
  const devtools = await startStandaloneDevTools({...})
  // 静的ファイルコピー、RPCダンプ生成
  throw new Error('[Vite DevTools] Build mode of Vite DevTools is not yet complete')
}
```

### 関連Issue

プロジェクトの進捗を追跡するには：
- [GitHub Issues](https://github.com/vitejs/devtools/issues)
- [TODO List (Issue #9)](https://github.com/vitejs/devtools/issues/9)
