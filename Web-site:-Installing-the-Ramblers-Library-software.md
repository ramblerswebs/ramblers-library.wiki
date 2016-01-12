## Implementation

**NOTE**: the Ramblers Library software is designed to run under Joomla 3+ and will not run under Joomla 2.5.

The following items need to be installed on a Joomla 3 web site to enable this library to display walks feeds

* Install DirectPHP and enable the plugin.
* Download this library (as a zip file) and install it.
* Install our Ramblers plugin and enable it. This enables the above libraries to be accessed by Joomla. See https://github.com/ramblerswebs/ramblersplugin
* You should now be able to add code to your articles and Custom HTML modules to display walks information
* You also need the RA Footer module enabled to provide formatting of the outputs.

### Implementation Method

To process a walks feed requires some custom PHP code. This could be implemented as a Joomla extension. However the method chosen is to use a standard extension called DirectPHP.
DirectPHP allows PHP code to be included within an Article or a Custom HTML module and hence its output be displayed as part of the article or module. This means we don't have to worry about how to write Joomla extensions. Also additional information can be included in the articles of Custom Html Module. You are also able to customise the code to your requirements.

