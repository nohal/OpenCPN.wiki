Let's assume we want to build everything under ```c:\work```

```
cd c:\work
```

# ZLIB
Get zlib from http://www.gzip.org/zlib/ and extract to c:\work\zlib-src
```
cd zlib-src
mkdir build
cd build
cmake -T v120_xp ..
```
Edit ```install.cmake``` and replace all the occurences of ```C:/Program Files/zlib``` with ```c:/work/deps```
```
cmake --build . --config release --target install
```

# OpenSSL
Get OpenSSL from http://www.openssl.org/ and extract to c:\work\openssl-src
```
cd openssl-src
perl Configure VC-WIN32 no-asm --prefix=c:\work\deps
```
Edit ```utils\mk1mf.pl```, adding
```
\s/\r$//; #remove carriage return too!
```
after ```chop;``` (line 343 in openssl 1.0.2a)
Edit Makefile, add ```-D_USING_V120_SDK71_``` to ```CFLAG```
```
ms\do_ms
nmake -f ms\ntdll.mak
nmake -f ms\ntdll.mak install
```
Set the environment variable ```OPENSSL_ROOT_DIR``` to ```C:\work\deps```

# cURL
Get cUrl from http://curl.haxx.se/download.html and extract to c:\work\curl-src
```
cd curl-src
mkdir build
cd build
cmake -DZLIB_ROOT=C:/work/deps -T v120_xp ..
cmake --build . --config release
```
If it fails because of the tests, just get rid of them in CMakeLists.txt

# Portaudio
Get Portaudio from http://www.portaudio.com/download.html and extract to c:\work\portaudio
```
cd portaudio
mkdir make
cd make
cmake -T v120_xp ..
cmake --build . --config release
```