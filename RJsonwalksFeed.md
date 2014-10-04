# RJsonwalksFeed

## Purpose
To read and cache a specified Json feed and allow the display of that feed

## Description

$feed= new RJsonwalksFeed($url); // read and cache a walks feed defined by $url

$feed->display($displayClass);  // display the feed using the display class

$feed->clearCache(); // clear any cache files