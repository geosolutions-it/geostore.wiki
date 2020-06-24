# Cutting a Major Release

Let's say we  are on 1.0-SNAPSHOT on the master branch.

* Create a branch name 1.0.x

Then, on Master

* Update version in the pom to 1.1-SNAPSHOT

On the new branch:

* Create a tag 1.0_branch on the new branch 1.0.x
* No snapshot dependencies: use all deps on their stable release
* Set all the 1.0-SNAPSHOT in pom to 1.0.0
* Tag the commit with new version as v1.0.0
* Change again all 1.0.0 versions with 1.0-SNAPSHOT
* Commit & push with tags
* Publish Realese on tag v1.0.0
* Deploy 1.0 with all the profiles required (should be postgres,extjs)

# Minor release
TODO: 

Inspired on https://github.com/geosolutions-it/geobatch/wiki/Release-Process