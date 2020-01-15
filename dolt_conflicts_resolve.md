## Command

dolt conflicts resolve - Removes rows from list of conflicts

## Synopsis

```sh
dolt conflicts resolve <table> [<key_definition>] <key>...
dolt conflicts resolve --ours|--theirs <table>...
```

## Description

When a merge operation finds conflicting changes, the rows with the conflicts are added to list of conflicts that must be resolved.  Once the value for the row is resolved in the working set of tables, then the conflict should be resolved.

In it's first form <b>dolt conflicts resolve &lt;table&gt; &lt;key&gt;...</b>, resolve runs in manual merge mode resolving the conflicts whose keys are provided.

In it's second form <b>dolt conflicts resolve --ours|--theirs &lt;table&gt;...</b>, resolve runs in auto resolve mode. where conflicts are resolved using a rule to determine which version of a row should be used.

## Options

&lt;table&gt;
List of tables to be printed. When in auto-resolve mode, '.' can be used to resolve all tables.

&lt;key&gt;
key(s) of rows within a table whose conflicts have been resolved

--ours
For all conflicts, take the version from our branch and resolve the conflict

--theirs
Fol all conflicts, take the version from our branch and resolve the conflict

