Joomla uses a strict naming convertion for classes. The name of the class tells you where the class is stored. For this library class names are of the form
* RJsonwalksStdSimplelist (R Jsonwalks Std Simplelist) is stored in the  ramblers/jsonwalks/std/simplelist.php file/folder

Ramblers Library contains a number of classes including the following 

* [[RJsonwalksFeed]] - this is the main class to read and display a walks feed (using the specified display class)
* [[RJsonwalksWalks]] - this class contains the collection of walks retrieved from the JSON feed
* [[RJsonwalksWalk]] - this class contains all the details of each walk. The system creates these objects with similar  properties to the JSON file. But it also creates some extra properties to make the data easier to display. 
* [[RJsonwalksLocation]] - holds location details for the meeting, starting and finishing places
* [[RHtml]] - this class provides a number of helper functions
* [[RFeedhelper]] - will read and cache a walks feed.
* [[RJsonwalksDisplaybase]] - a class to base display classes

the walks and walk classes process the JSON walks feed and turn it into a collection of walk objects.
