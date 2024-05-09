just the info Rachel loved to reference

# Git Commands Reference

## Branch Checkout to Review Open PRs
1. Add that users as a remote (unless you already have)
`git remote add vutoan git@github.com:vutoan1245/Obojobo.git`

2. Fetch that users branches
`git fetch vutoan`

3. Checkout the specific issue
`git checkout vutoan/issue/1473-youtube-focus-issue`

## Unit Test Problems
When you didn't do anything to cause random test errors on a branch you haven't even edited then try this to rule out a yarn issue
make sure you are in the root directory or this will not work

1. clean that cache
`yarn cache clean`

2. reinstall yarn
`yarn install`


## Need to undo that commit
This will move your branch back 1 commit and save nothing of the old head. The second command may require you to use `--force`

`git reset --hard HEAD~1`

`git push walid HEAD:issue/1279-no-start-element`

## Working with Stashes

* `git stash` (saves all changes into a local cache)
* `git stash pop` (pops the changes off the top of the stack)
* `git stash apply` (applies changes without poping them from the top of the stack)

## Database Issues

If the error is port already in use or something like that check the port `lsof -i tcp:8080` will list whats accessing the port. `kill -9 65295` where 65295 is whatever pid of the process is will end the process. I usually kill all processes and start again with `yarn dev`



