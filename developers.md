# Developers' corner

##  Introduction
Since this package is aimed to be used by a great number of user, quite frequently, it is extremely important to make sure the repository stays as clean as possible for end-users.

As a results a few rules are being implemented:

1. "master" contains the latest end-user ready version of the code
2. official releases will be tagged
3. a "devel" branch is also associated with this repo. This branch contains fixes and improvement that any developer sees a "fit-for-master" but has not been extensively tested yet by others. You could consider this branch as a "pre-release" branch.

## Patch procedure

In order to make sure that "master" stays as pure as possible. Only a few handful of so-called "advanced" developers will have write access to this repo. The procedure to fix/enhance the code is as follow:

1. Fork "master" to your favorite git server (we recommend github)
2. Create a branch from it
3. Edit/fix/enhance at will
4. Send a pull request back into the "devel" branch so that your code can be tested by others.
5. Once your changes are approved your branch is merged back into master

## Notes

1. Branch names should be descriptive, we recommend the following format: issueNumber_author_shortDescription
2. Multiple bug fixes/enhancement should be split into multiple branches
