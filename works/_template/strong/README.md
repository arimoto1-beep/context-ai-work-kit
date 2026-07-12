# strong/ — この業務の強いコンテキスト

このディレクトリには、この業務で AI が**原則として従う**強いコンテキストを置く。

例:

- 判断基準(criteria)
- 禁止事項(prohibited)
- 承認境界(boundaries — `core/02_boundaries.md` のカテゴリに対する具体値)
- 作業フロー(workflow)
- 合格条件

ここに置いた内容は AI が従う前提になる。雑多なメモ・調査記録・未決事項を
入れないこと(それらは `../weak/` に置く)。

AI はこのディレクトリを自律的に書き換えない。変更候補は `inbox/` に返す
(→ `core/03_update_protocol.md`)。
