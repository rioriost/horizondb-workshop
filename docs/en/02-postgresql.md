# 2. Connect with psql and use PostgreSQL

[Contents](../../README.en.md) | [日本語](../ja/02-postgresql.md)

**Allow 8 minutes.** Use the writer's read/write endpoint and administrator created with the cluster.

## Connect

Run from the workshop root. The helper uses the selected azd environment's service-generated writer endpoint and administrator credentials without printing passwords or putting them in process arguments. Certificate and hostname validation stay enabled.

```bash
cd "$WORKSHOP_ROOT"
node zava/scripts/psql.mjs
```

Run the following **inside psql**, not Bash:

```sql
-- Check the connection, TLS and whether writes are allowed
\conninfo
SHOW transaction_read_only;
-- Run table creation, CSV import and basic queries together
\i sql/01-postgresql.sql
```

Confirm TLS in `\conninfo` and `off` for `transaction_read_only`. The script creates a new `workshop` schema and imports the [included CSV](../../data/products.csv). `\copy` reads files in the psql execution environment (local PC or Cloud Shell); uploading them to the database server is unnecessary.

## Observe standard SQL behavior

The following excerpts show the main parts of [sql/01-postgresql.sql](../../sql/01-postgresql.sql). **Execute the file using `\i` above; read the excerpts alongside its output.** You do not need to execute them again. Some setup is omitted, so do not paste these excerpts as a replacement for the complete file.

### Connection and table definition

```sql
-- Inspect the PostgreSQL version, connected database and executing user
SELECT version(), current_database(), current_user;
SHOW transaction_read_only;

-- Create a dedicated workshop schema and product table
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

`version()` shows the PostgreSQL version and HorizonDB build information. Primary keys, required fields and price/rating/category constraints use ordinary PostgreSQL syntax.

### CSV import, aggregation, filtering and JSON

```sql
-- Import a file from the psql environment, not the database server's filesystem
\copy workshop.products FROM 'data/products.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8')

-- Count all products, then calculate counts and average prices per category
SELECT count(*) AS products FROM workshop.products;
SELECT category, count(*) AS products, round(avg(price), 2) AS average_price
FROM workshop.products GROUP BY category ORDER BY category;

-- Find chairs costing at most 200 USD, highest rating first
SELECT title_ja, price, rating FROM workshop.products
WHERE category = 'seating' AND price <= 200 ORDER BY rating DESC;

-- Return product 1's Japanese name and price as JSONB
SELECT jsonb_build_object('name', title_ja, 'price', price) AS product
FROM workshop.products WHERE id = 1;
```

Expect 18 products and three per category. Compare the row-based results with the JSONB object shaped as `{"name": ..., "price": ...}`.

### JOINs and transactions

```sql
-- All changes between BEGIN and ROLLBACK will be undone
BEGIN;
CREATE TABLE workshop.orders (product_id integer REFERENCES workshop.products(id), quantity integer);
INSERT INTO workshop.orders VALUES (1, 2), (4, 1);

-- Join order lines to products and multiply unit price by quantity
SELECT p.title_ja, o.quantity, p.price * o.quantity AS subtotal
FROM workshop.orders AS o JOIN workshop.products AS p ON p.id = o.product_id
ORDER BY p.id;

-- Increase product 1's price by 10 USD and inspect the changed price
UPDATE workshop.products SET price = price + 10 WHERE id = 1;
SELECT price FROM workshop.products WHERE id = 1;
DELETE FROM workshop.orders WHERE product_id = 4;

-- Undo table creation, order inserts/deletion and the price change
ROLLBACK;
SELECT price AS restored_price FROM workshop.products WHERE id = 1;
```

The JOIN returns subtotals of 360.00 and 120.00 USD. Product 1 temporarily costs 190.00, then returns to 180.00 after `ROLLBACK`. The `workshop.orders` table created inside the transaction is also removed.

Standard PostgreSQL clients, SQL, types and transactions work unchanged. These queries do not prove identical behavior for every extension or administrative operation. Managed services restrict superuser privileges and available extensions.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Timeout | Check source IP firewall rules, VPN, TCP 5432 and cluster/pool status |
| Password failure | Check the actual username/password; do not append the host to the username |
| Certificate failure | Check official endpoint and CA path/content; do not bypass verification with `sslmode=require` |
| Read-only error | Reconnect through the read/write endpoint |
| CSV not found | Use `\! pwd` to confirm the workshop root; `\copy` uses the client's working directory |
| Schema already exists | Setup already ran. Continue without rerunning; do not delete an unknown existing schema |
| Incorrect characters | Use a UTF-8 terminal; the script explicitly imports UTF-8 |

Next: [3. AI capabilities](03-ai.md). Keep the psql connection open.
