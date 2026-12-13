# QRコード作成ツール

ブラウザ上で動作する、ロゴ入りQRコード作成ツールです。

## 配布形式

| 形式 | 使い方 | 特徴 |
| :--- | :--- | :--- |
| Web版 | https://pyon-tools.github.io/qr-maker/ | スマホ対応 |
| ローカル版 | `index.html` をダウンロードして開く | オフラインで動作\* |

\*ただし、短縮URL機能とURL確認機能は外部通信が発生します。

## 概要

| 項目 | 内容 |
| :--- | :--- |
| 機能 | URLの圧縮・短縮、ロゴの挿入、サイズ・色の変更ができます。 |
| 出力形式 | PNG（600dpi）、SVG |
| 動作環境 | PC版 Google Chrome / Microsoft Edge |
| データ保存 | 読み込んだファイルは外部サーバーに送信されず、お使いのブラウザに保存されます。 |
| ライセンス | ツールコードは利用・複製・改変・再配布自由です。 |

## 主要SNSロゴの入手先

各社の公式ページからロゴを入手し、本ツールの「＋ SVG／PNG」ボタンから読み込んでください。

なお、各社ロゴの著作権・商標権は各社に帰属し、本ツールのライセンスには含まれません。利用規約は各社サイトにてご確認のうえ、自己責任でご利用ください。

| サービス | 配布ページ | ファイル名 | zip内のフォルダ |
| :--- | :--- | :--- | :--- |
| X | [about.x.com](https://about.x.com/ja/who-we-are/brand-toolkit) | `logo-black.png` | 直下 |
| LINE | [line.me](https://line.me/ja/logo) | `LINE_Brand_icon.png` | － |
| Instagram（カラー） | [meta.com](https://www.meta.com/brand/resources/) | `Instagram_Glyph_Gradient.png` | `01 Static Glyph/01 Gradient Glyph` |
| Instagram（黒） | [meta.com](https://www.meta.com/brand/resources/) | `Instagram_Glyph_Black.svg` | `01 Static Glyph/03 Black Glyph` |
| Facebook | [meta.com](https://www.meta.com/brand/resources/) | `Facebook_Logo_Primary.png` | `Facebook Brand Asset Pack/Logo/Primary Logo` |
| YouTube（赤） | [brand.youtube](https://brand.youtube/) | `yt_icon_red_digital.png` | `YouTube_Icon/Digital/01 Red` |
| YouTube（黒） | [brand.youtube](https://brand.youtube/) | `yt_icon_almostblack_digital.png` | `YouTube_Icon/Digital/02 Almost Black` |

※2026年12月時点の情報です。配布ページの構成やファイル名は変更される場合があります。

## 短縮URLの注意事項

| 項目 | 内容 |
| :--- | :--- |
| 仕組み | 入力されたURLを外部サービス「is.gd」に送信して短縮します。利用前にリンク先が正しく開くか必ず確認してください。 |
| 公開範囲 | 生成された短縮URLはWeb上に公開されます。個人情報や限定公開ページのURLには使用しないでください。 |
| 編集 | 本ツールから短縮URLの変更や削除はできません。 |
| リスク | 外部サービス（is.gd） が停止・終了した場合、QRコードからアクセスできなくなります。 |

## 免責事項

- QRコードは株式会社デンソーウェーブの登録商標です。
- 記載されている各社の名称・ロゴは各社の商標または登録商標です。本ツールは各社とは一切関係ありません。
- 本ツールの利用によって生じた損害について、作者は一切の責任を負いません。印刷物やWebサイト等で公開する前に、必ず端末で読み取りテストを行ってください。
