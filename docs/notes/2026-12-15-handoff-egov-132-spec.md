# houki-egov-mcp #132・#133 の作業の引き継ぎ（2026-12-15 JST）

houki-egov-mcp #132（前文と附則の別表などの取り込み）と #133（入れ直しの案内）の、測定と仕様の差分の草案までを進めた会話から、次の作業を新しい会話に移すための文書です。実測の記録は `2026-12-14-egov-ruby-checks.md` の「#132 の判断のための実測」にあり、この文書は、移した時点の状態、残っていること、ほかの作業との関係、新しい会話の最初に渡す文だけを書きます。

前の引き継ぎ（`2026-12-14-handoff-egov-132.md`）の「作業の決まりごと」は、今も同じです。

## 移した時点の状態（2026-12-15 11:25 JST）

| リポジトリ | 版 | main | 手元の作業ツリー | main に入っていないもの |
| --- | --- | --- | --- | --- |
| houki-egov-mcp | 0.21.2 | `d31ed1f`（origin と同じ） | **`chore/sync-version`（`f663c4b`）を開いている** | 下の 3 本のブランチ（どれも push していない） |
| houki-nta-mcp | 0.28.0 | `5425cd3`（origin と同じ） | main | `specs/changes/20261215-canary-cdn-blocked/`（#167。保留中） |
| houki-hub | — | `98741be`（origin と同じ）の上に、この文書のコミット | main | — |
| houki-research-skill | 0.21.4 | 確かめていない | — | — |
| houki-abbreviations | 0.7.1 | 確かめていない | — | — |

houki-egov-mcp の手元のブランチ（3 本とも main `d31ed1f` から切ってある）:

| ブランチ | コミット | 内容 | 誰の作業か |
| --- | --- | --- | --- |
| `spec/20261214-ingest-preamble-appendix` | `8b8d91e`（2026-12-16 JST に main `508d6be` の上へ載せ直した。載せ直す前は `1258bfa`） | #132 の取り込みと検索、#133 の仕様の差分の草案 | この引き継ぎの対象 |
| `spec/20261214-read-preamble-suppl-appendix` | `0263efd`（2026-12-16 JST に main `508d6be` の上へ載せ直した。載せ直す前は `c9b4099`） | #132 の取得のツールの仕様の差分の草案 | この引き継ぎの対象 |
| `chore/sync-version` | `f663c4b` | `npm version` で `server.json` と `plugin.json` の版もそろえる仕組み | **別の会話の作業**（houki-nta-mcp #167 の版上げで起きたずれの再発防止） |

houki-egov-mcp で開いている Issue は #132・#133・#134 の 3 件。PR は開いていない。

## 前の会話で終わったこと

- #132 の判断のための測定（DB の大きさと時間、`get_law_range` の実測、並びの違いの原因の分類）
- #133（入れ直しの案内）と #134（並びの違い）の起票
- shuji が #124 に、入れ直しがもう一度要ることと、応答で案内するようにすることを返信（issuecomment-7695571171）
- 仕様の差分の草案 2 本（上の表）。`spec-ids check` は両方とも通った。`pr-scope` の指摘は、承認日と PR 番号の空欄だけ

## shuji の決定（2026-12-14 JST）

- 取り込む範囲は全部（前文・附則の別表・附則の様式・別記の書式・付録・附則の付録）
- 前文と附則の別表を、取得のツール（`get_toc`・`get_law`・`get_law_range`）でも同じ版で読めるようにする
- 入れ直しの案内（#133）を #132 と同じ版に入れる
- 並びの違い（#134）は #132 の版では直さず、仕様の「できないこと」に書く。その後に直す
- 利用者に届く文では「版」という語を使わない（一般の利用者に伝わらないため）
- 測定結果は #132 に投稿せず、houki-hub の `docs/notes` に残す

## shuji の決定（2026-12-16 JST）

下の「1. 草案の判断」の 1〜6 と、「進め方の判断」の A・B、proposal.md の「人が判断すること」の残り（承認日のほか）を、**すべて勧める案のとおり**に決めた。2 本の草案の proposal.md に反映済み（`1258bfa`・`c9b4099`）。

