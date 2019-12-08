With labview, the best troubleshooting advice I can offer is restarting things. To fully kill it, run 

>ps -A | grep iv 
Then find the process ids (PID) and run kill pID. Ie: 

> kill 0712
You can also run 
> htop

NOTE: I usually see four processes, only one of which (the last one) I can actually kill. 



With the code, I’ve found the most common error comes from incorrect path names. This should have been fixed lately, but just double check where the code thinks the file is. That, and path variables, which will need to be fixed on a person by person basis


### Error:
“No route to host”
Scp :/homedt100//setup/sh: Text file busy 

#### Solution:
→ check the permissions. Go to the directory and check that you see:
  
instead of:
  
→ if you see the plasma plasma instead of a root root, you need to remake the folder as a super user. (Run the >>su command)


### ERROR:
Labview reads:
Read from socket failed connection reset by peer
Lost connection 
Connection closed by 192.168.5.203
Connection closed by 192.168.5.202
#### SOLUTION:
 → N/A. I see these a lot, I don’t think anything needs to be done in particular to fix it



### ERROR:
I can’t kill all the processes I see with ps -A | grep iv
#### SOLUTION:
 → N/A. I usually can kill one of the four processes, and the other three stay running




### ERROR:
IDS and magnetics are down
#### SOLUTION:
 → Try a restart of labview, then also look into folder permissions, network errors or just completely re-starting ion



### ERROR:
Magnetics  (mag1, mag2, mag3) are down
#### SOLUTION:
 → Try a restart. It is probably a hardware issue, if IDS is fine. Also check that trans- impedence amplifiers have both 1 and 2 on. 


### ERROR:
Just one of the magnetics (ie mag3) is down
#### SOLUTION:
 → Try a restart. Check that there are no loose connections between the router and the magnetics. 


### ERROR: 
IDS is down
#### SOLUTION:
 → This is one of the more common errors. Often it will come back with the next shot. If it stays down for several shots, I would reccomend a restart. It is probably a hardware issue, if magnetics are fine. Also check that trans- impedence amplifiers have both 1 and 2 on. 

## If you have a code question feel free to post an issue on GitHub or send me an email. Good Luck!

--KG 12/7/19
