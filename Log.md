# David's log...
***

## Week 1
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
## Week 2
***
### 1/31/2017
#### Issue #3 bugfix
Worked out a solution to issue #3, which adds the number of bounding boxes associated with each species to the species page.  
The main issue here was to crafting the sql query which got the species data and the number of bounding boxes associate with each species.  Used the count() function, in addition to a left join.  Count to display the number of bounding boxes, also saw column renaming in action.  Left join and group by ensured all species were displayed.  
On the Java side, I had to implement a ResultSetHandler since the data returned did not line up with the variable names in Species.  Also implemented a small class extending Species to store the bounding box data.  
The html and Main.java modifications were fairly straight forward.

***
### 2/2/2017
#### Issue #6 bugfix, Discovered Issue #8, Git Problem
Fixed issue #6, fairly simple, just added a button to the editPanorama.html file and a method to handle the button being pushed.
However, during testing I ran into issue #8, if you scroll far enough to the left, bounding boxes cannot be added.  Once you release the mouse button to add the bounding box, the outline disappears, and the bounding box will not be added.
Unrelated side note, I now have an issue with git...
In Intellij, I cannot commit, in a command line I can commit, but with the following warning

>  Committer: David Flores <David Flores>
> Your name and email address were configured automatically based
> on your username and hostname. Please check that they are accurate.
> You can suppress this message by setting them explicitly. Run the
> following command and follow the instructions in your editor to edit
> your configuration file:

>     git config --global --edit

> After doing this, you may fix the identity used for this commit with:

>     git commit --amend --reset-author

Running the command above gives me
> $ git config --global --edit
> fatal: Could not switch to 'C:/Users/David/Desktop/FTC Projects/Velocity-Vortex-Season-Code/%HOMEDRIVE%%HOMEPATH%/': No such file or directory
I am unsure what is wrong, but I will investigate later.

***
### 2/4/2017
#### Issue #6 second bugfix, Git issue disappeared, Issue #5 initial work
The issue with Git has disappeared... I am unsure what happened, could be something was broken and fixed after the computer restarted...
Issue #6 has been refixed, the pop up no longer appears. 
Rereading editPanoramas.html to get a feeling for what needs to happen for #5, resizing bounding boxes.  
Starting work on #5 by creating a method to update the bounding box.  

***
### 2/5/2017
#### Code Review
Did a short review of the editPanorama page to clean up the script a bit...
Talked about the path forward for issue #5 for a little bit.

***
## Week 3
***
### 2/6/2017
#### Issue #7
Changing gears from #6 to #7, adding a page with a map of all the panoramas, while editPanorama is being cleaned up.  
Created a new git branch for #7, GoogleMap.  In the branch, added a page for the map, and added a link to the page from the index.  
Currently, I am going over the google api at https://developers.google.com/maps/documentation/javascript/adding-a-google-map, and will need to get a api key to work on the project.  
After I obtained the api key, I copied and pasted the google example into the panorama page.  Then, used ajax to get the panoramas, and iterated over them to add them to the map.  

***
### 2/7/2017
#### Issue #7
Now that the points are added to the map, it is time to move on to more advanced map stuff, like marker clustering, see https://developers.google.com/maps/documentation/javascript/marker-clustering.  
Clustering is done, what else do we do now... Time to read through the Google Map api.
...
Info Windows! Need to create info windows for the markers: https://developers.google.com/maps/documentation/javascript/infowindows.
The markers have a click event, and by attaching a listener to that event, I can open a info window when the marker is clicked.  
I probably want to put in the same content as a row of the table in panoramas.html into the info window.

