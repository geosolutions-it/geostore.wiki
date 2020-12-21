# Cutting a Major Release

Let's say we  are on `1.0-SNAPSHOT` on the master branch.

* Create a branch named `1.0.x`

Then, on Master

* Update version in the pom from `1.0-SNAPSHOT` to `1.1-SNAPSHOT`

On the new branch (`1.0.x`):

* Create a tag `1.0_branch` on the new branch `1.0.x`
* No snapshot dependencies:check and modify pom.xml to use all deps on their stable release
* Set all the versions in all the `pom.xml` from `1.0-SNAPSHOT` to `1.0.0`
* commit and tag the commit with new version as `v1.0.0`
* Deploy 1.0 with all the profiles required (should be postgres,extjs, so `mvn deploy -Ppostgres,extjs`)
* Change again all `1.0.0` versions in all pom.xml back to `1.0-SNAPSHOT`
* Commit & push with tags (`git push --tags`)
* Publish Realese on Github from the tag `v1.0.0`.

Here a sample script to improve for migration for 1.6 --> 1.7

```bash

# update and go to master
git fetch origin 
git checkout master
git branch 1.6.x # create a branch for the old version.

# update versions
#

# something like this should be prompted
# What is the new development version for "Master GeoStore POM"? (it.geosolutions:geostore) 1.x-SNAPSHOT: : <-- where 1.x is the new version.
mvn release:update-versions -DautoVersionSubmodules=true # and press enter

# optional PR git checkout -b update_1.7 # <-- a branch for pull request
git add pom.xml
git add "**/pom.xml"
git commit -m "Update to 1.7"
git push origin master

# On .x branch 
git checkout 1.6.x

## Set version 1.x.0
mvn versions:set -DnewVersion=1.6.0 # set versions
mvn versions:use-releases # check to not use SNAPSHOTs
git add pom.xml
git add "**/pom.xml"
git commit -m "Version Release 1.6.0"
git tag v1.6.0 # create tag

# Deploy
mvn deploy -Ppostgres,extjs

# Restore snapshot versions on the branch
mvn versions:set -DnewVersion=1.6-SNAPSHOT
git add pom.xml
git add "**/pom.xml"
git commit -m "Restored snapshot versions"

# Push everything on new .x branch
git push --tags

# TODO: publish github release
 
```
--> then release on github

# Minor release

TODO

Inspired on https://github.com/geosolutions-it/geobatch/wiki/Release-Process