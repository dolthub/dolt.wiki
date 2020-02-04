## Command

dolt sql - Runs a SQL query

## Synopsis

```sh
dolt sql 
dolt sql -q <query>
dolt sql -q <query> -r <result format>
```

## Description

Runs a SQL query you specify. By default, begins an interactive shell to run queries and view the
results. With the -q option, runs the given query and prints any results, then exits.

Known limitations:
* No support for creating indexes
* No support for foreign keys
* No support for column constraints besides NOT NULL
* No support for default values
* Column types aren't always preserved accurately from SQL create table statements. VARCHAR columns are unlimited 
    length; FLOAT, INTEGER columns are 64 bit
* Joins can only use indexes for two table joins. Three or more tables in a join query will use a non-indexed
    join, which is very slow.


## Options

-q &lt;SQL query to run&gt;, --query=&lt;SQL query to run&gt;
Runs a single query and exits

-r &lt;Result output format&gt;, --result-format=&lt;Result output format&gt;
How to format result output. Valid values are tabular, csv. Defaults to tabular. 

