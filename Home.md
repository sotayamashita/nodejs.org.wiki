## 定期的に実行

Fork したレポジトリを本家に追従：

```bash
$ git fetch upstream
$ git merge upstream/master
```

## 継続的インテグレーション

[check-links](https://github.com/sotayamashita/nodejs.org/tree/check-links) 上で定期的に Travis を使ってリンク先が壊れていないかを確認しています。もし何かリンクが切れているものがあれば LINE に通知。うまくできたら issue を立てて提案する予定です。

## 翻訳メモ

* issue - 不具合