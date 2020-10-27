## Windows
`cd` Changes the current directory  
`dir` Shows all files in the directory  
`ipconfig` Shows you IP addresses and other important network info  
`cls` Clears the terminal  
`help <command>` Shows you documentation for the command you want to know more about  
  
## Mac

## npm
**To start your React app in your browser:**  
1.) `cd` into the folder where you can see the "src" folder  
2.) `npm start` will run your React app in a new browser window at http://localhost:3000/  

## Git
**To initially set up the project on your computer:**  
1.) `cd` into the folder(directory) where your project files are/will be  
2.) `git init` to create the local repo  
3.) `git remote add origin https://github.com/SCCapstone/StyleMail` to connect to the remote repo !CHANGE THE LINK TO THE LINK FOR THE NEW REPO YOU CREATED!  
4.) Check to make sure it worked with `git remote -v` and then `git status`  
5.) `git pull origin master` to download the most recent project files if there are any (they will appear in the folder after you run this)  
  
**To push changes to the project files in the repo:**  
1.) `cd` into the folder(directory) of your project in the terminal  
2.) `git add .` to add all of the changes to all of the project files  
3.) `git commit -m "Message explaining what you changed"` to commit the changes to the local repo  
4.) `git push origin master` to push your commit to the remote repo  

**To force push changes to project files in the repo:**  
`git push -f origin master` WARNING: WILL OVERRIDE ANY CHANGES IN THE REMOTE REPO YOU HAVE NOT PULLED TO YOUR LOCAL REPO  
  
**To pull the most recent version of project files from the repo:**  
1.) `cd` into the directory of your project  
2.) `git pull origin master` to download the most recent project files (they will appear in the folder after you run this)  

**To undo (revert) the last commit:**  
1.) `cd` into the directory of your project  
2.) `git revert <HASH>` will perform a commit with the exact opposite operations as the commit associated with the HASH which will undo  

**To view the log associated with the repo:**  
1.) `cd` into the directory of your project  
2.) `git log` will show you the log of commits made to the repo. Press ENTER to scroll through the list  