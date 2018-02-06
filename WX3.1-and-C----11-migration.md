# Migration to wxWidgets 3.1.1 and C++ 11

## Building wxWidgets

### macOS

```
mkdir build-release
cd build-release
../configure --with-cxx=11 --with-macosx-version-min=10.7 --enable-unicode --with-osx-cocoa --enable-aui --disable-debug --with-opengl --without-liblzma --without-subdirs
make -j2
sudo make install
```

## Building OpenCPN

### macOS

```
export MACOSX_DEPLOYMENT_TARGET=10.7
cmake -DOCPN_USE_LIBCPP=ON ..
```

To really support 10.7, libarchive and libcairo must be [built manually](https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:developer_manual:developer_guide:compiling_mac_osx#packaging_for_107_compatibility_on_modern_macos), not taken from Homebrew