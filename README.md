# となりのデカくて不器用なヤツ

ニュースやSNSの断片的な情報でヒグマに極端な印象を持つ若者が、生態と問題の原因を正しく学べるWebサイトです。北海道情報大学Webデザインコンテスト2026 フリー部門優秀賞。

- デモURL: https://seigo2058.github.io/webcon/

<p align="center">
  <img src="docs/screenshots/higuma-home.jpg" alt="ホーム" width="410">
  <img src="docs/screenshots/higuma-ecology.jpg" alt="ヒグマの生態" width="410">
</p>

## 概要・背景

- ターゲット: 北海道の若者
- 解決する課題: ヒグマの正しい生態や、問題個体が発生する根本的な原因が伝わっていない
- 主な機能:
  - ヒグマの生態をBento UIでインタラクティブに解説
  - 問題の原因をビジュアルとアコーディオンパネルで解説
  - 私たちにできる対策の解説
  - 日本語・英語の切り替え
- 開発体制: デザイナー×1、エンジニア×1（2026年1月〜5月の5ヶ月）
- 私の担当: 企画・調査・原稿・技術選定・コーディング

## 技術スタック・選定理由

- フロントエンド: HTML、Sass（Dart Sass 1.94以上）、JavaScript
- アニメーション: GSAP (v3.12)、p5.js (v1.9) — ストレスなく読めるアニメーションと視覚的な面白さのため
- その他: jQuery (v3.7) — アコーディオン
- バックエンド / DB: なし（静的サイト）
- インフラ: GitHub Pages

## 構成図

```mermaid
flowchart LR
  SCSS["Sass (SCSS)"] -->|CSSに変換| WEB["HTML / CSS / JavaScript<br>（GitHub Pages）"]
  CDN["CDN<br>GSAP・p5.js・jQuery"] --> WEB
```

## 工夫した点・苦労した点

- 既存の記事や動画は専門的で、関心がある人しか見ない → イラストやインタラクティブ要素を多く使い、心理的なハードルを下げた
- 専門知識が不足していた → 書籍や自治体の資料、論文を読み込み、生態と北海道の現状を体系的に理解できる原稿を構成
- p5.jsのアニメーションの発火位置やスクロール量の調整が難しい → スムーズに動作するよう調整を重ねた
- 成果: コンテストで優秀賞を受賞

## ローカル起動手順

必要なもの: Node.js 20 以上、Python 3

```bash
git clone https://github.com/Seigo2058/webcon.git
cd webcon
npm install
npm run dev     # SCSSの変更を監視してCSSに変換
npm run serve   # 別のターミナルで実行: http://localhost:8000
```

## 今後の展望

- レスポンシブ・スマホ版への対応を完了する
- さらに詳しく解説する子ページを開発する
