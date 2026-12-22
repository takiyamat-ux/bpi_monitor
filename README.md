# BPIモニター（Web版・お試し）

BPIモニター本体（B704PPG）と Web Bluetooth で接続し、記録の取得・リアルタイム表示・設定送信を行う Web アプリです。

## 公開手順（GitHub Pages）
1. GitHub で新しいリポジトリを作る（例: `bpi-monitor`）。
2. この ZIP を展開した中身（`index.html` などのファイルとフォルダ）をリポジトリの直下にアップロードする。
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にして Save。
4. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開ける。

## 使えるブラウザ
- Android: Chrome
- iPhone: Bluefy など Web Bluetooth 対応ブラウザ（Safari は非対応）
- HTTPS で開く必要があります（GitHub Pages は HTTPS）。

## ホーム画面に追加
Android Chrome のメニュー「ホーム画面に追加」で、アイコン付きのアプリとして起動できます。

## ファイル構成
- `index.html` … アプリ本体（1 ファイル）
- `manifest.webmanifest` … アプリ名・アイコンの設定
- `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `favicon-32.png` … アイコン（index.html と同じ場所に置く）
- `.nojekyll` … GitHub Pages の加工を止めるための空ファイル
