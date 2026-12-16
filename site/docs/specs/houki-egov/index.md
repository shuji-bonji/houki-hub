---
title: "houki-egov-mcp の仕様"
description: "houki-egov-mcp の全 21 機能の仕様の一覧（specs/current から自動生成）"
---

# houki-egov-mcp の仕様

<!-- GENERATED FILE — 手で編集しない。houki-egov-mcp の specs/current/ から生成。 -->

::: info
houki-egov-mcp **v0.22.1** の `specs/current/` から自動生成しました（21 機能・仕様 ID 579 件・2026-12-17）。手で編集しないでください。再生成は `node scripts/generate-reference.mjs specs` です。
:::

houki-egov-mcp が何をするかを、機能ごとに 1 ページで説明します。全体の使い方は[解説](/mcp/houki-egov)に、引数の一覧は[リファレンス](/reference/mcp/houki-egov/)にあります。

## ツール

MCP クライアント（Claude などの LLM）から呼ぶツールです。

| 機能 | 内容 | 仕様 ID |
|---|---|---|
| [`explain_law_type`](/specs/houki-egov/explain_law_type) | 法令種別の制定主体・階層・拘束力を解説する | 22 |
| [`get_article_references`](/specs/houki-egov/get_article_references) | 条文本文が引用している参照と委任を取り出す | 52 |
| [`get_attachment`](/specs/houki-egov/get_attachment) | 添付ファイル 1 件か、まとめた zip の URL を返し、求められたら保存する | 31 |
| [`get_law`](/specs/houki-egov/get_law) | 法令の条・項・号を 1 つ取得する。条を省くと目次を返す | 46 |
| [`get_law_file`](/specs/houki-egov/get_law_file) | 法令本文を 1 つのファイルで取る URL を返し、求められたら保存する | 23 |
| [`get_law_range`](/specs/houki-egov/get_law_range) | 編・章・節、または附則 1 本を範囲にして、条を本文ごと返す | 37 |
| [`get_law_revisions`](/specs/houki-egov/get_law_revisions) | 法令の改正履歴を取得する | 18 |
| [`get_related_laws`](/specs/houki-egov/get_related_laws) | 法令名の規則で施行令・施行規則、または親の法律を引く | 20 |
| [`get_toc`](/specs/houki-egov/get_toc) | 法令の目次を、本則と附則に分けて返す | 31 |
| [`list_attachments`](/specs/houki-egov/list_attachments) | 法令の添付ファイルの一覧を返す | 25 |
| [`resolve_abbreviation`](/specs/houki-egov/resolve_abbreviation) | 略称から略称辞書のエントリを引く | 13 |
| [`search_fulltext`](/specs/houki-egov/search_fulltext) | 法令の条文本文をキーワードで横断検索する | 43 |
| [`search_law`](/specs/houki-egov/search_law) | 法令をタイトルのキーワード・略称で検索する | 18 |
| [`verify_citations`](/specs/houki-egov/verify_citations) | 法令の引用のリストをまとめて実在確認する | 48 |

## 共通の規則

複数のツールに共通する規則（エラー応答の形や検索語の扱いなど）です。

| 機能 | 内容 | 仕様 ID |
|---|---|---|
| [`common_errors`](/specs/houki-egov/common_errors) | 全ツールに共通するエラー応答の形と引数の検査、ツールの登録 | 33 |
| [`common_law_text`](/specs/houki-egov/common_law_text) | e-Gov 法令 API から取った条文を文字列にするときの字の扱い | 2 |

## ローカル DB

ローカル DB の置き場所・版・中身を決める仕様です。

| 機能 | 内容 | 仕様 ID |
|---|---|---|
| [`db_schema`](/specs/houki-egov/db_schema) | 全文検索に使うローカル SQLite DB の置き場所とテーブル | 29 |

## コマンドライン

コマンドラインから実行する機能（DB への投入や状態の確認など）です。

| 機能 | 内容 | 仕様 ID |
|---|---|---|
| [`cli_bulk_download`](/specs/houki-egov/cli_bulk_download) | e-Gov の一括ダウンロードの zip を取得してローカル DB に取り込む | 40 |
| [`cli_entry`](/specs/houki-egov/cli_entry) | `houki-egov-mcp` コマンドの起動と引数の振り分け | 12 |
| [`cli_status`](/specs/houki-egov/cli_status) | ローカル DB の同期の状態と件数を表示する | 15 |
| [`cli_sync`](/specs/houki-egov/cli_sync) | 全件取り込み済みのローカル DB を日次差分で最新化する | 21 |
