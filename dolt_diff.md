## Command

dolt diff - Show changes between commits, commit and working tree, etc

## Synopsis

```sh
dolt diff [options] [<commit>] [<tables>...]
dolt diff [options] <commit> <commit> [<tables>...]
```

## Description

Show changes between the working and staged tables, changes between the working tables and the tables within a commit, or changes between tables at two commits.

dolt diff [--options] [&lt;tables&gt;...]
   This form is to view the changes you made relative to the staging area for the next commit. In other words, the differences are what you could tell Dolt to further add but you still haven't. You can stage these changes by using dolt add.

dolt diff [--options] &lt;commit&gt; [&lt;tables&gt;...]
   This form is to view the changes you have in your working tables relative to the named &lt;commit&gt;. You can use HEAD to compare it with the latest commit, or a branch name to compare with the tip of a different branch.

dolt diff [--options] &lt;commit&gt; &lt;commit&gt; [&lt;tables&gt;...]
   This is to view the changes between two arbitrary &lt;commit&gt;.

The diffs displayed can be limited to show the first N by providing the parameter <b>--limit N</b> where N is the number of diffs to display.

In order to filter which diffs are displayed <b>--where key=value</b> can be used.  The key in this case would be either to_COLUMN_NAME or from_COLUMN_NAME. where from_COLUMN_NAME=value would filter based on the original value and to_COLUMN_NAME would select based on its updated value.


## Options

-d, --data
Show only the data changes, do not show the schema changes (Both shown by default).

-s, --schema
Show only the schema changes, do not show the data changes (Both shown by default).

--summary
Show summary of data changes

-q, --sql
Output diff as a SQL patch file of INSERT / UPDATE / DELETE statements

--where=&lt;column&gt;
filters columns based on values in the diff.  See dolt diff --help for details.

--limit=&lt;record_count&gt;
limits to the first N diffs.

