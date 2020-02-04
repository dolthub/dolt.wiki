## Command

dolt pull - Fetch from and integrate with another repository or a local branch

## Synopsis

```sh
dolt pull <remote>
```

## Description

Incorporates changes from a remote repository into the current branch. In its default mode, **dolt pull** is shorthand for **dolt fetch** followed by **dolt merge &lt;remote&gt;/&lt;branch&gt;**.

More precisely, dolt pull runs dolt fetch with the given parameters and calls dolt merge to merge the retrieved branch heads into the current branch.

