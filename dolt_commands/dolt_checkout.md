## Command

dolt checkout - Switch branches or restore working tree tables

## Synopsis

```sh
dolt checkout <branch>
dolt checkout <table>...
dolt checkout -b <new-branch> [<start-point>]
```

## Description

Updates tables in the working set to match the staged versions. If no paths are given, dolt checkout will also update HEAD to set the specified branch as the current branch.

dolt checkout &lt;branch&gt;
   To prepare for working on &lt;branch&gt;, switch to it by updating the index and the tables in the working tree, and by pointing HEAD at the branch. Local modifications to the tables in the working
   tree are kept, so that they can be committed to the &lt;branch&gt;.

dolt checkout -b &lt;new_branch&gt; [&lt;start_point&gt;]
   Specifying -b causes a new branch to be created as if dolt branch were called and then checked out.

dolt checkout &lt;table&gt;...
  To update table(s) with their values in HEAD 

## Options

--b=&lt;branch&gt;
Create a new branch named <new_branch> and start it at <start_point>.

