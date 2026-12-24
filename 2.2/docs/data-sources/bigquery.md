---
title: BigQuery Source
description: "Configure the Recotem BigQuery recommendation data source to train models directly from BigQuery tables or queries using Application Default Credentials."
---

# BigQuery Source

## Install

```bash
pip install "recotem[bigquery]"
```

Without this extra, `recotem train` exits with one of these (depending on which package is missing):

```
DataSourceError: google-cloud-bigquery is required for BigQuerySource. Install it with: pip install recotem[bigquery]
DataSourceError: db-dtypes is required for BigQuerySource. Install it with: pip install recotem[bigquery]
```

## Authentication

Recotem uses Application Default Credentials (ADC). No credentials are embedded in recipes. The `google-cloud-bigquery` client itself walks the standard ADC chain (`GOOGLE_APPLICATION_CREDENTIALS` → `gcloud` user creds → metadata server) — Recotem does not consult any of these env vars directly.

Set up ADC with one of:

```bash
# Local development
gcloud auth application-default login

# Service account key (not recommended for production)
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json

# GCE / GKE / Cloud Run / Vertex AI
# No action needed. The metadata server provides credentials automatically.
```

`source.project` (recipe field) is forwarded as the BigQuery client's billing project. When omitted, the client uses the ADC ambient project (`gcloud config get project` for user creds, or the service account's project). There is no recipe field for `location` — BigQuery infers location from the dataset referenced in the query.

Required IAM role on the BigQuery dataset: `roles/bigquery.dataViewer` + `roles/bigquery.jobUser` on the project.

