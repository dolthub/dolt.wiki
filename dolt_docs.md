## Table Name

dolt_docs

## Description

System table that stores the contents of Dolt docs (LICENSE.md, README.md).

## Schema
```
+----------+------+
| field    | type |
+----------+------+
| doc_name | text |
| doc_text | text |
+----------+------+
```

## Usage
Dolt users do not have to be familiar with this system table in order to make a LICENSE.md or README.md. Simply run `dolt init` or `touch README.md` and `touch LICENSE.md` from a Dolt repository to get started. Then, `dolt add` and `dolt commit` the docs like you would a table.
