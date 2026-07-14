# 決定記録: strong が引用する core 原則名の正本表記への修正を承認

- 日付: 2026-07-12
- 決定者: 人間(依頼者)
- 対象: `works/development/strong/development_policy.md`(1項・2項)、`works/development/strong/testing_policy.md`(冒頭)
- 経緯: 統合コミット6の works/development 限定整合性レビュー(観点2: core との対応)で、strong が引用する core 原則名に旧英語版 core(experimental copy)由来の訳語が残っていることを AI 作業者が検出し、人間が修正を承認した

## 決定内容

次の表記修正を承認する(計3箇所)。

| 修正前 | 修正後 |
|---|---|
| context を使い、根拠を示す(原則1の引用名) | 文脈を参照し、参照元を明示する |
| 重要な判断を説明する(原則3の引用名) | 理由を出す |

- 原則番号とルールの意味は変更していない。旧英語版 core 由来の原則名を、現行 `core/01_principles.md` の正本表記へ合わせるだけの修正である
- 承認境界、適用範囲、完了条件への変更はない

## 反映先

- `works/development/strong/development_policy.md`(1項の適用元、2項の適用元)
- `works/development/strong/testing_policy.md`(冒頭の適用説明)

## 備考

- AI 作業者は承認済み内容の編集だけを代行した(`core/03_update_protocol.md` の「編集の代行」の条件による)
- 同じレビューで検出した境界カテゴリ名の不一致は、意味判断を含むため修正せず `inbox/2026-07-12_boundaries-category-naming.md` に更新候補として返した
