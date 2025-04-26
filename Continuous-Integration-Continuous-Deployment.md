## About
There are two CI/CD workflows setup for trails-viz using [GitHub Actions](https://github.com/OutdoorRD/trails-viz/actions):
1. The [API CI/CD](https://github.com/OutdoorRD/trails-viz/actions/workflows/api_CICD.yml) workflow is defined [here](https://github.com/OutdoorRD/trails-viz/blob/master/.github/workflows/api_CICD.yml). This workflow is triggered during a PR that includes changes inside the `trails-viz-api` or `web-server-conf` folder.

2. The [APP CI/CD](https://github.com/OutdoorRD/trails-viz/actions/workflows/app_CICD.yml) workflow is defined [here](https://github.com/OutdoorRD/trails-viz/blob/master/.github/workflows/app_CICD.yml). This workflow is triggered during a PR that includes changes inside the `trails-viz-app` folder.

## Pull Request Build
Every new PR or a new commit in existing PR triggers either one or both workflows. The workflow will run the build process and check for linting errors but skip the deployment phase.

## Master Build
When a PR is merged to master, a build and deployment is triggered which performs the steps in following order:
1. checks for linting errors
2. packages the app
3. updates app version
4. pushes to GitHub
5. deploy app to DigitalOcean droplet

## Auto Versioning
The build has auto versioning enabled. For every successful master build, the version of app is incremented and and pushed to GitHub. A tag with the new release number is also created on GitHub.

We use semantic versioning i.e. the version number is in the format `major.minor.patch`. For example if the version number is `2.1.3` then `2`, `1` and `3` are `major`, `minor` and `patch` version respectively. We have to manually decide the level we want to upgrade the version to. Ideally, a simple bug fix should be a patch and implementation of completely new features should be major.

The version upgrade level can be specified by writing a phrase in the commit message.
* `release=major`
* `release=minor`
* `release=patch`

While updating the version, the build will check for one of the three phrases in the last commit message and decide the level. Since it only checks the last commit message, the ideal commit to add the phrase would be the merge commit. For example the commit message can be `Merge pull request #88 from OutdoorRD/misc release=major`. 

*The phrase matching is case sensitive.*  
*If none of the phrases are found, the default level would be patch*

We also need to [3 configuration parameters in GitHub repository secrets](https://github.com/OutdoorRD/trails-viz/settings/secrets/actions) to remotely access DigitalOcean droplet.
* `DROPLET_HOSTNAME`
* `SSH_KEY`
* `SSH_USERNAME`