## Command

dolt table create - Creates or overwrite existing table(s) with an empty table(s).

## Synopsis

```sh
dolt table create [-f] -s <schema_file> <table>...
```

## Description

dolt table create will create a new table with a given schema.  Newly created tables are empty.
If the <b>--force | -f</b> parameter is provided create will overwrite existing tables.

Schema definition files are json files in the format:

	{
		"fields": [
			{"name":"FIELD_NAME", "kind":"KIND", "Required":[true|false]},
			...
		],
		"constraints": [
			{"constraint_type":"primary_key", "field_indices":[INTEGER_FIELD_INDEX]}
		]
	}

where "fields" is the array of columns in each row of the table
"constraints" is a list of table constraints.  (Only primary_key constraint types are supported currently)
FIELD_NAME is the name of a column in a row and can be any valid string
KIND must be a supported noms kind (bool, string, uuid, uint, int, float)
INTEGER_FIELD_INDEX must be the 0 based index of the primary key in the "fields" array


You may also consider using <b>dolt sql -q 'CREATE TABLE ...'</b>:


## Options

&lt;table&gt;
name of the table being created.

-f, --force
Force table creation if a table with this name already exists by overwriting it. 

-s &lt;schema_file&gt;, --schema=&lt;schema_file&gt;
The schema the new table should be created with.

