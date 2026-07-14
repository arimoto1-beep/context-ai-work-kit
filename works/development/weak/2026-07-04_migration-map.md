# Migration Map — AI駆動開発スターターキットからの変換対応表

> 凍結記録(2026-07-12 統合): これは旧 context-ai-development-kit から移した凍結記録であり、現行 context-ai-work-kit のルールとして直接従う文書ではない。
> 原文の取得元: 旧 context-ai-development-kit の `docs/conversion/migration_map.md`。
> 本文は原文を維持している(2026-07-12 統合によるパス変更・書き換えは行っていない)。

このファイルは、既存の AI駆動開発スターターキットの内容を、このリポジトリの構造(core / strong / weak / examples / docs)へどう変換するかの対応表です。

方針: スターターキットをそのまま移植しません。「開発という仕事の context」として再構成します。テンプレート集としての体裁より、AI 作業者の判断・行動を変えるかどうかを基準に分類します。

## 取り込み元

- `source_materials/ai-driven-dev-starter-kit.zip`(2026-07-04 受領・展開)を正とします。初版で未決だった「取り込み元のバージョン確定」はこれで解決しました。
- `source_materials/` は変換材料であり、正規の context ではありません。変換完了後も、取り込み元の記録として保持します。
- **実施状況**: 2026-07-04 に人間が本表の分類結果を採用し、移行を実施しました(決定記録: `decisions/2026-07-04_starter-kit-migration.md`)。strong 統合・weak 移行・examples 保存・core_feedback 記録は反映済み。undecided の 2 件のみ `inbox/` で判断待ちです。

## 分類方針

各ファイルは次の 6 分類のいずれかに割り当てます。

| 分類 | 基準 | 配置先 |
|---|---|---|
| core-candidate | 開発以外の仕事にも通用しうる汎用プロトコル。ただし core は直接変更せず、`docs/conversion/core_feedback.md` に候補として記録し、upstream で判断する | `docs/conversion/core_feedback.md` |
| development-strong | 開発業務で AI 作業者の判断・行動を変え、遵守を成果物から確認できるルール | `works/development/strong/`(既存ファイルへの統合を優先。新ファイル追加は最小限) |
| development-weak | 背景情報、過去判断、設計メモ、運用ノウハウ。従う対象ではないもの | `works/development/weak/`(日付を付与) |
| example | サンプルコード、テンプレート、プロンプト、チュートリアル、証跡サンプル。参照して学ぶもの | `examples/ai-driven-dev-starter-kit/`(原文のまま保存) |
| discard | このリポジトリで役割が既に満たされているか、context として再構成できないもの。破棄理由はこの表に残す | なし |
| undecided | 採否を人間が判断すべきもの | `inbox/` に更新候補として返す |

## 変換時の注意

- スターターキット内の「AI への一般的な心得」(根拠の提示、変更理由の説明など)は `core/01_principles.md` と重複します。重複部分は strong に複製せず、core への参照に置き換えます。`works/development/` 配下に汎用 principles を再定義しません。
- 手順書・テンプレートは、そのままコピーせず「なぜその手順なのか」を切り出します。理由が説明できない手順は、strong に入れる前に要否を確認します。
- 特定ツール名(GitHub Copilot Agent Mode)・特定言語(Python)を含むルールは、汎用化できるなら汎用化して strong へ、できないなら example 側に原文のまま残します。
- example に移すものは、パス参照が相互に絡み合っているため(prompts ↔ templates ↔ docs)、一式まとめて原文保存します。個別ファイルだけ抜き出して書き換えません。
- 本リポジトリの `AGENTS.md` / `CLAUDE.md` は薄いポインタのまま維持します。スターターキットの AGENTS.md の内容をそこへ書き足しません。

## 対応表(ファイル単位)

「統合」は既存の strong ファイルへ要点を吸収すること、「原文保存」は examples へそのまま移すことを指します。

