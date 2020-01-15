## Command

dolt config - Get and set repository or global options

## Synopsis

```sh
dolt config [--global|--local] --list
dolt config [--global|--local] --add <name> <value>
dolt config [--global|--local] --get <name>
dolt config [--global|--local] --unset <name>...
```

## Description

You can query/set/replace/unset options with this command.

When reading, the values are read from the global and repository local configuration files, and options --global, and --local can be used to tell the command to read from only that location.

When writing, the new value is written to the repository local configuration file by default, and options --global, can be used to tell the command to write to that location (you can say --local but that is the default).

## Options

--global
Use global config.

--local
Use repository local config.

--add
Set the value of one or more config parameters

--list
List the values of all config parameters.

--get
Get the value of one or more config parameters.

--unset
Unset the value of one or more config paramaters.

