GeoForce/Mapfolio Test Scripts

### Overview
The purpose of this document is to provide guidance to a tester when walking thru the Mapfolio application.  It will outline major features of the app and expected behavior.

### Test Site URL
http://54.187.215.30/mapfolio/index.html#/map@-7.710992,123.244629,5(satellite,gadm0),projectHealth

### Major Features/Expected Behavior
####1) Page Load - 
Visiting the Test Site URL and entering the credentials should open the Mapfolio web application.  The URL above should open the app with a view of Indonesia and northern Australia (or so).
The THEME is Project Health, meaning country boundaries (gadm0 in the URL) should be showing and should be color coded as either transparent/clear (meaning no active project info), Red, Green or Yellow.

####2) Map navigation - 
You should be able to pan the map by clicking and holding down while moving your mouse/trackpad.  You should be able to zoom in/out by clicking on the Plus/Minus icons in the top left corner of the map, using a mousewheel, or by using the trackpad double swipe up/down (on a Mac).

####3) Country/Feature interaction - 
The color coded countries should be clickable.  You should be able to click either within the country boundary itself or on the 'bubble' (circular icon).  Doing so should cause a details panel to 'fly in' from the top right side of the page.

####4) Details Window - 
Following from item 3, the details window should appear when a country boundary is clicked on the map.  The details window should display the name of the feature that was clicked (if a country, then the country name should appear.)  In addition, non-clear countries (ones that are filled in with Red, Green or Yellow or other color) should have a list of projects or disasters happening at that location. <image>
