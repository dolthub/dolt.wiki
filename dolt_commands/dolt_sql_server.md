## Command

dolt sql-server - Start a MySQL-compatible server.

## Synopsis

```sh
dolt sql-server [-H <host>] [-P <port>] [-u <user>] [-p <password>] [-t <timeout>] [-l <loglevel>] [-r]
```

## Description

Start a MySQL-compatible server which can be connected to by MySQL clients.

Currently, only SELECT statements are operational, as support for other statements is
still being developed.


## Options

-H &lt;Host address&gt;, --host=&lt;Host address&gt;
Defines the host address that the server will run on (default `localhost`)

-P &lt;Port&gt;, --port=&lt;Port&gt;
Defines the port that the server will run on (default `3306`)

-u &lt;User&gt;, --user=&lt;User&gt;
Defines the server user (default `root`)

-p &lt;Password&gt;, --password=&lt;Password&gt;
Defines the server password (default ``)

-t &lt;Connection timeout&gt;, --timeout=&lt;Connection timeout&gt;
Defines the timeout, in seconds, used for connections
A value of `0` represents an infinite timeout (default `30`)

-r, --readonly
Disables modification of the database

-l &lt;Log level&gt;, --loglevel=&lt;Log level&gt;
Defines the level of logging provided
Options are: `debug`, `info`, `warning`, `error`, `fatal` (default `info`)

