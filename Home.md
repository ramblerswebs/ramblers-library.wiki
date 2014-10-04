# Ramblers json walks feed.

## Purpose

The new Group Walks facility in the Ramblers web site can provide a feed of a group(s) walks in a format called JSON.

This document describes one way of processing this data specifically within a Joomla 3 web site. This allows you to display walks as part of your web site and in your own formats rather than provided by Central Office.

To process such a walks feed requires some custom PHP code. This could be implemented as a Joomla extension. However the method chosen is to use a standard extension called DirectPHP.
DirectPHP allows PHP code to be included within an Article or a Custom HTML module and hence its output be displayed as part of the article or module. This means we don't have to worry about how to write Joomla extensions. Also additional information can be included in the articles of Custom Html Module. You are also able to customise the code to your requirements.

[[Users: How to display walks on your web site]]

[[Web site: Installing the Ramblers Library software]]

[[Developers: How to add your own display formats]]


## Implementation

If you install DirectPHP please remember to enable the plugin.
A number of Library PHP files are required. These files are stored in a directory called ramblers in the Joomla root directory. 
In addition to the above a Ramblers plugin is required which enables the above libraries to be accessed by Joomla.

The master code for these are stored on https://github.com/ramblerswebs/ramblers-library 

##File structure

Under the ramblers folder are the following
* jsonwalks - containing classes relevant to the json walks feed
* jsonwalks/std - containing classes to display walks in some sample/standard ways
* json/code - where code is the code for a group or area. e.g. de02 holds ways of displaying walks for Derby & South Derbyshire group

* html - classes to help produce html tags
* feedhelper - classes to read and cache a walks feed 
* users - some test classes to access users membership data
* sql - some classes to query the sql databases


Ramblers Library contains a number of classes including the following 

* [[RJsonwalksFeed]] - this is the main class to read and display a walks feed (using the specified display class)
* [[RJsonwalksWalks]] - this class contains the collection of walks retrieved from the JSON feed
* [[RJsonwalksWalk]] - this class contains all the details of each walk. The system creates these objects with similar  properties to the JSON file. But it also creates some extra properties to make the data easier to display. A full description is required once the JSON feed is available. 
* [[RJsonwalksLocation]]
* [[RHtml]] - this class provides a number of helper functions
* [[RFeedhelper] - will read and cache a walks feed.

the walks and walk classes process the JSON walks feed and turn it into a collection of walk objects.
Please note that the names of classes are case sensitive. For instance RJsonwalksWalks must have the R, J and the W in uppercase , with the rest in lower case.





##Custom Display Methods
Custom display formats can be stored in a folder with the name of your group code. E.g. de02 for Derby & South Derbyshire group

#Classes
RHtml
<h2>RHtml</h2>
RHtml::addTableHeader($cols) where $cols is an array. Create the html code for a row of table header tags containing the data values $cols.

RHtml::addTableRow($cols) where $cols is an array. Create the html code for a row of table tags containing the data values $cols.

for example 
```      echo RHtml::addTableHeader(array("Date", "Meet", "Start", "Title", "Distance", "Grade", "Leader"));
  ```
