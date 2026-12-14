# Database Operations

[![Portfolio CI](https://github.com/muxbyte93/cloud-services-engineer-dbops-project-main/actions/workflows/portfolio-ci.yml/badge.svg?branch=main)](https://github.com/muxbyte93/cloud-services-engineer-dbops-project-main/actions/workflows/portfolio-ci.yml)

PostgreSQL schema, data and index migration exercises with Flyway and Docker Compose.

**Stack:** SQL · PostgreSQL 16 · Flyway · Docker Compose

[Portfolio](https://github.com/muxbyte93/muxbyte93) · [CI checks](https://github.com/muxbyte93/cloud-services-engineer-dbops-project-main/actions/workflows/portfolio-ci.yml)

## Architecture

~~~mermaid
flowchart LR
    Migrations[Versioned SQL] --> DB[(PostgreSQL)] --> Indexes[Indexes and data]
~~~

## Build and verification

The separate Portfolio CI workflow uses GitHub-hosted runners, read-only repository permissions and no deployment credentials.


The CI migration job starts a temporary PostgreSQL 16 instance, applies the versioned SQL and checks the resulting tables. Do not execute migration files against an existing database merely to view this portfolio.

## Scope and known limitations

CI executes the four checked-in SQL migration files in order against disposable PostgreSQL 16 and checks the resulting tables and indexes. This verifies SQL execution, not the complete historical Flyway deployment workflow.

## Original project notes

<details>
<summary>Detailed reference documentation (preserved)</summary>


-- создаём основную базу, с которой будем работать
```sql
CREATE DATABASE store;
```

-- добавляем отдельную роль для выполнения миграций
```sql
CREATE ROLE migrations LOGIN PASSWORD '1';
```

-- разрешаем обращаться к объектам схемы public
```sql
GRANT USAGE ON SCHEMA public TO migrations;
```

-- разрешаем создавать объекты в схеме public (нужно для работы Flyway)
```sql
GRANT CREATE ON SCHEMA public TO migrations;
```

-- предоставляем полный доступ к уже существующим таблицам в этой схеме
```sql
GRANT ALL ON ALL TABLES IN SCHEMA public TO migrations;
```

-- настраиваем автоматическую передачу прав на таблицы, которые будут создаваться в будущем
```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL ON TABLES TO migrations;
```

-- Количество заказанных сосисок по дням за последние 7 суток
```sql
SELECT
  o.date_created,                
  SUM(op.quantity) AS total_sold
FROM orders AS o
JOIN order_product AS op
  ON o.id = op.order_id
WHERE
  o.status = 'shipped'
  AND o.date_created > NOW() - INTERVAL '7 DAY'
GROUP BY
  o.date_created
ORDER BY
  o.date_created;
```

</details>
