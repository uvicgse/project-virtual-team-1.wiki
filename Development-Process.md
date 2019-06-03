This page is to outline the development processes to be used on this project.

***

## Starting work on an issue
1. Assign the issue to yourself on Github and move it to in progress on the kanban board.
2. Create a new branch to work on with `git checkout -b "Issue-#-Short-Description"`and then push it with `git push --set-upstream origin branchname` this can also be done through the Github UI
3. If you're fixing a bug make a screen cap to show what's broken for the demo
4. Make your changes

## Viewing Remote Branches
1. You must have cloned the main fork (https://github.com/uvicgse/project-virtual-team-1). You can verify by running:
```
project-virtual-team-1 $ git remote -v
origin	https://github.com/uvicgse/project-virtual-team-1 (fetch)
origin	https://github.com/uvicgse/project-virtual-team-1 (push)
```
2. Once confirmed run:
```
project-virtual-team-1 $ git branch
* master
```
Note you only have the master branch.
3. Next see what remote branches you have:
```
project-virtual-team-1 $ git branch -r
  origin/HEAD -> origin/master
  origin/bug-30
  origin/bug-issue10
  origin/feature-51
  origin/issue-#29-Issue-with-selecting-folder-when-cloning
  origin/issue-#47-unable-to-see-edited-files
  origin/master
  origin/test
```
If you do not see the remote branch (but you can see it on github), then you may need to update your list of branches:
```
git remote update origin --prune
```
Now your local repository should see all the branches in the remote repository.
4. Now in order to have a local copy of one of the remote branches you should do:
```
git checkout --track origin/issue-#47-unable-to-see-edited-files
```
5. Verify the local branch exists:
```
project-virtual-team-1 $ git branch
* issue-#47-unable-to-see-edited-files
  master
```

## Finishing work on an issue
1. Make sure all your changes are pushed to the remote branch
2. Get someone else on a different platform (Windows -> Mac , Mac -> Windows) to test it
3. Create a pull request through the Github UI
   1. Click Pull Requests
   2. Click New Pull Request
   3. Select your branch as compare to
   4. Click Create Pull Request
   5. Describe your changes
   6. Set the assignee, label and milestone appropriately
   7. Click create pull request
4. Get 3 people to review (1 not in your group)
5. Merge your changes with the merge commit option
6. Move the issue to done on the kanban board
7. Close the issue and delete your branch
8. You're done!


