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

## Syntax

`$display->setPreText("TEST FEATURE try adding our walks into your Calendar software ");` This line is optional and sets any text you want displayed before the link. 

`$display->setPostText("any text after the link");` Again this line is optional and sets any text you want displayed after the link.

`$display->setLinkText("Download Calendar");` This is optional an it sets the text to be used as link, the default is "Download Calendar"

`$display->Display("unique name",$events);` This displays the text as defined above and the link to download the [iCalendar](https://en.wikipedia.org/wiki/ICalendar) data.

`unique name` - this field must be a unique (to your your web site) name for this particular download link. It is used as a name to cache the download file and hence MUST only contain alpha numeric characters. If you have download code for different groups of walks then make sure the unique name is different in each case.

The resultant display will look something like this 


TEST FEATURE try adding our walks into your Calendar software [Download Calendar](https://en.wikipedia.org/wiki/ICalendar) any text after the link

##Second example - Displaying walk details and then a download link

In the code example below the Wednesday walks for DE02 are displayed us in the RJsonwalksStdFulldetails format and then a download link is displayed.

```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02&days=Wednesday";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksStdFulldetails(); // code to display the walks in a particular format
$feed->Display($display);  // display walks information
$events=new REventGroup(); // create a group of events
$events->addWalks($feed); // add walks to the group of events
$display= new REventDownload();
$display->setPreText("TEST FEATURE try adding our Wednesday walks into your Calendar software ");
$display->Display("de02walkswed",$events); // display walks information
?>
```