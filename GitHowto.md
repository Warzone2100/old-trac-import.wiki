(mainly c&p from irc)

Before you start check the version of git:

```
git --version
```

If you do not have at least 1.7 you may run into issues.
It's worth trying anyway, even if you don't have 1.7.

----

```
git clone git://github.com/Warzone2100/warzone2100.git
```


You'll get the whole repo with all branches with that.

When you've cloned the repo, do:

```
git checkout -b --track 3.0 origin/3.0
```

That'll make a local branch for 3.0 (you can do the same for master (trunk)). The --track option might be the default, if not, you can make it default with `git config branch.autosetupmerge true`.

Then you can do:

```
git checkout 3.0
```

(or master) to switch branches, and

```
git pull
```

will update the currently checked out branch to what's on the server.

If you have uncommitted local changes, you can "`git stash`" them, and "`git stash pop`" after the pull, or do "`git checkout -f`" to get rid of them.

If you committed your local changes, run:

```
git pull --rebase
```

to put them on top of the current revision instead of the one you started from. If you don't rebase, you'll create two branches which have to be merged together again. You can make the --rebase option default for new branches with `git config branch.autosetuprebase always`.
