## Command

dolt init - Create an empty Dolt data repository

## Synopsis

```sh
dolt init [<options>] [<path>]
```

## Description

This command creates an empty Dolt data repository in the current directory.

Running dolt init in an already initialized directory will fail.

## Options

--name=&lt;name&gt;
The name used in commits to this repo. If not provided will be taken from "user.name" in the global config.

--email=&lt;email&gt;
The email address used. If not provided will be taken from "user.email" in the global config.

--date=&lt;date&gt;
Specify the date used in the initial commit. If not specified the current system time is used.

