The display lists your walks as a table with the following headings
"Date", "Meet", "Start", "Title", "Distance", "Grade", "Contact"

Note that the Meet column is missed out if none of your walks contains a meeting place
Example code to add to your article or module
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";`
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksStdWalktable(); // code to display the walks in a particular format
$display->setTableClass("pantone7474white"); // optional statement to set table colour
$display->addGroupName=true; // optiona' statement to add Group name
$feed->Display($display);  // display walks information
?>
```
The following option statements can be added in a similar way to the above

$display->setTableClass("display class"); display class to set the table format/header. It can be of the format
pantonexxxx or pantonexxxxwhite where xxxx is a Ramblers pantone number e.g. 7474
The first fotm displays black text and the second display white text in the table header

$display->addGroupName=true;  (or false)