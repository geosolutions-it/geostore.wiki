# Cutting a Major Release

Let's say we  are on `1.0-SNAPSHOT` on the master branch.

* Create a branch named `1.0.x`

Then, on Master

* Update version in the pom from `1.0-SNAPSHOT` to `1.1-SNAPSHOT`

On the new branch (`1.0.x`):

* Create a tag `1.0_branch` on the new branch `1.0.x`
* No snapshot dependencies:check and modify pom.xml to use all deps on their stable release
* Set all the versions in all the `pom.xml` from `1.0-SNAPSHOT` to `1.0.0`
* Tag the last commit with new version as `v1.0.0`
* Change again all `1.0.0` versions in all pom.xml back to `1.0-SNAPSHOT`
* Commit & push with tags (`git push --tags`)
* Publish Realese on Github from the tag `v1.0.0`.
* Deploy 1.0 with all the profiles required (should be postgres,extjs, so `mvn deploy -Ppostgres,extjs`)

# Minor release

TODO

Inspired on https://github.com/geosolutions-it/geobatch/wiki/Release-Process