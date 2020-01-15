## Command

dolt schema show - Shows the schema of one or more tables.

## Synopsis

```sh
dolt schema show [<commit>] [<table>...]
```

## Description

dolt table schema displays the schema of tables at a given commit.  If no commit is provided the working set will be used.
A list of tables can optionally be provided.  If it is omitted all table schemas will be shown.

## Options

&lt;table&gt;
table(s) whose schema is being displayed.

&lt;commit&gt;
commit at which point the schema will be displayed.