### ルート直下

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `README.md` | キットの目的・構成・体験の流れ | `examples/ai-driven-dev-starter-kit/README.md` | example | 原文保存 | キットの使い方説明であり、従うルールではない | サンプル一式の入口として保存。本リポジトリの README と混同しない |
| `AGENTS.md` | AI への基本方針、対象範囲、ディレクトリ構成、保護対象、実装ルール、報告フォーマット | 分割: `works/development/strong/development_policy.md`・`approval_boundaries.md` へ統合 + 原文は examples | development-strong | 再構成して統合 | 「仕様にない機能を追加しない」「不明点は仮定として明記」「共通化を勝手にしない」「依存を勝手に追加しない」は判断・行動を変え、成果物から検証できる | 汎用心得(変更理由の説明、根拠提示)は core/01 と重複するため複製しない。Python 固有の実装ルール・ディレクトリ構成・報告フォーマットは examples 側に残す |
| `CLAUDE.md` | AGENTS.md への薄いポインタ | なし | discard | 移行しない | ポインタ構造そのものが価値であり内容がない。本リポジトリの CLAUDE.md が既に同じ役割を果たしている | 本リポジトリのポインタ構造は変更しない |
| `LICENSE` | ライセンス | `examples/ai-driven-dev-starter-kit/LICENSE` | example | 原文保存 | 原著物を examples に保存する以上、条件表示を同梱する必要がある | examples へ移す際は必ず一緒に置く |
| `.gitignore` | Python 向け除外設定 | なし | discard | 移行しない | このリポジトリの管理対象と無関係 | — |
| `requirements.txt` | pytest のみの依存定義 | `examples/ai-driven-dev-starter-kit/requirements.txt` | example | 原文保存 | サンプルコードのテスト実行に必要 | 「依存を勝手に追加しない」というルール自体は AGENTS.md 由来として承認境界へ統合する |

### docs 直下

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `docs/overview.md` | docs / src / tests をコマンド・機能単位で対応させる構造とファイル役割表 | 原則部分を `works/development/strong/development_workflow.md` へ統合 + 原文は examples | development-strong | 再構成して統合 | 「仕様 → 実装 → テストの対応関係を保ち、根拠を追跡できるようにする」は判断を変えるルール | 番号付きファイル体系(10_/20_/30_)そのものはキット固有の実装であり strong に入れない。examples 側に残す |
| `docs/how_to_use_prompts.md` | 固定プロンプト+チャットで作業固有情報を渡す運用方法 | `works/development/weak/` | development-weak | 日付を付与して移す | 運用ノウハウであり従う対象ではない。「共通ルールは文書に固定し、毎回変わる情報だけ渡す」という知見は背景として有用 | プロンプト一式は examples に原文保存するため、文中のパス参照は書き換えない |
| `docs/prompt_design_notes.md` | 標準プロンプトとチャット指示の役割分担を整理した設計背景メモ | `works/development/weak/` | development-weak | 日付を付与して移す | 過去の検討過程の記録。本文にも「必読ではない」と明記されている | 「スターターキット13」等の内部番号は原文のまま凍結記録として扱う |
| `docs/concept/ai_driven_development.md` | 思想: 人間が理解・レビュー・引き継ぎ・責任を持てる形で AI を組み込む | `works/development/weak/` + 規範差分を strong と突合 | development-weak | 背景として移し、差分のみ strong へ | 思想の説明文であり「従うルール」の形ではないが、strong 各ファイルの why の源泉 | `development_policy.md` 初版と突合し、欠けている規範(小さな機能単位で進める、レビュー可能な単位に分割する等)があれば inbox 経由で strong へ提案する。2026-07-04 依頼者補足: この思想の中核目的は AI 作業の見える化・追える化(追跡可能性の確保)であり、段階分離は手作業で縛るためではない。追跡可能であれば全自動化も否定しないが、自動化しても判断理由・成果物の対応関係・未決事項・承認記録・検証結果は残す。この観点は `development_policy.md`・`development_workflow.md` に反映済み(決定記録: `works/development/weak/decisions/2026-07-04_traceability-purpose.md`) |

