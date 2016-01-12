Displays the number of walks in the feed within an html paragraph tag, <p>

```
Number of walks: nnn
```

**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02';
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdWalkscount();
$feed->Display($display);  // display walks information
?>
```

### Options

`$display->tag="h2";` // change the html tag to a header tag

`$display->startText="We have ";` // set the text before the number

`$display->endText=" more walks";`  // set the text after the number


Using the above options would output
```
<h2>We have nnn more walks</h2>
```