This display option displays walks in an "accordian" list. Brief details of each walk are listed. The user can click on a walk and an "accordian" drop down is displayed with the full walk details.

## Syntax
Specify a url that describes the National Grading structure

`$display->nationalGradeHelp = "http://somewhere.com/grades.html";` 
 
Specify a url that describes the local Group's Grading structure

`$display->localGradeHelp = "http://somewhere.com/grades.html";` 

The Html `<a>` target for the above url

`$display->nationalGradeTarget = "_parent";`  

The Html `<a>` target for the above url

`$display->localGradeTarget = "_parent";` 


The following two options are useful if you want to use a CSS file to alter the presentation of the walks.

Set the `<div>` class for the overall collection of walks

`$display->setWalksClass("class");` 

Set the `<div>` class for each walk

`$display->setWalkClass("class"); `

Should maps be displayed in a popup window or a normal 

`$display->popupLink = true;` - true or false, window/tab