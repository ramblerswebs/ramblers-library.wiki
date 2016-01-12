You can add any of our display formats into articles or modules

You can display your walks in a various ways, tables, lists, accordion, and maps. Either within an article or a module.

## How to invoke a feed and display your walks in an article

All you need do is include PHP code, similar to the following, in some position within your article.

```
Some text in the article.
<?php
//error_reporting(E_ALL); // Uncomment these two lines to get errors displayed
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02"; // replace de02 with your group's code
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$display= new RJsonwalksStdFulldetails(); // code to display the walks in a particular format
$feed->Display($display);  // display walks information 

$display=new RJsonwalksStdWalkscount(); // additional displays can be be used
$feed->Display($display);  // display walks information a second time
?>
Some further text in the article 
```
**Please note** that if you copy any example code from this wiki to an article or module then you MUST paste it in as plain text. Otherwise you will copy in some formatting tags which will mean your walks are not displayed correctly. There are some ways of doing this
* paste the text into Notepad or equivalent, and then copy and paste it from there
* paste the text in using the Joomla/JCE Paste as text option
* alternatively retype the statements.
* If you have already copied the text across then you can also highlight the text and use the JCE Clear Formatting option.

### Notes on above code

Note the code uses a class called  RjsonwalksFeed to read the json walks feed and process the data. The user can then select one or more display formats. Here we have used three different ways of displaying the walks information.

1 `RJsonwalksStdFulldetails `- to list the walks with full details in an accordion display

2 `RjsonwalksStdWalkscount `- to list the number of walks

3 `RjsonwalksStdListleaders `- to list the leaders

* $rafeedurl - set the url of the JSON walks feed that you wish to display, for details of the options on the feed url see [[Ramblers: Group walks and events manager]]
* RJsonwalksStdFulldetails(); is one of a set of standard codes to display your walks in a specific format. 
* $feed->Display($display); - this statement actions the displays the walks in your defined format
* another two display formats are then used to display the walks information a second and third time.


If you get errors then use these statements to get error reporting while you are testing your code.

``` 
error_reporting(E_ALL);  // comment out once your script is working
ini_set('display_errors', 1);  // comment out once your script is working
```
**[[List of all the display formats that are available]]**

### Notes 

Once the new RJsonwalksFeed class object has been created there are a number of actions that can be taken on the whole feed.

*    `$feed->setNewWalks($days);` - sets a flag to say the walks is 'new' if it was modified in the last $days
*    `$feed->filterGroups($groups);` - removes any walks for groups not in the list
*    `$feed->filterDayofweek($days);` - removes any walks held on days not in the list
*    `$feed->noWalks($no);` - remove any walks above this number, the oldest walks are removed
*    `$feed->filterStrands("strand");` - remove any walks that are not in this strand

**Examples**

```
   $feed=new RJsonwalksFeed($rafeedurl);
   $feed->setNewWalks(10);
   $feed->filterGroups(array("de01","de02"));
   $feed->filterDayofweek(array("Saturday","Sunday")); 
   $feed->noWalks(5);
   $feed->filterStrands("changed since first published"); 

```

**[[List of all the display formats that are available]]**

**[[Ensuring the most up to date information is being displayed]]**

## Include the output of a feed in a custom html module

To list walks in a Custom HTML module you include code similar to the above within the module.

The most suitable display class is RJsonwalksStdNextwalks, including code based on that below will list brief details of each walk.

```
<?php
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
$rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de02";
$feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
$feed->setNewWalks(10); // new is up to 10 days
$feed->noWalks(5); // set number of walks
$display= new RJsonwalksStdNextwalks(); // code to display the walks in a particular format
$feed->Display($display);  // display walks information
?>
```

**Note:** You must also set the module option **Prepare Content**, this option is under the Options tag (J3) and it should be set to **YES**.

If this option is not set the code is displayed and not processed.