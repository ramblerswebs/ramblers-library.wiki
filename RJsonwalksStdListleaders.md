Provieds a list of all the leaders used in any published future walks

**Format**
```
Display name, telephone1, telephone2, email
```

**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02'; // change de02 to your group's code
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdListleaders();
$feed->Display($display);  // display walks information
?>
```

**Email display format**

[[Options for setting the format of how emails are displayed]]
