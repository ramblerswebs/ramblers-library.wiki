This display option displays walks that have been CANCELLED. 
Only walks that have been cancelled on the Led Walks database are listed. If there are no cancelled walks then nothing is displayed.
It is useful to include this output in a home page article so that members can see if a walk has been cancelled.

Typical display

![cancelled walk](http://79.170.44.77/ramblers-webs.org.uk/wiki01/cancelledwalk2.jpg)

**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02'; // change de02 to your group's code
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdCancelledwalks();
$feed->Display($display);  // display walks information
?>
```

## Syntax
 
The following two options are useful if you want to use a CSS file to alter the presentation of the walks.

Set the `<div>` class for the overall collection of walks

`$display->setWalksClass("class");` 

Set the `<div>` class for each walk

`$display->setWalkClass("class"); `