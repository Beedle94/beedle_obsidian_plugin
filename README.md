# Obsidian Plugin Collection

このリポジトリは複数の Obsidian プラグインをまとめたワークスペースです。各サブフォルダは個別のプラグインで、通常は `main.js`（もしくは TypeScript ソース）と `manifest.json` を含みます。

## 収録プラグイン

- `delete-line/`
  - パッケージ名: `delete-line-plugin`
  - バージョン: `1.0.1`
  - 説明: サンプルの Obsidian プラグイン
  - 主要ファイル: `main.js`, `manifest.json`

- `Japanese-text-delete-plugin/`
  - パッケージ名: `obsidian-japanese-text-delete-plugin`
  - バージョン: `1.0.0`
  - 説明: Option+Delete で日本語の語単位の削除を行うプラグイン
  - 主要ファイル: `main.js`, `manifest.json`

## ディレクトリ構成

```
.
├─ delete-line/
│  ├─ main.js
│  ├─ manifest.json
│  └─ package.json
└─ Japanese-text-delete-plugin/
   ├─ main.js
   ├─ manifest.json
   └─ package.json
```

（注）実際のファイルは各フォルダ内を参照してください。

## 共通の開発手順

各プラグインには `package.json` があり、同様のスクリプトが定義されています。ルートではなく各プラグインのディレクトリ内でコマンドを実行してください。

1. 依存関係のインストール

```bash
cd <plugin-directory>
npm install
```

2. 開発ビルド（ファイル監視やビルドを行うスクリプトがあれば実行）

両プラグインとも `dev` スクリプトが定義されています。開発用ビルドを実行するには:

```bash
cd delete-line
npm run dev

# または
cd ../Japanese-text-delete-plugin
npm run dev
```

3. 本番ビルド

両プラグインとも `build` スクリプトが定義されています。TypeScript の型チェックとビルドを行います:

```bash
cd <plugin-directory>
npm run build
```

4. バージョン更新スクリプト

どちらのプラグインにも `version` スクリプトがあります。`npm version` 実行時にフックされることを想定しており、`manifest.json` や `versions.json` を更新します。使い方の一例:

```bash
cd <plugin-directory>
npm run version
```

## 依存関係の注意点

- `obsidian` は `devDependencies` に含まれており、Obsidian の型定義やビルド時に使用されます。
- `Japanese-text-delete-plugin` は日本語分かち書きライブラリ `tiny-segmenter` を依存関係として持ちます。

## Obsidian でのインストール方法（手動）

1. 各プラグインをビルドして `main.js` と `manifest.json` を生成する。
2. Obsidian の設定 > Community plugins > Open plugins folder を開く。
3. ビルド済みプラグインフォルダ（`delete-line` や `Japanese-text-delete-plugin`）をそのフォルダにコピーする。
4. Obsidian に戻り、プラグインを有効化する。

## ライセンス

各プラグインの `package.json` ではライセンスが `MIT` として設定されています。

---

必要であれば、各プラグインに個別の README を追加したり、TypeScript ソースや esbuild の設定ファイルの説明、CI（GitHub Actions）用のワークフローを追加できます。どの追加を希望するか教えてください。
