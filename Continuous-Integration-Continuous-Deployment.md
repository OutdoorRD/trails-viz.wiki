CI/CD is setup for trails viz using [Travis CI](https://travis-ci.com/OutdoorRD/trails-viz).

## Pull Request Build
Every new PR or a new commit in existing PR triggers a build and check for errors. PR build skips the deploy phase.

## Master Build
When an PR is merged to master, a build is triggered which performs the steps in following order:
1. re-verifies for errors
2. packages the apps
3. increases app version
4. pushes to GitHub
5. creates a new docker image
6. pushes to docker hub.

## Auto Versioning
The build has auto versioning enabled. For every successful master build, the version of app is incremented and and pushed to GitHub. A tag with the new release number is also created on GitHub. Docker images are built with three tags
* git commit id
* the new version
* latest

We always run the app with `latest` tag, the first two are for versioning and reverting back if we have errors.

We use semantic versioning i.e. the version number is in the format `major.minor.patch`. For example if the version number is `2.1.3` then `2`, `1` and `3` are `major`, `minor` and `patch` version respectively. We have to manually decide the level we want to upgrade the version to. Ideally, a simple bug fix should be a patch and implementation of completely new features should be major.

The version upgrade level can be specified by writing a phrase in the commit message.
* `release=major`
* `release=minor`
* `release=patch`

While updating the version, the build will check for one of the three phrases in the last commit message and decide the level. Since it only checks the last commit message, the ideal commit to add the phrase would be the merge commit. For example the commit message can be `Merge pull request #88 from OutdoorRD/misc release=major`. 

*The phrase matching is case sensitive.*  
*If none of the phrases are found, the default level would be patch*

Refer to the [`.travis.yml`](https://github.com/OutdoorRD/trails-viz/blob/master/.travis.yml) file and the build script, [`build.sh`](https://github.com/OutdoorRD/trails-viz/blob/master/build.sh)

We also need to [4 configuration parameters in travis](https://travis-ci.com/OutdoorRD/trails-viz/settings) to access GitHub and Docker hub.
* `GITHUB_USER_NAME`
* `GITHUB_ACCESS_TOKEN`
* `TRAVIS_DOCKER_USERNAME`
* `TRAVIS_DOCKER_PASSWORD`

The usernames should be visible and the passwords should be locked.
