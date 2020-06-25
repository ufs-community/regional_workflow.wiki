## Authoritative branch

The authoritative branch for the regional_workflow repository is the "develop" (HEAD) branch, which is protected by the code management team:

1. Any pull requests for this branch require approval by at least two code reviewers
2. A code manager should perform the commit

## Code review committee

A group of scientists from across multiple labs and organizations have volunteered to review pull requests to the develop branch:

    NSSL: Larissa Reames (@LarissaReames-NOAA), Yunheng Wang (@ywangwof)
    EMC: Ben Blake (@BenjaminBlake-NOAA), Matt Pyle (@MattPyle-NOAA), Ratko Vasic (@RatkoVasic-NOAA), Eric Aligo (@EricAligo-NOAA)
    GSL: Jeff Beck (@JeffBeck-NOAA), Gerard Ketefian (@gsketefian), Linlin Pan (@panll)
    NCAR: Julie Schramm (@JulieSchramm), Mike Kavulich (@mkavulich), Laurie Carson (@llpcarson)
    GLERL/UM: David Wright (@dmwright526)

## How to contribute changes into the develop (HEAD) branch

The following steps should be followed in order to make changes to the develop branch of regional_workflow. Communication with code managers and the code review committee throughout the process is encouraged.

1. Issue - Open issue to document changes. [Click here to open a new regional_workflow issue.](https://github.com/NOAA-EMC/regional_workflow/issues/new)
2. GitFlow - Follow [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) procedures for development (branch names, forking vs branching, etc.). [Read more here about GitFlow within the UFS repositories here:](https://docs.google.com/document/d/1H5McooP-ZmDIOhcy4zJwdFVk3DyjbJt_Nyqj4QGBRBU/edit?usp=sharing)
3. Fork the repository - [Read more here about forking in GitHub.](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)
4. Branch - Create a feature branch in your fork of the authoritative repository. Follow Gitflow conventions when creating branch.
5. Development - Perform and test changes in branch. Document work in issue and mention issue number in commit messages to link your work to the issue (e.g. commit -m "Issue #23 - blah changes for what-not code"). Depending on changes the code managers may request or perform additional pre-commit tests.
6. Pull request - When ready to merge changes back to develop branch, the lead developer should initiate a pull request (PR) of your branch (either fork or not) into the develop branch. [Read here about pull requests in GitHub.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) Provide some information about the PR in the proper field, add at least one reviewer from the code management team to the PR.
7. Complete - When review and testing is complete a code manager will complete the pull request and subsequent merge/commit.
8. Cleanup - When complete the lead developer should delete the branch and close the issue.

## How to sync fork with the authoritative repository

As development in the main authoritative repository moves forward you will need to sync your fork's branches to stay up-to-date. Below is an example of how to sync your fork's copy of a branch with the authoritative repository copy. The branch name for the example will be "feature/new_thing". [Click here for documentation on syncing forks.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)

1. Clone your fork and checkout branch that needs syncing:

```
$ git clone https://github.com/JoeSchmo-NOAA/global-workflow.git ./fork
$ cd fork
$ git checkout feature/my_new_thing
```

2. Add upstream info to your clone so it knows where to merge from. The term "upstream" refers to the authoritative repository from which the fork was created.

```
$ git remote add upstream https://github.com/NOAA-EMC/global-workflow.git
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
