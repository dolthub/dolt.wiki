## Command

dolt reset - Resets staged tables to their HEAD state

## Synopsis

```sh
dolt reset <tables>...
dolt reset [--hard | --soft]
```

## Description

Sets the state of a table in the staging area to be that table's value at HEAD

dolt reset &lt;tables&gt;...
	This form resets the values for all staged &lt;tables&gt; to their values at HEAD. (It does not affect the working tree or
	the current branch.)

	This means that </b>dolt reset &lt;tables&gt;</b> is the opposite of <b>dolt add &lt;tables&gt;</b>.

	After running <b>dolt reset &lt;tables&gt;</b> to update the staged tables, you can use <b>dolt checkout</b> to check the
	contents out of the staged tables to the working tables.

dolt reset .
	This form resets <b>all</b> staged tables to their values at HEAD. It is the opposite of <b>dolt add .</b>

## Options

--hard
Resets the working tables and staged tables. Any changes to tracked tables in the working tree since <commit> are discarded.

--soft
Does not touch the working tables, but removes all tables staged to be committed.

