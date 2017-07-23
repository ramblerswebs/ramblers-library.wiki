The display lists your walks grouped by Month.
Each walk is listed as 
```
Date, Meeting details, Start details, Title, [Description], Distance, Contact
```
where Description is optional, default is false

## Example code to add to your article or module
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";`
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksStdSimplelist(); // code to display the walks in a particular format
$display->addDescription=true; // optional statement to display Description
$feed->Display($display);  // display walks information
?>
```
The following optional statements can be added in a similar way to the above

`$display->addDescription=true;` (or false) If true this statement causes the description to be displayed.

`$display->addGridRef=true;` (or false) If true then the Grid Reference is added to the Meeting and Starting details.

`$display->addStartGridRef= true;` or false; If true the Grid Reference is added to the Starting details, but not the meeting place.


