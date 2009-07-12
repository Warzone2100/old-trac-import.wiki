# Windows Compile Guide (MSVC)

[[TOC]]

```
#!div style="color: red; font-size: large; font-weight: bold;"
Information: The information provided on this page is out of date and needs a major overhaul!
```

This will guide you through the steps necessary to compile Warzone on Windows using Microsoft Visual C++. Alternatively, there is a guide dedicated to compiling with MinGW, the [Windows Compile Guide (MinGW) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#).

## Prerequesites
 *Current version of [TortoiseSVN](http://tortoisesvn.net/downloads)
 *[Flex 2.5](http://gnuwin32.sourceforge.net/packages/flex.htm) and [Bison 1.8](http://gnuwin32.sourceforge.net/packages/bison.htm) (Bison 2.1 will NOT work)
 *[Warzone Developer's Package](http://download.gna.org/warzone/development/devpkg/2.1/msvc80/)
 *Microsoft Visual C++, eg. the [MSVC 2008 Express Edtion](http://www.microsoft.com/express/vc/)
 *[Microsoft Platform SDK](http://www.microsoft.com/downloads/details.aspx?familyid=0baf2b35-c656-4969-ace8-e4c0c0716adb) (~400mb)
 *Additional GnuWin packages: GetText, PNG Lib, Ogg and Zlib. The easiest way to get all of these is to use the GetGnuWin32 intalled which will download and install all the latest GNU Win Packages. You will need to downgrade Bison to 1.8. The supplied 2.1 will not work, 2.3 might work, but it is unreliable.
 *Be Advised: Many packages in GnuWin32 are badly out of date and you find may yourself updating them from a variety of sources as this project continues

## Downloading the sourcecode

#Create a directory where you want to store the Warzone sourcecode. You will need the path to the sourcecode, so remember it's location!
#Right-click on it and choose “SVN Checkout…”
#Set “URL of repository” to https://warzone2100.svn.sourceforge.net/svnroot/warzone2100/trunk, leave everything else as is and click OK
#TortoiseSVN will now checkout the current sourcecode from our SVN repository. This may take a while, especially on slow internet connections

## Preparing

# Extract the Developer's Package into the directory where you have the Warzone 2100 sourcecode, right where the src/ and data/ directories are.
#Open the Solution (Warzone2100.sln, MSVC 2005 or higher required) or the Project (Warzone2100.vcproj)
#Set your environment PATH variable to include:
#*The ”../GnuWin32/bin” directory. This should be where your bison.exe, flex.exe and gettext files were installed.
#*The Windows SDK /bin/ directory.
#Under Properties –> Debugging –> Set the Working directory to where your exe will compile.
#Under Properties –> Debugging –> Set your additional command line arguments. At a minimum you should specify the data directory using the --datadir commandline option

## Compile
 *Choose “Build / Solution” from the menu

## Final steps
 *Copy the “OpenAL32.dll”, “SDL.dll” and “wrap_oal.dll” files to the folder containing the exe.
 *You may have to point Warzone to the correct data files by adding the --datadir commandline option

[Category:Coding ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Coding#)# Attachments

- [windows10_environment_variable_setting_0.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)
- [windows10_environment_variable_setting_1.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)
- [windows10_environment_variable_setting_2.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)
- [windows10_environment_variable_setting_3.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)
- [windows10_environment_variable_setting_4.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)
- [windows10_environment_variable_setting_5.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)
