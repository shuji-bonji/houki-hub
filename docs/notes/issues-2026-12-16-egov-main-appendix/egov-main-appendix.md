<!-- 投稿先: shuji-bonji/houki-egov-mcp。未投稿（2026-12-16 JST に shuji が起票を決定。#132 の判断 6）。ラベル案: enhancement -->

# 本則の別表・別記・別図・様式・書式・付録の本文を取るツールが無い

## 起きていること

`search_fulltext` は本則の別表に当たったヒットを `article_num: "別表(<n>)"` で返しますが、その本文を取るツールがありません。

- `search_fulltext { keyword: "排水基準を定める省令 カドミウム及びその化合物" }` は `article_num: "別表(1)"` のヒットを返します
- 同じ法令の `get_toc { law_name: "排水基準を定める省令", suppl: "none" }` の `toc` は第1条・第2条の 2 件だけで、別表は出ません
- `get_law`・`get_law_range` にも、本則の別表を指す引数がありません

（2026-12-14 21:53 JST、houki-egov-mcp 0.21.2 で確認）

LLM は、ヒットの断片までは読めても、別表の全体を読んで根拠として引くことができません。

## #132 の後に増えるもの

#132（0.22.0 の予定）で、本則の書式（`AppdxFormat`。全件の zip で 1,092 件）と付録（`Appdx`。8 件）も DB に取り込み、`search_fulltext` では今の別表と同じ `別表(<n>)` の形で当たるようになります。これらも、本文を取るツールが無い行になります。

#132 では、附則の別表・様式・付録だけを `get_law { suppl_index, appendix }` と `get_law_range { suppl_index }` で取れるようにします。本則の別表は、文字数の上限の決め方が要るので入れていません（`appendix` を `suppl_index` 無しで渡すと `INVALID_ARGUMENT`）。

## 決めることになる点

- **文字数の上限。** 本則の別表は、1 つで最大 452,151 字あります（全件の zip）。`get_law_range` の `max_chars` と同じように打ち切って続きを取る形にするか、表の行で区切るか
- **指し方。** #132 の `get_law { appendix }` から `suppl_index` が要るという制限を外す形にすると、`search_fulltext` の `別表(<n>)` の `<n>` をそのまま渡せます
- **`get_toc` の目次に出すか。** #132 の附則の `appendices` と同じ形で、本則の別表類の一覧を返すか

## 関係

- #132（前文・附則の別表などの取り込みと取得）の仕様の差分 `20261214-read-preamble-suppl-appendix` の「人が判断すること」3 と「この差分の外で見つけたこと」
- 実測の記録: houki-hub `docs/notes/2026-12-14-egov-ruby-checks.md` の「#132 の判断のための実測」
