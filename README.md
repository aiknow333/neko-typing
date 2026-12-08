# kawaiityping（カワイイタイピング）

### ▶ [ここから遊べます / Play now](https://aiknow333.github.io/neko-typing/)

https://aiknow333.github.io/neko-typing/

かわいいきせかえキーボードと打鍵音で遊ぶ、タイピング練習アプリです。
スマホではフリック入力、PCではローマ字入力で遊べます。

A cute typing practice app with 23 keyboard skins and keystroke sounds.
Flick input on phones, romaji / QWERTY on PC. UI in Japanese, English, Korean and Chinese.

## あそびかた / How to play

ブラウザで開くだけ。インストールも登録もいりません。

- **今日のチャレンジ**：毎日みんな同じお題。1日1回目が本番の記録。結果はXでシェアできます
- **たんご / ぶんしょう**：制限時間内にどれだけ打てるか
- **ちょうぶん**：短いお話を1話打ち切るタイムアタック
- **じゆう**：お題なしで好きなだけ打てるメモ帳
- **れんしゅう**：次に押すキーが光る、キー位置を覚えるためのドリル

ほかにも、きせかえ23種類、打鍵音7種類（カタカタ・コトコト・タイプライター・ポコポコ・ピアノ・ハンドベル・なし）、
称号、じぶんランキング、4言語の表示切り替えがあります。

### アプリみたいに使う（ホーム画面に追加）

- **iPhone**：Safariで開く → 共有ボタン → 「ホーム画面に追加」
- **Android**：Chromeで開く → メニュー → 「ホーム画面に追加」 / 「アプリをインストール」

一度開けば、オフラインでも遊べます。

## リクエスト・不具合の報告 / Requests & bug reports

人気が出たら、**タイピングでモンスターを倒すゲーム**を作る予定です。
「こんなスキン・音・お題がほしい」などのリクエストは、アプリの「お知らせ・リクエスト」から、
または [Issues](../../issues/new/choose) から送ってください（GitHubアカウントが必要です）。

## プライバシー / Privacy

サーバーはありません。打った文字や記録は、あなたの端末の中（ブラウザの保存領域）にだけ保存されます。
詳しくは [PRIVACY.md](PRIVACY.md) を見てください。

## AIについて / About AI

このアプリのコード・デザイン・音・文章は、[Claude](https://claude.ai)（Anthropic社のAI）と一緒に作りました。
何を作るか・どんな見た目や音にするかを人が決めて、AIがコードを書いています。

This app was built together with Claude, an AI by Anthropic.

## ファイル構成 / Files

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（HTML・CSS・JavaScriptを1ファイルにまとめたもの） |
| `manifest.webmanifest` | ホーム画面に追加したときの名前・アイコン |
| `sw.js` | オフラインで遊ぶための仕組み |
| `icons/` | アイコン画像 |
| `.github/ISSUE_TEMPLATE/` | リクエスト・不具合報告のフォーム |

### 更新するときの注意

`index.html` の中の `<script>` を書き換えたら、`Content-Security-Policy` の `sha256-...` も作り直す必要があります
（作り直さないとスクリプトが動かなくなります）。あわせて `sw.js` の `VERSION` を上げてください。

## ライセンス / License

[MIT](LICENSE)
フォントは Google Fonts（SIL Open Font License）を使っています。
