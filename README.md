# あなたの成長物語

> 今日の一歩が、成長の証拠になる。

友達にプレゼントできる、汎用版の成長記録アプリです。

---

## GitHub Pagesで公開する手順

### 1. GitHubにリポジトリを作成

1. [github.com](https://github.com) にログイン
2. 右上「+」→「New repository」
3. 名前を入力（例：`growth-story`）
4. **Public** を選択
5. 「Create repository」

### 2. ファイルをアップロード

1. 「uploading an existing file」をクリック
2. 以下の4ファイルをドラッグ&ドロップ：
   - `index.html`
   - `style.css`
   - `script.js`
   - `README.md`
3. 「Commit changes」をクリック

### 3. GitHub Pages を有効化

1. リポジトリの「Settings」→「Pages」
2. Source: `Deploy from a branch`
3. Branch: `main` / `/ (root)`
4. 「Save」

### 4. URLを開く

```
https://あなたのユーザー名.github.io/growth-story/
```

---

## カスタマイズ

| 変えたい場所 | ファイル | 場所 |
|-------------|---------|------|
| アプリ名 | `index.html` | `app-title` クラス |
| 背景・色 | `style.css` | `:root { }` のCSS変数 |
| 肯定メッセージ | `script.js` | `AFFIRMATIONS` 配列 |
| 不安メモのメッセージ | `script.js` | `ANXIETY_MSGS` 配列 |

---

## データについて

- ブラウザの `localStorage` に保存されます
- 定期的に「エクスポート」でJSONを保存することを推奨
- 機種変更時は「インポート」で復元できます
