# 判断記録: workflow.md の参照のルールをファイル数非依存の表現へ修正

- 日付: 2026-07-13
- 決定者: 人間(依頼者。編集は AI 作業者が承認済み内容の反映として代行)
- 対象: `works/note_article/strong/workflow.md`(「参照のルール」の1行目)
- 対象候補: `inbox/2026-07-13_note-article-strong-file-count.md` — 採用

## 決定内容

「開始時に strong/ の4ファイルを読む」を、ファイル数に依存しない次の表現へ変更する。

「開始時に strong/README.md を読み、そこに記載された順序で strong/ のルールを読む」

- 経緯: 2026-07-13 の README 追加(`2026-07-13_readme_addition.md`)で strong/ の実ファイル数が
  5になり、mainマージ前の整合性レビューで数え上げ表現の陳腐化として検出された
  (分類C・重要度低)。人間がコミット前の処理を指示した
- 既存の読み順(criteria → prohibited → workflow → boundaries)と業務ルールの意味は変更しない。
  strong/README.md を入口とする現在の構造(`AGENTS.md` 読み順ステップ4)に整合させるだけの修正

## 備考

- strong の変更のため、人間の採用明示を経て AI 作業者が編集を代行した
  (`core/03_update_protocol.md` の「編集の代行」の条件による)
