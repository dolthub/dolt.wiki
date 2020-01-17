## Command

dolt branch - List, create, or delete branches

## Synopsis

```sh
dolt branch [--list] [-v] [-a]
dolt branch [-f] <branchname> [<start-point>]
dolt branch -m [-f] [<oldbranch>] <newbranch>
dolt branch -c [-f] [<oldbranch>] <newbranch>
dolt branch -d [-f] <branchname>...
```

## Description

If <b>--list</b> is given, or if there are no non-option arguments, existing branches are listed; the current branch will be highlighted with an asterisk. 

The command's second form creates a new branch head named &lt;branchname&gt; which points to the current <b>HEAD</b>, or &lt;start-point&gt; if given.

Note that this will create the new branch, but it will not switch the working tree to it; use "dolt checkout &lt;newbranch&gt;" to switch to the new branch.

With a <b>-m</b>, &lt;oldbranch&gt; will be renamed to &lt;newbranch&gt;. If &lt;newbranch&gt; exists, -f must be used to force the rename to happen.

The <b>-c</b> options have the exact same semantics as <b>-m</b>, except instead of the branch being renamed it will be copied to a new name.

With a <b>-d</b>, &lt;branchname&gt; will be deleted. You may specify more than one branch for deletion.

## Options

&lt;start-point&gt;
A commit that a new branch should point at.

--list
List branches

-f, --force
Reset <branchname> to <startpoint>, even if <branchname> exists already. Without -f, dolt branch refuses to change an existing branch. In combination with -d (or --delete), allow deleting the branch irrespective of its merged status. In combination with -m (or --move), allow renaming the branch even if the new branch name already exists, the same applies for -c (or --copy).

-c, --copy
Create a copy of a branch.

-m, --move
Move/rename a branch

-d, --delete
Delete a branch. The branch must be fully merged in its upstream branch.

--D
Shortcut for --delete --force.

-v, --verbose
When in list mode, show the hash and commit subject line for each head

-a, --all
When in list mode, shows remote tracked branches

