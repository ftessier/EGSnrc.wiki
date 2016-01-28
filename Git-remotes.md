#### Checkout a remote collaborator's branch

When working with other developers, it proves useful from time to time to checkout a copy of a remote collaborator's branch, say to view changes or test a feature implemented on that branch. Say your collaborator works on a common file system, has login name `alice` and her EGSnrc repository is ~alice/EGSnrc. You want to checkout locally a copy of her `newfeature` branch:

```
cd /path/to/your/EGSnrc/repository
git remote add alice ~alice/EGSnrc
git fetch alice
    * [new branch]      master     -> alice/master
    * [new branch]      develop    -> alice/develop
    * [new branch]      newfeature -> alice/newfeature
git chechout -b newfeature alice/newfeature
    Branch newfeature set up to track remote branch newfeature from alice.
    Switched to a new branch 'newfeature'
```

At this point you will be on a local branch `newfeature` which tracks alice's remote newfeature branch. When you are done you can remove this branch and the remote with:

```
git branch -d newfeature
git remote rm alice
```

For more information on remotes, see https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes.