## Intro
There are two CI/CD workflows setup for trails-viz using [GitHub Actions](https://github.com/OutdoorRD/trails-viz/actions):
1. The [API CI/CD](https://github.com/OutdoorRD/trails-viz/actions/workflows/api_CICD.yml) workflow is defined [here](https://github.com/OutdoorRD/trails-viz/blob/master/.github/workflows/api_CICD.yml). This workflow is triggered during a PR that includes changes inside the `trails-viz-api` or `web-server-conf` folder.

2. The [APP CI/CD](https://github.com/OutdoorRD/trails-viz/actions/workflows/app_CICD.yml) workflow is defined [here](https://github.com/OutdoorRD/trails-viz/blob/master/.github/workflows/app_CICD.yml). This workflow is triggered during a PR that includes changes inside the `trails-viz-app` folder.

## Pre-PR Checklist
Before opening a pull request, run through these steps to catch linting errors and bugs:
1. Ensure the dashboard runs as expected locally
2. Open developer tools and look through console logs/network traffic to verify there are no unexpected console errors or 403 responses. A 403 status code will trigger an "Unauthorized" popup during deployment, but may not come up during local testing.
3. API Linting
```
cd trails-viz-api
flake8 . --count --max-line-length=119 --exclude trailsvizapi/__init__.py --show-source --statistics
```
4. APP Linting
```
cd trails-viz-app
npm run lint
```

## Pull Request Build
Every new PR or a new commit in existing PR triggers either one or both workflows depending on the files changed. The workflow(s) will run the following `build` processes in-order:

**Build:**

1. checks for linting errors
2. packages the app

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

## Master Build
When a PR is merged to master, the workflow(s) will run the following `build` and `deployment` processes in-order:

**Build:**

1. checks for linting errors
2. packages the app

**Deploy:**

3. updates app version
4. pushes to GitHub
5. deploy app to DigitalOcean droplet

## Post-PR Checklist
Once the [CI/CD workflow](https://github.com/OutdoorRD/trails-viz/actions) status shows success, the PR has successfully merged into the master branch and is served on the droplet. Go through the following steps to test the dashboard:
1. Test by browsing https://trailtrends.outdoorrd.org/. Note the first time you view a project on the webpage, the app loads all data into memory on the VM, which takes a minute or so. After that, everything should be snappy.
2. Be sure to test both normal and power users.