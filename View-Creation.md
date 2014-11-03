QtWebDriver drives Qt UIs and can navigate creates of different view types, depending on the content to navigate:
* QWebView for HTML content
* QWidget views for widget content
* QDeclerative views for QML content 

View creation can occurs at:
* Session startup
* When transitioning between different content types:
I.E: if trying to navaigate to QML content and current view is a WebView, then a Declarative view will be created.  

In order to specify which the classes of Views to create:
* On client side, use the Selenium browserClass capability to specificy the class:
```java
capabilities.setCapability("browserClass", "MyWebView");
driver = new RemoteWebDriver(ip:port, capabilities);
etc...
```
* On server side, register the class, or one of its subclasse in the ViewFactory.
```cpp
//Configure web support
webdriver::ViewCreator* webCreator = new webdriver::QWebViewCreator();
//Register custom web view subclass
webCreator->RegisterViewClass<QWebViewExt>("MyWebView");
```
See [main.cc](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc) for an example to configure QtWebDriver.  

If not exact match is found, the first matching subclass will be used.  
