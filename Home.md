# Development guide

This guide is intended for developers of the AiiDAlab platform itself and covers topics such as the overall architecture, release workflow, etc.

For App developers and for those developing widgets, tips and rules are collected at [widget develpoment guide](Tips-and-rules-for-widget-development).

## Key AiiDAlab components

The key components of AiiDAlab are:

- [AiiDAlab package](https://github.com/aiidalab/aiidalab) provides the core functionality of the service.
- [AiiDAlab home app](https://github.com/aiidalab/aiidalab-home) provides the web-interface to the service
- [AiiDAlab docker stack](https://github.com/aiidalab/aiidalab-docker-stack) is the repository containing the source code to build the [AiiDAlab docker image](https://hub.docker.com/repository/docker/aiidalab/aiidalab-docker-stack).
- [AiiDAlab app registry](https://github.com/aiidalab/aiidalab-registry)  registry for apps shared by the AiiDAlab community.

The [aiidalab package](https://github.com/aiidalab/aiidalab) is used to implement the back-end application logic for the AiiDAlab environment. This includes the installation and removal of apps, their discovery, and the app store.

An app is a collection of Jupyter notebooks (with optional dependencies which are either directly vendored or declared as dependencies in a `setup.py` or `requirements.txt` file.

> **Note**
> In the current implementation, only Python dependencies that can be installed by `pip` are automatically installed with the app. Any other dependencies must be pre-installed as part of the Docker image.

The [aiidalab-home package](https://github.com/aiidalab/aiidalab-home/) implements the front-end for the AiiDAlab environment in the form of the so-called *home app*. That includes, for example, the start page, the terminal, the app store, and the app management interfaces. The aiidalab-home package depends on the aiidalab package. Unlike other apps, it is not intended for users to uninstall the home app or change the installed version. That is to ensure that the AiiDAlab environment remains functional for a specific docker image and to make it possible to release backward incompatible changes to the environment (e.g., a new version of the aiidalab package or other dependencies), without breaking existing user environments.

The aiidalab-home app is installed into the system environment and then linked into the user's user space via a symbolic link. This ensures that the system package is largely immutable but is still available as an app in user space. For development purposes, developers can remove the symbolic link and replace it with a different version of aiidalab-home; an eventual user installation of aiidalab-home will be automatically moved to a backup location and replaced with the symbolic link upon updating the environment's docker image.

The AiiDAlab environment is released and deployed through the [aiidalab-docker-stack](https://github.com/aiidalab/aiidalab-docker-stack) Docker [images](https://hub.docker.com/repository/docker/aiidalab/aiidalab-docker-stack). Those images install specific versions of aiidalab, aiidalab-home, and other system-wide dependencies that are expected to be compatible. Continuous integration tests for compatibility are executed upon each commit of the aiidalab-docker-stack image.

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

3. Run without the `--dry`. This should create a new commit, tag it, and push it to github.
4. Open a pull request, merging `release/1.1` branch to `main|master` branch. After normal review process, merge it.
5. Make a release through a Github UI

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