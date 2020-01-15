## Command

dolt sql - Runs a SQL query

## Synopsis

```sh
dolt sql 
dolt sql -q <query>
```

## Description

Runs a SQL query you specify. By default, begins an interactive shell to run queries and view the
results. With the -q option, runs the given query and prints any results, then exits.

THIS FUNCTIONALITY IS EXPERIMENTAL and being intensively developed. Feedback is welcome: 
dolt-interest@liquidata.co

Reasonably well supported functionality:
* SELECT statements, including most kinds of joins
* CREATE TABLE statements
* ALTER TABLE / DROP TABLE statements
* UPDATE and DELETE statements
* Table and column aliases
* Column functions, e.g. CONCAT
* ORDER BY and LIMIT clauses
* GROUP BY
* Aggregate functions, e.g. SUM 

Known limitations:
* Some expressions in SELECT statements
* Subqueries
* Non-primary indexes
* Foreign keys
* Column constraints besides NOT NULL
* VARCHAR columns are unlimited length; FLOAT, INTEGER columns are 64 bit
* Performance is very bad for many SELECT statements, especially JOINs


## Options

-q &lt;SQL query to run&gt;, --query=&lt;SQL query to run&gt;
Runs a single query and exits

