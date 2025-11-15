## GIT crash Course
___

### Non GIT specific terminal commands - Basic terminal commands

#### pwd
##### Print Working Directory
Shows full path to the current directory where we are in

#### ls
##### List
Lists all of the subfolders and files in the current directory

### Flags which fallow along the commands to get more information from them

##### Single - dash is for a shorthand of the flag (more human readable), while double -- dashes are for long option of the flag (quicker and sometimes lets us combine multiple options in one go)

#### ls --all or ls -a
Lists all files and folder, including the hidden ones

#### ls -l
To see the long listing of all files and folders, with etra information on them (like file sizes or when they have been last modified)

#### ls -la
Combining both -l and -a flags in one go

#### ls --help
Lists all available flags for the ls command

#### clear
Clear command clears the terminal, removes previous text and gives us a "clean sheet"

#### cd
##### Change Directory
To change directory inside of the current directory we use command cd fallowed by a directory name we want to change to
cs docs for directory with single word name
or 
cs "folder docs" if the directory name has "space" saparated words

#### cd ..
##### .. (double dot)
Double dot command means got back up in the previous directory

#### mkdir
##### Make Directory
To create a new directory from the command line (terminal)

#### touch
##### Touch
Touch command to make a new file

#### rm
##### Remove 
Remove (delete) command fallowed by file name removes/deletes that file

#### rmdir
##### Remove Directory 
Remove Directory command fallowed by a directory name removes or deletes that directory, but only if that directory is empty!!! If its not empty, this will not work.
___

### GIT releted terms and commands

We can think of a GIT repository as a container around your project, that tracks the complete history of everything  inside of that project and all the changes.

Commits (revisions), we can think of commit like taking a snapshot of your code at that moment in time and saving that snapshot. 
Like saving a version.

#### git init
##### Initializes a new repository 
GIT starts keeping track of everything that happens within the project

By initializing a GIT repository, GIT creates a hidden .git folder where it store all the changes and versions of the code and files in that folder. Don't delete this folder!

#### How GIT Tracks Changes

##### Working directory
##### Staging area
##### Repository (commit history)

#### git status
Shows the status of current files and their status (new, tracked or not, staged or not commited or not, etc...)

#### git add /file name/ (fallowed by file name, ex. git add about.html)
To add a new or changed file to the staging area

#### git add .
Git add all. To add everthing to the staging area.

#### git commit -m "Our first commit"
Takes everything from the staging area and save them to the commit history, fallowed by a message with -m and "Some message"

#### git log
Shows the history of the project
Contains unique git hash number, name of the author of the commit, date and time of the commit and commit message. 

#### git restore --staged /name of file/
To restore the file from the staging area, we can use git restore command, fallowed by --staged flag and /file name/

#### git restore 
GIT restore command, without the --staged flag, restored the file to its last/previous commit we made

#### git revert
Undoes a previous commit by making a new commit on top of your history

#### git reset
Moves your project back to a previous commit

#### git branch
Lists all the branches in the project

#### git branch /name of now branch/
To create a new branch we use git branch command fallowed by a name of the branch

#### git switch /name of branch/
To switch between branches, type git branch, fallowed by the name of the branch we want to switch to

##### Making commit on the branch will only be added to that branches commit history! It wouldn't touch the main, or other, branch.

#### git merge /name of branch we want to merge/
To merge branches we use git merge command, fallowed by the name of branch we want to merge. We must be on the branch on which we want to merge the branch

#### git branch -d /name of branch/
To delete a branch we use git branch -d command, fallowed by the name of branch we want to delete. The branch we want to delete can't have uncommited changes on it.
If the branch has uncommited changes on it and we still want to delete it, we can do it by using the uppercase D for delete flag, git branch -D /name of branch/