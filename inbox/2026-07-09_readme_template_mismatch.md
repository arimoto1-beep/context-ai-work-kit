# 更新候補: README の works/_template/ 記載と実体の不整合

> **処理済み(2026-07-09 採用)**: 案Aを採用。works/_template/ の最小構成を作成した。
> 判断記録: `decisions/2026-07-09_template_structure_adoption.md`。物理削除は人間が行う。

- 種類: 陳腐化
- 対象: README.md(または works/_template/ の新規作成)
- きっかけ: context hook core 導入作業(2026-07-09)でディレクトリ構成を確認した際、
  README のディレクトリ構成に `works/_template/`(strong/・weak/)が記載されているが、
  リポジトリに実体が存在しないことを確認した

## 提案

- 案A: `works/_template/strong/` と `works/_template/weak/` を実際に作る
  (中身は最小の説明ファイルか .gitkeep)
- 案B: README から `_template` の記載を外し、新業務の始め方
  (works/note_article を参考に複製する等)を1行で書く

## 放置した場合

新しい業務を works/ に追加するとき、README を信じて `_template` を探して迷う。
README のディレクトリ構成の記載精度への信頼が下がる。
