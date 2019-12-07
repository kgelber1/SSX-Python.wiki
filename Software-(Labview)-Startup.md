Once the hardware is all up and running, you need to set up Labview. Go back to Ion:

### 1.	First you need to create a folder for all the data to sit in (as a super-user). There’s a specific naming convention that labview uses to store the data based on the format of the date. 
To make a folder open up a terminal and type:

   > cd ../..

   Switch to a super user
   > su

   > enter password

  Then go to the proper folder, and  make a new one

   > cd ssx/data/2019/ 

   > mkdir  <month month ><day day><year year>
  (Ie  may 1st, 2019 is 050119)

  Give folder permission

   > ls -ltr
 
   You should see your folder there, and it will be the only one not in green 

   > chmod 777 <dirname>
   > ls -ltr 
  Now all the folders should be green 

### 2. Launch labview icon on desktop

  If you are rebooting ion after it crashed midway though taking some shots,  be sure to offset the shot so it doesn’t start overwriting data

  Click “Run Continuously” button, up at the top
  Once dtac errors stops, it’s connected

  If you don’t see dtac errors, that’s the actual problem

  Make sure it reads ‘press the button’ BEFORE you press the button!

  And also as a safety measure yell ‘fire” before firing. 

  As a general rule, you should keep a (public) logbook with information about which shots correspond to which settings

   Also close the screen door before taking any shots, but also if the door is closed you won’t have wifi or cell service so just keep that in mind (your logbook will need to be offline). 

