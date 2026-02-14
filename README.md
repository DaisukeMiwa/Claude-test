# ポートフォリオサイト

シンプル・ミニマルなデザインのポートフォリオサイトです。

## 📁 ファイル構成

```
portfolio/
├── index.html          # メインHTMLファイル
├── style.css           # スタイルシート
├── script.js           # JavaScriptファイル
├── images/             # 画像フォルダ
│   ├── profile.jpg     # プロフィール写真
│   ├── work1.jpg       # 作品画像1
│   ├── work2.jpg       # 作品画像2
│   ├── work3.jpg       # 作品画像3
│   ├── work4.jpg       # 作品画像4
│   ├── work5.jpg       # 作品画像5
│   └── work6.jpg       # 作品画像6
└── README.md           # このファイル
```

## 🚀 GitHubへのアップロード方法

### 方法1: GitHubのWebインターフェース（推奨・簡単）

1. **GitHubにログイン**
   - https://github.com にアクセス

2. **新しいリポジトリを作成**
   - 右上の「+」→「New repository」
   - Repository name: `portfolio`（好きな名前でOK）
   - Public を選択
   - 「Create repository」をクリック

3. **ファイルをアップロード**
   - 「uploading an existing file」をクリック
   - すべてのファイル（index.html, style.css, script.js）をドラッグ&ドロップ
   - 「Commit changes」をクリック

4. **imagesフォルダを作成してアップロード**
   - 「Add file」→「Create new file」
   - ファイル名に `images/placeholder.txt` と入力（フォルダが作成されます）
   - 「Commit changes」をクリック
   - `images`フォルダを開いて、画像ファイルをアップロード

5. **GitHub Pagesで公開**
   - リポジトリの「Settings」→「Pages」
   - Source: 「Deploy from a branch」
   - Branch: 「main」を選択、フォルダは「/ (root)」
   - 「Save」をクリック
   - 数分後、`https://あなたのユーザー名.github.io/portfolio/` でアクセス可能

### 方法2: スマホのGitHubアプリ（iOS/Android）

1. GitHub公式アプリをインストール
2. ログイン後、新しいリポジトリを作成
3. ファイルをアップロード
4. 上記と同様にGitHub Pagesを設定

## ✏️ カスタマイズ方法

### 基本情報の変更（index.html）

```html
<!-- タイトルを変更 -->
<title>Portfolio - あなたの名前</title>

<!-- ヘッダーの名前を変更 -->
<h1 class="logo">あなたの名前</h1>

<!-- プロフィールのタイトルと説明文を変更 -->
<h2 class="profile-title">Designer / Artist</h2>
<p class="profile-description">
    ここにあなたの説明文を記入
</p>
```

### 作品情報の変更（index.html）

各作品の情報を編集：

```html
<h3 class="work-title">あなたの作品タイトル</h3>
<p class="work-category">カテゴリー名</p>
<p class="work-description">作品の説明文</p>
```

### 色の変更（style.css）

```css
:root {
    --color-bg: #fafaf8;      /* 背景色 */
    --color-text: #1a1a1a;    /* テキスト色 */
    --color-accent: #2a2a2a;  /* アクセント色 */
    --color-border: #e0e0dc;  /* ボーダー色 */
    --color-subtle: #6a6a68;  /* サブテキスト色 */
}
```

### 作品の追加・削除

**追加する場合：**
1. `index.html`の作品ギャラリーセクションに以下のコードをコピー&貼り付け
2. 画像パス、タイトル、説明文を編集

```html
<article class="work-item">
    <div class="work-image-wrapper">
        <img src="images/work7.jpg" alt="作品タイトル7" class="work-image">
    </div>
    <div class="work-info">
        <h3 class="work-title">Project Title 07</h3>
        <p class="work-category">カテゴリー</p>
        <p class="work-description">作品の説明文</p>
    </div>
</article>
```

**削除する場合：**
- 不要な`<article class="work-item">...</article>`ブロック全体を削除

## 📸 画像の準備

- プロフィール画像: 縦長（3:4）、600x800px推奨
- 作品画像: 縦長（4:5）、800x1000px推奨
- ファイルサイズ: 各500KB以下に圧縮推奨

画像がない場合でも、グレーの背景が表示されるので問題ありません。

## 💡 ヒント

- **スマホで編集**: GitHubアプリやブラウザから直接ファイルを編集可能
- **画像の圧縮**: TinyPNGなどのサービスで画像を軽量化すると読み込みが速くなります
- **レスポンシブ対応**: スマホ・タブレット・PCすべてに対応済み

## 📱 動作確認

ローカルで確認する場合は、単に`index.html`をブラウザで開くだけでOKです。

---

制作: Claude
デザイン: ミニマル・シンプル
フォント: Cormorant Garamond, Source Sans 3
