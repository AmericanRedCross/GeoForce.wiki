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

####5) Details Window interaction
If there is a list of projects or disasters in the details window, clicking on one of the names should open a new view of information about the particular disaster/project you clicked on.  In this view, there are 2 tabs, Details and Health (if looking at project health).  The label of the 2nd tab will change based on the selected THEME.  You should be able to switch between the tabs.  Note that the 2nd tab may not contain any information.  You should be able to go back to the list of projects/disasters for a country by clicking the 'Back to List' link at the top left of the details panel. 

####6) More details window
If you're at the list of projects/disasters for a country, click on one.  The info for that project will appear.  At the bottom of the details panel, there should be 2 buttons - 'Show more details' and 'view in ECOS'.  Show more details should bring in more properties (show more information about the project).  You can click the button (now called 'Show less details') again to go back to the shortened view.

Clicking on 'View in ECOS' links to a password-protected Salesforce.com instance.  For the purposes of testing on the staging site, clicking this button should open a new tab with a Salesforce.com login screen.

####7) Secondary tab - 
As mentioned in item 5, the 2nd tab may be called either Health, Indicators, RFA (Requests for Assistance) or another name.  If there is a list of items in this 2nd panel, you should be able to click on one and see more information about that item.  In the case of Health, the list should be ordered with the most recent month at the top, and older months beneath it.  Clicking on one of these items (as previously mentioned) will open up more info about it.  In the top of the panel that appears with this info, there should be a 'back to health list' link that will take you back to the list of items in the 2nd panel.

####8) Left Hand Icons 
On the left side of the page, there is a vertical list of icons.  These icons control the visibility of panels that do different things.  The topmost icon will toggle a 'Stories' panel.  Stories are pre-saved configurations of the state of the map application.  For example, a story might be the map zoomed in to a particular area of interest, with a particular theme enabled, and specific layers turned on.  Clicking on a story thumbnail should set the application to that pre-saved state. (I think that right now one of the stories is for a disaster that is no longer active.)  So it zooms to Philippines, but no disaster shows up. It has since expired.

####9) Layers Icon
The 2nd icon on the left side of the page is Layers.
Clicking this button should toggle the layers panel visibility. 
In this area, you should be able to turn off the 'bubbles' by unchecking 'ECOS Count Bubbles'.  You can also turn off the country boundaries by unchecking ECOS Overlay. (When looking at Disaster or Disaster Type THEME, the boundaries are FORCED on, so unchecking this box doesn't do anything).

####10) Boundary Layers
Until now, we've only discussed country boundaries on the map.  However, we have multiple boundary layers available to view.  Level 0 is country.  Level 1 is equivalent to State.  Level 2 is equivalent to County. 4 & 5 are not yet available.  Level 2 is only visible at certain zoom levels (still working on notifying the user of this).  It should be possible to switch between levels by either clicking on the corresponding radio button in the Layers panel, or by choosing the level from the menu in the bottom right of the screen.  

Note that when disaster or disaster type themes are enabled, only Gadm0 can be viewed.

####11) Other layers
The layers panel has 3 tabs.  The first contains boundary layers and the ability to turn off bubbles.
The 2nd tab is labeled 'search'.  It lists a group of other layers that are available to overlay (no legend for these items currently).  Note that some of these overlays have old/bad URLs and don't display anything.  It would be helpful to know which of these layers works and which show nothing.
The last tab is for uploaded data, which will be covered in another section.


