To provide a table of walks leaders / contacts for future walks

**Format**
```
Contact Email Telephone 1 Telephone 2

````

**Example**
```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ='http://www.ramblers.org.uk/api/lbs/walks?groups=de02'; // change de02 to your group's code
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display=new RJsonwalksStdLeaderstable();
$feed->Display($display);  // display walks information
?>
```

**Options**
`$display->setTableClass("class");` to set the class (format) of the table. class can be set to the form pantonexxx or pantonexxxwhite. Where xxx is a Ramblers pantone colour (e.g.7474). white specifies white text rather than balck. 

**Email display format**

[[Options for setting the format of how emails are displayed]]