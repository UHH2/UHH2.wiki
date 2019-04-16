# Committing code

To work with `UHH2` code, clone the `UHH2` repository from here. Keep code specific to an analysis in a separate repository in the `UHH2` group.

It is **strongly** recommended to do all developments in a separate branch: assuming you start from a reference branch named `<refbranch>`, and you want a new branch named `<mybranch>`

```
git checkout -b <mybranch> <refbranch>
```

You can then commit to your new branch.

# Contributing

To get code in the UHH2 group repository, make a fork of the `UHH2` repository via the web interface on github. 
Then add your fork as a remote:

- either as HTTPS:
`git remote add <name> https://github.com/<name>/UHH2.git`
- or as ssh if you have set it up with github (https://help.github.com/articles/connecting-to-github-with-ssh/):
`git remote add <name> git@github.com:<name>/UHH2.git`

where `<name>` is your github name.

You can then push your changes to your fork. It's a good idea to fetch & merg on top of any changes to your base branch as well:

```
# fetch and merge in any remote changes:
git pull origin <refbranch>
# push to your fork
git push <name> <mybranch>
```

where `<mybranch>` is the name of your branch with modifications.

Then, go to the github interface and make a pull request for `UHH2/<refbranch>`, where `<refbranch>` is the branch you want to merge into (e.g. `RunII_102X_v1`)

Things you should observe when making a Pull Request:

- Please put target branch name in title, e.g. `[102X] Fix blah`

- Please write a **meaningful** Pull Request title & message (makes it far easier for person in charge of merging, and later on when something breaks)

- By default, automated compilation and production & testing of ntuples is run:
  - To only compile the code, and not make ntuples, add `[only compile]` to your Pull Request message
  - To avoid any automation, e.g. for something that doesn't need compiling like XML files, add `[ci skip]` to your Pull Request message


**OLD STUFF BELOW, to be update**

Then, rebase your changes on latest `UHH2/master` and push to your github fork (assuming the remote name is `my-uhh2`):

```
git checkout master
git pull origin  #--ff
git rebase master my-branch
git push my-uhh2
```

You can also use an interactive rebase to make the commit history nicer by passing `-i` to the rebase above.

# Branching Model

So far, there is only one single branch, 'master'. This is going to stay for a while: to allow for faster development, everyone is expected to pull in and merge with the changes in `UHH2/master`. Once an analysis is advanced (approach pre-approval) and thus cannot tolerate any changes but bug fixes, we will likely create a branch for that analysis which is more stable than master. In this branch, only bug-fixes are allowed. Note, however, that the overall intention is to keep 'master' stable enough that all analyzers are up-to-date for the most time (except maybe the very last weeks of the approval process).

To keep master this stable, it is **forbidden** to introduce code to master which might change the outcome of analyses. In particular, code that changes object ids or the logic of event selection, the logic of event reconstruction is not allowed, not even for bug-fixes(!). Instead, for creating a new (bug-free) version:
 * in case of a bug, mark the current version as deprecated and announce that (and the reason for it) to the mailing list
 * create a new analysis module / object id function for the new behaviour with a new name. CLearly document the relation to exiting classes (e.g. how it is an improvement over the current one).

It **is** allowed to
 * add more histogram to one of the `Hists` classes, if not changing existing ones
 * add new classes or functions, as described in the second item above

Major new developments,  i.e. developments which require chaning a lot of analysis code, will also be done in a separate branch. For new developments, favour changes in which a successfull compilation is a good sign that the code works. In particular, also do not introduce any changes that might change the behavior.
