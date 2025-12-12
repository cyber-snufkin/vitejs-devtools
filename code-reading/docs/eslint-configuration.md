# ESLint設定の詳細

## 概要

Vite DevToolsは[@antfu/eslint-config](https://github.com/antfu/eslint-config)を使用した、オピニオネイテッドなESLint設定を採用しています。

## 設定ファイル

### eslint.config.js

**場所**: `/eslint.config.js`

```javascript
// @ts-check
import antfu from '@antfu/eslint-config'
import nuxt from './packages/vite/src/.nuxt/eslint.config.mjs'

export default antfu({
  pnpm: true,
})
  .append(nuxt())
  .append({
    files: ['./packages/vite/src/node/**/*.ts'],
    rules: {
      'no-console': 'off',
    },
  })
```

## 設定の構成要素

### 1. @antfu/eslint-config

**特徴**:
- ✅ オールインワン設定（TypeScript, Vue, JSON, YAML等をサポート）
- ✅ 自動修正（フォーマッター不要）
- ✅ 最小限のセットアップ
- ✅ ESLint Flat Configベース

**有効化されている機能**:
```javascript
antfu({
  pnpm: true,  // pnpmモノレポサポート
})
```

#### デフォルトで有効な統合

1. **JavaScript/TypeScript**
   - 型安全性のチェック
   - 未使用インポートの削除
   - インポート順序の自動整理

2. **Vue** (自動検出)
   - Vue 3のベストプラクティス
   - Composition APIのルール
   - SFCの構文チェック

3. **JSON/JSONC**
   - 自動フォーマット
   - 構文検証

4. **YAML**
   - フォーマットと検証

5. **Markdown**
   - コードブロックの検証
   - フォーマット

### 2. Nuxt統合

```javascript
.append(nuxt())
```

Nuxtプロジェクト（packages/vite）のための追加ルール:
- Nuxt Auto-importの認識
- Nuxt固有のベストプラクティス
- Server/Clientコードの分離

### 3. カスタムルール

```javascript
.append({
  files: ['./packages/vite/src/node/**/*.ts'],
  rules: {
    'no-console': 'off',
  },
})
```

**Node.jsコードでのconsole許可**:
- `packages/vite/src/node/**/*.ts`でのみ有効
- サーバーサイドログ出力のため
- クライアントコードでは引き続き禁止

## @antfu/eslint-configの主要ルール

### コードスタイル

#### インデント
```javascript
// デフォルト: 2スペース
{
  stylistic: {
    indent: 2
  }
}
```

#### クォート
```javascript
// デフォルト: シングルクォート
{
  stylistic: {
    quotes: 'single'
  }
}
```

#### セミコロン
- デフォルト: セミコロンなし
- 必要な場合のみ自動で追加

### TypeScript

#### 型定義スタイル
```typescript
// ✅ Prefer type
type User = {
  name: string
}

// ❌ Avoid interface (unless extending)
interface User {
  name: string
}
```

#### 未使用変数
```typescript
// ❌ Unused imports are removed automatically
import { foo, bar } from './module'
console.log(foo)  // bar is unused, will be removed on save

// ✅
import { foo } from './module'
console.log(foo)
```

### Vue

#### コンポーネント名
```vue
<!-- ✅ PascalCase -->
<script setup lang="ts">
defineOptions({
  name: 'MyComponent'
})
</script>

<!-- ❌ kebab-case -->
<script>
export default {
  name: 'my-component'
}
</script>
```

#### script setup推奨
```vue
<!-- ✅ Composition API with script setup -->
<script setup lang="ts">
const count = ref(0)
</script>

<!-- ⚠️ Options API (allowed but not preferred) -->
<script lang="ts">
export default {
  data() {
    return { count: 0 }
  }
}
</script>
```

## エディタ統合

### VS Code

**.vscode/settings.json** (推奨設定):

```json
{
  "prettier.enable": false,
  "editor.formatOnSave": false,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "never"
  },
  "eslint.rules.customizations": [
    { "rule": "style/*", "severity": "off", "fixable": true },
    { "rule": "format/*", "severity": "off", "fixable": true },
    { "rule": "*-indent", "severity": "off", "fixable": true },
    { "rule": "*-spacing", "severity": "off", "fixable": true },
    { "rule": "*-spaces", "severity": "off", "fixable": true },
    { "rule": "*-order", "severity": "off", "fixable": true },
    { "rule": "*-dangle", "severity": "off", "fixable": true },
    { "rule": "*-newline", "severity": "off", "fixable": true },
    { "rule": "*quotes", "severity": "off", "fixable": true },
    { "rule": "*semi", "severity": "off", "fixable": true }
  ],
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact",
    "vue",
    "html",
    "markdown",
    "json",
    "jsonc",
    "yaml",
    "toml"
  ]
}
```

**設定のポイント**:
1. Prettierを無効化（ESLintが代替）
2. 保存時に自動修正
3. スタイリングルールはエディタでエラー表示しない（自動修正のみ）

## Pre-commit Hooks

**package.json**:

```json
{
  "simple-git-hooks": {
    "pre-commit": "pnpm i --frozen-lockfile --ignore-scripts --offline && npx lint-staged"
  },
  "lint-staged": {
    "*": "eslint --fix"
  }
}
```

**動作**:
1. コミット前に依存関係チェック
2. ステージされたファイルをESLintで自動修正
3. 修正後のファイルを再ステージング

## コマンド

### Lint実行

```bash
# 全ファイルをLint
pnpm lint

# 自動修正
pnpm lint --fix
```

**実際のコマンド**:
```bash
pnpm -C packages/vite run dev:prepare && eslint .
```

**注意**: `dev:prepare`を先に実行してNuxt設定を生成

### Lint設定の確認

```bash
npx @eslint/config-inspector
```

ブラウザで設定を可視化:
- 有効なルール一覧
- ファイル別の適用ルール
- ルールの詳細説明

## カスタマイズ例

### プロジェクト固有のルール追加

```javascript
// eslint.config.js
import antfu from '@antfu/eslint-config'

export default antfu({
  pnpm: true,
})
  .append({
    files: ['**/*.ts'],
    rules: {
      // TypeScript固有のルール
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/explicit-function-return-type': 'off',
    },
  })
  .append({
    files: ['**/*.vue'],
    rules: {
      // Vue固有のルール
      'vue/multi-word-component-names': 'off',
      'vue/require-default-prop': 'warn',
    },
  })
```

### 特定のディレクトリを無視

```javascript
export default antfu({
  pnpm: true,
  ignores: [
    '**/fixtures/**',
    '**/dist/**',
    '**/.nuxt/**',
    '**/node_modules/**',
  ],
})
```

### スタイリングルールの調整

```javascript
export default antfu({
  stylistic: {
    indent: 4,        // 4スペースインデント
    quotes: 'double', // ダブルクォート
    semi: true,       // セミコロン必須
  },
})
```

## トラブルシューティング

### ESLintエラーが多すぎる

1. **自動修正を実行**:
   ```bash
   pnpm lint --fix
   ```

2. **段階的に適用**:
   ```javascript
   export default antfu({
     lessOpinionated: true,  // 厳格さを緩和
   })
   ```

### Nuxt自動インポートが未定義エラー

```bash
# Nuxt型定義を再生成
pnpm -C packages/vite run dev:prepare
```

### ルールの詳細を確認

```bash
# 特定のルールを検索
npx @eslint/config-inspector

# または
eslint --print-config src/index.ts
```

### Pre-commit hookが失敗

```bash
# simple-git-hooksを再インストール
npx simple-git-hooks

# lint-stagedを手動実行
npx lint-staged
```

## ベストプラクティス

### 1. 保存時に自動修正

エディタ設定で`editor.codeActionsOnSave`を有効化

### 2. 型安全性を優先

```typescript
// ❌ any使用
const data: any = fetchData()

// ✅ 型を定義
interface UserData {
  name: string
  age: number
}
const data: UserData = fetchData()
```

### 3. 未使用コードを削除

ESLintが自動的に検出・削除:
- 未使用インポート
- 未使用変数
- デッドコード

### 4. 一貫したコードスタイル

ESLintに従う（手動フォーマット不要）:
- インデント
- クォート
- セミコロン
- 改行

## 参考リンク

- [@antfu/eslint-config Documentation](https://github.com/antfu/eslint-config)
- [ESLint Flat Config](https://eslint.org/docs/latest/use/configure/configuration-files)
- [Vue ESLint Plugin](https://eslint.vuejs.org/)
- [TypeScript ESLint](https://typescript-eslint.io/)
