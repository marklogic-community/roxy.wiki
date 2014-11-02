# How to Create a Roxy Release

### Create a release branch
`$ git checkout -b 1-7-0 -t origin/dev`

### Ready the release
1. Make sure tests are passing:  
  `$ ml self-test`
1. Update the CHANGELOG.md file
1. Update the version.txt file
1. Push the changes
  `$git push origin 1-7-0`

### Merge to dev
1. `$ git checkout dev`
1. `$ git merge 1-7-0`

### Merge to master
1. `$ git checkout master`
1. `$ git merge 1-7-0`

