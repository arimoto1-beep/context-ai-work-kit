# 決定記録: 初見利用者向け監査に基づく入口整備(mainマージ前対応)

- 日付: 2026-07-13
- 決定者: 人間(依頼者。編集は AI 作業者が承認済み内容の反映として代行)
- 対象: `works/_template/README.md`(新規)、ルート `README.md`(ディレクトリ構成)
- 経緯: `feature/integrate-development-work` ブランチの統合作業完了後、mainマージ前の確認として
  初見利用者向けスターターキットの観点で監査を実施した。判定は「統合作業としては条件付きGO、
  初見利用者向けスターターキットとしてはオンボーディング不足のため未達」。人間が必須対応を
  確定し、本記録の範囲をキット全体の判断として記録する

## 決定内容

初見利用者向けの入口不足を補うため、次の2点を実施する。

1. **`works/_template/README.md` を新規追加する**。テンプレートの使い方(コピーして業務を
   始める手順)、`AGENTS.md` 読み順ステップ3・4が業務ごとの README を前提とすること、
   hooks/ は新規業務開始時には空でよいこと、成果物の置き場は業務ごとに README または
   workflow で定義する方針を記載する
2. **ルート `README.md` のディレクトリ構成に `note_article/` の行を追加する**。実在する業務の
   うち development だけが記載されていた不一致の解消
   (`inbox/2026-07-12_readme-works-listing.md` の案Aを採用)

## あわせて確定した方針

- QUICKSTART.md と初回依頼文は必要と判断するが、今回は作成しない。統合構造の修正反映後に
  内容を改めて検討する
- 入口ファイル(README.md・AGENTS.md・CLAUDE.md)の変更は人間の承認を経る
  (`decisions/2026-07-12_agents-entry-point-adoption.md` の承認境界に従う)

## 関連する記録

- 業務固有の対応は別記録: `works/note_article/weak/decisions/2026-07-13_readme_addition.md`、
  `works/development/weak/decisions/2026-07-13_premerge-strong-updates.md`
- 処理した inbox 候補: `inbox/2026-07-12_readme-works-listing.md`(採用・処理済み)

## 備考

- AI 作業者は承認済み内容の編集だけを代行した(`core/03_update_protocol.md` の「編集の代行」の条件による)
- `main` へのマージ可否は、本記録の対象外。別途、最終確認(works/development 限定整合性レビューを含む)を経て人間が判断する
