# Naming Limits

| Provider | Schema Name | Table Name | Column Name | Constraint Name |
|---|---|---|---|---|
| SQL Server | 128 | 128 | 128 | 128 |
| PostgreSQL | 63 | 63 | 63 | 63 |
| MySQL | n/a | 63 | 64 | 64 |
| SQLite | &infin; | &infin; | &infin; | &infin; |

Note: MySQL and SQLite don't support the concept of schemas.

Note: SQLite has no specific limits other than the entire SQL query length, thus the name limits don't apply.

Suggest imposing limit of 48 characters. That would give MySQL 15 characters to use for some kind of schema identifier.

Constraint limits are going to be a problem since the names need to be unique to the entire database. Need to find some way to handle that automatically. Or maybe some convention that plugins can follow where they use a specific prefix based on their unique identifier.

A Guid (128 bits) encoded in Base64 takes up 24 characters.