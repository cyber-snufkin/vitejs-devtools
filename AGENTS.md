# AI Coding Agents Guideline

このファイルは、任意のAIコーディングエージェント（Claude Code、Cursor、GitHub Copilot、Windsurf等）がこのリポジトリで作業する際の共通ガイダンスを提供します。

Claude Code固有の情報は [CLAUDE.md](./CLAUDE.md) を参照してください。

## 言語設定

**開発者とのコミュニケーションは日本語で行ってください。**

## プロジェクト概要

Vite DevToolsは、ViteとRolldownの内部状態とビルド分析を可視化するためのツールセットです。現在は`rolldown-vite`でのみ動作します。プロジェクトは活発に開発中（アルファ段階）です。

**重要**: 現在、プロジェクトは**ビルド時の検査のみ**をサポートしています。開発モードは、Viteがフルバンドラー開発モードを取得するまで延期されています。

## パッケージマネージャー

**pnpm**（バージョン10.18.3以上）を使用してください。npmやyarnは使用しないでください。

## GitHub操作

**重要**: このリポジトリはfork（upstream: vitejs/devtools, origin: cyber-snufkin/vitejs-devtools）です。

Issue/PR作成時は**必ず**以下のように`--repo`オプションを指定してください：

```bash
# ✅ 正しい（forkリポジトリに投稿）
gh issue create --repo cyber-snufkin/vitejs-devtools --title "..." --body "..."
gh pr create --repo cyber-snufkin/vitejs-devtools --title "..." --body "..."

# ❌ 間違い（fork元に投稿されてしまう）
gh issue create --title "..." --body "..."
gh pr create --title "..." --body "..."
```

**理由**: `--repo`オプションを省略すると、デフォルトでupstream（vitejs/devtools）にIssue/PRが作成されてしまいます。

## 開発ワークフロー

### 初期セットアップ

```bash
pnpm install
pnpm build              # 最初に必須 - ./packages/vite/.rolldown にRolldownメタデータを生成
pnpm dev                # 開発サーバーを起動
```

**重要**: テストに必要な`./packages/vite/.rolldown`フォルダ配下のRolldownログを生成するため、`pnpm dev`の前に必ず`pnpm build`を実行する必要があります。

### よく使うコマンド

- `pnpm build` - すべてのパッケージを再帰的にビルド
- `pnpm build:debug` - デバッグモードでビルド（NUXT_DEBUG_BUILD=trueを設定）
- `pnpm watch` - すべてのパッケージのウォッチモード
- `pnpm dev` - 開発サーバーを起動（packages/viteで実行）
- `pnpm play:devtools` - デバッグログ付きでプレイグラウンドを実行（DEBUG='vite:devtools:*'）
- `pnpm play:devtools:standalone` - スタンドアロンdevtoolsプレイグラウンドを実行
- `pnpm play:ui` - UIプレイグラウンドを実行
- `pnpm lint` - コードベースをLint（最初にdev:prepareを実行）
- `pnpm test` - vitestでテストを実行
- `pnpm typecheck` - vue-tscで型チェック

### パッケージ固有のコマンド

特定のパッケージでコマンドを実行する場合:
```bash
pnpm -C packages/<package-name> <command>
```

## アーキテクチャ

### モノレポ構成

これは4つのメインパッケージを持つpnpmワークスペースモノレポです:

1. **`@vitejs/devtools` (packages/core)**: エントリーポイントとCLI
   - エクスポート: `createDevToolsContext`, `DevTools`, `createDevToolsMiddleware`
   - Node.jsプラグイン、RPCレイヤー、WebSocketサーバー、クライアント注入コードを含む
   - ビルド: TypeScriptコンパイルにtsdownを使用、加えてスタンドアロンViteビルド

2. **`@vitejs/devtools-kit` (packages/kit)**: 統合作成者向けのユーティリティライブラリ
   - DevToolsを拡張するための型とユーティリティを提供
   - 共有クライアント/サーバーユーティリティ
   - ビルド: tsdownを使用

3. **`@vitejs/devtools-vite` (packages/vite)**: 組み込みUIパネル
   - NuxtベースのUIアプリケーション
   - Vite/RolldownプロジェクトにDevToolsを統合するためのViteプラグイン
   - ビルドデータを分析するためのRolldown固有の統合を含む
   - ビルド: Nuxtビルドシステムを使用、dist/に出力
   - 開発: Nuxt開発サーバーを実行