- 判断 6（本則の別表を返すツール）は Issue に起こす。下書きは `docs/notes/issues-2026-12-16-egov-main-appendix/`（未投稿）
- 実装 PR は 2 本（取り込みと検索 → 取得のツール）。0.22.0 は 2 本とも入ってから公開する
- 仕様 PR は `d31ed1f` からそのまま開き、`chore/sync-version` は 0.22.0 の版上げまでに main に入れる
- 同じ日の 23:05 JST に、shuji が `chore/sync-version` を #135 として先に main へ入れた（`508d6be`。CHANGELOG は `[Unreleased]` に足しただけで、版上げ・タグ・公開はしていない）。草案の 2 本は `508d6be` の上へ載せ直した（中身は同じ）。`[Unreleased]` の #135 の行は 0.22.0 の CHANGELOG に入る
- 同じ日の 23:19 JST までに、仕様 PR 2 本を shuji がマージした。#136（`20261214-ingest-preamble-appendix`）と #137（`20261214-read-preamble-suppl-appendix`）。houki-egov-mcp の main は `09fa6f2`。2 本の差分は `specs/changes/` にあり、承認済み
- 次は実装 PR 1 本目（取り込みと検索。`INGEST_VERSION` を 4 にし、`Closes #133`）。ただし、この 2 本の草案を直した会話（Steward）では Coder を起動しない（`AGENTS.md`）。受入テスト（Test Designer）と実装（Coder）は、それぞれ新しい会話で始める

## 残っていること

### 1. 草案の判断（shuji）

2026-12-16 JST にすべて決定済み（上の「shuji の決定（2026-12-16 JST）」）。以下は判断を求めたときの記録:

| # | 点 | 草案の形 | 別の案 |
| --- | --- | --- | --- |
| 1 | 前文の指し方 | `get_law { article: "前文" }`（検索のヒットの値をそのまま渡せる） | `preamble: true` の引数を足す |
| 2 | 附則の別表の指し方 | `get_law { suppl_index, appendix }`。`appendix` は `suppl_index` と一緒のときだけ | `article: "別表1"` のように文字列で受ける（題と番号を取り違えやすいので草案では採らなかった） |
| 3 | `get_law_range` に別表の本文を入れるか | 入れる。条が上限で打ち切られたときは入れず、入り切らない別表は `get_law` を案内 | 一覧だけを返す |
| 4 | 案内の文に時間を書くか | 「10 分ほどかかります」と書く | 書かない |
| 5 | `--sync` の終わりにも `[WARN]` を出すか | 出さない（`--status` だけ） | CLI-SYNC に 1 件足す |
| 6 | 本則の別表の本文を返すツールが無い件 | この差分に入れていない。Issue にも起こしていない | Issue に起こす |

判断 6 の補足: #132 の後は、本文を取るツールが無い行が増える。CLI-BULK-DOWNLOAD-038 で本則の書式（全件の zip で 1,092 件）と付録（8 件）も `別表(<n>)` として DB に入り、`search_fulltext` では当たるが、今の本則の別表と同じく `get_toc`・`get_law`・`get_law_range` のどれでも本文を取れない（ingest の proposal.md の「この差分の外で見つけたこと」に 2026-12-16 JST に足した）。

ほかの点（附則の別表の番号の振り方、`ingest` のキー、`range.truncated` に別表類を含めないこと、`ARTICLE_NOT_FOUND` を使うことなど）も proposal.md に書いてある。「人が判断すること」は 2 本で合わせて 23 項目あり、上の 6 点と、shuji の決定済みの点と、承認日のほかは、勧める案が書いてあるだけで返事をもらっていない。

**勧める: 上の 6 点のほかは、勧める案で承認とする。** 新しい会話で 23 項目を 1 つずつ確かめ直さずに済む。下の「新しい会話の最初に渡す文」の 7 で決める（shuji の判断待ち）。

2026-12-16 JST に直したこと（決定済みの点に合わせただけで、判断は要らない）:

- `--status` の `[WARN]`（SPEC-EGOV-CLI-STATUS-015）が `（取り込みの版: <DB の値>、今の版: 4）` を含んでいて、「利用者に届く文では『版』を使わない」という決定に反していた。この括弧を除いた（`spec/20261214-ingest-preamble-appendix` の `b8501c2`）。`search_fulltext` の `note`（SEARCH-FULLTEXT-045）は、もとから「版」を使っていない

### 2. 仕様 PR から公開まで

`AGENTS.md` の進め方のとおり。草案の 2 本は別々の仕様 PR にする。

