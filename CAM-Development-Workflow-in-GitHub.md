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
1. Open an [NCAR/CAMdev](https://github.com/gold2718/CAM/issues/new) issue describing the work that needs to be done. See [Adding an issue to the CAM git repository](https://github.com/gold2718/CAM/wiki/CAM-Development-Workflow-in-GitHub#adding-an-issue-to-the-cam-git-repository) for more information.
2. You will work on your fork in a clone. If you do not already have a clone, create one:
```
% git clone https://github.com/<GitHub userid>/CAMdev
% cd CAMdev
% git remote add NCAR https://github.com/NCAR/CAMdev
% git fetch --tags NCAR
% git branch NCARmaster NCAR/master
```
For help setting up a new clone see [Working with clones](https://github.com/gold2718/CAM/wiki/git-and-GitHub#working-with-clones).
3.  Create and checkout a branch for your work. Normally, your branch should start from the NCAR master:
```
% git branch <new_branch_name> NCARmaster
% git checkout <new_branch_name>
```
   where `<new_branch_name>` should describe the change you are going to make.

4.  Make modifications or changes to the branch as you see fit and run some relevant tests.

5.  Commit new changes to local git clone, e.g.:
```
% git add <new_file(s)>
% git commit -am "<description of changes>"
```
   where `<description of changes>` should describe all the changes in this commit. To enter a longer commit message, omit the `m` and the `"<description of changes>"` and an editor window should open that allows you to enter a detailed message. Note that the first command is only needed if you added new files to your clone (but always take a moment to think about it as forgotten files are a common source of problems that occur during testing).

6. Push changes back to personal CAM Fork:
```
% git push <origin> <new_branch_name>
```
   where `<origin>` is the name of the source repository (the default name is 'origin', you might have chosen a different name when you created the clone).

7. Run CAM tests
You should run tests fairly frequently as you develop new code or make modifications to existing code. In particular, it is important that there is a test for your simulation -- something that tests the new feature. All tests are run from the `<root>/cime/scripts` directory.

* Run an individual test:
To run an individual test, you need a test type (`<TEST>`) compset (`<COMPSET>`), a model grid (`<GRID>`), a machine (`<MACHINE>`) and a compiler (`<COMPILER>`). The `create_test` command will look like this:
```
% ./create_test <TEST>.<GRID>.<COMPSET>.<MACHINE>_<COMPILER>
```
If you leave out the last part (`<MACHINE>_<COMPILER>`), CIME will choose a default compiler for the machine on which you are testing.

A CAM test example:
```
% ./create_test SMS_D_Ln9.f19_f19_mg17.FW4madSD.hobart_nag.cam-outfrq9s
```
where the last field is the particular configuration and run time modifications for this test. See the [CIME manual](https://esmci.github.io/cime/) section on [testing](https://esmci.github.io/cime/users_guide/testing.html) for more details.
* Run the aux_cam test suite:
The aux_cam suite contains several tests which cover a variety of CAM simulation types. To run it, use this form of `create_test`:
```
% ./create_test --xml-category aux_cam --xml-compiler nag --test-id foo --output-root <scratch_dir> --test-root <scratch_dir>
```
* To see the available tests:
```
% ./query_testlists
```
Use the `--help` option for details.

8. Update your issue and indicate that you are requesting your code changes are ready to be added to CAMdev master.  On the top of the far right box on github, is an assignee.  Add the CAM SE in charge of scheduling (currently Cheryl Craig) to the issue.  This step is very important as it will be the handoff of your issue to one of the CAM SE's for it to be added to the integration schedule.  To see the process that happens after you issue the request you may refer to the [CAM SE workflow page](https://github.com/gold2718/CAM/wiki/CAM-SE-Workflows/_edit)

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