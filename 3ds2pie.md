## Compiling on Debian Linux

You need to have the following packages installed:

 * libqt4-dev (maybe an earlier version of libqt would work),
 * lib3ds-dev
 * build-essential

After that, as an unprivledged user, run the follwing in 3ds2pie source directory:

<nowiki>
qmake
make
</nowiki>

In that directory, you now should have a binary named 3ds2pie_gui
