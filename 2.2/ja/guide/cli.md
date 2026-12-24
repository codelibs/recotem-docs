---
title: CLI リファレンス
description: Recotem の全 7 コマンド、フラグ、および使用例。
---

# CLI リファレンス

Recotem は 7 つのコマンドを提供します。各コマンドは独立したプロセスとして動作し、スケジューラや CI システムが利用できる明確な終了コードを返します。オプションの全一覧は `recotem <command> --help` でいつでも確認できます。

---

## `recotem init`

ヘッダー行を持つローカルのユーザー×アイテムのインタラクション CSV から、最初のレシピを書き出します。ファイルを読んでカラムと設定を選ぶため、書き出したレシピは編集せずに `recotem train` で実行できます。

```bash
recotem init <interactions.csv> [flags]
```

| フラグ | デフォルト | 説明 |
|---|---|---|
| `--user-column <name>` | 自動検出 | ユーザー ID のカラム。 |
| `--item-column <name>` | 自動検出 | アイテム ID のカラム。 |
| `--time-column <name>` | 自動検出 (任意) | タイムスタンプのカラム。 |
| `--output <path>` | `recipe.yaml` | 書き出すレシピファイル。`.yaml` で終わる必要があります。 |
| `--force` | false | 既存のレシピファイルを上書きします。 |

カラムのフラグを指定しない場合、大文字小文字と記号を無視してカラム名を照合します (`UserID` は `user_id` に一致します)。

- **ユーザー:** `user_id`、`user`、`uid`、`customer_id`、`visitor_id`、`member_id`
- **アイテム:** `item_id`、`item`、`iid`、`product_id`、`movie_id`、`content_id`、`article_id`
- **時刻:** `timestamp`、`time`、`datetime`、`date`、`ts`、`created_at`、`event_time`、`event_timestamp`

ユーザーとアイテムは、一致するカラムがちょうど 1 つ必要です。時刻カラムは、一致が 0 件または複数の場合は使いません。

レシピ名は CSV のファイル名から決まります。`IALS`、`CosineKNN`、`TopPop` を 20 トライアル探索し、カットオフ 20 (アイテム数がそれより少なければアイテム数) の `ndcg` で評価します。分割は時刻カラムがあれば `time_user`、なければ `random` で、各ユーザーのアイテムの 0.2 をホールドアウトします (5 種類以上のアイテムを持つユーザーがいない場合は割合を上げます)。数値のタイムスタンプには `time_unit` を設定し、モデルは `./artifacts/<name>.recotem` に書き出します。

CSV のパスは指定したとおりに書き込まれます。相対パスは `recotem train` を実行するディレクトリを基準に解決されるため、以降の手順は同じディレクトリで実行してください。

**例:**

```bash
recotem init purchases.csv
# Wrote recipe.yaml (name: purchases)
#   user column: user_id
#   item column: item_id
#   time column: timestamp (unit: s)
#
# Next, from this directory:
#   recotem keygen --type signing
#   export RECOTEM_SIGNING_KEYS=...  # the env_entry line keygen prints
#   recotem validate recipe.yaml
#   recotem train recipe.yaml
#   recotem serve --recipes .
#
# Guide: https://recotem.org/2.2/guide/
```

終了コード: 入力ファイルがない、1 つのカラムを 2 つの役割に指定した、レシピに書けないパスやカラム名 (`${`、またはパス中の `::`) は **2**。データを使えない場合 (ファイルを読めない、ユーザーまたはアイテムのカラムを選べない、指定したカラムがない、2 種類以上のアイテムを持つユーザーがいない、`--time-column` を解釈できない) は **3**。`--output` が `.yaml` で終わらない、入力ファイルと同じ、`--force` なしで既に存在する、または書き込めない場合は **8**。

---

## `recotem train`

データを取得し、ハイパーパラメータ探索を実行して最良のモデルを学習し、署名付きアーティファクトを書き出します。

```bash
recotem train <recipe.yaml> [flags]
```

**主なフラグ:**

| フラグ | デフォルト | 説明 |
|---|---|---|
| `--no-lock` | false | レシピごとのファイルロックをスキップします。別の手段で並行ライターが発生しないことを保証できる場合のみ安全です。 |
| `--fail-on-busy` | false | ロックが別プロセスに保持されている場合、デフォルト (スキップして終了コード 0) の代わりに終了コード 6 で即座に終了します。非ゼロの終了を「別の場所で再試行」と解釈するオーケストレータで有用です。 |
| `--lock-timeout <seconds>` | `0.0` | ロック取得を失敗とみなすまでの待機時間。`0.0` = ノンブロッキング、`-1` = 無期限に待機。 |
| `-q` / `--quiet` | false | Optuna のトライアルごとの出力を抑制します。大きな探索予算でのログ量を削減します。 |
| `-v` / `--verbose` | false | 各トライアルのハイパーパラメータ値を出力します。デバッグに有用ですが、本番環境では使用しないでください。 |
| `--run-id <id>` | ランダム | この学習実行の安定した識別子。同じ ID を再利用すると、永続的な Optuna スタディを再開できます (レシピに `training.storage_path` が必要)。 |
| `--env-var KEY=VALUE` | — | シェルにエクスポートせずにレシピ変数展開用の `RECOTEM_RECIPE_*` 値を注入します。繰り返し指定可能です。 |
| `--dev-allow-unsigned` | false | HMAC 署名をスキップします。`RECOTEM_ENV=development` と付属フラグ `--i-understand-this-loads-arbitrary-code` が必要です。ローカル開発以外では絶対に使用しないでください。 |

