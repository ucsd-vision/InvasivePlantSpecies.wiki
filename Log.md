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
