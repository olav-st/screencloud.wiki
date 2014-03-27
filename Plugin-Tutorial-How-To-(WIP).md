# Introduction

# PythonQt
ScreenCloud is built using Qt, a C++ GUI toolkit. To add plugin support, [PythonQt](http://pythonqt.sourceforge.net/) is used. PyhtonQt provides bindings to parts of the Qt API. This lets you do things like showing buttons or message boxes:
```python
QMessageBox.information(parentWidget, 'This is a Message Box', 'Sample Text.')
```

## The ScreenCloud module
ScreenCloud includes a python [module](https://github.com/olav-st/screencloud/blob/master/screencloud/res/modules/ScreenCloud.py) that lets plugins interact with the main application. It also provides a few convenience methods.
```python
import ScreenCloud
```

# The Debug Console
ScreenCloud comes with a built in debug console that lets you test Python code interactively. To access it, open the `Preferences` and hit `Ctrl+D` on your keyboard (`Command+D` on Mac OS X). This can be useful to get information about the Python environment.

# Files

## The Plugin Folder
```
Linux: ~/.local/share/data/screencloud/ScreenCloud/plugins/
Mac OS X:
Windows: %localappdata%\screencloud\ScreenCloud\plugins
```

## metadata.xml
The `metadata.xml` file contains basic information about the plugin, including name, shortname and icon.
Here's an example of how it might look like:
```xml
<metadata>
    <name>Dropbox</name>
    <shortname>dropbox</shortname>
    <className>DropboxUploader</className>
    <icon>icon.png</icon>
    <version>1.0</version>
</metadata>
```

## main.py
The `main.py` file is loaded and executed when ScreenCloud starts. It should contain 