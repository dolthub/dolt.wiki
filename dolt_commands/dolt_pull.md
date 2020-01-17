## Command

dolt pull - Fetch from and integrate with another repository or a local branch

## Synopsis

```sh
dolt pull <remote>
```

## Description

Incorporates changes from a remote repository into the current branch. In its default mode, <b>dolt pull</b> is shorthand for <b>dolt fetch</b> followed by <b>dolt merge &lt;remote&gt;/&lt;branch&gt;</b>.

More precisely, dolt pull runs dolt fetch with the given parameters and calls dolt merge to merge the retrieved branch heads into the current branch.

