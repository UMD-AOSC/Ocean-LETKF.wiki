These commands need to be tested:  

https://help.github.com/articles/syncing-a-fork/  
git checkout master  
git merge upstream/master  
git push origin master  

https://help.github.com/articles/dealing-with-non-fast-forward-errors/  
git pull origin YOUR_BRANCH_NAME 

https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/  
git checkout master  
git pull https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git BRANCH_NAME  
git push origin master  
