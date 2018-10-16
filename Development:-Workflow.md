Development for Healthdeck follows the following procedure.

- Update your version of the repo with `git pull`
- Work on an issue.
  - Create branch and push commits:  
    `git checkout -b <newbranchname>`  
    [series of adds and commits:  
        `git add --all`  
        `git commit -m "Blah blah. Fixes Issue #24"`  
    ]  
  - Use the words "Fixes or fixed" together with the issue number to close an issue; otherwise, just reference the issue number that your commit solves.
    - Example: `git commit -m "Finalized database migration files. Fixes #12"`, `git commit -m "Edited jest test framework for #9"`
  - When your commits are done, push your branch to the repo to trigger a Travis CI build:
    `git push origin <newbranchname>`
  - IMPORTANT: Check the build result on your branch at https://travis-ci.com/UniversityOfSaskatchewanCMPT371/term-project-team-1 and make sure that the build has not failed!
- Optional Step: Go to the branch on the GitHub website and compare it to master to make sure that they can be merged. Alternatively, you can do this on the console:  
`git diff origin/<newbranchname> master`
  - On the `diff` output, a will be the new branch and b will be the master branch 
- If Travis passes the build, merge the branch to master:  
  `git checkout master`  
  `git merge <newbranchname> -m "Merge message"`  
- Resolve any merge conflicts, if any
- Push the merged branches into remote:  
  `git push origin master`
- Delete the remote branch:
  `git push origin --delete <branchname>`
