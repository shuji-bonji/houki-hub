---
title: "common_law_text — houki-egov-mcp の仕様"
description: "houki-egov-mcp の common_law_text（e-Gov 法令 API から取った条文を文字列にするときの字の扱い）の仕様。目的・入力・処理の流れと、仕様 ID ごとの仕様項目（specs/current から自動生成）"
---

# common_law_text の仕様

<!-- GENERATED FILE — 手で編集しない。本文は houki-egov-mcp の specs/current/common_law_text/spec.md の写し。 -->

::: info
houki-egov-mcp **v0.22.0** の `specs/current/common_law_text/spec.md` から自動生成しました（仕様 ID 2 件・2026-12-17）。手で編集しないでください。再生成は `node scripts/generate-reference.mjs specs` です。
:::

e-Gov 法令 API から取った条文を文字列にするときの字の扱い

最後に仕様が変わったのは v0.21.2 の「`common_law_text` の 001 に、添付の置き場所と、参照の読み取りで直った範囲を書く（egov #127 の続き）」（2026-12-14 承認）です。それまでの経緯は[承認の履歴](#承認の履歴)にあります。

## 利用者と得られる結果

この機能の利用者と、利用者が渡すもの・得られる結果を示します。

- 利用者: MCP クライアント（LLM エージェント）。`get_law`・`get_law_range`・`get_toc`・`verify_citations`・`list_attachments`・`get_attachment`・`get_article_references` の応答を読む

## 扱わないこと

この機能が意図して扱わないことです。

