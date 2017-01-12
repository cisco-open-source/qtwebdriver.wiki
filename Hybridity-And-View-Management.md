QtWebDriver can drive UIs based on:  
* QWebViews.  
* QWidgets views.  
* QDeclarativeViews.  
* QGraphicsWebViews. 
* Hybrids of the these. (QWeb/DeclarativeViews embedded in QWidgets, etc...) 

### Navigation Principles & View Transitions
When navigating to an URL WebDriver will do the following checks:
* If the current view is compatible with the requested content then use it.
* Otherwise apply the view transition policy to the current view.
* Then create a view of a type that is compatible with the requested content.

### View Creation Policy
Views can be created either at session startup or when transitioning between content.  

#### View Creation at session startup
The class of the View to create at session startup can be specified:
* On client side, use the Selenium `browserClass` capability to specificy the class to create:
```java
capabilities.setCapability("browserClass", "MyWebView");
driver = new RemoteWebDriver(ip:port, capabilities);
etc...
```
* On server side, register the class to create, or one of its subclasses must have been registered to WebDriver.  
e.g: [main.cc snippet](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc#L289)
```cpp
//Configure web support
webdriver::ViewCreator* webCreator = new webdriver::QWebViewCreator();
//Register custom web view subclass
webCreator->RegisterViewClass<QWebViewExt>("MyWebView");
```
When creating a session with such capabilities QtWebDriver will try to create an instance of `MyWebView` or one of its subclasses.

#### View creation at Transition Time
When QtWebDriver detects the requested content (as in `WebDriver.get(URL content)`) cannot be displayed by the current view (as in `WebDriver.getWindowHandle()`), then it will:
* apply the configured transition policy  
e.g: to close all previous views, in [main.cc snippet](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc#L150)

``` cpp
webdriver::ViewTransitionManager::SetURLTransitionAction(new webdriver::URLTransitionAction_CloseOldView());
```
* attempt to create a view that can manage the requested content:  
```java
QtWebDriver wd = new QtWebKitDriver(host, caps);

// This will trigger creation of a QWebView
wd.get("http://html5test.com/");
...
// This will trigger creation of a QDeclarativeView
wd.get("http://qmltest.com/foo.qml");
...
// This will trigger creation of a MyWidgetClass
wd.get("qtwidget://MyWidgetClass");
//etc...
```
See [main.cc](https://github.com/cisco-open-source/qtwebdriver/blob/WD_1.X_dev/src/Test/main.cc) for an example to configure QtWebDriver.  
See [Doxygen](http://cisco-open-source.github.io/qtwebdriver/html/page_views.html)  

### Native UIs
<table>
<tr><th></th><th>HTML</th><th>Widget</th><th>QML</th></tr>
<tr><td>Compatible views</td><td>QWebViews	</td><td>QWidgets	</td><td>QDeclarativeViews</td></tr>
<tr><td>Supported URL scheme</td><td><ul><li>html://</li><li>file://</li><li>etc...</li></ul></td><td>qtwidget://&lt;widget class&gt;</td><td>any qml file URL</td></tr>
<tr><td>UI source</td><td><pre>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;body&gt;
&lt;h1&gt;My First Heading&lt;/h1&gt;
&lt;p&gt;My first paragraph.&lt;/p&gt;
&lt;/body&gt;
&lt;/html&gt;
</pre></td><td><pre>
&lt;MainWindow name="WD_native"&gt;
&lt;QLineEdit id="InputText"/&gt;
&lt;QPushButton id="PushButton"/&gt;
&lt;QPushButton id="PushButton2"/&gt;
&lt;QWidget id="Frame"&gt;
&lt;QPushButton id="FrameButton"/&gt;
&lt;QPushButton id="FrameButton2"/&gt;
&lt;/QWidget&gt;
&lt;/MainWindow&gt;</pre></td><td><pre>
&lt;QDeclarativeView&gt;
&lt;Rectangle id="theRectangle"/&gt;
&lt;Rectangle id="theRectangle2"/&gt;
&lt;/QDeclarativeView&gt;
</pre></td></tr>
<tr><td>Locator strategies</td>
<td>
<ul>
<li>id
<li>linkText
<li>partialLinkText
<li>name
<li>tagName
<li>className
<li>cssSelector
<li>xpath
</ul>
</td>
<td>
<ul>
<li>id
<li>name
<li>tagName
<li>className
<li>xpath 
</ul>
*: "id" attribute can be set by using QWidget.setObjectName.
</td>
<td>
<ul>
<li>id
<li>tagName
<li>className
<li>xpath*
</ul>
*: "id" attribute can be set by defining "objectName" in QML.
</td></tr>
<tr><td>Javascript Injection</td>
<td>Y, as specified by W3C spec
</td>
<td>N/A
</td>
<td>Partial, as permitted in QML
</td></tr>
</table>
	
### Hybrid UIs
Hybrid UI are made of different type of content. e.g: html inside widget, QML inside widget, etc... 

![hybrid UI](https://raw.githubusercontent.com/wiki/cisco-open-source/qtwebdriver/wikiImages/hybrid.png)
In the hybrid UI above (a WebView and andother menu widgets), WebDriver will consider there are 2 document roots (cf http://www.w3.org/TR/webdriver/#defining-window-and-frame):

The "source" for this type of UI would look like this:

``` xml
<!- Main window, a window handle -> 
<MainWindow name="WD_native" elementId=":qtw:5bc59415"> 
  <QLineEdit id="InputText" elementId=":qtw:7c5c413e"/> 
  <QPushButton id="PushButton" elementId=":qtw:002e6aa8"/> 
  <QPushButton id="PushButton2" elementId=":qtw:68a743bf"/> 
  <QWidget id="Frame" elementId=":qtw:155c2ecd"> 
    <QPushButton id="FrameButton" elementId=":qtw:5067ef6e"/> 
    <QPushButton id="FrameButton2" elementId=":qtw:3e34e310"/> 
  </QWidget> 
 
  <!- Embedded web window, another window handle -> 
  <QWebView elementId=":qtw:5135c3c1"/> 
</MainWindow>
```
Handles to the windows roots will be returned by `org.openqa.selenium.WebDriver.getWindowHandles()`.

In this case it will return:
* 1 handle for the main window
* 1 handle for the web view

Each window can be navigated to with `WebDriver.switchTo().window(handle)`, then WebDriver will work relatively to the focused window.  
e.g:
``` java
public class Test extends TestCase {
    QtWebKitDriver driver;
    String webDriverUrl = "http://192.168.0.2:9517";
 
    @Override
    protected void setUp() throws Exception {
        super.setUp();
        DesiredCapabilities capability = new DesiredCapabilities();
 
        //Start WebDriver by reusing existing widget UI
        capability.setCapability("browserStartWindow", "*");
        driver = new RemoteWebDriver(new URL(webDriverUrl), capability);
    }
 
    public void test() throws InterruptedException, IOException {
        //First the current window is the browser window (i.e: widget root)
        String rootWindowHandle = driver.getWindowHandle();
        System.out.println("Browser window handle is " + rootWindowHandle);
 
        //Assert there are 2 windows, one for the widget root, one for the web documents in each tab
        Set<String> windowHandles = driver.getWindowHandles();
        assertTrue(windowHandles.size() == 2);
 
        //Select http
        String httpHandle = selectWindow("http");
        assertNotNull(httpHandle);
 
        //Then navigate html as usual
        WebElement elt = driver.findElement(By.xpath("//html/body"));
    }
 
    private String selectWindow(String protocol) {
        Set<String> windowHandles = driver.getWindowHandles();
 
        for (Iterator<String> iterator = windowHandles.iterator(); iterator.hasNext();) {
            String w = iterator.next();
            driver.switchTo().window(w);
            if (driver.getCurrentUrl().startsWith(protocol))
                return w;
        }
        return null;
    }
}
```

### View Support matrix
<table>
<tr><th></th><th>Qt4</th><th>Qt5</th></tr>
<tr><td>QWidget</td><td>Y</td><td>Y</td></tr>
<tr><td>QWebView</td><td>Y</td><td>Y</td></tr>
<tr><td>QDeclarativeView</td><td>Y</td><td>Y</td></tr>
<tr><td>QDeclarativeWebView</td><td>Y</td><td>N (see note 1)</td></tr>
<tr><td>QGraphicsWebView</td><td>Y</td><td>Y</td></tr>
<table>
note 1: Support of webview in Quick2 requires suport for multiprocess web views available in Webkit2 or QWebEngine.  
This feature will be provided when QWebEngine is available