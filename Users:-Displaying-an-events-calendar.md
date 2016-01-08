The Group Walks and Events Manager allows both walks and events to be defined.

At the moment it is only possible to get a feed containing walks. There is no feed to retrieve events.

Below we describe how to display an Events Calendar, at the moment only walks can be added to the calendar but hopefully an events feed will allow us to add events.

**Example**
```
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de01,de02,de03,de04";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$events=new REventGroup(); // create a group of events
$events->addWalks($feed);  // add walks to the group of events
$display= new REventCalendar(250); // code to display the walks in a particular format
$display->Display($events);  // display walks information
?>
```

## Syntax

Define the size of the calendar display (in pixels)
' $display= new REventCalendar(250); a value of 250 or 400 may be supplied, an other value results in a size of 250px
 
The following two options are useful if you want to use a CSS file to alter the presentation of the walks.

Set the `<div>` class for the overall collection of walks

`$display->setWalksClass("class");` 

Set the `<div>` class for each walk

`$display->setWalkClass("class"); `

> <?php
> error_reporting(E_ALL);
> ini_set('display_errors', 1);
> $rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de01,de02,de03,de04";
> $feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
> $events=new REventGroup();
> $events->addWalks($feed);
> $display= new REventCalendar(250); // code to display the walks in a particular format
> $display->Display($events);  // display walks information
> ?>