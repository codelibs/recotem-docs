---
title: BigQuery ソース
description: "Recotem の BigQuery レコメンドデータソース設定。ADC 認証、名前付きパラメータバインド、GA4 events_* からのアイテム抽出パターンを解説します。"
---

# BigQuery ソース

## インストール

```bash
pip install "recotem[bigquery]"
```

このエクストラなしで `recotem train` を実行すると、欠けているパッケージに応じて以下のいずれかのメッセージで終了します:

```
DataSourceError: google-cloud-bigquery is required for BigQuerySource. Install it with: pip install recotem[bigquery]
DataSourceError: db-dtypes is required for BigQuerySource. Install it with: pip install recotem[bigquery]
```

## 認証

Recotem は Application Default Credentials (ADC) を使用します。レシピに認証情報を埋め込みません。`google-cloud-bigquery` クライアント自体が標準の ADC チェーン (`GOOGLE_APPLICATION_CREDENTIALS` → `gcloud` ユーザー認証情報 → メタデータサーバー) を走査します — Recotem はこれらの環境変数を直接参照しません。

ADC のセットアップ方法:

```bash
# Local development
gcloud auth application-default login

# Service account key (not recommended for production)
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json

# GCE / GKE / Cloud Run / Vertex AI
# No action needed. The metadata server provides credentials automatically.
```

`source.project` (レシピフィールド) は BigQuery クライアントの課金プロジェクトとして転送されます。省略した場合、クライアントは ADC のアンビエントプロジェクト (ユーザー認証情報の場合は `gcloud config get project`、またはサービスアカウントのプロジェクト) を使用します。`location` のレシピフィールドはありません — BigQuery はクエリで参照されるデータセットから場所を推定します。

BigQuery データセットに必要な IAM ロール: `roles/bigquery.dataViewer` + プロジェクトへの `roles/bigquery.jobUser`。

