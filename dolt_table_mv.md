## Command

dolt table mv - Renames a table

## Synopsis

```sh
dolt table mv [-f] <oldtable> <newtable>
```

## Description


The dolt table mv command will rename a table. If a table exists with the target name this command will 
fail unless the <b>--force|-f</b> flag is provided.  In that case the table at the target location will be overwritten 
by the table being renamed.

The result is equivalent of running <b>dolt table cp &lt;old&gt; &lt;new&gt;</b> followed by <b>dolt table rm &lt;old&gt;</b>, resulting 
in a new table and a deleted table in the working set. These changes can be staged using <b>dolt add</b> and committed
using <b>dolt commit</b>.

## Options

&lt;oldtable&gt;
The table being moved.

&lt;newtable&gt;
The new name of the table

-f, --force
If data already exists in the destination, the Force flag will allow the target to be overwritten.

