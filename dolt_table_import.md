## Command

dolt table import - Imports data into a dolt table

## Synopsis

```sh
dolt table import -c [-f] [--pk <field>] [--schema <file>] [--map <file>] [--continue] [--file-type <type>] <table> <file>
dolt table import -u [--map <file>] [--continue] [--file-type <type>] <table> <file>
dolt table import -r [--map <file>] [--file-type <type>] <table> <file>
```

## Description

If <b>--create-table | -c</b> is given the operation will create &lt;table&gt; and import the contents of file into it.  If a
table already exists at this location then the operation will fail, unless the <b>--force | -f</b> flag is provided. The
force flag forces the existing table to be overwritten.

The schema for the new table can be specified explicitly by providing a schema definition file, or will be inferred 
from the imported file.  All schemas, inferred or explicitly defined must define a primary key.  If the file format 
being imported does not support defining a primary key, then the <b>--pk</b> parameter must supply the name of the 
field that should be used as the primary key.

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

If <b>--update-table | -u</b> is given the operation will update &lt;table&gt; with the contents of file. The table's existing 
schema will be used, and field names will be used to match file fields with table fields unless a mapping file is specified.

During import, if there is an error importing any row, the import will be aborted by default.  Use the <b>--continue</b>
flag to continue importing when an error is encountered.

If <b>--replace-table | -r</b> is given the operation will replace &lt;table&gt; with the contents of the file. The table's
existing schema will be used, and field names will be used to match file fields with table fields unless a mapping file is
specified.

If the schema for the existing table does not match the schema for the new file, the import will be aborted by default. To
overwrite both the table and the schema, use <b>-c -f</b>.

A mapping file can be used to map fields between the file being imported and the table being written to.  This can 
be used when creating a new table, or updating or replacing an existing table.

A mapping file is json in the format:

	{
		"source_field_name":"dest_field_name"
		...
	}

where source_field_name is the name of a field in the file being imported and dest_field_name is the name of a field in the table being imported to.

In create, update, and replace scenarios the file's extension is used to infer the type of the file.  If a file does not 
have the expected extension then the <b>--file-type</b> parameter should be used to explicitly define the format of 
the file in one of the supported formats (csv, psv, json, xlsx).  For files separated by a delimiter other than a 
',' (type csv) or a '|' (type psv), the --delim parameter can be used to specify a delimeter

## Options

&lt;table&gt;
The new or existing table being imported to.

&lt;file&gt;
The file being imported. Supported file types are csv, psv, and nbf.

-c, --create-table
Create a new table, or overwrite an existing table (with the -f flag) from the imported data.

-u, --update-table
Update an existing table with the imported data.

-f, --force
If a create operation is being executed, data already exists in the destination, the Force flag will allow the target to be overwritten.

-r, --replace-table
Replace existing table with imported data while preserving the original schema.

--continue
Continue importing when row import errors are encountered.

-s &lt;schema_file&gt;, --schema=&lt;schema_file&gt;
The schema for the output data.

-m &lt;mapping_file&gt;, --map=&lt;mapping_file&gt;
A file that lays out how fields should be mapped from input data to output data.

-pk &lt;primary_key&gt;, --pk=&lt;primary_key&gt;
Explicitly define the name of the field in the schema which should be used as the primary key.

--file-type=&lt;file_type&gt;
Explicitly define the type of the file if it can't be inferred from the file extension.

--delim=&lt;delimiter&gt;
Specify a delimeter for a csv style file with a non-comma delimiter.

