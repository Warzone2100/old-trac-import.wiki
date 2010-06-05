[[TOC]]

# Windows Cross Compile Guide

### Preface

This guide describes how to cross-compile Warzone for Windows on Linux (starting with [8841] for trunk, [8851] for 2.3, older instructions below). Instructions are for a Debian unstable system, but should be easy to adapt for other distros.

### Requirements

You need the following packages: `mingw32-runtime`, `mingw32-binutils`, and either the old `mingw32` or `gcc-mingw32` (at least version 4.4.2-2), plus of course the Warzone source and the usual build tools (autoconf, automake, make... using [ccache](http://packages.debian.org/ccache) is not required, but very recommended). All other dependencies are downloaded during the build process.

### Configuration

For preparation, run "`./autogen.sh`", and to build an installer with correct translations "`./configure && make && make -Cpo update-po && make distclean`" (this is necessary until #1473 is fixed).

You can configure the build with a `win32/__BUILD_CONFIG.USER` file, though currently there is only one relevant option, `HOST_TRIPLET`. This depends on the configuration of the used cross-compiler, on Debian unstable, this would be `HOST_TRIPLET=i586-mingw32msvc` which is already the default, you only need to set this if you need a different prefix. You can also put it in the command: "`win32/__BUILD_SCRIPT HOST_TRIPLET=i586-mingw32msvc`".

### Building etc.

The whole process is handled by `win32/__BUILD_SCRIPT` (run it like that from the top of the source tree, or as `./__BUILD_SCRIPT` from the win32 dir). For a simple build of the game you don't need any options (except the host triplet mentioned above). To build an installer, you also need the `nsis` package, and the `--enable-installer` option. If you want to use other options for the configure script, just pass them to the build script.

**Note:** If you make a version for other people to use, please add `--with-distributor=<your name/website>`, so that we know where builds are from when people send us crashdumps.

After a successful compile run, the binary is located in `win32/build/src/warzone2100.exe`, the installer in `win32/build/pkg/nsis/`.

To remove the compiled files use the `clean` option to the script, `very-clean` also removes the downloaded sources. Those are saved in `win32/downloads` (except for QuesoGLC, which gets exported from SVN to win32/libs/quesoglc).






## Old version

### Preface

This guide describes how to use a cross compiler on a Unix system to build a Windows installer. Any of the BSDs and GNU/Linux distributions should work (given enough work). In this guide, however, I will focus on building with a [Debian Squeeze](http://wiki.debian.org/DebianSqueeze) system.

### Lets Get Started

#### Required Packages

On Debian you will need the `mingw32` (= 3.4.5.20060117.1.dfsg-2), `mingw32-binutils` (= 2.16.91-20060119.1-1) and `mingw32-runtime` (= 3.13-1) packages. The package versions are those which I use. For the purpose of compiling alone, more recent versions will work. However, the Windows debug dumper will, at this time, not work when built with more recent versions (see #343). To get these older versions, you may have to build them yourself (get the source packages for these older versions and use "dpkg-buildpackage" to build them).

#### Build Configuration

One of the first things you'll have to do is to create a configuration file for your build environment, called `__BUILD_CONFIG.USER`. On my system this file looks like this:
```
#!sh
PREFIX="${HOME}/svn/warzone/devpkg-2.1"
CROSSCOMPILETARGET=i586-mingw32msvc
```

The first line, `PREFIX`, tells our cross compile build scripts where it can find the [attachment:devpkg-2.1.crosswin.tar.lzma developer package enabled for cross compiling].

The second line, `CROSSCOMPILETARGET`, then tells the scripts which target system (aka ./configure --host) to build for. This should be the so called "host triplet", this is the prefix to your cross compiler. E.g. on my system my Windows C cross compiler is known as `i586-mingw32msvc-gcc`, while the C++ compiler is known as `i586-mingw32msvc-g++`. It is this prefix that is used for the both of them (without the last dash) that you should use as `CROSSCOMPILETARGET`.

#### Preparing The Source

At this point you should checkout a copy of the source tree. I'm not going to describe how that is done sine it is described elsewhere on this [TitleIndex wiki].

When you have a copy of the source tree you will need to put a copy or a symlink of `__BUILD_CONFIG.USER` in the `win32` directory.

#### Compiling

You can now start the cross compilation process by changing to the "win32" directory and invoking the `__BUILD_SCRIPT` script. You can pass several parameters to this script. All parameters that aren't handled directly by the script itself, will instead be passed to the ./configure script. These are all options handled by the `__BUILD_SCRIPT` script:

 `debug`::
   Produces a debug build.
 `debug-relaxed`::
   Same as `debug` but doesn't abort the build when warnings are encountered (you usually want this instead of `debug`).
 `installer`::
   Produce an installer of the build.
 `-j3`::
   Compile using 3 threads. Depending on the amount of CPU cores and memory you have this may speed up or slow down the build.

#### Finishing Off

After compilation was successful, the Warzone 2100 executable can be found as src/warzone2100.exe. If you specified to build an installer, it can be found as pkg/nsis/warzone2100-*.exe.# Attachments

- [devpkg-2.1.crosswin.tar.lzma](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross-outdated/devpkg-2.1.crosswin.tar.lzma)
