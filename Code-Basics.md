Here, we will post the basics of how to run and work with the code.

***
## System Requirements

* Python 2.7
* Numpy package installed
* Python packages as needed to read in the data

***
## File List

1. main.py
    * The primary program.  The tracker algorithm is in this file.  Any changes that deal with the algorithm itself will be focused on this piece of code.

2. globalVariables.py
    * A piece of Python code that sets up and stores the variables needed globally by the code.  This includes the model parameters (in the dictionary modelParams), the tracker's parameters (in the dictionary TrackerParams), and the stored model data for a specific time (in the dictionary modelData).
    * This piece of code should be edited by the user to include information pertaining to their model run or pertaining to their run of SPOUT.

3.  updraftClasses.py
    * This Python definition file includes the setup for the classes involved in storing all the data for SPOUT.  Each 4D updraft is a list of 3D updrafts, which are lists of 2D updrafts, which store the calculated data the user is interested in collecting.
    * This piece of code should not be edited by most users, unless there is something very specific that needs to be added.

4.  found2Dupdraft.py
    * This function takes a 2D updraft point and extracts data from the model to be stored with that point.
    * This piece of code MUST BE EDITED by the user to ensure that the code collects the datasets that they wish SPOUT to collect for them.  This is the only place where data for the updraft is collected (at this time; expansion of SPOUT to collect data after IDing a 3D updraft is on the list of things to complete).  

5.  modelReadIn.py
    * This function will need to be modified by the user to read the data from each file into the modelData dictionary entries.
    * At this time, we provide a simple ASCII reader based on my specific RAMS dataset.  One of the things I would like to see is new functions that will read in standard WRF datasets and other standard mesoscale model datasets.

6.  trackerPlots.py
    * This is a basic post-processing data plotter after SPOUT has been run.  It shows some of the basic interactions needed to pull out the data from the classes.

*** 

More coming shortly.

