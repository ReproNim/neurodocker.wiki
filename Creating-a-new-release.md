Derived from https://github.com/scikit-learn/scikit-learn/wiki/How-to-make-a-release

1. Create a new branch x.y.z
1. Change the version number in `neurodocker/version.py`
1. Update the examples in `README.md`
1. Tag x.y.z branch as x.y.z (use `git tag -a`)
1. Build wheel (`python setup.py bdist_wheel`)
1. Test installation of wheel in fresh python3 docker container
1. Upload wheel file to PyPi with `twine upload dist/*`