Storage Read API (大規模な結果セットに使用) の場合: `roles/bigquery.readSessionUser`。このロールは**任意**です — 取得パスは最初に `create_bqstorage_client=True` を試みます。Storage Read API の失敗は**IAM 形状の失敗** (PermissionDenied / Forbidden / 403) の場合のみ REST へのフォールバックにマッピングされます。クォータエラー、5xx バックエンド失敗、その他の非パーミッションエラーは `DataSourceError` を発生させるため、REST フォールバックによる二重課金が発生しません。`RECOTEM_BQ_REQUIRE_STORAGE_API=1` を設定すると高速パスが必須になります — `google-cloud-bigquery-storage` パッケージと `bigquery.readSessions.create` 権限の両方が必要です。[Storage Read API のフォールバックポリシー](#storage-read-api-のフォールバックポリシー) を参照してください。

Recotem が使用するサービスアカウントに推奨する最小限のロールセット:

| ロール | スコープ |
|--------|---------|
| `roles/bigquery.jobUser` | プロジェクト |
| `roles/bigquery.dataViewer` | クエリ対象のデータセット |
| `roles/bigquery.readSessionUser` | プロジェクト (Storage Read API 用) |

## レシピ設定

```yaml
source:
  type: bigquery
  query: |
    SELECT ...
  query_parameters:        # optional
    key: value
  project: my-gcp-project  # optional; falls back to ADC ambient project
  maximum_bytes_billed: 100000000000  # optional; see Cost and time limits
```

## パラメータバインド

実行間で変動する値には BigQuery 名前付きパラメータ (`@name`) を使用してください。`query` に Python 文字列フォーマットや `${...}` 展開を使用**しないでください** — どちらもサポートされておらず、後者は明示的にブロックされています。

```yaml
source:
  type: bigquery
  query: |
    SELECT user_id, item_id, ts
    FROM `proj.dataset.events`
    WHERE event_date BETWEEN @start_date AND @end_date
      AND event_name = @event_name
  query_parameters:
    start_date: "2026-04-01"
    end_date: "2026-05-07"
    event_name: "purchase"
```

パラメータの型は値の Python 型から推論されます:

| YAML / Python 型 | BigQuery 型 |
|------------------|-------------|
| `bool` (`true` / `false`) | `BOOL` |
| `int` | `INT64` |
| `float` | `FLOAT64` |
| `str` | `STRING` |

`bool` は `int` より先にチェックされます (YAML の `true` が `INT64 1` にならないようにするため)。リスト、dict、`null`、日付、タイムスタンプは**サポートされていません**。パラメータディスパッチャーが実行されるたびに `DataSourceError` が発生します。つまり `recotem validate` (`probe()` 経由) と取得時の両方で発生します。日付は `STRING` としてエンコードし (例: `"2026-04-01"`)、SQL で `PARSE_DATE` でパースするか、SQL で `CURRENT_DATE()` / `DATE_SUB()` を使って日付範囲を計算してください (下記の GA4 の例を参照)。

YAML のクォートは重要です: `lookback_days: 30` は `INT64`、`lookback_days: "30"` は `STRING`。SQL のパラメータ型と不一致の場合、ドライランが `Query parameter '@lookback_days' has type STRING which differs from declared type INT64` のようなメッセージで失敗します。

## ID カラムの型

ID は文字列として照合されます。このソースは、`user_column`、`item_column`、フィーチャーテーブルの `id_column` にある `NUMERIC`、`BIGNUMERIC`、`FLOAT64` の値を整数と同じ表記で書き出すため、キャストは不要です。

| カラム型 | 値 | ID |
|---|---|---|
| `NUMERIC` / `BIGNUMERIC` | 507 | `507` |
| `NUMERIC` / `BIGNUMERIC` | 1.500000000 | `1.5` |
| `FLOAT64` | 533.0 | `533` |
| `FLOAT64` | 1.5 | `1.5` |

::: warning 注意 — これらの ID と結合するテーブル
この表記が適用されるのは `bigquery` ソースだけです。Parquet や SQL の `features.item` / `features.user` テーブル、および Parquet の `item_metadata` ファイルは、引き続き小数型の ID を `507.000000000` (カラムのスケールどおり)、空セルのない浮動小数型の ID を `533.0` と書き出すため、`507` や `533` には一致しません。その表記が書かれた CSV ファイルも同様です。一致する ID が 1 つもないフィーチャーテーブルは拒否され、学習は `feature_axis_error` で中断します。アイテムメタデータは何も通知せずに結合されなくなります。ファイルまたはクエリで、その ID を文字列か整数にしてください。
:::

絶対値が 2^53 以上の `FLOAT64` の ID は、すでに桁が失われています。この値は浮動小数の表記 (`9007199254740992.0`) のままになり、`id_column_precision_lost` がログに記録されます。このような ID はテーブル側で `INT64` か `STRING` として保持してください。

それ以外のカラムは、フィーチャーの値を含めて変換しません。2.1.0 はこれらの ID を `507.000000000` や `533.0` と書き出していました。[アップグレード](../upgrading#bigquery-の-numeric-と-float64-の-id-は整数と同じ表記になる)を参照してください。

## GA4 events_* パターン

GA4 は `events_YYYYMMDD` という名前の日付シャードテーブルを使って BigQuery にエクスポートします。`_TABLE_SUFFIX` を使うと、フルテーブルスキャンなしで日付範囲でフィルタリングできます。

### `item_id` はどこから来るのか

Recotem はクエリが返した DataFrame を読み込み、`schema` で指定したカラムが**そのままの名前で**存在することを前提とします — 正規表現・式・導出カラムを指定するレシピフィールドは**ありません**（`schema` で指定できるのは `user_column`、`item_column`、`time_column`、`time_unit` のみ）。さらに BigQuery ソースは、それらのカラムが結果に含まれているかどうかを**事前検証しません**。したがって抽出や整形はすべて `REGEXP_EXTRACT` などの BigQuery 関数を使って **SQL クエリの中**で行う必要があり、`SELECT` のエイリアスは `schema` で参照する名前と一致させる必要があります。

### 推奨: `page_location` から `item_id` を導出する

`page_location`（ページ URL）は、どの GA4 エクスポートでも `page_view` イベントごとに記録され、**追加のタグ設定や GTM 設定は不要**です。そのため、生のアクセスログだけから「この記事を見た人はこの記事も見ています」型のレコメンダーを構築するのに最も汎用性の高いシグナルになります。最もシンプルで汎用的な選択は、URL の**パス**をアイテムとして使うことです:

```yaml
source:
  type: bigquery
  project: my-project
  query: |
    SELECT
      user_pseudo_id                                                    AS user_id,
      REGEXP_EXTRACT(
        (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'page_location'),
        r'^https?://[^/]+([^?#]*)'                       -- path only; drop host, query, fragment
      )                                                                 AS item_id,
      TIMESTAMP_MICROS(event_timestamp)                                 AS ts
    FROM
      `my-project.analytics_123456789.events_*`
    WHERE
      _TABLE_SUFFIX BETWEEN
        FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY))
        AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
      AND event_name = 'page_view'
```

```yaml
schema:
  user_column: user_id
  item_column: item_id
  time_column: ts
cleansing:
  drop_null_ids: true   # REGEXP_EXTRACT はマッチしないと NULL を返す — その行を除去する
```

これはパラメータバインドなしでローリング 30 日間のウィンドウをカバーし（日付は SQL で計算）、個々のパスを 1 つのアイテムとして扱います。`drop_null_ids` のデフォルトは `true` です。[レシピリファレンス → cleansing](../recipe-reference#cleansing) を参照してください。

URL に**安定した識別子**（商品 / 記事 / コンテンツ ID）が含まれている場合は、その ID だけを抽出することで、スラッグに依存しないより厳密なアイテム空間を得られます。URL 中の無関係な数字（例: `/2026/04/12/` の日付パスにある `2026`）を拾わないよう、区切り文字でマッチさせます:

```sql
-- .../articles/12345-some-title       -> "12345"  (パスセグメント後の数値 ID)
REGEXP_EXTRACT(page_location, r'/articles/(\d+)')

-- .../some-title-(A12B)/              -> "A12B"   (括弧内の 4 文字英数字 ID。
--                                                  全角の （ ） にもマッチ)
REGEXP_EXTRACT(page_location, r'[（(]([0-9A-Z]{4})[）)]')
```

パターンは自分の URL スキームに合わせて調整してください。RE2（BigQuery の正規表現エンジン）は `\d`、文字クラス、全角括弧などの UTF-8 リテラルをサポートします。

### 代替: カスタムイベントパラメータ

専用の識別子をカスタムイベントパラメータとして既に送信している場合（サイト側の GA4 / GTM 設定が必要）は、`event_params` から読み取ります。パラメータの送信方法に合わせて型アクセサ（`value.int_value` / `value.string_value`）を置き換えてください:

```yaml
source:
  type: bigquery
  project: my-project
  query: |
    SELECT
      user_pseudo_id                                                   AS user_id,
      (SELECT value.int_value
         FROM UNNEST(event_params)
        WHERE key = 'article_id')                                      AS item_id,
      TIMESTAMP_MICROS(event_timestamp)                                AS ts
    FROM
      `my-project.analytics_123456789.events_*`
    WHERE
      _TABLE_SUFFIX BETWEEN
        FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY))
        AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
      AND event_name = 'select_content'
      AND (SELECT value.int_value
             FROM UNNEST(event_params)
            WHERE key = 'article_id') IS NOT NULL
```

出力カラムは上記の `page_location` の例と同じように `schema` でマッピングします。

## サービングとレコメンド

`recotem train` が署名済みアーティファクトを書き出したら、`recotem serve` をレシピのディレクトリに向けて起動し、レシピの `:recommend` エンドポイントを呼び出します。`{name}` は YAML のファイル名ではなく、レシピの `name:` キーの値です:

```bash
curl -X POST http://localhost:8080/v1/recipes/{name}:recommend \
     -H "X-API-Key: <plaintext-api-key>" \
     -H "Content-Type: application/json" \
     -d '{"user_id": "<a user value seen during training>", "limit": 10}'
```

- `user_id` は `schema.user_column` でマッピングした値です（GA4 では一般に `user_pseudo_id`）。学習時に出現しなかったユーザーは `404 UNKNOWN_USER` を返します。
- ユーザーなしでアイテム間レコメンドを得るには、既知の `item_id` のリストを `seed_items` に指定して `:recommend-related` を呼び出します。
- `RECOTEM_API_KEYS` を設定しない場合、サーバーはループバック（`127.0.0.1`）にバインドし、認証なしのリクエストを受け付けます。

リクエスト / レスポンスの完全な形式は [Serving API](../serving-api) リファレンスを、API キーの設定は [運用](../operations) ガイドを参照してください。

## コストと時間の上限

### `maximum_bytes_billed`

`source.maximum_bytes_billed` は、学習クエリ 1 回の課金量の上限です。クエリジョブに設定されるため、BigQuery は上限を超えて課金する代わりにクエリを失敗させ、`recotem train` は終了コード 3 で終了します。

```yaml
source:
  type: bigquery
  query: |
    SELECT user_id, item_id, ts FROM `proj.dataset.events`
  maximum_bytes_billed: 100000000000   # ~100 GB
```

- `1` 以上の YAML の整数で指定します。引用符付きの値、小数、`${...}` の展開は拒否されます。
- 上限は実行単位ではなくクエリジョブ単位です。`bigquery` の `features.*.source` は別のクエリを実行し、それぞれに上限を指定します。
- `recotem validate` (課金されないドライラン) はこの上限で失敗せず、推定値が上限を超える場合は[警告します](#recotem-validate-の推定値)。`recotem serve` には影響しません。
- `recipe_hash` に含まれないため、追加や変更で再学習は必要ありません。
- 2.2.0 より古いサーバーはこのキーを含むレシピを拒否します。共有するレシピディレクトリのレシピに追加する前に、`serve` をアップグレードしてください。

### `recotem validate` の推定値

`recotem validate` は、BigQuery のドライランが見積もった各クエリの処理バイト数を、`bigquery` ソース (`source` と `features.*.source`) ごとに 1 行ずつ表示します。推定値がそのソースの `maximum_bytes_billed` を超える場合は警告します。

```
DataSource: probe OK (bigquery) [source]
Estimated bytes processed: 12.3 GiB (13207024435 bytes) [source]
WARNING: the estimate is over source.maximum_bytes_billed (953.7 MiB (1000000000 bytes)); BigQuery is likely to refuse this query during `recotem train` [source]
```

警告は終了コードを変えません。BigQuery が推定値を返さない場合、行は `Estimated bytes processed: not reported by BigQuery` になります。

### `RECOTEM_BQ_TIMEOUT_SECONDS`

`500` や `rateLimitExceeded` が続くと、BigQuery クライアントライブラリは 10 分以上リトライすることがあり、`train` や `validate` はその間待ち続けます。この環境変数を設定すると、ジョブの投入、クエリの実行、REST の結果 1 ページごとの待ちに上限がかかります。

```bash
export RECOTEM_BQ_TIMEOUT_SECONDS=600
```

指定した場合だけ有効です。未設定、`0`、負の値ならライブラリの期限のままで、最大値は `86400` です。有効な間は、失敗したジョブは再投入されません。

実行全体の厳密な上限ではありません。

- クライアントライブラリはクエリ結果の 1 回のリクエストにつき少なくとも 120 秒待つため、これより小さい値は守られないことがあります。
- Storage Read API のダウンロードは独自の期限を持ちます。
- 時間切れになったクエリは**キャンセルされません**。`train` は終了コード 3 で終了し、ジョブは完了するかキャンセルするまで BigQuery で実行され続けます。コストを抑えるには `maximum_bytes_billed` を使ってください。

## エラーと終了コード

| エラー | 終了コード | メッセージパターン |
|--------|-----------|------------------|
| ADC 認証情報が見つからない | 3 | `DataSourceError: Could not obtain credentials. Run 'gcloud auth application-default login' or set GOOGLE_APPLICATION_CREDENTIALS.` |
| データセットへのアクセス拒否 | 3 | `DataSourceError: Access Denied: Dataset my-project:analytics_123456789` |
| クエリ構文エラー | 3 | `DataSourceError: Syntax error: ...` |
| `maximum_bytes_billed` の超過 | 3 | `DataSourceError: BigQuery query ... failed: ...` と BigQuery が返す理由 |
| クエリ実行中の `RECOTEM_BQ_TIMEOUT_SECONDS` 超過 | 3 | `DataSourceError: BigQuery query execution failed: not finished within RECOTEM_BQ_TIMEOUT_SECONDS=<n>; the job was not cancelled` |
| `schema` のカラムがクエリ結果に存在しない | 3 | `DataSourceError: schema column(s) [...] not found in the fetched data for recipe '<name>'; available columns: [...]`。BigQuery ソース自体はカラムを検証せず、この検査は取得後に行われます。 |
| エクストラ未インストール | 3 | `DataSourceError: google-cloud-bigquery is required for BigQuerySource`（または `db-dtypes is required for BigQuerySource`） |

すべての BigQuery 例外は `DataSourceError` にラップされて終了コード 3 になります。BigQuery の完全なエラーメッセージは stderr の JSON 行に含まれます。

## Storage Read API のフォールバックポリシー

Recotem は大規模な結果セットの効率化のために、まず BigQuery Storage Read API (`create_bqstorage_client=True`) を試みます。これは**結果のダウンロードのみ**に適用されます — 実行に失敗したクエリはこの段階に到達しません。

高速パスが利用できなくなる要因は 2 つあります:

1. **`google-cloud-bigquery-storage` がインストールされていない。** Recotem はエラーを待つのではなく依存関係の有無を自分で確認します。`google-cloud-bigquery` はエラーを送出しないためです — `UserWarning` を出して REST でダウンロードします。厳格モードでない場合、これは暗黙的な (ログには残る) フォールバックになります (`bigquery_storage_fallback`)。
2. **ダウンロード自体が失敗した。** その場合の REST へのフォールバックは**選択的**であり、無条件ではありません:
   - **IAM 形状の失敗** (PermissionDenied / Forbidden / HTTP 403): Storage Read API は暗黙的にスキップされ、REST パスが使用されます。`roles/bigquery.readSessionUser` が付与されていない一般的なケースをカバーします。
   - **その他のすべての失敗** (クォータ超過、5xx バックエンドエラー、ネットワークタイムアウトなど): REST フォールバックを試みることなく即座に `DataSourceError` が発生します。これにより、クォータ超過の Storage Read API 呼び出しが REST でリトライされることによる二重課金を防ぎます。

Storage Read API を必須とし、上記**両方**の暗黙的な経路を無効化するには:

```bash
export RECOTEM_BQ_REQUIRE_STORAGE_API=1
```

この変数が真の値 (`1`、`true`、`yes`、`on`) の場合:

- `google-cloud-bigquery-storage` が未インストールであれば、インストールすべきエクストラを示す `DataSourceError` が発生します。これは**クエリを送信する前**に検査されるため、厳格モードの設定ミスによるコストは発生しません — スキャンは課金されません。
- Storage Read API の**ダウンロード**失敗は、REST へのフォールバックの代わりに `DataSourceError` を発生させます。

厳格モードが制御するのは**ダウンロードのトランスポートのみ**です。クエリ実行の失敗の報告方法は変わりません: `RECOTEM_BQ_REQUIRE_STORAGE_API=1` の下でも SQL の誤りは `BigQuery query execution failed: 400 Syntax error: ...` のままであり、`readSessions` に関する助言にはなりません。

サービスアカウントが `bigquery.readSessions.create` を保持することが期待され、強制的に検証したい場合にこの設定を使用してください。

## 備考

- `recotem validate recipes/my_recipe.yaml` は学習開始前に ADC 認証をプローブし、クエリを BigQuery のドライランジョブ (`use_query_cache=False`) として送信します。ドライランジョブは課金されず、クエリを実行しません。ドライランは `query_parameters` の型も検証します — 不正な型は取得時ではなくここで表面化します。
- ドライランの推定バイト数は [`recotem validate` が表示します](#recotem-validate-の推定値)。[`source.maximum_bytes_billed`](#コストと時間の上限) を指定しなければ、暴走クエリはプロジェクトの BigQuery クォータによってのみ制限されます。
- クエリ結果は利用可能な場合に Storage Read API 経由でストリーミングされます。非常に大きな結果セット (> 1,000 万行) は Recotem に渡す前にデータウェアハウスで事前集約してください。
- `GOOGLE_*` および `GCP_*` 環境変数はレシピの `${...}` 展開からブラックリストされています (大文字小文字を区別しない)。クラウド認証情報はレシピファイルではなく ADC から提供する必要があります。`source.query` と `source.query_parameters` は変数名に関わらず `${...}` 展開から無条件に除外されます。
