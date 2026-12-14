<!-- 投稿先: shuji-bonji/houki-egov-mcp。#133 として起票済み（2026-12-14 20:50 JST、ラベル enhancement）。#132 と同じ版に入れる（2026-12-14 JST に shuji が決定） -->

# 取り込みの版が古い DB を引いたとき、search_fulltext の応答で入れ直しを案内する

## 起きていること

取り込みの規則を変えた版（`INGEST_VERSION` を上げた版）に上げても、利用者が `--bulk-download-everything` をやり直すまで、DB の行は前の規則のままです。`search_fulltext` は、その DB をそのまま引いて返します。応答には、取り込みが古いことも、入れ直しのコマンドも出ません。

| 変わったもの | DB に記録があるか | `search_fulltext` の応答 |
| --- | --- | --- |
| `SCHEMA_VERSION`（テーブルの形） | ある（`schema_meta` の `schema_version`） | DB を引かずに `search_law` に切り替え、`note` と `next_actions` で入れ直しを案内する（SPEC-EGOV-SEARCH-FULLTEXT-040） |
| `INGEST_VERSION`（取り込んだ行の作り方） | 無い | 古い取り込みの DB をそのまま引いて返す。応答に違いは出ない |

`INGEST_VERSION` は `contentHashOf()` で `content_hash` に混ぜているだけで、値は DB のどこにも書いていません（main `d31ed1f` の `src/` で使っているのは `src/services/bulk/ingester.ts` の 3 か所）。サーバーは、問い合わせの時点で、DB がどの版の取り込みで作られたかを知ることができません。

## 困ること

- **0.21.1 で実際に起きている。** 0.21.0 以前に作った DB のまま 0.21.1 以降を使うと、`search_fulltext { keyword: "民法 心裡留保" }` は当たりません。当たらない理由と直し方は、README・CHANGELOG・houki-research-skill にしか書いていないので、応答だけを見ている LLM は利用者に案内できません
- **#132 で同じことがもう一度起きる。** #132（前文・附則の別表などの取り込み）は `INGEST_VERSION` を 3 から 4 に上げます。入れ直していない DB では、附則の別表の語が当たらないままになります
- **利用者は版を上げたことに気付かない。** `npx -y @shuji-bonji/houki-egov-mcp@latest` で起動していると、版は自動で上がります。CHANGELOG を読む機会がありません

## 直し方（案）

1. **`schema_meta` に `ingest_version` の行を足す。** `schema_meta` は key と value の表なので、テーブルの形は変わりません。`SCHEMA_VERSION` は上げません
2. **書くのは全件の取り込みだけ。** `--bulk-download-everything` が全件の取り込みを終えたときに、その時点の `INGEST_VERSION` を書きます。`--sync` と `--bulk-download-by-date` は書き換えません（変わった法令しか入れ直さないので、値を上げると、古い行が残ったまま新しい版と記録されるため）
3. **`search_fulltext` は、行が無いか、値が `INGEST_VERSION` より小さいときに案内を添える。** DB は今までどおり引き、`source: "bulk"` で結果を返します。`search_law` には切り替えません（古い取り込みでも大半の条は正しく引けるため）
4. **案内は `note` と `next_actions` で返す。** `next_actions` には、SPEC-EGOV-SEARCH-FULLTEXT-044 と同じ `action: "bulk_download_everything"` を入れます
5. **`--status` にも同じ内容を 1 行出す。**

行が無い DB（0.21.2 までに作った DB）は「古い」と扱うので、この仕組みを入れた版に上げた直後の最初の呼び出しから案内が出ます。

## 判断が要る点

1. **値が `INGEST_VERSION` より大きい DB の扱い。** 新しい houki-egov-mcp で作った DB を古い版で引いたとき。案内を出さずに引くか、「新しい版に更新してください」と添えるか
2. **`--sync` を重ねて全法令が入れ直された場合。** 値は古いままなので、案内が出続けます。全件の取り込みを 1 回実行すれば消えます。これでよいか
3. **0 件のときと、ヒットがあるときで文を変えるか。** 0 件のときは「取り込みが古いために当たらない可能性がある」と書けますが、ヒットがあるときは「結果が欠けている可能性がある」になります
4. **`freshness` にも欄を足すか。** `note` と `next_actions` に加えて、`freshness.ingest_version` のような欄を返すか
5. **案内の文を、一般の利用者に伝わる言い方にする。** `note` は LLM が読み、ほぼそのまま利用者に伝える。「取り込みの版 (3) が古い」ではなく、「この DB は houki-egov-mcp を更新する前に作られたもので、検索に出ない部分がある。次のコマンドを 1 回実行すると検索できるようになる」のように、起きていることとすることを書く。版の数字は `note` の文ではなく別の欄に入れる

## 範囲の外

- `get_law` など、e-Gov 法令 API から取るツールは DB を引かないので、対象にしません
- 版を上げたことを MCP の接続の時点（`initialize`）で知らせる仕組みは、この Issue では扱いません

## 関連

- houki-egov-mcp #132（前文と附則の別表が全文検索の DB に入っていない）。同じ版に入れる
- houki-egov-mcp #124（0.21.1。`INGEST_VERSION` を 2 から 3 に上げた）。利用者から、0.21.1 で入れ直して直ったとの報告あり（2026-12-14 JST、#124 のコメント）
- #124 のコメント（2026-12-14 JST）で、利用者に「#132 を入れる版から、取り込みが古い DB を引いたときに、`search_fulltext` の応答（`note` と `next_actions`）に入れ直しのコマンドを添える」と伝えてある
- houki-research-skill: この仕組みが入ったら、`docs/NOTES.md` の入れ直しの案内を「応答の `note` に従う」に書き換えられる
