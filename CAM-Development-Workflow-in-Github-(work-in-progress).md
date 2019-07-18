This page contains the standard workflow for development and/or bug fixes for the NCAR Community Atmosphere Model (CAM) using Github.

## This page is a work in progress, and will likely be edited frequently over the next several weeks/months. 
 Please use any recommendations here with caution until the workflow is finalized and becomes "official".

## How to set-up development environment

1.  Set-up personal github account (if one does not already exist):

    [https://github.com/](https://github.com/)

2.  Request access to Private NCAR/cam repository (not sure yet how that should be done).

3.  Create a new personal CAM Fork of the NCAR/CAM repo:

       ![Github Fork button](https://upload.wikimedia.org/wikipedia/commons/3/38/GitHub_Fork_Button.png)

    If Fork has already been created/cloned, then skip to step 7.

4.  Clone the new Fork to your local development environment or machine of choice:

       NOTE:  This picture is just a place holder for the CAM-specific example:

       ![Github Clone button](https://help.github.com/assets/images/help/repository/remotes-url.png)

        git clone <github_fork_url>

5.  Configure your local git repo to prevent future problems (Copy from CTSM or CIME instructions?  For example:
        [https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup](https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup))

6.  Add up-stream remote to local clone (NOTE:  Does forking do this automatically?):

        git remote add -f upstream https://github.com/NCAR/CAM.git

7.  Check-out branch of interest, if it exists (likely development branch):

        NOTE:  This assumes there is a main NCAR development branch called "dev_branch",
               and that cloned forked repo remote is labeled "origin".
  
        git checkout --track origin/dev_branch 

7.  Pull from upstream repo, and then create new local branch to work in:

        git pull upstream dev_branch
        git checkout -b <new_branch_name>

## How to add modifications to personal CAM fork

8.  Make modifications or changes as you see fit.

9.  Commit new changes to local git clone, e.g.:

        git add <new_file>
        git commit -m “new file description”

        NOTE:  Should we set commit message specifications?

10.  Check if upstream branch has changed:

          git fetch --dry-run upstream dev_branch

        NOTE:  Not sure if this step is necessary, or if everything should always be re-based.  Also there are other methods, like "git diff", which might be better than doing a dry-run, which might depend on tagging and other additions to the upstream branch.

        If there are no changes, then skip ahead to step 12.

11. If changes are present, and no other developers are working on your forked branch, then re-base:

        git fetch upstream dev_branch
        git rebase upstream/dev_branch

    NOTE:  Could also follow the instructions here:

    [https://github.com/ESMCI/cime/wiki/Rebase](https://github.com/ESMCI/cime/wiki/Rebase)

    Otherwise, wait until all other development is done before re-basing.

12. Push changes back to personal CAM Fork:

        git push --set-upstream origin <new_branch_name>

    If pushed branch already exists on fork then do:   

        git push --force origin

## How to add modifications to official CAM repo

13. Submit a pull request from your new fork branch to the NCAR/CAM development branch, along with the required ChangeLog form (need to create form).

        NOTE:  We should probably create another page describing the ChangeLog form, issues, etc. needed for the 
        pull request. 

14.  SE will perform code review, and add comments to any changes that are necessary.

15.  Make requested changes to personal branch (via git commit/push on local repo).

16.  Finally, PR will be merged with upstream branch (e.g. "dev_branch").  Testing will be done, and if all 
     is ok, the changes will be merged into the release branch.

        NOTE:  I am not sure when things like regression testing should be done in the workflow, or if we 
        should have the developers or SEs (or both) do it, so for now I went ahead and added it as the last step here.

## How to remove old or unused branches

Once your modifications have been merged into the official CAM repo, you may have no more use for the local fork branch created to develop those modifications.  In that case, you can remove the branch both from your local cloned repo and your github CAM fork:

17.   First, make sure your local repo isn't checking out the old branch, by simply checking out a different branch:

          git checkout <some_other_branch> 

17.   Then, remove branch from local repo:

          git branch -d <branch_name>

18.   Finally, remove branch from personal fork repo:

          git push --delete origin <branch_name>

      You can also remove the branch via github's [user interface](https://help.github.com/en/articles/creating-and-deleting-branches-within-your-repository#deleting-a-branch). 

