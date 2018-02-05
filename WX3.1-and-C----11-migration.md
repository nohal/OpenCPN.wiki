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

```
cmake -DOCPN_USE_LIBCPP=ON ..
```