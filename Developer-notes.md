# Developer guide lines

## Branches
* You are advised to develop your own branch by forking the master repository.
* Upon creating and working in your branch , you have to push your branch and create pull request.
* Once your branch is approved, it would be merged to the master branch

## Commits
* Do not keep so many commits in your branch.
* Commit messages should be very simple and not explaining about your code.Let them be concise.
* Make sure to squash all your commits into one. 
* The below is how to squash in a simple way
```
git reset --soft HEAD~n (Where n is the number of your commits)
git commit -m "your unified commit"

git push -f origin <branch> (-f is mandatory otherwise.. your origin does not match with local branch and it refuses the commit.Hence, advised to force push)
```
## Code
* Extensive code review to be done. Ideally we do cross branch code reviews
* Proper comments should be written
* Every package/functionality should have unit tests.Unless unit tests are created and 100% coverage is shown the PR cannot be accepted.

## Requirements/Specs
* A new page will be created with short term requirements and long term requirements