### docs/context・docs/common

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `docs/context/README.md` | 補助コンテキストの扱い: 確定仕様として採用しない、全読み不要で必要時に検索、確認トリガーとして参照、横断探索は専任プロンプトに委譲、矛盾は人間確認事項 | `works/development/weak/` + 汎用的な扱い方のみ `docs/conversion/core_feedback.md` に候補として記録 | development-weak | 日付を付与して移し、汎用差分のみ core 候補として記録 | 旧キットの `docs/context/` は本リポジトリの `works/<業務名>/weak/` と同じ思想。この README はその weak 運用の重要思想(全読み対象にしない、必要に応じて検索・参照する背景文脈、確認トリガーとしての運用、横断探索の責務分離)を記述しており、weak 運用の背景資料として価値がある | core-candidate はあくまで従属的な抽出であり、「weak context の扱い方」に限定する。weak の中身や索引方式は core に入れない。core/00 と重複する部分は記録しない |
| `docs/context/rejected_verbose_option.md` | 却下案メモの実例(--verbose 見送り) | `examples/ai-driven-dev-starter-kit/docs/context/` | example | 原文保存 | 却下案メモの書き方見本。架空サンプルであり実際の過去判断ではない | 実プロジェクトの過去判断と混同しないよう examples 側に置く(weak には置かない) |
| `docs/common/README.md` | 共通化を最初から前提にしない、人間レビュー前に共通モジュールへ切り出さない | `works/development/strong/approval_boundaries.md` へ統合 | development-strong | 再構成して統合 | 「共通化は提案にとどめ、人間承認後に別タスクで行う」は行動を変え、成果物から検証できる承認境界 | 既存の strong に同旨の記述があるか確認し、重複なら追記しない |

### docs/templates(ドキュメントひな形)

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `docs/templates/10_overview_template.md` | コマンド/アプリ概要のひな形 | `examples/ai-driven-dev-starter-kit/docs/templates/` | example | 原文保存 | ひな形は従う対象ではなく参照物 | — |
| `docs/templates/10_bug_report_template.md` | バグ報告のひな形(原因断定・修正をしない) | 同上 | example | 原文保存 | 同上 | 「報告段階で修正しない」という段階分離は workflow への統合対象(バグ修正フロー、後述) |
| `docs/templates/11_integration_test_plan_template.md` | 結合試験計画のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/12_command_review_result_template.md` | 全体レビュー結果のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/20_spec_template.md` | 機能仕様のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/20_bug_investigation_template.md` | バグ調査のひな形(調査段階では修正しない) | 同上 | example | 原文保存 | 同上 | 段階分離は workflow への統合対象 |
| `docs/templates/21_design_template.md` | 関数設計のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/22_flow_template.md` | 呼び出しフローのひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/23_test_plan_template.md` | テスト観点のひな形(正常系・異常系・対象外の明示) | 同上 | example | 原文保存 | 同上 | 「正常系だけに偏らない」「テストしないことを明示する」観点は `testing_policy.md` と突合し、欠けていれば統合 |
| `docs/templates/24_review_checklist_template.md` | レビュー観点のひな形+実装着手承認欄(AI はチェックしない) | 同上 | example | 原文保存 | 同上 | 「承認欄は人間だけが記入し、承認なしで実装に進まない」は `approval_boundaries.md` への統合対象 |
| `docs/templates/25_review_result_template.md` | レビュー結果のひな形 | 同上 | example | 原文保存 | 同上 | 「観点定義(24)と結果記録(25)を分ける」は `review_policy.md` と突合 |
| `docs/templates/30_bug_fix_plan_template.md` | バグ修正計画のひな形+人間承認欄 | 同上 | example | 原文保存 | 同上 | 「承認前に実装しない」「戻し方を先に書く」は `approval_boundaries.md`・workflow への統合対象 |
| `docs/templates/30_common_design_index_template.md` | 共通設計インデックスのひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/30_common_proposal_template.md` | 共通化提案のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/31_file_design_template.md` | ファイル設計のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/32_data_design_template.md` | データ設計のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/33_db_design_template.md` | DB 設計のひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/context_note_template.md` | 補助コンテキストメモのひな形 | 同上 | example | 原文保存 | 同上 | — |
| `docs/templates/tasks_template.md` | 現在地メモのひな形(仕様・設計・レビュー結果の代わりにしない) | 同上 | example | 原文保存 | 同上 | 「作業状態メモを正式文書の代用にしない」は運用ノウハウとして weak に拾ってもよい |

### docs/tutorials(チュートリアル)

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `docs/tutorials/010_simple_calculator.md` | 計算機を題材にした体験手順 | `examples/ai-driven-dev-starter-kit/docs/tutorials/` | example | 原文保存 | キット利用者向けの教材であり、AI 作業者が従う context ではない | — |
| `docs/tutorials/020_create_new_sample_from_scratch.md` | 新規サンプル作成の体験手順 | 同上 | example | 原文保存 | 同上 | — |
| `docs/tutorials/030_update_existing_feature.md` | 既存機能の仕様変更フロー体験 | 同上 | example | 原文保存 | 同上 | 仕様変更時に spec から順に更新する流れは workflow と突合 |
| `docs/tutorials/040_bug_fix_flow.md` | バグ修正フロー体験(報告 → 調査 → 修正計画 → 承認 → 実装) | 同上 | example | 原文保存 | 同上 | バグ修正の段階分離そのものは `development_workflow.md` への統合対象(strong 候補の中で最重要級) |