**例:**

```bash
recotem train recipes/news_articles.yaml --quiet --fail-on-busy
```

---

## `recotem serve`

ディレクトリ内のすべての `*.yaml` レシピを読み込み、新しいアーティファクトが現れるとモデルをホットスワップする FastAPI 予測サーバーを起動します。

```bash
recotem serve --recipes <directory> [flags]
```

**主なフラグ:**

| フラグ | デフォルト | 説明 |
|---|---|---|
| `--recipes <dir>` | (必須) | `*.yaml` レシピファイルが含まれるディレクトリ。 |
| `--port` / `-p <port>` | `8080` (または `RECOTEM_PORT`) | バインドするポート。 |
| `--host` / `-H <host>` | `127.0.0.1` (または `RECOTEM_HOST`) | バインドするホスト。Docker や Kubernetes 内では `0.0.0.0` に設定します。 |
| `--insecure-no-auth` | false | API キー認証を無効にします。`RECOTEM_ENV` が `development`、`dev`、または `test` に設定されている必要があります。 |
| `--dev-allow-unsigned` | false | アーティファクトの読み込み時に HMAC 検証をスキップします。`RECOTEM_ENV=development` と付属フラグ `--i-understand-this-loads-arbitrary-code` が必要です。制御されたローカルテスト以外では絶対に使用しないでください。 |

**例:**

```bash
recotem serve --recipes ./recipes/ --port 8080
```

`--port` / `-p` と `--host` / `-H` は、その 1 回の実行に限って `RECOTEM_PORT` と `RECOTEM_HOST` を上書きします。環境変数を書き換えずに、1 回分だけバインド先を変えられます。

