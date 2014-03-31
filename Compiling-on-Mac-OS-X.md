To compile ScreenCloud on Mac OS X, follow these instructions:

1. Download and compile/install [Qt 4.8](http://qt-project.org/doc/qt-4.8/install-mac.html). You might also want to apply the [retina patch](https://codereview.qt-project.org/#change,50233). 
2. Download and build quazip
3. Download and build libqxt <br/>
`./configure -nomake web -nomake sql -nomake zeroconf -nomake berkeley -nomake designer -nomake network `

WIP..