WebDriver support mobile devices commands and is ported to mobile platforms

### Mobile commands
Mobile device commands are implemented or emulated for all (QML/HTML/Widget) view types:

* TouchClick - send QTouchEvent and QMouseEvent
* TouchMove, TouchDown, TouchUp - send QTouchEvent;
* TouchLongClick - emulated: show context menu;
* TouchDoubleClick - emulated: zoom WebPage;
* TouchScroll, TouchFlick - emulated: scrolling;
* Orientation support (since 1.2.0)
* Multitouch support(since 1.2.0)

See the below commands and org.openqa.selenium.qtwebkit.QtWebKitDriver.getMultiTouch()

<table>
    <tr>
        <th>/session/:sessionId/touch/-cisco-pinch-zoom</th>
    </tr>
    <tr>
        <td>POST /session/:sessionId/ touch/-cisco-pinch-zoom </td>
    </tr>
    <tr>
        <td>
        <pre>
Simulates pinch zoom action
URL Parameters: 
    sessionId - ID of the session to route the command to
JSON Parameters: 
    x - X coordinate on the screen 
    y - Y coordinate on the screen 
    scale - zoom scale
Potential Errors: 
    StaleElementReference If the element referenced by:id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>
***
<table>
    <tr>
        <th>/session/:sessionId/touch/-cisco-pinch-rotate</th>
    </tr>
    <tr>
        <td>POST /session/:sessionId/touch/-cisco-pinch-rotate </td>
    </tr>
    <tr>
        <td>
        <pre>
Simulates pinch rotate action
URL Parameters: 
    sessionId - ID of the session to route the command to. |
JSON Parameters: 
    x - X coordinate on the screen.
    y - Y coordinate on the screen.
    angle -rotation angle. |
Potential Errors: 
    NoSuchWindow-f the currently selected window has been closed.
    StaleElementReference-If the element referenced by :id is no longer attached to the page's DOM |
        </pre>
        </td>
    </tr>
</table>
***
Support Matrix

<table>
    <tr>
        <th>Command	</th>
        <th>HTML	</th>
        <th>Widget	</th>
        <th>Quick1	</th>
        <th>Quick2	</th>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/click</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/down</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/up</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/move</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/scroll</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/doubleclick</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/longclick</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/flick</td>
    <td>X</td>
    <td>X</td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/-cisco-pinch-rotate</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    </tr>
    <tr>
    <td>/session/:sessionId/touch/-cisco-pinch-zoom</td>
    <td></td>
    <td></td>
    <td></td>
    <td>X</td>
    </tr>
</table>

See org.openqa.selenium.qtwebkit.QtWebKitDriver class for client side APIs.