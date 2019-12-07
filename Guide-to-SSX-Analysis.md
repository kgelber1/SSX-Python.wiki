# Startup:
When we take a shot, the labview program running on Ion (the computer in the screen room) captures all the data from the magnetics, ids and all the other systems and scopes and saves it in a specific way on Ion. There is a specific way to set up all the equipment. Before running: 

1. Align the HENE, then connect to the screen room cords. You can go look at the signal there if you want. 
 2. Setting up Labview and systems:
	From a complete bootup:
-	Turn on Ion (under desk), let it sit for a long while. 
-	You will be prompted for a username, so type:
-	>plasma 
-	Pasword: 
-	>pl@sm@
-	Then open a terminal switch to the root user (admin permissions)
-	>su
-	You will be prompted for the password. (You won’t see the characters pop up on the screen, but it is typing):
-	> password
### Since this is the public wiki, look on the post-it note on the side of the computer for the password, or in the private pdf of the wiki in the LogBook folder
-	Then type:
-	>httpd
-	And to get back to ion:
-	>exit
- Otherwise you will have Ion already up and running. In that case, start up all the hardware. Again, assuming that HENE has already been aligned. 
