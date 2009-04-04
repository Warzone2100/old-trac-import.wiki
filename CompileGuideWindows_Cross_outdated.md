# Windows Cross Compile Guide

## Preface

This guide describes how to use a cross compiler on a Unix system to build a Windows installer. Any of the BSDs and GNU/Linux distributions should work (given enough work). In this guide, however, I will focus on building with a [Debian Squeeze](http://wiki.debian.org/DebianSqueeze) system.

## Lets Get Started

### Required Packages

On Debian you will need the `mingw32` (= 3.4.5.20060117.1.dfsg-2), `mingw32-binutils` (= 2.16.91-20060119.1-1) and `mingw32-runtime` (= 3.13-1) packages. The package versions are those which I use. For the purpose of compiling alone, more recent versions will work. However, the Windows debug dumper will, at this time, not work when built with more recent versions (see #343). To get these older versions, you may have to build them yourself (get the source packages for these older versions and use "dpkg-buildpackage" to build them).

### Build Configuration

One of the first things you'll have to do is to create a configuration file for your build environment, called `__BUILD_CONFIG.USER`. On my system this file looks like this:
```
#!sh
PREFIX="${HOME}/svn/warzone/devpkg-2.1"
CROSSCOMPILETARGET=i586-mingw32msvc
```

The first line, `PREFIX`, tells our cross compile build scripts where it can find the [attachment:devpkg-2.1.crosswin.tar.lzma developer package enabled for cross compiling].

The second line, `CROSSCOMPILETARGET`, then tells the scripts which target system (aka ./configure --host) to build for. This should be the so called "host triplet", this is the prefix to your cross compiler. E.g. on my system my Windows C cross compiler is known as `i586-mingw32msvc-gcc`, while the C++ compiler is known as `i586-mingw32msvc-g++`. It is this prefix that is used for the both of them (without the last dash) that you should use as `CROSSCOMPILETARGET`.

### Preparing The Source

At this point you should checkout a copy of the source tree. I'm not going to describe how that is done sine it is described elsewhere on this [TitleIndex wiki].

When you have a copy of the source tree you will need to put a copy or a symlink of `__BUILD_CONFIG.USER` in the `win32` directory.

### Compiling

You can now start the cross compilation process by changing to the "win32" directory and invoking the `__BUILD_SCRIPT` script. You can pass several parameters to this script. All parameters that aren't handled directly by the script itself, will instead be passed to the ./configure script. These are all options handled by the `__BUILD_SCRIPT` script:

 `debug`::
   Produces a debug build.
 `debug-relaxed`::
   Same as `debug` but doesn't abort the build when warnings are encountered (you usually want this instead of `debug`).
 `installer`::
   Produce an installer of the build.
 `-j3`::
   Compile using 3 threads. Depending on the amount of CPU cores and memory you have this may speed up or slow down the build.

### Finishing Off

After compilation was successful, the Warzone 2100 executable can be found as src/warzone2100.exe. If you specified to build an installer, it can be found as pkg/nsis/warzone2100-*.exe.# Attachments

- [devpkg-2.1.crosswin.tar.lzma](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/Cross-outdated/devpkg-2.1.crosswin.tar.lzma)