::: warning 注意 — ループバック強制はフラグより優先されます
`RECOTEM_API_KEYS` が未設定で `--insecure-no-auth` も指定されていない場合、何を渡してもバインドホストは `127.0.0.1` に戻されます (`--host 0.0.0.0` を含む)。サーバーは起動を拒否せず、要求されたホストを記録する `host_forced_to_loopback` 警告を出したうえでループバックにバインドします。設定したポートでコンテナや Pod に到達できない場合は、ネットワークを調べる前にこの警告を確認してください。実際のインターフェースにバインドするには API キーを設定してください ([インストール](/2.2/ja/guide/installation#api-キー)を参照)。
:::

サーバーは `RECOTEM_WATCH_INTERVAL` 秒ごと (デフォルト 5 秒) に新しいアーティファクトをポーリングします。`recotem train` が新しいアーティファクトを書き出すと、サーバーが読み込んで更新済みモデルの配信を開始します。再起動は不要です。

---

## `recotem inspect`

モデルのペイロードを読み込まずにアーティファクトのヘッダーを読み取り検証します。破損の可能性があるファイルに対して安全に実行できます。HMAC チェックとサイズチェックはデシリアライズより前に実行されます。

```bash
recotem inspect <artifact-path-or-uri>
```

ローカルパスと fsspec URI の両方に対応しています。

```bash
recotem inspect ./artifacts/my_model.recotem
recotem inspect s3://my-bucket/artifacts/my_model.recotem
recotem inspect gs://my-bucket/artifacts/my_model.recotem
recotem inspect az://my-container/artifacts/my_model.recotem
recotem inspect https://host/artifacts/my_model.recotem
```

成功すると `HMAC: OK  (kid=<kid>)` に続いてヘッダー JSON が出力されます。ヘッダーにはレシピ名、最良アルゴリズム、最良スコア、学習日時、データ統計が含まれます。

`RECOTEM_SIGNING_KEYS` の設定が必要です。鍵が設定されておらず `--dev-allow-unsigned` が渡されていない場合、コマンドは終了コード 8 (設定エラー) で終了します。

---

## `recotem validate`

レシピファイルをスキーマに対して検証し、データソースの基本的な接続確認を行います。高速な事前チェックで、データセット全体のダウンロードや学習の実行は行いません。

```bash
recotem validate <recipe.yaml>
```

実行内容:

1. YAML を解析してすべてのフィールドをレシピスキーマに対してチェックします。
2. データソースプラグインをインスタンス化します (`recotem[bigquery]` などのエクストラが欠落している場合に検出されます)。
3. ソースのオプションの `probe()` メソッドを実行します。
   - **ローカル / オブジェクトストレージパス** (`file`、`s3://`、`gs://`、`az://`) — ファイルの存在を確認します。
   - **HTTP / HTTPS パス** — SSRF ホスト公開チェックを実行します (バイト上限、リダイレクトスキームポリシー、`sha256` 検証はフェッチ時に発動します)。
   - **BigQuery** — ADC、プロジェクトアクセス、SQL/パラメータ構文を検証する無料のドライランクエリを実行し、クエリが処理する[推定バイト数](/2.2/ja/docs/data-sources/bigquery#recotem-validate-の推定値)を表示します。`source.maximum_bytes_billed` を超える場合は警告します。
   - **SQL** — 接続を開いて軽微な疎通確認クエリを実行します。

::: tip ヒント — 全体が読み込まれるのは `item_metadata` だけです
`source` と `features.*.source` は到達性と宣言されたカラムについてプローブされるだけです。BigQuery のスキャンは課金され、大きな CSV は時間がかかるからです。`item_metadata:` だけが例外で、`validate` は**全体を読み込みます**。アイテムメタデータは `train` が一切触れないサービング時の結合だからです。そのため、壊れたメタデータブロックは `validate` も `train` も通過してしまい (どちらも終了コード 0、アーティファクトは署名済み)、`serve` の起動時にレシピが `loaded: false` で登録されて初めて表面化します。メタデータファイルはインタラクションではなくカタログのサイズであり、読み込みは `RECOTEM_MAX_DOWNLOAD_BYTES` で上限が設けられているため、コストは制限されています。
:::

**例:**

```bash
recotem validate recipes/news_articles.yaml
# Recipe 'news_articles': schema OK
# Algorithms: OK (IALSRecommender, CosineKNNRecommender, TopPopRecommender)
# Optuna storage: OK (in-memory, no resume)
# DataSource: probe OK (csv) [source]
# Schema columns: OK (csv) [source]
# Validation passed.
```

検証に失敗した場合、終了コードで何が問題かがわかります。レシピスキーマ・環境変数・パススキームのエラーは **2**、データソースエラーは **3**、未知のアルゴリズム名は **4**、開けない `training.storage_path` (サポートされないダイアレクト、またはエクストラ未インストールのドライバ) は **8** です。[終了コード](/2.2/ja/docs/exit-codes)を参照してください。

---

## `recotem schema`

レシピモデルの JSON Schema を標準出力に出力します。JSON Schema に対応したエディタ (VS Code、JetBrains IDE など) での自動補完とインライン検証を有効にするために使用します。

```bash
recotem schema > recipe-schema.json
```

`*.yaml` ファイルを `recipe-schema.json` に対して検証するようにエディタを設定するか、YAML Language Server に向けてください。出力されるスキーマには、登録されているすべてのデータソース種別 (CSV、Parquet、BigQuery、およびインストール済みプラグイン) が含まれます。

---

## `recotem keygen`

署名鍵または API キーを生成し、キー ID、平文、すぐに使える環境変数エントリを出力します。

```bash
recotem keygen --type signing --kid <name>
recotem keygen --type api     --kid <name>
```

| フラグ | デフォルト | 説明 |
|---|---|---|
| `--type` | `signing` | HMAC アーティファクト鍵の場合は `signing`、クライアント認証鍵の場合は `api`。 |
| `--kid <name>` | 自動生成 (UUID プレフィックス) | 鍵の短い識別子。構造化ログ (サーバーアクセスログには認証済みリクエストごとに対応する `kid` が含まれます)、`/v1/health/details` のレシピごとの `kid` フィールド、および鍵ローテーション手順で使用されます。 |

平文は一度だけ表示されます。すぐにシークレットマネージャーに保存してください。後から復元する方法はありません。紛失した場合は新しい鍵を生成してください。

**例:**

```bash
recotem keygen --type signing --kid prod-2026-q2
# kid=prod-2026-q2
# plaintext=<64 文字の hex>
# fingerprint=<8 文字の hex>  # サーバーログと照合できます。設定には使いません
# env_entry=RECOTEM_SIGNING_KEYS=prod-2026-q2:<64 文字の hex>
```

---

## 終了コード

すべてのコマンドは一貫した終了コードを返します。ログ出力を解析する代わりに、CI パイプライン、cron スクリプト、Kubernetes の再起動ロジックでこれらを利用してください。

| コード | 意味 |
|---|---|
| 0 | 成功 |
| 1 | 予期しないエラー (バグまたは環境の問題) |
| 2 | レシピエラー (不正な YAML、スキーマ違反、無効な環境変数) |
| 3 | データソースエラー (CSV フォーマットエラー、列の欠損、BigQuery アクセス拒否) |
| 4 | 学習エラー (全トライアルの失敗、データが最小閾値を下回る) |
| 5 | アーティファクトエラー (ファイル破損、HMAC 検証の失敗) |
| 6 | ロック競合 (`--fail-on-busy` が設定されておりロックが保持されている) |
| 7 | HTTP フェッチエラー (SSRF ガードによる拒否、タイムアウト、sha256 不一致、バイト上限超過) |
| 8 | 設定エラー (署名鍵の欠落、不正な環境変数) |

典型的な原因を含む完全な終了コードリファレンスについては [終了コード](/2.2/ja/docs/exit-codes) を参照してください。
