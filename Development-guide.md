# Development guide

This guide is intended for developers of the AiiDAlab platform itself and covers topics such as the overall architecture, release workflow, etc.

For App developers and for those developing widgets, tips and rules are collected at [widget development guide](Tips-and-rules-for-widget-development).


## Testing

> **Note**
> Please see the documentation of each individual component for instructions on how exactly to implement and execute tests.

The [aiidalab](https://github.com/aiidalab/aiidalab) package is tested via [unit and integration tests](https://github.com/aiidalab/aiidalab/tree/develop/tests) for function and compatibility. All tests are targeted at ensuring that new development does not inadvertently break existing behavior and that new features behave as expected.

The aiidalab-docker-stack is tested via front-end tests that are implemented as part of a select set of tested applications, including the aiidalab-home app. This is to ensure that these apps work as intended when installed.

## Releasing a new version

This is a general guide for release management of various AiiDAlab packages / repositories.
There might be minor variations, which should be always pointed out in the README of the given repo.
Typically, only people in the [deployment team](https://github.com/orgs/aiidalab/teams/deployment) in AiiDAlab GitHub organization can make a new release.

### Pre-requisites

We use [bumpver](https://github.com/mbarkhau/bumpver) to automate part of the release process to make it less prone to human errors.
We recommend to install it globally in your environment with [pipx](https://pipx.pypa.io/stable/)

```
pip install pipx
pipx install bumpver
```
Now `bumpver` should be in your PATH (you might need to restart your terminal if this was the first time you used pipx).
```
bumpver -h
```

The bumpver configuration lives in `pyproject.toml` or in `bumpver.toml` for non-Python repos.

### Release workflow

Here's the full release workflow. For the sake of an example, we will assume that we will be releasing a new minor version `1.1` of the `aiidalab` package. Here we go! :runner: 

1. :new: Clone a fresh version of the repository (the original, not your fork!); this is to avoid some common mistakes such as forgetting to pull latest `main` or pushing to forked repo instead of `origin` 
```
git clone https://github.com/aiidalab/aiidalab && cd aiidalab
```

2. Create a new branch named as `release/<version>`
```
git switch -c release/1.1
```
2. Run bumpver in a dry-run mode to verify the proposed changes. Since we're bumping the minor version, we provide the `--minor` argument. Run `bumpver update -h` to get full documentation.

```console
bumpver update --minor --dry
```

For the next alpha version, one can use:
```console
bumpver update --set-version v24.04.0a3 --dry
```

3. Run without `--dry`. This should create a new commit, tag it, and push the newly created branch to GitHub.

4. Open a pull request, merging `release/1.1` branch to `main|master` branch. The PR should then go through normal review process.
Note that at this point the release process itself has not been triggered yet!

5. Merge the PR. **IMPORTANT**: You have to *merge* the PR. If you do a "rebase" or "squash and merge", the tagged commit will be lost and the tag will not be present on the main branch.

6. The actual release is then made manually via Github UI:
   - Go to Releases, e.g. https://github.com/aiidalab/aiidalab/releases
   - Click "Draft a release"
   - Select the tag from the main branch
   - Click on "Generate release notes", which should pre-populate the release notes with all the commits since the last release. Modify / cleanup as needed.

6. When you're satisfied, click "Publish release"

7. This will create a `release.publish` event in GitHub Actions, which will trigger the release process (such as publishing the package on PyPI), typically defined in `.github/workflows/publish.yml`.

TODO: Add screenshots here


## AiiDAlab and AiiDAlab Home app development

For the following instructions, it is assumed that any development is directly performed within the AiiDAlab Terminal environment.

> **Note**
> The steps to set up (and tear down) an AiiDAlab development workflow are automated within the [aiidalab-dev](https://github.com/aiidalab/aiidalab-dev) package.

### Setup for front-end development (home app)

In your development environment (local or in the cloud), remove the symbolic link of aiidalab-home (`/home/aiida/apps/home`) and replace it with a link to a clone of your fork of the aiidalab-home app. Then commence development on a new branch:

```console
~$ git clone git@github.com:<USERNAME>/aiidalab-home.git
~$ cd apps/
~/apps$ rm home   # DO NOT USE `rm -r`!
~/apps$ ln -s ~/aiidalab-home/ home
```

Once satisfied with the change set, push it to your fork and create a (draft) pull request. This will ensure that the front-end tests are executed against the latest development version of `aiidalab-docker-stack`. Address all issues and then release a new version.

Setup for back-end development (`aiidalab` package)
First, replace the system home app with a local copy based on your fork as described in the instructions for development of the home app. Then clone your fork of the `aiidalab` package into a location within the user's space of your choice (e.g., `$HOME/aiidalab`) and create a symbolic link within the home app to that location:

```console
~$ git clone git@github.com:<USERNAME>/aiidalab.git
~$ cd apps/home/
~/apps/home$ ln -s $HOME/aiidalab/aiidalab
```

In this way, you can test the function of the home app directly against your development version of aiidalab.

Once satisfied with the change set, push it to your fork and create a (draft) pull request. This will ensure that the unit and integration tests are executed.

## AiiDAlab Docker Stack
[Related issue #158](https://github.com/aiidalab/aiidalab/issues/158)

## AiiDAlab App Registry
[Related issue #159](https://github.com/aiidalab/aiidalab/issues/159)