# Commit Guidelines
[[TOC]]
## General Guidelines
 * Try to break larger changes into smaller patches/commits when possible.
 * Do not mix unrelated cleanup and feature changes or bug fixes in the same patch/commit.
 * Please make sure the commit message starts with a short one-line description (ideally less than 80 characters) of the changes. That makes it much easier to find commits or write a good changelog.


## Guidelines for Non Member Contributions
 0. [Install git](http://help.github.com/git-installation-redirect) if it is not already installed.
 1. If you have no idea how to use git you may want to read [Git for beginners: The definitive practical guide](http://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide) and our [GitHowto](https://github.com/Warzone2100/old-trac-import/wiki/GitHowto#); the rest of these steps assume some basic knowledge of git and the presence of a local clone made as described on the [GitHowto](https://github.com/Warzone2100/old-trac-import/wiki/GitHowto#geta-local-copy).
 2. Read the [CompileGuide](https://github.com/Warzone2100/old-trac-import/wiki/CompileGuide) (and the guide for your operating system).
 3. Get setup on [github](http://github.com/).
  1. If you do not already have a github account, [get one](http://github.com/signup).
  2. [Generate a keypair](http://help.github.com/key-setup-redirect).
  3. [Set your user and email in git](http://help.github.com/git-email-settings); this is very important because it controls how you get credited!
  4. [Fork](http://help.github.com/forking) the [Warzone Repo](https://github.com/Warzone2100/warzone2100) on github.
  5. Set up your personal fork to mirror your local repo.
```
git remote add --mirror=push <name> <ssh-url-to-your-fork>
```
 4. Create a [local branch](https://github.com/Warzone2100/old-trac-import/wiki/GitHowto#creatinga-local-branch) to hold your changes.
  * If your commits address a existing ticket add a line at the end of your commit messages that says: `Refs:1234` or `Fixes:1234` (for #1234) as appropriate (see [command guidelines](http://pastebin.com/mQwGgeDR) for more details).
  * For a more general guide to writing really good commit messages, please read [this guide](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).

 6. On your local branch do `git rebase -i HEAD~x` where x is how many commits in your patch.
  * This allows you to squish (merge) all **related** commits into one commit, so you can squish your bug fix commit that was found a bit later into the main commit, and fix your commit descriptions as well.
  * This is not meant to squish unrelated things together, in fact, **don't do that! **  We want one commit for each fix. We don't want multiple unrelated commits merged into one commit!
 7. Use `git diff --check` before you commit or `git show --check` after you commit to check for whitespace errors. You can also run `astyle` to be compliant with the (slightly outdated) [Coding Style](https://github.com/Warzone2100/old-trac-import/wiki/CodingStyle#).
 8. Now, you should do a `git fetch origin` so you stay up to date on all the happenings in the main repo.
  * Once you have done this, do a `git rebase origin/master` (or `origin/bugfixes` if that is the branch you want your work added to) so it will reapply your patches on TOP of the branch you are working on.  Hopefully, you didn't get conflicts.  If you did, fix them.

 9. Push your commits to your fork.
```
git push <name>
```
 9. **Make a [/newticket?type=patch ticket] that gives a high level overview of your changes.**
  * Or add it to an existing ticket as appropriate.
  * Create and attach your patch as either a diff or a **patch serial** (preferred) to the ticket.
  * Include a descriptive summary of the changes, and also a short sentence that can be used in the changelog (see [this guide](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) for formatting help).
  * If any of this seems difficult `git request-pull` is a great starting point for what you should put in the ticket.


Once you have done this your changes will be reviewed; they may be accepted as is or modification and/or clarification may be requested before they are merged in.

If you think your changes may be controversial make a forum thread about it, so you can get some feedback.

