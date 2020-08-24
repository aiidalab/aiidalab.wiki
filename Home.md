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

The [aiidalab package](https://github.com/aiidalab/aiidalab) is used to implement the basic infrastructure and application logic for the AiiDAlab environment.
This includes basic application logic for instance the installation and removal of apps, their discovery, and the app store.

The [aiidalab-home package](https://github.com/aiidalab/aiidalab-home/) implements the front-end for the AiiDAlab environment.
That includes for example the start page, the terminal, the app store, and the app management interfaces.
The aiidalab-home package depends on the aiidalab package.

An app is a collection of Jupyter notebooks (with optional dependencies which are either directly vendored or declared as dependencies in a `setup.py` or `requirements.txt` file.
**In the current implementation status, those dependencies must be pre-installed and are not installed with the app!**

The AiiDAlab environment is released and deployed through the [aiidalab-docker-stack](https://github.com/aiidalab/aiidalab-docker-stack) Docker [images](https://hub.docker.com/repository/docker/aiidalab/aiidalab-docker-stack).
Those images install specific versions of aiidalab, aiidalab-home, and other system-wide dependencies, that are expected to be compatible.
Continuous integration tests for compatibility are executed upon each commit of the aiidalab-docker-stack image.