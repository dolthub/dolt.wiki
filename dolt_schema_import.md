## Command

dolt schema import - Creates a new table with an inferred schema.

## Synopsis

```sh
dolt schema import [--create|--replace] [--force] [--dry-run] [--lower|--upper] [--keep-types] [--file-type <type>] [--float-threshold] [--map <mapping-file>] [--delim <delimiter>]--pks <field>,... <table> <file>
```

## Description

If <b>--create | -c</b> is given the operation will create &lt;table&gt; with a schema that it infersfrom the supplied file. One or more primary key columns must be specified using the <b>--pks</b> parameter.

If <b>--replace | -r</b> is given the operation will replace &lt;table&gt; with a new, empty table which has a schema inferred fromthe supplied file but columns tags will be maintained across schemas.  <b>--keep-types</b> can also be supplied hereto guarantee that types are the same in the file and in the pre-existing table.

A mapping file can be used to map fields between the file being imported and the table's schema being inferred.  This canbe used when creating a new table, or updating or replacing an existing table.

A mapping file is json in the format:

	{
		"source_field_name":"dest_field_name"
		...
	}

where source_field_name is the name of a field in the file being imported and dest_field_name is the name of a field in the table being imported to.

In create, update, and replace scenarios the file's extension is used to infer the type of the file.  If a file does nothave the expected extension then the <b>--file-type</b> parameter should be used to explicitly define the format ofthe file in one of the supported formats (Currently only csv is supported).  For files separated by a delimiter other than a',', the --delim parameter can be used to specify a delimeter.

If the parameter <b>--dry-run</b> is supplied a sql statement will be generated showing what would be executed if thiswere run without the --dry-run flag

<b>--float-threshold</b> is the threshold at which a string representing a floating point number should be interpreted asa float versus an int.  If FloatThreshold is 0.0 then any number with a decimal point will be interpreted as afloat (such as 0.0, 1.0, etc).  If FloatThreshold is 1.0 then any number with a decimal point will be convertedto an int (0.5 will be the int 0, 1.99 will be the int 1, etc.  If the FloatThreshold is 0.001 then numbers witha fractional component greater than or equal to 0.001 will be treated as a float (1.0 would be an int, 1.0009 wouldbe an int, 1.001 would be a float, 1.1 would be a float, etc)

## Options

&lt;table&gt;
Name of the table to be created.

&lt;file&gt;
The file being used to infer the schema.

-c, --create
Create a table with the schema inferred from the <file> provided.

-r, --replace
Replace a table with a new schema that has the inferred schema from the <file> provided. All previous data will be lost.

--dry-run
Print the sql statement that would be run if executed without the flag.

--keep-types
When a column already exists in the table, and it's also in the <file> provided, use the type from the table.

--file-type=&lt;type&gt;
Explicitly define the type of the file if it can't be inferred from the file extension.

--pks=&lt;comma-separated-col-names&gt;
List of columns used as the primary key cols.  Order of the columns will determine sort order.

--map=&lt;mapping-file&gt;
A file that can map a column name in <file> to a new value.

--float-threshold=&lt;float&gt;
Minimum value at which the fractional component of a value must exceed in order to be considered a float.

--delim=&lt;delimiter&gt;
Specify a delimiter for a csv style file with a non-comma delimiter.

