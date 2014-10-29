Since 1.1.0

QtWebDriver support controlling media elements  
* On the client side:
Media elements can be controlled from the client side using the org.openqa.selenium.qtwebkit.Player API  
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
* On the server side the following commands have been added: 


Media Players Support
Content Type	Qt4.8.5	Qt5.1.0
HTML	HTML A/V tag
Widget	N/A	QVideoWidget & QMediaPlayer
QML	N/A*	Video Element
