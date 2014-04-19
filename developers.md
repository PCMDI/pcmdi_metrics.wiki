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

## Notes

1. Branch names should be descriptive, we recommend the following format: issueNumber_author_shortDescription
2. Multiple bug fixes/enhancement should be split into multiple branches
