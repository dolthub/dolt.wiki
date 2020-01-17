## Table Name

dolt_diff_$TABLENAME

## Description

For every user table named $TABLENAME, there is a queryable system table named dolt_diff_$TABLENAME which can be queried
for the differences between two versions.  Each row in the result set will represent a row that has changed (as in it
was either added, modified, or removed).

## Schema

Every Dolt diff table will have the columns

```
+-------------+------+
| field       | type |
+-------------+------+
| from_commit | TEXT |
| to_commit   | TEXT |
| diff_type   | TEXT |
+-------------+------+
``` 

The remaining columns will be dependant on the schema of the user table.  For every column X in your table at from_commit,
there will be a column in the result set named from_$X with the same type as X, and for every column Y in your table at 
to_commit there will be a column in the result set named to_$Y with the same type as Y. 

## Example Schema

For a hypothetical table named states with a schema that changes between from_commit and to_commit as shown below

```
# schema at from_commit    # schema at to_commit
+------------+--------+    +------------+--------+
| field      | type   |    | field      | type   |
+------------+--------+    +------------+--------+
| state      | TEXT   |    | state      | TEXT   |
| population | BIGINT |    | population | BIGINT |
+------------+--------+    | area       | BIGINT |
                           +-------------+-------+
``` 

The schema for dolt_diff_states would be

```
+-----------------+--------+
| field           | type   |
+-----------------+--------+
| from_state      | TEXT   |
| to_state        | TEXT   |
| from_population | BIGINT |
| to_population   | BIGINT |
| to_state        | TEXT   |
| from_commit     | TEXT   |
| to_commit       | TEXT   |
| diff_type       | TEXT   |
+-----------------+--------+
```

## Query Details

When you query the dolt diff tables you are always querying from some commit to another commit.  By default diff table
queries will be done between the HEAD commit and the working value of the table, by filtering "from_commit" and/or
"to_commit" to be specific values in the where clause you change which commits are used in the diff.

For each row the field diff_type will be one of the values "added", "modified", or "removed".  You can filter which rows
appear in the result set to one or more of those diff_type values in order to limit which types of changes will be
returned.

## Example Query

Taking the Liquidata/wikipedia-ngrams data repository from dolthub as our example, the following query will retrieve the
bigrams whose total counts have changed the most between 2 versions.

```sql
SELECT *, ABS(to_total_count-from_total_count) AS delta
FROM dolt_diff_bigram_counts
WHERE from_commit = "ghqbc0vpjpsl4065rvbgmcgrddh1e69r" AND diff_type = "modified"
ORDER BY delta DESC
LIMIT 10;
```

```
+-------------+-------------+------------------+----------------+--------------------+------------------+----------------------------------+-----------+-----------+-------+
| from_bigram | to_bigram   | from_total_count | to_total_count | from_article_count | to_article_count | from_commit                      | to_commit | diff_type | delta |
+-------------+-------------+------------------+----------------+--------------------+------------------+----------------------------------+-----------+-----------+-------+
| of the      | of the      | 21566470         | 21616678       | 3591159            | 3599847          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 50208 |
| _START_ The | _START_ The | 19008468         | 19052410       | 3410523            | 3418602          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 43942 |
| in the      | in the      | 14345719         | 14379619       | 3677563            | 3686463          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 33900 |
| _START_ In  | _START_ In  | 8212684          | 8234586        | 2267450            | 2273503          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 21902 |
| to the      | to the      | 7275659          | 7291823        | 2263950            | 2269093          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 16164 |
| _START_ He  | _START_ He  | 5722362          | 5737483        | 1499075            | 1503863          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 15121 |
| at the      | at the      | 4273616          | 4287398        | 1839024            | 1845056          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 13782 |
| for the     | for the     | 4427780          | 4438872        | 1781278            | 1785682          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 11092 |
| and the     | and the     | 4871852          | 4882874        | 1878831            | 1883399          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 11022 |
| is a        | is a        | 4632620          | 4643068        | 3238685            | 3246381          | ghqbc0vpjpsl4065rvbgmcgrddh1e69r | HEAD      | modified  | 10448 |
+-------------+-------------+------------------+----------------+--------------------+------------------+----------------------------------+-----------+-----------+-------+
```
                       
