{[[span(*Attention: The devpkg is under construction! Please wait...*, style=color: red; font-size: 120%)]]}

# Windows Compile Guide (MSVC)

[[TOC]]

This will guide you through the steps necessary to compile Warzone on Windows using Microsoft Visual C++. Alternatively, there is a guide dedicated to compiling with MinGW, the [Windows Compile Guide (MinGW)](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#).

## Prerequesites
 * Current version of [TortoiseSVN](http://tortoisesvn.net/downloads)
 * [Flex](http://gnuwin32.sourceforge.net/packages/flex.htm) (Version [2.5.4a-1](http://sourceforge.net/projects/gnuwin32/files/flex/2.5.4a-1/flex-2.5.4a-1.exe/download)) and [Bison](http://gnuwin32.sourceforge.net/packages/bison.htm) (Version [2.1](http://sourceforge.net/projects/gnuwin32/files/bison/2.1/bison-2.1.exe/download) is required at least)
 * [Warzone Developer's Package](http://download.gna.org/warzone/development/devpkg/2.1/msvc80/)
 * [Microsoft Visual C++ 2008 Express Edtion](http://www.microsoft.com/express/vc/)
 * Additional GnuWin packages: GetText, PNG Lib, Ogg and Zlib. The easiest way to get all of these is to use the GetGnuWin32 intalled which will download and install all the latest GNU Win Packages.
 
*Be Advised:* Many packages in GnuWin32 are badly out of date and you find may yourself updating them from a variety of sources as this project continues.

## Downloading the sourcecode

 * Create a directory where you want to store the Warzone sourcecode. You will need the path to the sourcecode, so remember it's location!
 * Right-click on it and choose “SVN Checkout…”
 * Set “URL of repository” to https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk, leave everything else as is and click OK.
 * TortoiseSVN will now checkout the current sourcecode from our SVN repository. This may take a while, especially on slow internet connections.

## Preparing

 1. Extract the Developer's Package into the directory where you have the Warzone 2100 sourcecode, right where the src/ and data/ directories are.
 1. Open the Solution “Warzone2100.sln” or the Project “Warzone2100.vcproj” (They were created using MSVC 2005, so a conversion will be required on newer MSVC)
 1. Your environment PATH variable should include the “../GnuWin32/bin” directory. This should be where your bison.exe, flex.exe and gettext files were installed.
 1. Under Properties –> Debugging –> Set your additional command line arguments. At a minimum you should specify the data directory using the --datadir commandline option

## Compile
Choose “Build / Solution” from the menu.

## Final steps
 * Copy the “OpenAL32.dll”, “SDL.dll” and “wrap_oal.dll” files to the folder containing the exe.
 * You may have to point Warzone to the correct data files by adding the --datadir commandline option
 * Take a look at the [Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Coding#) section.# Attachments

- [windows10_environment_variable_setting_0.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)
- [windows10_environment_variable_setting_1.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)
- [windows10_environment_variable_setting_2.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)
- [windows10_environment_variable_setting_3.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)
- [windows10_environment_variable_setting_4.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)
- [windows10_environment_variable_setting_5.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)
