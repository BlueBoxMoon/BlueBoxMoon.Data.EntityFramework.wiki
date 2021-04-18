# Naming Limits

| Provider | Schema Name | Table Name | Column Name | Constraint Name |
|---|---|---|---|---|
| SQL Server | 128 | 128 | 128 | 128 |
| PostgreSQL | 63 | 63 | 63 | 63 |
| MySQL | n/a | 63 | 64 | 64 |
| SQLite | &infin; | &infin; | &infin; | &infin; |

Note: MySQL and SQLite don't support the concept of schemas.

Note: SQLite has no specific limits other than the entire SQL query length, thus the name limits don't apply.