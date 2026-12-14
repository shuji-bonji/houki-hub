<!-- 投稿先: shuji-bonji/houki-egov-mcp。ラベル案: bug。投稿は shuji が gh で行う -->

# get_law・get_law_range・get_toc が、ルビの読みを字のすぐ後ろに入れて返す（`幇ほう助`）

## 起きていること

e-Gov の法令は、常用漢字でない字などにルビ（振り仮名）を付けている。e-Gov 法令 API から条文を取るツールは、ルビの読みを、振られている字のすぐ後ろにそのまま入れて返す。

| 呼び出し | 応答の該当箇所 | e-Gov の条文 |
| --- | --- | --- |
| `get_law { law_name: "刑法", article: "62" }` | `markdown` が `（幇ほう助）`、`正犯を幇ほう助した者は、従犯とする。` | （幇助）、正犯を幇助した者は、従犯とする。 |
| `get_law_range { law_name: "刑法", path: "Part1/Chapter11" }` | `articles[2].caption` が `（幇ほう助）`。`markdown` も同じ | （幇助） |
| `get_toc { law_name: "住宅の品質確保の促進等に関する法律", depth: 1 }` | `toc[6].title` が `第七章　瑕疵かし担保責任`。`markdown` も同じ | 第七章　瑕疵担保責任 |

2026-12-14 14:47 JST に、Cowork から houki-egov-dev を呼んで確かめた。

## 原因

`src/services/law-tree.ts` の `extractText()` は、ノードの子の字を順に全部つなぐ。e-Gov 法令 API の木では、ルビは `{ tag: "Ruby", children: ["幇", { tag: "Rt", children: ["ほう"] }] }` の形なので、`Rt` の中身（読み）が字の後ろに続く。`extractText()` は `src/formatters/markdown.ts`（条・項・号の文、見出し）と `law-tree.ts`（目次の見出し、条の見出し、附則の見出し）と `law-service.ts` から呼ばれている（main `3fce04f`）。

v0.21.1（#124）で直したのは、一括ダウンロードの取り込み（`src/services/bulk/xml-parser.ts`）だけで、この経路は変えていない。

## 困ること

- **`search_fulltext` の結果と字が食い違う。** v0.21.1 の DB では、`search_fulltext` の `caption` は `（幇助）`、`snippet` は `正犯を幇助した者は…`。同じ条を `get_law` で取ると `（幇ほう助）`。同じ MCP の 2 つのツールが、同じ条に違う字を返す
- **`get_law` で取った文を `search_fulltext` の語にすると当たらない。** `幇ほう助` は DB に無い
- **回答に読みが混ざる。** houki-research-skill の手順どおりに `get_law` の `markdown` から条文を引用すると、`正犯を幇ほう助した者` と書くことになる。ルビの付いた字と読みの境目が応答からは分からないので、読み手は読みを除けない
- **`verify_citations` の `found` の件に付く条の見出し**も、同じ `extractText()` を通るなら `（幇ほう助）` になる（未確認）

範囲: e-Gov の全件の zip（2026-12-14 JST）では、ルビは 25,348 か所（1,570 法令、条 7,527 件）にある。場所は、文 24,144、条の見出し 897、制定文 148、編章節の見出し 99、法令名 8 など（houki-egov-mcp `specs/releases/v0.21.1/20261214-ruby-in-fulltext/proposal.md` の「確かめた値」）。

## 直し方（案）

v0.21.1 の取り込みの規則（SPEC-EGOV-CLI-BULK-DOWNLOAD-034）と同じにする。

- `Rt` の中身が、ひらがな・カタカナ・`ー`・`ヽ`・`・` だけ（読みと傍点）なら、取り込まない
- それ以外の `Rt`（化合物名の肩付きの数字など。全件で 119 か所）は、今のとおり字のすぐ後ろに置く

こうすると、`get_law`・`get_law_range`・`get_toc` の字が、`search_fulltext` の字と一致する。上付き・下付き・数式の字は、この経路では今も XML の位置のまま返っているので変えない。

直す場所は `extractText()` の 1 か所で足りる見込み（`Rt` のノードを見たときに中身で分ける）。`format: "json"` の `data.node`（e-Gov の木をそのまま返す）は変えない。

## 判断が要る点

1. **読みを捨てるか、印を付けて残すか。** 案 A: 捨てる（上の案。`search_fulltext` と字がそろう）。案 B: `幇（ほう）助` のように括弧で残す（読みは分かるが、`search_fulltext` と字がそろわず、もとの条文に無い括弧が増える）。勧める案は A。読みが要る読み手は `format: "json"` の木か e-Gov の画面で見られる
2. **版。** 応答の字が変わるが、フィールドは変えない。不具合の修正として patch（0.21.2）にするか、応答の文が変わるので minor（0.22.0）にするか
3. **仕様の置き場所。** `get_law`・`get_law_range`・`get_toc` の 3 つの spec.md に同じ文を足すか、共通の規則として 1 か所に置いて 3 つから指すか。#124 では `cli_bulk_download` の 034 に書いた

## 関連

- houki-egov-mcp #124（一括ダウンロードの取り込みのルビ。v0.21.1 で対応）。報告の「参考」に、この Issue の症状（`get_law` が `正犯を幇ほう助した者` を返す）が書かれている
- houki-research-skill: 直るまでは `get_law` の文を引用すると読みが混ざる。直した版が出たら、`scripts/mcp-refs.config.json` の版と `docs/NOTES.md` を追随させる
