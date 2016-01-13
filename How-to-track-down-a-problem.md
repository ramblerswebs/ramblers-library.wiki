# What to do if the code does not display correctly

## Web site displays a blank page

If the web site just displays a blank page then something fundamental has happened, an error in your code. Follow the steps below
* Go into the **Global Configuration** and 
* Enter the **System** tab and set **Debug** to Yes
* Enter the Server tab and set **Error Reporting** to maximum
* Save the **Global Configuration**
* Clear the Joomla cache and refresh the screen
This should result in the site displaying an error message. Try and correct the error, also see other advice below.

Set **Global Configuration** options back to **Debug** No and **Error Reporting** to Default

## Web page displays just the PHP Code
* Check the <?php and ?> around the code are correct and start in column 1.
* If the code is in a Module did you set the **Prepare Content** option to yes
* Clear the Joomla cache and refresh the screen

## Article/Module is blank where the PHP display should be

First thing to do is to carefully check your code
* is the walks feed url correct, is the group code correct
* Are all the lines the correct case? The code is case sensitive. 
* Do lines have correct semicolons (;) ?

If that does not help then try changing the following lines

change the lines

```
//error_reporting(E_ALL);
//ini_set('display_errors', 1);
```

to 

`error_reporting(E_ALL); `

`ini_set('display_errors', 1);`

This turns on some error reporting.
Clear the Joomla cache and refresh the screen

## How to check the Walks Feed url is correct and what walks are being retrieved.

You can check if your walks feed url is correct and what walks are being retrieved by
* Find the $rafeedurl statement  
`$rafeedurl="http://www.ramblers.org.uk/api/lbs/walks?groups=de02"; `
* copy the url part
`e.g. http://www.ramblers.org.uk/api/lbs/walks?groups=de02`
* and paste it into the address bar of your browser

You should see a display of your walks in an XML format.
Below is a snippet of a typical display.
If you get this sort of display then your walks feed url is probably correct. You can inspect it to see if all the walks your expected are present in the file. Contact London if you think you are not retrieving the correct walks.

If you get an error message instead of an XML output then look at the syntax of the feed url.

**Typical XML display**
`<ArrayOfWalk xmlns:i="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://schemas.datacontract.org/2004/07/Unified.ram.Common.classes.lbs">`

  `<Walk>`

    `<AdditionalNotes></AdditionalNotes>`

    `<AscentFeet i:nil="true" />`

    `<AscentMetres i:nil="true" />`

    `<AttendanceChildren i:nil="true" />`

    `<AttendanceMembers i:nil="true" />`

    `<AttendanceNonMembers i:nil="true" />`

    `<CancellationReason></CancellationReason>`

    `<Date>2016-01-13T00:00:00</Date>`

    `<DateCreated>2015-11-18T15:42:07+00:00</DateCreated>`

    `<DateUpdated>2015-11-18T15:42:27+00:00</DateUpdated>`
    
