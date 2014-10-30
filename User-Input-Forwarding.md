By default all user input (mouse, keyboard, touch) commands sent to WebDriver are constrained to Qt event loop

This is differents from events originating from a real device which are forwarded by the linux kernel and thus can reach the entire system, as shown below with the example of a customer premise equipment(CPE) receiving key events either from a remote control(RC) or from a Selenium client:  
![vnc](https://raw.githubusercontent.com/wiki/cisco-open-source/qtwebdriver/wikiImages/vnc3.png)

This feature enables WebDriver forwarding key events beyond Qt event loop in order to simulate remote control key presses 

### VNC Forwarding
Launch WebDriver with the `--vnc-login=login:password@ip:port` command line switch to specify a VNC server or port to redirect /session/:sessionId/key to.
See [main.cc (InitVNCClient)](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc#L315) for full code sample.

### Linux User Input Forwarding
Launch WebDriver with the `--uinput` command line switch to redirect `/session/:sessionId/key` to the User Input Device.  
``` cpp
```
See [main.cc (InitUInputClient)](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc#L341) for full code sample.
Full list of command line switches [here](Command Line Switches)