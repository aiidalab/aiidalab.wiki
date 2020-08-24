Welcome to the aiidalab-metapkg wiki!


## How to make a new release

 * Get latest version of dependencies:
   ```
   pip install pur
   pur
   ```
   Make sure to review changes!
 * Upload package
   ```
   pip install --upgrade twine wheel
   rm -rf build/ dist/
   python setup.py sdist bdist_wheel
   # for testing use
   # twine upload --repository-url https://test.pypi.org/legacy/ dist/*
   twine upload dist/*
   ```

## Infrastructure

The [aiidalab package](https://github.com/aiidalab/aiidalab) is used to implement the back-end application logic for the AiiDAlab environment.
This includes the installation and removal of apps, their discovery, and the app store.

An app is a collection of Jupyter notebooks (with optional dependencies which are either directly vendored or declared as dependencies in a `setup.py` or `requirements.txt` file.
**In the current implementation status, those dependencies must be pre-installed and are not installed with the app!**

The [aiidalab-home package](https://github.com/aiidalab/aiidalab-home/) implements the front-end for the AiiDAlab environment in the form of the so called _home app_.
That includes for example the start page, the terminal, the app store, and the app management interfaces.
The aiidalab-home package depends on the aiidalab package.
Unlike other apps, it is not intended for users to uninstall the home app, or change the installed version.
That is to ensure that the AiiDAlab environment remains functional for a specific docker image and to make it possible to release backwards incompatible changes to the environment (e.g. a new version of the aiidalab package or other dependencies), without breaking existing user environments.

The aiidalab-home app is installed into the system environment and then linked into the user's user space via a symbolic link.
This ensures that the system package is largely immutable but is still available as an app in user space.
For development purposes, developers can remove the symbolic link and replaces it with a different version of aiidalab-home; a eventual user installation of aiidalab-home will be automatically moved to backup location and replaced with the symbolic link upon updating the environment's docker image.

The AiiDAlab environment is released and deployed through the [aiidalab-docker-stack](https://github.com/aiidalab/aiidalab-docker-stack) Docker [images](https://hub.docker.com/repository/docker/aiidalab/aiidalab-docker-stack).
Those images install specific versions of aiidalab, aiidalab-home, and other system-wide dependencies, that are expected to be compatible.
Continuous integration tests for compatibility are executed upon each commit of the aiidalab-docker-stack image.

## Testing

_Please see the documentation of each individual component for instructions on how exactly to implement and execute tests._

The aiidalab package is tested via unit and integration tests for function and compatibility.
All tests are targeted at ensuring that new development does not inadvertently break existing behavior and that new features behave as expected.

The aiidalab-home package is tested via front-end tests using the [aiidalab-test-app-action](https://github.com/aiidalab/aiidalab-test-app-action).
Those tests are targeted at ensuring that the home app is functional on the latest development version of the aiidalab-docker-stack.
This means that the introduction of incompatibilities must be addressed after updating the aiidalab-docker-stack development version.

The aiidalab-docker-stack is tested via front-end tests that are implemented as part of a select set of tested applications, including the aiidalab-home app.
This is to ensure that these apps work as intended when installed.