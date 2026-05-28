# Level 3 ヒント：Tailwind CSS 詳細編

具体的なクラスを確認しましょう。  
答えを丸写しせず、「なぜこのクラスか？」を考えながら使ってください。

---

## ベース設定

```html
<!-- CDN で Tailwind を読み込む -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Google Fonts は <link> で別途読み込む -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:...&display=swap" rel="stylesheet" />

<!-- フォント指定だけ <style> に残す -->
<style>
  body { font-family: 'Noto Sans JP', sans-serif; }
</style>

<!-- body に Tailwind クラスでベーススタイル -->
<body class="bg-white text-[#1a1a1a] leading-relaxed">
```

---

## ヘッダー

```html
<!-- sticky + 高さ固定 -->
<header class="sticky top-0 z-50 bg-white border-b border-[#e8e8e8]">

<!-- ナビの active 下線 -->
<a class="border-b-2 border-[#00704A] pb-0.5">サービス</a>

<!-- アイコンボタン -->
<button class="flex items-center justify-center w-[38px] h-[38px]
               rounded hover:bg-[#f5f5f5] transition-colors
               border-none bg-transparent cursor-pointer">

<!-- 縦区切り線 -->
<div class="w-px h-8 bg-[#e0e0e0] mx-2.5 shrink-0"></div>
```

---

## パンくず

```html
<div class="bg-[#f7f5f2] border-b border-[#ece9e4] py-2">
  <div class="flex items-center gap-1.5 text-[11px] text-[#888]">
```

---

## サブヘッダー

```html
<!-- top はヘッダーの高さ（68px）に合わせる -->
<div class="sticky top-[68px] z-40 bg-white border-b border-[#e8e8e8]">

<!-- My FAVORITES ボタン（枠線のみ・丸角） -->
<a class="border border-[#1a1a1a] text-[10px] font-medium tracking-[0.06em]
          px-4 py-1.5 rounded-full
          hover:bg-[#1a1a1a] hover:text-white transition-colors">
```

---

## カード画像ゾーン

```html
<!-- 高さ固定・底揃え -->
<div class="h-[170px] flex items-end justify-center mb-[18px]">

<!-- 画像に控えめなドロップシャドウ -->
<img class="max-h-[170px] w-auto object-contain
            drop-shadow-[0_2px_8px_rgba(0,0,0,0.08)]" />
```

---

## My FAVORITES ボタン（画像）

```html
<a href="#" class="block mb-3.5">
  <!-- block + mx-auto で中央揃え、w-2/5 で幅40% -->
  <img src="../images/btn-my-picks.png"
       class="w-2/5 h-auto block mx-auto" />
</a>
```

---

## カスタマイズカード

```html
<div class="flex items-center gap-[18px]
            border border-[#ddd] rounded-[3px]
            px-[22px] py-[18px] mb-9">
  <div class="flex gap-1.5 shrink-0">
    <!-- アイコンが縮まないよう shrink-0 -->
```

---

## フォントサイズまとめ

| 要素 | Tailwind クラス |
|------|----------------|
| ヘッダーナビ | `text-[13px]` |
| パンくず | `text-[11px]` |
| サブヘッダータイトル | `text-[11px] font-bold tracking-[0.08em]` |
| サブヘッダーボタン | `text-[10px]` |
| ページサブタイトル | `text-[13px]` |
| カードカテゴリ名 | `text-[13px] font-bold tracking-[0.02em]` |
| カード「でさがす」 | `text-[11px]` |
| カスタマイズカード本文 | `text-[12px] leading-[2]` |
| How to リンク | `text-[12px]` |
| フッターカラムタイトル | `text-[13px] font-bold tracking-[0.06em]` |
| フッターリンク | `text-[12px] text-[#555] leading-[1.7]` |
| フッター法的リンク | `text-[11px] text-[#888]` |
| コピーライト | `text-[10px] text-[#aaa]` |

---

## よく使うパターン集

```html
<!-- カスタムカラーは [] で囲む -->
text-[#00704A]   bg-[#f0ede8]   border-[#ddd]

<!-- 任意のpx値も [] で囲む -->
text-[13px]   h-[68px]   px-[22px]   top-[68px]

<!-- hover と transition はセットで -->
hover:text-[#00704A] transition-colors
hover:opacity-70 transition-opacity
hover:bg-[#1a1a1a] hover:text-white transition-colors

<!-- 幅の指定いろいろ -->
w-full      ← 100%
w-1/2       ← 50%
w-2/5       ← 40%
w-[38px]    ← 固定px

<!-- 中央揃えのパターン -->
mx-auto              ← ブロック要素を左右中央に
block mx-auto        ← imgなどinline要素を中央に
text-center          ← テキスト・inline要素を中央に
flex justify-center  ← flex内で中央に
```

---

>  数値を覚えるより「なぜこの値を選ぶか」の感覚を掴むことが大事です！
> 少しズレていても OK — 答えと見比べながら調整しましょう。