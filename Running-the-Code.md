### FIRST UP: make an ‘Analyzed’ folder where all the data is. You will get weird errors if you don’t!

Running ids data:
  -	First update the shot range and data of Density_envelope.py to have a look at all the envelope shots, then run Density_envelope.py 
  -	Pick which envelope shot looks the best from the plots
  -	Update density_Calshot.py with an envelope shot for that day 
  -	Edit nBT.py  to make sure the scope is set correctly, and also the date (check the logbook!) and shot range. Also edit:
  -	If you have bad shots, (ie ids was missing) add them to the bad_shots array
                   In the main of the function:
  -	> run_nBT() will produce all the graphs of the temperature, density and magnetic field strength.
  -	> Run_stats() 
 will get the average density and temperature
  -	Run 
> nBT.py

Running Magnetics data:
  -	The magnetics data is read in and calibrated by basic_hiresmag.py (often imported as hdr). 
  -	I wrote Vector_plotter to plot a bunch of different views of the data, and also generate_bfield_animations.py to generate animations of the vectors. 
  - >	anim_bfield_merging_nBT.py
-	Or to run all 
  - >	run_all_banim.py

