# hook: 記事ルールだけなら Skills で十分ではないかという疑問

- id: hook-example-01
- topic: 記事作成ルールを単一の指示ファイル(Skills)で済ませられるかという疑問
- labels: [not_decision, concern]
- confidence: medium
- source: [../sources/conversation-example.md](../sources/conversation-example.md) (id: src-example-01)
- hook_note: 会話の冒頭で「ルールだけなら指示ファイル1枚で十分では」という疑問が
  出た。指示と判断材料を混ぜると事故が起きる、という応答があった。結論は出ていない
- ai_usage: リポジトリ構成や context の分け方を検討するとき、この疑問が過去に
  出ていたことの入口として使う。詳細は必ず source の原文を読む
- cautions: 「Skills で十分」という結論が出た会話ではない(not_decision)。
  この hook を根拠に構成を簡略化しない
