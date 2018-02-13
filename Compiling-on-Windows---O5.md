# Compiling on Windows

## Prerequisities

### Visual Studio 2017

Get Visual Studio Community 2017 https://www.visualstudio.com/downloads/

Install. During the installation, select "Desktop development with C++" workload and make sure to include "Windows XP support for C++" component. 

### Git

- Get Git for Windows from https://gitforwindows.org
Install. We strongly suggest letting the installer register git in your PATH and selecting **Checkout as-is, Commit Unix LF** option as the **CR/LF behavior**.

### CMake

- Get the latest CMake installation packages from https://cmake.org
- Install and let it register in the PATH environment variable

### POedit

- Get the latest POedit installation package from https://poedit.net
- Install. Add **C:\Program Files (x86)\Poedit\GettextTools\bin** to your PATH.

### NSIS

- Get from http://nsis.sourceforge.net
- Install.

### wxWidgets

#### Prebuilt 

- Fast way to get started but not suitable for seriou
- Get the prebuilt wxWidgets dependencies used by OpenCPN's CI builds from https://sourceforge.net/projects/opencpnplugins/files/opencpn_packaging_data/wxWidgets-3.1.1.7z/download
- Extract to somewhere on your disk.
- Create **wxWIDGETS_ROOT_DIR** environment variable with a value of the path to which the archive above was just extracted.
  - Note that only Release libraries are included in the archive, you will not be able to produce a Debug build of OpenCPN

#### Building from source

Download the current source code release from https://github.com/wxWidgets/wxWidgets/releases (Read the instructions there, the Github source code zipball is not what you want)


### OpenCPN source code

### Prebuilt dependencies

Get https://sourceforge.net/projects/opencpnplugins/files/opencpn_packaging_data/OpenCPN_buildwin-4.99.7z/download

Extract into **<Your OpenCPN source tree>/buildwin**