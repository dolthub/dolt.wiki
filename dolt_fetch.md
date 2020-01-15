## Command

dolt fetch - Download objects and refs from another repository

## Synopsis

```sh
dolt fetch [<remote>] [<refspec> ...]
```

## Description

Fetch refs, along with the objects necessary to complete their histories and update remote-tracking branches.

 By default dolt will attempt to fetch from a remote named 'origin'.  The &lt;remote&gt; parameter allows you to specify the name of a different remote you wish to pull from by the remote's name.

When no refspec(s) are specified on the command line, the fetch_specs for the default remote are used.

