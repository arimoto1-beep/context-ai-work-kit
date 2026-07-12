# 決定記録: ルート AGENTS.md / CLAUDE.md の新規追加を採用

- 日付: 2026-07-12
- 決定者: 人間(依頼者)
- 対象: context-ai-development-kit 統合作業(コミット5)の一部として、AI 作業者向け入口ファイルの追加を判断

## 決定内容

リポジトリ直下に `AGENTS.md` と `CLAUDE.md` を新規追加する。役割を次のように分ける。

- `AGENTS.md`: AI 作業者向けの主入口。core → 対象業務の特定(1つ以上)→ 対象業務の README →
  対象業務の strong → weak(必要時)→ 更新候補は inbox へ、という業務中立の6ステップナビゲーションのみを
  記載する薄いポインタ。
- `CLAUDE.md`: `AGENTS.md` への最小ポインタ。「AGENTS.md を入口として参照する」という一文のみ。
  Claude 固有ルールは追加しない。
- `README.md`: リポジトリの目的・思想・構成を説明する文書。AI 作業者の具体的な読む順序は `AGENTS.md` に譲る。
- 両ファイルとも、開発業務(`works/development/`)固有のルール本文(仕様作成・設計・レビュー・GO/STOP 判定など)は
  記載しない。対象業務の `works/<業務名>/strong/` へ誘導するに留める。
- `examples/ai-driven-dev-starter-kit/AGENTS.md` は旧スターターキットの保存物であり、このルート `AGENTS.md` とは
  適用範囲が異なる。ルート `AGENTS.md` は AI 作業者向けの主入口、examples 配下の AGENTS.md は
  そのサブツリーの構成・意図を理解するための参考 context であり、内容が矛盾する場合は現行のルート・core・works 側を
  優先する。この線引きはルート `AGENTS.md` と `examples/ai-driven-dev-starter-kit/_MIGRATION_NOTE.md` の
  双方に同じ趣旨で明記する。

## 採用理由

- `works/note_article/` など development 以外の業務が既に存在し、今後も業務が増える前提のリポジトリであるため、
  入口ファイルは特定の業務に依存しない形にする必要がある。
- README.md は「このリポジトリが何を試す自由研究か」を説明する文書であり、AI 作業者が作業開始時に
  たどるべき具体的な手順(読む順序)を示す文書ではない。両者の役割を分けることで、README の思想説明と
  AI 向けの手順書が互いの変更で壊れにくくなる。

## 採用しなかった案

### 案A: README.md だけを入口にし続ける(入口ファイルを追加しない)

不採用。README.md は今後もリポジトリ全体の思想・合格条件・ステータスの説明を主目的とする文書として
維持したい。AI 作業者向けの具体的な読む順序(core → 業務特定 → 業務README → strong → weak → inbox)を
README 本文に混ぜると、思想説明と手順書が同じファイル内で肥大化し、どちらの目的も損なう。
AI 作業環境が参照しやすい入口ファイルを用意する方が、AI 作業者が迷わず入口にたどり着ける。

### 案B: 旧 context-ai-development-kit の AGENTS.md / CLAUDE.md をそのままコピーする

不採用。旧版は「開発業務のリポジトリ」を前提に書かれており、`works/development/strong/` への案内を
既に含む一方で、他業務(`works/note_article/` 等)を前提にしていない。本リポジトリは development を
複数業務の一つとして扱う構成のため、そのままコピーすると入口ファイルが development に偏り、
「業務中立」という統合方針(第1段階調査の最重要方針1・6)に反する。旧版の構造(薄いポインタという発想)は
参考にするが、本文は業務中立に書き直す。

## development 固有ルールをルート入口へ書かない理由

ルート `AGENTS.md`/`CLAUDE.md` に development 固有の内容(仕様作成・設計・実装前チェック・レビュー・
GO/条件付きGO/STOP 判定など)を書くと、他業務での作業時にも development のルールが目に入り、
「全業務に共通するルール」であるかのように誤読されるおそれがある。これらのルールは
`works/development/strong/` に置き、ルート入口からはそこへの誘導のみを行う。

## 今後入口を変更するときの承認境界

`AGENTS.md`・`CLAUDE.md`・`README.md` はいずれもリポジトリの入口として AI 作業者の読む順序を
左右するため、内容変更は `core/02_boundaries.md` の「強いコンテキストの変更」に準じ、
人間の承認を経てから行う。AI 作業者が自律的にこれらのファイルへ業務固有ルールを追記しない
(`works/development/strong/README.md` 等、対象業務の README がこれと同種の制約を既に持つ)。

## 反映先

- `AGENTS.md`、`CLAUDE.md`(2026-07-12 新規作成)
- `README.md`(最小追記)
- `examples/ai-driven-dev-starter-kit/_MIGRATION_NOTE.md`(AGENTS.md 節を現在形へ更新)
- `works/development/weak/decisions/2026-07-04_agents-entry-point.md`(凍結注記を更新。旧リポジトリでの
  決定であり、現行判断は本決定記録を参照する旨を明記)

## 備考

編集作業は AI 作業者が実施。採用の決定は人間が行った。
