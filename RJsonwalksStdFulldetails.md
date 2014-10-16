This display option displays walks in an "accordian" list. Brief details of each walk are listed. The user can click on a walk and an "accordian" drop down is displayed with the full walk details.

## Syntax

`$display->nationalGradeHelp = "http://somewhere.com/grades.html";` -specify a url that describes the National Grading structure
 
`$display->localGradeHelp = "http://somewhere.com/grades.html";` -specify a url that describes the local Group's Grading structure

`$display->nationalGradeTarget = "_parent";` - the Html `<a>` target for the above url 

`$display->localGradeTarget = "_parent";` - the Html `<a>` target for the above url 


The following two options are usefull if you want to use a CSS file to alter the presentation of the walks.

$display->setWalksClass("class") - set the `<div>` class for the overall collection of walks

$display->setWalkClass("class") - set the `<div>` class for each walk

`$display->popupLink = true;` - true or false, should maps be displayed in a popup window or a normal window/tab