Displays a short description of each walk, suitable for a Next Walks module.


**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02'; // change de02 to your group's code
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdNextwalks();
$feed->Display($display);  // display walks information
?>
```

Syntax

`$display = new RJsonwalksStdNextwalks(); `- create a new display

`$display->walkClass = "walk";` - change the `<div>` class for each walk

`$display->feedClass = "walksfeed";`- change the `<ul>` class for all the walks

`$display->noWalks(5);`- limit the number of walks displayed

Specify if national walk grade icons should be displayed, the default is true.
`$display->displayGradesIcon=true;` or false.

Specify if a sidebar should be displayed that links to a page describing the National walking grades, the default is true.
`$display->displayGradesSidebar=true;` or false.