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

Generation of the neighbours for each province.  
Integration of an overview static map.  
Displaying an information panel with the neighbours informations.  

## 2015/03/25

Suppression of multiple clone borders.  
Displaying of a counter and moving it trough the Information panel.  
Implementation of hovering counters on the map to display them properly when they are stacked. 

## 2015/03/26

Management of stacks instead of counters on a province.  
Display of multiple stacks on a single province.  
Drag&Drop of a stack on a neighbouring province.  

## 2015/03/27

Only VOs.  

## TODO List

Parsing of the ROTW Map.  
Manipulation of counters on the map (in progress).  
Implementation of a server-side.  
Implementation of a chat system.  
Implementation of diffs to be spread to connected clients.  
Implementation of economical sheets.  
Implementation of economical events.  
Implementation of battles.  
Implementation of sieges.  
Implementation of political events.  
Implementation of peaces.  