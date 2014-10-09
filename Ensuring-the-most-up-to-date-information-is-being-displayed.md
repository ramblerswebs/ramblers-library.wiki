Reading the walks information from another web site can take some time and cause delays in displaying your web site.
To counter this, the software caches (stores) the feed information so that it does not need to send a request to the $rafeedurl everytime a user displays your walks. This speeds up the display of your walks. However the software will refresh the information once it is an hour old.

If you have made any important changes to your walks, e.g. cancelled a walk, you may wish to display the most current data. To ensure the latest data is displayed there are two ways of doing this.
* If you are the web master of the site you can use the Joomla Clear Cache option
* You can add an option on the web site to clear the cache

## Web site option to clear cache

If you set up an article with the following code with the correct group code then the cache will be cleared
```
<?php
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=xxxx";
$feed=new RJsonwalksFeed($rafeedurl);
$feed->clearCache(); 
```
## NOTE
This option should not be used on a regular basis as it would put a high load Ramblers web site. 
Any page that accesses a feed with this option <b>MUST be password protected</b> in some way