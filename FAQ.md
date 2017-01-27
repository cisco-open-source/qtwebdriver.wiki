* **How to use QtWebDriver in headless mode?** 

    This can be dealt with at host level, Qt level or using docker. 

    See https://github.com/cisco-open-source/qtwebdriver/issues/29 for each option.
    
* **How to simulete KeyPress auto repeat?** 

	When processing:
	* `/session/:sessionId/keys`
	* `/session/:sessionId/element/:id/value`

	For each sequence of similar keys in the `value`, WD will generate `QKeyEvents` with the `isAutoRepeat`the next events
	* first KeyPress event isAutoRepeat = `false`
	* last KeyRelease event isAutoRepeat = `false`
	* all intermediary  events isAutoRepeat = `true`
	* E.G: 
		This python test code `elem.send_keys(Keys.UP + Keys.UP)`will generate
		* Event 1: type = press, code = UP, isAutoRepeat = false
		* Event 2: type = release, code = UP, isAutoRepeat = true
		* Event 3: type = press, code = UP, isAutoRepeat = true
		* Event 4: type = release, code = UP, isAutoRepeat = false
* **How are Undefined keys processed?**

	When processing key codes with:
	* `/session/:sessionId/keys`
	* `/session/:sessionId/element/:id/value`
        For all key values not part of the predefined WebDriver keys: https://code.google.com/p/selenium/wiki/JsonWireProtocol#/session/:sessionId/element/:id/value, the corresponding Qt::Key will be generated as follows:

        ``` c++
        Qt::Key qt_key_code  = 0x01000000 + (key - 0xE000U):
        ```
        eg: to generate `0x1000086` send `\uE086` via Selenium
	