### docs/ サンプル 3 アプリ(cli_hello_greeting / cli_simple_calculator / cli_text_counter)

すべて架空の教材サンプルです。実際の過去判断・実験ログではないため weak には置かず、examples に一式で原文保存します。

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `docs/cli_hello_greeting/10_overview.md` | 完成サンプル: 概要 | `examples/ai-driven-dev-starter-kit/docs/cli_hello_greeting/` | example | 原文保存 | 一連の成果物の完成見本 | — |
| `docs/cli_hello_greeting/tasks.md` | 同: 現在地メモ | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/11_integration_test_plan.md` | 同: 結合試験計画 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/12_command_review_result.md` | 同: 全体レビュー結果 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/20_spec.md` | 同: 仕様 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/21_design.md` | 同: 関数設計 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/22_flow.md` | 同: 呼び出しフロー | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/23_test_plan.md` | 同: テスト観点 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/24_review_checklist.md` | 同: レビュー観点+承認欄 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/25_review_result.md` | 同: レビュー結果 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_hello_greeting/features/greeting/tasks.md` | 同: feature 現在地メモ | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_simple_calculator/10_overview.md` | チュートリアル出発点サンプル: 概要 | `examples/ai-driven-dev-starter-kit/docs/cli_simple_calculator/` | example | 原文保存 | チュートリアルの初期状態 | — |
| `docs/cli_simple_calculator/tasks.md` | 同: 現在地メモ | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_simple_calculator/features/calculator/20_spec.md` | 同: 仕様 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_simple_calculator/features/calculator/tasks.md` | 同: feature 現在地メモ | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/10_overview.md` | サンプル: 概要 | `examples/ai-driven-dev-starter-kit/docs/cli_text_counter/` | example | 原文保存 | バグ修正フローを含む完成見本 | — |
| `docs/cli_text_counter/tasks.md` | 同: 現在地メモ | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/11_integration_test_plan.md` | 同: 結合試験計画 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/12_command_review_result.md` | 同: 全体レビュー結果 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/bugs/bug_001/10_bug_report.md` | 同: バグ報告の実例 | 同上 | example | 原文保存 | バグ修正フロー(報告 → 調査 → 計画)の連続した実例 | フローのルール自体は workflow へ統合。実例は examples 側 |
| `docs/cli_text_counter/bugs/bug_001/20_bug_investigation.md` | 同: バグ調査の実例 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/bugs/bug_001/30_bug_fix_plan.md` | 同: 修正計画+承認欄の実例 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/20_spec.md` | 同: 仕様 | 同上 | example | 原文保存 | 完成見本 | — |
| `docs/cli_text_counter/features/text_counter/21_design.md` | 同: 関数設計 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/22_flow.md` | 同: 呼び出しフロー | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/23_test_plan.md` | 同: テスト観点 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/24_review_checklist.md` | 同: レビュー観点+承認欄 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/25_review_result.md` | 同: レビュー結果 | 同上 | example | 原文保存 | 同上 | — |
| `docs/cli_text_counter/features/text_counter/tasks.md` | 同: feature 現在地メモ | 同上 | example | 原文保存 | 同上 | — |

### prompts(汎用プロンプト)

