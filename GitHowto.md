# Git How to
[[TOC]]
## Check Your Version
Before you start check the version of git:

```
git --version
```

If you do not have at least 1.7 you may run into issues.
It's worth trying anyway, even if you don't have 1.7.

## Get a Local Copy
```
git clone git://github.com/Warzone2100/warzone2100.git
```

You'll get the whole repo with all branches with that.

## Creating a Local Branch
When you've cloned the repo, do:

```
git checkout -b --track master origin/master
```

That'll make a local branch for master (you can do the same for qt or any of the others). The --track option might be the default, if not, you can make it default with `git config branch.autosetupmerge true`.

## Switching Branches
Then you can do:

```
git checkout master
```

(or qt) to switch branches.

## Updating Branches
```
git pull
```

will update the currently checked out branch to what's on the server.

### Managing Local Changes
If you have uncommitted local changes, you can "`git stash`" them, and "`git stash pop`" after the pull, or do "`git checkout -f`" to get rid of them.

If you committed your local changes, run:

```
git pull --rebase
```

to put them on top of the current revision instead of the one you started from. If you don't rebase, you'll create two branches which have to be merged together again. You can make the --rebase option default for new branches with `git config branch.autosetuprebase always`.

Caution: ONLY rebase local commits! If you have already pushed them to a public repo, use merge instead.

## Making Your Local Changes Public
The best way to to do this is to [fork the repo](http://help.github.com/forking/) [on github](https://github.com/Warzone2100/warzone2100) (you will need to have an [account](http://github.com/signup) there).

If you have something that you want to see included in the main repo you should make a [pull request](http://help.github.com/pull-requests/) and make a [/newticket?type=patch ticket] that links to it and describes what you are requesting.
