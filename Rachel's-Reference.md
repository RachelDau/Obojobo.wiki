# Git Commands Reference

## Branch Checkout to Review Open PRs
1. Add that users as a remote (unless you already have)
`git remote add vutoan git@github.com:vutoan1245/Obojobo.git`

2. Fetch that users branches
`git fetch vutoan`

3. Checkout the specific issue
`git checkout vutoan/issue/1473-youtube-focus-issue`

## Unit Test Problems
make sure you are in the root directory or this will not work

1. clean that cache
`yarn cache clean`

2. reinstall yarn
`yarn install`


## Need to undo that commit
This will move your branch back 1 commit and save nothing of the old head. The second command may require you to use `--force`

`git reset --hard HEAD~1`

`git push walid HEAD:issue/1279-no-start-element`


