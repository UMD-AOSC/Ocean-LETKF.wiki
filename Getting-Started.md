Fork the Ocean-LETKF repository to your own github account.  
(Look for the button near the top right of this page: https://github.com/UMD-AOSC/Ocean-LETKF)  

Go to your development machine and make sure the git module is loaded:  
module load git  

Copy to your development machine using (the full address in on the far right halfway down on your new forked repo where it says "Clone this wiki locally"):  
git clone https://github.com/USERNAME/REPOSITORY_NAME  

Create a new branch for editing:  
git checkout -b BRANCH_NAME  

Make sure you're switched to the new branch:  
git branch BRANCH_NAME  

After editing, add the new files to the commit-list:  
git add .  

Commit the new changes to the record:  
git commit -m "message about the changes you made"  

Sync your local changes with the GitHub repository:  
git push origin BRANCH_NAME 
