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
   twine upload dist/*
   ```
