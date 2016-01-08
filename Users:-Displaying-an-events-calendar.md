The Group Walks and Events Manager allows both walks and events to be defined.

At the moment it is only possible to get a feed containing walks. There is no feed to retrieve events.

Below we describe how to display an Events Calendar, 

> <?php
> error_reporting(E_ALL);
> ini_set('display_errors', 1);
> $rafeedurl ="http://www.ramblers.org.uk/api/lbs/walks?groups=de01,de02,de03,de04";
> $feed=new RJsonwalksFeed($rafeedurl); // standard software to read json feed and decode file
> $events=new REventGroup();
> $events->addWalks($feed);
> $display= new REventCalendar(250); // code to display the walks in a particular format
> $display->Display($events);  // display walks information
> ?>