## Command

dolt schema export - Exports a table's schema.

## Synopsis

```sh
dolt schema export <table> <file>
```

## Description



## Options

&lt;table&gt;
table whose schema is being exported.

&lt;commit&gt;
commit at which point the schema will be displayed.

--default=&lt;default-value&gt;
If provided all existing rows will be given this value as their default.

--tag=&lt;tag-number&gt;
The numeric tag for the new column.

--not-null
If provided rows without a value in this column will be considered invalid.  If rows already exist and not-null is specified then a default value must be provided.

