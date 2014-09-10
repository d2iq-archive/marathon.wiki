This is a rough collection of steps required to release Marathon.

If a bug fix release, e.g. 0.6.1, first create a branch for the bug fix release from the relevant previous tag and `cherry-pick` any relevant commits on top of it. 

Else, this is a major release and you'll be working on the master branch.

* Update the README, version.sbt (or similar) and any other related configuration files (e.g. Dockerfile)
* Commit and push your version changes. Tag the latest commit: `git tag marathon-0.6.1`
* You'll need to push this tag manually: `git push origin marathon-0.6.1`
* Create a draft release on the GitHub releases page for your project (e.g., [for Marathon](https://github.com/mesosphere/marathon/releases)). Fill this out in a similar fashion to previous releases.
* Travis CI automatically builds tags and places them in our S3 bucket for downloads.mesosphere.com. In this case, the files are in [s3://downloads.mesosphere.io/marathon/marathon-0.6.1/marathon-0.6.1.tgz](http://downloads.mesosphere.io/marathon/marathon-0.6.1/marathon-0.6.1.tgz).
* To build Linux packages, use the [marathon-pkg](https://github.com/mesosphere/marathon-pkg) project and send the generated packages to Jeremy.
* When happy, publish the GitHub release. 