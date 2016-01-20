The Group Walks and Events Manager allows both walks and events to be defined.

**At the moment it is only possible to get a feed containing walks. There is no feed to retrieve events.**
If you would like to display events then please contact London and ask them when an events feed will be available.

Below we describe how to display an Events Calendar, at the moment only walks can be added to the calendar but hopefully an events feed will allow us to add events.

![Calendar](http://wiki.ramblers-webs.org.uk/calendar2.jpg)

Dates with an event are shown in **Bold**. If the user hovers over a bold date they will see a list of events. Each item is a link to the main Ramblers web site for that event (or walk)

The user can use the **Next** and **Prev** buttons to change the month.
Months are displayed for the current date up to the last date with an event, to a maximum of 12 months.

**Example**
```
<?php
//error_reporting(E_ALL); // remove // comments to see error messages
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de01,de02,de03,de04";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$events=new REventGroup(); // create a group of events
$events->addWalks($feed);  // add walks to the group of events
$display= new REventCalendar(250); // code to display the walks in a particular format, size: 250 or 400
$display->setMonthFormat("Y M"); // optional format of Month/Year
$display->Display($events);  // display walks information
?>
```

## Syntax

**Define the size of the calendar display (in pixels)**

`$display= new REventCalendar(0);` // create a calendar of variable width suitable for displaying in a Gantry sidebar which uses 25% of the width

Note: If other sidebar sizes are used, the above option may result in the calendar being larger, or smaller, than the sidebar area. It is not possible to know the sidebar size, only the full window size. The implementation therefore has to assume the size of the sidebar relative to the window.

`$display= new REventCalendar(200);` // create a calendar of width 200px

`$display= new REventCalendar(250);` // create a calendar of width 250px

`$display= new REventCalendar(400);` // create a calendar of width 400px

Any other value for the width will result in a width of 250px

**Display All Months**

Display all the months (up to 12) that have walks. This in place of a single month with Next and Prev options.

`display->displayAll();`  // place after the new REventCalendar statement and before the display

**Format of Month/Year**

`$display->setMonthFormat("Y M");` Option to change the format of the Month and Year displayed in the calendar

This is a string with the following options

**Month**

F - A full textual representation of a month, such as January or March, e.g. January through December

m - Numeric representation of a month, with leading zeros, e.g. 01 through 12

M - A short textual representation of a month, three letters, e.g. Jan through Dec

n - Numeric representation of a month, without leading zeros, e.g. 1 through 12

**Year**

Y - A full numeric representation of a year, 4 digits, e.g. Examples: 1999 or 2003

y - A two digit representation of a year, e.g. Examples: 99 or 03

Valid options would be:

`"Y M"` to give `2016 Jan`

`"F 'y"` to give `January '16`

`"F Y"` to give `January 2016`


**Setting you own CSS Styles**

The following options are useful if you want to use a CSS file to alter the presentation of the walks.

Set the `<div>` class for any walks displayed

`$events->setWalkClass("class");` 



