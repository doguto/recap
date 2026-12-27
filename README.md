# year-recap

1年の活動を集めて、振り返りスライドにする Claude のスキルです。

A Claude skill that turns a year of activity into a story-style recap deck.

## Install

```bash
claude plugin marketplace add doguto/year-recap
claude plugin install year-recap@kuto-plugins
```

## Use

```
/year-recap:year-recap
```

「今年のまとめ作って」「make my year in review」でも動きます。四半期や1か月分も作れます。

## Data

最初にアカウントと使ってよいソースを聞き、選ばれたものだけを読みます。

| Source | Needs |
| --- | --- |
| GitHub の contribution | ブラウザ |
| Git の履歴 | git。非公開リポジトリは許可したものだけ |
| X | ブラウザでのサインイン |
| Google Drive / Calendar / Gmail, Notion | 各コネクタ |
| ブログ、コンテストサイト | 公開ページ |

このプラグインはスキル(指示文)だけで、サーバーや外部への送信処理は含みません。読んだ内容は Claude との会話で処理されます。

就活、私的な予定、個人名、報酬の話は載せないよう指示しています。共有する前に、スライドと発表者ノートを確認してください。

## License

[MIT](LICENSE)
