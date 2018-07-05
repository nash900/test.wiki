# Git cmd

```

$ git clean -d -f
$ git clean -d -n

$ git reset --hard HEAD

$ git commit --amend

$ git stash save "name"
$ git stash pop

List remote branches
$ git branch -a
$ git branch -r

$ git checkout -t origin/branch_name

$ git tag -l "v1.4.2.*"
$ git tag -a v1.4 -m "my version 1.4"
$ git show v1.4
$ git push --tags

git fetch --unshallow

```

---

https://makandracards.com/makandra/527-squash-several-git-commits-into-a-single-commit

```
Easy mode: Reset your feature branch to the master state
git merge --squash <feature branch>
then finally do a git commit

Hard mode: Squash commits
git rebase -i master

pick fda59df commit 1           |   reword  fda59df commit 1
fixup x536897 commit 2
fixup  c01a668 commit 3
---
```

## Links:
https://www.codeschool.com/learn/git
https://git-scm.com/book/en/v2
http://gitready.com/