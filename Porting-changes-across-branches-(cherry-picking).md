We do not work from a single "master" branch (even though there is a `master` branch). Instead we have different branches based on the dataset & release the user is working on. There are often a few different "versions" for a given year, e.g. `94X_v1`, `94X_v2`, `94X_v3`. A user might be working on `94X_v3`, commit a change, and want it to appear in `94X_v1`, or even in different years, e.g. `102X_v1` or `80X_v5`.

We cannot simply merge the two branches, as that would bring in a whole host of changes we do not want. Instead we can **cherry-pick** individual commit(s) across, to only commit the changes we want.

Cherry-picking essentially takes the changes made by the commit, and applies them on top of the current HEAD.

This has the advantage that it copies the original commits, with the original committer, and can reference them to ensure good provenance; as opposed to copying all the changes and committing them in one monolithic block.

> Anything in `<...>` is something that the user is supposed to put in place, do not include the `<` `>`!

❗️ It's easiest to do it at the same time the original commit/PR happens - do not wait for them to stack up, as you __will__ miss some, and it will get messy!

## Howto

Example: you want to port [this commit](https://github.com/UHH2/UHH2/commit/4065979311912e64ef3f2dce3f59b6c1efd177b1) from `RunII_102X_v1` to `RunII_94X_v3`.

### 1. Find the "hash" of the commit you want to cherry-pick

Each commit in git is identified by a unique "hash": a long string of alphanumeric characters. This way individual commits can always be referenced.

To find a commit hash: 

- either look it up on github: the hash is the long alphanumeric string in the URL, or on the page it should say "commit 4065979311912e64ef3f2dce3f59b6c1efd177b1". `4065979311912e64ef3f2dce3f59b6c1efd177b1` is the hash we need.

- use `git log` or `git hist` to show the "shortened" hash for each commit (e.g. the above would just be `40659793`)

### 2. Checkout a new branch from the destination branch

This way you leave the main `RunII_94X_v3` branch clean

e.g. in the above example, you would do

```
git checkout -b myCherryPick94Xv3 RunII_94X_v3
```

**NB** you should checkout and update your destination branch first: e.g. `git checkout RunII_94X_v3 && git pull <UHH2 remote name>  RunII_94X_v3`. This ensures there are no other changes that conflict with your cherry-picking

### 3. Cherry-pick away

For one commit:

```
git cherry-pick -x <hash>
```

e.g. `git cherry-pick -x 4065979311912e64ef3f2dce3f59b6c1efd177b1`

The `-x` here is important to refer to the original commit made.

One can also cherry-pick a range of commits: by using `git cherry-pick -x <hash A>..<hashB>` where `<hash A>` should be older than `<hash B>`.

**Conflicts**: sometimes there will be conflicts when cherry-picking. You need to fix these, then `git add` the files, then finally do `git cherry-pick --continue`. `git status` should inform you what you need to do.

### 4. Carry on

The previous command will automatically commit to your branch. You can carry on editing, or push to your fork & make a pull request.

## Cherry-picking a range of commits

If you want to cherry-pick a range of commits, e.g. from `asd1234` to `zxc4567`, where the latter is newer than the former, you can do:

```
git cherry-pick -x asd1234^..zxc4567
```

❗️ **Note the `^`** after the first commit hash: this gets the commit hash _prior_ to `asd1234`, which is what git wants in a range. Otherwise it will only start from the commit _after_ `asd1234`!

## Cherry-pick clashes / squashing a PR

Sometimes a cherry-pick encounters clashes; even if you've followed the same history of commits, then this can still occur. This can be frustrating, because subsequent commits may fix it (but you can't apply them yet).

Another way: get the PR, then rebase & squash it, convert to patch, apply that instead.

e.g. I want [PR#1491](https://github.com/UHH2/UHH2/pull/1491), which consists of 3 commits. 2nd commit causes clash.

1) `git fetch UHH pull/1491/head` this will get the HEAD after the PR commits

2) `git checkout FETCH_HEAD` since the previous command leaves a detached head otherwise

3) `git checkout -b fetch1491` checkout a branch for good measure

4) Using `git log`, figure out the commit **prior** to the ones you want to squash: e.g. here it's `7557b7e8`, so I do: `git rebase -i 7557b7e8`

5) Now you can `pick` the 1st commit, and choose `squash` (or whatever) for subsequent commits

6) Once saved, you now have the PR in one or more squashed commits. You can now generate a patch for this:  e.g. for commit `3306b56f`, I do: `git format-patch -1 3306b56f`. NB slightly different args for multiple commits, look it up

7) Now switch back to your original branch you were using (`git checkout ...`), and apply the patch file: `git am < 0001-Bug-fix-crash-in-MCPileupReweight.patch`

8) Compile and check all OK.

Some links:

- https://git-scm.com/docs/git-cherry-pick
- https://git-scm.com/book/en/v2/Distributed-Git-Maintaining-a-Project
- http://think-like-a-git.net/sections/rebase-from-the-ground-up/cherry-picking-explained.html
