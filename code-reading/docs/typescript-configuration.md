# TypeScript設定の詳細

## 概要

Vite DevToolsプロジェクトは、モノレポ全体で統一されたTypeScript設定を使用しています。

## ベース設定 (tsconfig.base.json)

### 場所
`/tsconfig.base.json`

### 設定内容

```json
{
  "compilerOptions": {
    "composite": true,
    "target": "esnext",
    "lib": ["esnext"],
    "rootDir": ".",
    "module": "esnext",
    "moduleResolution": "Bundler",
    "paths": {
      "@vitejs/devtools-kit/client": ["./packages/kit/src/client/index"],
      "@vitejs/devtools-kit": ["./packages/kit/src/index"],
      "@vitejs/devtools-vite": ["./packages/vite/src/index"],
      "@vitejs/devtools": ["./packages/core/src/index"]
    },
    "resolveJsonModule": true,
    "strict": true,
    "noEmit": true,
    "isolatedDeclarations": false,
    "skipLibCheck": true
  }
}
```

### 重要な設定項目

#### `composite: true`
- プロジェクト参照を有効化
- モノレポでの型チェックを高速化
- 増分ビルドをサポート

#### `target: "esnext"`
- 最新のECMAScript機能を使用
- モダンなJavaScript構文をサポート

#### `moduleResolution: "Bundler"`
- バンドラー（Vite/Rolldown）に最適化された解決方法
- `package.json`の`exports`フィールドを理解
- TypeScript 5.0+の新しい解決方法

#### `paths` (パスエイリアス)
内部パッケージへの参照を簡潔に:
```typescript
// Before: import { foo } from '../../kit/src/index'
// After:  import { foo } from '@vitejs/devtools-kit'
```

#### `strict: true`
すべての厳格な型チェックオプションを有効化:
- `noImplicitAny`
- `strictNullChecks`
- `strictFunctionTypes`
- `strictBindCallApply`
- `strictPropertyInitialization`
- `noImplicitThis`
- `alwaysStrict`

#### `isolatedDeclarations: false`
- 現在は無効化
- 将来的に有効化する可能性あり
- 各モジュールが独立して型定義を生成できるようにする

#### `skipLibCheck: true`
- `.d.ts`ファイルの型チェックをスキップ
- ビルド時間を短縮
- サードパーティライブラリの型エラーを無視

## パッケージ別設定

### packages/core

**場所**: `packages/core/tsconfig.json`

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "lib": ["dom"]
  }
}
```

**特徴**:
- DOMライブラリを追加（クライアントコード用）
- ベース設定を継承

### packages/webext

**場所**: `packages/webext/tsconfig.json`

同様の構成（Web Extension用）

### その他のパッケージ (kit, rpc, vite)

これらのパッケージはtsconfig.jsonを持たず、ビルド時にtsdown.config.tsを使用します。

## ビルド設定 (tsdown)

各パッケージは`tsdown`を使用してTypeScriptをビルドします。

### packages/kit/tsdown.config.ts

```typescript
import { defineConfig } from 'tsdown'

export default defineConfig({
  entry: {
    index: 'src/index.ts',
    client: 'src/client/index.ts',
  },
  exports: true,
  clean: true,
  tsconfig: '../../tsconfig.base.json',
  dts: true,
})
```

**設定項目**:
- `entry`: エントリーポイント（複数可）
- `exports`: `package.json`の`exports`フィールドを自動生成
- `clean`: ビルド前にdistディレクトリをクリーン
- `tsconfig`: 使用するtsconfig
- `dts`: 型定義ファイル（.d.ts）を生成

### packages/rpc/tsdown.config.ts

```typescript
import { defineConfig } from 'tsdown'

export default defineConfig({
  entry: {
    'index': 'src/index.ts',
    'presets/ws/client': 'src/presets/ws/client.ts',
    'presets/ws/server': 'src/presets/ws/server.ts',
    'presets/index': 'src/presets/index.ts',
  },
  tsconfig: '../../tsconfig.base.json',
  clean: true,
  dts: true,
  exports: true,
})
```

**特徴**:
- 複数のエントリーポイント（index, presets）
- サブパスエクスポートをサポート

### packages/core/tsdown.config.ts

```typescript
import { defineConfig } from 'tsdown'
import Vue from 'unplugin-vue/rolldown'
import pkg from './package.json'
import { buildCSS } from './src/client/webcomponents/scripts/build-css'

const define = {
  'import.meta.env.VITE_DEVTOOLS_LOCAL_DEV': 'false',
  'process.env.VITE_DEVTOOLS_LOCAL_DEV': 'false',
}

export default defineConfig({
  exports: true,
  plugins: [
    Vue({
      isProduction: true,
    }),
  ],
  external: [
    '@vitejs/devtools/client/webcomponents',
    /^node:/,
    ...Object.keys(pkg.dependencies),
  ],
  clean: true,
  platform: 'neutral',
  tsconfig: '../../tsconfig.base.json',
  entry: {
    'index': 'src/index.ts',
    'dirs': 'src/dirs.ts',
    'cli': 'src/node/cli.ts',
    'client/inject': 'src/client/inject/index.ts',
    'client/webcomponents': 'src/client/webcomponents/index.ts',
  },
  dts: true,
  inputOptions: {
    experimental: {
      resolveNewUrlToAsset: false,
    },
  },
  define,
  hooks: {
    'build:before': async function () {
      await buildCSS()
    },
  },
})
```

**高度な設定**:
- `plugins`: Vueプラグインを使用（.vueファイルのコンパイル）
- `external`: バンドルしない依存関係を指定
- `platform: 'neutral'`: Node.jsとブラウザ両方で動作
- `define`: コンパイル時定数の定義
- `hooks`: ビルド前にCSSを生成

## 型チェック

### ワークスペース全体

```bash
pnpm typecheck
```

実行内容:
```bash
vue-tsc -b --noEmit
```

**vue-tsc**:
- VueのSFC（Single File Component）の型チェック
- `-b`: ビルドモード（プロジェクト参照を使用）
- `--noEmit`: ファイルを出力せず型チェックのみ

## ベストプラクティス

### 1. パスエイリアスの使用

```typescript
// ❌ 相対パス
import { createRpcServer } from '../../../rpc/src/server'

// ✅ エイリアス
import { createRpcServer } from '@vitejs/devtools-rpc'
```

### 2. 型の明示

strict modeが有効なため、型を明示する:

```typescript
// ❌ 暗黙のany
function process(data) {
  return data.value
}

// ✅ 型を明示
function process(data: { value: string }): string {
  return data.value
}
```

### 3. null/undefinedのチェック

```typescript
// ❌
function getName(user: User | null) {
  return user.name // Error: Object is possibly 'null'
}

// ✅
function getName(user: User | null) {
  return user?.name ?? 'Unknown'
}
```

## トラブルシューティング

### 型エラーが消えない

```bash
# node_modulesを削除して再インストール
rm -rf node_modules packages/*/node_modules
pnpm install

# 型定義を再生成
pnpm -r run build
```

### パスエイリアスが解決されない

1. tsconfig.base.jsonの`paths`を確認
2. IDEを再起動
3. TypeScript Language Serverを再起動

### ビルドは成功するが型エラーが出る

- `skipLibCheck: true`が原因の可能性
- サードパーティの型定義を確認
- `@types/*`パッケージをインストール

## 参考リンク

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [tsdown Documentation](https://tsdown.org/)
- [TypeScript Module Resolution](https://www.typescriptlang.org/docs/handbook/modules/theory.html)
