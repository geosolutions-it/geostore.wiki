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