***
### 2/8/2017
#### Issue #7 continued...
Using almost exactly the same code to fill in the panorama info windows with data.  With a little massaging, the info window now displays a table with the data for the panorama.  
In order to change the icon color, I had to go digging.  There is no way to change the color of the default given marker image, but google provides images which are basically the default marker in different colors (http://stackoverflow.com/questions/11064081/javascript-change-google-map-marker-color).
So the map itself is pretty much finished, but the surrounding pages need to be changed.  There is already a link in the index to go to the map, but when one goes to edit a panorama through the map, they should be returned to the map when they are finished, probably with the map roughly in the same position, or centered on the panorama modified.  

Later...
Running the code on a different machine sometimes fails, with errors on the marker clusterer code, thought source of problem is that the code loads the google api, before the markerclusterer finishes loading, so the code throws an exception.  Moved the script to where the google example has it, and it works so far...

***
### 2/9/2017
#### Blog posts, #7 
Today I focused on blog posts, at http://invasiveplantspeciesblog.blogspot.com/.  Made the blog and then made the blog posts for weeks 1 and 2.  They may need revision, but they are done.  
Also added to the map branch, it now has a status text area at the bottom of the map, and the ability to right click on the map to add a new panorama, much in same fashion as in the panoramas page.  The code to create the panorama is copied and pasted from the panoramas page, modified to fit in the panoramaMap page.  
The google api allowed me to figure out the what event to use, and then I did some digging using the console to figure out how to extract the coordinates of the right click location.  

***
## Week 4
***
### 2/14/2017
#### video lecture
Not much today...
Mainly watch the first lecture from the series.  An overview of what the course is, and a history of computer vision.
Also determined that the map sorting code does not work and reverted back to the previous version of the code.

***
### 2/15-16/2017
#### Blogging
Wrote the blog post on the 15th, then using git checkout, went back and took pictures of the map at various stages of development. 

*** 
## Week 5
### Forgot to log...

***
## Week 6
### 2/28/2017
#### Blogging
Wrote the blog post for weeks 4 and 5.  Week 4 was short, week 5 didn't have a log.  However for week 5 I was able to add some pictures.  

***
### 2/28-3/1/2017
#### Numpy tutorial
Reading through the CS site's numpy tutorial.  

***
### 3/1/2017
#### Issues #11, #13
Implemented the change in #11, adding the ability to change all bounding boxes for a panorama at once.  Basically, added a div element for the button to execute the change and dropdown box for which species to change to in editPanorama.html.  This revealed issue #13, manifested as some bounding boxes not changing their specie when the button to change species was pressed.
The main cause of #13 was that the assignment of a bounding box id was based on the current number of bounding boxes, which works fine as long as no bounding boxes are deleted.  Once a bounding box is deleted, the id is decremented, allowing two bounding boxes to have the same id.  To fix this, a counter variable was used for the next id, and was incremented each time a bounding box was added.  

***
## Week 7
***
### 3/8/2017
#### Revisiting Issue #11
The issue has been expanded to keep track of the last panorama's species and make the next panorama the same species.
I will need a variable to keep track of the last species, probably updating it every time a species is changed.  
#### Course homework: knn classifier
Worked on the homework for the video lecture series I am watching.  The homework was for a k nearest neighbor algorithm.  Of course the homework is in python, so for this project I have 'learned' javascript, sql, and python.  It specifically used the Numpy library, so I also had to learn how to work with numpy.  The homework covered creating a knn class, and had me create multiple versions of a method to calculate distances, each becoming more efficient, by using less loops.  That was the hard part, as I then had to work with broadcasting, another fun part of numpy.  Also created a method which assigns a label to each point in a test data set, using the distance methods from before.  
I did not get to the cross validation section, will cover that tomorrow.  
For some reason, running the one loop version for calculating distances is twice as long as the two loop version.  Will also debug that tomorrow.  

***
### 3/8/2017
#### Course homework: knn classifier, continued
Working on figuring out why the two loop version is taking so long.  Found another solution, and I am comparing the results, changing things to make the solutions match, to see if that shortens the run time.  So far, the results are similar to what they were before... not sure why, the solutions are the same now.  
In any case, the no loop version is under a second, so I will use that where distances are needed.  Moving on to cross validation!
Worked my way through cross validation, and in the end, discovered a bug in my previous code, having to do with the shape of an array.  

***
## Week 8
***
### 3/13/2017
#### Course homework: SVM classifier
Worked on implementing an svm classifier.  Specifically the gradient using loops.  Once I got that working, I moved on to making the implementation of the loss function vectorized.  To help me with my thinking, I opened my knn file where I go from naïve to single loop to full vectorized, and started out by removing the inner most loop.  From there removed the second loop to make it fully vectorized.  To make this work, I had to use the arange method of numpy to access the data I needed from an array.  

***
### 3/14/2017 
#### π day! (and course homework: svm classifier, continued)
Now that the loss function is vectorized, I can do the same thing for the gradient... 
Same process, removing the loops one at a time.  This one was a little harder, but still made it through.

***
### 3/15/2017
#### Course Homework: SVM Classifier, continued
Last step, stochastic gradient descent.  Started with implementing the method which performs the descent, using the passed in arguments. Very straight forward, I needed to write the code that created a batch for the gradient on that run, and that implemented the weight update.  Then, worked through the process of choosing hyper parameters (regularization strength, learning rate).  I can see why the process takes so long to train neural networks, this takes minutes to train.  

***
## Week 9
***
### 3/21/2017
#### git cpr
Git decided to roll over and die.  To be precise, the repository history disappeared.  git status showed 'initial commit', git log did not work, said something about things not initialized, git push also did not work said the remote had been deleted.  Like the contents of the .git folder were reset to an initial state.  To resolve this, cloned a new repository, then copied the .git folder over to the existing project.  
#### Backlog: issues #15, #17, and #20
For the zero dimension bounding box, created a minimum bounding box size, which is checked when a new panorama is added.  Probably want to make the tool not change to select or pan mode, but remain in draw bounding box mode.
For the deleting issue, changed the delete code.  Now when it first removes the bounding box control area, using the id stored in the bounding box element, then removes the bounding box element from the list of bounding boxes.  
For the delete button for each panorama, added a button upon bounding box creation, which calls a method that sets the selected bounding box index to itself, by searching through the list of bounding boxes, then calls the delete bounding box method.  

***
### 3/22/2017
#### Blog week 7, 8
Wrote the blog for week 7.  Also started on the log for week 8.

***
### 3/29/2017
#### Softmax homework
Today worked through the Softmax homework.  Mostly straight forward, and short.  I had to do some of the same things as in the SVM homework, but some of things were done in that homework.  I got through the whole homework, but ran into some issues with numerical instability or something.  This may need more debugging tomorrow.  
Vectorizing code was also easier this time around.  

***
### 4/2/2017
### Softmax homework continued.
Completed the softmax homework.  Found that the regularization strength size might have been causing the issues from before.  Also, found that the visualized weights were odd for the first run through of cross validation.  Not sure why, but after tinkering with the batch size, the weight visualization fixed itself.  I was able to get approx. .38 as my highest test set accuracy rate.  

***
## Week 10
***
###4/11-12/2017
#### Starting 2-layer neural net
Began work on the 2-layer neural network homework assignment.  Should be interesting.  Contrary to the previous homework's the biases are a separate vector.  When calculating the scores, I need to remember to use the activation function as well.  