<!-- 投稿先: shuji-bonji/houki-egov-mcp。2026-12-17 03:58 JST に #144 として投稿（https://github.com/shuji-bonji/houki-egov-mcp/issues/144）。投稿の前に 0.22.1 の後の動きに合わせて直した。2026-12-16 JST に shuji が起票を決定（#132 の判断 6）。ラベル: enhancement -->

# 本則の別表・別記・別図・様式・書式・付録の本文を取るツールが無い

## 起きていること

`search_fulltext` は本則の別表に当たったヒットを `article_num: "別表(<n>)"` で返しますが、その本文を取るツールがありません。0.22.0 で附則の別表・様式・付録は取れるようになりましたが、本則の別表は対象外のままです。

- `search_fulltext { keyword: "排水基準を定める省令 カドミウム及びその化合物" }` は、`article_num: "別表(1)"`、`caption: "別表第一"` のヒットを返します
- 同じ法令の `get_toc { law_name: "排水基準を定める省令" }` の `toc` は第1条・第2条の 2 件だけで、本則の別表は出ません（附則の別表は `suppl_provisions[].appendices` に出ます）
- `get_law { law_name: "排水基準を定める省令", appendix: 1 }` は `INVALID_ARGUMENT`（`appendix を渡すときは suppl_index も渡してください`）を返し、`hint` は `appendix で取れるのは附則の別表・様式・付録です。本則の別表はこのツールでは取れません` です
- `get_law_range` にも、本則の別表を指す引数がありません

（2026-12-17 02:24 JST、houki-egov-mcp 0.22.0 で確認。0.22.1 は取得のツールのコードを変えておらず、`get_law` の description とこのエラーの文も同じ。初めに確かめたのは 2026-12-14 21:53 JST の 0.21.2）

LLM は、ヒットの断片までは読めても、別表の全体を読んで根拠として引くことができません。`get_law` の description にも「本則の別表は取れません」と書いてあるので、LLM は取れないことは分かりますが、代わりの手段がありません。

## 0.22.0 で増えたもの

0.22.0（#132）で、本則の書式（`AppdxFormat`。全件の zip で 1,092 件）と付録（`Appdx`。8 件）も DB に取り込むようになり、`--bulk-download-everything` で入れ直した DB では、`search_fulltext` で今の別表と同じ `別表(<n>)` の形で当たります。これらも、本文を取るツールが無い行です。

本則の別表類の番号（`別表(<n>)` の `<n>`）は、別表（`AppdxTable`）→ 別記（`AppdxNote`）→ 別図（`AppdxFig`）→ 様式（`AppdxStyle`）→ 書式（`AppdxFormat`）→ 付録（`Appdx`）の順に数えた通し番号です（SPEC-EGOV-CLI-BULK-DOWNLOAD-012・038）。XML に書かれた順ではありません。

0.22.0 では、附則の別表・様式・付録だけを `get_law { suppl_index, appendix }` と `get_law_range { suppl_index }` で取れるようにし、`get_toc` の `suppl_provisions[].appendices` に一覧を出すようにしました。本則の別表は、文字数の上限の決め方が要るので入れていません。

## 決めることになる点

- **文字数の上限。** 本則の別表は、1 つで最大 452,151 字あります（全件の zip）。`get_law_range` の `max_chars` と同じように打ち切って続きを取る形にするか、表の行で区切るか
- **指し方。** `get_law { appendix }` から「`suppl_index` が要る」という制限を外す形にすると、`search_fulltext` の `別表(<n>)` の `<n>` をそのまま渡せます。そのためには、取得のツールも、取り込みと同じ「種類の順の通し番号」で数える必要があります（附則の別表で `get_toc` と取り込みの番号をそろえたのと同じ考え方）
- **`get_toc` の目次に出すか。** 附則の `appendices` と同じ形（`index`・`tag`・`title`・`related_article`）で、本則の別表類の一覧を返すか。返すならキーの名前（例: `appendices` を最上位に置く）
- **`get_law_range` に入れるか。** 本則の章や全体を範囲で取ったときに、本則の別表の本文を入れるか、一覧だけにするか

## 関係

- #132（前文・附則の別表などの取り込みと取得。0.22.0）の仕様の差分 `20261214-read-preamble-suppl-appendix` の「人が判断すること」3 と「この差分の外で見つけたこと」
- #134（取り込んだ本文の並びが XML と違う件。0.22.1 で対応）。本則の別表の行も 62 行が該当し、0.22.1 で本文の字が XML の順になりました。番号の振り方（種類の順の通し番号）は変えていません
- 実測の記録: houki-hub `docs/notes/2026-12-14-egov-ruby-checks.md` の「#132 の判断のための実測」、`docs/notes/2026-12-17-egov-0.22.1-ingest-order-compare.md`
