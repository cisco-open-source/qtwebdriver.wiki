QtWebDriver support controlling media elements  
### On the client side:
Media elements can be controlled from the client side using the [org.openqa.selenium.qtwebkit.Player](https://github.com/cisco-open-source/selenium/blob/master/java/client/src/org/openqa/selenium/qtwebkit/Player.java) API  
E.g:  
``` java
import org.openqa.selenium.qtwebkit.Player;
import org.openqa.selenium.qtwebkit.Player.PlayerState;
import org.openqa.selenium.qtwebkit.QtWebKitDriver;
import org.openqa.selenium.remote.Augmenter;
import org.openqa.selenium.remote.QtWebkitAugmenter;
import org.openqa.selenium.remote.RemoteWebElement;
  
public class Test {
    public void test() {
        RemoteWebElement findElement = (RemoteWebElement) driver.findElement(By.xpath(video_elemnt_xpath));
        Augmenter a = new QtWebkitAugmenter();
        WebElement augment = a.augment(findElement);
        Player p = (Player) augment;
        PlayerState state = p.getState();
 
        if (state != PlayerState.playing) {
            p.play();
        }
        else
            p.pause();
    }
}
```
### On the server side 
The following commands have been added:  
<table>
    <tr>
        <th>/session/:sessionId/element/:id/-cisco-player-element/state</th>
    </tr>
    <tr>
        <td>GET /session/:sessionId/element/:id/-cisco-player-element/state </td>
    </tr>
    <tr>
        <td>
        <pre>
Returns the current state of the media player  
URL Parameters:  
    :sessionId - ID of the session to route the command to.  
    :id - ID of the element to route the command to.  
Returns:  
    String-The player state.  
    * Stopped = 0  
    * Playing = 1  
    * Paused = 2  
Potential Errors:
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.  
        </pre>
        </td>
    </tr>
    <tr>
        <td>POST /session/:sessionId/element/:id/-cisco-player-element/state</td>
    </tr>
    <tr>
        <td>
        <pre>
Changes the state of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.  
JSON Parameters:
    :state - the new state of the player..
        * Stopped = 0
        * Playing = 1
        * Paused = 2
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <th>/session/:sessionId/element/:id/-cisco-player-element/volume</th>
    </tr>
    <tr>
        <td>GET /session/:sessionId/element/:id/-cisco-player-element/volume </td>
    </tr>
    <tr>
        <td>
        <pre>
Returns the current volume level of the media player  
URL Parameters: 
    :sessionId - ID of the session to route the command to.  
    :id - ID of the element to route the command to.  
Returns: 
    String-The player volume as a floating point value between 0 an 1  
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.  
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
    <tr>
        <td>POST /session/:sessionId/element/:id/-cisco-player-element/volume </td>
    </tr>
    <tr>
        <td>
        <pre>
Changes the volume of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.  
JSON Parameters:
    :volume - the new volume of the player as a floating point value between 0 an 1
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <th>/session/:sessionId/element/:id/-cisco-player-element/seek</th>
    </tr>
    <tr>
        <td>GET /session/:sessionId/element/:id/-cisco-player-element/seek </td>
    </tr>
    <tr>
        <td>
        <pre>
Returns the current position of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.
Returns: 
    String-The player current position in seconds
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
     StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
    <tr>
        <td>POST /session/:sessionId/element/:id/-cisco-player-element/seek</td>
    </tr>
    <tr>
        <td>
        <pre>
Changes the current position of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.  
JSON Parameters:
    :position- the new position of the player as a floating point value in seconds
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <th>/session/:sessionId/element/:id/-cisco-player-element/mute</th>
    </tr>
    <tr>
        <td>GET /session/:sessionId/element/:id/-cisco-player-element/mute </td>
    </tr>
    <tr>
        <td>
        <pre>
Returns the current mute status of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.
Returns: 
    boolean-true if the playe ris muted 
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
    <tr>
        <td>POST /session/:sessionId/element/:id/-cisco-player-element/mute </td>
    </tr>
    <tr>
        <td>
        <pre>
Changes the mute status of the player
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.
JSON Parameters: 
    mute- the new mute status of the player as a boolean
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>

***

<table>
    <tr>
        <th>/session/:sessionId/element/:id/-cisco-player-element/speed</th>
    </tr>
    <tr>
        <td>GET /session/:sessionId/element/:id/-cisco-player-element/speed </td>
    </tr>
    <tr>
        <td>
        <pre>
Returns the speed of the player as a floating point value
URL Parameters: 
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.
Returns: 
    String-The player current speed  
Potential Errors:
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
    <tr>
        <td>POST /session/:sessionId/element/:id/-cisco-player-element/speed </td>
    </tr>
    <tr>
        <td>
        <pre>
Changes the speed of the player
URL Parameters:
    :sessionId - ID of the session to route the command to.
    :id - ID of the element to route the command to.  
JSON Parameters: 
    speed- the new speed of the player as a floating point value*
Potential Errors: 
    NoSuchWindow - If the currently selected window has been closed.
    StaleElementReference - If the element referenced by :id is no longer attached to the page's DOM.
        </pre>
        </td>
    </tr>
</table>

***

### Media Players Support
<table>
    <tr>
        <th>Content Type</th>
        <th>Qt4.8.5</th>
        <th>Qt5.2.0</th>
    </tr>
    <tr>
        <td>HTML</td>
        <td>Video tag</td>
        <td>Video tag</td>
    </tr>
    <tr>
        <td>Widget</td>
        <td>N/A</td>
        <td>QVideoWidget & QMediaPlayer</td>
    </tr>
    <tr>
        <td>QML</td>
        <td>N/A</td>
        <td>Video Element</td>
    </tr>
</table>