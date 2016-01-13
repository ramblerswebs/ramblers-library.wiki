# What to do if the code does not display correctly

## Web site displays a blank page

If the web site just displays a blank page then something fundamental has happened. Follow the steps below
* Go into the **Global Configuration **and 
* Enter the **System** tab and set **Debug **to Yes
* Enter the Server tab and set **Error Reporting** to maximum
* Save the **Global Configuration**
* Clear the Joomla cache and refresh the screen
This should result in the site displaying an error message. Try and correct the error.

Set **Global Configuration** options back to **Debug **No and **Error Reporting** Default

## Web page displays just the PHP Code
* Check the <?php and ?> around the code are coorect and start in column 1.
* If the code is in a Module did you set the Prepare Content option to yes
* Clear Joomla the cache and refresh the screen

## Article/Module is blank where the PHP display should be

First thing to do is to carefully check your code
* is the walksfeed url correct, is the group code correct
* Are all the lines the correct case? The code is case sensitive. 
* Do lines have correct semicolons (;) ?

If that does not help then try changing the following lines
change the lines
`//error_reporting(E_ALL); `
`//ini_set('display_errors', 1);`
to 
`error_reporting(E_ALL); `
`ini_set('display_errors', 1);`

This turns on some error reporting.
Clear the Joomla cache and refresh the screen

## How to check the Walks Feed url is correct and what walks are being retrieved.





