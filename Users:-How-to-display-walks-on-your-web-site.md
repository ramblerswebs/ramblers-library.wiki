You can add any of our display formats into articles or modules

You can display your walks in a various ways, tables, lists, accordion, and maps. Either within an article or a module.

## How to invoke a feed and display your walks in an article or Custom html module

All you need do is include PHP code, similar to the following, in some position within your article or module.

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

### Copying code to your article or modules

**Please note** that if you copy any example code from this wiki to an article or module then you MUST paste it in as plain text. Otherwise you will copy in some formatting tags which will mean your walks are not displayed correctly. There are some ways of doing this
* paste the text into Notepad or equivalent, and then copy and paste it from there
* paste the text in using the Joomla/JCE Paste as text option
* alternatively retype the statements.
* If you have already copied the text across then you can also highlight the text and use the JCE Clear Formatting option.

## Including the output of a feed in a Custom html module

To list walks in a Custom HTML module you include code similar to the above within the module.

The most suitable display class is RJsonwalksStdNextwalks, 

```
$display= new RJsonwalksStdNextwalks(); // display walks in a Next Walks format

```

**Note:** You MUST also set the module option **Prepare Content**, this option is under the Options tag (J3) and it should be set to **YES**.

If this option is not set the code is displayed and not processed.

## Notes on above code

Note the code uses a class called  RjsonwalksFeed to read the json walks feed and process the data. The user can then select one or more display formats. Here we have used two different ways of displaying the walks information.

1 `RJsonwalksStdFulldetails `- to list the walks with full details in an accordion display

2 `RjsonwalksStdWalkscount `- to list the number of walks

* $rafeedurl - set the url of the JSON walks feed that you wish to display, for details of the options on the feed url see [[Ramblers: Group walks and events manager]]
* RJsonwalksStdFulldetails(); is one of a set of standard codes to display your walks in a specific format. 
* $feed->Display($display); - this statement actions the displays the walks in your defined format
* another display format are then used to display the walks information a second time.


If you get errors then use these statements to get error reporting while you are testing your code.

``` 
error_reporting(E_ALL);  // comment out once your script is working
ini_set('display_errors', 1);  // comment out once your script is working
```
**[[List of all the display formats that are available]]**

### Notes 

Once the new RJsonwalksFeed class object has been created there are a number of actions that can be taken on the whole feed.

*    `$feed->setNewWalks($days);` - sets a flag to say the walk is 'new' if it was modified in the last $days
*    `$feed->filterGroups($groups);` - removes any walks for groups not in the list
*    `$feed->filterDayofweek($days);` - removes any walks held on days not in the list
*    `$feed->noWalks($no);` - remove any walks above this number, the oldest walks are removed
*    `$feed->filterStrands("strand");` - remove any walks that are not in this strand
*    `$feed->setDisplayLimit($no);` - this limits the number of walks that are initially displayed. If there are more walks then a button appears at the end of the list so that the user can display the next group of walks 
*    `$feed->filterDateRange($datefrom, $dateto);` - select walks within a date range
*    `$feed->filterTitle($filter, $option);` - remove or keep walks whose title is equal to $filter, $option='remove' or 'keep', the default is remove.
*     `$feed->filterTitleContains($filter, $option);` - remove or keep walks whose title contains $filter, $option='remove' or 'keep', the default is remove.
*     `$grades=['Leisurely','Technical'];` - set up an array contain one or more national walk grades from the list Easy Access, Easy, Leisurely, Moderate, Strenuous ,Technical
*     `$feed->filterNationalGrade($grades);` - remove walks whose grades are not in the list.

	


**Examples**

```
   $feed=new RJsonwalksFeed($rafeedurl);
   $feed->setNewWalks(10);
   $feed->filterGroups(array("de01","de02"));
   $feed->filterDayofweek(array("Saturday","Sunday")); 
   $feed->noWalks(5);
   $feed->filterStrands("changed since first published"); 
   $feed->setDisplayLimit(50);
   // filter feed by dates
   $datefrom=new DateTime('2016-05-01'); // set start date
   $dateto=new DateTime('2016-06-11');  // set end date
   $feed->filterDateRange($datefrom, $dateto);  // remove walks outside date range
   // or filter feed from date and date interval
   $datefrom=new DateTime(); // set date to today
   $dateto=new DateTime(); // set date to today
   $dateto->add(new DateInterval('P1M')); // add one month, 'P3M' is 3 months, 'P30D' is 30 days
   $feed->filterDateRange($datefrom, $dateto);

```

**[[List of all the display formats that are available]]**

**[[Ensuring the most up to date information is being displayed]]**

**[[How to track down a problem]]**