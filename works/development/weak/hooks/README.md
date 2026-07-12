# hooks/ — 開発業務の context hook

このディレクトリには、開発業務固有の context hook を置く想定。

context hook は、原文・会話ログ・議事録・過去判断・却下案・未決事項・懸念へ
戻るための**入口**であり、答えそのものではない。

AI はリポジトリルートの `core/04_context_hooks.md` のルールに従って
context hook を扱う。特に、hook を決定事項や仕様として直接採用せず、
hook_note だけで判断を完結させないこと。

現時点では実 hook ファイルはまだ置いていない。
