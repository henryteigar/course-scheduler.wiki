## Our git workflow.

### Branches
* There will be one master branch that is always in sync with production server (LIVE server)  
* All other branches will be feature branches where the actual development happens.  

### Workflow to create a new feature  
+ For every new feature one must create a new feature branch. For example if one wants to create a new search box, he must follow the workflow:  
+ Be in a master branch  
+ `git pull` in order to have the latest state.  
+ Create a new feature branch: `git checkout -b newFeatureName`  
+ Develop your new feature in the newly created branch  
+ When finished you first have to merge the master branch into your feature branch.  
  * Execute `git pull` to pull the latest version of all the branches. This is very important!  
  * Being in the feature branch, execute `git rebase master`. It a little bit different approach from just  
 merging the master branch into the new branch. Git rebase lets you to merge each master branch commit one by one. This helps to solve the conflicts more easily. If a conflict appears, go to the conflicted file. Resolve the conflict. Then execute `git add _filename_` and then execute `git rebase --continue`. This will continue the merge.  
+ After that execute `git push -f` to push the rebased feature branch to github.  
+ Last step is to create a pull request from github. In this project we will complete the pull requests ourselves.  