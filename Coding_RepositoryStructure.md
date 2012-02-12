## Repository Structure or: What Goes Where?

(If you don't know some of the terms used here, or how to actually handle branches, merges etc., see the links on [GitHowto](https://github.com/Warzone2100/old-trac-import/wiki/GitHowto))

We have three main branches:

 * `3.1` is the current release branch, which only receives bugfixes and necessary maintenance commits. Especially after the release of 3.1.0, no commit here should break compatibility of the config folder (maps, mods, savegames...)
 * `master`, where development for the next release happens
 * `bugfixes`, where commits for both `master` and `3.1` go, this is merged periodically into `master` and `3.1`.

All those should always compile and work reasonably well, especially the release branch (that and `master` are autobuilt by the buildbot). For work that would destabilize `master` too much or delay the next release, using a separate branch is strongly suggested. The `bugfixes` branch was introduced so that a commit always can be referred to by one hash, regardless of the branch it is in.
