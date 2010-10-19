(mainly c&p from irc)


```
git clone git://gitorious.org/warzone2100/mainline.git
```


You'll get the whole repo with all branches with that.

When you've cloned the repo, do:

```
git checkout -b --track pre-3.0 origin/pre-3.0
```

That'll make a local branch for pre-3.0 (you can do the same for master (trunk)).

Then you can do:

```
git checkout pre-3.0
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

to put them on top of the current revision instead of the one you started from. If you don't rebase, you'll create two branches which have to be merged together again.
