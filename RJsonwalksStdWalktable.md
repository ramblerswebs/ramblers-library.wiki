The display lists your walks as a table with the following headings
"Date", "Meet", "Start", "Title", "Distance", "Grade", "Contact"

Note that the Meet column is missed out if none of your walks contains a meeting place

## Example code to add to your article or module
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";`
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksStdWalktable(); // code to display the walks in a particular format
$display->setTableClass("pantone7474white"); // optional statement to set table colour
$display->addGroupName=true; // optional statement to add Group name
$feed->Display($display);  // display walks information
?>
```
The following optional statements can be added in a similar way to the above

`$display->setTableClass("class");` display class to set the table format/header. It can be of the format
pantonexxxx or pantonexxxxwhite where xxxx is a Ramblers pantone number e.g. 7474
The first form displays black text and the second displays white text in the table header

`$display->addGroupName=true;`  (or false) If true this statement causes the Group Name to be added to the table contents.

`$display->link=true;` (or false) If true a link from the walk's title is set up to go to the appropriate Walks Finder display of the walk.

`$display->addDescription = true;` (or false) If true (the default) then the walks Description field is displayed under the Title.

`$display->addLocation = false; If true (the default) then the gridref and postcode is added to the Meeting and Starting details.

Specify if national walk grade icons should be displayed, the default is true.
`$display->displayGradesIcon=true;` or false.

`$display->displayGradesSidebar=true;` or false. Specify if a sidebar should be displayed that links to a page describing the National walking grades, the default is true.

**Email display format**

[[Options for setting the format of how emails are displayed]]

**Advanced options**

`$display->setTableClass("class");`  This can be used if you wish to set up your own css style sheet to format the table. Class is your own class name for the table div, normally blank.

`$display->setWalkClass("class");`  This can be used if you wish to set up your own css style sheet to format the each walk. This is the your class name for the date/group div, normally set to "walk". Note that the walk status is concatenated on the end of the class name. This allows you to highlight changed or cancelled walks.