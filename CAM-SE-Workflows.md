# CAM SE Workflows

This page describes the process once a scientist has indicated on their issue that their branch is ready for master.  This documents the steps that the assigned SE will perform.

## CAM SE scheduler duties 
1. Enter a card for the request onto the CAMdev project board (barring PTO this should happen within a day of the request) _[Include link for project page here once it is created]_
2. If possible, assign the SE who will be responsible for bringing this onto master.

## Assigned SE's duties  _****[assume that these duties start when the issue is near the top of the queue??]****_

1. Copy scientist branch to your fork

2. Perform necessary cleanup (if any needed) prior to issuing a pull request [_OR-- do we want to have a pull request issued immediately and we have a separate step which indicates that the code is ready for review?]_

3. Go to your CAMdev fork's GitHub page, and select the "Pull requests" tab:

    [[workflow_images/CAM_PR_tab_circle.png]]

4. Create a new pull request using the "new pull request" button:

    [[workflow_images/new_PR_button.png]]

5. Set the "base repository" to "NCAR/CAM", and the "base" to your branch of interest (likely "master"):

    [[workflow_images/PR_option_base_square.png]]

6. Set the "head repository" to your CAM fork repo, and the "compare" to your newly created branch:

    [[workflow_images/PR_option_head_square.png]] 

7. If the phrase "Able to merge" is present, then select "create pull request":

    [[workflow_images/create_PR_button.png]]

8. Add a title for your request, along with a description of what your pull request is doing. Fill out all fields in the template while removing any template comments. Be sure to list the issue(s) which are addressed by this pull request, taking care to use the [correct syntax](https://github.blog/2013-05-14-closing-issues-via-pull-requests/).

9. Add a label (ideally one that matches the associated issue), along with the project and milestone, if applicable.  Once finished, create the pull request.

10. CAM software engineers will perform code review, add comments, and request any necessary changes.

11. Make requested changes to personal branch (Following the above instructions for modifying your fork).

12. Finally, the PR will be merged with upstream branch (e.g. "master").  Testing will be done, and if all is okay, the changes will be merged into the release branch.

## Run CAM tests

* On Izumi: Run `<root>/test/system/test_driver.sh` with `CAM_FC=pgi` and `CAM_FC=nag`
* On Cheyenne: Run `<root>/test/system/test_driver.sh` with `CAM_FC=intel`
* Fix any errors and/or document expected fails
* If a science run is required (e.g., for answer changing updates or for new tests), 

## Make a CAM tag

* Make sure all CAM tests have been run on the HEAD of the branch (e.g., master or release branch)
* Update ChangeLog to reflect all changes since previous tag on branch (script?)
* Commit to branch and push to proper remote
* Make annotated tag with the ChangeLog summary as the tag commit message
* Push the tag to the proper remote

## Handle a pull request to master

* Make sure the "Create a merge commit" option is selected in the dropdown to the right of the green 'Merge pull request' button.
* After clicking the button, copy and paste the entire text of the PR description (first item in the PR 'conversation' where the ChangeLog template is filled out).
* Click "Confirm merge".
* Update your master branch in a clone that can run a test.
* Check the log to see that your commit is there.
* Run at least one test to make sure the code works.
* [Delete the branch](https://github.com/NCAR/CAMdev/wiki/CAM-Development-Workflow-in-GitHub#how-to-remove-old-or-unused-branches) which was just merged.

## Make a code change in release branch and master

## Update development from master

## Create a new release
