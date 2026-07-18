# hooks/ — 共通 context hook の置き場

`shared/weak/sources/` の source へ戻るための context hook のうち、**公開可能と
人間が確認したものだけ**をここに置きます。

- 個人的な実データ(公開確認前のもの)は `_local/shared/weak/hooks/` に置く
- 形式は `examples/shared_weak/templates/hook-template.md` に従う
- AI は `core/04_context_hooks.md` のルールに従って hook を扱う。
  hook を決定事項として扱わず、hook_note だけで判断を完結させない
- 同じ source に、異なる観点の複数の hook を付けてよい

現時点では実ファイルはまだ置いていません。
