# Update Candidate: テスト実行証跡を記録する仕組みの採用可否

> 統合注記(2026-07-12): 旧 context-ai-development-kit から未決候補として移植した更新候補。統合先の現行パス・用語に合わせて本文を調整した(処理済みではない)。tools 本体は `examples/ai-driven-dev-starter-kit/tools/` に参考資産として配置予定(コミット4)。採否は引き続き人間の判断待ち。

- Type: Missing rule
- Target: `works/development/strong/testing_policy.md`(および実行環境の設定)
- Trigger: 旧スターターキットの移行作業(`works/development/weak/2026-07-04_migration-map.md`、凍結記録・コミット4で配置予定)。旧キットの `tools/quality_run.py`・`tools/quality_report.py` が「テスト実行の日時・コマンド・結果を JSONL で記録し、サマリを生成する」仕組みを持っていた。分類は undecided とされ、採否の判断がここに残されている(決定記録: `works/development/weak/decisions/2026-07-04_starter-kit-migration.md`、旧 context-ai-development-kit からの凍結記録)。

## Proposal

`testing_policy.md` の「テスト未実行のものを完了扱いにしない」を、文書拘束だけでなく機構で支える手段として、テスト実行を記録するラッパーの採用を検討する。`core/02_boundaries.md` の「拘束方式」(重要な境界は実行環境で強制する)と整合する。

採用する場合、旧スクリプトをそのまま持ち込まず、本リポジトリの構造に合わせて書き直す。記録場所(例: `works/development/weak/` 配下か専用ディレクトリか)も併せて決める。原本は `examples/ai-driven-dev-starter-kit/tools/`(参考資産として配置予定・コミット4)にある。

採用しない場合も、原本は上記のとおり参考資産として保存されるため、追加の作業は不要である。

## If Left Unresolved

「テストを実行した」という報告の検証が会話ログ頼みのままになり、モデルやハーネスをまたぐと証跡が失われる(`works/development/weak/2026-07-04_core-feedback.md` FB-004 と同根の問題)。
