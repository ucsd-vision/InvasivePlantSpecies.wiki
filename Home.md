Welcome to the InvasivePlantSpecies 

# Web annotation tool
A tool for annotating google street view images: http://aflores.ucsd.edu:4567/index.html

The panoramas page contains a list of panoramas available to annotate: http://aflores.ucsd.edu:4567/index.html .  This list was pre-populated with data from an spreadsheet provided by DEC ( https://docs.google.com/spreadsheets/d/1Vj8Xowp0OvA_FjaOczjHiXCoHCfs-fmgCtGDv8AEZKw/edit#gid=0 ).  To add another panorama, enter a lat/lon , if there is a panorama associated with this lat/lon, it will be added and be available for annotation.

## Annotating a panorama
From the panoramas page, pick one of the panoramas to annotate by clicking the edit link.  Once on the edit panorama page, for example http://aflores.ucsd.edu:4567/editPanorama.html?panoramaId=Eqr2O1wtd_DyVk8Lc6T8pA , you will see the panorama at the top, and some buttons just below it. The first time you edit a panorama it may take a few seconds to retrieve the panorama image and cache it locally.  On this page you can draw bounding boxes around the invasive plant species and provide a label for the bounding box annotation.

There are a few modes, you can select them by clicking the appropriate button: 
* Select mode (default): click on existing bounding box to select it.  Once selected, the bounding box can be deleted via the delete button.
* Pan mode: allows you to pan around within the 360 degree panorama. 
* Add bounding box mode: once you've panned around and found the invasive plant species, you can draw a bounding box around it.  In this mode the mouse pointer within the panorama will have cross hairs to help drawing a tight bounding box.  Prefer bounding boxes that are tighter and little to no background.  The bounding box sub image will appear below along with a dropdown to identify the species.  You can add multiple bounding boxes.

Once you've annotated the panorama, click the save button to save your changes.

## Adding/editing species
You can also edit the name for a particular species, or add another species, see http://aflores.ucsd.edu:4567/species.html

