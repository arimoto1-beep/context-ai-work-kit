# 決定記録: context一式の整合性レビュー運用の条件付き採用

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/decisions/` から原文のまま移植。
> 本文が採用した整合性レビューの対象範囲(`works/*/strong/`・`works/*/weak/` 等のリポジトリ全体)は、2026-07-12 の統合コミット2で works/development に限定する形へ再設計された(現行: `works/development/strong/review_policy.md`)。この決定記録自体は当時の決定内容を示す原文として維持する。
> 本文中の `docs/conversion/migration_map.md` は `works/development/weak/2026-07-04_migration-map.md`(凍結記録・コミット4で配置予定)を指す。

- 日付: 2026-07-04
- 決定者: 人間(依頼者)
- 対象候補: `inbox/2026-07-04_context-integrity-review.md` — 条件付き採用

## 決定内容

- context一式(`core/`、`works/*/strong/`、`works/*/weak/`、ポインタ、README群、`docs/conversion/migration_map.md`)の整合性を横断的に確認するレビュー運用を採用する。
- 実施者は AI 作業者とする。ただし役割は候補出しまでに限定し、対象ファイルを直接変更しない。
- 採否判断は人間が行う。
- 実施頻度は定期実施とせず、context構造に関わるファイル(`core/`、`works/*/strong/`、`AGENTS.md`、`CLAUDE.md`、リポジトリルートの `README.md`、`docs/conversion/migration_map.md`)を変更したときのトリガー実施とする。
- 置き場所は新規ファイルを作らず、`works/development/strong/review_policy.md` への節追加とする。
- 発見した不整合・矛盾・参照切れ・命名不一致は、`inbox/` に `core/03_update_protocol.md` の書式で更新候補として返す運用とする。
- 旧スターターキットの `prompts/review_prompt_integrity.md` は原文流用せず、参考資料として examples 側に保存したうえで、本リポジトリの構造(core / strong / weak / ポインタ)に合わせて観点を再設計する。

## 反映先

- `works/development/strong/review_policy.md`(「context一式の整合性レビュー」節を追加)
- `examples/ai-driven-dev-starter-kit/prompts/review_prompt_integrity.md`(参考資料として原文保存。従来は undecided のため examples 未保存だった)
- `docs/conversion/migration_map.md`(未決事項・分類サマリの更新: 2件の undecided のうち本件を解決済みへ移動)
- `inbox/2026-07-04_context-integrity-review.md`(処理済みのため削除。内容は本決定記録へ集約)

## 備考

- `inbox/2026-07-04_quality-evidence-tooling.md`(テスト実行証跡の仕組み)は未決のまま残る。
- 編集作業は AI 作業者が実施した。採用の決定は人間が行った。
