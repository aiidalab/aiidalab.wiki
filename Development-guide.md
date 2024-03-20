# Development guide

This guide is intended for developers of the AiiDAlab platform itself and covers topics such as the overall architecture, release workflow, etc.

For App developers and for those developing widgets, tips and rules are collected at [widget develpoment guide](Tips-and-rules-for-widget-development).


## Testing

> **Note**
> Please see the documentation of each individual component for instructions on how exactly to implement and execute tests.

The [aiidalab](https://github.com/aiidalab/aiidalab) package is tested via [unit and integration tests](https://github.com/aiidalab/aiidalab/tree/develop/tests) for function and compatibility. All tests are targeted at ensuring that new development does not inadvertently break existing behavior and that new features behave as expected.

The aiidalab-docker-stack is tested via front-end tests that are implemented as part of a select set of tested applications, including the aiidalab-home app. This is to ensure that these apps work as intended when installed.

## Releasing a new version
We use `bumpver` tool to automate most of the release process. You can install it globally with pipx, `pipx install bumpver`. Here's the full release workflow, assuming you're trying bump minor version from 1.0 to 1.1:

1. Clone a fresh version of the repo and create a new branch `release/1.1`
```
git switch -c release/1.1
```
2. Run the bumpver tool in a dry-run mode, to verify the proposed changes. Run `bumpver -h` to get full documentation.
```console
bumpver update --minor --dry
```

3. Run without `--dry`. This should create a new commit, tag it, and push it to GitHub.
4. Open a pull request, merging `release/1.1` branch to `main|master` branch. This should then go through normal review process.
5. Merge the PR. **IMPORTANT**: You have to *merge* the PR. If you do a rebase or squash and merge, the tagged commit will be lost and the tag will not be present on the main branch.
6. The actual release is then made manually via Github UI:
   - Go to Releases, e.g. https://github.com/aiidalab/aiidalab/releases
   - Click "Draft a release"
   - Select the tag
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