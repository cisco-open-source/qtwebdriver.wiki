QtWebdriver supports the `browser` and `driver` log types as defined here: https://code.google.com/p/selenium/wiki/JsonWireProtocol#Log_Type.
* `driver`: captures the WebDriver logs.
* `performance`: capture the Performance logs. Disabled by default.
* `browser`: captures output of the javascript console.  
For the `browser` log type, the log levels are mapped to Javascript console methods as follows:
<table>
<tr>
<th>Log Level</th><th>Javascript Console</th>
</tr>
<tr>
<td>INFO</td><td>console.log</td>
</tr>
<tr>
<td>WARNING</td><td>console.warn</td>
</tr>
<tr>
<td>SEVERE</td><td>console.error</td>
</tr>
</table>

Logs can be activated like this:

**Java**
``` Java
DesiredCapabilities capability = DesiredCapabilities.qtwebkit();
LoggingPreferences logs = new LoggingPreferences();
Level level = Level.ALL;
logs.enable(LogType.DRIVER, level);
logs.enable(LogType.BROWSER, level);
logs.enable(LogType.PERFORMANCE, level);
capability.setCapability(CapabilityType.LOGGING_PREFS, logs);
driver = new RemoteWebDriver(new URL(hubURL), capability);
```
You can get performance log entries as below. See the [WebDriver logging documentation](http://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/logging/Logs.html) for more information.
```
for (LogEntry entry : driver.manage().logs().get(LogType.PERFORMANCE)) {
    System.out.println(entry.toString());
}
```

**Python**
```python
CAPS = {
"browserName": "qtwebkit",
        "version": "",
        "platform": "ANY",
        "javascriptEnabled": True,
        "loggingPref": {
            "driver":"ALL",
            /* etc...*/
            }
        }
self.selenium = webdriver.Chrome(desired_capabilities=CAPS)
```