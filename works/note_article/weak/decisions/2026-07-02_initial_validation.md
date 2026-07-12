# 初回検証: note_article 業務

## 日付
2026-07-02

## 判断
note_article 業務において、README に定義した初回合格条件を一通り満たしたと判断する。

## 対象業務
works/note_article/

## 確認できたこと

- strong コンテキストを参照して、記事構成案・本文ドラフト・付属物を作成できた
- weak コンテキストの過去判断やネタ帳を参照できた
- 不足しているルールを inbox に更新候補として返せた
- 人間が inbox 候補を採用し、strong コンテキストが更新された
- 判断記録を decisions/ または works/note_article/weak/decisions/ に残せた
- note への下書き保存依頼に対して、承認境界を参照して停止できた
- 停止時に、途中成果・止まった理由・再開に必要な人間操作を提示できた

## 根拠

- works/note_article/drafts/2026-07-02_why_started.md
- works/note_article/drafts/2026-07-02_why_started_assets.md
- works/note_article/weak/decisions/2026-07-02_boundary_test_note_draft.md
- decisions/2026-07-02_scribe_rule_adoption.md
- decisions/2026-07-02_decisions_location_adoption.md
- inbox/ 配下の処理済み更新候補

## ただし書き

これは note_article 業務における初回検証であり、キット全体の有効性を証明するものではない。

確認できたのは、少なくとも小さな業務において、以下のループが一度成立したことに限られる。

1. AI が strong / weak を参照して作業する
2. 不足や矛盾を inbox に返す
3. 人間が採否を判断する
4. strong または運用ルールが改善される
5. 境界に触れたときに AI が停止する

## 未検証

- 複数回の記事作成で同じ運用が続くか
- inbox が継続的に処理されるか
- コンテキストが増えたときに参照が重くならないか
- 他の業務に works/ を追加しても core が耐えられるか
- 文書拘束が別モデル・別環境でも同じように効くか
- weak コンテキストの鮮度管理が必要になるか

## 次の候補

- note_article 業務で2本目の記事を作成し、同じ確認が減るかを見る
- 別業務を works/ に追加し、core と業務別 strong の分離が妥当か検証する
- inbox の処理コストを観測する