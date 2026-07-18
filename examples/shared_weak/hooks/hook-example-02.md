# hook: 会話原文を特定の業務フォルダへ置くことへの違和感

- id: hook-example-02
- topic: 会話ログを works/note_article/weak/ に置くと保存場所が用途の宣言になる、という違和感
- labels: [concern, pending]
- confidence: medium
- source: [../sources/conversation-example.md](../sources/conversation-example.md) (id: src-example-01)
- hook_note: 同じ会話が note・開発・X など複数の用途になりうるのに、note_article の
  下へ置くと「note 記事の材料」と確定してしまう、という懸念が語られた。
  会話は「結論を出さず違和感を覚えておく」で終わっている
- ai_usage: 会話原文の置き場や weak context の設計を検討するときの入口として使う。
  懸念の文脈・ニュアンスは source の原文で確認する
- cautions: 懸念(concern)であり、決まった方針ではない。この hook だけを根拠に
  既存の置き場を変更しない
