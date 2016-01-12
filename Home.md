# Ramblers Library

This wiki describes the options that can be included in a Ramblers website when you are using this library.
The library's main focus is on displaying walks from the Group Walks and Events system.
However there are other minor facilities and it is hoped that we can also retrieve and display Events in the future. This will require an Events feed being available.

# Ramblers json walks feed.

## Purpose

The new Group Walks facility in the Ramblers web site can provide a feed of a group(s) walks in a format called JSON.

This document describes one way of processing this data specifically within a Joomla 3 web site. This allows you to display walks as part of your web site and in your own formats rather than provided by Central Office.

To process such a walks feed requires some custom PHP code. This could be implemented as a Joomla extension. However the method chosen is to use a standard extension called DirectPHP.
DirectPHP allows PHP code to be included within an Article or a Custom HTML module and hence its output be displayed as part of the article or module. This means we don't have to worry about how to write Joomla extensions. Also additional information can be included in the articles of Custom Html Module. You are also able to customise the code to your requirements.

## Features

Using these methods has a number of advantages such as
* The latest information is displayed from Walks Finder, so when a walks editor changes a walk you don't have to change your web site
* Cancelled walks are flagged and can be listed
* Changed walks are flagged and can be listed
* Walks associated with a particular strand can be displayed

## Further information

**[[Users: How to display walks on your web site]]**

**[[Web site: Installing the Ramblers Library software]]**

**[[Developers: How to add your own display formats]]**

**[[Ramblers: Group walks and events manager]]**
