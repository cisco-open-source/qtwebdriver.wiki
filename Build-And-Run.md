## Build
* Clone https://github.com/cisco-open-source/qtwebdriver.git
* Required tools: 
    * Python 2.7.2+
    * Qt 4.8.2+

Example build in Ubuntu
* Uninstall gyp provided by Ubuntu:  
``` shell
    $ sudo apt-get remove gyp
```
* Clone gyp and install it:  
``` shell
    $ git clone https://chromium.googlesource.com/external/gyp.git
    $ sudo apt-get install python-pip
    $ sudo pip install setuptools
    $ cd ./gyp
    $ sudo python setup.py install
```
    
* Install dependencies:  
``` shell
    $ sudo apt-get install g++
```

* Create a configuration file wd.gypi, e.g:
``` shell
$ cat wd.gypi
{
'variables': {
    'QT5': '1', # change to '0' to disable Qt5
    'WD_CONFIG_QWIDGET_BASE': '1', # 1 to support widget or hybrid web
    'WD_CONFIG_WEBKIT': '1', #1 to support Web views
    'WD_CONFIG_QUICK': '1', #1 to support QML
    'WD_BUILD_MONGOOSE': '1', #1 to inline mongoose code in WebDriver libraries. Otherwise CISCO_MONGOOSE paths below will be needed
    'WD_CONFIG_PLAYER': '0', #Set to 1 if qtmultimedia should be built. In case of Hawaii Cisco profile, set to 0
    'QT_INC_PATH': '<\!(/bin/echo \-n $QT_DIR/include)',
    'QT_BIN_PATH': '<\!(/bin/echo \-n $QT_DIR/bin)',
    'QT_LIB_PATH': '<\!(/bin/echo \-n $QT_DIR/lib)'
 },
}
```
* Build:
``` shell
    $ ./build.sh ./out
```

## Run
### To run the prebuilt binaries
##### On Windows
``` shell
# Set Qt environment
D:\test> D:\Qt\5.2.1\msvc2010_opengl\bin\qtenv2.bat vsvars
# Run WebDriver
D:\test> WebDriver.exe
```
##### On Linux
``` shell
# install Qt5.2.0 or 5.2.1
$ cd WebDriver-linux64-Qt5.2.0-cisco-cmt-1.3.0/bin/
$ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/hekra/Qt/5.2.0/gcc_64/lib
$ ./WebDriver
```
See [Releases](https://github.com/cisco-open-source/qtwebdriver/releases/) to download the pre-built exes
### To build and run your own binary
* See [main.cc](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc) for an example to configure QtWebDriver  
* See [Command Line Switches](Command-Line-Switches) for the supported command line arguments.

