# Developers' corner

##  Introduction
Since this package will be used by a great number of users, it is extremely important to ensure the repository stays as clean as possible.

As a results a few rules are being implemented:

1. "master" contains the latest end-user ready code version
2. official releases will be tagged
3. a "devel" branch is also associated with this repo. This branch contains fixes and improvements that any developer sees "fit-for-master" but has not been extensively tested by others. This can be considered as a "pre-release" branch.

## Patch procedure

In order to ensure that "master" stays clean, only a few handful of "advanced" developers have repo write access. The procedure to fix/enhance the code is as follows:

1. Fork "master" to your favorite git server (we recommend github)
2. Create a branch from it (Branch names should be descriptive, we recommend the following format: issueNumber_author_shortDescription)
3. Edit/fix/enhance at will
4. Send a pull request to the repo administrator so changes are pulled back into the "devel" branch and your code can be tested by others
5. Once your changes are approved your branch is merged back into master

## Practical command-line example (user: durack1)

1. Initial fork (do this once only)
   ```
   $ git clone git@github.com:durack1/wgne-wgcm_metrics.git
   $ git remote add PCMDI git://github.com/PCMDI/wgne-wgcm_metrics.git
   $ git fetch --all
   $ git checkout -b pcmdi_master PCMDI/master
   $ git checkout -b pcmdi_devel PCMDI/devel
   ```
2. Bring PCMDI changes back to your repo
   ```
   $ git checkout pcmdi_master
   $ git pull
   $ git checkout master
   $ git merge pcmdi_master
   $ git checkout pcmdi_devel
   $ git pull
   $ git checkout devel
   $ git merge pcmdi_devel
   ```
3. Create a new branch (using issueNumber_author_shortDescription format)
   ```
   $ git checkout master
   $ git checkout -b issueNumber_author_shortDescription
   ```
4. Make the metrics package cooler
5. Commit your changes to your local repo
   ```
   $ git commit -am 'much cooler package'
   ```
6. Push your changes back to your remote repo
   first time:
   ```
   $ git push -u origin HEAD:issueNumber_author_shortDescription
   ```
   Subsequent pushes:
   ```
   $ git push
   ```
7. Bring your changes back into your devel branch
   ```
   $ git checkout devel
   $ git merge --no-ff issueNumber_author_shortDescription
   $ git push
   ```
8. From github (user account webpage) request changes to be pulled back into PCMDI/wgne-wgcm_metrics/devel branch or if you're not using github send the PCMDI repo administrator your fork and branch information you would like to merge.

**IF THERE ARE ANY CONFLICTS DURING THE MERGE, YOUR PULL REQUEST WILL BE REJECTED - IT IS YOUR RESPONSIBILITY TO MERGE CONFLICTS PRIOR TO ISSUING A PULL REQUEST - see step 6 above**

## Notes

1. Branch names should be descriptive, we recommend the following format: issueNumber_author_shortDescription
2. Multiple bug fixes/enhancement should be split into multiple branches
