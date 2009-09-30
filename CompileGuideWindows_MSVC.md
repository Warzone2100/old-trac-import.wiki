# Windows Compile Guide (MSVC)

[[TOC]]

This will guide you through the steps necessary to compile Warzone on Windows using Microsoft Visual C++. Alternatively, there is a guide dedicated to compiling with MinGW, the [Windows Compile Guide (MinGW)](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#).

## Prerequesites

 * Current version of [TortoiseSVN](http://tortoisesvn.net/downloads)
 * GnuWin packages: [Flex](http://gnuwin32.sourceforge.net/packages/flex.htm) (version [2.5.4a-1](http://sourceforge.net/projects/gnuwin32/files/flex/2.5.4a-1/flex-2.5.4a-1.exe/download) will do the job), [Bison](http://gnuwin32.sourceforge.net/packages/bison.htm) (version [2.1](http://sourceforge.net/projects/gnuwin32/files/bison/2.1/bison-2.1.exe/download) is required at least), [GetText](http://gnuwin32.sourceforge.net/packages/gettext.htm) (version [0.14.4](http://sourceforge.net/projects/gnuwin32/files/gettext/0.14.4/gettext-0.14.4.exe/download) is good enough).
 * [Warzone Developer's Package](http://developer.wz2100.net/attachment/wiki/Windows_Compile_Guide_(MSVC)/warzone2100-devpkg-2.3-msvc90-20090801.7z)
 * [Microsoft Visual C++ 2008 Express Edtion](http://www.microsoft.com/express/vc/)
 
*Be Advised:* Many packages in GnuWin32 are badly out of date and you find may yourself updating them from a variety of sources as this project continues.

## Downloading the sourcecode

 * Create a directory where you want to store the Warzone sourcecode. You will need the path to the sourcecode, so remember it's location!
 * Right-click on it and choose “SVN Checkout…”
 * Set “URL of repository” to https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk, leave everything else as is and click OK.
 * TortoiseSVN will now checkout the current sourcecode from our SVN repository. This may take a while, especially on slow internet connections.

## Preparing

 1. Extract the Developer's Package into the directory where you have the Warzone 2100 sourcecode, right where the src\, data\, win32\ and other directories are. Note: You will find a "devpk" folder in the package, this will be a new folder in the root of the Warzone 2100 sourcecode folder.
 1. Open the Solution “Warzone2100.sln” or the Project “Warzone2100.vcproj” in win32\ folder (They were created using MSVC 2005, so a one-time conversion will be required on newer MSVC)
 1. Your environment PATH variable should include the “<path to GnuWin32>\bin” directory. This should be where your bison.exe, flex.exe and gettext files were installed.
 1. Under Properties –> Debugging –> Set your additional command line arguments. At a minimum you should specify the data directory using the --datadir commandline option. For e. g. --datadir D:\Programming\Warzone2100\data. You also should specify this directory as working directory.
 1. Select "Warzone2100" as start object
 1. Under Build -> Batch build... -> Mark all -> Build. Otherwise bison generates errors.

## Compile

Choose “Build / Solution” from the menu.

## Final steps

 * You may have to point Warzone to the correct data files by adding the --datadir commandline option
 * Take a look at the [Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Coding#) section.# Attachments

- [windows10_environment_variable_setting_0.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)
- [windows10_environment_variable_setting_1.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)
- [windows10_environment_variable_setting_2.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)
- [windows10_environment_variable_setting_3.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)
- [windows10_environment_variable_setting_4.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)
- [windows10_environment_variable_setting_5.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)
