### git color

Add this to your git config file for colorized output of git commands:

```
color.ui=auto
```

### git log

Add this to your git config file to decorate the log with branch names and to abbreviate commit hashes to seven characters:
```
log.decorate=full
log.abbrevcommit=true
```

To summarize one commit per line and show the commit tree:
```
git log --oneline --graph
```

To list files that have changed in each commit, along with diff statistics:
```
git log --stat
```

To show the detailed changes (patches) in each commit:
```
git log --patch
```
