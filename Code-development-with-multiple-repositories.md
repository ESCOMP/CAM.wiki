Often, CAM development begins in a CAM external (e.g., [PUMAS](https://github.com/ESCOMP/PUMAS), chemistry, [NCAR CCPP Atmospheric Physics](https://github.com/NCAR/atmospheric_physics)). This development is a bit more complicated than working directly in CAM because multiple pull requests (and sometimes, multiple repositories) are required. There are two basic workflows for handling these situations, make a change in an external and update CAM with a new tag, and make a change both in an external and CAM. The workflow is similar for these two cases. You need the following items:

1. A branch of the external(s) in your fork of the external(s) repository
2. A branch of CAM in your fork of CAM
3. An edit to the Externals_CAM.cfg file in your CAM branch.

## Making a change to a CAM external

The basic procedure for making the changes is:

1. [Open a CAM issue](https://github.com/ESCOMP/CAM/issues) describing the change to be made
1. Open an issue for the external (if part of that repository's workflow)
1. [Set up the sandbox](https://github.com/ESCOMP/CAM/wiki/#setting-up-a-multi-repository-sandbox)
1. Make needed changes to the external(s)
1. Make related changes to CAM (if needed)
1. Test changes
1. Following the workflow for the external repository, submit a PR back to the correct external branch
1. Once the external change is merged and tagged, update Externals_CAM.cfg to point to the tag
1. Run some CAM tests to make sure the changes are working
1. [Open a PR back to CAM](https://github.com/ESCOMP/CAM/wiki/CAM-Development-Workflow-in-GitHub#how-to-submit-code-changes-to-be-included-in-escompcam)

## Setting up a multi-repository sandbox

For the example below, we will make a change to the *Popeye* external by updating the *spinach* process. The ID for the GitHub fork will be *OliveOyl*. Before you begin, [make sure you have a personal fork](https://github.com/ESCOMP/Cam/wiki/git-and-GitHub#one-time-github-setup) of both CAM and the external. If the external does not use forks or is not on GitHub, modify those steps as needed. These steps will create a sandbox:

```
git clone -o OliveOyl https://github.com/OliveOyl/CAM
cd CAM
git remote add ESCOMP https://github.com/ESCOMP/CAM
git fetch --tags ESCOMP
git branch update_Popeye ESCOMP/cam_development
git checkout update_Popeye
./manage_externals/checkout_externals
cd src/physics/Popeye
git remote add OliveOyl https://github.com/OliveOyl/Popeye
git fetch OliveOyl
git branch update_spinach origin/development
git checkout update_spinach
git push OliveOyl update_spinach
cd ../../..
```
Next, edit Externals_CAM.cfg to update the *Popeye* external to point to the new branch, *update_spinach*