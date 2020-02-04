## Command

dolt status - Show the working status

## Synopsis

```sh
dolt status 
```

## Description

Displays working tables that differ from the current HEAD commit, tables that differ from the 
staged tables, and tables that are in the working tree that are not tracked by dolt. The first are what you would 
commit by running **dolt commit**; the second and third are what you could commit by running **dolt add .** 
before running **dolt commit**.

