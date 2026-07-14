# 判断記録: note_article への README 2件の追加

- 日付: 2026-07-13
- 決定者: 人間(依頼者。編集は AI 作業者が承認済み内容の反映として代行)
- 対象: `works/note_article/README.md`(新規)、`works/note_article/strong/README.md`(新規)

## 決定内容

`works/note_article/` に `README.md` と `strong/README.md` を追加する
(`inbox/2026-07-12_agents-readme-path-gap.md` の案Aを採用)。

- 目的: `AGENTS.md` の読み順ステップ3「各 works/<業務名>/README.md を読む」・
  ステップ4「各 works/<業務名>/strong/README.md を読み、指示された順序で strong/ 一式を読む」を
  note_article でも成立させるため。統合前は両ファイルが存在せず、手順どおりに到達できなかった
- `strong/README.md` の読む順序: 1 `criteria.md` → 2 `prohibited.md` → 3 `workflow.md` → 4 `boundaries.md`

## 変更していないもの

- note_article の既存のディレクトリ構成(`drafts/` がトップにある構成、`weak/hooks/` がない構成)は
  変更していない。README は実態を記述するのみ
- `criteria.md`・`prohibited.md`・`workflow.md`・`boundaries.md` の業務ルール本文は変更していない

## 備考

- note_article は統合作業(2026-07-12)の「note_article は変更しない」方針の範囲外だったため、
  統合とは別の、人間承認を経た mainマージ前対応として実施した
- `strong/` への新規ファイル追加は「強いコンテキストの変更」境界に該当するため、人間の承認を得て
  AI 作業者が編集を代行した(`core/03_update_protocol.md` の「編集の代行」の条件による)
- キット全体側の対応は `decisions/2026-07-13_onboarding-entry-fixes.md` を参照