For the Storage Read API (used for large result sets): `roles/bigquery.readSessionUser`. This role is **optional** — the fetch path tries `create_bqstorage_client=True` first. Storage Read API failures map to fallback **only for IAM-shape failures** (PermissionDenied / Forbidden / 403); quota errors, 5xx backend failures, and other non-permission errors raise `DataSourceError` so REST fallback does not double-bill. Set `RECOTEM_BQ_REQUIRE_STORAGE_API=1` to require the fast path — it needs both the `google-cloud-bigquery-storage` package and the `bigquery.readSessions.create` permission. See [Storage Read API fallback policy](#storage-read-api-fallback-policy).

Recommended minimum set for a service account used by Recotem:

| Role | Scope |
|------|-------|
| `roles/bigquery.jobUser` | Project |
| `roles/bigquery.dataViewer` | Dataset(s) queried |
| `roles/bigquery.readSessionUser` | Project (for Storage Read API) |

## Recipe configuration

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

## Parameter binding

Use BigQuery named parameters (`@name`) for any value that varies between runs. Do **not** use Python string formatting or `${...}` expansion in `query` — neither is supported and the latter is explicitly blocked.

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

Parameter types are inferred from the Python type of the value:

| YAML / Python type | BigQuery type |
|--------------------|---------------|
| `bool` (`true` / `false`) | `BOOL` |
| `int` | `INT64` |
| `float` | `FLOAT64` |
| `str` | `STRING` |

`bool` is checked before `int` (so YAML `true` does not become `INT64 1`). Lists, dicts, `null`, dates, and timestamps are **not** supported and raise `DataSourceError` whenever the parameter dispatcher runs — that means both at `recotem validate` (via `probe()`) and at fetch time. Encode dates as `STRING` (e.g. `"2026-04-01"`) and parse them in SQL with `PARSE_DATE`, or compute date ranges in SQL via `CURRENT_DATE()` / `DATE_SUB()` (see the GA4 example below).

YAML quoting matters: `lookback_days: 30` is `INT64`, `lookback_days: "30"` is `STRING`. Mismatching the SQL parameter type fails the dry-run with a `Query parameter '@lookback_days' has type STRING which differs from declared type INT64`-style message.

## ID column types

IDs are matched as text. This source writes `NUMERIC`, `BIGNUMERIC` and `FLOAT64` values in `user_column`, `item_column` and a feature table's `id_column` the way it writes integers, so no cast is needed:

| Column type | Value | ID |
|---|---|---|
| `NUMERIC` / `BIGNUMERIC` | 507 | `507` |
| `NUMERIC` / `BIGNUMERIC` | 1.500000000 | `1.5` |
| `FLOAT64` | 533.0 | `533` |
| `FLOAT64` | 1.5 | `1.5` |

::: warning Tables joined to these ids
This spelling applies to the `bigquery` source only. A Parquet or SQL `features.item` / `features.user` table, or a Parquet `item_metadata` file, still writes decimal ids as `507.000000000` (at the column's scale) and float ids without blanks as `533.0`, which do not match `507` or `533`; neither does a CSV file holding that text. A feature table with no matching id is refused: training aborts with `feature_axis_error`. Item metadata silently stops joining. Make those ids strings or integers in the file or query.
:::

A `FLOAT64` id of 2^53 or more in magnitude has already lost digits. It keeps its float spelling (`9007199254740992.0`) and the run logs `id_column_precision_lost`; keep such ids as `INT64` or `STRING` in the table.

Other columns, feature values included, are not converted. 2.1.0 wrote these ids as `507.000000000` and `533.0`; see [Upgrading](../upgrading#bigquery-numeric-and-float64-ids-are-written-like-integers).

## GA4 events_* pattern

GA4 exports to BigQuery using date-sharded tables named `events_YYYYMMDD`. Use `_TABLE_SUFFIX` to filter by date range without a full table scan.

### Where `item_id` comes from

Recotem reads the DataFrame returned by your query and expects the columns named in `schema` to exist **verbatim** — there is **no recipe-level field for regex, expressions, or derived columns** (`schema` accepts only `user_column`, `item_column`, `time_column`, `time_unit`). The BigQuery source also does **not** pre-validate that those columns are present in the result. Any extraction or reshaping must therefore happen **inside the SQL query** using BigQuery functions such as `REGEXP_EXTRACT`, and the `SELECT` aliases must match the names you reference in `schema`.

### Recommended: derive `item_id` from `page_location`

`page_location` (the page URL) is recorded on every `page_view` event in any GA4 export with **no extra tagging or GTM configuration**, which makes it the most portable signal for building a "users who viewed this also viewed…" recommender straight from raw access logs. The simplest, fully general choice is to use the URL **path** as the item:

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
  drop_null_ids: true   # REGEXP_EXTRACT returns NULL on no match — drop those rows
```

This covers a rolling 30-day window with no parameter binding (dates are computed in SQL) and treats each distinct path as one item. `drop_null_ids` defaults to `true`; see [Recipe Reference → cleansing](../recipe-reference#cleansing).

If your URLs embed a **stable identifier** (product / article / content ID) you can extract just that ID for a tighter, slug-independent item space. Match on a delimiter so unrelated digits in the URL (e.g. the `2026` in a `/2026/04/12/` date path) are not picked up:

```sql
-- .../articles/12345-some-title       -> "12345"  (numeric ID after a path segment)
REGEXP_EXTRACT(page_location, r'/articles/(\d+)')

-- .../some-title-(A12B)/              -> "A12B"   (4-char alphanumeric ID in parentheses;
--                                                  also matches full-width （ ）)
REGEXP_EXTRACT(page_location, r'[（(]([0-9A-Z]{4})[）)]')
```

Adapt the pattern to your own URL scheme. RE2 (BigQuery's regex engine) supports `\d`, character classes, and UTF-8 literals such as full-width parentheses.

### Alternative: a custom event parameter

If you already emit a dedicated identifier as a custom event parameter (this requires GA4 / GTM configuration on the site), read it from `event_params` instead. Replace the type accessor (`value.int_value` / `value.string_value`) to match how the parameter was sent:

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

Map the output columns in `schema` exactly as in the `page_location` example above.

## Serving and recommending

Once `recotem train` has written a signed artifact, point `recotem serve` at a directory of recipes and call the recipe's `:recommend` endpoint. `{name}` is the value of the recipe's `name:` key, not the YAML filename:

```bash
curl -X POST http://localhost:8080/v1/recipes/{name}:recommend \
     -H "X-API-Key: <plaintext-api-key>" \
     -H "Content-Type: application/json" \
     -d '{"user_id": "<a user value seen during training>", "limit": 10}'
```

- `user_id` is whatever you mapped in `schema.user_column` (for GA4 this is commonly `user_pseudo_id`). A user not seen during training returns `404 UNKNOWN_USER`.
- To get item-to-item recommendations without a user, call `:recommend-related` with a `seed_items` list of known `item_id` values.
- Without `RECOTEM_API_KEYS` configured the server binds to loopback (`127.0.0.1`) and accepts unauthenticated requests.

See the [Serving API](../serving-api) reference for full request/response shapes and the [Operations](../operations) guide for API-key configuration.

## Cost and time limits

### `maximum_bytes_billed`

`source.maximum_bytes_billed` caps what one training query may bill. It is set on the query job, so BigQuery fails the query instead of billing more than the limit, and `recotem train` exits 3.

```yaml
source:
  type: bigquery
  query: |
    SELECT user_id, item_id, ts FROM `proj.dataset.events`
  maximum_bytes_billed: 100000000000   # ~100 GB
```

- Write it as a YAML integer, `1` or more. A quoted value, a float or a `${...}` expansion is rejected.
- The limit is per query job, not per run. A `features.*.source` of type `bigquery` runs its own query and takes its own limit.
- `recotem validate` (a dry run, not billed) does not fail on it; it [warns](#estimate-from-recotem-validate) when the estimate is over. `recotem serve` is not affected.
- It is left out of `recipe_hash`, so adding or changing it needs no retrain.
- A server older than 2.2.0 rejects a recipe that carries it. Upgrade `serve` before adding it to a recipe in a shared recipes directory.

### Estimate from `recotem validate`

`recotem validate` prints how many bytes BigQuery's dry run expects each query to process, one line per `bigquery` source (`source` and `features.*.source`), and warns when the estimate is over that source's `maximum_bytes_billed`:

```
DataSource: probe OK (bigquery) [source]
Estimated bytes processed: 12.3 GiB (13207024435 bytes) [source]
WARNING: the estimate is over source.maximum_bytes_billed (953.7 MiB (1000000000 bytes)); BigQuery is likely to refuse this query during `recotem train` [source]
```

The warning does not change the exit code. If BigQuery returns no estimate, the line reads `Estimated bytes processed: not reported by BigQuery`.

### `RECOTEM_BQ_TIMEOUT_SECONDS`

Against a persistent `500` or `rateLimitExceeded`, the BigQuery client library can retry for 10 minutes or more, and `train` or `validate` waits with it. Set this environment variable to bound job submission, query execution and each REST result page:

```bash
export RECOTEM_BQ_TIMEOUT_SECONDS=600
```

It is opt-in: unset, `0` or a negative value leaves the library's deadlines in force, and the maximum is `86400`. While it is in effect, a failed job is not resubmitted.

It is not a hard upper bound on the run:

- The client library waits at least 120 seconds on each request for query results, so a smaller value may not be honoured.
- The Storage Read API download keeps its own deadlines.
- A query that runs out of time is **not cancelled**. `train` exits 3, and the job keeps running in BigQuery until it finishes or you cancel it. Use `maximum_bytes_billed` to bound cost.

## Errors and exit codes

| Error | Exit | Message pattern |
|-------|------|----------------|
| ADC credentials not found | 3 | `DataSourceError: Could not obtain credentials. Run 'gcloud auth application-default login' or set GOOGLE_APPLICATION_CREDENTIALS.` |
| Permission denied on dataset | 3 | `DataSourceError: Access Denied: Dataset my-project:analytics_123456789` |
| Query syntax error | 3 | `DataSourceError: Syntax error: ...` |
| `maximum_bytes_billed` exceeded | 3 | `DataSourceError: BigQuery query ... failed: ...` with BigQuery's reason |
| `RECOTEM_BQ_TIMEOUT_SECONDS` exceeded while the query runs | 3 | `DataSourceError: BigQuery query execution failed: not finished within RECOTEM_BQ_TIMEOUT_SECONDS=<n>; the job was not cancelled` |
| `schema` column missing from query result | 3 | `DataSourceError: schema column(s) [...] not found in the fetched data for recipe '<name>'; available columns: [...]`. The BigQuery source does not validate columns itself; the check runs after the fetch. |
| Extra not installed | 3 | `DataSourceError: google-cloud-bigquery is required for BigQuerySource` (or `db-dtypes is required for BigQuerySource`) |

All BigQuery exceptions are wrapped in `DataSourceError` and produce exit 3. The full BigQuery error message is included in the stderr JSON line.

## Storage Read API fallback policy

Recotem tries the BigQuery Storage Read API (`create_bqstorage_client=True`) first for efficiency with large result sets. This applies to the **result download only** — a query that fails to execute never reaches this stage.

Two things can make the fast path unavailable:

1. **`google-cloud-bigquery-storage` is not installed.** Recotem checks for the dependency itself rather than waiting for an error, because `google-cloud-bigquery` does not raise one: it emits a `UserWarning` and downloads over REST. Without strict mode this is a silent, logged fallback (`bigquery_storage_fallback`).
2. **The download itself fails.** The fallback to REST is then **selective**, not unconditional:
   - **IAM-shape failures** (PermissionDenied / Forbidden / HTTP 403): the Storage Read API is silently skipped and the REST path is used instead. This covers the common case where `roles/bigquery.readSessionUser` is not granted.
   - **All other failures** (quota exceeded, 5xx backend errors, network timeouts, etc.): `DataSourceError` is raised immediately without attempting the REST fallback. This prevents a quota-exceeded Storage Read API call from silently double-billing by retrying over REST.

To require the Storage Read API and disable **both** silent paths, set:

```bash
export RECOTEM_BQ_REQUIRE_STORAGE_API=1
```

When this variable is truthy (`1`, `true`, `yes`, `on`):

- A missing `google-cloud-bigquery-storage` raises `DataSourceError` naming the extra to install. This is checked **before the query is submitted**, so a misconfigured strict-mode run costs nothing — no scan is billed.
- A Storage Read API **download** failure raises `DataSourceError` instead of falling back to REST.

Strict mode governs the **download transport only**. It never changes how a query-execution failure is reported: a SQL typo under `RECOTEM_BQ_REQUIRE_STORAGE_API=1` is still `BigQuery query execution failed: 400 Syntax error: ...`, not `readSessions` advice.

Use this setting when the service account is expected to hold `bigquery.readSessions.create` and you want hard enforcement.

## Notes

- `recotem validate recipes/my_recipe.yaml` probes ADC authentication and submits the query as a BigQuery dry-run job (`use_query_cache=False`) before any training starts. Dry-run jobs are not billed and do not execute the query. The dry-run also validates `query_parameters` types — invalid types surface here rather than at fetch.
- The dry run's byte estimate is [printed by `recotem validate`](#estimate-from-recotem-validate). Without [`source.maximum_bytes_billed`](#cost-and-time-limits), a runaway query is bounded only by your project's BigQuery quotas.
- Query results are streamed via the Storage Read API when available. Very large result sets (> 10 M rows) should be pre-aggregated in your data warehouse before handing off to Recotem.
- `GOOGLE_*` and `GCP_*` env vars are blacklisted from recipe `${...}` expansion (case-insensitive). Cloud credentials must come from ADC, not from the recipe file. `source.query` and `source.query_parameters` are unconditionally exempt from `${...}` expansion regardless of variable name.