```mermaid
flowchart TD
  A["草案の判断を反映する（Steward）"] --> B["shuji が署名して push、仕様 PR を 2 本開く"]
  B --> C["shuji が front matter に approved と pr を書いてマージ"]
  C --> D["受入テストを書く（Test Designer）"]
  D --> E["実装する（Coder）。INGEST_VERSION を 4 にする"]
  E --> F["全件で 0.21.2 と比べ、足した行のほかに変わった行が無いことを確かめる"]
  F --> G["specs/current/ へ取り込み、specs/releases/v0.22.0/ へ移す（Publisher）"]
  G --> H["0.22.0 を公開。houki-research-skill と houki-hub を追随"]
  H --> I["shuji の DB を --bulk-download-everything で入れ直し、#124 の利用者に #132 で知らせる"]
```

- Steward と Coder と Auditor は同じ会話で起動しない（`AGENTS.md`）。草案の直しと、実装は、会話を分ける
- 版は 0.22.0（minor）。`INGEST_VERSION` を 3 から 4 に上げる。DB のスキーマの版（3）は変えない
- `Closes #133` は取り込みと検索の実装 PR、`Closes #132` は 2 本とも入った実装 PR に書く
- Test Designer と Publisher を起動する会話の決まりは `AGENTS.md` に無い。**勧める: Test Designer は Coder と別の会話にする**（`AGENTS.md` の係の表で、Test Designer は「実装を見て期待値を足すこと」をしない係のため）。Publisher は実装 PR の会話で行ってよい

#### 進め方の判断（2026-12-16 JST に勧める案で決定）

| # | 点 | 勧める案 | 別の案 |
| --- | --- | --- | --- |
| A | 実装 PR を何本にするか | **2 本。** 取り込みと検索の実装 PR（`INGEST_VERSION` を 4 にする。`Closes #133`）を先に、取得のツールの実装 PR（`Closes #132`）を後に入れる。0.22.0 は 2 本とも main に入ってから公開する。2 本の仕様の差分が独立していて（取り込み側は「この差分だけを先に実装しても動く」と書いてある）、レビューの単位が小さくなるため | 1 本にまとめる（`Closes #132`・`Closes #133` を同じ PR に書く） |
| B | `chore/sync-version` と仕様 PR のどちらを先に入れるか | **仕様 PR は `d31ed1f` からそのまま開いてよい。`chore/sync-version` は、0.22.0 の版上げ（実装 PR の最後）までに main に入れる。** 仕様 PR は `specs/changes/` だけを変えるので `chore/sync-version` とぶつからない。0.22.0 の版上げは `npm version` で行う前提なので、その前に `chore/sync-version` が要る | `chore/sync-version` を先に main に入れ、草案の 2 本を載せ直してから仕様 PR を開く |

上の図の E（実装する）は、A を 2 本にするなら、取り込みと検索 → 取得のツールの順に 2 回になる。

### 3. その後

- #134（並びの違い）を直す。もう一度 `INGEST_VERSION` を上げることになるが、#133 が入った後なので応答で案内できる

## ほかの作業との関係（配慮する点）

別の会話で、houki-nta-mcp #167（Canary が国税庁サイトの 403 で落ちる件）の対応が進み、houki-nta-mcp と houki-hub が更新されている。#132 の作業はどちらにも直接は関わらないが、次の点に気を付ける。

**houki-egov-mcp**

- 手元の作業ツリーは `chore/sync-version` を開いたままになっている。**ブランチを切り替える前に `git status` で未コミットの変更が無いことを確かめ、作業が終わったら元のブランチに戻す**（2026-12-15 11:20 JST の時点では未コミットの変更は無い）
- `chore/sync-version` は main にまだ入っていない。入った後は、草案の 2 本のブランチを新しい main に載せ直す（草案は `specs/changes/` だけを変えるので、ぶつからない見込み）
- `chore/sync-version` が入ると、`npm version` が `server.json` と `.claude-plugin/plugin.json` の版もそろえ、タグも付ける。**0.22.0 の版上げは `npm version` で行い、手で `git tag` しない**。CI の lint が版のずれを確かめる
- `chore/sync-version` のブランチの中身は、この引き継ぎの作業では変えない

**houki-nta-mcp**

