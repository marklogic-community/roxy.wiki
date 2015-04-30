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
1. `$ git push origin dev`

### Merge to master
1. `$ git checkout master`
1. `$ git merge 1-7-0`
1. `$ git push origin master`

### Update the version.txt file on dev
1. `$ git checkout dev`
1. update version.txt to ${nextversion}-dev ex: 1.7.3-dev
1. `$ git add version.txt`
1. `$ git commit -m "updating version in dev"`
1. `$ git push origin dev`

### Build Roxy.jar
1. Install jruby
1. Install the warbler gem `$ gem install warbler`
1. Create the jar `$ ./ml jar`

### Create a Release using Github
1. Make sure to upload the roxy.jar binary

### Tell the world
1. Send a tweet
1. Tell Dave Cassel to announce to the community
1. Send an announcement email to the mailing list