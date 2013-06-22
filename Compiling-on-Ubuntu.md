Compiling on Ubuntu
====
To compile ScreenCloud on Ubuntu, follow these instructions:
  
1. Grab the required dependencies: <br/>
    `sudo apt-get install build-essential cmake libqxt-dev libqca2-dev libqca2-plugin-ossl libqoauth-dev libquazip0-dev libssh2-1-dev libsdl1.2-dev libsdl-mixer1.2-dev`
    
2. Pull the ScreenCloud source code from github: <br/>
    `git clone https://olav_st@bitbucket.org/olav_st/screencloud-app.git` <br/>
    `cd screencloud-app`
    
3. Make a build directory: <br/>
    `mkdir build` <br/>
    `cd build`
    
4. Download qt-solutions and compile QSingleApplication: <br/>
    `git clone git://gitorious.org/qt-solutions/qt-solutions.git` <br/>
    `cd qt-solutions/qtsingleapplication` <br/>
    `./configure -library && qmake-qt4 && make` <br/>
    `cd ../../`
    
5. Generate a Makefile using CMake. You'll have to set the correct QMake executable since ScreenCloud uses Qt4. <br/>
    `cmake ../screencloud -DQT_QMAKE_EXECUTABLE=/usr/bin/qmake-qt4`
    
6. You should now be able to build ScreenCloud by simply doing: <br/>
`make`