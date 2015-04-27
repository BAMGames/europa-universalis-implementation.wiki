# Developer Diary

It looks like a development diary, it smells like a development diary, it tastes like a development diary but it is not a development diary.

## 2015/03/17

Creation of the repositories on github.  
Initialization of the arborescence.  

## 2015/03/19

Integration of the [Unfolding API](http://unfoldingmaps.org/) with the Europa Universalis an acquaintance has made (based on the same technology as Google Map or OpenStreetMap).  
After dosing a couple times my acquaintance website, implementation of a caching system for the map.  
Parsing of the postscript file used for the Europa Universalis Map to generate in-game borders.  

## 2015/03/22

The Unfolding API has the bad habit of drawing everything, even when not needed (ie not in screen). Implementation of my Marker class which draw only if it is visible on screen.
Addition of a color mode (by pressing C key) to draw provinces in color.

## 2015/03/23

Implementation of MultiPolygon and military rounds tiles in the parsing of the postscript file.  
Implementation of the province selection.  
Implementation of the new Unfolding API to have the interior rings (enclave) feature. Rewriting of the selection behavior to consider the interior rings.  
Addition of the zoom provinces in the Europe Map.  

## 2015/03/24

Generation of the neighbors for each province.  
Integration of an overview static map.  
Displaying an information panel with the neighbors informations.  

## 2015/03/25

Suppression of multiple clone borders.  
Displaying of a counter and moving it trough the Information panel.  
Implementation of hovering counters on the map to display them properly when they are stacked. 

## 2015/03/26

Management of stacks instead of counters on a province.  
Display of multiple stacks on a single province.  
Drag&Drop of a stack on a neighboring province.  

## 2015/03/27

Only VOs.  

## 2015/04/07 (and past week, wanted to commit a functional server side)

Implementation of a web application.  
Integration of CXF for the SOAP Web Services.  
Initialization of the entities for the database for existing VOs.  
Implementation of a mapping layer for existing VOs.  
Integration of flyway for database updates.  

## 2015/04/10

Addition of borders server side.  
Drag&Drop works on MultiProvince now.  
Provinces in the zoom panel of the european map have now priority in drawing purpose.  
Contextual Menu on a province.  
InfoView now displays the stacks of the selected province.  
Drag&Drop in the infoView to manage the stacks.  

## 2015/04/11

Refactoring of mouse handlers.  
Addition of a contextual menu in the InfoView to disband counters.  

## 2015/04/12

Refactoring of Contextual Menu in component.  
Addition of hover behavior in Contextual Menu.  
Cosmetics addition to the Contextual Menu.  
Addition of submenu in Contextual Menu.  

## 2015/04/14

Fix hover issue on counters.  
Resize the counters on the map (fits in a box now).  

## 2015/04/18

Integration of a new version of the map (provider and input files).  
Integration of the rotw map.  
Addition of the terrain in the geo.json file.  
Addition of a contextual menu on a stack (in main map and in info panel).  
Addition of the neighbourood in the province contextual menu for debugging purpose.  

## 2015/04/21

Flyway scripts for datas.  
Integration of PApplet in JavaFX.  
Refactor of Drag&Drop and Hover so that it works better in JavaFX.  

## 2015/04/22

Bug fix on jaxb xml parsing in the web service process.  
Spring integration of the client side.  

## 2015/04/23

Provinces are now mapped in the back tier.  
Jaxb instructions so that it can handle the abstract province.  
The loadGame web service is now plugged on the client.  
Having fun with lambda expressions.  

## 2015/04/24

Internationalization.  

## 2015/04/27

Implementation of diffs for modification services.  
Addition of the moveStack and the updageGame methods to the game service.  
Addition of the createCounter method to the game admin service.  

## TODO List
 
Implementation of a chat system.  
Implementation of diffs to be spread to connected clients.  
Implementation of economical sheets (in progress).  
Implementation of economical events.  
Implementation of battles.  
Implementation of sieges.  
Implementation of political events.  
Implementation of peaces.  
Dehover/select/... object when a new one is hovered/selected/...  