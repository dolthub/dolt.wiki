## Command

dolt table cp - Makes a copy of a table

## Synopsis

```sh
dolt table cp [-f] [<commit>] <oldtable> <newtable>
```

## Description

The dolt table cp command makes a copy of a table at a given commit.  If a commit is not specified the copy is made of
the current working table.

If a table exists at the target location this command will fail unless the <b>--force|-f</b> flag is provided.  In this
case the table at the target location will be overwritten with the copied table.

All changes will be applied to the working tables and will need to be staged using <b>dolt add</b> and committed
using <b>dolt commit</b>.

## Options

&lt;commit&gt;
The state at which point the table whill be copied.

&lt;oldtable&gt;
The table being copied.

&lt;newtable&gt;
The destination where the table is being copied to.

-f, --force
If data already exists in the destination, the Force flag will allow the target to be overwritten.