- #132 の作業では変更しない。`specs/changes/20261215-canary-cdn-blocked/` は #167 の差分で、取り込みが済んでいない。触らない
- #167 は保留中（2026-12-15 11:17 JST）。国税庁サイトへの取得を増やさない方針なので、**houki-nta-mcp の Canary や health-check を手で実行しない**。houki-nta-dev の MCP ツールを確認のために繰り返し呼ぶこともしない

**houki-hub**

- main には、この会話のコミット（`259db8f`）の後に、別の会話のコミット（`03ad401`・`98741be`。houki-research 0.21.4 と houki-nta-mcp 0.28.0 への追随）が入っている。**houki-hub で作業する前に `git pull` 相当の確認をし、`stack.json`・`site/`・`scripts/reference-examples/` を別の会話の変更の上から書き換えない**
- 0.22.0 の追随で `scripts/generate-stack.mjs` や `scripts/generate-reference.mjs` を回すと、houki-nta-mcp の分も作り直される。egov の分だけを変えたいときは、差分を見てからコミットする
- `docs/notes/` への追記は main に直接入れてよい（今までどおり）

**共通**

- アプリを起動し直した後は、git を使う前に houki-hub の削除の許可を取り直す（houki-egov-mcp と houki-nta-mcp は houki-hub の `mcp/` の下にある）
- 読むだけのときは `git --no-optional-locks` を使う
- VM で git の commit をするときは、`GIT_AUTHOR_*`・`GIT_COMMITTER_*` に直前のコミットの作者を渡し、署名はしない（署名と push は shuji）

## 確かめていない点

- 全件を入れた DB どうしで比べた、取り込みの前後の大きさと時間（Mac での実行）。足す行だけの DB では 49.1 MB、取り込みは VM で約 6 秒増
- 0.21.2 までに作った DB を、新しい版の `search_fulltext` で実際に引いたときの応答
- 草案の例の応答（XML と今の整形の規則から組み立てた見込み）
- `at` を付けたときの e-Gov の応答に、前文と附則の別表が同じ形で入っているか
- 草案の新しい番号を `npx spec-ids next` で取ること（`specs/` と `src/` の最大の番号の次にした）
- houki-research-skill と houki-abbreviations の、今の main の状態

## 新しい会話の最初に渡す文

2026-12-16 JST に 1〜9 はすべて勧める案に決まり、2 本の草案に反映した。次は shuji の署名・push と仕様 PR 2 本なので、この文は使わない（判断を求めたときの記録として残す）。

```text
houki-egov-mcp #132・#133 の仕様の差分の草案の続きを進めます。
https://github.com/shuji-bonji/houki-egov-mcp/issues/132
https://github.com/shuji-bonji/houki-egov-mcp/issues/133

引き継ぎは houki-hub の docs/notes/2026-12-15-handoff-egov-132-spec.md、
実測の記録は docs/notes/2026-12-14-egov-ruby-checks.md にあります。先に読んでください。
特に、引き継ぎの「ほかの作業との関係（配慮する点）」を守ってください
（houki-egov-mcp は chore/sync-version を開いたまま、houki-nta-mcp は #167 が保留中）。

草案は houki-egov-mcp の 2 本のブランチにあります（push していません）。
- spec/20261214-ingest-preamble-appendix
- spec/20261214-read-preamble-suppl-appendix

草案の判断:
1. 前文の指し方: 【article: "前文" でよい / preamble: true にする】
2. 附則の別表の指し方（suppl_index と appendix）: 【よい / 直す点: 】
3. get_law_range に別表の本文を入れる: 【よい / 一覧だけにする】
4. 案内の文の「10 分ほどかかります」: 【書く / 書かない】
5. --sync の終わりの [WARN]: 【入れない / 入れる】
6. 本則の別表を返すツールが無い件（#132 の後は本則の書式・付録も同じになる）: 【Issue に起こす / 起こさない】
7. proposal.md の「人が判断すること」のうち、上の 1〜6 のほか: 【勧める案で承認 / 個別に確かめる】
8. 実装 PR の本数: 【2 本（取り込みと検索 → 取得のツール） / 1 本】
9. chore/sync-version の順: 【仕様 PR は d31ed1f から開き、版上げまでに chore/sync-version を入れる / chore/sync-version を先に入れて草案を載せ直す】

まず、この判断を 2 本の草案に反映してください。
反映した後、私が署名して push し、仕様 PR を開きます。
```
