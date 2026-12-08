# セキュリティ / Security

セキュリティ上の問題を見つけたら、公開のIssueではなく、
このリポジトリの「Security」タブ →「Report a vulnerability」から非公開で知らせてください。

If you find a security issue, please report it privately via the "Security" tab → "Report a vulnerability".

## このアプリの対策

- Content-Security-Policy で、決められたスクリプト（ハッシュで指定）以外の実行と、外部への通信を禁止
- 入力された文字は常にテキストとして表示（HTMLとして解釈しない）
- 端末に保存したデータは、読み込むときに形式と範囲をチェック
- お題・辞書などのデータは起動後に変更できないよう固定
- リファラーを送らない設定
