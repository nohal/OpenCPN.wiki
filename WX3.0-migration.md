# Getting and compiling wxWidgets (Windows)
* Get the latest 3.0 release from http://wxwidgets.org/downloads/ (at the time of this writing 3.0.2)
* Uncompress to your drive (we will assume to ```C:\wxWidgets-3.0.2```)
* Run the **Developer Command Prompt for VS2013**
* Set the environment to produce binaries compatible with Windows XP
```
set INCLUDE=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Include;%INCLUDE%
set PATH=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Bin;%PATH%
set LIB=%ProgramFiles(x86)%\Microsoft SDKs\Windows\7.1A\Lib;%LIB%
set CL=/D_USING_V120_SDK71_
set LINK=/SUBSYSTEM:WINDOWS,5.01
```
* Go to your wxWidgets build tree ```cd C:\wxWidgets-3.0.2\build\msw``` and build both release and debug configurations
```
nmake -f makefile.vc BUILD=release SHARED=1 
nmake -f makefile.vc BUILD=debug SHARED=1 
```
## From Visual Studio IDE
**This option is more work and not needed for 99% of people.**
We really mean the previous sentence, do not use this method if you are not familiar with the working of VisualStudio and C++ development - the problems you might face are absolutely not needed if you just want to get a trace of an OpenCPN crash...
You have been warned, but if it was not enough, read on.
* The rest in Building-using-Visual-Studio-2013

# Building OpenCPN
* Go to your work directory and get the source by cloning the Git repository (We suggest you read at least the very basics at http://git-scm.com/documentation - really)
```
git clone https://github.com/OpenCPN/OpenCPN.git
```
* In case you want to create the setup package from your Release builds, you must get http://sourceforge.net/projects/opencpnplugins/files/opencpn_packaging_data/OpenCPN_buildwin.7z/download and extract the archive into your toplevel OpenCPN source directory created by the clone operation above. The archive contains some binary files needed to produce the installer. In case you just want to develop/debug OpenCPN, this step is not needed at all.
* Create the build directory and generate the files needed to build OpenCPN
```
mkdir C:\work\OpenCPN\build
cd C:\work\OpenCPN\build
cmake -T v120_xp ..
```

## Building from Visual Studio IDE
Open the solution file generated earlier by cmake in your build directory (```C:\work\OpenCPN\build\OpenCPN.sln```), in the Solution Explorer right-click on the **opencpn** project and select **Set as Startup Project** from the context menu. Then you can build, run and debug OpenCPN as any other piece of software.

## Building from command line
To build OpenCPN from the command line, stay in your build directory and issue one of the following commands depending on whether you want to perform Debug or Release build.
* Debug build: ```cmake --build . --config debug --target package```
* Release build: ```cmake --build . --config release --target package```

# TODO

* **DONE:** Include the wx3 DLLs in the Windows setup package
* **DONE:** Redesign the packaging to include the VC DLLs directly
* **DONE:** Prepare external package with the packaging dependencies to save space in the source repository
* Bump the plugin API?
* Detect plugins using wx2.8 and defer their loading
* Rebuild ocpn_gltest1.exe with wx3, otherwise we would have to bundle also the wx2.8 DLLs (core, custom and gl)
* Migrate to NSIS3?