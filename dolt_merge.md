## Command

dolt merge - Join two or more development histories together

## Synopsis

```sh
dolt merge <branch>
dolt merge --abort
```

## Description

Incorporates changes from the named commits (since the time their histories diverged from the current branch) into the current branch.

The second syntax ("<b>dolt merge --abort</b>") can only be run after the merge has resulted in conflicts. git merge --abort will abort the merge process and try to reconstruct the pre-merge state. However, if there were uncommitted changes when the merge started (and especially if those changes were further modified after the merge was started), dolt merge --abort will in some cases be unable to reconstruct the original (pre-merge) changes. Therefore: 

<b>Warning</b>: Running dolt merge with non-trivial uncommitted changes is discouraged: while possible, it may leave you in a state that is hard to back out of in the case of a conflict.

## Options

--abort
Abort the current conflict resolution process, and try to reconstruct the pre-merge state.

If there were uncommitted working set changes present when the merge started, dolt merge --abort will be unable to reconstruct these changes. It is therefore recommended to always commit or stash your changes before running git merge.

