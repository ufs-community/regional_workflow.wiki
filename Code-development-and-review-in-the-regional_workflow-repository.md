## Authoritative branch

The main development branch for the regional_workflow repository is ``develop``, which is protected by the code management team:

1. Pull requests for this branch require approval by at least one code reviewer
2. A code manager should perform the review and the merge, but other contributors are welcome to provide comments/suggestions

## Code review committee

Scientists from across multiple labs and organizations have volunteered to review pull requests for the develop branch:

    NSSL: Yunheng Wang (@ywangwof)
    EMC: Chan-Hoo Jeon(@chan-hoo), Ben Blake (@BenjaminBlake-NOAA), Ratko Vasic (@RatkoVasic-NOAA)
    GSL: Jeff Beck (@JeffBeck-NOAA), Gerard Ketefian (@gsketefian), Linlin Pan (@panll), Christina Holt (@christinaholtNOAA), Christopher Harrop (@christopherwharrop-noaa), Daniel Abdi (@danielabdi-noaa)
    EPIC: Mark Potts (@mark-a-potts), Jong Kim (@jkbk2004)
    NCAR: Mike Kavulich (@mkavulich), Will Mayfield (@willmayfield), and Jamie Wolff (@jwolff-ncar) 
    GLERL/UM: David Wright (@dmwright526)

## How to contribute changes to the develop branch

The following steps should be followed in order to make changes to the ``develop`` branch of ``regional_workflow``. Communication with code managers and the code review committee throughout the process is encouraged.

1. Issue - Open issue to document changes. [Click here to open a new regional_workflow issue.](https://github.com/NOAA-EMC/regional_workflow/issues/new)
2. GitFlow - Follow [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) procedures for development (branch names, forking vs branching, etc.). [Read more here about GitFlow within the UFS repositories here](https://docs.google.com/document/d/1H5McooP-ZmDIOhcy4zJwdFVk3DyjbJt_Nyqj4QGBRBU/edit?usp=sharing)
3. Fork the repository - [Read more here about forking in GitHub.](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)
4. Feature Branch - Create a feature branch in your fork of the authoritative repository. Follow Gitflow conventions when creating the branch.
5. Development - Perform and test changes in the branch. Document work in the issue and mention the issue number in commit messages to link your work to the issue (e.g. commit -m "Issue #23 - ...commit message... ").  Attempt to test code modifications on as many platforms as possible, and request help with further testing from code review committee when unable to test on all platforms.
6. Pull request - When ready to merge changes back to the develop branch, the code developer should initiate a pull request (PR) of the feature branch into the develop branch. [Read here about pull requests in GitHub.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) Provide some information about the PR in the proper field, and tag all relevant reviewers from the code management team to the PR.
7. Complete - When review and testing is complete a code manager will complete the pull request and subsequent merge.
8. Cleanup - When complete, the code developer should delete the branch and close the issue.

## Tips, best practices, and protocols to follow when issuing a PR

1. Feature branches are intended to be short-lived, concentrated on code with a sole purpose, and applicable to a single PR.  These branches should be deleted, and a new feature branch created when subsequent code development continues.
2. Code contributors should draw attention to the speed required for PR acceptance.  If a PR is particularly urgent, this information should be provided in the PR summary, and multiple code review committee members should be tagged to draw attention to this issue.
3. Please follow separation of concerns and the overarching style guidelines that are outlined in the regional_workflow repository.  For example, module loads are only handled in the appropriate modulefiles, Rocoto always sets the work directory, j-jobs make the work directory, and ex-scripts require the work directory to exist.
4. Please be clear in the PR message regarding where the code has been tested.  If you are unable to access certain platforms, suggest code review committee members who may have access to those machines.  At a minimum, the code should be tested on the platform where code modification has taken place, and/or on machines where code modifications will likely impact the results.
5. If the PR is not completely ready to be merged, or changes are requested by code reviewers, please add a “draft” or “do not merge” label to the PR.  Once the PR is ready, this can be removed.
6. Keep the scope of the PR in mind.  If it is extremely minor (change to the README file), note this in the PR message.  If it is an extensive PR, please attempt to test it on as many platforms as possible, and stress the necessity that it be tested on systems for which you do not have access.
7. Attempt to target subject matter experts among the code review committee.  Tag committee members who are familiar with the modifications made in the PR so that the committee can provide effective and streamlined PR reviews and approvals. 
8. If the PR is exceptionally complex, schedule a live code review to brief members of the code review committee either in-person or through a telecon.

## How to sync your fork with the authoritative repository

As development in the main authoritative repository moves forward you will need to sync your fork's branches to stay up-to-date. Below is an example of how to sync your fork's copy of a branch with the authoritative repository copy. The branch name for the example will be "feature/new_thing". [Click here for documentation on syncing forks.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)

1. Clone your fork and checkout branch that needs syncing:

```
$ git clone https://github.com/JoeSchmo-NOAA/regional_workflow.git ./fork
$ cd fork
$ git checkout feature/my_new_thing
```

2. Add upstream info to your clone so it knows where to merge from. The term "upstream" refers to the authoritative repository from which the fork was created.

```
$ git remote add upstream https://github.com/NOAA-EMC/regional_workflow.git
```

3. Fetch upstream information into clone:

```
$ git fetch upstream
```

Later on you can update your fork's remote information by doing the following command:

```
$ git remote update
```

4. Merge upstream feature/other_new_thing into your branch:

```
$ git merge upstream/feature/other_new_thing
```

5. Resolve any conflicts and perform any needed "add"s or "commit"s for conflict resolution.

6. Push the merged copy back up to your fork (origin):

```
$ git push origin feature/my_new_thing
```

6. Note the sync in the GitHub issue tracking your work.

Done!

Moving forward you'll want to perform the "remote update" command regularly to update the metadata for the remote/upstream repository in your fork (e.g. pull in metadata for branches made in auth repo after you forked it):

```
$ git remote update
