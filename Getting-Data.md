You will either need a flash drive or the ability to SSH into ion. If you don’t have ssh set up, it’s fairly straightforward and well worth your time to do! 

On windows computer, WinSCP is the default. Download and run the package then fill out the following:
Hostname, Username, Password. 
  Again since this is public, see the private version for these. 
And make sure the port is set to 22.
Then navigate to root /ssx/data/2019/ 
Then drag and drop the files you want onto your computer, inside a folder where the code is, with the same naming convention that is used to store data on Ion. 
-	Ie if you are running code in a folder called “python_code” then there should be a folder in python_code called data, and inside data is a folder with the year \(\<year\>\<year\>\<year\>\<year\>\), and inside that is a folder with the \<month\>\<month\> \<day\>\<day\>\<year\>\<year\> and inside that folder dump all the data. It’s a bit of a pain, but the code looks there for data, and it’s good organization
