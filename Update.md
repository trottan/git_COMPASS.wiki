# May 9th, 2025
* Bakur and I have prefect matching on our data
  * both same charged hadrons and opposite charge hadron events
* Created plots for the average and difference for each SDME
  * it is in my weekly presentation https://github.com/trottan/git_COMPASS/blob/main/presentation/rho_ExtractionofSDMEs.pdf


# May 2nd, 2025
* Created extraction of SDME for Mu+ (negative pol) and Mu- (positive pol) 
* Bakur started an event cross-check
  * He is out of the office for the week, so I am awaiting to hear back about his cuts.
* updating plots for kinematics as I am using the uDSTS instead of mDST (There shouldn't be any major difference)

# April 25th, 2025
* I created new bins for xB and 2D bins of xB and Q2.
  *  I made a new presentation with more info on the motivation
* Created and refind script to extract SDMEs without background
  * Still a work in progress


# April 11th, 2025
* Completed the 1D binning interpolate function to remove the background from the rho events
  * see my presentation (slide 33-50) for all the plots for subtraction the background, using this function and reweighting W for hepgen and comparison between the two

* I found a bug with the SDME code: The weights for the MC part were not being applied to all events. 
  * My fit is still over fitting when I have a very high number of events
  * fit is good on the magnitude of 1e3 events
  * Need to apply the newly made reweight too


# April 4th, 2025
* Started the 1D binning of Q2 for COMPASS data
  * Compared it to HEPGEN
* Start background subtraction process
  * Made script for interpolate the background fraction using the 1D binning scheme
  * Bugged
* Found bug in SDME extraction code
  * Values are much closer to those of 2012


# March 28th, 2025
* Updated my presentation with full stats of 2016 data
* Worked on getting the background subtraction produre setup
  * Showed this during the weekly meeting
  * Started creating 3D binning. Sample here: https://github.com/trottan/git_COMPASS/blob/main/pics/Q2vsXb_CompassBins.pdf
* Need more simulations for P04-P08
  * This is required for 3D as one run period doesn't have enough stats
* Angles for Angular Distrubutions with full stats:
  * https://github.com/trottan/git_COMPASS/blob/main/pics/Compass_angles.pdf
* Reseaon for pt2 cuts:
  * to remove events with poorly determined azimuthal angle (lower limit) and to suppress SIDIS background (upper limit)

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
