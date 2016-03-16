Rather than printing walk details it can be useful to download walks (and hopefully events at some point) down it the users calendar software on their PC, tablet or mobile.

This option allows you to add a link in an article or module that enables the user to download the walks you have defined onto their device.

This involves the following steps
1. Defining a walks feed
2. Setting up a Group of Events
3. Adding the walks to this group
4. Create a new Event Download link
5. Set up any text you want to display before or after the link
6. Set up the text to display as the link
7. Display the link

The example below shows the code to do this with an addition two lines to display the walks as a calendar

```
<?php
//error_reporting(E_ALL);// remove // comments to see error messages
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$events=new REventGroup(); // create a group of events
$events->addWalks($feed); // add walks to the group of events
$display= new REventCalendar(0); // code to display the walks in a particular format, size: 0, 250 or 400
$display->Display($events); // display walks information
$display= new REventDownload(); //Create a new Event Download link
$display->setPreText("TEST FEATURE try adding our walks into your Calendar software ");
$display->setPostText("any text after the link");
$display->setLinkText("Download Calendar");
$display->Display("unique name",$events); // display walks information
?>
```