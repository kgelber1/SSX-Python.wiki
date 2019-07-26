There are a few ways to analyze the data. The best is:

### B = pmd.getMagData(shot)
##### where pmd is process_mag_data.py, and B is indexed: B[dir, probe, time]. 
#### For example: the X channel for probe 1 for all time is:
#### X = B[0,1,:]

 There is code in nBT.py (the 3 is for python3) to analyze the data coming off of ONE of the 16 probe locations in the 4x4 array. There is also Vector_plotter, which was designed to create visuals of the magnetic field. Vector plotter contains a lot of different things, including some basics capacity to create 3-d animations using matplot lib, plots of every channel (calibrated or not). These use a lookup calibration.

To generate animations of the magentic field, you can use
 - anim_bfield_merging.py (which plots the animation)

 - anim_bfield_merging_nBT.py (which plots the animation, and also adds a density and temperature trace as subplots)




You may also notice that there are two ways that the data itself goes from the raw B-dot data to the integrated, calibrated data:
 - One way was to use a linear detrend, and  integrate over a smaller timescale (chopping off the early signal
 - the other is to subtract a moving Gaussian with a small window of 15 (out of 8192). 

I plotted the two methods and them seem very very similar. I also plotted some different window sizes, and the results were fairly consistent with a window size of 15 vs 500. The figure is in the slack channel for the Tri-co Plasma Group titled "looks-ok.png"