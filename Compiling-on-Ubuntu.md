To compile ScreenCloud on Ubuntu, follow these instructions:

### Using Qt5
1. Grab the required dependencies: <br/>
    `sudo apt-get install git build-essential cmake qtbase5-dev qtbase5-private-dev libqt5svg5-dev libqt5x11extras5-dev qtmultimedia5-dev libquazip5-dev libpythonqt-dev python3-dev`
    
2. Pull the ScreenCloud source code from github: <br/>
    `git clone https://github.com/olav-st/screencloud.git` <br/>
    `cd screencloud`
    
3. Make a build directory: <br/>
    `mkdir build` <br/>
    `cd build`
    
4. Generate a Makefile using CMake. You'll have to set the correct QMake executable since ScreenCloud uses Qt4. <br/>
    `cmake ..`
    
5. You should now be able to build ScreenCloud by simply doing: <br/>
`make`


Note: You might run into this warning:
```
CMake Warning at CMakeLists.txt:23 (MESSAGE):
  ScreenCloud API keys not set, you won't be able to use the client with
  screencloud.net.  (You'll still be able to compile)
```
To use your self-compiled version with screencloud.net, you'll need to get a set of API keys [here.](https://screencloud.net/oauth/register)

### Using Qt4 (old way)
1. Grab the required dependencies: <br/>
    `sudo apt-get install git build-essential cmake libqxt-dev libquazip-dev qtmobility-dev python2.7-dev`
    
2. Pull the ScreenCloud source code from github: <br/>
    `git clone https://github.com/olav-st/screencloud.git` <br/>
    `cd screencloud`
    
3. Make a build directory: <br/>
    `mkdir build` <br/>
    `cd build`
    
4. Generate a Makefile using CMake. You'll have to set the correct QMake executable to use Qt4. <br/>
    `cmake .. -DQT_USE_QT5=OFF -DPYTHON_USE_PYTHON3=OFF -DQT_QMAKE_EXECUTABLE=/usr/bin/qmake-qt4`
    
5. You should now be able to build ScreenCloud by simply doing: <br/>
`make`


Note: You might run into this warning:
```
CMake Warning at CMakeLists.txt:23 (MESSAGE):
  ScreenCloud API keys not set, you won't be able to use the client with
  screencloud.net.  (You'll still be able to compile)
```
To use your self-compiled version with screencloud.net, you'll need to get a set of API keys [here.](https://screencloud.net/oauth/register)