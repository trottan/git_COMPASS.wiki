# March 21st, 2025
* Updated my kinematic plots with new nu cut and all stats from periods 4,5,6,7,8,9 (These are the only good run periods for 2016 data)
  * https://github.com/trottan/git_COMPASS/tree/main/pics 
* Created a few scripts for extracting SDMEs with dataframes as Andrey suggested
  * Working out some bugs
*Gave a presentation to the COMPASS group
  * This can be found in the presentation slides

# March 14th 2025
* Update my script so the muon selection is the same as Gursimran
  * Kinematic plots updated
    * No cuts has been updated to have the Q2 > 0.8 GeV2 cut
* My SDME values and errors are close to those found in 2012


# March 7th 2025
* Created a new page for the kinematic plots
  * You can see the different particle dist, and exclusive kinematic variables
  * this was done both before and after kinematic variable cuts
  * this was done for the entire 2016 run period 8
* My SDME errors are becoming slightly better, but are still low


# Feb 28th 2025

* Data kinematics works
  * Need to adjust code so it matches the standard of the uconn group
* Using COMPASS hepgen which is passed through a simulation
  * Again is going to be adjusted to match uconn
* I have been working on the extraction of the SDME via MLM
  * Bases of the script comes that extraced moments for BSA as part of CLAS12
  * I can only run it on about 1000 events, trying to do a full set take a long time
  * My errors are very low, which feels very incorrect (~1e-12 scale)
    * Used Hesse matrix to find errors
    * Testing the MINOS option (seems to be helping; runs faster)
  * This can be seen in my most recent presentation
