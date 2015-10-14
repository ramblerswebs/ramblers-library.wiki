The Group walks and events manager is the Ramblers’ online system for managing group walks. It was introduced in September 2014 and replaced our previous Group Walks Finder system.

For information about this system and the details of the walks feeds that are provided go to the Volunteer Toolkit on the Ramblers web site [http://www.ramblers.org.uk/](http://www.ramblers.org.uk/)
See the Editors Manual.

At the time of writing the direct link to the correct section is

[http://www.ramblers.org.uk/volunteer-zone/support-and-development/volunteer-toolkits/group-walks-and-events-manager.aspx](http://www.ramblers.org.uk/volunteer-zone/support-and-development/volunteer-toolkits/group-walks-and-events-manager.aspx)

**Here is an extract of the Editors Manual that describes the walks feed url option** (NOTE THIS MAY NOT BE UP TO DATE)

> The Group Walks finder also has a feed that provides information in XML/JSON format.
> Feed URL and Syntax
> (DE02 used in the examples below being the code for the Derby & S Derbyshire Ramblers)

> * **Basic syntax** – http://www.ramblers.org.uk/api/lbs/walks?groups=DE02 (for a list of all walks by this group)

> * **Full syntax** – http://www.ramblers.org.uk/api/lbs/walks?groups=DE02,DE01&days=Saturday,Sunday&distance=4-10&limit=5&dow=1

> **Parameters**

> Specify any or none of the following each separated by "&":
> * **Groups**=DE02,DE01 - where DE01,DE02 is a list of one or more comma separated group codes.
> * **Days**=Saturday,Sunday – is a list of one or more days of the week that restrict which walks are listed (the default is all days)
> * **Distance**=4-10 – is a range of distances that restrict which walks are listed (the default is all distances)
> * **Limit**=5 – is the maximum number of walks to display (the default if not provided is 20)
> * **Dow**=0 OR dow=1 – is to specify whether the day of the week should be displayed in the walks title (the default is 1 to display the day of the week)


> Cancelled walks, together with the reason, are included so you are able to flag this information via your web site.