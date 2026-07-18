# hook: <一行の題名。この hook が拾う観点>

- id: <一意なID。例: hook-20260718-01>
- topic: <この hook が扱う話題。確定分類ではなく検索の手掛かり>
- labels: [<性質。例: decision, not_decision, pending, concern, out_of_scope, future_revisit, risk>]
- confidence: <high / medium / low>
- source: <source ファイルへの相対パス> (id: <source の id>)
- hook_note: <原文へ戻るための最小注釈。長い要約にしない>
- ai_usage: <AI がこの hook をどう使うべきか。原文確認を促す書き方にする>
- cautions: <誤用しやすい点。例: 「懸念であり方針ではない」>

<!--
- hook は source の代替ではない。hook_note だけで判断を完結させない
- 同じ source に、観点ごとに別の hook を複数作ってよい
- 扱い方のルールは core/04_context_hooks.md に従う
-->
