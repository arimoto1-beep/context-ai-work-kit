# 決定記録: 承認記録・停止報告の記録場所の定義を採用

> 統合注記(2026-07-12): 旧 context-ai-development-kit の `works/development/weak/decisions/` から原文のまま移植。
> 本文中の `approval_boundaries.md` は、2026-07-12 の統合コミット2で `boundaries.md` にリネームされた現行ファイルに相当する。
> 本文中の `docs/conversion/core_feedback.md`(FB-004)は `works/development/weak/2026-07-04_core-feedback.md`(凍結記録・コミット4で配置予定)を指す。

- 日付: 2026-07-04
- 決定者: 人間(依頼者)
- 対象候補: `inbox/2026-07-04_approval-record-location.md` — 採用
- 決定内容: 承認記録・停止報告を会話ログに依存しない場所に残すルールを `approval_boundaries.md` に追加する。承認記録の正は PR・issue 上の承認コメント、なければ `works/development/weak/decisions/`。停止報告は PR・issue 上、なければ `works/development/weak/` の日付付きファイル。
- 反映先: `works/development/strong/approval_boundaries.md`(「承認記録と停止報告の記録場所」節を追加)
- 備考:
  - 最上位に `records/` ディレクトリを新設する案は採用しなかった。PR・issue と weak 配下で足りており、記録場所を3系統に増やすのは過剰と判断したため(この判断は AI 作業者の提案に基づき、人間が「過剰なら作らない」と指示した範囲内)。運用して不足が出たら inbox 経由で再検討する。
  - 関連する core レベルの論点は `docs/conversion/core_feedback.md` の FB-004 として継続。
