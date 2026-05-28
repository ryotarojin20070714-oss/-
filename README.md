#  Cafe Stories 模写講座

> このリポジトリは **Template Repository** です。
>
> 右上の「**Use this template**」から自分専用のリポジトリを作成してください。
> このリポジトリへ直接 push はしません。

---

##  模写対象

**DISCOVER YOUR FAVORITES** ページ（Starbucks 風ダミーサイト）

参考デザイン（Figma）：閲覧・観察専用として使用してください。

---

##  リポジトリ構成

```
project-root/
├── images/                   ← 素材画像（全 PNG）
│   ├── logo-main.png         … メインロゴ（丸形）
│   ├── logo-stories.png      … CAFE STORIES テキストロゴ
│   ├── icon-reward.png       … ★ / S リワードアイコン
│   ├── title-favorites.png   … ページタイトル画像
│   ├── cup-green.png         … 抹茶ドリンクイラスト
│   ├── cup-pink.png          … ストロベリードリンクイラスト
│   ├── cup-yuzu.png          … ゆずドリンクイラスト
│   ├── btn-my-picks.png      … My Picks ボタン画像
│   ├── favorite-order.png    … スマホ画面モックアップ
│   ├── icon-search.png       … 検索アイコン
│   ├── icon-pin.png          … ピン（店舗）アイコン
│   ├── icon-user.png         … ユーザーアイコン
│   ├── icon-cart.png         … カートアイコン
│   ├── icon-customize.png    … カスタマイズアイコン
│   ├── icon-order.png        … オーダーアイコン
│   ├── icon-line.png         … LINE アイコン
│   ├── icon-instagram.png    … Instagram アイコン
│   ├── icon-x.png            … X (Twitter) アイコン
│   └── icon-facebook.png     … Facebook アイコン
│
├── answer/
│   └── index.html            ← 完成形（最初は見ない！）
│
├── hints/
│   ├── level1-observation.md … 観察ヒント
│   ├── level2-layout.md      … レイアウトヒント
│   └── level3-css.md         … CSS ヒント
│
└── README.md
```

---

##  取り組み方

### Step 1：観察する（最低 5 分）

まず参考デザインをじっくり観察してください！

- 何個のセクションがあるか？
- ヘッダーの構造は？
- カードはいくつ並んでいるか？
- 色・フォント・余白の感覚を掴む


### Step 3：自分の `index.html` を作る

リポジトリのルートに `index.html` を新規作成してください（`answer/index.html` ではなく）。

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <title>DISCOVER YOUR FAVORITES</title>
</head>
<body>
  <!-- ここから模写を開始！ -->
</body>
</html>
```

### Step 4：ヒントを活用する

| タイミング | 見るヒント |
|----------|-----------|
| 「何がある？」が分からない | `hints/level1-observation.md` |
| レイアウトで詰まった | `hints/level2-layout.md` |
| CSS の書き方が分からない | `hints/level3-css.md` |

### Step 5：完成したら答え合わせ

`answer/index.html` をブラウザで開いて自分のコードと比べてみましょう。

---

##  カラーパレット

| 名前 | カラーコード | 用途 |
|------|-------------|------|
| グリーン（メイン） | `#00704A` | ナビ下線・ホバー・ロゴ |
| グリーン（ダーク） | `#1a3a28` | ボタン |
| ベージュ | `#f0ede8` | My FAVORITES ボタン背景 |
| ライトグレー | `#f7f5f2` | パンくず背景 |
| ボーダー | `#e8e8e8` | 区切り線 |
| テキスト（本文） | `#1a1a1a` | 見出し・本文 |
| テキスト（サブ） | `#555` / `#888` | 補足テキスト |

---

##  素材について

この教材の画像は、学習目的で作成したダミー素材です。


---

## ルール

- 最初に完成コードを見ない
- まずは観察する
- 10 分悩んでからヒントを見る
- AI へ完成コードを丸投げしない（部分的な質問は OK）
