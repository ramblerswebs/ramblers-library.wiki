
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
*    `$feed->filterTitleContains($filter, $option);` - remove or keep walks whose title contains $filter, $option='remove' or 'keep', the default is remove.
*    `$grades=['Leisurely','Technical'];` - set up an array contain one or more national walk grades from the list Easy Access, Easy, Leisurely, Moderate, Strenuous ,Technical
*    `$feed->filterNationalGrade($grades);` - remove walks whose grades are not in the list.

	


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