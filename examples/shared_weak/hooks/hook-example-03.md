# hook: 要約することと用途を早く固定することの関係

- id: hook-example-03
- topic: 要約は「何のために残すか」を確定する操作であり、用途の分類と出所の記録は別物、という論点
- labels: [not_decision, future_revisit]
- confidence: medium
- source: [../sources/conversation-example.md](../sources/conversation-example.md) (id: src-example-01)
- hook_note: 「note 記事のネタとして要約」した時点で他用途の細部が消える、
  という指摘と、来歴(いつ・どこで)の記録まで捨てる必要はない、という区別が
  語られた。将来の設計で再訪する前提の論点
- ai_usage: source や weak context の保存形式を設計するときの入口として使う。
  「要約しない」の意図を確認するときは source の原文へ戻る
- cautions: 設計原則として採用が決まった記述ではない。原文にない具体的な
  保存ルールをこの hook から補完しない
