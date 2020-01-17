## Command

dolt schema add-column - Adds a column to specified table's schema

## Synopsis

```sh
dolt schema add-column [--default <default_value>] [--not-null] [--tag <tag-number>] <table> <name> <type>
```

## Description

Adds a column to the specified table's schema. If no default value is provided the column will be empty

## Options

&lt;table&gt;
table where the new column should be added.

--default=&lt;default-value&gt;
If provided all existing rows will be given this value as their default.

--tag=&lt;tag-number&gt;
The numeric tag for the new column.

--not-null
If provided rows without a value in this column will be considered invalid.  If rows already exist and not-null is specified then a default value must be provided.

