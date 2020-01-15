## Command

dolt commit - Record changes to the repository

## Synopsis

```sh
dolt commit [options]
```

## Description

Stores the current contents of the staged tables in a new commit along with a log message from the user describing the changes.

The content to be added can be specified by using dolt add to incrementally "add" changes to the staged tables before using the commit command (Note: even modified files must be "added");
The log message can be added with the parameter -m &lt;msg&gt;.  If the -m parameter is not provided an editor will be opened where you can review the commit and provide a log message.

The commit timestamp can be modified using the --date parameter.  Dates can be specified in the formats YYYY-MM-DD YYYY-MM-DDTHH:MM:SS, or YYYY-MM-DDTHH:MM:SSZ07:00 (where 07:00 is the time zone offset).

## Options

-m &lt;msg&gt;, --message=&lt;msg&gt;
Use the given <msg> as the commit message.

--allow-empty
Allow recording a commit that has the exact same data as its sole parent. This is usually a mistake, so it is disabled by default. This option bypasses that safety.

--date=&lt;date&gt;
Specify the date used in the commit. If not specified the current system time is used.

