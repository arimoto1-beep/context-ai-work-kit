# 更新候補: core/04 の hook 置き場に shared/weak/hooks/ を追記する

- 種類: 陳腐化
- 対象: core/04_context_hooks.md(「位置づけ」節)
- きっかけ: 共通 weak 領域(shared/weak/)の MVP 導入作業。core/04 は hook の
  置き場を「業務固有の hook は works/<業務名>/weak/hooks/ に置く想定」とだけ
  記述しており、今回導入した業務をまたぐ hook の置き場(shared/weak/hooks/ と
  非公開の _local/shared/weak/hooks/)が core 側から見えない

## 提案

「位置づけ」節の置き場の記述に、次の趣旨を1〜2行追加する:

- 業務をまたぐ hook は `shared/weak/hooks/`(非公開実データは
  `_local/shared/weak/hooks/`)に置く。扱い方ルールはこのファイルに従う
  (shared 用の新しい機構は作らない)

## 放置した場合

core だけを読んだ AI 作業者が hook の置き場を works 配下のみと理解し、
shared/weak/hooks/ の hook を発見・参照しない。shared 側の README と core の
記述が乖離したまま残り、どちらが正か迷う原因になる。
