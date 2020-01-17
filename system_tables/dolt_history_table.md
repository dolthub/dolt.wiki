## Table Name

dolt_history_$TABLENAME

## Description

For every user table named $TABLENAME, there is a queryable system table named dolt_history_$TABLENAME which can be
queried to find the history of values throughout time.

## Schema

Every Dolt history table will have the columns

```
+-------------+----------+
| field       | type     |
+-------------+----------+
| commit_hash | TEXT     |
| committer   | TEXT     |
| commit_date | DATETIME |
+-------------+----------+
```

The rest of the columns will be the superset of all columns that have existed throughout the history of the table. As the
query.

## Example Schema

For a hypothetical data repository with the following commit graph:

```
   A
  / \
 B   C
      \
       D
```

Which has a table named states with the following schemas at each commit:

```
# schema at A              # schema at B              # schema at C              # schema at D            
+------------+--------+    +------------+--------+    +------------+--------+    +------------+--------+
| field      | type   |    | field      | type   |    | field      | type   |    | field      | type   |
+------------+--------+    +------------+--------+    +------------+--------+    +------------+--------+
| state      | TEXT   |    | state      | TEXT   |    | state      | TEXT   |    | state      | TEXT   |
| population | BIGINT |    | population | BIGINT |    | population | BIGINT |    | population | BIGINT |
+------------+--------+    | capital    | TEXT   |    | area       | BIGINT |    | area       | BIGINT |
                           +------------+--------+    +------------+--------+    | counties   | BIGINT |
                                                                                 +------------+--------+
``` 

The schema for dolt_history_states would be:

``` 
+-------------+----------+
| field       | type     |
+-------------+----------+
| state       | TEXT     |
| population  | BIGINT   |
| capital     | TEXT     |
| area        | BIGINT   |
| counties    | BIGINT   |
| commit_hash | TEXT     |
| committer   | TEXT     |
| commit_date | DATETIME |
+-------------+----------+
``` 

## Example Query

Taking the above table as an example.  If the data inside dates for each commit was:

* At commit "A" the state data from 1790
* At commit "B" the state data from 1800
* At commit "C" the state data from 1800
* At commit "D" the state data from 1810

```sql
SELECT *
FROM dolt_history_states
WHERE state = "Virginia";
```

```
+----------+------------+----------+--------+----------+-------------+-----------+---------------------------------+
| state    | population | capital  | area   | counties | commit_hash | committer | commit_date                     |
+----------+------------+----------+--------+----------+-------------+-----------+---------------------------------+
| Virginia | 691937     | <NULL>   | <NULL> | <NULL>   | HASH_AT(A)  | billybob  | 1790-01-09 00:00:00.0 +0000 UTC |
| Virginia | 807557     | Richmond | <NULL> | <NULL>   | HASH_AT(B)  | billybob  | 1800-01-01 00:00:00.0 +0000 UTC |
| Virginia | 807557     | <NULL>   | 42774  | <NULL>   | HASH_AT(C)  | billybob  | 1800-01-01 00:00:00.0 +0000 UTC |
| Virginia | 877683     | <NULL>   | 42774  | 99       | HASH_AT(D)  | billybob  | 1810-01-01 00:00:00.0 +0000 UTC |
+----------+------------+----------+--------+----------+-------------+-----------+---------------------------------+

# Note in the real result set there would be actual commit hashes for each row.  Here I have used notation that is
# easier to understand how it relates to our commit graph and the data associated with each commit above 
```


