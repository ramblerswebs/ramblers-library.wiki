This display type shows your future walks on a map (Leaflet). 
You can click on a walk and see some details. From the popup you can click to Walks Finder to see all details.

## Example

```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksLeafletMapmarker();
$feed->Display($display);
?>
```

## Syntax

`$display->setLegend("option"); `- by default a legend is displayed at the top/above the map.
Possible values of "options":-
* "top" - display legend above map
* "bottom" - display legend below map
* "none" - do not display a legend
* "top bottom" - display legend above and below map


`$display->displayGradesSidebar=true;` or false. Specify if a sidebar should be displayed that links to a page describing the National walking grades, the default is true.


