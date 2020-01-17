## Command

dolt table put-row - Adds or updates a row in a table

## Synopsis

```sh
dolt table put-row <table> <field_name:field_value>...
```

## Description

dolt table put-row will put a row in a table.  If a row already exists with a matching primary keyit will be overwritten with the new value. All required fields for rows in this table must be supplied or the commandwill fail.  example usage:

  dolt table put-row "field0:value0" "field1:value1" ... "fieldN:valueN"


## Options

&lt;table&gt;
The table being inserted into

&lt;field_name:field_value&gt;
There should be a <field_name>:<field_value> pair for each field that you want set on this row.  If all required fields are not set, then this command will fail.

