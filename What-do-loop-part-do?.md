This is an overview of what each part of the loop is constructed to do. This is just a broad overview and is strictly when talking about generational loop.
At the moment the loop is split into HPOL and VPOL scripts, which serve similar purposes just with differences for each antenna trying to be evolved. 

# The Beginning
When you start a new run a few things happen:
1. Directories related to the Run are made
2. A savestate file is saved (for easy restarting of runs!)
3. The setup.sh file you used gets copied and put into the run directory to be used for this run from now on (!!!)

If you want to view the particulars with this, read through the Ara_Loop.sh file in the Loop_Scripts directory. This script will lead you through the parts of every generation.

# Part A
In Part A the actual genes of the entire generation is created and runs individuals through operators each generation. The first time you run this script it will also save a version of the setup.sh file that is more easily readable into the python scripts used for the GA. 

# Part B
Split into two parts:
## Part B1
This part creates the directories for simulation and builds the geometry of the antenna in XFdtd (our simulation software). After setting up the simulation_PEC.xmacro for geometry to be built, this part then submits the actual simulation job for the now created antenna geometries. 
## Part B2
We now wait for the XF simulations of all the antennas to complete at this part, this can take a bit but once done this script sets up the output.xmacro script. This script is used to output the .uan files that are used to store the gain files at various frequencies. 
# Part C
Remember those .uan files I just mentioned (you better)? Yeah, well we actually need them in a different format for AraSim to take in which is what this part does. Reminder, all of these are stores in the Run specific directory I mentioned earlier
# Part D
Again, split into two parts:
## Part D1
This part setups variables that need to be passed to AraSim and submits jobs for the AraSim simulations. 
## Part D2
Now we are waiting and trying to catch errors that may pop up in the AraSim simulations. If we catch one, we resubmit that particular errored out job. Once everything thing is done, we reset the flags and move on.
# Part E
Once done with Part D, we have all the data we need to evaluate the fitness of each antenna which is what this part does. Should have the fitness score and errors put in csv files in the aforementioned run directory.
# Part F
The final step is plotting, this step includes all the plots that we want for the generation. Ideally, this will have all the plots needed so you never have to actually make plots unless we are adjusting them for a paper. (again, ideally this part tends to break the most frequently for a variety of reasons)

# The End (?)
Now we are done running through the main parts of the loop and we either loop back and do another generation or we have hit our quota of generations and are done! 