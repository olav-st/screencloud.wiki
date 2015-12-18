You can compile ScreenCloud using both MSVC and MinGW on Windows. Step by step instructions for both compilers are given below:

### MSVC
1. Download and install Visual Studio.
2. Download and install Qt. Choose the MSVC precompiled libraries.
3. Download and build [OpenSSL](http://www.openssl.org/source/). You'll need working installations of [Perl](http://www.perl.org/) and [NASM](http://www.nasm.us/) added to your PATH. Extract the files in a way that preserves symlinks. Enter the following commands in a **Visual Studio command prompt**: <br/>
`perl Configure VC-WIN32 --prefix=/c/OpenSSL` <br/>
`ms\do_nasm` <br/>
`nmake -f ms\ntdll.mak` <br/> 
`nmake -f ms\ntdll.mak install` <br/>

4. Download and build [zlib](http://www.zlib.net/): <br/>
`nmake -f win32\Makefile.msc` <br/>

4. Download and compile [QuaZip](http://quazip.sourceforge.net/). <br/>
`mkdir build` <br/>
`cd build` <br/>
`cmake .. -G "NMake Makefiles" -DCMAKE_PREFIX_PATH=<path to qt>\lib\cmake -DZLIB_INCLUDE_DIRS=<path to qt>/include/QtZlib` <br/>
`nmake` <br/>
`nmake install` <br/>

5. The last library we need is Python. 
6. You should now be able to build ScreenCloud: <br/>
`git clone https://github.com/olav-st/screencloud.git` <br/>
`cd screencloud` <br/>
`mkdir build` <br/>
`cd build` <br/>
`cmake ../screencloud -G "NMake Makefiles" -DZLIB_INCLUDE_DIRS=<path to qt>/include/QtZlib` <br/>
`nmake`


### MinGW

1. Download and install the newest version of [MinGW](http://www.mingw.org/) with MSYS.
2. Download and build [OpenSSL](http://www.openssl.org/source/). You'll need a working [Perl](http://www.perl.org/) installation. Run these commands from an **MSYS shell**: <br/>
`tar xf openssl-1.0.1c.tar.gz #Use tar to preserve symlinks` <br/>
`perl Configure mingw --prefix=/c/OpenSSL shared` <br/>
`make`<br/>
`make install`
3. Download and [compile Qt](http://qt-project.org/doc/qt-4.8/install-win.html). We cannot use the prebuilt binaries since they were built for an older version of MinGW. <br/>
`configure.exe -platform win32-g++ -no-phonon -no-phonon-backend -no-webkit -no-qt3support -no-script -no-scripttools -nomake demos -nomake examples -openssl -I C:/OpenSSL/include` <br/>
`mingw32-make` <br/>
Add \<path to qt\>/bin to your PATH. <br/>
Note: You might run into [this issue](http://stackoverflow.com/questions/19789821/qt-4-8-5-compile-issues-using-mingw-gcc-4-8-1).
4. Download and compile Qxt. ScreenCloud only needs two modules so you can safely ignore the rest: <br/>
`configure.bat -nomake web -nomake sql -nomake zeroconf -nomake berkeley -nomake designer -nomake network` <br/>
`mingw32-make` <br/>
`mingw32-make install`
5. Download and compile [QuaZip](http://quazip.sourceforge.net/). <br/>
`mkdir build` <br/>
`cd build` <br/>
`cmake .. -G "MinGW Makefiles" -DZLIB_INCLUDE_DIRS=<path to qt>/src/3rdparty/zlib` <br/>
`mingw32-make` <br/>
6. The last library we need is Python. We need to use a [patched version](https://code.google.com/p/python-a-mingw-us/) since the official one is built with MSVC.
7. You should now be able to build ScreenCloud: <br/>
`git clone https://github.com/olav-st/screencloud.git` <br/>
`cd screencloud` <br/>
`mkdir build` <br/>
`cd build` <br/>
`cmake ../screencloud -G "MinGW Makefiles" -DZLIB_INCLUDE_DIRS=<path to qt>/src/3rdparty/zlib` <br/>
`mingw32-make`