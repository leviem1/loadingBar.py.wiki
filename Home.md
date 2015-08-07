# Welcome to the loadingBar.py wiki!
Copyright © 2015 Levi Muniz. All Rights Reserved.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.  

## loadingBar Functions and How-to
##### `loadingBar.loadingBar(totalSteps)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Create a new loading bar instance by calling `loadingBar.loadBar(totalsteps)`. The totalSteps argument should  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;be a positive integer. Once initialized, a loading bar will be displayed on screen with 0% completion. If totalSteps 

##### `loadingBar.stepComplete(completeSteps=1)`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Complete a single step by calling `loadingBar.stepComplete()`. If you want to complete a larger number of steps,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;put the number of steps in the function. Example: `loadingBar.stepComplete(2)`. This will complete 2 steps. The  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`completeSteps` argument must be a positive integer less than the amount of `totalSteps`. Each time this function is called, it  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;will check to see if the `completedSteps` variable is greater than `totalSteps`. If it does, it will raise the RuntimeError `Cannot`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`exceed 100%` and if `completeSteps` is negative, the RuntimeError `Cannot lose progress` is raised.  

##### `loadingBar.printPrecent(progress)`
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To display a loading bar with a specific percentage progress, call `loadingBar.printPrecent(progress)`. The  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;variable `progress` must be the percentage that is intended to be displayed. It is recommended not to use this  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;function on your own as the module is designed to work without the user calling it, although the module does call  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;on this its self. The only way to stop the loading bar is for progress to equal 100.