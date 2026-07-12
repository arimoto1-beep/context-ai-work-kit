# 更新候補: workflow.md の「strong/ の4ファイル」がファイル数の変化で陳腐化

- **処理済み: 採用(2026-07-13)。人間が mainマージ前対応の追加指示で採用を明示。workflow.md の参照のルールをファイル数に依存しない表現へ修正。判断記録: `works/note_article/weak/decisions/2026-07-13_workflow_reading_reference.md`。削除は人間が行う**
- 種類: 陳腐化
- 対象: works/note_article/strong/workflow.md(「参照のルール」の1行目)
- きっかけ: feature/integrate-development-work ブランチの mainマージ前整合性レビュー。
  2026-07-13 に `works/note_article/strong/README.md` を追加した結果、strong/ の実ファイル数は
  5になり、「開始時に strong/ の4ファイルを読む」という数え上げ表現が実態とずれた

## 提案

ファイル数に依存しない表現へ変更する。

- 変更前: 「開始時に strong/ の4ファイルを読む」
- 変更後: 「開始時に strong/README.md を読み、そこに記載された順序で strong/ のルールを読む」

既存の読み順・業務ルールの意味は変更しない。strong/README.md を入口とする現在の構造
(AGENTS.md 読み順ステップ4)に整合させるだけの修正である。

## 放置した場合

strong/ にファイルを追加・削除するたびに数え上げがずれ、整合性レビューで同種の指摘が
再発する。note_article で作業する AI 作業者が「4ファイル」と実体5ファイルの不一致を
自前で解釈することになる。
