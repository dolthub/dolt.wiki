## Command

dolt clone - Clone a data repository into a new directory

## Synopsis

```sh
dolt clone [-remote <remote>] [-branch <branch>]  [--aws-region <region>] [--aws-creds-type <creds-type>] [--aws-creds-file <file>] [--aws-creds-profile <profile>] <remote-url> <new-dir>
```

## Description

Clones a repository into a newly created directory, creates remote-tracking branches for each branch in the cloned repository (visible using dolt branch -a), and creates and checks out an initial branch that is forked from the cloned repository's currently active branch.

After the clone, a plain <b>dolt fetch</b> without arguments will update all the remote-tracking branches, and a <b>dolt pull</b> without arguments will in addition merge the remote branch into the current branch

This default configuration is achieved by creating references to the remote branch heads under refs/remotes/origin and by creating a remote named 'origin'.

## Options

--remote=&lt;name&gt;
Name of the remote to be added. Default will be 'origin'.

-b &lt;branch&gt;, --branch=&lt;branch&gt;
The branch to be cloned.  If not specified all branches will be cloned.

--aws-region=&lt;region&gt;


--aws-creds-type=&lt;creds-type&gt;


--aws-creds-file=&lt;file&gt;
AWS credentials file.

--aws-creds-profile=&lt;profile&gt;
AWS profile to use.

