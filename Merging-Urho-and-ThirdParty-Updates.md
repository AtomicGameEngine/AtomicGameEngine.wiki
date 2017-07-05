## Urho Project and ThirdParty merge instructions

Here is some Git-fu for easier merging from the Urho Project and ThirdParty updates.  This was originally worked out in [PR 1586](https://github.com/AtomicGameEngine/AtomicGameEngine/pull/1586), and below are the raw instructions from the PR

---

From @rokups: https://github.com/AtomicGameEngine/AtomicGameEngine/pull/1586

This is a merge with upstream commit 0bdb20fd8e8614f74bd5bd8585ec3685ee8511be

This merge is special. Since we had no common commits with Urho3D merges were done manually. This changes now. git 2.1.0 introduced feature that allows us to fake parents of commits. We merged with upstream last time at commit 404afffddfa02a77101af6c6c4f9b534db12e66c. Commit message says we merged with upstream commit `129205a9b1fd94573c81feba76f897990990e8ec` and this commit does not exist in atomic repo. Using `git replace --graft 404afffddfa02a77101af6c6c4f9b534db12e66c c0a700c2b428a22a92cac18e473c68c180730f63 129205a9b1fd94573c81feba76f897990990e8ec` i faked parent of 404afffddfa02a77101af6c6c4f9b534db12e66c to point to `129205a9b1fd94573c81feba76f897990990e8ec`. Now git has a reference point for merges.

How to merge from upstream (after this merges):

1. Configure git repository: `git config merge.renameLimit 1000000`. This sets rename detection limit high as atomic repository exceeds default limit. Do it once per repository, new checked out repositories need that set manually. If you forget it - no big deal as you will get error reminding of it.
2. Add new git remote pointing to Urho3D repository, lets call it `upstream`.
3. Fetch `upstream/master`.
4. Check out any atomic branch. ⚠️ Do not check out Urho3D branches ⚠️ 
5. Merge from `upstream/master`, `git merge --squash upstream/master`.

This will merge changes as usual. Only new changes since last common commit will be merged. You will have to solve some conflicts in case same code was modified in atomic and upstream. Git figures out renames automatically as well, you do not have to care about it. This even removes need of `// ATOMIC BEGIN|END` comments as atomic changes are preserved and diffs from upstream are replayed on atomic code.

If you wish to try this method on your own do this:

1. Check out a new branch.
2. Run `git replace --graft 404afffddfa02a77101af6c6c4f9b534db12e66c c0a700c2b428a22a92cac18e473c68c180730f63 129205a9b1fd94573c81feba76f897990990e8ec`, it inserts fake parent for previous sync with upstream.
3. Follow steps in the list above.

## Adding Commits to Merge

Merged few new commits and learned something.

Before each merge with upstream we have to add new graft point: `git replace --graft atomic_last_merge_commit_id urho3d_last_merged_commit_id`. Then do the usual - merge with urho3d/master branch which is fetched into atomic repo.

As you can see last commit is 604d15326870598f71154ed546b73ccfc190ab19 and commit message indicates changes are from 5475c482989eb60b7ef92d7c2ae80ec78eba7fc2 urho3d commit. On next merge you do `git replace --graft 604d15326870598f71154ed546b73ccfc190ab19 5475c482989eb60b7ef92d7c2ae80ec78eba7fc2` and then `git merge --squash urho3d/master`. That is all there is to it.