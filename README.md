# Lamda-function-main
Git Lab  Scenarios


Prerequisites
Git installed on your computer
A code editor of your choice


Task 1: Initialize a Git repository


Open your terminal and navigate to the directory where you want to create your Git repository.


$mkdir git-demo
$cd git-demo 


Run the following command to initialize a new Git repository:


$ git init

$ run this commands to configure your local repo owner
$ git config  --global  user.name  "replacewithyourgithubusername"
$git config --global user.email  "replacewithyourgithubemail" 



Task 2: Create a file and commit changes


Create a new file in your repository directory using your code editor.

$ touch file1 file2 file 3

$ mkdir gitfolder


Add some text to the file.

$echo “this is a git lab session practice” >> file1

$echo “this is a git lab session practice2” >> file2

$echo “this is a git lab session practice3” >> file3

$echo “this is a git lab session practice4” >> gitfolder/file4


In your terminal, run the following command to stage your changes:

Add all the added files and folders 

git add <filename>


Or the command below to add all files 


git add .


Run the following command to commit your changes:


git commit -m "Initial commit"


Task 3: Create a new branch


In your terminal, run the following command to create a new branch:


$ git branch <branch-name>
$ git branch dev
$ git branch staging 


Notice that each branch you have created is a replica of the main branch 

Switch to the new branch using the following command:


$ git checkout dev


Replace branch name with name of your branch 


Task 4: Make changes in the new branch


Open the same file you created earlier in  your directory or   code editor.

Make some changes to the text in the file.

In your terminal, stage your changes using the following command:


$ git add .


Commit your changes using the following command:


$ git commit -m "Changes in new branch"


Task 5: Merge the new branch with the main branch


Switch back to the main branch using the following command:


$ git checkout main


Merge the new branch with the main branch using the following command:


git merge dev


Once the merge is successful, stage and commit the changes using the following commands:


git add file1
git commit -m "Edited Merged new branch with main"



To view history of changes


$ Git log 



Task 6: Push changes to your remote repository 


Go to your github repository on github.com

Create a repository an exact replica of your local repository "gitfolder"


Select the public repository option

Uncheck the readme checkbox

Create repository 


Follow the instruction to add 

push an existing repository from the command line

The github path listed below should be replaced with your own github path 

git remote add origin https://github.com/learndevops-083/gitfolder.git
git branch -M main
git push -u origin main
