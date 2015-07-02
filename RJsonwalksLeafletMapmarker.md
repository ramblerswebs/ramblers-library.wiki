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

There are no additional options