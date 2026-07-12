# 判断記録: works/_template の最小構成の作成(案A採用)

- 日付: 2026-07-09
- 決定者: 人間(編集はAIが指示内容の通りに代行)

## 決定内容

`inbox/2026-07-09_readme_template_mismatch.md` の案A(works/_template/ を実際に作る)を
採用する。README のディレクトリ構成の記載と実体の不整合を解消するため。

- context hook core 導入(→ 2026-07-09_context_hook_core_adoption.md)に合わせ、
  `weak/hooks/` も最小テンプレートに含める
- .gitkeep ではなく、各ディレクトリの意味を説明する最小 README を置く
- 今回はテンプレートの最小 README のみ作成し、業務別の実ファイルや
  サンプル hook は作らない

## 反映先

| ファイル | 変更 |
|---|---|
| works/_template/strong/README.md(新規) | 強いコンテキストの置き場の説明。雑多なメモ・未決事項を入れないことを明記 |
| works/_template/weak/README.md(新規) | 弱いコンテキストの置き場の説明。強い根拠として扱わないことを明記 |
| works/_template/weak/hooks/README.md(新規) | 業務固有の context hook の置き場。core/04_context_hooks.md に従うことを明記 |
| README.md | ディレクトリ構成の _template/weak/ 配下に hooks/ を1行追記 |
| inbox/2026-07-09_readme_template_mismatch.md | 処理済みステータスを追記(物理削除は人間が行う) |
