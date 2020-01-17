## Command

dolt table export - Export the contents of a table to a file.

## Synopsis

```sh
dolt table export [-f] [-pk <field>] [-schema <file>] [-map <file>] [-continue] [-file-type <type>] <table> <file>
```

## Description

dolt table export will export the contents of &lt;table&gt; to &lt;file&gt;

See the help for <b>dolt table import</b> as the options are the same.

## Options

&lt;table&gt;
The table being exported.

&lt;file&gt;
The file being output to.

-f, --force
If data already exists in the destination, the Force flag will allow the target to be overwritten.

--continue
Continue exporting when row export errors are encountered.

-s &lt;schema_file&gt;, --schema=&lt;schema_file&gt;
The schema for the output data.

-m &lt;mapping_file&gt;, --map=&lt;mapping_file&gt;
A file that lays out how fields should be mapped from input data to output data.

-pk &lt;primary_key&gt;, --pk=&lt;primary_key&gt;
Explicitly define the name of the field in the schema which should be used as the primary key.

--file-type=&lt;file_type&gt;
Explicitly define the type of the file if it can't be inferred from the file extension.

