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
