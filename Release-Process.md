# Cut-Release branch

- Run the workflow [Cut Release branch](https://github.com/geosolutions-it/geostore/actions/workflows/cut-major-branch.yml) passing 
 - current version 2.1.
 - new version as parameters. 
- Merge the PR that is generated, if not merged automatically

# Major/Minor Release
- Run the workflow [Release](https://github.com/geosolutions-it/geostore/actions/workflows/release.yml) with the folling parameters: 
 - select the branch to use (e.g. `2.1.x`)
 - version to release (e.g. `2.1.0`)
 - base version (e.g. `2.1`)

This should be valid also for a minor version.

# Original scripts and details

Automation realized on the worklow above has been created on a draft set of manual steps that are reported below for double check.


## Pre release

Let's say we  are on `1.0-SNAPSHOT` on the master branch. The workflow 

* Create a branch named `1.0.x`
* Update master branch to set the pom from `1.0-SNAPSHOT` to `1.1-SNAPSHOT`

Original script prototype

```sh


CURR="1.7"
NEXT="1.8"

# update and go to master
git fetch origin 
git checkout master
git branch ${CURR}.x # create a branch for the old version.

# update versions
#

# something like this should be prompted
# What is the new development version for "Master GeoStore POM"? (it.geosolutions:geostore) 1.x-SNAPSHOT: : <-- where 1.x is the new version.
mvn release:update-versions -DautoVersionSubmodules=true -DdevelopmentVersion=${NEXT}.0-SNAPSHOT # sets the internal verison
mvn versions:set-property -Dproperty=geostore-version -DnewVersion=${NEXT}.0-SNAPSHOT # sets geostore-version property

--> MANUALLY EDIT geostore-version property  with new version !!!

# optional PR git checkout -b update_${NEXT} # <-- a branch for pull request
git add pom.xml
git add "**/pom.xml"
git commit -m "Update to ${NEXT}"
git push origin master
```

## Release

On the new branch (`1.0.x`):

* Create a tag `1.0_branch` on the new branch `1.0.x`
* No snapshot dependencies:check and modify pom.xml to use all deps on their stable release
* Set all the versions in all the `pom.xml` from `1.0-SNAPSHOT` to `1.0.0`
* commit and tag the commit with new version as `v1.0.0`
* Deploy 1.0 with all the profiles required (should be postgres,extjs, so `mvn deploy -Ppostgres,extjs`)
* Change again all `1.0.0` versions in all pom.xml back to `1.0-SNAPSHOT`
* Commit & push with tags (`git push --tags`)
* Publish Realese on Github from the tag `v1.0.0`.

Here a sample script to show the steps to execute, but you have to execute them one by one (change `CURR` and `NEXT` accordingly)

```bash

CURR="1.7"
NEXT="1.8"



# On .x branch 
git checkout ${CURR}.x

## Set version 1.x.0
mvn versions:set -DnewVersion=${CURR}.0 -DgenerateBackupPoms=false # set versions
mvn versions:set-property -Dproperty=geostore-version -DnewVersion=${CURR}.0 # set geostore-version property

mvn versions:use-releases # check to not use SNAPSHOTs
git add pom.xml
git add "**/pom.xml"
git commit -m "Version Release ${CURR}.0"
git tag v${CURR}.0 # create tag

# Deploy
mvn clean install deploy -Ppostgres,extjs

# Restore snapshot versions on the branch
mvn versions:set -DnewVersion=${CURR}-SNAPSHOT -DgenerateBackupPoms=false 
git add pom.xml
git add "**/pom.xml"
git commit -m "Restored snapshot versions"

# Push everything on new .x branch
git push --tags

# TODO: publish github release
 
 
```
--> then release on github

# Minor release

```bash
BRANCH="1.7.x"
BASE="1.7"
NEXT="1.7.1"

git checkout ${BRANCH} # checkout correct branch
mvn versions:set -DnewVersion=${NEXT} -DgenerateBackupPoms=false # set versions

# Commit and push
git add pom.xml
git add "**/pom.xml"
git commit -m "Set version to ${NEXT}"
git tag v${NEXT} # create tag

git push --tags
# DEPLOY
mvn deploy -Ppostgres,extjs

#
# --->> TODO: publish github release < DO IT MANUALLY on GITHUB User interface <<----
#
# Restore snapshot versions on the branch

mvn versions:set -DnewVersion=${BASE}-SNAPSHOT -DgenerateBackupPoms=false 
git add pom.xml
git add "**/pom.xml"
git commit -m "Restored snapshot versions"
git push --tags

# Deploy Snapshot
mvn deploy -Ppostgres,extjs


```
Inspired on https://github.com/geosolutions-it/geobatch/wiki/Release-Process