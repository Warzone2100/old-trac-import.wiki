This will guide you through the steps necessary to compile Warzone on Windows. Alternatively, there is a guide dedicated to compiling with MinGW, the [Windows Compile Guide (MinGW) ](https://github.com/Warzone2100/old-trac-import/wiki/Windows_Compile_Guide_(MinGW)#).

# Prerequesites
## General
 *Current version of TortoiseSVN from the TortoiseSVN project
 *Flex 2.5 and Bison 1.8 (Bison 2.1 will NOT work)
 *Warzone Developer's Package (Choose the MinGW or MSVC version)

## When using MinGW
 *Install MinGW 5.1.3 from the MinGW project
  *Candidate version is known to work.
  * You need to install Core, GCC, Binutils, Make, API and Runtime. Others are optional.
  *It helps to have MinSys in case you need to compile later versions of GnuWin32 packages.

## When using MSVC
 *Microsoft Visual C++, eg. the MSVC 2005 Express Edtion
 *Microsoft Platform SDK (~400mb)
 *Additional GnuWin packages: GetText, PNG Lib, Ogg and Zlib. The easiest way to get all of these is to use the GetGnuWin32 intalled which will download and install all the latest GNU Win Packages. You will need to downgrade Bison to 1.8. The supplied 2.1 will not work, 2.3 might work, but it is unreliable.
 *Be Advised: many packages in GnuWin32 are badly out of date and you find may yourself updating them from a variety of sources as this project continues

# Downloading the sourcecode

#Create a directory where you want to store the Warzone sourcecode. You will need the path to the sourcecode, so remember it's location!
#Right-click on it and choose “SVN Checkout…”
#Set “URL of repository” to svn://svn.gna.org/warzone/trunk, leave everything else as is and click OK
#TortoiseSVN will now checkout the current sourcecode from our SVN repository. This may take a while, especially on slow internet connections

# Preparing

## General
 *Extract the Developer's Package to a folder of your choice. Remember the location!

## MinGW
#Open the “makerules” folder in the newly checked out sourcecode directory
#Copy “config.mk.tmpl” to “config.mk” and change the settings and paths according to your needs
#Edit /trunk/makerules/config.mk :
#*Any line starting with ”#” is a comment, you should decoment the correct variables for your setup.
#*A common problem is that mingw, bison, and flex installers doesnt seem to setup the Path variable, in this case, type “set PATH=%PATH%;<mingw-bin-path>;<bison-and-flex-path>” in the console prompt.

## MSVC
#Open the Solution (Warzone2100.sln, MSVC 2005 or higher required) or the Project (Warzone2100.vcproj)
#Choose “Project / Properties” from the menu and change the “Additional Include directories” in “C/C++ / General” and “Additional Library directories” in “Linker / General” according to your setup. For MSVC 2005 Express Edition, also add user32.lib and advapi32.lib to the “Additional Dependencies” in “Linker / Input”
#Set your environment PATH variable to include:
#*The ”../GnuWin32/bin” directory. This should be where your bison.exe, flex.exe and gettext files were installed.
#*The Windows SDK /bin/ directory.
#Under Properties –> Debugging –> Set the Working directory to where your exe will compile.
#Under Properties –> Debugging –> Set your additional command line arguments. At a minimum you should specify the data directory using the --datadir commandline option

# Compile
## MinGW
#Open a Windows Terminal
#cd to the directory you checked out the source into
#type “mingw32-make -f Makefile.raw”
#You will find the exe in the “src” directory

## MSVC
 *Choose “Build / Solution” from the menu

# Final steps
 *Copy the “OpenAL32.dll”, “SDL.dll” and “wrap_oal.dll” files to the folder containing the exe.
 *You may have to point Warzone to the correct data files by adding the --datadir commandline option

[Category:Development ](https://github.com/Warzone2100/old-trac-import/wiki/Category:Development#)# Attachments

- [windows10_environment_variable_setting_0.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)
- [windows10_environment_variable_setting_1.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)
- [windows10_environment_variable_setting_2.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)
- [windows10_environment_variable_setting_3.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)
- [windows10_environment_variable_setting_4.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)
- [windows10_environment_variable_setting_5.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)
