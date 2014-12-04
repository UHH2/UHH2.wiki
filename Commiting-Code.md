# Committing code

To work with `UHH2` code, clone the `UHH2` repository from here. Keep code specific to an analysis in a separate repository in the `UHH2` group.

It is **strongly** recommended to do all developments in a separate branch, so keep 'master' always track the origin (`UHH2`) master branch.

To get code in the UHH2 group repository, make a fork of the `UHH2` repository via the web interfacve on github. Then, rebase your changes on latest `UHH2/master` and push to your github fork (assuming the remote name is `my-uhh2`:)

```
git checkout master
git pull origin  #--ff
git rebase master my-branch
git push my-uhh2
```

Then, go to the github interface and make a pull request for `UHH2/master`.
