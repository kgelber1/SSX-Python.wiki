1.	For a full run, the first few shots are ‘envelope’ shots for the HENE calibration. For the envelope shots, the timescale is set long enough to compute a full circle - say 20 ms (You should note which ones these are in the logbook). After these shots, switch to a smaller time scale, that matches the other two oscilloscopes (20 us by changing the time per division). For both envelope shots and data, trigger needs to be set to external and it must display single
2.	Good to go!
3.	To Check Labview is running with 
  >ps -A | grep iv 

(pipe all running tasks to grep and find iv, the labview program)
