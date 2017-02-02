# David's log...

***
### 1/29/2017
#### Issue #4 revision
Reworking the original fix for this issue in JavaScript to use SQL to do the filtering instead.
Talked briefly about the reasoning for the Model interface, and then started working.
Added a method to the Model for getting panoramas by species id in the associated bounding boxes.
Ran into issues with running multiple instances of the project, need to remember to *stop* the current instance *before* starting a new instance.
Also discussed adding random data to the end of the ajax data request to ensure the response was not returned from a cache.  
The code wasn't working, then I closed all the IDEs and restarted one, and then it worked ... probably related to the multiple instances and/or cache responses. 

***
### 1/31/2017
#### Issue #3 bugfix
Worked out a solution to issue #3, which adds the number of bounding boxes associated with each species to the species page.  
The main issue here was to crafting the sql query which got the species data and the number of bounding boxes associate with each species.  Used the count() function, in addition to a left join.  Count to display the number of bounding boxes, also saw column renaming in action.  Left join and group by ensured all species were displayed.  
On the Java side, I had to implement a ResultSetHandler since the data returned did not line up with the variable names in Species.  Also implemented a small class extending Species to store the bounding box data.  
The html and Main.java modifications were fairly straight forward.

***