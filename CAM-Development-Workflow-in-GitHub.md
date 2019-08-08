This page contains the standard workflow for development and/or bug fixes for the NCAR Community Atmosphere Model (CAM) using Github.

## This page is a work in progress, and will likely be edited frequently over the next several weeks/months. 
 Please use any recommendations here with caution until the workflow is finalized and becomes "official".

# Adding an issue to the CAM git repository:

1.  Before doing anything in github, please search the CESM forums:

    [DiscussCESM](https://bb.cgd.ucar.edu/)

    To make sure your issue hasn’t already been discussed and added, and/or that it doesn’t already have a workable solution.

2.  If not, then go to [CAM’s GitHub issues page](https://github.com/gold2718/CAM/issues) and search the issue list to make sure your issue doesn’t already exist.  This can be done by going to the main CAM GitHub page, and then selecting the issues tab:

    [[workflow_images/CAM_issues_tab_circle.png]]

    From there you can either scroll or use the search bar to look through the already existing issues, with numerous different filtering options available. For instance, by not using the `is:open` filter, you can find out if this issue has been discussed and closed.

3.  If your issue doesn’t already exist, then create a new one by clicking on the button:

    [[workflow_images/new_issue_button.png]]

    To the right of the search bar.  From there, add a title, a description of the bug or feature the issue is for, and a label for the issue.  Also add a Project or Milestone if relevant.  Once finished, submit the new issue to the CAM issue list (NOTE:  Not sure how issue assignments should be managed?  Also not sure what labels we should create/use).

# How to make/store revisions to your personal CAMdev repository (GitHub fork)
You will work on your fork in a clone. For help setting up a new clone see [Working with clones](https://github.com/gold2718/CAM/wiki/git-and-GitHub#working-with-clones).
1.  Create and checkout a branch for your work. Normally, your branch should start from master:
```
    git branch <new_branch_name> master
    git checkout <new_branch_name>
```
   where `<new_branch_name>` should describe the change you are going to make.

2.  Make modifications or changes to the branch as you see fit and run some relevant tests.

3.  Commit new changes to local git clone, e.g.:
```
    git add <new_file(s)>
    git commit -am "<description of changes>"
```
   where `<description of changes>` should describe all the changes in this commit. To enter a longer commit message, omit the `m` and the `"<description of changes>"` and an editor window should open that allows you to enter a detailed message. Note that the first command is only needed if you added new files to your clone (but always take a moment to think about it as forgotten files are a common source of problems that occur during testing).

4. Push changes back to personal CAM Fork:
```
    git push <origin> <new_branch_name>
```
   where `<origin>` is the name of the source repository (the default name is 'origin', you might have chosen a different name when you created the clone).

# How to add modifications to NCAR CAM repo

1. Go to your CAM fork's GitHub page, and select the "Pull requests" tab:

    [[workflow_images/CAM_PR_tab_circle.png]]

2. Create a new pull request using the "new pull request" button:

    [[workflow_images/new_PR_button.png]]

3. Set the "base repository" to "NCAR/CAM", and the "base" to your branch of interest (likely "master"):

    [[workflow_images/PR_option_base_square.png]]

4. Set the "head repository" to your CAM fork repo, and the "compare" to your newly created branch:

    [[workflow_images/PR_option_head_square.png]] 

5. If the phrase "Able to merge" is present, then select "create pull request":

    [[workflow_images/create_PR_button.png]]

6. Add a title for your request, along with a description of what your pull request is doing. Fill out all fields in the template while removing any template comments. Be sure to list the issue(s) which are addressed by this pull request, taking care to use the [correct syntax](https://github.blog/2013-05-14-closing-issues-via-pull-requests/).

7. Add a label (ideally one that matches the associated issue), along with the project and milestone, if applicable.  Once finished, create the pull request.

8. CAM software engineers will perform code review, add comments, and request any necessary changes.

9. Make requested changes to personal branch (Following the above instructions for modifying your fork).

10. Finally, the PR will be merged with upstream branch (e.g. "master").  Testing will be done, and if all is okay, the changes will be merged into the release branch.

        NOTE:  I am not sure when things like regression testing should be done in the workflow, or if we 
        should have the developers or SEs (or both) do it, so for now I went ahead and added it as the last step here.

# How to remove old or unused branches

Once your modifications have been merged into the official CAM repo, you may have no more use for the local fork branch created to develop those modifications.  In that case, you can remove the branch both from your local cloned repo and your GitHub CAM fork:

1.   First, make sure your local repo isn't checking out the old branch, by simply checking out a different branch:
```
    git checkout <some_other_branch> 
```
2.   Then, remove branch from local repo:
```
    git branch -d <branch_name>
```
3.   Finally, remove branch from personal fork repo:
```
    git push --delete <origin> <branch_name>
````
   You can also remove the branch via GitHub's [user interface](https://help.github.com/en/articles/creating-and-deleting-branches-within-your-repository#deleting-a-branch). 