4. **`@vitejs/devtools-rpc` (packages/rpc)**: RPCレイヤー
   - birpcを使用した双方向RPC通信
   - クライアント/サーバー通信用のWebSocketプリセット
   - ビルド: tsdownを使用

### 主要な技術詳細

- **Catalog dependencies**: pnpm-workspace.yamlで定義されたpnpmカタログ機能を使用した一元的な依存関係バージョン管理
- **Viteバージョン**: `rolldown-vite`を使用（標準のViteではない） - pnpm-workspace.yamlでバージョンをロック
- **Rolldown統合**: Rolldownバージョンはロックされており、破壊的変更が予想されます。最新のコミットをプル後は`./packages/vite/.rolldown`を削除して再ビルド
- **ビルドシステム**: TypeScriptパッケージは`tsdown`、UIパッケージはNuxt/ViteとRolldownを使用
- **UIフレームワーク**: packages/viteはNuxt 4、Vue 3、UnoCSS、VueUseを使用
- **テスト**: Vitestはワークスペースルートで設定され、packages/*内のプロジェクトで実行

### データフロー

1. DevToolsプラグインがVite/Rolldownビルドプロセスにフック
2. ビルドメタデータはRolldownのデバッグプラグイン（`@rolldown/debug`）によってキャプチャ
3. データは`.rolldown`ディレクトリに保存
4. RPCレイヤー（WebSocket経由のbirpc）がNode.jsとクライアント間で通信
5. NuxtベースのUIがビルドデータを可視化

### 重要な開発上の注意事項

- UIパッケージ（packages/vite）はカスタムベースURL `/.devtools-vite/` でNuxtを使用
- ビルド成果物はpackages/vite/distに配置
- プロジェクトは内部パッケージ依存関係にワークスペースプロトコル（`workspace:*`）を使用
- Rolldownデータフォーマットは不安定 - 新しいコミットをプルした後は常に再ビルドが必要
- 開発モード機能は現在保留中（webextパッケージは積極的に開発されていない）
- `prepare`スクリプトはkitとrpcパッケージをビルドし、その後viteパッケージのdev:prepareを実行

## コミットメッセージ

**日本語のConventional Commit形式**で記述してください。

### フォーマット

```
<type>(<scope>): <subject>

<body>

<footer>
```

### type（必須）

- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメントのみの変更
- `style`: コードの意味に影響しない変更（空白、フォーマット等）
- `refactor`: バグ修正でも機能追加でもないコード変更
- `perf`: パフォーマンス改善
- `test`: テストの追加・修正
- `chore`: ビルドプロセスやツールの変更

### scope（任意）

変更対象のパッケージやモジュール名（例: `core`, `vite`, `kit`, `rpc`）

### subject（必須）

- 日本語で簡潔に記述
- 文末に句点（。）を付けない
- 命令形で記述（例: 「追加する」ではなく「追加」）

### body（推奨）

- 変更の詳細、理由、背景を日本語で記述
- 必要に応じて箇条書きを使用
- 参照するupstreamのコミットハッシュがあれば記載

### 例

```
docs(code-reading): コードリーディングノートを追加

upstream vitejs/devtools@8f2fc0e 時点のコードを基に作成

- アーキテクチャ分析とシーケンス図
- サーバー起動、プラグイン統合、WebSocket RPCフロー
- TypeScript/ESLint設定ドキュメント
- プラグイン開発ガイド
```

## コードスタイル

- ESLint設定は@antfu/eslint-configを拡張
- packages/vite/src/node/**/*.tsではconsoleログ出力が許可されている
- プレコミットフックは`pnpm i --frozen-lockfile --ignore-scripts --offline`とlint-stagedを自動修正付きで実行

## TypeScript設定

- ベース設定はtsconfig.base.jsonにあり
- includeWorkspace: trueによるワークスペース全体の型チェック
- Nuxtはpackages/vite/src/.nuxt/に独自のtsconfig参照を生成

## コントリビューションに関する注意事項

- devtools-webextパッケージは将来の開発モード用に計画されています - 現在は貢献不要
- 新機能を追加する前に、議論のためにissueを提出してください
- issue #9のTODOリスト（hold-off項目を除く）で支援が必要な領域を確認してください
