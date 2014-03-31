## Introduction

## PythonQt
ScreenCloud is built using Qt, a C++ GUI toolkit. To add plugin support, [PythonQt](http://pythonqt.sourceforge.net/) is used. PyhtonQt provides bindings to parts of the Qt API. This lets you do things like showing buttons or message boxes:
```python
QMessageBox.information(parentWidget, 'This is a Message Box', 'Sample Text.')
```

### The ScreenCloud module
ScreenCloud includes a python [module](https://github.com/olav-st/screencloud/blob/master/screencloud/res/modules/ScreenCloud.py) that lets plugins interact with the main application. It also provides a few convenience methods.
```python
import ScreenCloud
```

## The Debug Console
<a href="https://screencloud.net/img/screenshots/06ebf3d1bf606567632af51bb5b67291.png"><img align="right" alt='debug console on ubuntu' src="https://screencloud.net/img/screenshots/0f1029065c08a9401351dfedbc75df4b2.png"/></a>
ScreenCloud comes with a built in debug console that lets you test Python code interactively. To access it, open the `Preferences` and press `Ctrl+D` on your keyboard (`Command+D` on Mac OS X). This can be useful to get information about the Python environment, e.g:
```python
import sys, ScreenCloud
print sys.version_info #Get the Python version
print "\n".join(sys.modules) #Show the available modules
print "\n".join(sys.path) #Where ScreenCloud is looking for python modules
print ScreenCloud.getPluginDir() #Where plugins are installed
```
## Files

### The Plugin Folder
```
Linux: ~/.local/share/data/screencloud/ScreenCloud/plugins/
Mac OS X:
Windows: %localappdata%\screencloud\ScreenCloud\plugins
```

### metadata.xml
The `metadata.xml` file contains basic information about the plugin, including name, shortname and icon.
Here's an example of how it might look like:
```xml
<metadata>
    <name>Example Plugin</name>
    <shortname>example</shortname>
    <className>ExampleUploader</className>
    <icon>icon.png</icon>
    <version>1.0</version>
</metadata>
```

### main.py
The `main.py` file is loaded and executed when ScreenCloud starts. It must contain a class with the `className` from the metadata file. The class must contain three functions that ScreenCloud will call when the plugin is used:

1. `isConfigured` should return __True__ if the user has entered all the information required for uploading, otherwise it should return __False__
2. `getFilename` should return the default filename to use. 
3. `upload` should take two parameters, `screenshot` and `name`.

```python
import ScreenCloud

class ExampleUploader():
    def __init__(self):
        pass

    def isConfigured(self):
        return True

    def getFilename(self):
        return ScreenCloud.formatFilename("sample filename")

    def upload(self, screenshot, name):
        return True
```