# Developers' corner

##  Introduction
Since this package has a large number of users, it is extremely important to ensure the master code repository remains as clean as possible.

As a results a few rules are being implemented:

1. "master" contains the latest end-user-ready code version
2. Official releases will be tagged
3. A "devel" branch is also associated with this repo. This branch contains fixes and improvements that any developer sees "fit-for-master" but has not been extensively tested by others. This can be considered a "pre-release" branch.

## Patch procedure

In order to ensure that "master" stays clean, only a few "advanced" developers have repo write access. The procedure to fix/enhance the code is as follows:

1. Fork "master" to your favorite git server (we recommend github)
2. Create a branch from it (Branch names should be descriptive, we recommend the following format: issueNumber_author_shortDescription)
3. Edit/fix/enhance at will
4. Send a pull request to the repo administrator so changes are pulled back into the "devel" branch and your code can be tested by others
5. Once your changes to the devel branch are approved these changes are merged back into master

## Practical command-line example (user: durack1)

1. Initial fork for master and devel branches (do this once only)

   ```
   $ git clone git@github.com:durack1/pcmdi_metrics.git
   $ git remote add PCMDI git://github.com/PCMDI/pcmdi_metrics.git
   $ git fetch --all
   $ git checkout -b pcmdi_master PCMDI/master ; # create local branch name (pcmdi_master) following source branch
   $ git checkout -b pcmdi_devel PCMDI/devel ; # create local branch name (pcmdi_devel) following source branch
   ```
2. Bring PCMDI changes back to your repo - make sure you have the most up-to-date copy of the remote repo

   ```
   $ git checkout pcmdi_master ; # First pull changes for master repo
   $ git pull
   $ git checkout master
   $ git merge pcmdi_master
   $ git checkout pcmdi_devel ; # Then do the same for the devel branch
   $ git pull
   $ git checkout devel
   $ git merge pcmdi_devel
   ```
3. Create a new branch (using issueNumber_author_shortDescription format)

   ```
   $ git checkout master
   $ git checkout -b issueNumber_author_shortDescription
   ```
4. Make the metrics package cooler - edit away..
5. Commit your changes to your local repo, with an appropriate comment describing your changes

   ```
   $ git commit -am 'A much cooler metrics package'
   ```
6. Push your local changes back to your remote branch (which you named following issueNumber_author_shortDescription format in step 3 above)
   first time:

   ```
   $ git push -u origin HEAD:issueNumber_author_shortDescription
   ```
   Subsequent pushes:

   ```
   $ git push
   ```
7. Bring your changes back into your local devel branch

   ```
   $ git checkout devel
   $ git merge --no-ff issueNumber_author_shortDescription
   $ git push
   ```
8. From github (user account webpage) request changes to be pulled back into PCMDI/wgne-wgcm_metrics/devel branch or if you're not using github send the PCMDI repo administrator the fork and branch information you would like to merge.

**IF THERE ARE ANY CONFLICTS DURING THE MERGE, YOUR PULL REQUEST WILL BE REJECTED - IT IS YOUR RESPONSIBILITY TO MERGE CONFLICTS PRIOR TO ISSUING A PULL REQUEST - see step 7 above**

## Notes

1. Branch names should be descriptive; we recommend the following format: issueNumber_author_shortDescription
2. Multiple bug fixes/enhancements should be split into multiple branches
3. Once your merge back into the master repo is complete, we suggest purging your local branch
   
   ```
   $ git branch -D issueNumber_author_shortDescription [deletes local branch]
   $ git push origin :issueNumber_author_shortDescription [deletes remote branch]
   ```
4. And then synchronize your repos with the remotes
   
   ```
   $ git remote show [show remotes]
   $ git remote show PCMDI [show specific remote detail]
   $ git checkout pcmdi_master
   $ git pull
   $ git checkout master
   $ git pull
   $ git merge --no-ff pcmdi_master [merge pcmdi_master into master branch]
   $ git checkout -b issueNumber_author_shortDescription [create new branch]
   < Make edits >
   $ git commit -am 'issueNumber_author_shortDescription'
   < test code for bugs and fix >
   $ git push -u origin HEAD:issueNumber_author_shortDescription [-u ensures changes are tracked across repos]
   $ git checkout devel [move to devel branch to merge back branches]
   $ git pull
   $ git merge --no-ff issueNumber_author_shortDescription
   < test code for bugs and fix >
   $ git push
   < issue pull request for inclusion into pcmdi_devel branch >
   < further testing before merging into pcmdi_master >
   < EXTRAS >
   $ git push remote -u HEAD:issueNumber_author_shortDescription [push changes to remote branch and track [-u]]
   ```
5. If you haven't been at it for a while, here's how you blast your repo and update it to ensure that you're working with the latest source
   
   ```
   $ git clone git://github.com/UV-CDAT/uvcdat.git [creates a uvcdat directory in CWD]
   $ cd uvcdat
   $ git remote add durack1 git@github.com:durack1/uvcdat [I had an existing personal uvcdat repo, pulling in history]
   $ git fetch --all -p [--all is equivalent to --force and -p purges/deletes branches that no longer exist remotely]
   $ git checkout master [switch to master branch - there is only one the UV-CDAT master]
   $ git branch -vv [validate that there is only one master branch]
   $ git status [check to see if everything is up to date]
   $ git checkout -b issue601_durack1_python278 [create new branch before making changes - update to python 2.7.8]
   # Do some other stuff, download new *.tgz and get an md5 checksum
   $ git diff [check to see that only what you wanted to change has changed]
   $ git status [confirm which branch you're on before committing]
   $ git commit -am 'fix #601 - update python to latest 2p7p8' [commit changes to new branch issue601_durack1_python278 as created above]
   $ git push -u durack1 HEAD:issue601_durack1_python278 [push changes into remote branch]
   $ git push -u origin HEAD:issue601_durack1_python278 [push changes into local branch]
   ```