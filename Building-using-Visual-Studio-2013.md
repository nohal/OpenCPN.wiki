# These notes are obsolete

## Building OpenCPN using Visual Studio 2013

## Prerequisities

* Get **Visual Studio 2013 Community Edition** or **Visual Studio 2013 Express for Windows Desktop** (with Update 4) from [https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
  * Install Visual Studio - you can disable all the optional features offered to save some space
* Get Git ([http://msysgit.github.io](http://msysgit.github.io))
  * Install and let it register in PATH
* Get Cmake ([http://www.cmake.org](http://www.cmake.org))
  * Install and let it register in PATH
* Get Poedit ([http://www.poedit.net](http://www.poedit.net))
  * Install
  * Add `C:\Program Files\Poedit\GettextTools\bin` to PATH
* Get NSIS Unicode 2.46.5 ([http://www.scratchpaper.com/](http://www.scratchpaper.com/))
  * Install

## Compiling wxWidgets

### From command line
Run the **Developer Command Prompt for VS2013**
```
set INCLUDE=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Include;%INCLUDE%
set PATH=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Bin;%PATH%
set LIB=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Lib;%LIB%
set CL=/D_USING_V120_SDK71_

set LINK=/SUBSYSTEM:WINDOWS,5.01

cd <WX_DIR>\build\msw
nmake -f makefile.vc BUILD=release SHARED=1 
```

### From Visual Studio IDE
Basically follow the instructions from [http://opencpn.org/ocpn/compiling_source_windows](http://opencpn.org/ocpn/compiling_source_windows)
* Apply the modifications described in the build instructions
* Open `wx_.dsw` in VS2013 and do the conversion

Now we will diverge a bit:
* Select all project from the **Project Explorer**, right-click, select **Properties**, Select **All Configurations** from the **Configuration:** dropdown on top and in **Configuration Properties** -> **Genereal** set the **Platform Toolset** to `Visual Studio 2013 - Windows XP (v120_xp)`

* In the properties of project **core**, add `GDIPlus.lib` into **Configuration Properties** -> **Linker** -> **Input** -> **Additional Dependencies** for both `DLL Unicode Debug` and `DLL Unicode Release` configurations 

Build `DLL Unicode Debug` and `DLL Unicode Release` targets

## Building OpenCPN
Follow the standard build instructions with the only difference, use the following command to configure the solution
```
cmake -T v120_xp ..
```