GeoForce/Mapfolio Test Scripts

### Overview
The purpose of this document is to provide guidance to a tester when walking thru the Mapfolio application.  It will outline major features of the app and expected behavior.

### Test Site URL
http://54.187.215.30/mapfolio/index.html#/map@-7.710992,123.244629,5(satellite,gadm0),projectHealth

###Themes
Themes are the business data that Red Cross cares about.  It's the data being pulled out of SalesForce.com every night for display in the Mapfolio app.  Current theme choices are: Project (count), Project Risk, Project Health, Disaster, Disaster Type.

Each Theme has a different color coding scheme and different properties in the details panel.

#####Project
Project theme will show a color coded map consisting of White to Green shaded areas.  The darker the green, the more projects there are in a boundary.  The bubbles contain numbers corresponding to the counts of projects within or at that area.  

Projects have corresponding 'Indicators' in the details panel.  Indicators are any metric that is being tracked for a project.  # blankets or # tents distributed are examples of indicators.

#####Disaster
Disaster theme will show color coded regions on the map based on where Red Cross is about to, or is actively responding to a disaster. Bubbles with numbers equate to how many disasters are being addressed at or within a particular boundary. Historical disasters are not show on the map, but if an area is clicked on that contains a historical disaster, it will appear in the details panel as an 'inactive' disaster.

#####Disaster Type
Same as Disaster theme, but the bubbles contain Standardized Icons that related to the type of disasters happening in that location. Only the first Disaster Type at a boundary is symbolized if there are multiple.

##### Project Risk
Project Risk color codes boundaries based on the risk entered into the Salesforce.com system.
Bubbles still show project counts per boundary.

Project Risk theme has associated 'Risks' that appear as the 2nd tab in the details panel.

##### Project Health
Project Health color codes boundaries based on the health of a project as entered into the Salesforce.com system.
Bubbles still show project counts per boundary.

Project Health theme has associated 'Health' items that appear as the 2nd tab in the details panel.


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

####12) Filters
The next icon on the left side of the page is Filters.  Depending on if you are looking at the Project THEME or Disaster or Disaster Type THEMES, the filters panel will behave differently.
The filters panel is active when Project or Disaster or Disaster Type themes are active.  For other themes, this icon should be grayed out and disabled.

#####Project Filters
When Project THEME is active, clicking the filters icon should open a panel containing lots of options.
The first tab in the project filter panel is Sector filters.  This is a checkbox list with all of the Red Cross Sectors (Project types) listed.  Checking the boxes should alter the map to only show matching boundaries (countries, states or counties) that match the sectors that you've checked.

The other tabs are Date/Status/Budget and Custom.
(I wouldn't spend too long on these other tabs.  I don't have a good idea of what values to use to test these other filters.)

#####Disaster Filters
When Disaster or Disaster Type THEME is selected, the filters panel will look different.
(Currently not in the dev site.  WOrking on that).

Disasters filters consist of being able to filter by Disaster Type. Since there are many types, they have been categorized

Any filters that are chosen should be saved into the URL (preserving the state of the app).

####13) Basemaps
The 4th icon on the left side of the page is 'Basemaps'.  The basemaps panel shows thumbnails for different types of basemaps to choose for the map.  Clicking on one should change the basemap.

