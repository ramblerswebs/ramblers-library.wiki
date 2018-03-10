This display option displays walks in an "accordian" list. Brief details of each walk are listed. The user can click on a walk and an "accordian" drop down is displayed with the full walk details.

**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02';
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdFulldetails();
$display->localGradeHelp="http://www.derbyramblers.org.uk/walks-leader/ra-walk-grades.html";
$display->nationalGradeHelp="http://www.derbyramblers.org.uk/walks-leader/ra-walk-grades.html";
$feed->Display($display);  // display walks information
?>
```

## Syntax

**The following are optional and can be omitted**

Specify a url that describes the National Grading structure

`$display->nationalGradeHelp = "http://somewhere.com/grades.html";` 
 
Specify a url that describes the local Group's Grading structure

`$display->localGradeHelp = "http://somewhere.com/grades.html";` 

The Html `<a>` target for the above url

`$display->nationalGradeTarget = "_parent";`  

The Html `<a>` target for the above url

`$display->localGradeTarget = "_parent";` 

Specify if the Groups name should be highlighted for each walk

`$display->displayGroup=true;` the default is false

Specify if the contact name and telephone should be added to summary line

`$display->addContacttoHeader=true;`

Specify if national walk grade icons should be displayed, the default is true.
`$display->displayGradesIcon=true;` or false.

Specify if national walk grades help page sidebar should be displayed, the default is true.
`$display->displayGradesSidebar=true;` or false.

The following two options are useful if you want to use a CSS file to alter the presentation of the walks.

Set the `<div>` class for the overall collection of walks

`$display->setWalksClass("class");` 

Set the `<div>` class for each walk

`$display->setWalkClass("class"); `

**Email display format**

[[Options for setting the format of how emails are displayed]]