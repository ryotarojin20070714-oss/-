# Level 2 ヒント：レイアウト編

HTML の構造と、各セクションの配置方針を確認しましょう。

---

## HTML の骨格

```html
<header>  ← メインヘッダー
<div>     ← パンくずナビ
<div>     ← サブヘッダー（sticky）
<main>
  <div class="max-w-[680px] mx-auto px-6">  ← 幅 680px 中央揃え
    <!-- タイトル -->
    <!-- 3カード -->
    <!-- 楽しみ方はこちら -->
    <!-- My FAVORITESボタン -->
    <!-- カスタマイズカード -->
    <!-- How toリンク -->
  </div>
</main>
<footer>
```

---

## 幅の制御

```html
<!-- ヘッダー・フッターは広めのコンテナ -->
<div class="max-w-[960px] mx-auto px-6">

<!-- メインコンテンツは狭いコンテナ -->
<div class="max-w-[680px] mx-auto px-6">
```

---

## ヘッダー

```html
<header class="sticky top-0 z-50 bg-white border-b border-[#e8e8e8]">
  <div class="flex items-center justify-between h-[68px]">
```

- 左グループ（ロゴ＋ナビ）：`flex items-center gap-8`
- 右グループ（アイコン群）：`flex items-center gap-1`
- ロゴとアイコン群の間の縦区切り線：`w-px h-8 bg-[#e0e0e0] mx-2.5 shrink-0`

---

## サブヘッダー（sticky）

```html
<!-- top の値はヘッダーの高さと合わせる -->
<div class="sticky top-[68px] z-40 bg-white border-b border-[#e8e8e8]">
  <div class="flex items-center justify-between h-11">
```

---

## 3 カードエリア

```html
<!-- 上下にボーダーを引く -->
<div class="flex border-t border-b border-[#ddd]">

  <!-- 各カード：flex-1 で 3 等分 -->
  <a href="#" class="flex-1 flex flex-col items-center px-4 pt-9 pb-7
                     border-r border-[#ddd] hover:opacity-70 transition-opacity">

    <!-- 画像ゾーン：高さ固定・底揃え -->
    <div class="h-[170px] flex items-end justify-center mb-[18px]">
      <img class="max-h-[170px] w-auto object-contain" />
    </div>

    <!-- ラベル：中央揃え -->
    <div class="text-center">
      <!-- カテゴリ名（矢印つき） -->
      <div class="flex items-center justify-center gap-0.5">
```

- `items-end` がポイント：画像の高さがバラバラでも底揃えになる
- 最後のカードだけ `border-r` を外す（`:last-child` はTailwindで `last:border-r-0` でも可）

---

## My FAVORITES ボタン（画像）

```html
<a href="#" class="block mb-3.5">
  <img src="../images/btn-my-picks.png" class="w-2/5 h-auto block mx-auto" />
</a>
```

- `block mx-auto` で `<img>` 自身を中央揃え
- `w-2/5` で親の 40% 幅

---

## カスタマイズカード

```html
<div class="flex items-center gap-[18px]
            border border-[#ddd] rounded-[3px] px-[22px] py-[18px] mb-9">

  <!-- アイコン2つ横並び -->
  <div class="flex gap-1.5 shrink-0">
    <img class="h-11 w-auto object-contain" />
    <img class="h-11 w-auto object-contain" />
  </div>

  <!-- テキスト -->
  <p class="text-[12px] text-[#444] leading-[2]">
```

- `shrink-0` でアイコンが縮まないようにする

---

## How to リンク

```html
<div class="flex border-t border-b border-[#e8e8e8]">

  <!-- 2 等分・左だけボーダー -->
  <a class="flex-1 flex items-center justify-center gap-1 py-[18px] px-3
            border-r border-[#e8e8e8]">
    How to オーダー
  </a>
  <a class="flex-1 flex items-center justify-center gap-1 py-[18px] px-3">
    How to カスタマイズ
  </a>
</div>
```

- 2枚目のリンクには `border-r` をつけない（中央の縦線を1本だけにするため）

---

## フッターリンク（3カラム）

```html
<div class="grid grid-cols-3 gap-7 pb-12">
```

---

## フッター下部

```html
<!-- 左右に分割 -->
<div class="flex items-center justify-between flex-wrap gap-3.5">

  <!-- 法的リンク：パイプ区切り -->
  <div class="flex items-center flex-wrap">
    <a class="px-3 border-r border-[#ccc]">よくあるご質問…</a>
    <a class="px-3 border-r border-[#ccc]">使用条件</a>
    <a class="px-3">サイトマップ</a>  <!-- 最後はborder-rなし -->
  </div>

  <!-- SNS アイコン横並び -->
  <div class="flex items-center gap-2.5">
```

---

> 📝 1セクションずつ組んで、`border border-red-400` を一時的につけて確認しながら進めましょう。