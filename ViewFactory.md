WebDriver drives Qt UIs and can navigate creates of different view types, depending on the content to navigate.  
View creation can occurs at:
* WD startup
* When transitioning between different content types:
I.E: if trying to navaigate to QML content and current view is a WebView, then a Declarative view will be created
To specify which the class of Views WebDriver should create when started:  
On client side, use the Selenium browserClass capability to specificy the class:
``` java
capabilities.setCapability("browserClass", "MyWebView");
driver = new RemoteWebDriver(ip:port, capabilities);
```

On server side, register the class, or one of its subclasse in the ViewFactory.
``` cpp
//Configure web support
webdriver::ViewCreator* webCreator = new webdriver::QWebViewCreator();
//Register custom web view subclass
webCreator->RegisterViewClass<QWebViewExt>("MyWebView");
```
If not exact match is found, the first subclass will be used.  
