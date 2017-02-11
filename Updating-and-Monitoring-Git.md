ALL of these commands need to be accessed through the Git BASH command line, as explained in 'Integrating Git and Eclipse'.

To update github after making changes, type: git add * (Enter)
 
git commit -m "add comment here" (Enter) 

git push origin (branch name)

To create your own branch, type: git checkout -b [name_of_your_new_branch]

To switch branches, type: git checkout [name_of_branch]

To update your Eclipse version from Git (This will override any changes you've made to your code since then), type: git pull origin [name_of_branch]

To update the Git repository, type: git push origin [name_of_branch]

To check the status of your git repository, type git status