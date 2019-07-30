This page contains the standard workflow for development and/or bug fixes for the NCAR Community Atmosphere Model (CAM) using Github.

## This page is a work in progress, and will likely be edited frequently over the next several weeks/months. 
 Please use any recommendations here with caution until the workflow is finalized and becomes "official".

# Adding an issue to the CAM git repository:

1.  Before doing anything in github, please search the CESM forums:

    [DiscussCESM](https://bb.cgd.ucar.edu/)

    To make sure your issue hasn’t already been discussed and added, and/or that it doesn’t already have a workable solution.

2.  If not, then go to CAM’s github issues page and search the issue list to make sure your issue doesn’t already exist.  This can be done by going to the main CAM github page, and then selecting the issues tab:

    [[workflow_images/CAM_issues_tab_circle.png]]

    From there you can either scroll or use the search bar to look through the already existing issues, with numerous different filtering options available.

3.  If your issue doesn’t already exist, then create a new one by clicking on the button:

    [[workflow_images/new_issue_button.png]]

    To the right of the search bar.  From there, add a title, a description of the bug or feature the issue is for, and a label for the issue.  Also add a Project or Milestone if relevant.  Once finished, submit the new issue to the CAM issue list (NOTE:  Not sure how issue assignments should be managed?  Also not sure what labels we should create/use).

# Getting started with git:

- For a quick, visual introduction to git, try a [5 Minute Overview of Git](https://www.youtube.com/watch?v=xvwBtODV0ms) on Youtube
 - Need an introduction to version control along with git and GitHub? Try [Git and GitHub for Poets](https://www.youtube.com/watch?v=BCQHnlnPusY), a Youtube series
- For a glossary of common terms used in git and GitHub documentation, see the [GitHub glossary](https://help.github.com/en/articles/github-glossary).
- [GitHub's Git Handbook](https://guides.github.com/introduction/git-handbook/) offers a brief overview of git and GitHub, including example workflows and links to more in-depth resources.
- Software Carpentry offers a [hands-on introduction to git](http://swcarpentry.github.io/git-novice/).
- A highly-regarded, comprehensive git reference is the book Pro Git (available as a [book](https://www.boulderbookstore.net/book/9781484200773) or a [free pdf](https://git-scm.com/book)).
   - The first three chapters of Pro Git, along with sections 6.1 and 6.2 on GitHub, are particularly useful if you're getting started with git. [1]
   - The site also contains [links](https://git-scm.com/doc) to git reference pages along with introductory videos on git.
   - You can skip the last section of chapter 3, on rebasing, until you have more experience with git. It's easy to cause problems for yourself or others with rebasing so only use rebasing in CAM following the workflow instructions below as rebasing rewrites history, which can make it impossible to reproduce exactly what you have done before.

Git also offers extensive built-in (i.e., command line) help, although it can be hard to understand until you are familiar with basic git concepts:

  git help

  git help COMMAND

  [man gittutorial](https://mirrors.edge.kernel.org/pub/software/scm/git/docs/gittutorial.html)

  [man giteveryday](https://mirrors.edge.kernel.org/pub/software/scm/git/docs/giteveryday.html)

# How to set-up your git development environment

4.  Set-up personal github account (if one does not already exist):

    [https://github.com/](https://github.com/)

5.  Request access to Private NCAR/cam repository (not sure yet how that should be done).

6.  Create a new personal CAM Fork of the NCAR/CAM repo:

      [[workflow_images/fork_button.png]]

    If Fork has already been created/cloned, then skip to step 10.

7.  Clone the new Fork to your local development environment or machine of choice:

       NOTE:  This picture is just a place holder for the CAM-specific example:

       ![Github Clone button](https://help.github.com/assets/images/help/repository/remotes-url.png)

        git clone <github_fork_url>

8.  Configure your local git repo to prevent future problems (Copy from CTSM or CIME instructions?  For example:
        [https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup](https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup))

9.  Add up-stream remote to local clone:

        git remote add -f upstream https://github.com/NCAR/CAM.git

10.  Check-out branch of interest, if it exists (likely development branch).  If checking-out branch for the first time, then use the command:

          NOTE:  This assumes there is a main NCAR development branch called "dev_branch",
                 and that cloned forked repo remote is labeled "origin".
  
          git checkout --track origin/dev_branch 

      Otherwise, use the command:

          git checkout dev_branch

11.  Pull from upstream repo, and then create new local branch to work in:

          git pull upstream dev_branch
          git checkout -b <new_branch_name>

## How to add modifications to personal CAM fork

12.  Make modifications or changes as you see fit.

13.  Commit new changes to local git clone, e.g.:

          git add <new_file>
          git commit -m "new file description"

        NOTE:  Should we set commit message specifications?

14.  Check if upstream branch has changed:

          git fetch --dry-run upstream dev_branch

        When running this command, the line:

          * branch            dev_branch -> FETCH_HEAD                    

        will always show-up, but if any other lines below this are present, then the upstream branch has changed, and you should proceed to step 15.

        If there are no upstream changes, then skip ahead to step 16.

15. If changes are present, and no other developers are working on your forked branch, then re-base:

        git fetch upstream dev_branch
        git rebase upstream/dev_branch

    NOTE:  Could also follow the instructions here:

    [https://github.com/ESMCI/cime/wiki/Rebase](https://github.com/ESMCI/cime/wiki/Rebase)

    Otherwise, wait until all other development is done before re-basing.

16. Push changes back to personal CAM Fork:

        git push --set-upstream origin <new_branch_name>

    If pushed branch already exists on fork then do:   

        git push --force origin

# How to add modifications to NCAR CAM repo

17. Go to your forked CAM repo’s github page, and select the "Pull requests" tab:

    [[workflow_images/CAM_PR_tab_circle.png]]

18. Create a new pull request using the "new pull request" button:

    [[workflow_images/new_PR_button.png]]

19. Set the "base repository" to "NCAR/CAM", and the "base" to your branch of interest (likely "dev_branch"):

    [[workflow_images/PR_option_base_square.png]]

20. Set the "head repository"  your forked CAM repo, and the "compare" to your newly created branch:

    [[workflow_images/PR_option_head_square.png]] 

21. If the phrase "Able to merge" is present, then select "create pull request":

    [[workflow_images/create_PR_button.png]]

22. Add a title for your request, along with a description of what your pull request is doing.  In the description, please include the number of the issue this pull request is affiliated with.   An example of this can be found [here]( https://github.blog/2013-05-14-closing-issues-via-pull-requests/).

23. Add a label (ideally one that matches the associated issue), along with the project and milestone, if applicable.  Once finished, create the pull request.

24. SE will perform code review, and add comments to any changes that are necessary.

25. Make requested changes to personal branch (via git commit/push on local repo).

26. Finally, PR will be merged with upstream branch (e.g. "dev_branch").  Testing will be done, and if all 
    is ok, the changes will be merged into the release branch.

        NOTE:  I am not sure when things like regression testing should be done in the workflow, or if we 
        should have the developers or SEs (or both) do it, so for now I went ahead and added it as the last step here.

# How to remove old or unused branches

Once your modifications have been merged into the official CAM repo, you may have no more use for the local fork branch created to develop those modifications.  In that case, you can remove the branch both from your local cloned repo and your github CAM fork:

27.   First, make sure your local repo isn't checking out the old branch, by simply checking out a different branch:

          git checkout <some_other_branch> 

28.   Then, remove branch from local repo:

          git branch -d <branch_name>

29.   Finally, remove branch from personal fork repo:

          git push --delete origin <branch_name>

      You can also remove the branch via github's [user interface](https://help.github.com/en/articles/creating-and-deleting-branches-within-your-repository#deleting-a-branch). 
