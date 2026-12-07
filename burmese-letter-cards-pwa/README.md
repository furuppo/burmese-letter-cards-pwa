# Burmese Letter Cards

ビルマ文字（子音33文字）のフラッシュカード PWA。

- 文字を選んでテスト開始
- 選択をお気に入りとして保存し、あとから呼び出して出題
- スマホにインストールするとオフラインでも動作

## ファイル構成

| ファイル | 役割 |
| --- | --- |
| `index.html` | アプリ本体（HTML / CSS / JavaScript） |
| `manifest.webmanifest` | PWA の名前・アイコン・表示方法 |
| `sw.js` | オフライン用 service worker |
| `icons/` | アプリアイコン |

## 更新するとき

`index.html` などを変更したら、`sw.js` の `CACHE_VERSION`（`v1` → `v2`）も上げてから push してください。
