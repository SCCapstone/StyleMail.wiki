## Windows
`cd` Changes the current directory  
`dir` Shows all files in the directory  
`ipconfig` Shows you IP addresses and other important network info  
`cls` Clears the terminal  
`help <command>` Shows you documentation for the command you want to know more about  
  
## Mac

## Git
To initially set up the project on your computer:  
1.) Make a new folder on your computer where you want the project files to be located  
2.) `cd` into the new folder(directory) you created using the terminal  
3.) `git init` to create the local repo  
4.) `git remote add origin https://github.com/SCCapstone/StyleMail` to connect to the remote repo !CHANGE THE LINK TO THE LINK FOR THE NEW REPO YOU CREATED!  
5.) Check to make sure it worked with `git remote -v` and then `git status`  
6.) `git pull origin master` to download the most recent project files (they will appear in the folder after you run this)  
  
To push changes to the project files in the repo:  
1.) `cd` into the folder(directory) of your project in the terminal  
2.) `git add .` to add all of the changes  
3.) `git commit -m "Message explaining what you changed"` to commit the changes to the local repo  
4.) `git push origin master` to push your commit to the remote repo  
  
To pull the most recent version of project files from the repo:  
1.) `cd` into the directory of your project  
2.) `git pull origin master` to download the most recent project files (they will appear in the folder after you run this)  