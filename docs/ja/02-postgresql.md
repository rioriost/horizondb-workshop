# 2. psqlで接続し、PostgreSQLとして使う

[目次](../../README.md) | [English](../en/02-postgresql.md)

**目安: 8分。** writerのread/write endpointと、作成時の管理者ユーザーを使います。

## 接続

教材ルートから、azd環境のReadWrite endpointと管理者を使って接続します。ヘルパーはパスワードを表示・コマンド引数に埋め込まず、TLSの証明書とホスト名を検証します。

```bash
cd "$WORKSHOP_ROOT"
node zava/scripts/psql.mjs
```

以降の`\i`は**psql内**で実行します。Bashコマンドではありません。

```sql
-- 接続先とTLSの利用状況、書き込み可能かを確認する
\conninfo
SHOW transaction_read_only;
-- テーブル作成・CSV取り込み・基本クエリーをまとめて実行する
\i sql/01-postgresql.sql
```

`\conninfo`にTLS接続が表示され、`transaction_read_only`は`off`であることを確認します。スクリプトは`workshop`スキーマを新規作成して[同梱CSV](../../data/products.csv)を`\copy`で取り込みます。`\copy`はpsqlの実行環境（PCまたはCloud Shell）のファイルを読み込むため、DBサーバーにCSVをアップロードする必要はありません。

## 実行したSQLを確認

以下は[sql/01-postgresql.sql](../../sql/01-postgresql.sql)の主要部分です。**実行は上の`\i`で行い、以下の抜粋は結果と見比べて読むために使います。** 抜粋を追加で実行する必要はありません。省略した設定処理もあるため、ファイル全体の代わりに貼り付けて実行しないでください。

### 接続先とテーブル定義

```sql
-- PostgreSQLのバージョン、接続中のDB、実行ユーザーを確認する
SELECT version(), current_database(), current_user;
SHOW transaction_read_only;

-- 演習用のスキーマと商品テーブルを作る
CREATE SCHEMA workshop;

CREATE TABLE workshop.products (
    id integer PRIMARY KEY,
    title text NOT NULL,
    title_ja text NOT NULL,
    category text NOT NULL CHECK (category IN
        ('seating', 'tables', 'lighting', 'rugs', 'storage', 'decor')),
    price numeric(10, 2) NOT NULL CHECK (price > 0),
    rating real NOT NULL CHECK (rating BETWEEN 0 AND 5),
    style text NOT NULL CHECK (style IN
        ('scandinavian', 'mid-century', 'industrial')),
    content text NOT NULL
);
```

`version()`にはPostgreSQLのバージョンとHorizonDBのビルド情報が表示されます。テーブル定義では、主キー、必須項目、価格・評価・カテゴリの制約も通常のPostgreSQLと同じように指定しています。

### CSV取り込み・集計・条件検索・JSON

```sql
-- psql側のCSVを商品テーブルへ取り込む（DBサーバー上のパスではない）
\copy workshop.products FROM 'data/products.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8')

-- 全体の件数と、カテゴリごとの件数・平均価格を確認する
SELECT count(*) AS products FROM workshop.products;
SELECT category, count(*) AS products, round(avg(price), 2) AS average_price
FROM workshop.products GROUP BY category ORDER BY category;

-- 200 USD以下の椅子を、評価の高い順に取り出す
SELECT title_ja, price, rating FROM workshop.products
WHERE category = 'seating' AND price <= 200 ORDER BY rating DESC;

-- 商品1の日本語名と価格をJSONBとして返す
SELECT jsonb_build_object('name', title_ja, 'price', price) AS product
FROM workshop.products WHERE id = 1;
```

件数は全体18件、各カテゴリ3件です。行形式での検索結果と、`{"name": ..., "price": ...}`というJSONBの結果を見比べます。

### JOINとトランザクション

```sql
-- ここからROLLBACKまでの変更は、最後にまとめて取り消す
BEGIN;
CREATE TABLE workshop.orders (product_id integer REFERENCES workshop.products(id), quantity integer);
INSERT INTO workshop.orders VALUES (1, 2), (4, 1);

-- 注文明細と商品を結合し、単価×数量で小計を計算する
SELECT p.title_ja, o.quantity, p.price * o.quantity AS subtotal
FROM workshop.orders AS o JOIN workshop.products AS p ON p.id = o.product_id
ORDER BY p.id;

-- 商品1を10 USD値上げし、変更後の価格を確認する
UPDATE workshop.products SET price = price + 10 WHERE id = 1;
SELECT price FROM workshop.products WHERE id = 1;
DELETE FROM workshop.orders WHERE product_id = 4;

-- テーブル作成・注文の追加と削除・値上げをすべて取り消す
ROLLBACK;
SELECT price AS restored_price FROM workshop.products WHERE id = 1;
```

JOINの小計は360.00と120.00 USDです。商品1の価格は一時的に190.00になり、`ROLLBACK`後は180.00に戻ります。トランザクション内で作成した`workshop.orders`も残りません。

標準のPostgreSQLクライアント・SQL・型・トランザクションがそのまま使えることを確認できました。数個のクエリだけで全拡張機能や管理権限まで「完全に同じ」と証明するものではありません。マネージドサービスではスーパーユーザー権限や利用可能な拡張に制約があります。

## よくある接続・取り込みエラー

| 症状 | 対応 |
| --- | --- |
| タイムアウト | Firewallの送信元IP、VPN、TCP 5432、クラスター・poolの状態を確認 |
| パスワード認証失敗 | 正しいユーザー名とパスワードを確認。ホスト名にユーザー名を付け足さない |
| 証明書検証失敗 | 公式エンドポイントとルートCAのパス・内容を確認。`sslmode=require`への変更で回避しない |
| read-onlyエラー | read/write endpointに接続し直す |
| CSVが見つからない | `\! pwd`で教材ルートか確認。`\copy`の相対パスはpsqlの実行環境の作業ディレクトリ基準 |
| `schema workshop already exists` | セットアップ済み。再実行せず次章へ進む。不明な既存スキーマを削除しない |
| 文字化け | UTF-8のターミナルを使う。スクリプトはUTF-8取り込みを指定済み |

次へ: [3. AI機能](03-ai.md)。psqlは接続したままにします。