- ルビの読みと傍点を、文字列の応答で返すこと（読みは `get_law` の `format: "json"` の木で見る。[SPEC-EGOV-COMMON-LAW-TEXT-002](#spec-egov-common-law-text-002)）
- 上付き・下付きの字、読みでも傍点でもないルビの字を、本体の字と見分ける印を付けること

## 仕様項目

この機能の仕様項目を、仕様 ID ごとに並べています。見出しは仕様項目を 1 文で表したもので、条件・応答の細部・例は「詳細」を開くと読めます。仕様 ID はそれぞれ受入テストと対応していて、テストの無い ID があると各リポジトリの CI が止まります。

<a id="spec-egov-common-law-text-001"></a>

### SPEC-EGOV-COMMON-LAW-TEXT-001 読みと傍点のルビは文字列に入れず、ルビの付く字は元の位置のまま返す

::: details 詳細
e-Gov 法令 API から取った条文にルビ（`Ruby` の中の `Rt`）があるとき、条文を文字列にして返す応答では、`Rt` の中身を次の 2 つに分けて扱う。ルビの付く字（`Ruby` の中の、`Rt` の外の字）は、どちらのときも元の位置のまま返す。

- **読みと傍点は入れない。** `Rt` の中身が、ひらがな（`ぁ`〜`ゖ`）・カタカナ（`ァ`〜`ヺ`）・長音（`ー`）・`ヽ`・`・` だけでできているとき。空の `Rt` も入れない
- **それ以外は、振られている字のすぐ後ろに、印を付けずに置く。** `Rt` の中身に上の字以外が 1 つでもあるとき（化合物名の肩付きの数字、字の上の線など）

分け方は、ローカル DB に取り込むときの規則（[SPEC-EGOV-CLI-BULK-DOWNLOAD-034](/specs/houki-egov/cli_bulk_download#spec-egov-cli-bulk-download-034)）と同じで、同じ条は `search_fulltext` の `caption`・`snippet` と同じ字になる。

この規則を使う応答は次のとおり。

| ツール | 応答の場所 |
| --- | --- |
| `get_law` | `markdown`（法令名の見出し・条の見出し・条文、目次） |
| `get_law_range` | `markdown`、`articles[].caption`、`range.titles` |
| `get_toc` | `markdown`、`toc[].title`（下の階層も）、`suppl_provisions[]` の見出しと条の見出し |
| `verify_citations` | `results[].article.caption` |
| `list_attachments`・`get_attachment` | `location.title`・`location.related_article`（別表・様式・別図の題と関係条文。条の中の図では条名と条の見出し） |
| `get_article_references` | 参照と委任を読み取る元の文（読みと傍点を除いた文から読み取る） |

例: e-Gov 法令 API の応答と、返す文字列（2026-12-14 JST に確かめた応答の形）。

| 呼び出し | e-Gov の木 | 返す文字列 |
| --- | --- | --- |
| `get_law { law_name: "刑法", article: "62" }` | 見出し `（<Ruby>幇<Rt>ほう</Rt></Ruby>助）`、文 `["正犯を", { tag: "Ruby", children: ["幇", { tag: "Rt", children: ["ほう"] }] }, "助した者は、従犯とする。"]` | `markdown` に `（幇助）` と `正犯を幇助した者は、従犯とする。` |
| `get_law_range { law_name: "刑法", path: "Part1/Chapter11" }` | 同じ | `articles[2].caption` が `（幇助）` |
| `get_toc { law_name: "住宅の品質確保の促進等に関する法律", depth: 1 }` | `第七章　<Ruby>瑕疵<Rt>かし</Rt></Ruby>担保責任` | `toc[6].title` が `第七章　瑕疵担保責任` |
| `verify_citations { citations: [{ law_name: "刑法", article: "62" }] }` | 同じ | `results[0].article.caption` が `（幇助）` |
| `list_attachments { law_name: "泡消火薬剤の技術上の規格を定める省令" }` | `標準発<Ruby>泡<Rt>ぽう</Rt></Ruby>ノズル（第１２条関係）` | `attachments[0].location.related_article` が `標準発泡ノズル（第１２条関係）` |
| `get_article_references { law_name: "防災庁設置法", article: "4", paragraph: 2 }` | `激<Ruby>甚<Rt>じん</Rt></Ruby>災害に対処するための特別の財政援助等に関する法律（昭和三十七年法律第百五十号）第二条第一項` | `kind: "external"`・`law_id: "337AC0000000150"`・`article: "2"`・`paragraph: 1`・`resolved: true` の参照 1 件 |

例: `Rt` の中身ごとの扱い。

| e-Gov の木（XML の形で書いたもの） | 返す文字列 |
| --- | --- |
| `<Ruby>と<Rt>ヽ</Rt></Ruby>畜場法` | `と畜場法` |
| `<Ruby>砒<Rt>ひ</Rt>素</Ruby>` | `砒素` |
| `トリシクロ［三・三・<Ruby>一<Rt>三</Rt></Ruby>・<Ruby>一<Rt>七</Rt></Ruby>］デシ` | `トリシクロ［三・三・一三・一七］デシ` |

v0.21.1 までは、`Rt` の中身をすべて字のすぐ後ろに入れていた（`（幇ほう助）`、`正犯を幇ほう助した者は、従犯とする。`、`第七章　瑕疵かし担保責任`。#127）。`get_article_references` は、法令名にルビのある法令を法令名と法令番号で引用している文で、法令名が読みのために一致せず、法令番号の `第百五十号` と後ろの条を同じ法令の中の参照（`kind: "internal"`）として返していた（e-Gov の全件の zip（2026-12-14 JST）の本則で 84 段落、80 法令。参照先は激甚災害法とその施行令、へき地教育振興法など 6 法令）。
:::

<a id="spec-egov-common-law-text-002"></a>

### SPEC-EGOV-COMMON-LAW-TEXT-002 e-Gov の木をそのまま返す応答には、ルビの読みが残る

::: details 詳細
`get_law` の `format` が `json` のとき、`data.node` は e-Gov 法令 API の木をそのまま返し、`Ruby` と `Rt` のノードを取り除かない。読みと傍点は、この応答で見られる。

例: `get_law { law_name: "刑法", article: "62", paragraph: 1, format: "json" }` の `data.node` の中の `Sentence` の `children` は、`["正犯を", { tag: "Ruby", attr: {}, children: ["幇", { tag: "Rt", attr: {}, children: ["ほう"] }] }, "助した者は、従犯とする。"]`（2026-12-14 15:12 JST に確かめた）。
:::

## 実装する人に向けた情報

ここから下は、この機能を実装する人と、仕様の変更を追う人に向けた節です。使い方を知りたいだけなら、読まなくて構いません。

### 承認の履歴

この機能の仕様が、いつ、どの変更で承認されたかを新しい順に並べています。各リポジトリの `npx spec-ids history common_law_text` と同じ内容です。変更の名前から、変更の理由と前後の振る舞いを書いた文書（GitHub）を開けます。

::: details 承認の履歴（2 件）
| 承認日 | 版 | 変更 | 仕様 PR |
|---|---|---|---|
| 2026-12-14 | v0.21.2 | [`common_law_text` の 001 に、添付の置き場所と、参照の読み取りで直った範囲を書く（egov #127 の続き）](https://github.com/shuji-bonji/houki-egov-mcp/blob/v0.22.0/specs/releases/v0.21.2/20261214-law-text-attachments/proposal.md) | [#130](https://github.com/shuji-bonji/houki-egov-mcp/pull/130) |
| 2026-12-14 | v0.21.2 | [e-Gov 法令 API から取った条文で、読みと傍点のルビを返さない（egov #127）（この機能を新設）](https://github.com/shuji-bonji/houki-egov-mcp/blob/v0.22.0/specs/releases/v0.21.2/20261214-api-text-ruby/proposal.md) | [#128](https://github.com/shuji-bonji/houki-egov-mcp/pull/128) |
:::

## 関連ページ

このページの元になった文書と、あわせて読むページです。

- [houki-egov-mcp の仕様の一覧](/specs/houki-egov/)
- [houki-egov-mcp の解説](/mcp/houki-egov)
- [元の仕様書（GitHub、v0.22.0）](https://github.com/shuji-bonji/houki-egov-mcp/blob/v0.22.0/specs/current/common_law_text/spec.md)
