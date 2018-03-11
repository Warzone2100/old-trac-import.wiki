[[PageOutline(2-4)]]

# Windows 10 MSVC Compile Guide for Warzone 2100 3.3+

## Installing Dependencies

### General requirements

* [Microsoft Visual Studio 2017](https://developer.microsoft.com/en-us/windows/downloads)
    * you need the fully-featured Visual Studio IDE installed. "Visual Studio Code" does not include the necessary support for building C++ Windows apps.
    * Microsoft Visual Studio 2015 works as well, but a newer version is recommended
    * the most convenient version to install is the "Community Edition"
* [CMake](https://cmake.org/download/) 3.10+
* [QT](https://www.qt.io/download) 5.9.1+ You must install Qt Script, too!
* [Git](https://git-scm.com/downloads)
* [7-Zip](http://www.7-zip.org/download.html)

### C/C++ libraries

Build dependencies are installed with [vcpkg](https://github.com/Microsoft/vcpkg) from Microsoft.

Open a new PowerShell window and change your working directory directory to the source code directory, e.g. by executing `cd C:\warzone2100`.

If you use a 64-bit version of Windows, you must set the environment variable "VCPKG_DEFAULT_TRIPLET" to "x64-windows".

You can set it temporarily inside PowerShell by executing `[Environment]::SetEnvironmentVariable("VCPKG_DEFAULT_TRIPLET", "x64-windows")`.

Yet it is preferable to set it system-wide. With Windows 10 the following steps are required:

1. Press "Windows+R" and type "sysdm.cpl" to open the "System Properties" settings window.
![windows10_environment_variable_setting_0.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)

2. In the new window labelled "Environment Variables", select the tab named "Advanced" and click on its "Environment Variables" button.
![windows10_environment_variable_setting_1.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)

3. Click the "New..." button for "System Variables".
![windows10_environment_variable_setting_2.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)

4. In the new popup window, fill the "Variable name" field with "VCPKG_DEFAULT_TRIPLET" and the "Variable value" field with "x64-windows".
Then press the "OK" button to confirm your entries.
![windows10_environment_variable_setting_3.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)

5. Close the window named "Environment Variables" by pressing its "OK" button.
![windows10_environment_variable_setting_4.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)

6. Close the window named "System Properties" by pressing its "OK" button.
![windows10_environment_variable_setting_5.png](/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)

Afterwards, execute the script `get-dependencies.ps1` in the PowerShell window.

## Compilation

Determine where Visual Studio's Qt is installed on your system, e.g. in "C:\Qt\5.10.1\msvc2017_64" as assumed by this tutorial.
The correct location for your system will be required for the variable "CMAKE_PREFIX_PATH".

If you are using a 64-bit version of Windows, run
```
cmake . -DCMAKE_TOOLCHAIN_FILE="vcpkg\scripts\buildsystems\vcpkg.cmake" -DCMAKE_PREFIX_PATH="C:\Qt\5.10.1\msvc2017_64" -Bbuild -G "Visual Studio 15 2017" -DCMAKE_GENERATOR_PLATFORM="x64"`.
```

Otherwise, execute
```
cmake . -DCMAKE_TOOLCHAIN_FILE="vcpkg\scripts\buildsystems\vcpkg.cmake" -DCMAKE_PREFIX_PATH="C:\Qt\5.10.1\msvc2017_64" -Bbuild -G "Visual Studio 15 2017"`.
```

Afterwards, run:
 * `cmake --build build --config Release` for a release build or
 * `cmake --build build --config Debug` for a debug build (which is the default)# Attachments

- [windows10_environment_variable_setting_0.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_0.png)
- [windows10_environment_variable_setting_1.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_1.png)
- [windows10_environment_variable_setting_2.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_2.png)
- [windows10_environment_variable_setting_3.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_3.png)
- [windows10_environment_variable_setting_4.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_4.png)
- [windows10_environment_variable_setting_5.png](https://github.com/Warzone2100/old-trac-wiki-data/raw/main/attachments/wiki/CompileGuideWindows/MSVC/windows10_environment_variable_setting_5.png)
