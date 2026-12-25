---
title: SQL ソース
description: "Recotem の SQL データソース設定。SQLAlchemy 2 経由で PostgreSQL / MySQL / SQLite に接続し、DSN 注入、読み取り専用の強制、SSRF ガードを解説します。"
---

# SQL ソース

`sql` ソースは [SQLAlchemy 2](https://www.sqlalchemy.org/) 経由でリレーショナルデータベースから直接 Recotem の学習を実行できるようにします。対応するダイアレクトは PostgreSQL、MySQL/MariaDB、SQLite です。それ以外のダイアレクトはサポートされておらず、学習時に `DataSourceError` が発生します。

クラウドを使わないウォークスルーは recotem リポジトリの `examples/sql-sqlite/` を参照してください。

## インストール

```bash
pip install "recotem[postgres]"   # PostgreSQL (psycopg 経由)
pip install "recotem[mysql]"      # MySQL / MariaDB (PyMySQL 経由)
pip install "recotem[sqlite]"     # SQLite (stdlib — 追加ドライバ不要)
```

これらのエクストラなしで `recotem train` を実行すると、以下のメッセージで終了します:

```
DataSourceError: sqlalchemy is required for SQLSource. Install one of: recotem[postgres], recotem[mysql], recotem[sqlite].
```

## DSN の注入 (環境変数経由)

DSN がレシピに書き込まれることはありません。レシピには環境変数名のみを記述し、Recotem は学習時にその変数から DSN を読み取ります。

```bash
export RECOTEM_RECIPE_DB_DSN="postgresql+psycopg://user:pass@host:5432/db?sslmode=require"
uv run recotem train recipes/my_recipe.yaml
```

変数名は `^RECOTEM_RECIPE_[A-Z0-9_]+$` に一致する必要があります。それ以外のプレフィックスはレシピロード時に拒否されます (`RecipeError`、終了コード 2)。

## レシピ設定

```yaml
source:
  type: sql
  dsn_env: RECOTEM_RECIPE_DB_DSN
  query: |
    SELECT user_id, product_id, purchased_at
    FROM orders
    WHERE purchased_at >= :since
      AND status = 'paid'
  query_parameters:
    since: "2026-04-01"
  connect_timeout_seconds: 10
  statement_timeout_seconds: 300
```

| フィールド | 必須 | デフォルト | 備考 |
|------------|------|-----------|------|
| `dsn_env` | yes | — | DSN を保持する環境変数の名前。`^RECOTEM_RECIPE_[A-Z0-9_]+$` に一致する必要があります。DSN 自体がレシピに書き込まれることはありません。 |
| `query` | yes | — | 生の SQL。変数名に関わらず `${...}` 展開は**決して**行われません (SQL インジェクションの防止)。 |
| `query_parameters` | no | `{}` | SQLAlchemy の `text().bindparams(...)` 経由でバインドされます。`${...}` 展開は**決して**行われません — 値は書いたとおりに使われます。 |
| `connect_timeout_seconds` | no | `10` | 有効範囲 `[1, 60]`。範囲外は `ValidationError`。PG/MySQL では `connect_timeout`、SQLite では `timeout` として渡されます。 |
| `statement_timeout_seconds` | no | `300` | 有効範囲 `[1, 1800]`。ダイアレクト別の詳細は [ステートメントタイムアウト](#ステートメントタイムアウト) を参照してください。 |

## DSN の例

| ダイアレクト | DSN |
|--------------|-----|
| PostgreSQL | `postgresql+psycopg://user:pass@host:5432/db?sslmode=require` |
| MySQL | `mysql+pymysql://user:pass@host:3306/db?ssl_ca=/path/to/ca.pem` |
| MariaDB | `mariadb+pymysql://user:pass@host:3306/db?ssl_ca=/path/to/ca.pem` — `mysql+pymysql://` も同じサーバーに到達します |
| SQLite (ファイル) | `sqlite:///absolute/path/to/file.db` |
| SQLite (読み取り専用) | `sqlite:///file:absolute/path/to/file.db?mode=ro&uri=true` |

上の MySQL / MariaDB の行は、`/path/to/ca.pem` が**自分で**サーバー証明書を発行した CA であり、その証明書が DSN の接続先ホストを名指ししていることを前提にしています。サーバーが自分で生成した証明書をそのまま提示している場合、`ssl_ca` だけでは足りません。[サーバー自身の証明書で TLS を有効にする](#サーバー自身の証明書で-tls-を有効にする)を参照してください。

**`+driver` サフィックスは必須であり、飾りではありません。** 素のスキームは
SQLAlchemy のデフォルト DBAPI を選びますが、SQLite を除くすべてのダイアレクトで
そのデフォルトは recotem がインストールしないドライバです: `postgresql://` は
`psycopg2` にルーティングされ (エクストラが入れるのは psycopg v3)、`mysql://` /
`mariadb://` は `mysqldb` にルーティングされます (エクストラが入れるのは
PyMySQL)。recotem はこうした DSN を接続前に拒否し、ドライバ名と正しい綴りを
示します。`postgres://` は無条件に拒否されます — SQLAlchemy 2.x がこのダイアレクト
エイリアスを削除したため、どんなサフィックスでも救済できません。

SQLAlchemy 2.1 ではこの既定の 1 つが変わり、素の `postgresql://` は psycopg v3
を選ぶため受け付けられます。2.0 と 2.1 のどちらでも動くように、引き続き
`postgresql+psycopg://` と書いてください。

## パラメータバインド

実行間で変動する値には SQLAlchemy の名前付きバインドパラメータ (`:name`) を使用してください。`query` に Python の文字列フォーマットや `${...}` 展開を使用**しないでください** — 後者は SQL インジェクションを防ぐために明示的にブロックされています。

```yaml
source:
  type: sql
  dsn_env: RECOTEM_RECIPE_DB_DSN
  query: |
    SELECT user_id, item_id, ts
    FROM events
    WHERE ts >= :since
      AND event_type = :event_type
  query_parameters:
    since: "2026-04-01"
    event_type: purchase
```

パラメータ値は SQLAlchemy の `text().bindparams(...)` でバインドされます。対応する型は `str`、`int`、`float`、`bool` です。

::: warning `query_parameters` の値はテンプレートではなくリテラルです
`${RECOTEM_RECIPE_*}` 展開は `query` と同様に `query_parameters` の内部でも抑制されます — どちらのキーもローダーの no-expand リストに載っており、ネストの深さを問いません。`since: ${RECOTEM_RECIPE_SINCE}` と書いたレシピは、リテラル文字列 `${RECOTEM_RECIPE_SINCE}` をパラメータ値としてバインドします。環境変数が読まれることはありません。

その結果は必ずしも目に見える形では現れません。テキスト型の日付カラムに対して `ts >= '${RECOTEM_RECIPE_SINCE}'` はすべての行で真になり (`$` はすべての数字より前にソートされます)、実行はテーブル全体を読み込んだうえで終了コード **0** を返します — 全履歴で学習してしまったことに気づけません。比較を `<=` にすると今度は 1 行も一致せず、`DataSourceError: source 'sql' returned no rows` (終了コード 3) になります。

実行ごとに動かしたい期間は SQL 側で表現してください — `WHERE ts >= CURRENT_DATE - INTERVAL '90 days'` (PostgreSQL)、`WHERE ts >= CURRENT_DATE - INTERVAL 90 DAY` (MySQL / MariaDB)、`WHERE ts >= date('now', '-90 days')` (SQLite) — または `recotem train` を呼ぶ前にテンプレートからレシピを生成してください。`${RECOTEM_RECIPE_*}` は `source.path`、`output.path`、`item_metadata.path` では**展開されます**。展開されないのは `query`、`query_parameters`、`dsn_env` だけです。
:::

### PostgreSQL の日付型カラム

上の `WHERE ts >= :since` のように、`str` のパラメータを `date`、`timestamp`、`timestamptz` のカラムと比較できます。レシピの値は引用符で囲んでください。引用符なしの `2026-04-01` は YAML の日付になり、パラメータの型として対応していません。

SQLAlchemy は `str` を `VARCHAR` として送りますが、PostgreSQL はこれらの型との比較を受け付けません (SQLSTATE `42883`、`COALESCE` / `CASE` の中では `42804`)。どちらかのエラーが返ると、Recotem は文字列パラメータの型をサーバーに任せてクエリをもう一度だけ実行し、`sql_query_retry_untyped_parameters` を記録します。1 回目で成功するクエリには影響しません。2.2.0 より前はこうした比較が失敗し、`CAST(:since AS timestamp)` のようなキャストが必要でした。

## ID カラムの型

ID は文字列として照合されます。浮動小数型や `NUMERIC` / `DECIMAL` のカラムに入った整数値は整数と同じ表記 (`507.0` ではなく `507`) になるため、キャストは不要です。[数値の ID](../recipe-reference#数値の-id) を参照してください。

## 読み取り専用の強制

DB ユーザーには対象テーブルに対する `SELECT` 権限のみを付与してください。Recotem は多層防御として、クエリ実行前にセッションレベルの読み取り専用コマンドも発行します:

| ダイアレクト | ステートメント |
|--------------|--------------|
| PostgreSQL | `SET TRANSACTION READ ONLY` |
| MySQL | `SET SESSION TRANSACTION READ ONLY` |
| MariaDB | `SET SESSION TRANSACTION READ ONLY` + `SET SESSION max_statement_time = <seconds>` |
| SQLite | `PRAGMA query_only = ON` |

このコマンドが失敗した場合 (権限不足、または SQLite で pragma が設定できない場合)、学習は `DataSourceError` で中断します。**暗黙的にスキップされることはありません**。最終的な信頼境界は依然として GRANT モデルにあります — セッションフラグのみに依存しないでください。

## ステートメントタイムアウト

| ダイアレクト | 実装 |
|--------------|------|
| PostgreSQL | `SET LOCAL statement_timeout = <ms>` |
| MySQL | `SET SESSION MAX_EXECUTION_TIME = <ms>` |
| MariaDB | `SET SESSION max_statement_time = <seconds>` (MySQL と単位・変数名が異なる) |
| SQLite | 強制されない。`sql_statement_timeout_unsupported_on_sqlite` 構造化警告を出力。 |

PostgreSQL、MySQL、MariaDB ではタイムアウト設定が失敗すると学習が `DataSourceError` で中断します。SQLite にはサーバーサイドのタイムアウトプリミティブがないため、このダイアレクトでは文書化された安全制御が機能しないことをオペレーターに知らせるために警告が出力されます。

## TLS 推奨事項

本番環境では TLS を強く推奨します。PostgreSQL では `sslmode=require` (またはより厳しい `verify-ca` / `verify-full`。これらは追加で `sslrootcert=` を必要とします) を必ず設定してください。MySQL/MariaDB では `ssl_ca=/path/to/ca.pem` (またはシステムの CA ストアで検証する `ssl_verify_cert=true`) を設定してください。どちらもコピーする前に[サーバー自身の証明書で TLS を有効にする](#サーバー自身の証明書で-tls-を有効にする)を読んでください。自分が管理する CA から証明書を発行していないサーバーに対しては、厳しい綴りのほうが失敗します。**`?ssl=true` は使用できない綴りです** — PyMySQL の `ssl` 接続パラメータはマッピングか `ssl.SSLContext` を取り、文字列は受け付けません。SQLAlchemy は URL のクエリ値を書かれたままの文字列として渡すため、空でないスカラーの `ssl=` はソケットを開く前にドライバー内部で `AttributeError: 'str' object has no attribute 'get'` となって失敗します。代わりに `ssl_*` の個別オプションキーを使用してください。Recotem 2.1.0 はこの形の DSN を事前に終了コード 3 で拒否し、裸の `AttributeError` がオペレーターに届く代わりにパラメータと修正方法を示します。Recotem は TLS を強制しませんが、DSN が TLS を*強制していない*場合に init 時に `sql_dsn_tls_not_configured` 構造化警告を出力します:

- PostgreSQL: `sslmode` が未設定、または `disable` / `allow` / `prefer` に設定されている。
- MySQL/MariaDB: `ssl*` クエリパラメータが全くない。

この警告は接続が平文であることを意味しません。psycopg は既定で `sslmode=prefer`、PyMySQL は既定で PREFERRED モードなので、どちらも自力で TLS を試みます。ただし TLS を提供しないサーバーに対しては黙って平文にフォールバックします。デプロイメントレベル (サービスメッシュ、サイドカー) で TLS を実装しているオペレーターは、明示的な DSN フラグを追加することで警告を抑止できます。

### サーバー自身の証明書で TLS を有効にする

`require_secure_transport` (MySQL / MariaDB) や `hostssl` のみの `pg_hba.conf` (PostgreSQL) を有効にしただけのサーバーは、自分で生成した証明書をそのまま提示します。この証明書はクライアントが信頼する CA から発行されたものではなく、ホスト名も名指ししていないため、上記の厳しい綴りは接続を拒否されます:

| DSN クエリ | MySQL 8.4 (`require_secure_transport=ON`) | MariaDB 11.8 (`require_secure_transport=ON`) |
|---|---|---|
| *(なし)* | 接続する (ドライバーの PREFERRED モード) | 接続する (ドライバーの PREFERRED モード) |
| `?ssl_ca=<サーバー自身の ca.pem>` | **失敗** — `CERTIFICATE_VERIFY_FAILED … IP address mismatch` | **ファイルが存在しない** — MariaDB は書き出さない |
| `?ssl_ca=<…>&ssl_check_hostname=false` | 接続する | 依然として失敗する (CA ファイルが存在しない) |
| `?ssl_verify_cert=true` | **失敗** — `self-signed certificate in certificate chain` | **失敗** — `self-signed certificate` |
| `?ssl_check_hostname=false` 単独 | 接続する | 接続する |
| `?ssl_verify_cert=false` | 接続する | 接続する |

MySQL は `ca.pem` と `server-cert.pem` をデータディレクトリに書き出しますが、その証明書の CN は `MySQL_Server_<version>_Auto_Generated_Server_Certificate` で SAN を持たないため、SQLAlchemy の既定である `ssl_check_hostname=True` が拒否します。MariaDB は証明書をメモリ上で生成します。`@@ssl_ca` と `@@ssl_cert` は `NULL` で `.pem` はどこにも書き出されないため、`ssl_ca` が指すべきファイルがありません。

`ssl_check_hostname=false` と `ssl_verify_cert=false` は通信路の暗号化は保ちますがサーバーの認証をやめてしまうため、能動的な中間者攻撃に対して無防備になります。まず暗号化を得るための手段と位置づけ、その後で自分が管理する CA から — SAN にホスト名を含めた — サーバー証明書を発行し、`ssl_ca` をその CA に向けてください。そのような証明書があれば `?ssl_ca=/path/to/ca.pem` 単独で接続でき、これが上の DSN 表が示している形です。

PostgreSQL でも構図は同じです。`sslmode=require` は暗号化しますがサーバーを認証せず、`verify-ca` / `verify-full` は照合するルート証明書を必要とします。`sslrootcert` が未設定の場合、libpq は `~/.postgresql/root.crt` を探し、そのファイルが無ければ接続を拒否します。`&sslrootcert=/path/to/root.crt` を追加するか、OS のトラストストアを使う `&sslrootcert=system` を指定してください。

## SSRF ガード

デフォルトでは、プライベート / ループバック / リンクローカル IP に解決される DSN ホストは拒否されます。ガードは libpq / PyMySQL ドライバが解釈するすべてのルーティング形式を検査します — URL の netloc だけではありません:

- `url.host` (netloc、例: `postgresql://u:p@host/db`)。
- `?host=name` (PostgreSQL の libpq、MySQL/MariaDB の PyMySQL) — 設定された場合、SQLAlchemy の `make_url` は `url.host` を空にしますが、ドライバは TCP 接続をクエリ値にルーティングします。
- `?hostaddr=ip` (libpq) — 実際の TCP ターゲット IP。`host` と `hostaddr` の両方が設定された場合、libpq は `hostaddr` を接続に使用し、`host` は SNI / TLS 証明書検証にのみ使用します。

3 つのルーティング形式は SSRF チェックでターゲット TCP に解決できず、すべてローカルへのピボットに相当するため、初めから拒否されます:

- `?service=` (PostgreSQL) — libpq が `pg_service.conf` でパラメータを参照する。
- `?unix_socket=` (MySQL/MariaDB) — ローカル Unix ドメインソケットに接続する。
- `?host=/abs/path` (PostgreSQL) — libpq は絶対パス値を Unix ソケットディレクトリとして扱う。

ホスト情報をまったく含まないネットワークダイアレクトの DSN (例: `postgresql:///db`) も拒否されます。libpq / PyMySQL がローカルソケット / `127.0.0.1` にデフォルトしてしまうためです。

::: warning クラスタ内宛先へのオプトイン
`RECOTEM_SQL_ALLOW_PRIVATE=1` (`true` / `yes` / `on` も受け付けます) を設定することで上記の制限をオプトインできます。Docker Compose / Kubernetes のサービス名宛先、Unix ソケット接続、libpq サービスファイル向けの設定です。この環境変数は各 probe/fetch の前の **DNS リバインディング再チェックも無効化** します — オプトインはホストをエンドツーエンドで信頼することを意味します。
:::

### DNS リバインディング TOCTOU

SSRF チェックは init 時にすべての候補ルーティングホストにわたって **解決された公開 IP の完全な集合** (IPv4 + IPv6) をピン留めします。各 probe/fetch の前に、有効な TCP ターゲット (libpq: `hostaddr` > クエリ `host` > netloc、PyMySQL: クエリ `host` > netloc) を `socket.getaddrinfo` で再解決し、ピン留めされた集合と重なるアドレスがなければ実行を中断します。

これはベストエフォートの防御です — SQL ドライバは接続時に独自の解決を行うため、DNS を制御する十分に高速な攻撃者は、Recotem のチェックとドライバの解決の間にリバインドできます。プラットフォームレベルの制御 (プライベートネットワークアクセス、VPC ピアリング、ファイアウォール) を最終的な信頼境界として使用してください。

## 環境変数

| 変数 | デフォルト | 備考 |
|------|-----------|------|
| `RECOTEM_RECIPE_*` | — | `dsn_env` で名前を指定した環境変数。 |
| `RECOTEM_MAX_SQL_ROWS` | `50_000_000` | クエリが返す行数のハードキャップ。クランプ範囲 `[1_000, 500_000_000]`。 |
| `RECOTEM_SQL_ALLOW_PRIVATE` | (未設定) | 真の値 (`1`、`true`、`yes`、`on`) でプライベート / ループバック DSN ホストにオプトイン。 |

## エラーと終了コード

| エラー | 終了コード | メッセージパターン |
|--------|-----------|------------------|
| DSN 環境変数が未設定または空 | 3 | `DataSourceError: env var RECOTEM_RECIPE_DB_DSN is not set or is empty; set it to the database DSN (e.g. postgresql+psycopg://user:pass@host/db). The +driver suffix is required: a bare postgresql:// or mysql:// DSN routes to a driver recotem does not install` |
| 未対応のダイアレクト | 3 | `DataSourceError: unsupported SQL dialect 'oracle'; supported DSN forms: ['mariadb+pymysql://', 'mysql+pymysql://', 'postgresql+psycopg://', 'sqlite:///'].` |
| `postgres://` エイリアス | 3 | `DataSourceError: SQL dialect 'postgres' was removed in SQLAlchemy 2.x and cannot be loaded by any driver. Use postgresql+psycopg:// instead.` |
| DSN が未インストールのドライバにルーティングされる | 3 | `DataSourceError: cannot load the 'psycopg2' driver for dialect 'postgresql': postgresql:// with no +driver suffix defaults to 'psycopg2', which recotem does not install. Write the DSN as postgresql+psycopg:// to use the driver pip install 'recotem[postgres]' provides, or install 'psycopg2' yourself.` |
| DSN が recotem の探索対象外のドライバを指定 | 3 | `DataSourceError: unknown SQL driver 'os' in the DSN for dialect 'postgresql'. recotem probes a fixed set of drivers and will not import a name supplied by the DSN. Known drivers: ['mysqldb', 'psycopg', 'psycopg2', 'pymysql', 'pysqlite', 'pysqlite_numeric']. Write the DSN as postgresql+psycopg:// instead.` |
| DSN のホスト名が解決できない | 3 | `DataSourceError: hostname 'db.internal' does not resolve; verify the DSN host or set RECOTEM_SQL_ALLOW_PRIVATE=1 to bypass for offline tests` |
| 行数上限超過 | 3 | `DataSourceError: query result exceeds RECOTEM_MAX_SQL_ROWS=50000000 rows; tighten the query or raise the cap` |
| プライベート / ループバックホストの拒否 | 3 | `DataSourceError: refusing to connect to private/loopback host '10.0.0.5'; set RECOTEM_SQL_ALLOW_PRIVATE=1 to opt in (intended for in-cluster or compose service-name destinations)` |
| libpq サービスファイル経由のルーティング拒否 | 3 | `DataSourceError: DSN routes via libpq service file (?service=...); this bypasses the network SSRF guard. Set RECOTEM_SQL_ALLOW_PRIVATE=1 to opt in.` |
| MySQL Unix ソケット経由のルーティング拒否 | 3 | `DataSourceError: DSN routes via Unix socket (?unix_socket=...); this bypasses the network SSRF guard. Set RECOTEM_SQL_ALLOW_PRIVATE=1 to opt in.` |
| 絶対パスホストの拒否 | 3 | `DataSourceError: DSN host is an absolute path (libpq Unix-socket form); this bypasses the network SSRF guard. Set RECOTEM_SQL_ALLOW_PRIVATE=1 to opt in.` |
| ホスト情報のないネットワーク DSN 拒否 | 3 | `DataSourceError: DSN for dialect 'postgresql' does not specify a host; the driver would default to the local socket / 127.0.0.1 which is rejected by the SSRF guard. Specify a host explicitly or set RECOTEM_SQL_ALLOW_PRIVATE=1 to opt in.` |
| sqlalchemy 未インストール | 3 | `DataSourceError: sqlalchemy is required for SQLSource. Install one of: recotem[postgres], recotem[mysql], recotem[sqlite].` |
| MySQL/MariaDB でスカラーの `?ssl=` | 3 | `DataSourceError: DSN for dialect 'mysql' sets ?ssl= to a scalar value; the driver's ssl parameter takes a mapping or an SSLContext, so any non-empty scalar fails inside the driver with an unhelpful AttributeError. Add ?ssl_ca=/path/to/ca.pem ...` |
| クエリ後のカラム不在 | 3 | `DataSourceError: schema column(s) ['ts'] not found in the fetched data for recipe '<name>'; available columns: [...]` |

すべての SQL 例外は `DataSourceError` にラップされて終了コード 3 になります。完全なエラータイプは stderr の JSON 行に含まれます。DSN の userinfo は `recotem.log_redaction` によってログ出力から取り除かれます。

## 備考

- `recotem validate recipes/my_recipe.yaml` は学習開始前に `SELECT 1` を発行してデータベースをプローブします。これにより DSN、ドライバのインストール状況、ホストへの接続性が検証されます。
- クエリ結果はストリーミング時のメモリ使用量を抑えるためにチャンク単位で読み込まれます。チャンクサイズは `min(100_000, RECOTEM_MAX_SQL_ROWS)` であり、最初のチャンクがフルにロードされる前に行数上限が強制されます。

::: warning 行数上限はメモリ上限ではありません
`RECOTEM_MAX_SQL_ROWS` は総**行数**を上限とするのみで、生成される DataFrame の常駐メモリは制限しません。チャンクはリストに蓄積されて最後に連結されるため、ピーク RAM はおおよそ `total_rows × bytes_per_row` です。デフォルトの上限 (5,000 万行) ではワイドな結果クエリで 2.5〜5 GiB の常駐メモリを想定してください。上限クランプ (5 億行) では同じクエリが 25 GiB 以上の RAM を必要とする可能性があります。行数の上限だけでなくメモリの上限が必要な場合は、上限値を厳しくするかクエリのカラムを減らしてください。`stream_results=True` によるサーバーサイドストリーミングは**ワイヤレベル**のカーソルのみを制御します。コンシューマーサイドの上限には行数上限を使用してください。
:::

- `source.query`、`source.query_parameters`、`source.dsn_env` はいずれも変数名に関わらず `${...}` 展開から除外されます。`query` と `query_parameters` はレシピローダーのグローバルな no-expand リストに載っており、SQL ソースがそこに `dsn_env` を追加します。[パラメータバインド](#パラメータバインド) を参照してください。
- `flock` はホストローカルです。ホストをまたぐ場合はスケジューラレベルのミューテックスを使用してください (Kubernetes CronJob では `concurrencyPolicy: Forbid`)。
