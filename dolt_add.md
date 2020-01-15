## Command

dolt add - Add table contents to the list of staged tables

## Synopsis

```sh
dolt add [<table>...]
```

## Description

This command updates the list of tables using the current content found in the working root, to prepare the content staged for the next commit. It adds the current content of existing tables as a whole or remove tables that do not exist in the working root anymore.

This command can be performed multiple times before a commit. It only adds the content of the specified table(s) at the time the add command is run; if you want subsequent changes included in the next commit, then you must run dolt add again to add the new content to the index.

The dolt status command can be used to obtain a summary of which tables have changes that are staged for the next commit.

## Options

&lt;table&gt;
Working table(s) to add to the list tables staged to be committed. The abbreviation '.' can be used to add all tables.

-a, --all
Stages any and all changes (adds, deletes, and modifications).