プロンプト自体は特定ツール運用の資産であり、examples に一式で原文保存します。プロンプトに埋め込まれた判断基準(段階分離、変更範囲の限定、承認ゲート、レビューの責務分離)は該当する strong ファイルへ抽出します。プロンプトを strong にそのまま置くことはしません(strong はルールの置き場であり、実行指示文の置き場ではないため)。

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `prompts/create_overview.md` | 概要作成プロンプト(作業範囲限定) | `examples/ai-driven-dev-starter-kit/prompts/` | example | 原文保存 | ツール運用資産。埋め込みルールは strong へ抽出 | — |
| `prompts/create_feature_spec.md` | 仕様作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_function_design.md` | 関数設計作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_function_call_flow.md` | 呼び出しフロー作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_test_design.md` | テスト設計作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_review_checklist.md` | レビュー観点作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_integration_test_plan.md` | 結合試験計画作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_common_design_index.md` | 共通設計インデックス作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_file_design.md` | ファイル設計作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_data_design.md` | データ設計作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_db_design.md` | DB 設計作成プロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/create_bug_report.md` | バグ報告作成プロンプト(原因断定しない) | 同上 | example | 原文保存 | 同上 | 段階分離は workflow へ |
| `prompts/create_bug_fix_plan.md` | 修正計画作成プロンプト(承認前に実装しない) | 同上 | example | 原文保存 | 同上 | 承認ゲートは `approval_boundaries.md` へ |
| `prompts/investigate_bug.md` | バグ調査プロンプト(調査のみ、修正しない) | 同上 | example | 原文保存 | 同上 | 段階分離は workflow へ |
| `prompts/implement_feature.md` | feature 実装プロンプト(承認ゲート、変更可否ファイルの列挙) | 同上 | example | 原文保存 | 同上 | 「承認なしで実装に進まない」「指定外ファイルを変更しない」は `approval_boundaries.md` へ |
| `prompts/implement_entrypoint.md` | entrypoint 実装プロンプト(責務分担: CLI 引数・呼び出し・出力・終了コードに限定) | 同上 | example | 原文保存 | 同上 | 責務分担の考え方は `review_policy.md` の観点と突合 |
| `prompts/implement_integration_test.md` | 結合試験実装プロンプト(feature 内部を過剰に再確認しない) | 同上 | example | 原文保存 | 同上 | テスト範囲の役割分担は `testing_policy.md` と突合 |
| `prompts/implement_bug_fix.md` | バグ修正実装プロンプト(承認済み計画に従う) | 同上 | example | 原文保存 | 同上 | 承認ゲートは `approval_boundaries.md` へ |
| `prompts/review_feature.md` | feature 単体レビュープロンプト(観点と結果の記録先分離、読み直しルール) | 同上 | example | 原文保存 | 同上 | 「再レビューは既存結果を流用せず現物を読み直す」「単体と全体でレビューを分ける」は `review_policy.md` へ |
| `prompts/review_command.md` | command/app 全体レビュープロンプト | 同上 | example | 原文保存 | 同上 | 同上 |
| `prompts/review_feature_source.md` | 実装ソース中心のレビュープロンプト | 同上 | example | 原文保存 | 同上 | — |
| `prompts/review_context.md` | 補助コンテキスト横断探索プロンプト(候補出し専用、採否は人間) | 同上 | example | 原文保存 | 同上 | 「AI は候補を出し、採用・却下・保留は人間が判断する」は core/03 の更新プロトコルと親和。差分があれば `core_feedback.md` へ記録 |
| `prompts/review_prompt_integrity.md` | キットの資産一式(ルール・テンプレート・導線)の整合性レビュー | `examples/ai-driven-dev-starter-kit/prompts/`(参考資料として原文保存)+ 観点を再設計して `works/development/strong/review_policy.md` へ統合 | development-strong / example | 条件付き採用・再構成して統合(2026-07-04) | 「context 一式の整合性を横断的に確認する」発想を採用。実施者は AI 作業者(候補出しのみ、対象ファイルは直接変更しない)、実施タイミングは context 構造に関わるファイル変更時のトリガー実施(定期実施は不採用)。決定記録: `works/development/weak/decisions/2026-07-04_context-integrity-review-adoption.md` | 原文はプロンプト・テンプレート・`tasks.md` 運用など旧キット固有の構造が前提であり、そのままでは使えないため、本リポジトリの構造(core/strong/weak/ポインタ)に合わせて観点を再設計した。原文自体は流用せず、参考資料として examples に保存した |

### quality・tools(証跡の仕組み)

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `quality/report.md` | テスト実行・レビュー判定の証跡サマリ(サンプル出力) | `examples/ai-driven-dev-starter-kit/quality/` | example | 原文保存 | 仕組みが出力する成果物の見本 | 品質保証結果ではなく証跡である旨の注意書きは原文に含まれる |
| `quality/events/20260627T235802_sample.jsonl` | 証跡イベントログのサンプル | 同上 | example | 原文保存 | 同上 | — |
| `tools/quality_run.py` | テスト実行を記録するラッパースクリプト | `inbox/` | undecided | inbox に返す | 「テスト実行の証跡を残す」は `testing_policy.md` の『テスト未実行で完了扱いにしない』を実行環境側で強制する候補であり、core の Constraint Method(文書より環境で縛る)と整合する。ただし採用は人間の判断 | 採用しない場合は examples へ降格して一式保存 |
| `tools/quality_report.py` | 証跡イベントからサマリを生成するスクリプト | `inbox/` | undecided | inbox に返す | 同上 | 同上 |

