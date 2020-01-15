## Command

dolt remote - Manage set of tracked repositories

## Synopsis

```sh
dolt remote [-v | --verbose]
dolt remote add [--aws-region <region>] [--aws-creds-type <creds-type>] [--aws-creds-file <file>] [--aws-creds-profile <profile>] <name> <url>
dolt remote remove <name>
```

## Description

With no arguments, shows a list of existing remotes. Several subcommands are available to perform operations on the remotes.

<b>add</b>
Adds a remote named &lt;name&gt; for the repository at &lt;url&gt;. The command dolt fetch &lt;name&gt; can then be used to create and update remote-tracking branches &lt;name&gt;/&lt;branch&gt;.

The &lt;url&gt; parameter supports url schemes of http, https, aws, gs, and file.  If a url scheme does not prefix the url then https is assumed.  If the &lt;url&gt; paramenter is in the format &lt;organization&gt;/&lt;repository&gt; then dolt will use the remotes.default_host from your configuration file (Which will be dolthub.com unless changed).

AWS cloud remote urls should be of the form aws://[dynamo-table:s3-bucket]/database.  You may configure your aws cloud remote using the optional parameters aws-region, aws-creds-type, aws-creds-file.

aws-creds-type specifies the means by which credentials should be retrieved in order to access the specified cloud resources (specifically the dynamo table, and the s3 bucket). Valid values are 'role', 'env', or 'file'.

	role: Use the credentials installed for the current user
	env: Looks for environment variables AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY
	file: Uses the credentials file specified by the parameter aws-creds-file

GCP remote urls should be of the form gs://gcs-bucket/database and will use the credentials setup using the gcloud command line available from Google
The local filesystem can be used as a remote by providing a repository url in the format file://absolute path. Seehttps://en.wikipedia.org/wiki/File_URI_scheme for details.

<b>remove, rm</b>
Remove the remote named &lt;name&gt;. All remote-tracking branches and configuration settingsfor the remote are removed.

## Options

&lt;region&gt;
cloud provider region associated with this remote.

&lt;creds-type&gt;
credential type.  Valid options are role, env, and file.  See the help section for additional details.

&lt;profile&gt;
AWS profile to use.

-v, --verbose
When printing the list of remotes adds additional details.

--aws-region=&lt;region&gt;


--aws-creds-type=&lt;creds-type&gt;


--aws-creds-file=&lt;file&gt;
AWS credentials file

--aws-creds-profile=&lt;profile&gt;
AWS profile to use

