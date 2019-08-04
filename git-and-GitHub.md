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

1.  Set-up personal github account (if one does not already exist):

    [https://github.com/](https://github.com/)

2.  Create a new personal CAM Fork of the NCAR/CAM repo:

      [[workflow_images/fork_button.png]]

    If fork has already been created/cloned, then skip to step 6.

3.  Clone the new Fork to your local development environment or machine of choice:

       NOTE:  This picture is just a place holder for the CAM-specific example:

       ![Github Clone button](https://help.github.com/assets/images/help/repository/remotes-url.png)
```
        git clone <github_fork_url>
```
4.  Make sure you have set up your git environment:
    - [One time git setup on a new machine]()
    - [git settings for a new clone]()
    -[https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup](https://github.com/ESCOMP/ctsm/wiki/Recommended-git-setup))

5.  Add the NCAR/CAM repo as a remote to local clone (only needed to update your branch from master):
```
        git remote add -f upstream https://github.com/NCAR/CAM.git
```
6.  Check-out branch of interest, if it exists (e.g., `dev_branch`).  If checking-out branch for the first time, then use the command:
  
          git checkout --track origin/dev_branch 

      Otherwise, use the command:

          git checkout dev_branch

11.  Pull from upstream repo, and then create new local branch to work in:

          git pull upstream dev_branch
          git checkout -b <new_branch_name>