### src・tests(サンプルコード)

| 既存ファイル | 内容 | 新しい配置先 | 分類 | 移行判断 | 理由 | 注意点 |
|---|---|---|---|---|---|---|
| `src/cli_hello_greeting/__init__.py` | サンプル実装 | `examples/ai-driven-dev-starter-kit/src/` | example | 原文保存 | docs のサンプル文書と対応する実装。文書だけ移すと対応関係(このキットの中核思想)が壊れる | — |
| `src/cli_hello_greeting/entrypoint.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `src/cli_hello_greeting/features/__init__.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `src/cli_hello_greeting/features/greeting.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `src/cli_text_counter/entrypoint.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `src/cli_text_counter/features/text_counter.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `src/common/__init__.py` | 空の共通モジュール(勝手に使わない対象) | 同上 | example | 原文保存 | 同上 | — |
| `tests/cli_hello_greeting/features/test_greeting.py` | サンプルテスト | `examples/ai-driven-dev-starter-kit/tests/` | example | 原文保存 | 同上 | — |
| `tests/cli_hello_greeting/test_entrypoint_greeting.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `tests/cli_hello_greeting/test_integration_greeting.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `tests/cli_text_counter/features/test_text_counter.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `tests/cli_text_counter/test_entrypoint_text_counter.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `tests/cli_text_counter/test_integration_text_counter.py` | 同上 | 同上 | example | 原文保存 | 同上 | — |
| `tests/common/.gitkeep` | ディレクトリ保持用 | 同上 | example | 原文保存 | 同上 | — |

## 分類サマリ

### strong へ統合すべきもの(development-strong)

新ファイルは作らず、既存の strong 5 ファイルへ統合します。

| 統合するルール | 出所 | 統合先 |
|---|---|---|
| 仕様にない機能を追加しない。不明点は勝手に決めず「仮定」として明記する | `AGENTS.md` | `development_policy.md` |
| 共通化は提案にとどめ、人間承認後に別タスクで行う | `AGENTS.md`、`docs/common/README.md` | `approval_boundaries.md` |
| 依存・CI/CD・デプロイ設定などを勝手に追加せず「拡張候補」として報告する | `AGENTS.md` | `approval_boundaries.md` |
| 実装着手は人間の承認欄確認後。AI は承認欄にチェックしない | `24_review_checklist_template.md`、`implement_feature.md` | `approval_boundaries.md` |
| バグ修正は 報告 → 調査 → 修正計画 → 人間承認 → 実装 の段階を分け、前段を飛ばさない | `bugs/` テンプレート・プロンプト群、`040_bug_fix_flow.md` | `development_workflow.md` |
| 仕様・実装・テストの対応関係を保ち、実装の根拠を追跡できるようにする | `docs/overview.md`、`concept` | `development_workflow.md` |
| 再レビューでは既存レビュー結果を流用せず、現在のファイル群を読み直す。単体レビューと全体レビュー、観点定義と結果記録を分ける | `review_feature.md`、`review_command.md`、テンプレート | `review_policy.md` |
| テストの役割分担(単体・entrypoint・結合)を守り、範囲外を過剰に再確認しない。テストしないことを明示する | `implement_integration_test.md`、`23_test_plan_template.md` | `testing_policy.md` |
| context一式(core/strong/weak/ポインタ/README)の整合性を横断的に確認し、発見した不整合は候補出しのみ行い inbox へ返す(トリガー実施、定期実施は不採用) | `review_prompt_integrity.md` | `review_policy.md`(2026-07-04 追加、決定記録: `works/development/weak/decisions/2026-07-04_context-integrity-review-adoption.md`) |
| 段階分離・成果物対応の目的は AI 作業の追跡可能性(見える化・追える化)の確保。「人間が毎回止める」ことが目的ではなく、自動化してもブラックボックスにしない(判断理由・対応関係・未決事項・承認記録・検証結果を残す) | `docs/concept/ai_driven_development.md`、依頼者補足(2026-07-04) | `development_policy.md`・`development_workflow.md`(2026-07-04 追加、決定記録: `works/development/weak/decisions/2026-07-04_traceability-purpose.md`) |

### weak に置くべきもの(development-weak)

- `docs/how_to_use_prompts.md` — プロンプト運用ノウハウ
- `docs/prompt_design_notes.md` — 設計背景メモ(凍結記録)
- `docs/concept/ai_driven_development.md` — 思想・背景(規範差分は strong 突合のうえ inbox 経由)
- `docs/context/README.md` — weak context 運用の思想(全読み不要・必要時検索・確認トリガー・横断探索の責務分離)。旧 `docs/context/` は本リポジトリの `works/<業務名>/weak/` と同思想であり、その運用説明は weak 運用の背景資料。汎用的な「扱い方」のみ core_feedback へ従属的に抽出

いずれも日付を付与して `works/development/weak/` に移します。

実施時の形(2026-07-04): 原文一式の完全性を優先し、原文は examples 側に保存したまま、weak には日付付きの位置づけメモ(要点と原文への参照)を置きました。原文を二重に持たないための編集判断です(決定記録の備考参照)。

### examples に置くべきもの(example)

`examples/ai-driven-dev-starter-kit/` に一式・原文のまま保存します(相互のパス参照を壊さないため)。

- テンプレート 19 ファイル(`docs/templates/`)
- 汎用プロンプト 23 ファイル(`prompts/`。うち `review_prompt_integrity.md` は 2026-07-04 に参考資料として追加保存。strong への統合内容は上記サマリ表を参照)
- チュートリアル 4 ファイル(`docs/tutorials/`)
- サンプル 3 アプリの docs / src / tests 一式(バグ修正フロー実例を含む)
- 補助コンテキストメモの実例、quality 証跡サンプル、README / LICENSE / requirements.txt

### core candidate

`docs/conversion/core_feedback.md` に記録します(core は直接変更しません)。

該当ファイルを丸ごと core 候補にするものはありません。development-weak に置くファイルから、汎用的な「weak context の扱い方」に限定して抽出します。weak の中身や索引方式は core に入れません。

- weak context を「確認トリガー」として運用する方法(ズレ・矛盾・反映漏れの検出に使い、内容自体は採用しない)— `docs/context/README.md`(主分類は development-weak)由来
- weak context の横断探索を通常作業の主責務にせず、専任作業に委譲する責務分離 — 同上
- 「AI は候補を出し、採否は人間が判断する」の徹底形(候補出し専用作業ではファイルを一切変更しない)— `review_context.md` 由来。core/03 と重複しない差分のみ

### 移行しない方がよいもの(discard)

- `CLAUDE.md` — 本リポジトリのポインタ構造が既に同役割。ポインタにルールを書き足さない方針とも一致
- `.gitignore` — リポジトリ管理の実装詳細
- AGENTS.md 内の汎用心得(変更理由の説明、根拠の提示など)— `core/01_principles.md` と重複するため複製せず参照に置き換え。works/development/ 配下に汎用 principles を再定義しない

### undecided(inbox に返すもの)

- `tools/quality_run.py`・`quality_report.py` — テスト実行証跡の仕組みを本リポジトリで採用するか。候補: `inbox/2026-07-04_quality-evidence-tooling.md`

## 未決事項

- `inbox/2026-07-04_quality-evidence-tooling.md`(テスト実行証跡の仕組み)の採否。人間の判断待ち。

解決済み:

- 取り込み元のバージョン確定 → `source_materials/ai-driven-dev-starter-kit.zip`(2026-07-04)を正とする
- テンプレート類を weak に置くか別キットとして残すか → examples に一式・原文保存とする(weak は実際の過去判断の置き場であり、架空サンプルと混ぜない)
- `examples/` の設置場所 → トップレベル `examples/ai-driven-dev-starter-kit/` に決定(2026-07-04、決定記録: `decisions/2026-07-04_starter-kit-migration.md`)
- 移行作業の実施 → 2026-07-04 に人間の採用決定を受けて実施済み。strong への統合内容は同決定記録に記載
- `prompts/review_prompt_integrity.md`(context一式の整合性レビュー運用)の採否 → 条件付き採用(2026-07-04、決定記録: `works/development/weak/decisions/2026-07-04_context-integrity-review-adoption.md`)。実施者は AI 作業者(候補出しのみ)、トリガー実施(定期実施は不採用)、置き場所は `works/development/strong/review_policy.md` への節追加。原文は流用せず参考資料として examples に保存

判断の記録が必要になったものは `decisions/` に、strong の変更候補は `inbox/` に返します。
