# Git Commands Reference

## Branch checkout
`git remote add vutoan git@github.com:vutoan1245/Obojobo.git`

`git fetch vutoan`

`git checkout vutoan/issue/1473-youtube-focus-issue`

## Unit Test Problems
make sure you are in the root directory or this will not work

`yarn install`

`yarn cache clean`

## Need to undo that commit
This will move your branch back 1 commit and save nothing of the old head. The second command may require you to use `--force`

`git reset --hard HEAD~1`

`git push walid HEAD:issue/1279-no-start-element`


