We do not work from a single "master" branch (although there is a `master` branch). Instead we have different branches based on the dataset & release the user is working on. There are often a few different "versions" for a given year, e.g. `94X_v1`, `94X_v2`, `94X_v3`. A user might be working on `94X_v3`, commit a change, and want it to appear in `94X_v1`, or even in different years, e.g. `102X_v1` or `80X_v5`.

We cannot simply merge the two branches, as that would bring in a whole host of changes we do not want. Instead we can **cherry-pick** individual commit(s) across, to only commit the changes we want.

## Howto

1) Find the "hash" of the commit you want to cherry-pick

2) Checkout a new branch from the destination branch

This way you leave the main `RunII_94X_v3` branch clean

e.g. in the above example, you would do

```
git checkout -b myCherryPick94Xv3 RunII_94X_v3
```

3) Cherry-pick away



Some links:

- https://git-scm.com/docs/git-cherry-pick
- https://git-scm.com/book/en/v2/Distributed-Git-Maintaining-a-Project
- http://think-like-a-git.net/sections/rebase-from-the-ground-up/cherry-picking-explained.html
