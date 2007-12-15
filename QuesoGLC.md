QuesoGLC (the OpenGL Character Renderer) allows Warzone 2100 to use TrueType fonts instead of the original bitmapped fonts. Beyond the ease of changing the appearance of text, this further allows for support of languages that utilize many non-ASCII characters.

## Installation Issues

### Debian-based Linux Distributions

In Debian (and appearantly Ubuntu), libglc is not available from even the official Debian experimental repository.  Because of this, `apt-get build-dep warzone2100` will not get all of the dependencies needed to compile recent svn revisions.

## Method 1

However, using http://sourceforge.net/forum/forum.php?forum_id=465578 as a source, the following steps may be employed (# denotes root access, $ denotes unprivledged user access):

<pre>
# `echo "deb-src http://mentors.debian.net/debian unstable main contrib non-free" >> /etc/apt/sources.list`
# `aptitude update`
# `apt-get build-dep quesoglc`
$ `fakeroot apt-get --build source quesoglc` (root, or appearant root capabilities are required to set file permissions during the package build)
# `dpkg -i libglc-*` (if the above fails due to a libc6 version dependency error, and libc6 is at least 2.7-x, run `dpkg --force-depends-version -i libglc-*`)
</pre>

Now you should be able to build Warzone.

## Method 2

This worked fine for me, but some people might run into dependency problems. configure will complain if that is the case, and you will probably need to install checkinstall.
 * Download the sources from http://quesoglc.sourceforge.net/
 * Extract into a folder
 * ./configure
 * make
 * sudo checkinstall make install
 * ldconfig

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)
