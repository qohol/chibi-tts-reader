# chibi-tts 読み上げツール

日本語テキストをブラウザ内だけで音声に変換する単一ページのツールです。
テキストはサーバーに送信されません。合成はすべてブラウザ内のWebAssemblyで実行されます。

[chibi-tts-reader](https://qohol.github.io/chibi-tts-reader/)

## ファイル

- `index.html` — 通常版（約1.1MB）。初回の生成時にモデル約10MBをHugging Faceから取得し、ブラウザ内（IndexedDB）に保存します。2回目以降は取得なしで動きます。
- `offline.html` — 完全オフライン版（約13.9MB）。モデルも埋め込み済みで、ネットワーク接続なしで動きます。

## GitHub Pagesでの公開手順

1. GitHubに新しいリポジトリを作る（Pagesを無料で使う場合はpublicリポジトリ）
2. このフォルダの中身（`index.html`、`offline.html`、`.nojekyll` など）をリポジトリのルートに置いてpushする
3. リポジトリの Settings → Pages → Build and deployment で、Sourceを「Deploy from a branch」、Branchを `main` / `(root)` にして保存する
4. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で開けるようになります。オフライン版は末尾に `offline.html` を付けます

スマホでは、ブラウザで開いてホーム画面に追加するとアプリのように使えます。

## 機能

- 声のキャラクター変更（yamato / mio × ピッチ × 抑揚のプリセット＋スライダー）
- 速度調整（0.6〜1.8倍）
- 30分程度の長文を文ごとに生成しながら逐次再生
- 再生・一時停止・シーク、WAVダウンロード
- .txtファイルのドラッグ＆ドロップ、下書きの自動保存

## クレジットとライセンス

音声合成エンジンとモデルは simulacra-inc の chibi-tts / chibi-yomi / chibi-runtime
（Apache License 2.0）を使用しています。ライセンス全文は `THIRD_PARTY_LICENSE.txt` を参照してください。

- https://github.com/simulacra-inc/chibi-tts
- https://github.com/simulacra-inc/chibi-yomi
- https://github.com/simulacra-inc/chibi-runtime
